# Punti aperti — Home-Lab Intel NUC

Ultimo aggiornamento: 2026-12-20 · Configurazione attuale: [runbook_home_lab.md](runbook_home_lab.md) · Sicurezza: [security_issues.md](security_issues.md) · Rete: [network_findings.md](network_findings.md)

| # | Attività | Priorità | Stato |
|---|---|---|---|
| 0 | Risolvere i problemi di sicurezza in [security_issues.md](security_issues.md) | **alta** | in corso |
| 10 | Risolvere le voci di rete in [network_findings.md](network_findings.md) (route `/32`, nuova subnet, policy Tailscale) | **alta** | in corso |
| 3 | AdGuard Home: tenere (prova opt-in) o rimuovere | bassa | da decidere |
| 9 | Spazio disco per `/srv/media` (S6) | alta (prima del torrent) | da fare |
| 1 | Torrent client in un compartment quadletman | alta (dopo 9) | da fare |
| 4 | App Jellyfin sulla TV | media | da fare |
| 7 | Jellyfin: media in sola lettura (S8) | media | da fare |
| 6 | Pulizia backup della migrazione | bassa | dopo il 2027-01-16 |
| 8 | `Containerfile` di Caddy modificabile da quadletman | bassa | opzionale |
| 11 | Configurazione Cloudflare in OpenTofu | bassa | da fare |
| 12 | Avviso sull'uso di R2 (solo se gratuito) | media | da verificare |

---

## 0. Problemi di sicurezza

* Elenco, evidenze e correzioni: [security_issues.md](security_issues.md) (S1–S22).
* Si rivedono insieme voce per voce; ogni voce risolta o accettata viene rimossa dal file e il runbook aggiornato.
* Questo punto si chiude quando `security_issues.md` non ha più voci.

## 1. Torrent client (quadlet)

Obiettivo: download diretto sul server in `/srv/media`, gestione da browser.

Prerequisiti: limite di spazio per i media (punto 9 / S6) — un torrent può riempire il filesystem di sistema.

* Immagine candidata: `lscr.io/linuxserver/qbittorrent:latest` (Web UI) — alternative: Transmission, Deluge.
* Compartment quadletman `torrent` (utente `qm-torrent`):
  * Ports: `127.0.0.1:8090:8080` (Web UI, solo loopback) → Caddy `torrent.familynet.fyi` (runbook 5.4)
  * Porta peer (es. `6881` tcp/udp): pubblicarla su `0.0.0.0` e aprirla in firewalld solo se servono connessioni in ingresso; port-forward sul router opzionale
  * Bind `/srv/media/downloads` (o `/srv/media`) → `/downloads` **senza** `:z`/`:Z` + *Security label disable* (come Jellyfin, runbook 6)
  * Auto update: `registry` + `podman-auto-update.timer` (runbook 5.4 punto 6)
* Permessi da risolvere prima:
  * I file creati da un container rootless appartengono a `qm-torrent` (o a un suo sub-UID): Samba (`@media`) e Jellyfin devono poterli leggere/scrivere.
  * Opzioni: aggiungere `qm-torrent` al gruppo `media` + `GroupAdd=keep-groups` + `UMASK=002`; oppure `UserNS=keep-id` con PUID/PGID mappati; verificare che la setgid `2775` di `/srv/media` mantenga il gruppo `media`.
* Da decidere: VPN per il traffico torrent (es. container `gluetun` nello stesso compartment/pod) sì/no.
* Opzionale: cartelle `downloads/incomplete` e `downloads/complete`, libreria Jellyfin che punta a `complete`.

## 3. AdGuard Home: tenere o rimuovere

* Non usato come DNS della casa (nessuna ridondanza) né nel design di rete (split DNS tenuto solo come alternativa futura, [network_findings.md](network_findings.md)).
* Scelta:
  * **Tenere** per prova opt-in (DNS `192.168.1.111` su 1–2 dispositivi): wizard completato il 2026-12-20 (S1 chiuso).
  * **Rimuovere**: eliminare il compartment `adguard` in quadletman, il blocco `@adguard` nel Caddyfile, il servizio firewall `dns`; poi `ip_unprivileged_port_start` torna a 80 (S14) e `ip_nonlocal_bind` si toglie (S22).
* Rivalutabile come DNS della casa solo con un secondo resolver.

## 4. App Jellyfin sulla TV

* Installare l'app Jellyfin dallo store della TV (Android TV / Google TV, Fire TV, LG webOS; su Samsung Tizen verificare disponibilità).
* Server: `https://jellyfin.familynet.fyi`, login con utente Jellyfin dedicato (non admin).
* Verifiche: risoluzione del nome dalla TV (DNS del router o DNS pubblico; nessun blocco "DNS rebind"), riproduzione 4K/HDR, transcodifica HW visibile in Dashboard (`(HW)`).
* Opzionale: impostare la qualità massima di streaming in LAN nell'app per evitare transcodifiche inutili.

## 5. Cambiare la subnet LAN

Spostato in [network_findings.md](network_findings.md) N2.

## 6. Pulizia backup della migrazione

* `/root/homelab-backup-20261219/` (unità rootful, `/var/lib/jellyfin`, `quadletman.db`, `smb.conf.orig`, RPM `quadletman-0.5.5-0.beta.1.fc42.noarch.rpm`, non necessario: il pacchetto arriva dal repository `quadletman`).
* Dopo 2–4 settimane senza problemi:
  ```bash
  sudo rm -rf /root/homelab-backup-20261219
  ```
* Verificare anche che il vecchio volume Podman `caddy-caddy-etc` non esista più:
  ```bash
  cd / && sudo -u qm-caddy XDG_RUNTIME_DIR=/run/user/985 podman volume ls
  ```

## 7. Jellyfin: media in sola lettura (S8)

* Jellyfin → Dashboard → Libraries: disattivare *Save artwork into media folders* e i salvataggi NFO.
* quadletman → `jellyfin` → bind `/srv/media` → `/media`: opzione `ro` → restart.
* Aggiornare runbook 6.

## 8. `Containerfile` di Caddy modificabile da quadletman (opzionale)

* Oggi è in `/home/qm-caddy/build/` (fuori dai volumi, modificabile solo da terminale).
* Opzione: creare in `caddy` un volume quadletman a cartella `build` (non montato nei container), spostarci `Containerfile` e `rebuild.sh`, aggiornare `podman build ... <percorso>` in `rebuild.sh` e `ExecStart` in `caddy-rebuild.service`.

## 9. Spazio disco per `/srv/media` (S6)

* Oggi `/srv/media` è sul filesystem di sistema `/` (XFS 236G): riempirlo blocca tutto il server.
* Opzioni:
  * disco esterno (USB/SATA) dedicato ai media, montato su `/srv/media` (etichetta SELinux `samba_share_t` da riapplicare)
  * quota di progetto XFS su `/srv/media` (richiede `rootflags=prjquota` nel kernel cmdline e riavvio)
  * solo limiti nel client torrent (meno robusto)
* Da decidere prima del punto 1.

## 10. Voci di rete

* Decisione (2026-12-20): design attuale mantenuto con subnet route `192.168.1.111/32`, nuova subnet di casa, SSH e quadletman riservati all'admin nella policy Tailscale.
* Elenco, valutazione e passi: [network_findings.md](network_findings.md) (N1–N5).
* Fatti: route `/32`, policy Tailscale (2026-12-20). N4/N5 accettati e documentati nel runbook. Resta: N2 (rimandato).
* Si rivedono insieme voce per voce; ogni voce applicata o accettata viene rimossa dal file e il runbook aggiornato.
* Questo punto si chiude quando `network_findings.md` non ha più voci aperte.

## 11. Configurazione Cloudflare in OpenTofu

Obiettivo: zona `familynet.fyi` descritta come codice, ricostruibile e versionata.
* Strumento deciso: **OpenTofu** (`tofu`, open source, compatibile con il provider `cloudflare/cloudflare`); `cf-terraforming` per generare il codice e i blocchi `import` dalla configurazione esistente (output compatibile con OpenTofu).
* Da importare: record DNS (`*` → `192.168.1.111`, futuro CAA S20), impostazioni zona, bucket R2 `familynet-backup`.
* Token API: uno dedicato a OpenTofu, con permessi minimi (DNS Edit, Zone Read, R2 Edit per il bucket); **non** riusare quello di Caddy né quello di restic.
* Stato (`terraform.tfstate`): può contenere dati sensibili → non in git in chiaro; OpenTofu supporta la **cifratura nativa dello stato** (blocco `encryption`), oppure backend S3 su un bucket R2 separato.
* Token API Cloudflare (Caddy, restic): solo documentati, non gestiti da OpenTofu (eviterebbe di salvare segreti nello stato).
* Dove gira: sul portatile, non sul NUC.

## 12. Avviso sull'uso di R2 (solo se gratuito)

Obiettivo: essere avvisati prima di superare i 10 GB gratuiti (oggi ~0,1 GB usati).
* Da verificare nella dashboard Cloudflare → *Notifications*: disponibilità sul piano gratuito di un avviso per l'uso di R2 (es. *Usage Based Billing*) e soglia impostabile.
* Se disponibile e gratuito: soglia es. 5 GB, avviso via email.
* Se non disponibile: nessuna azione (rischio molto basso con la retention attuale); in alternativa controllo mensile manuale dalla dashboard R2.
