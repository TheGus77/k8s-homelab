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
