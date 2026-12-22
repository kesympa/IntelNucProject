# Progetto torrent — piano di realizzazione

> **Per gli agenti:** SKILL RICHIESTA: superpowers:executing-plans (oppure superpowers:subagent-driven-development), un'attività alla volta. Avanzamento con le caselle `- [ ]`.

**Obiettivo:** chiedere un film o una serie in Seerr e trovarlo in Jellyfin, scaricato solo attraverso CyberGhost.

**Architettura:** un compartment quadletman `torrent` con sei container su una rete interna. qBittorrent non ha una rete propria: usa quella di gluetun. Radarr e Sonarr collegano i file finiti nelle librerie di Jellyfin.

**Tecnologie:** quadletman 0.5.5, Podman rootless 6.2, gluetun, linuxserver/{qbittorrent,prowlarr,radarr,sonarr}, Seerr, Caddy, restic, ntfy.

**Progetto:** [torrent_project.md](torrent_project.md) (approvato il 2026-12-22)

**Chi fa cosa:** **[U]** utente (credenziali e interfacce web), **[A]** agente (comandi, verifiche, documenti).

## Vincoli generali

* Segreti inseriti solo dall'utente; mai stampati, nei documenti, nei commit o in chat.
* Container creati e modificati solo da quadletman, non a mano nelle unit.
* Traffico torrent e ricerche solo via VPN; mai con l'IP di casa.
* Interfacce pubblicate solo su `127.0.0.1`, poi Caddy; nessuna porta nuova in firewalld o sul router.
* Auto update `registry` per tutti i container. Fuso orario `Europe/Rome`.
* 1080p preferita, 720p accettata, niente 4K; max 15 GB a film, 4 GB a episodio; nessun upgrade automatico.
* Una verifica fallita ferma il piano: si corregge o si decide insieme.
* Commit solo locali, mai `git push`.

**Porte host** (`127.0.0.1`): qBittorrent `8090`, Radarr `7878`, Sonarr `8989`, Prowlarr `9696`, Seerr `5055`.

## Situazioni critiche da provare

1. La VPN cade durante un download → il download si ferma, nessun traffico con l'IP di casa (attività 2).
2. Il NUC si spegne a metà download → riprende da solo all'avvio (attività 2).
3. Titolo per bambini senza versione italiana → non viene scaricato nulla (attività 4).
4. Film eliminato da Jellyfin → non viene riscaricato (attività 4).
5. Spazio quasi finito → nessun nuovo download e avviso ntfy (attività 4 e 6).

---

### Attività 1: gluetun collegato a CyberGhost

La parte più incerta: se non passa, il progetto si ferma qui.

**Produce:** compartment `torrent` (utente `qm-torrent`), rete `torrent`, pod `vpn` con nome di rete `gluetun`, container `gluetun`.

> **Esito 2026-12-22:** collegamento riuscito (Zurigo, IP diverso da quello di casa). Emerso durante la prova:
> * serve *Security label disable* su gluetun: SELinux blocca `/dev/net/tun`;
> * i secret vanno salvati da quadletman **senza** la regola sudo temporanea (runbook 4);
> * quadletman 0.5.5 non collega un container alla rete di un altro: si usa un **pod** con soli gluetun e qBittorrent;
> * quadletman aggiunge da solo il nome del container come alias: lasciare **vuoto** il campo degli alias, altrimenti il nome non funziona.

- [x] **1. [U]** Account CyberGhost → sezione dei dispositivi → configurazione manuale per *Router / OpenVPN*. Scegliere un Paese in cui CyberGhost consente il torrent e il protocollo UDP. Conservare utente, password, `client.crt` e `client.key` nel password manager.
- [x] **2. [U]** quadletman → *New* compartment `torrent` → *Networks* → rete `torrent`.
- [x] **3. [U]** *Secrets*: creare `openvpn_user`, `openvpn_password`, `openvpn_clientcrt`, `openvpn_clientkey`. Certificato e chiave completi, dalle righe `BEGIN` a `END`. gluetun li legge da `/run/secrets/<nome>` senza altre variabili.
- [x] **4. [U]** Container `gluetun`:
  * immagine `docker.io/qmcgaw/gluetun:latest`, pod `vpn` (rete `torrent`, alias del pod `gluetun`, porta del pod `127.0.0.1:8090:8090`); nessun alias o porta sul container
  * capability `CAP_NET_ADMIN`, device `/dev/net/tun`, *Security label disable*, i quattro secret
  * variabili: `VPN_SERVICE_PROVIDER=cyberghost`, `SERVER_COUNTRIES=Switzerland`, `HTTPPROXY=on`
- [x] **5. [A]** Verifica del collegamento, senza stampare segreti:
  ```bash
  U=qm-torrent; ID=$(id -u $U); q(){ (cd / && sudo -u $U XDG_RUNTIME_DIR=/run/user/$ID "$@"); }
  q podman logs --tail 40 torrent-gluetun | grep -iE 'initialization sequence|public ip|error|denied'
  q podman exec torrent-gluetun wget -qO- https://ipinfo.io/ip; curl -s https://ipinfo.io/ip
  ```
  Atteso: `Initialization Sequence Completed` e due IP **diversi**.
- [x] **6. [A]** Se compare un rifiuto SELinux su `/dev/net/tun` (`sudo ausearch -m avc -ts recent`): *Security label disable* solo su gluetun, poi ripetere il passo 5. Se fallisce ancora: **fermarsi** e decidere con l'utente.

### Attività 2: qBittorrent dietro la VPN

**Usa:** container `gluetun`. **Produce:** `gluetun:8090` (interfaccia web), categorie `radarr` e `sonarr`, percorso `/data`.

> **Esito prova perdite 2026-12-22:** nessun pacchetto fuori dal server VPN con processo VPN ucciso, gluetun ucciso, gluetun e qBittorrent riavviati; il download riprende da solo. Il controllo (connessione voluta fuori dalla VPN) è stato rilevato.
> * quadletman precompila `Z` nei nuovi *Bind Mounts*: cancellarlo per `/srv/media`.
> * Pod `vpn` con *Exit policy* `continue`: senza, riavviare gluetun chiude il pod e segnala errore (l'auto-update lo scambierebbe per un aggiornamento fallito). Riprovato: riavvio senza errori, nessuna perdita.
> * L'auto-update riavvia l'intero pod (`vpn-pod.service`).
> * `https://torrent.familynet.fyi` già attivo dietro Caddy.

- [x] **1. [A]** Permessi sui media, con copia di quelli attuali:
  ```bash
  sudo sh -c 'getfacl -Rp /srv/media > /root/media-acl-backup-torrent.txt'
  sudo setfacl -R -m u:qm-torrent:rwX,m::rwX /srv/media
  sudo find /srv/media -type d -exec setfacl -m d:u:qm-torrent:rwx {} +
  ```
- [x] **2. [U]** Container `qbittorrent`:
  * immagine `lscr.io/linuxserver/qbittorrent:latest`, pod **`vpn`**, dipendenza (*depends on*) da `gluetun`, nessuna porta propria
  * volume `qbittorrent-config` → `/config`; bind `/srv/media` → `/data` senza `:z`/`:Z`; *Security label disable*
  * variabili `PUID=0`, `PGID=0`, `UMASK=002`, `WEBUI_PORT=8090`
- [x] **3. [A]** Controllare nella unit generata che qBittorrent dipenda da gluetun e si riavvii con lui. Attesi `Requires=` e `After=` su `gluetun.service`.
- [x] **4. [U]** Primo accesso con `ssh -L 8090:127.0.0.1:8090 fedora-srv` → `http://localhost:8090`. La password temporanea è nei log del container in quadletman: cambiarla subito.
- [x] **5. [U]** Impostazioni:
  * *Advanced* → interfaccia di rete **`tun0`**
  * *Downloads*: gestione automatica; percorso `/data/Download/completati`; incompleti in `/data/Download/incompleti`
  * *BitTorrent*: rapporto 1,0 oppure 7 giorni (10080 minuti) → **ferma** il torrent (lo rimuovono poi Radarr/Sonarr)
  * categorie `radarr` e `sonarr`
- [x] **6. [A]** Prova delle perdite. Con un torrent libero (immagine Fedora) in download, contare i pacchetti di `qm-torrent` diretti fuori dal server VPN:
  ```bash
  sudo nft add table inet leaktest
  sudo nft 'add chain inet leaktest out { type filter hook output priority 0; }'
  sudo nft add rule inet leaktest out meta skuid qm-torrent oifname eno1 ip daddr != <IP server VPN> counter log prefix '"LEAK "'
  ```
  Eseguire in sequenza: `podman stop` di gluetun, riavvio di gluetun, riavvio di qBittorrent. Atteso: download fermo a VPN spenta, ripresa da solo dopo, nessuna riga `LEAK` verso altri utenti torrent (ammesse solo le connessioni di avvio di gluetun). Alla fine `sudo nft delete table inet leaktest`.
- [x] **7. [A]** Riavvio del NUC a metà download (chiedere prima all'utente): il download riprende da solo e l'IP è ancora quello della VPN.
- [x] **8. [A]** Il file finito ha gruppo `media`; si modifica da Samba e lo può eliminare `qm-jellyfin`.

### Attività 3: Prowlarr e siti di ricerca

**Usa:** proxy `http://gluetun:8888`. **Produce:** `prowlarr:9696`.

> **Esito 2026-12-22:** cinque siti pubblici, tutti con etichetta `vpn`; quattro superano *Test*, Internet Archive non risponde entro 45 s. A gluetun fermo falliscono tutti; durante le prove a VPN attiva nessun traffico fuori dalla VPN.
> * In Prowlarr non esistono siti italiani pubblici (7 privati, 1 semi-privato). Copertura italiana dei siti generali ancora da valutare (passo 4).

- [x] **1. [U]** Container `prowlarr`: `lscr.io/linuxserver/prowlarr:latest`, rete `torrent`, porta `127.0.0.1:9696:9696`, volume `prowlarr-config` → `/config`.
- [x] **2. [U]** Primo accesso: autenticazione *Forms*, richiesta **sempre**.
- [x] **3. [U]** *Settings → Indexers* → proxy HTTP, host `gluetun`, porta `8888`, etichetta `vpn`.
- [ ] **4. [U]** Aggiungere i siti pubblici scelti, **ognuno con l'etichetta `vpn`**; almeno uno con buona copertura italiana. Limitare a 3–5.
- [x] **5. [A]** Verifica: a gluetun fermo le ricerche falliscono; a gluetun attivo ogni sito supera *Test*. Byparr solo se un sito necessario fallisce per i controlli anti-bot.

### Attività 4: Radarr e Sonarr

**Usa:** `gluetun:8090`, `prowlarr:9696`, `/data`. **Produce:** `radarr:7878`, `sonarr:8989`, profili `Originale` e `Italiano`.

> **2026-12-22:** passi 2 e 3 e collegamento Prowlarr → Radarr/Sonarr inseriti via API (copia dei database precedenti in `/root/{radarr,sonarr,prowlarr}-prima-config-20261222.db`).
> * Limiti di dimensione: Radarr 128 MB/min, Sonarr 91 MB/min; versioni *Proper/Repack* non riscaricate.
> * Usare solo i profili `Originale` e `Italiano`: quelli predefiniti non controllano la lingua.
> * Importati 9 film e 1 serie esistenti, non seguiti; file invariati (elenco precedente in `/root/media-prima-import-20261222.txt`).

- [x] **1. [U]** Container `radarr` e `sonarr`: immagini `lscr.io/linuxserver/…:latest`, rete `torrent`, porte `127.0.0.1:7878:7878` e `127.0.0.1:8989:8989`, volumi `radarr-config`/`sonarr-config` → `/config`; bind `/srv/media` → `/data` senza `:z`/`:Z`; *Security label disable*; `PUID=0`, `PGID=0`, `UMASK=002`. Autenticazione *Forms* sempre richiesta.
- [x] **2. [U]** *Media Management* (opzioni avanzate visibili):
  * rinomina attiva; hard link attivi; spazio minimo `20480` MB; *Unmonitor Deleted* attivo
  * Radarr: cartella `{Movie CleanTitle} ({Release Year})`, file uguale
  * Sonarr: cartella `{Series CleanTitleWithoutYear} ({Series Year})`, stagione `Season {season:00}`, file `{Series CleanTitleWithoutYear} S{season:00}E{episode:00} - {Episode CleanTitle}`
  * cartelle radice: Radarr `/data/Adulti/Film`, `/data/Bestiette/Film`; Sonarr `/data/Adulti/Serie`, `/data/Adulti/Anime`, `/data/Bestiette/Serie`
- [x] **3. [U]** Formati personalizzati, in entrambi: `Audio originale` (lingua *Original*) e `Audio italiano` (lingua *Italian*). Profili con 720p e 1080p, upgrade **disattivato**, punteggio minimo 100:
  * `Originale`: `Audio originale` = 100
  * `Italiano`: `Audio italiano` = 100
  * *Quality Definitions*: limiti equivalenti a 15 GB per 2 ore di film e 4 GB per episodio
- [x] **4. [U]** Client di download: qBittorrent, host `gluetun`, porta `8090`, categorie `radarr`/`sonarr`, rimozione dei completati attiva. In Prowlarr → *Apps*: aggiungere Radarr e Sonarr.
- [x] **5. [U]** Importare i titoli esistenti (*Library Import*), profilo secondo la cartella, **non seguiti** e senza rinominarli.
- [x] **6. [A]** Provare da Radarr il percorso verso Jellyfin: `curl -s -o /dev/null -w '%{http_code}' https://jellyfin.familynet.fyi`. Senza modifiche fallisce (provato): in entrambi i container *Custom Hosts* = `jellyfin.familynet.fyi:169.254.1.2` (indirizzo fisso di Podman per il NUC; quadletman non accetta `host-gateway`). Atteso `302`.
- [x] **7. [U]** Jellyfin → *Dashboard → API Keys* → chiave `arr`. In Radarr e Sonarr → *Connect*: **Emby / Jellyfin** (aggiornamento libreria attivo; percorso `/data` → `/media`) e **ntfy** con un argomento nuovo, per importazione e problemi di salute.
- [ ] **8. [U+A]** Prove, con titoli scelti dall'utente:
  * film per adulti e una stagione di una serie: nome corretto, visibili solo ad `Adulti`, notifica ricevuta quando il titolo è già in Jellyfin
  * titolo per bambini: audio italiano, visibile solo a `Bestiette`
  * titolo per bambini senza versione italiana: **nessun download**
  * hard link: `stat -c %h <file>` = 2; `du -sh /srv/media` conta il file una volta sola
  * film eliminato da Jellyfin: non più seguito in Radarr, nessun nuovo download
  * spazio minimo portato temporaneamente sopra lo spazio libero: nuovo download rifiutato; poi ripristinare `20480`

### Attività 5: Seerr e indirizzi

**Usa:** tutti i servizi precedenti.

- [ ] **1. [U]** Container `seerr`: `ghcr.io/seerr-team/seerr:latest`, rete `torrent`, porta `127.0.0.1:5055:5055`, volume `seerr-config` → `/app/config`, *init* attivo. Il processo usa l'UID 1000 del container: se non può scrivere, correggere il proprietario del volume da quadletman.
- [ ] **2. [U]** Configurazione: accesso con `Admin` di Jellyfin su `https://jellyfin.familynet.fyi`; librerie sincronizzate; Radarr `radarr:7878` e Sonarr `sonarr:8989`, predefiniti `Originale` + `/data/Adulti/Film` e `/data/Adulti/Serie`, cartella anime `/data/Adulti/Anime`.
- [ ] **3. [U]** Importare solo l'utente `Adulti`; disattivare l'accesso automatico dei nuovi utenti Jellyfin; dare ad `Adulti` l'approvazione automatica e la scelta avanzata della richiesta, se presente.
- [ ] **4. [U+A]** Verificare che nella richiesta si scelgano cartella e profilo. Se non è possibile: titoli per bambini solo da Radarr/Sonarr, annotarlo nel runbook.
- [ ] **5. [U]** Caddyfile (procedura runbook 5.4): blocchi `torrent`→`8090`, `prowlarr`→`9696`, `radarr`→`7878`, `sonarr`→`8989`, `seerr`→`5055`. `caddy validate`, poi riavvio.
- [ ] **6. [A]** Ogni indirizzo `https://<nome>.familynet.fyi` mostra un login e non i dati; `Bestiette` non entra in Seerr; Jellyfin e Cockpit rispondono ancora.
- [ ] **7. [U]** Prova completa dal telefono: richiesta in Seerr → notifica → visione in TV. Durante un altro download, la riproduzione resta fluida.

### Attività 6: backup, controlli, documentazione

**Modifica:** `/usr/local/sbin/homelab-backup`, `/usr/local/sbin/homelab-healthcheck`, `/etc/restic/exclude.txt` (copia degli originali in `/root` prima); `Docs/`.

- [ ] **1. [A]** `homelab-backup`: aggiungere `snap` per i database di Radarr, Sonarr, Prowlarr e Seerr, solo se esistono; escludere i database in uso, `MediaCover` e i log.
- [ ] **2. [A]** Backup manuale: atteso `Result=success`; `restic ls latest` mostra i quattro database; le copie superano `pragma integrity_check`; dimensione su R2 ancora sotto 5 GB.
- [ ] **3. [A]** `homelab-healthcheck`: un controllo nuovo (lo spazio è già coperto da `homelab-spazio`, runbook 13): (8) se il compartment è attivo, IP di qBittorrent uguale a quello di casa oppure non leggibile. Provarlo con gluetun fermo: la notifica arriva; poi `OK`.
- [ ] **4. [A]** Attivare `podman-auto-update.timer` per `qm-torrent` (runbook 5.4). Forzare un aggiornamento o un riavvio di gluetun: qBittorrent torna in rete da solo.
- [ ] **5. [A]** Documenti: nuova sezione del runbook *Compartment `torrent`*; aggiornare 5.3, 5.4 (porte), 9.2 (nomi), 12, 13; `ADR-006` con opzioni e decisione; chiudere l'open point 1; aggiornare `AGENTS.md`. Commit in `Docs/`.

---

## Ritorno indietro

```bash
sudo find /srv/media -user qm-torrent -exec chown michaela:media {} +
```
Poi: togliere i cinque blocchi dal Caddyfile, eliminare il compartment `torrent` da quadletman, `sudo setfacl -R -x u:qm-torrent,d:u:qm-torrent /srv/media`, ripristinare gli script dalle copie in `/root`, revocare la chiave API `arr` in Jellyfin e la configurazione in CyberGhost.
