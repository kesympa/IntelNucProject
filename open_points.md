# Punti aperti — Home-Lab Intel NUC

Ultimo aggiornamento: 2026-12-20 · Configurazione attuale: [runbook_home_lab.md](runbook_home_lab.md) · Sicurezza: [security_issues.md](security_issues.md) · Rete: [network_findings.md](network_findings.md)

| # | Attività | Priorità | Stato |
|---|---|---|---|
| 0 | Risolvere i problemi di sicurezza in [security_issues.md](security_issues.md) | **alta** | in corso |
| 10 | Risolvere le voci di rete in [network_findings.md](network_findings.md) (route `/32`, nuova subnet, policy Tailscale) | **alta** | in corso |
| 3 | AdGuard Home: tenere (prova opt-in) o rimuovere (decide S22) | media | da decidere a breve |
| 1 | Torrent client in un compartment quadletman | alta (prossimo step) | da fare |
| 6 | Pulizia backup della migrazione | bassa | dopo il 2027-01-16 |
| 8 | `Containerfile` di Caddy modificabile da quadletman | bassa | opzionale |
| 11 | Configurazione Cloudflare in OpenTofu | bassa | da fare |
| 12 | Avviso sull'uso di R2 (solo se gratuito) | media | da verificare |
| 13 | Disco esterno per i media | bassa | futuro |
| 14 | Tema Jellyfin leggibile dalla TV | bassa | da fare |
| 15 | Gerarchia delle cartelle media | media | da decidere (prima del torrent) |
| 16 | Spostamento del NUC su Wi-Fi | bassa | preparato, da eseguire se serve |

---

## 0. Problemi di sicurezza

* Elenco, evidenze e correzioni: [security_issues.md](security_issues.md) (S1–S22).
* Si rivedono insieme voce per voce; ogni voce risolta o accettata viene rimossa dal file e il runbook aggiornato.
* Questo punto si chiude quando `security_issues.md` non ha più voci.

## 1. Torrent client (quadlet)

Obiettivo: download diretto sul server in `/srv/media`, gestione da browser.

Prerequisito soddisfatto: quota XFS di 200 GB su `/srv/media` (runbook 9.1) → cartelle di download e file incompleti dentro `/srv/media`.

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
* Se si tiene: rimuovere comunque `ip_nonlocal_bind` e verificare dopo un riavvio che AdGuard parta (riavvio automatico del container) → chiude S22.
* Rivalutabile come DNS della casa solo con un secondo resolver.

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

## 8. `Containerfile` di Caddy modificabile da quadletman (opzionale)

* Oggi è in `/home/qm-caddy/build/` (fuori dai volumi, modificabile solo da terminale).
* Opzione: creare in `caddy` un volume quadletman a cartella `build` (non montato nei container), spostarci `Containerfile` e `rebuild.sh`, aggiornare `podman build ... <percorso>` in `rebuild.sh` e `ExecStart` in `caddy-rebuild.service`.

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
* Opzionale (ex S20): token di Caddy limitato alla sola challenge ACME delegando `_acme-challenge` a una zona separata (`dns_challenge_override_domain`).
* Token API Cloudflare (Caddy, restic): solo documentati, non gestiti da OpenTofu (eviterebbe di salvare segreti nello stato).
* Dove gira: sul portatile, non sul NUC.

## 12. Avviso sull'uso di R2 (solo se gratuito)

Obiettivo: essere avvisati prima di superare i 10 GB gratuiti (oggi ~0,1 GB usati).
* Da verificare nella dashboard Cloudflare → *Notifications*: disponibilità sul piano gratuito di un avviso per l'uso di R2 (es. *Usage Based Billing*) e soglia impostabile.
* Se disponibile e gratuito: soglia es. 5 GB, avviso via email.
* Se non disponibile: nessuna azione (rischio molto basso con la retention attuale); in alternativa controllo mensile manuale dalla dashboard R2.

## 13. Disco esterno per i media (futuro)

* Oggi `/srv/media` è limitato a 200 GB dalla quota XFS (runbook 9.1) sul disco di sistema da 238 GB.
* Quando servirà più spazio: disco USB (meglio con alimentazione propria), eventualmente cifrato, montato su `/srv/media`.
* Da prevedere: avvio di Jellyfin/Samba/torrent solo con disco montato (`RequiresMountsFor=`), cartella vuota non scrivibile se il disco manca, etichetta SELinux `samba_share_t`, spostamento dei media, rimozione della quota.

## 14. Tema Jellyfin leggibile dalla TV

* Obiettivo: testi più grandi e contrasto migliore sulla TV Samsung (app Tizen = interfaccia web di Jellyfin).
* Dove: Dashboard → *General* → *Custom CSS* (vale per tutti i client) oppure, per singolo utente, *Settings → Display* (tema, dimensione).
* Opzioni da provare:
  * temi integrati (*Dark*, *Purple Haze*, …) da *Settings → Display → Theme*
  * CSS personalizzato con font più grande, es. `html { font-size: 115%; }`
  * temi della community via `@import` nel *Custom CSS* (es. *ElegantFin*, *Ultrachromic*): verificare compatibilità con la versione di Jellyfin e con l'app Tizen
* Verifica: leggibilità dal divano su menu, titoli e sottotitoli; nessun impatto sui client mobile.

## 15. Gerarchia delle cartelle media

* Oggi (`/srv/media`): `Anime/`, `Film Miki/`, `Film per Tutti/`, `Foto/`, `Music/` — nomi misti (per tipo e per persona), un film con il nome del rilascio (`2160p.WEBRip.…`).
* Da decidere prima del torrent client (punto 1), perché definisce dove finiscono i download.
* Criteri:
  * una cartella per **tipo di libreria** Jellyfin (film, serie, anime, musica, foto) → metadati e scraper corretti
  * permessi per persona: con cartelle separate (es. `Film/Miki`, `Film/Famiglia`) o con l'accesso alle librerie per utente in Jellyfin
  * nomi secondo le convenzioni Jellyfin: `Film/Titolo (Anno)/Titolo (Anno).ext`, `Serie/Titolo (Anno)/Season 01/Titolo S01E01.ext`
  * cartella per i download del torrent (es. `Download/incompleti`, `Download/completati`) separata dalle librerie, dentro `/srv/media` (quota, runbook 9.1)
* Al termine: aggiornare le librerie in Jellyfin, verificare che gli spostamenti restino dentro `/srv/media` (stessa quota) e che i permessi `michaela:media` 2775 siano conservati.
* Fonte: https://jellyfin.org/docs/general/server/media/movies · https://jellyfin.org/docs/general/server/media/shows

## 16. Spostamento del NUC su Wi-Fi

Preparato (2026-12-21, runbook 1.7): script `homelab-wifi`, risparmio energetico Wi-Fi disattivato, zona firewall esplicita sul profilo cablato. Radio verificata: 11 reti visibili, segnale migliore 100% a 540 Mbit/s.

Al momento dello spostamento:
1. `sudo homelab-wifi prepare "<SSID>"` (anche in anticipo, con il cavo ancora collegato)
2. `sudo homelab-wifi switch` → ricollegarsi dopo ~1 min (`journalctl -t homelab-wifi`)
3. Staccare il cavo e spostare il NUC; al riavvio parte il Wi-Fi da solo
4. Verifiche: `https://*.familynet.fyi` da casa e via Tailscale, Samba, `dig @192.168.1.111`, `tailscale status`, notifica di prova (`homelab-notify`)
5. Prova di streaming dalla TV con il contenuto più pesante (4K); se scatta: avvicinare il NUC al router o usare la banda 5 GHz
6. Aggiornare runbook 1.7 (Wi-Fi attivo) e chiudere questo punto

Con il cambio subnet (network_findings N2): aggiornare IP e gateway anche nel profilo `home-wifi` e le variabili `IP`/`GW`/`DNS` in `/usr/local/sbin/homelab-wifi`.
