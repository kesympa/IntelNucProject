# Punti aperti — Home-Lab Intel NUC

Ultimo aggiornamento: 2026-12-20 · Configurazione attuale: [runbook_home_lab.md](runbook_home_lab.md) · Sicurezza: [security_issues.md](security_issues.md) · Rete: [network_findings.md](network_findings.md)

| # | Attività | Priorità | Stato |
|---|---|---|---|
| 10 | Risolvere le voci di rete in [network_findings.md](network_findings.md) (route `/32`, nuova subnet, policy Tailscale) | **alta** | in corso |
| 3 | AdGuard Home: tenere (prova opt-in) o rimuovere | media | da decidere a breve |
| 1 | Torrent client in un compartment quadletman | alta (prossimo step) | da fare |
| 6 | Pulizia backup della migrazione | bassa | dopo il 2027-01-16 |
| 8 | `Containerfile` di Caddy modificabile da quadletman | bassa | opzionale |
| 12 | Avviso sull'uso di R2 (solo se gratuito) | media | da verificare |
| 13 | Disco esterno per i media | bassa | futuro |
| 14 | Tema Jellyfin leggibile dalla TV | bassa | da fare |
| 15 | Gerarchia delle cartelle media | media | da decidere (prima del torrent) |
| 16 | Spostamento del NUC su Wi-Fi | bassa | preparato, da eseguire se serve |
| 17 | Diagramma di rete (Excalidraw / draw.io) | bassa | da fare |
| 18 | Jellyfin: test sottotitoli e tracce audio multiple | media | da fare |
| 19 | Client Samba / file manager via web | bassa | da decidere |
| 20 | Actual Budget: server di prova e import dati | media | da provare |
| 21 | Integrazioni con Alexa | bassa | da valutare |
| 22 | Wake-on-LAN del NUC | media | da verificare |
| 23 | Configurazione Tailscale in OpenTofu | media | da fare |

---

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
* **VPN CyberGhost** per tutto il traffico torrent:
  * container `qmcgaw/gluetun` (supporta CyberGhost via OpenVPN) nello stesso compartment; qBittorrent usa la rete di gluetun (`Network=container:gluetun` o pod condiviso) → se la VPN cade, niente traffico (kill switch)
  * credenziali/certificati CyberGhost come **secret quadletman**, mai in variabili d'ambiente in chiaro
  * Web UI di qBittorrent pubblicata dal container gluetun su `127.0.0.1` → Caddy
  * port forwarding: CyberGhost non lo offre su OpenVPN → solo connessioni in uscita (download più lenti con pochi peer)
  * verifiche: IP pubblico visto dal container = server CyberGhost; con gluetun fermo qBittorrent senza rete; nessun DNS leak
* Opzionale, stack di richiesta/automazione: **Seerr** (richieste di film/serie dall'interfaccia, integrato con Jellyfin) + Radarr/Sonarr (+ Prowlarr per gli indexer) che inviano a qBittorrent e rinominano secondo la gerarchia del punto 15. Ogni servizio = compartment dietro Caddy; valutare se il carico e la manutenzione valgono per uso familiare.
* Opzionale: cartelle `downloads/incomplete` e `downloads/complete`, libreria Jellyfin che punta a `complete`.

## 3. AdGuard Home: tenere o rimuovere

* Non usato come DNS della casa (nessuna ridondanza) né nel design di rete (split DNS tenuto solo come alternativa futura, [network_findings.md](network_findings.md)).
* Scelta:
  * **Tenere** per prova opt-in (DNS `192.168.1.111` su 1–2 dispositivi): wizard completato il 2026-12-20 (S1 chiuso).
  * **Rimuovere**: eliminare il compartment `adguard` in quadletman, il blocco `@adguard` nel Caddyfile, il servizio firewall `dns`; poi `ip_unprivileged_port_start` torna a 80 (S14) e `ip_nonlocal_bind` si toglie (S22).
* Nota (ex S22, chiuso 2026-12-21): `net.ipv4.ip_nonlocal_bind=1` in `/etc/sysctl.d/99-rootless-ports.conf` vale per tutto il sistema ma serve solo ad AdGuard (bind DNS su `192.168.1.111` al boot). Rischio basso.
  * Se si rimuove AdGuard: togliere la riga e `sudo sysctl --system`.
  * Se si tiene: provare a togliere la riga e verificare dopo un riavvio che AdGuard parta (riavvio automatico del container); se non parte, rimetterla.
* Se si tiene, provare:
  * **DNSSEC**: *Settings → DNS settings → Enable DNSSEC* → verifica con `dig @192.168.1.111 dnssec-failed.org` (atteso `SERVFAIL`) e `dig +dnssec @192.168.1.111 cloudflare.com` (flag `ad`)
  * **Upstream cifrati** (DNS-over-TLS / DNS-over-HTTPS verso l'esterno): es. `tls://1.1.1.1`, `https://dns.quad9.net/dns-query` → il provider Internet non vede le query
  * **DNS-over-TLS verso i client** (es. Android *Private DNS*): AdGuard → *Encryption settings* con un certificato valido (es. `dns.familynet.fyi`, da Caddy o dedicato) e porta 853 pubblicata e aperta nel firewall; più complesso, da valutare dopo i due punti precedenti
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

## 17. Diagramma di rete (Excalidraw / draw.io)

* Obiettivo: un diagramma "carino" e leggibile della rete, da affiancare allo schema ASCII del runbook (0.1) e di ADR-002.
* Contenuto: casa (router, NUC, TV, portatile), Tailscale (dispositivi, route `/32`, Services), Cloudflare (DNS, R2), Caddy e compartment, porte, flussi casa/fuori casa, backup e notifiche.
* Strumenti: Excalidraw (stile a mano) o draw.io (diagrams.net, più formale); entrambi gratuiti e offline.
* Salvare il sorgente (`.excalidraw` / `.drawio`) e un'esportazione `.svg`/`.png` in `Docs/diagrams/` (versionati in git); aggiornarlo con il cambio subnet (N2).

## 18. Jellyfin: test sottotitoli e tracce audio multiple

* Preparare un file di prova con più tracce audio (es. ITA + ENG) e sottotitoli interni (SRT/ASS/PGS) ed esterni (`Film (Anno).it.srt`, `Film (Anno).en.forced.srt`).
* Verificare da TV, browser e telefono:
  * scelta della traccia audio e dei sottotitoli durante la riproduzione
  * preferenze per utente (*Settings → Playback / Subtitles*: lingua audio e sottotitoli preferita, modalità sottotitoli)
  * sottotitoli forzati e immagine (PGS): possono richiedere *burn-in* → transcodifica (verificare `(HW)` in Dashboard)
  * download sottotitoli mancanti (plugin OpenSubtitles) e dove vengono salvati
* Annotare nel runbook (sez. 6) le impostazioni scelte.

## 19. Client Samba / file manager via web

* Obiettivo: gestire i file di `/srv/media` (caricare, spostare, rinominare, eliminare) dal browser, senza client Samba.
* Candidati: **File Browser** (`filebrowser/filebrowser`, leggero) o *FileBrowser Quantum*; in alternativa nessuno (Samba dal PC basta).
* Se adottato: compartment dedicato con bind `/srv/media` (stessi permessi/gruppo `media`, nessun `:Z`), dietro Caddy (`files.familynet.fyi`), utenti propri; resta dentro la quota XFS.
* Da decidere: utilità reale rispetto a Samba + rischio di un'altra interfaccia con accesso in scrittura ai media.

## 20. Actual Budget: server di prova e import dati

* Obiettivo: provare **Actual Budget** (gestione budget personale, open source) self-hosted e importare dati reali.
* Compartment `actual` con immagine `actualbudget/actual-server`, volume dati, porta `127.0.0.1:5006` → Caddy `budget.familynet.fyi`.
* Prove di import: file della banca (CSV/OFX/QIF), eventuale export da altri strumenti (YNAB, ecc.); regole di categorizzazione.
* Dati sensibili: password del server, backup incluso automaticamente (volume in `/home/qm-actual`, runbook 12); valutare la cifratura end-to-end integrata di Actual.
* Al termine: decidere se tenerlo e documentarlo nel runbook.

## 21. Integrazioni con Alexa

* Da valutare cosa serve davvero (comandi vocali per Jellyfin? notifiche? domotica?).
* Vincolo: le skill Alexa girano nel cloud Amazon e richiedono un endpoint **raggiungibile da Internet** → in contrasto con il design attuale (nessun servizio esposto, ADR-001/002).
* Opzioni da esplorare: skill che passano da servizi cloud intermedi, esposizione mirata di un solo endpoint (es. Cloudflare Tunnel limitato), oppure nessuna integrazione.
* Decidere solo dopo aver chiarito l'uso; eventuale nuovo ADR.

## 22. Wake-on-LAN del NUC

* Obiettivo: accendere il NUC a distanza (non è acceso 24/7).
* Verificare:
  * BIOS del NUC7: *Power → Wake on LAN from S4/S5* abilitato
  * Linux: `ethtool eno1 | grep Wake-on` (atteso `g`); renderlo permanente con `nmcli connection modify "Wired connection 1" 802-3-ethernet.wake-on-lan magic`
  * funziona **solo via cavo** (non con il Wi-Fi del punto 16)
* Chi invia il "magic packet": serve un dispositivo acceso nella LAN (es. il portatile a casa: `wol <MAC>`; da fuori casa un dispositivo sempre acceso in tailnet o il router, se lo supporta — da verificare sul Vodafone Station 6).
* Prova: spegnere il NUC, inviare il pacchetto, verificare avvio e sblocco TPM automatico.

## 23. Configurazione Tailscale in OpenTofu

* Obiettivo: come per Cloudflare, la parte "console" di Tailscale come codice (riepilogo attuale: `AGENTS.md` sez. 5, runbook sez. 2).
* Provider ufficiale `tailscale/tailscale`. Candidati:
  * `tailscale_acl`: policy (tagOwners, grants) → import della policy attuale, poi modifiche solo dal codice
  * `tailscale_device_tags` (`tag:server`), `tailscale_device_subnet_routes` (`192.168.1.111/32`), `tailscale_device_key` (scadenza chiave disattivata)
  * Tailscale Services (`svc:cockpit`, `svc:quadletman`): verificare se il provider li supporta; altrimenti restano manuali e documentati
* Restano **fuori** da OpenTofu: i comandi sul nodo (`tailscale up/set/serve`) → runbook sez. 2.
* Dove: cartella `tailscale/` nel repository `cloudflare/` (rinominandolo, es. `infra`) oppure repository separato; stessa impostazione: stato cifrato versionato, hook pre-commit, segreti in `~/.config/…`.
* Credenziali: **OAuth client** Tailscale con soli scope necessari (policy file, devices) invece di una API key personale (che scade dopo al massimo 90 giorni).
* Verifica: dopo l'import `tofu plan` senza modifiche; test di accesso admin/membro come in runbook 2.1.
