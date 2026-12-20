# Problemi di sicurezza e affidabilità — Home-Lab Intel NUC

Origine: revisioni indipendenti del 2026-12-19 (sola lettura, senza `sudo`): S1–S16 revisione generale, S17–S22 revisione del design di rete con confronto best practice.
Gestione: ogni voce si discute insieme; una volta risolta (o accettata) si **rimuove** da questo file e si aggiorna il runbook. Quando il file è vuoto si chiude il punto aperto collegato in [open_points.md](open_points.md).

| ID | Gravità | Problema |
|---|---|---|
| S4 | 🟠 Media | Cockpit esposto a tutta la LAN tramite Caddy |
| S5 | 🟠 Media | quadletman beta dal canale *unstable*, aggiornato in automatico, con privilegi root |
| S6 | 🟠 Media | `/srv/media` sullo stesso filesystem di sistema |
| S7 | 🟠 Media | Nessun avviso in caso di errori (aggiornamenti, certificati, rebuild) |
| S8 | 🟠 Media | Jellyfin non confinato da SELinux (`spc_t`) con accesso in scrittura ai media |
| S9 | 🟢 Bassa | `quadletman.db` leggibile da tutti gli utenti locali |
| S10 | 🟢 Bassa | NetBIOS (`nmb`, porte 137–139) attivo e non necessario |
| S11 | 🟢 Bassa | Servizi desktop residui (Bluetooth, Wi-Fi, ModemManager, LLMNR) |
| S12 | 🟢 Bassa | Pacchetti host non usati (RPM Fusion, `intel-media-driver`, `libva-utils`) |
| S13 | 🟢 Bassa | Caddy senza HSTS/header di sicurezza; Caddyfile non formattato |
| S14 | 🟢 Bassa | Porte 53–1023 utilizzabili da qualsiasi utente locale |
| S15 | ⚪ Info | quadletman riempie il journal di messaggi `sudo`/`pam_systemd` |
| S16 | 🟢 Bassa | Sblocco TPM legato solo a PCR 7 |
| S18 | 🟢 Bassa | Cockpit in ascolto su tutte le interfacce (`*:9090`) |
| S19 | 🟢 Bassa | `tailscale0` senza zona firewalld esplicita |
| S20 | 🟢 Bassa | Nessun record CAA; token Cloudflare con accesso a tutta la zona |
| S21 | 🟢 Bassa | Caddy `Network=host` raggiunge i servizi di amministrazione su loopback |
| S22 | 🟢 Bassa | `ip_nonlocal_bind=1` globale |

---

## S4 — Cockpit esposto a tutta la LAN tramite Caddy
* **Evidenza:** `https://cockpit.familynet.fyi` → 200, login con password per `michaela` (gruppo `wheel`).
* **Rischio:** qualsiasi dispositivo della LAN (ospiti, TV, IoT) arriva alla pagina di login di un account amministratore.
* **Correzione (da decidere):** togliere `@cockpit` dal Caddyfile (resta `https://cockpit.burro-tarpon.ts.net`), oppure limitarlo con `remote_ip` agli IP dei propri dispositivi. Nota: la policy Tailscale (network_findings N3) non può filtrarlo (stessa porta 443 di Jellyfin).

## S5 — quadletman beta dal canale *unstable*
* **Evidenza:** `quadletman-0.5.5-0.beta.1.fc42`; `/etc/yum.repos.d/quadletman.repo` → `.../packages/unstable/rpm/` (GPG attivo); `dnf5-automatic` applica tutti gli aggiornamenti; nel journal `sudo -u michaela sudo -S -- …` (escalation a root con la password dell'utente loggato); processo `unconfined_service_t`.
* **Rischio:** un aggiornamento beta difettoso o compromesso viene installato in automatico su un componente con accesso root.
* **Correzione:** escludere quadletman da `dnf5-automatic` e aggiornarlo a mano, oppure passare a un canale stabile quando disponibile; documentare le regole in `/etc/sudoers.d/quadletman`.

## S6 — `/srv/media` sullo stesso filesystem di sistema
* **Evidenza:** `df` → unico filesystem `/` (236G, XFS); `/srv/media` ne fa parte.
* **Rischio:** un download (torrent) o una copia grande riempie `/` → si fermano journal, Podman e tutti i servizi.
* **Correzione (da decidere, prima del torrent):** disco esterno dedicato ai media, oppure limite di spazio (quota di progetto XFS — richiede opzione `prjquota` e riavvio — o limite nel client torrent). XFS non si può ridurre: nuovo LV solo con spazio libero altrove.

## S7 — Nessun avviso in caso di errori
* **Evidenza:** `/etc/dnf/automatic.conf` → `emit_via = stdio`; nessun controllo su rinnovo certificati, rollback di `podman auto-update`, fallimento di `caddy-rebuild`.
* **Rischio:** i problemi si scoprono solo quando un servizio non funziona.
* **Correzione:** notifiche email o ntfy (emitter `dnf5-automatic`, `OnFailure=` sulle unità, webhook di quadletman).

## S8 — Jellyfin non confinato da SELinux
* **Evidenza:** `ps -eZ` → `spc_t … jellyfin` (`SecurityLabelDisable=true`); `/srv/media` montato in lettura/scrittura.
* **Rischio:** se Jellyfin viene compromesso può modificare/cancellare i media (resta comunque rootless).
* **Correzione:** mount `/srv/media` in sola lettura (open point 7).

## S9 — `quadletman.db` leggibile da tutti
* **Evidenza:** `/var/lib/quadletman/quadletman.db` e `-wal` → `-rw-r--r--`.
* **Rischio:** oggi nessun segreto, ma variabili d'ambiente future (es. credenziali VPN/torrent) sarebbero leggibili da ogni utente locale.
* **Correzione:** `sudo chmod 640 /var/lib/quadletman/quadletman.db*` (verificare che quadletman non lo ripristini).

## S10 — NetBIOS attivo
* **Evidenza:** `nmb` abilitato; porte 137/138/139 in ascolto; 139 raggiungibile dalla LAN (il servizio firewalld `samba` apre 137–139 e 445).
* **Rischio:** superficie inutile; con SMB2+ e nomi DNS non serve.
* **Correzione:** `sudo systemctl disable --now nmb`; firewall solo `445/tcp`; valutare `server min protocol = SMB3` e `smb encrypt = desired`.

## S11 — Servizi desktop residui
* **Evidenza:** `bluetooth`, `ModemManager` abilitati; radio Wi-Fi attiva (`wlp1s0` down); LLMNR su `0.0.0.0:5355` (bloccato dal firewall).
* **Correzione:** `sudo systemctl disable --now bluetooth ModemManager`; `nmcli radio wifi off`; `LLMNR=no` in `/etc/systemd/resolved.conf.d/`.

## S12 — Pacchetti host non usati
* **Evidenza:** repo `rpmfusion-nonfree` attivo; `intel-media-driver`, `libva-utils` installati sull'host; Jellyfin usa i driver interni all'immagine.
* **Correzione (da decidere):** rimuovere pacchetti e repository, oppure documentarne il motivo.

## S13 — Caddy senza HSTS/header di sicurezza
* **Evidenza:** risposte con solo `alt-svc`/`via`; log Caddy "Caddyfile input is not formatted".
* **Correzione:** `header Strict-Transport-Security "max-age=31536000"` (+ `X-Content-Type-Options nosniff`, `Referrer-Policy`) nel blocco `*.familynet.fyi`; `caddy fmt --overwrite`.

## S14 — Porte 53–1023 utilizzabili da qualsiasi utente
* **Evidenza:** `net.ipv4.ip_unprivileged_port_start=53`.
* **Rischio:** se Caddy è fermo, un altro utente/container locale potrebbe occupare 80/443.
* **Correzione:** compromesso accettato per Caddy/AdGuard rootless → documentarlo nel runbook (1.3).

## S15 — Rumore nel journal da quadletman
* **Evidenza:** ~4 chiamate `sudo` al minuto con sessione browser aperta → avvisi `pam_systemd`.
* **Correzione:** nessuna richiesta; solo da sapere (chiudere la scheda di quadletman quando non serve).

## S16 — Sblocco TPM solo PCR 7
* **Evidenza:** runbook 1.1 (`tpm2-pcrs=7`; `/etc/crypttab` non verificato senza root); Secure Boot attivo.
* **Rischio:** con accesso fisico, avviando altro supporto firmato, la chiave può essere ottenuta.
* **Correzione (da decidere):** aggiungere PIN TPM (`systemd-cryptenroll --tpm2-with-pin=yes`) o PCR aggiuntivi; oppure accettare il compromesso (sblocco senza intervento).

## S18 — Cockpit in ascolto su tutte le interfacce
* **Evidenza:** `ss` → `*:9090`; `cockpit.socket` senza drop-in. Oggi bloccato solo dal firewall.
* **Correzione:** drop-in `/etc/systemd/system/cockpit.socket.d/listen.conf` con `[Socket]` / `ListenStream=` / `ListenStream=127.0.0.1:9090` (Caddy e Tailscale Service usano già loopback).

## S19 — `tailscale0` senza zona firewalld esplicita
* **Evidenza:** `firewall-cmd --get-active-zones` → solo `FedoraServer: eno1`; `tailscale0` ricade implicitamente nella zona di default (filtraggio oggi coerente: 22/80/443/139/445 aperti, il resto chiuso).
* **Rischio:** un cambio della zona di default allargherebbe silenziosamente l'accesso dalla tailnet.
* **Correzione:** assegnare `tailscale0` a una zona esplicita (`FedoraServer` o zona dedicata `tailnet` con solo 22/443/445); non usare `trusted`.

## S20 — Nessun record CAA; token con accesso a tutta la zona
* **Evidenza:** `dig CAA familynet.fyi` → vuoto. Il token Cloudflare può modificare ogni record di `familynet.fyi`.
* **Correzione:** su Cloudflare record `CAA 0 issue "letsencrypt.org; validationmethods=dns-01"`. Opzionale: delegare `_acme-challenge` (CNAME) a una zona separata e dare a Caddy un token solo per quella (`dns_challenge_override_domain`).
* Fonti: https://letsencrypt.org/docs/caa/ · https://github.com/caddy-dns/cloudflare

## S21 — Caddy `Network=host` raggiunge i servizi di amministrazione
* **Evidenza:** Caddy con `Network=host`; quadletman (`127.0.0.1:8080`, con escalation a root) e Cockpit (`9090`) su loopback.
* **Rischio:** un Caddy compromesso può raggiungere le interfacce di amministrazione.
* **Correzione (da decidere):** accettare e documentare; oppure Caddy su `pasta` con porte 80/443 pubblicate e backend via `host.containers.internal` (più complesso).
* Fonte: https://docs.podman.io/en/latest/markdown/podman-run.1.html (`--network host`)

## S22 — `ip_nonlocal_bind=1` globale
* **Evidenza:** `/etc/sysctl.d/99-rootless-ports.conf`.
* **Rischio:** basso; impostazione di sistema usata solo per il bind DNS di AdGuard al boot.
* **Correzione:** se AdGuard viene rimosso (open point 3) si toglie; se resta, rimuoverla e affidarsi a `Restart=always` del container, verificando dopo un riavvio.
