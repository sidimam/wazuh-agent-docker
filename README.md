# wazuh-agent-docker

Immagine Wazuh agent per **Unraid** (casa Manieri‑Di Mambro), identica a
`wazuh/wazuh-agent` con in più il modulo Python `docker`, richiesto dal wodle
`docker-listener` per leggere gli eventi del daemon via `/var/run/docker.sock`.

L'immagine ufficiale è su Amazon Linux 2023 senza `pip`; qui lo aggiungiamo con
`ensurepip`. Prima questa immagine era costruita a mano sul NAS (stato Unraid
"version: not available", perché locale): ora è su GHCR e Unraid la traccia.

Pubblicata su: `ghcr.io/sidimam/wazuh-agent-docker` (tag = versione Wazuh + `latest`).

## Aggiornare a una nuova versione di Wazuh
Dal 12/12/2026 è automatico:
1. il workflow `aggiorna` (ogni notte alle 03:17 UTC) vede una nuova versione stabile 4.x di `wazuh/wazuh-docker`, con
   l'immagine `wazuh/wazuh-agent` già pubblicata, aggiorna `VERSION`, `Dockerfile` e `changelog.md` e pubblica il tag su GHCR;
2. la domenica alle 04:30 lo User Script «Proxmox aggiornamento» di Unraid (RepoCasa, `scripts/unraid/proxmox_aggiorna.sh`)
   aggiorna prima il manager su Proxmox e poi ricrea il container `wazuh-agent` con il nuovo tag (stessi parametri; se
   l'agente non si collega torna il container di prima).

A mano (per esempio una 5.x, che il workflow salta): cambia `VERSION` e `ARG WAZUH_VERSION`, `git push` (il workflow
`build` pubblica il tag), poi aggiorna il manager e ricrea il container su Unraid.

## Icona
`icon.png` è il logo Wazuh con un cappello: Unraid lo legge dall'etichetta
`net.unraid.docker.icon` del `Dockerfile` (URL raw di questo repository).
Cappello: icona «Hat» di Freepik da [Flaticon](https://www.flaticon.com/free-icon/hat_864727)
(licenza gratuita con attribuzione). Logo Wazuh © Wazuh, Inc.
