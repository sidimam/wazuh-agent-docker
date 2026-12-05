# Changelog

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
