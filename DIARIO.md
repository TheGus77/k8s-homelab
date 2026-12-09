# Diario — k8s-homelab

Una voce per sessione: cosa ho fatto, cosa è andato storto, come l'ho risolto, concetti chiave.
Scritto su quello che è successo davvero, non su quello che era in programma.

---

## 2026-12-09 — Sessione 0: preparazione e installazione di k3s

**Cosa ho fatto**
- Controllo dell'ambiente in sola lettura: Ubuntu 26.04.1 (kernel 7.0), 64 GB di RAM
  (55 liberi), 2,0 TB liberi su `/data`, RTX 4080 visibile con driver 595.112.07.
- git c'è; kubectl, helm, k9s e k3s non ancora installati.
- Già presenti sull'host: Docker 29 + containerd 2.4, NVIDIA Container Toolkit 1.20.2
  (servirà nella settimana 4), Ollama attivo su 11434, vLLM fermo.
- Porte che k3s userà (6443, 10250, 80, 443, 8472/udp) tutte libere.
- Creato il repo `/data/AI/k8s-homelab` con `CLAUDE.md`, `docs/plan.md`, questo diario,
  `README.md`, `.gitignore` e le quattro cartelle settimanali vuote.
- Installato k3s v1.37.3 con `00-cluster/k3s-config.yaml` (nodo legato a `eno1`,
  `data-dir: /data/k3s`). Nodo `Ready` su 192.168.1.121.
- Esplorato `kube-system`: CoreDNS, Traefik + ServiceLB (porte 80/443 dell'host),
  local-path-provisioner, metrics-server, e i tre Job `helm-install-*` con cui k3s
  installa Traefik dall'interno del cluster.
- Verificato che il control plane non è fatto di pod: apiserver, scheduler,
  controller-manager, kube-proxy e kubelet sono tutti nel processo `k3s-server`
  (un PID, ~750 MB di RAM, porte 6443/10250 esposte e il resto su localhost).
- k9s rimandato alla settimana 3: prima kubectl, perché ai colloqui si usa quello.

**Cosa è andato storto**
- Il brief indicava `/data/Ai`, che non esiste: la cartella vera è `/data/AI`.
  Corretto nei file del repo.
- `kubectl get nodes` → `permission denied` su `/etc/rancher/k3s/k3s.yaml`, più warning
  su `config.yaml`. Causa: il `kubectl` di k3s è un symlink al binario `k3s`, e se
  `KUBECONFIG` non è impostata **non legge `~/.kube/config`**: usa il kubeconfig di root.
  Fix: `export KUBECONFIG=$HOME/.kube/config` in `~/.bashrc`. In più `config.yaml` era
  stato installato con permessi 600 (suggerimento sbagliato, non contiene segreti):
  portato a 644. Il binario, non riuscendo a leggerlo, si era estratto in `~/.rancher`
  (271 MB, cancellati).
- `ps -C k3s` non trovava nulla: k3s si rinomina in `k3s-server`, e `-C` cerca per `comm`.

**Concetti chiave**
- Kubeconfig = credenziale (CA + certificato client admin): chi ce l'ha è cluster-admin.
  `config.yaml` = solo configurazione di avvio.
- Il kubelet non è mai un pod (è lui che avvia i pod). Con kubeadm il control plane gira
  come *static pod* letti da `/etc/kubernetes/manifests`; k3s li compila tutti in un binario.
- k3s usa SQLite via *kine* al posto di etcd (`/data/k3s/server/db/state.db`).
- Un Service `LoadBalancer` è la stessa API ovunque: su cloud crea un bilanciatore vero,
  in k3s lo soddisfa ServiceLB aprendo le porte dell'host.
- Due containerd separati: quello di Docker (sistema) e quello di k3s. Le immagini di
  `docker build` k3s non le vede. Gli shim dei container sono figli del PID 1: riavviare
  k3s non spegne i pod.
- k3s ha già creato la RuntimeClass `nvidia` (ha trovato il container toolkit).

**Da tenere a mente**
- Due schede di rete sulla stessa LAN (`eno1` e Wi-Fi) più Tailscale: all'installazione
  k3s va legato esplicitamente a `eno1`, altrimenti può scegliere l'IP sbagliato.
- vLLM sull'host, quando è acceso, occupa ~13 GB di VRAM: nella settimana 4 va fermato
  prima di avviare quello dentro il cluster.

---

## 2026-12-09 — Sessione 1: Pod, ReplicaSet, Deployment

**Cosa ho fatto**
- Pod nudo (`01-basics/01-pod/`): apply, `curl` sull'IP del pod dall'host, describe.
  Ucciso il processo nginx → il kubelet riavvia il container nello stesso pod (stesso
  nome, stessa età, `RESTARTS 1`). Cancellato il pod → sparito, nessuno lo ricrea.
- Deployment nginx (`01-basics/02-deployment/`): 1 replica, poi delete del pod (il
  ReplicaSet ne crea uno nuovo con nome e IP diversi), poi `replicas: 3` dal file.
- Rolling update 1.27 → 1.28: ReplicaSet nuovo, vecchio a 0 ma conservato, mai più di 4 pod.
- `kubectl rollout undo`: riusa il ReplicaSet vecchio (stesso hash). `kubectl diff` mostra
  il drift col repo; sistemato con `git revert` + `apply`.
- Guasto provocato (riga sconosciuta aggiunta al Deployment): trovato e riparato da solo.
  Scritta la pagina "How I debugged a CrashLoopBackOff" in `01-basics/README.md`.

**Cosa è andato storto**
- `kubectl exec nginx-bare -- nginx -s stop` → `kill(1, 15) failed (Permission denied)`
  pur essendo root nel container. Causa trovata in `dmesg`: AppArmor nega il segnale,
  perché il profilo `cri-containerd.apparmor.d` non riconosce l'etichetta "a stack"
  (`cri-containerd.apparmor.d//&unconfined`) che Ubuntu 26.04 dà ai processi. Nega anche
  `ps` e `/proc/1/...` dentro i container. Aggirato con `sudo kill <pid host>`
  (il PID 1 del container era il 183130 dell'host). **Non sistemato**: da riprendere se
  dà fastidio (es. `kubectl debug`).
- Previsioni sbagliate: "replicas 1 + maxSurge 1 = 3 pod" (maxSurge vale solo durante
  un update), "5 pod" contando Deployment e ReplicaSet come pod, "i nuovi pod prenderanno
  la versione del file" (il cluster non legge mai il file: conta solo all'`apply`).
- Il guasto `command: ["nginx", "-g", "daemon on;"]` ha buttato giù l'app nonostante
  `maxUnavailable: 0`: senza readiness probe un pod è "Ready" appena il container parte,
  e il PID 1 è vissuto abbastanza da essere contato come disponibile.
- `git log -- 01-basics/...` lanciato dentro la sottocartella non mostrava nulla: git
  interpreta i path rispetto alla cartella corrente (`:/` = radice del repo).

**Concetti chiave**
- Container restart (kubelet, `restartPolicy`, stesso nodo) ≠ pod ricreato (ReplicaSet,
  nome e IP nuovi). Parallelo: Pacemaker `on-fail=restart` vs migrazione su altro nodo.
- Reconciliation loop: stato desiderato (`spec`) vs stato reale (`status`), sempre.
- `pod-template-hash` = hash del solo template: cambia l'immagine → ReplicaSet nuovo;
  cambia `replicas` → stesso ReplicaSet.
- `CrashLoopBackOff` con exit 0 = il processo principale va in background. In un container
  il PID 1 deve restare in foreground. `command` sostituisce l'ENTRYPOINT, `args` il CMD.
- Debug: `get` → `describe` (Last State, exit code) → `logs --previous` → eventi.
- GitOps: il rollback si fa con `git revert`; il backup è la storia di Git, non le copie
  dei file (un `.bak.yaml` nella cartella verrebbe applicato anche lui).
- Un output vuoto non è una prova: `ps -C k3s`, `git log <path sbagliato>`.


**Domanda da colloquio** — "Che differenza c'è tra un Deployment e un Pod, e perché non
si creano pod a mano?" → **5/10**.
- Bene: Deployment come modello (template), riferimento all'IaC.
- Mancava: il Deployment è un *controller* che mantiene lo stato di continuo (self-healing,
  scaling, rolling update, rollback) tramite un ReplicaSet; il pod è effimero (nome e IP
  nuovi); il motivo vero contro i pod a mano è che nessuno li ricrea, non il "drift".
- Terraform va usato per contrasto: dichiarativo come Terraform, ma la convergenza è un
  loop continuo e non avviene solo all'`apply`.
- Dettaglio da chi l'ha fatto: il kubelet riavvia i container anche in un pod nudo
  (`restartPolicy`), ma non ricrea il pod.
- Da ripassare in inglese: "desired state vs actual state", "reconciliation loop".

**Primo push** — repo pubblico https://github.com/TheGus77/k8s-homelab.
- Prima del push: `git ls-files` per controllare cosa diventa pubblico; email dei commit
  passata dalla Gmail al noreply di GitHub (`user.email` locale + `rebase --root --exec
  'git commit --amend --no-edit --author=…'`), con un branch di backup prima di riscrivere.
- Il rebase cambia tutti gli hash (l'hash include il padre): per questo `branch -d` sul
  backup rifiuta e serve `-D`, e per questo la storia già pushata non si riscrive.
- `push -u origin main` imposta l'upstream: poi bastano `git push` e `git status -sb`.
- Due volte il push non era partito: `git ls-remote origin` dice cosa c'è davvero sul server.
