# Changelog

## 2026-12-12
- **Build automatica delle versioni nuove.** Nuovo workflow `.github/workflows/aggiorna.yml`: ogni notte (03:17 UTC, e a
  mano con workflow_dispatch) confronta `VERSION` con l'ultimo tag stabile 4.x di `wazuh/wazuh-docker`; se è più nuovo e
  `wazuh/wazuh-agent:<versione>` è già su Docker Hub, aggiorna `VERSION`, `Dockerfile` e questo changelog (commit come
  Simone Di Mambro) e pubblica l'immagine su GHCR. Su Unraid il container passa alla nuova versione con l'aggiornamento
  settimanale «Proxmox aggiornamento» (RepoCasa), dopo il manager. Prova: lancio manuale con VERSION già all'ultima
  (4.14.11) → «nessun aggiornamento», nessun commit; prova a secco locale del calcolo e della voce di changelog.

## 2026-12-05
- **Wazuh 4.14.11.** `VERSION` e `ARG WAZUH_VERSION` del `Dockerfile` da 4.14.9 a 4.14.11, per allineare l'agente
  al manager su Proxmox aggiornato lo stesso giorno. Prova: build GitHub Actions, container ricreato su Unraid,
  agente Active sul manager con versione 4.14.11.

## 2026-11-22
- **Icona per Unraid.** Aggiunti `icon.png` (logo Wazuh con un cappello Flaticon/Freepik, 512×512, composto
  con CoreGraphics) e `LABEL net.unraid.docker.icon` nel `Dockerfile`, così la scheda Docker di Unraid mostra
  l'icona anche se il container è creato con `docker run` senza template. README: sezione «Icona» con
  attribuzione. Prova: rebuild GitHub Actions, container ricreato su Unraid con l'etichetta presente.

## 2026-10-26
- Prima versione: immagine `wazuh/wazuh-agent` 4.14.9 + modulo Python `docker`, pubblicata su GHCR da
  GitHub Actions (`d9ef237`).
