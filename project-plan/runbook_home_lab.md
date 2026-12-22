# Runbook Home-Lab — Intel NUC (Fedora Server)

Ultimo aggiornamento: 2026-12-20 · Attività da fare: [open_points.md](open_points.md) · Problemi di sicurezza aperti: [security_issues.md](security_issues.md) · Rete: [network_findings.md](network_findings.md) · Decisioni: [ADR-001](../adr/ADR-001-dns-record-pubblico.md), [ADR-002](../adr/ADR-002-topologia-rete.md), [ADR-003](../adr/ADR-003-backup-restic-r2.md), [ADR-004](../adr/ADR-004-accesso-interfacce-amministrazione.md)

## 0. Panoramica

| Componente | Dove gira | Accesso |
|---|---|---|
| Fedora Server 45 | host (NUC7i5DNKPC, hostname `INTEL-NUC`) | `ssh fedora-srv` (`192.168.11.111`, LAN e via subnet route) · `ssh michaela@intel-nuc` (IP Tailscale, solo admin) · terminale Cockpit |
| Cockpit | nativo (host) | `https://cockpit.familynet.fyi` · Tailscale `https://cockpit.burro-tarpon.ts.net` |
| quadletman 0.5.5 beta | nativo (host, `127.0.0.1:8080`) | Tailscale `https://quadletman.burro-tarpon.ts.net` |
| Tailscale | nativo (host) | IP `100.65.136.68`, tag `tag:server`, subnet router `192.168.11.111/32` (solo il NUC) |
| Samba | nativo (host) | `smb://smb.familynet.fyi/media` |
| Caddy | compartment rootless `caddy` (`qm-caddy`) | porte host 80/443 |
| Jellyfin | compartment rootless `jellyfin` (`qm-jellyfin`) | `https://jellyfin.familynet.fyi` |

Regola: sull'host solo servizi di sistema (Cockpit, quadletman, Tailscale, Samba). Ogni altro servizio = container Podman rootless in un compartment quadletman. Nessun container rootful (`/etc/containers/systemd/` vuota).

Rete: `192.168.11.111` statico su `eno1`, gateway/DNS router `192.168.11.1`.

### 0.1 Schema di rete

```text
                    Cloudflare DNS (pubblico)              Tailscale (tailnet burro-tarpon.ts.net)
                    *.familynet.fyi  A  192.168.11.111     route 192.168.11.111/32 via intel-nuc
                    _acme-challenge  TXT (solo Caddy)      svc:cockpit · svc:quadletman (VIP propri)
                               │                                        │
     ┌─────────────────────────┴───────────┐        ┌───────────────────┴────────────────────┐
     │ CASA (LAN 192.168.11.0/24)          │        │ FUORI CASA (Tailscale attivo)          │
     │ client → 192.168.11.111 diretto     │        │ client → tunnel WireGuard → intel-nuc  │
     └─────────────────────────┬───────────┘        └───────────────────┬────────────────────┘
                               └──────────────────┬─────────────────────┘
                                                  ▼
 ┌──────────────────────── NUC  192.168.11.111 (eno1) · 100.65.136.68 (tailscale0) ───────────────────────┐
 │ firewalld FedoraServer: 22 ssh · 80 http · 443 https/http3 · 445/tcp samba                              │
 │                                                                                                         │
 │ :80/:443  Caddy (qm-caddy, Network=host, cert *.familynet.fyi)                                          │
 │    ├─ jellyfin.familynet.fyi ──► 127.0.0.1:8096 ─pasta─► Jellyfin   (qm-jellyfin)                       │
 │    ├─ cockpit.familynet.fyi  ──► https://127.0.0.1:9090 ─► Cockpit (host)                               │
 │    └─ altri nomi             ──► connessione chiusa                                                     │
 │                                                                                                         │
 │ Tailscale Services (indipendenti da Caddy, solo tailnet)                                                │
 │    ├─ https://cockpit.burro-tarpon.ts.net    ──► https://127.0.0.1:9090  Cockpit                        │
 │    └─ https://quadletman.burro-tarpon.ts.net ──► http://127.0.0.1:8080   quadletman                     │
 │                                                                                                         │
 │ :445  Samba  smb://smb.familynet.fyi/media                                                              │
 │ :22   OpenSSH (solo chiave)  LAN · subnet route · IP Tailscale (solo admin, policy 2.1)                 │
 └─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

| Indirizzo | Da casa senza Tailscale | Da fuori con Tailscale |
|---|---|---|
| `https://jellyfin.familynet.fyi` | ✅ | ✅ (subnet route) |
| `https://cockpit.familynet.fyi` | ✅ | ✅ (subnet route) |
| `smb://smb.familynet.fyi/media` | ✅ | ✅ (subnet route) |
| `https://cockpit.burro-tarpon.ts.net` | ❌ (serve Tailscale) | ✅ |
| `https://quadletman.burro-tarpon.ts.net` | ❌ (serve Tailscale) | ✅ |
| `ssh fedora-srv` (192.168.11.111) | ✅ | ✅ (subnet route) |
| `ssh michaela@intel-nuc` (`100.65.136.68`) | ❌ | ✅ (solo admin) |

---

## 1. Host

### 1.1 Disco cifrato con sblocco TPM
`/etc/crypttab`:
```text
luks-94506fd1-... UUID=94506fd1-... none discard,x-initrd.attach,tpm2-device=auto,tpm2-pcrs=7
```
Backup header LUKS: `Other/IntelNUCLurkBackup/luks-header-nvme0n1p3.img` (custodire offline).

Sblocco legato solo a PCR 7 (stato Secure Boot), senza PIN: compromesso accettato (2026-12-21, ex S16) per avviare il server senza intervento. Con accesso fisico e un supporto avviabile firmato la chiave potrebbe essere estratta. Alternative non adottate: PIN TPM (`systemd-cryptenroll --tpm2-with-pin=yes`, richiede tastiera a ogni avvio) o PCR aggiuntivi (si rompono con gli aggiornamenti automatici del kernel).

### 1.2 SSH
`/etc/ssh/sshd_config.d/`: `PubkeyAuthentication yes`, `PasswordAuthentication no`, `PermitRootLogin no`.

Client (`~/.ssh/config`):
```text
Host fedora-srv
    HostName 192.168.11.111
    User michaela
    IdentityFile ~/.ssh/id_ed25519_nuc_server
    IdentitiesOnly yes
```

### 1.3 sysctl
`/etc/sysctl.d/99-rootless-ports.conf` — container rootless possono usare porte ≥ 80 (Caddy 80/443):
```ini
net.ipv4.ip_unprivileged_port_start=80
```
`/etc/sysctl.d/99-tailscale.conf` — necessario per il subnet router:
```ini
net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1
```
Applicare: `sudo sysctl --system`

Nota: con `ip_unprivileged_port_start=80` qualsiasi utente locale può aprire porte 80–1023 (es. occupare 80/443 se Caddy è fermo). Compromesso accettato (2026-12-21, ex S14) per Caddy rootless.

### 1.4 Firewall (zona `FedoraServer`: `eno1`, `tailscale0`, Wi-Fi `home-wifi`)
```bash
sudo firewall-cmd --permanent --zone=FedoraServer --add-service={http,https,http3,ssh}
sudo firewall-cmd --permanent --zone=FedoraServer --add-port=445/tcp     # Samba solo SMB diretto (niente NetBIOS 137–139)
sudo firewall-cmd --permanent --zone=FedoraServer --remove-service=cockpit   # Cockpit solo via Caddy / Tailscale Service (127.0.0.1)
sudo firewall-cmd --reload
sudo firewall-cmd --zone=FedoraServer --list-services
```
Servizio firewalld `samba` non usato (aprirebbe anche 137–139 NetBIOS).
`tailscale0` assegnata esplicitamente alla zona `FedoraServer` (stesse porte di `eno1`; ex S19):
```bash
sudo firewall-cmd --permanent --zone=FedoraServer --add-interface=tailscale0 && sudo firewall-cmd --reload
```

### 1.5 DNS dell'host
`systemd-resolved` resta di default (stub su `127.0.0.53`/`127.0.0.54`).

### 1.6 Software host aggiuntivo
* Nessun repository di terze parti oltre a `quadletman` e `tailscale`. Rimossi il 2026-12-21 (ex S12): `intel-media-driver`, `libva-utils`, `rpmfusion-nonfree-release` + dipendenze inutilizzate (~200 MB). La transcodifica Quick Sync usa driver `iHD` e `ffmpeg` **interni all'immagine Jellyfin**; l'host fornisce solo kernel `i915`, firmware e `/dev/dri/renderD128`. Diagnostica: `vainfo` dentro il container (sez. 6).
* Disattivati (2026-12-21, ex S11):
  ```bash
  sudo systemctl disable --now bluetooth ModemManager
  sudo rfkill block bluetooth
  printf '[Resolve]\nLLMNR=no\n' | sudo tee /etc/systemd/resolved.conf.d/no-llmnr.conf && sudo systemctl restart systemd-resolved
  ```
  Wi-Fi (`wlp1s0`) lasciato attivo ma non connesso: riserva se il NUC viene spostato.

### 1.7 Rete: cavo (attivo) e Wi-Fi (riserva)
* Cavo: profilo `Wired connection 1` su `eno1`, IP statico `192.168.11.111/24`, gateway/DNS `192.168.11.1`, zona `FedoraServer` (`nmcli connection modify "Wired connection 1" connection.zone FedoraServer`).
* Wi-Fi `wlp1s0` (Intel AC): radio attiva, nessuna connessione. Risparmio energetico Wi-Fi disattivato per tutti i profili: `/etc/NetworkManager/conf.d/wifi-powersave-off.conf` (`wifi.powersave = 2`).
* Passaggio al Wi-Fi mantenendo lo **stesso IP** (record Cloudflare, route Tailscale `/32` e `ssh fedora-srv` non cambiano) con `/usr/local/sbin/homelab-wifi`:
  ```bash
  sudo homelab-wifi prepare "<SSID>"   # crea il profilo home-wifi (IP 192.168.11.111, zona FedoraServer), chiede la password, non si connette
  sudo homelab-wifi switch             # cavo giù, Wi-Fi su; se il router non risponde entro 90 s torna al cavo da solo
  sudo homelab-wifi wired              # torna al cavo
  sudo homelab-wifi status
  journalctl -t homelab-wifi           # esito
  ```
* Mai cavo e Wi-Fi attivi insieme (stesso IP): lo script lascia sempre attivo un solo profilo.
* La password Wi-Fi è in `/etc/NetworkManager/system-connections/home-wifi.nmconnection` (root, 0600), inclusa nel backup cifrato.

### 1.8 Accensione a distanza (Wake-on-LAN con Alexa) — 2026-12-22
Il NUC non è acceso 24/7: si accende a voce o dall'app Alexa, anche da fuori casa.

**Come funziona**
```
"Alexa, accendi Server Nuc" / app Alexa → cloud Amazon → skill WOA → Echo di casa → magic packet → NUC (eno1) si accende
```
* Il pacchetto lo invia l'**Echo**, che è nella stessa LAN: nessuna porta aperta sul router, nessun problema con il CGNAT. Echo e router devono essere accesi.
* Tailscale da solo non basta: a NUC spento è spento anche lui, e il magic packet non esce dalla LAN.
* Dopo l'avvio il disco si sblocca da solo (TPM, 1.1) e i servizi ripartono.
* Solo accensione. Spegnimento: Cockpit oppure `ssh -t fedora-srv sudo poweroff`.

**Configurazione**
* BIOS (F2 → *Power*): *Wake on LAN from S4/S5* = *Power On - Normal Boot*, *Deep S4/S5* disattivato, *After Power Failure* = *Power On* (dopo un blackout il NUC riparte da solo: il Wake-on-LAN potrebbe non funzionare). Non toccare Secure Boot (sblocco TPM).
* Linux: nessuna modifica, `eno1` è già pronta. Verifica: `sudo ethtool eno1 | grep Wake-on` → `Wake-on: g`.
* Skill Alexa **WOA - Wake on LAN**, collegata con lo stesso account Amazon dell'Echo; computer aggiunto su https://ccccri.github.io/woa/setup.html: nome `Server Nuc`, MAC di `eno1` (`54:b2:03:1c:d5:e7`).
* Funziona **solo via cavo**: non con il NUC su Wi-Fi (1.7).

**Perché questa skill**

| Opzione | Esito |
|---|---|
| **WOA** (scelta) | gratuita, open source; basta il MAC, niente software sul NUC; funziona da fuori casa |
| RemoteRelay (ex WOLSkill) | il sito non permette di aggiungere un computer a mano, propone solo la sua app |
| SayBoot, PC Agent | richiedono un'app per Windows (PC Agent anche macOS) |
| Wake on Voice | da fuori casa solo a pagamento e con un dispositivo sempre acceso |
| Raspberry Pi con Tailscale | valido e senza Amazon, ma è un dispositivo in più da mantenere: riserva |

* Limite accettato: WOA è il progetto di una sola persona, può smettere di funzionare. Conserva un ID Amazon anonimo, nome e MAC del computer; può solo accendere il NUC. Codice: https://github.com/ccccri/woa (si può pubblicare una copia propria).

**Se non si accende**: provare un'app Wake-on-LAN dal telefono sul Wi-Fi di casa (MAC sopra, broadcast `192.168.11.255`, porta `9`). Se funziona, il problema è la skill o l'Echo; altrimenti BIOS, cavo o alimentazione.

Verificato 2026-12-22: acceso a voce in casa e dall'app Alexa in rete mobile; dopo l'avvio nessun servizio fallito, healthcheck, Jellyfin e Cockpit OK.

---

## 2. Tailscale

> ℹ️ **Perché Tailscale**: la linea di casa non ha un IP pubblico statico ed è dietro CGNAT, quindi una VPN classica (sul router o WireGuard sul NUC) non sarebbe raggiungibile da fuori, nemmeno con il DDNS. Tailscale si collega dall'interno verso l'esterno: nessun IP pubblico e nessuna porta aperta sul router.

```bash
sudo dnf install -y tailscale
sudo systemctl enable --now tailscaled
sudo tailscale up --hostname=intel-nuc
sudo tailscale set --ssh=false --accept-risk=lose-ssh      # Tailscale SSH disattivato: la porta 22 resta a sshd (chiave), filtrata dalla policy
sudo tailscale set --advertise-routes=192.168.11.111/32  # subnet router solo verso il NUC (non tutta la LAN)
```
Nella console admin Tailscale → Machines → `intel-nuc` → *Edit route settings* → approvare `192.168.11.111/32` (opzionale: *Disable key expiry*).

Client:
* Linux: `sudo tailscale set --accept-routes` — nota: anche in casa il traffico verso `192.168.11.111` passa da `tailscale0` (route in table 52), quindi cifrato via WireGuard sulla LAN (accettato, network_findings N5).
* Windows/macOS/iOS/Android: route accettate di default.
* In casa, con Tailscale spento (`tailscale down`) o `--accept-routes=false`, il traffico verso il NUC va direttamente in LAN (accettato anche con Tailscale acceso: costo minimo).

### 2.1 Tag del server e policy
Gestione come codice (2026-12-22, ex open point 23): cartella `tailscale/` del repository `OpenTofu` (provider `tailscale/tailscale` 0.30). Comprende policy, tag, chiave senza scadenza e route approvata di `intel-nuc`, definizione dei Services. Si modifica lì (`tofu plan` → `tofu apply`, commit dello stato cifrato), **non dalla console**: l'apply sovrascrive l'intera policy.
* Segreti in `~/.config/tailscale-tofu/env` sul portatile (OAuth client dedicato, passphrase dello stato nel password manager); scope nel `README.md` della cartella.
* Restano manuali i comandi sul nodo (`tailscale up/set/serve`).

Regole principali (testo completo in `policy.hujson`, che contiene anche la regola `ssh` predefinita verso i propri dispositivi):
```json
"tagOwners": { "tag:server": ["autogroup:admin"] },
"grants": [
  // Admin: tutto, compresi i Tailscale Services
  {"src": ["autogroup:admin"], "dst": ["*"], "ip": ["*"]},
  {"src": ["autogroup:admin"], "dst": ["svc:quadletman", "svc:cockpit"], "ip": ["tcp:443"]},
  // Membri: tra i propri dispositivi
  {"src": ["autogroup:member"], "dst": ["autogroup:self"], "ip": ["*"]},
  // Membri: servizi del NUC, senza SSH né quadletman
  {"src": ["autogroup:member"], "dst": ["tag:server", "192.168.11.111/32"], "ip": ["tcp:80", "tcp:443", "udp:443", "tcp:445"]},
  {"src": ["autogroup:member"], "dst": ["svc:cockpit"], "ip": ["tcp:443"]}
],
```
* SSH e quadletman solo per gli admin; nessun altro deve avere ruolo *Admin*. Cockpit via Caddy (`cockpit.familynet.fyi`) resta raggiungibile da tutti i membri (stessa porta 443 di Jellyfin), con login.
Machines → `intel-nuc` → *Edit ACL tags* → `tag:server`.
* Nodo taggato: chiave senza scadenza, non più "di proprietà" dell'utente.
* Tailscale SSH disattivato: SSH sull'IP Tailscale va a `sshd` (solo chiave) ed è consentito dalla policy solo agli admin.
* Route `192.168.11.111/32`: approvata nella console (dopo il tag ricontrollare in *Edit route settings*).

### 2.2 Tailscale Services (accesso indipendente da Caddy)
Console → *Services* → *Define a Service*: `cockpit` e `quadletman`, endpoint `tcp:443`.
```bash
sudo tailscale serve --service=svc:cockpit    --https=443 https+insecure://127.0.0.1:9090
sudo tailscale serve --service=svc:quadletman --https=443 http://127.0.0.1:8080
sudo tailscale serve status
```
Console → *Services* → `cockpit` / `quadletman` → approvare `intel-nuc` come host.

| URL | Destinazione |
|---|---|
| `https://cockpit.burro-tarpon.ts.net` | Cockpit (`127.0.0.1:9090`, TLS) |
| `https://quadletman.burro-tarpon.ts.net` | quadletman (`127.0.0.1:8080`) |

Ogni Service ha un proprio IP Tailscale (VIP): nessun conflitto con Caddy sulla 443 dell'host.

---

## 3. Nomi e HTTPS (dominio `familynet.fyi`)

Record DNS su Cloudflare (proxy **disattivato**, nuvola grigia):

| Tipo | Nome | Valore |
|---|---|---|
| A | `*` | `192.168.11.111` |

* In casa: il nome risolve a `192.168.11.111` → raggiunto direttamente, senza Tailscale.
* Fuori casa: stesso nome → `192.168.11.111` instradato via Tailscale (subnet router).
* Nessuna voce in `/etc/hosts` sui client.
* Se in LAN il nome non risolve: nel router disattivare/derogare la "DNS rebind protection" per `familynet.fyi`.

> ℹ️ **Subnet di casa `192.168.11.0/24`** (dal 2026-12-22, prima `192.168.1.0/24`): scelta poco comune per evitare conflitti con le reti esterne. Se una rete fuori casa usasse proprio `192.168.11.111`, usare gli indirizzi Tailscale (`https://cockpit.burro-tarpon.ts.net`, `https://quadletman.burro-tarpon.ts.net`). Per cambiarla di nuovo: [cambio-subnet.md](../runbook/cambio-subnet.md).

> ℹ️ **IP privato nel DNS pubblico.** Il record `*` → `192.168.11.111` è pubblico (rivela solo la subnet di casa; accettato). Router o reti ospiti con *DNS rebind protection* possono scartare la risposta: `*.familynet.fyi` non risolve → aggiungere un'eccezione per `familynet.fyi` su quel router, oppure usare gli indirizzi `*.burro-tarpon.ts.net`. Il router di casa attuale non lo blocca.

Record CAA (2026-12-21, ex S20): `familynet.fyi CAA 0 issue "letsencrypt.org"` e `0 issuewild "letsencrypt.org"`. Cloudflare aggiunge automaticamente i CA del proprio Universal SSL (DigiCert, Google, SSL.com, Sectigo): normale. Verifica: `dig +short CAA familynet.fyi`.

Anti-spoofing email (2026-12-21; il dominio non invia né riceve email):

| Tipo | Nome | Contenuto |
|---|---|---|
| TXT | `@` | `v=spf1 -all` |
| TXT | `_dmarc` | `v=DMARC1; p=reject; sp=reject; adkim=s; aspf=s` |
| MX | `@` | `.` priorità `0` (null MX, RFC 7505) |

`sp=reject` copre anche i sottodomini creati dal wildcard. Verifica: `dig +short TXT familynet.fyi`, `dig +short TXT _dmarc.familynet.fyi`, `dig +short MX familynet.fyi`.

Gestione come codice (2026-12-21, ex open point 11): cartella `cloudflare/` del repository `OpenTofu` (OpenTofu 1.13 + provider `cloudflare/cloudflare` 5.30) con i 6 record DNS sopra, il bucket R2 `familynet-backup` e l'avviso di spesa. Le modifiche ai record si fanno nel codice (`tofu plan` → `tofu apply`), non dalla dashboard.
* Segreti in `~/.config/cloudflare-tofu/env` sul portatile (token API `opentofu`: Zone Read + DNS Edit su `familynet.fyi`, Workers R2 Storage Edit, Notifications Edit; passphrase dello stato nel password manager).
* Stato locale cifrato (AES-GCM), versionato in git; ricostruibile con `imports.tf`.
* Non gestiti da OpenTofu: token API (Caddy, restic, opentofu) per non metterne i segreti nello stato e non dare a OpenTofu il permesso di creare token.
* Opzionale: token di Caddy limitato alla challenge ACME (`_acme-challenge` delegato a una zona separata, `dns_challenge_override_domain`).

Certificato: un unico wildcard `*.familynet.fyi` Let's Encrypt, ottenuto e rinnovato da Caddy con challenge DNS-01 via API Cloudflare (nessuna porta esposta su Internet).

Token Cloudflare (`caddy-nuc-dns01`): *My Profile → API Tokens → Create Token → Custom token*
* Permessi: `Zone → DNS → Edit`, `Zone → Zone → Read`
* Zone Resources: `Include → Specific zone → familynet.fyi`
* IP filtering e TTL: vuoti

---

## 4. quadletman

* Pacchetto: `quadletman-0.5.5-0.beta.1.fc42` dal repository `/etc/yum.repos.d/quadletman.repo` (canale **unstable**, `gpgcheck=1`), aggiornato da `dnf5-automatic`. Rischio accettato (2026-12-21): si vuole sempre l'ultima versione; mitigazioni: firma GPG verificata, backup giornaliero di `quadletman.db` (sez. 12). In caso di aggiornamento difettoso: `sudo dnf history list quadletman` → `sudo dnf history undo <id>` (o `dnf downgrade` se la versione precedente è ancora nel repository) e, se serve, ripristino di `quadletman.db` da restic.
* Servizio `quadletman.service`, utente `quadletman`; regole sudo in `/etc/sudoers.d/quadletman` (escalation a root con la password dell'utente che fa login nella web UI).
* Con la web UI aperta quadletman esegue `sudo` circa 4 volte al minuto → avvisi `pam_systemd` nel journal: normale (ex S15); chiudere la scheda quando non serve.
* Database (fonte di verità dei compartment): `/var/lib/quadletman/quadletman.db`, permessi **`600`** (`sudo chmod 600 /var/lib/quadletman/quadletman.db*`; gli utenti `qm-*` sono nel gruppo `quadletman`, quindi `640` non basterebbe; `-wal`/`-shm` ereditano i permessi; verificato dal controllo giornaliero, sez. 13). Le unità in `~qm-*/.config/containers/systemd/` sono generate da quadletman: **modificare i container solo da quadletman**, non a mano.
* `/etc/quadletman/quadletman.env`:
  ```ini
  QUADLETMAN_HOST=127.0.0.1
  ```
  (solo loopback; esposto via Tailscale Service `quadletman` in HTTPS → cookie sicuri di default)
```bash
sudo systemctl enable --now quadletman
```

Accesso di riserva senza Tailscale (es. Tailscale giù sul NUC): tunnel SSH, nulla esposto in LAN.
```bash
ssh -L 8080:127.0.0.1:8080 fedora-srv      # poi nel browser: http://localhost:8080
```
(tunnel verificato 2026-12-21; i browser trattano `localhost` come contesto sicuro, quindi i cookie sicuri dovrebbero funzionare — login da verificare.) Non esporre quadletman via Caddy né su `192.168.11.111` (ADR-002).

Ogni compartment = utente Linux dedicato `qm-<nome>` con linger attivo; container rootless con rete `pasta`, tranne Caddy (`host`). `pasta` preserva l'IP sorgente dei client sulle porte pubblicate.

Comandi utili su un compartment (es. `jellyfin`):
```bash
U=qm-jellyfin; ID=$(id -u $U)
alias qmu='sudo -u $U XDG_RUNTIME_DIR=/run/user/$ID DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$ID/bus'
cd / && qmu systemctl --user status jellyfin.service
cd / && qmu podman ps
cd / && qmu podman logs -f jellyfin-jellyfin
```

**Secret e regola sudo temporanea** (2026-12-22): con `/etc/sudoers.d/99-claude-temp` (`NOPASSWD`) attiva, **non creare né modificare secret da quadletman**. quadletman 0.5.5 invia a `sudo -S` la password dell'utente seguita dal valore; se sudo non la chiede, la password finisce come prima riga del secret. Togliere la regola, salvare il secret, poi rimetterla se serve. Verifica senza mostrare il valore (atteso `0` per un secret su una riga):
```bash
cd / && sudo -u qm-<nome> XDG_RUNTIME_DIR=/run/user/$(id -u qm-<nome>) podman exec <container> wc -l /run/secrets/<secret>
```

---

## 5. Compartment `caddy` (reverse proxy)

Unità generata (`/home/qm-caddy/.config/containers/systemd/caddy.container`):
```ini
[Container]
Image=localhost/caddy-cloudflare:latest
ContainerName=caddy-caddy
Network=host
Volume=/var/lib/quadletman/volumes/caddy/proxy-conf:/etc/caddy:Z
Volume=caddy-data.volume:/data:Z
Volume=caddy-config.volume:/config:Z
Secret=cloudflare_api_token
[Service]
Restart=always
```
* `Network=host`: Caddy ascolta direttamente su 80/443 dell'host e raggiunge tutti i servizi su `127.0.0.1:<porta>` (compresi quadletman e Cockpit). Rischio accettato (2026-12-21, ex S21): un Caddy compromesso arriverebbe alla pagina di login di quadletman, protetta da password. Scartati: Caddy su `pasta` (la mappatura del loopback dell'host espone comunque tutte le porte) e regola nftables per utente `qm-caddy` (tabella fuori da firewalld).
* `proxy-conf`: volume quadletman a cartella (non Podman-managed) → modificabile da quadletman (*Files*). Contiene il `Caddyfile`.
* `caddy-data`: certificati e chiavi ACME (non cancellare).

### 5.1 Immagine con plugin Cloudflare
quadletman → compartment `caddy` → *Locally Built Images* → `caddy-cloudflare` (tag `localhost/caddy-cloudflare:latest`) → *Edit*. Su disco: `/home/qm-caddy/builds/caddy-cloudflare/Containerfile`, scritto da quadletman (non modificarlo a mano).
```dockerfile
FROM docker.io/library/caddy:builder AS builder
RUN xcaddy build --with github.com/caddy-dns/cloudflare

FROM docker.io/library/caddy:latest
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
```
* **Salvare avvia il rebuild** (~3 minuti): `caddy-rebuild.path` controlla il file e lancia `caddy-rebuild.service` (sez. 10). Caddy si riavvia solo se la build riesce e l'immagine è cambiata.
* Se la build fallisce Caddy resta sull'immagine attuale e il controllo giornaliero manda una notifica (sez. 13). Esito subito, da terminale: `sudo journalctl _UID=$(id -u qm-caddy) -n 30`.
* Non salvare di nuovo mentre la build è in corso: la seconda modifica potrebbe non avviarne un'altra.
* ⚠️ Nel container `caddy` lasciare l'immagine `localhost/caddy-cloudflare:latest` e **non** selezionare la build: quadletman 0.5.5 creerebbe una dipendenza da `caddy-cloudflare.service`, mentre Podman genera `caddy-cloudflare-build.service` (Caddy probabilmente non partirebbe), e la build girerebbe a ogni avvio.

Immagine costruita in locale perché i plugin Caddy vanno compilati nel binario (l'immagine ufficiale non ha provider DNS); usa solo immagini ufficiali `caddy` + sorgente del plugin.

Rebuild automatico: ogni mese (aggiorna Caddy) e a ogni salvataggio del `Containerfile`. Rebuild manuale:
```bash
cd / && sudo -u qm-caddy XDG_RUNTIME_DIR=/run/user/985 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/985/bus systemctl --user start caddy-rebuild.service
```

### 5.2 Token Cloudflare (secret quadletman)
Secret Podman `cloudflare_api_token` nel compartment `caddy` (quadletman → caddy → Secrets), montato nel container come file `/run/secrets/cloudflare_api_token` e letto dal Caddyfile con `{file./run/secrets/cloudflare_api_token}`. Non compare in `podman inspect`.

Creazione / rotazione del token (il valore non deve contenere spazi o a capo):
```bash
cd / && read -rs -p "Token: " T; echo
printf %s "$T" | sudo -u qm-caddy XDG_RUNTIME_DIR=/run/user/985 podman secret create --replace cloudflare_api_token -
unset T
sudo -u qm-caddy XDG_RUNTIME_DIR=/run/user/985 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/985/bus systemctl --user restart caddy.service
```
Verifica lunghezza (token Cloudflare = 53 caratteri, nessun `\n`):
```bash
cd / && sudo -u qm-caddy XDG_RUNTIME_DIR=/run/user/985 podman exec caddy-caddy wc -c /run/secrets/cloudflare_api_token
```
> ⚠️ Se il token è malformato Caddy lo scrive in chiaro nel journal: in quel caso fare *Roll* del token su Cloudflare.

### 5.3 Caddyfile
quadletman → compartment `caddy` → *Volumes* → `proxy-conf` → *Files* → `Caddyfile`
(su disco: `/var/lib/quadletman/volumes/caddy/proxy-conf/Caddyfile`)
```text
{
	admin off
	acme_dns cloudflare {file./run/secrets/cloudflare_api_token}
}

# Header di sicurezza per tutti i servizi (S13)
(security_headers) {
	header {
		Strict-Transport-Security "max-age=31536000; includeSubDomains"
		X-Content-Type-Options "nosniff"
		Referrer-Policy "strict-origin-when-cross-origin"
		-Server
	}
}

*.familynet.fyi {
	encode
	import security_headers

	@jellyfin host jellyfin.familynet.fyi
	handle @jellyfin {
		reverse_proxy 127.0.0.1:8096
	}

	@cockpit host cockpit.familynet.fyi
	handle @cockpit {
		reverse_proxy https://127.0.0.1:9090 {
			transport http {
				tls_insecure_skip_verify
			}
		}
	}

	@torrent host torrent.familynet.fyi
	handle @torrent {
		reverse_proxy 127.0.0.1:8090
	}

	@radarr host radarr.familynet.fyi
	handle @radarr {
		reverse_proxy 127.0.0.1:7878
	}

	@sonarr host sonarr.familynet.fyi
	handle @sonarr {
		reverse_proxy 127.0.0.1:8989
	}

	@prowlarr host prowlarr.familynet.fyi
	handle @prowlarr {
		reverse_proxy 127.0.0.1:9696
	}

	handle {
		abort
	}
}
```
* `admin off`: nessuna API di amministrazione su `localhost:2019`; dopo ogni modifica si riavvia il servizio.
* HTTP (porta 80) viene rediretto automaticamente su HTTPS.
* `security_headers`: HSTS 1 anno su tutti i sottodomini (i browser rifiutano poi HTTP per `*.familynet.fyi`; nessun *preload*), `nosniff`, `Referrer-Policy`, header `Server` rimosso. Niente `Content-Security-Policy`/`X-Frame-Options` globali: romperebbero Jellyfin/Cockpit, che impostano i propri.
* Formato: tab, controllato con `caddy fmt /etc/caddy/Caddyfile` (nessuna differenza = formattato).

Modifica e applicazione (quadletman):
1. Compartment `caddy` → *Volumes* → `proxy-conf` → *Files* → `Caddyfile` → modificare → *Save*.
2. Container `caddy` → *Terminal* → `caddy fmt --overwrite /etc/caddy/Caddyfile` e `caddy validate --config /etc/caddy/Caddyfile` → deve rispondere `Valid configuration`.
3. Container `caddy` → *Restart*.
4. Container `caddy` → *Logs*: nessun `"level":"error"`.

### 5.4 Aggiungere un nuovo servizio (tutto da quadletman)
Esempio: `photos.familynet.fyi`, porta host `<PORTA>`.
Porte host già usate: 22, 80, 443, 445, 7878, 8080, 8090, 8096, 8989, 9090, 9696, 41641/udp (Tailscale).

1. **Compartment** — quadletman → *New* compartment (es. `immich`) → container:
   * Ports: `127.0.0.1:<PORTA>:<PORTA_CONTAINER>` (solo loopback)
   * Auto update: `registry`
   * Media condivisi: bind `/srv/media` **senza** `:z`/`:Z` + *Security label disable*
   * Avviare; verifica: `curl -I http://127.0.0.1:<PORTA>`
2. **Caddyfile** — quadletman → compartment `caddy` → *Volumes* → `proxy-conf` → *Files* → `Caddyfile`; aggiungere dentro `*.familynet.fyi { ... }`, prima di `handle { abort }`:
   ```text
   @photos host photos.familynet.fyi
   handle @photos {
   	reverse_proxy 127.0.0.1:<PORTA>
   }
   ```
3. **Validazione** — terminale del container `caddy` in quadletman (deve rispondere `Valid configuration`):
   ```bash
   caddy validate --config /etc/caddy/Caddyfile
   ```
4. **Restart** del container `caddy` da quadletman.
5. Aprire `https://photos.familynet.fyi`: nessuna modifica a DNS, certificati o Tailscale (coperti dal wildcard).
6. **Auto-update** (una tantum, terminale Cockpit):
   ```bash
   U=qm-immich; ID=$(id -u $U); cd / && sudo -u $U XDG_RUNTIME_DIR=/run/user/$ID DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$ID/bus systemctl --user enable --now podman-auto-update.timer
   ```
* Nell'app impostare, se richiesti, URL pubblico `https://<nome>.familynet.fyi` e trusted proxy `127.0.0.1`.
* Caddyfile errato → Caddy non parte → tutti i `*.familynet.fyi` giù; quadletman e Cockpit restano raggiungibili su `*.burro-tarpon.ts.net` per correggere.

---

## 6. Compartment `jellyfin`

Unità generata (`/home/qm-jellyfin/.config/containers/systemd/jellyfin.container`):
```ini
[Container]
Image=docker.io/jellyfin/jellyfin:latest
ContainerName=jellyfin-jellyfin
Network=pasta
PublishPort=127.0.0.1:8096:8096
Volume=jellyfin-config.volume:/config:Z
Volume=jellyfin-cache.volume:/cache:Z
Volume=/srv/media:/media
AddDevice=/dev/dri/renderD128
SecurityLabelDisable=true
AutoUpdate=registry
[Service]
Restart=always
```
* `/srv/media` montato **senza** `:z`/`:Z` + `SecurityLabelDisable=true`: mantiene l'etichetta SELinux `samba_share_t` (condivisa con Samba).

**Nota SELinux (Jellyfin ↔ Samba)**
* `/srv/media` ha etichetta persistente `samba_share_t` (`semanage fcontext`, sez. 9): serve a Samba.
* Jellyfin monta `/srv/media` senza `:z`/`:Z` → Podman non rietichetta la cartella.
* `SecurityLabelDisable=true` → Jellyfin gira come `spc_t` (non confinato da SELinux) e può leggere `samba_share_t`. Verifica: `ps -eZ | grep jellyfin`.
* Confinamento residuo: container **rootless** (utente `qm-jellyfin`), accesso solo ai propri volumi e ai file leggibili da tutti.
* Boolean `virt_use_samba`: **off**, non pertinente (riguarda share CIFS montate da altri host, es. NAS) e non permette di togliere `SecurityLabelDisable`.
* Alternativa scartata: etichetta `container_file_t` + `:z` + `samba_export_all_rw` → allenta SELinux su Samba (servizio esposto in LAN).
* Media in lettura/scrittura e Jellyfin `spc_t`: rischio accettato (2026-12-21, ex S8) per poter eliminare i contenuti dall'app Jellyfin. Alternativa documentata: bind `ro` + salvataggi interni (artwork, NFO, sottotitoli, testi) ed eventualmente `virt_use_samba` + confinamento `container_t`.
* Permesso di scrittura per `qm-jellyfin` con ACL (2026-12-22): il solo mount in scrittura non bastava, i file sono `michaela:media`. L'ACL predefinita vale anche per i nuovi file (Samba compreso):
  ```bash
  sudo setfacl -R -m u:qm-jellyfin:rwX,m::rwX /srv/media
  sudo find /srv/media -type d -exec setfacl -m d:u::rwx,d:u:qm-jellyfin:rwx,d:g::rwx,d:m::rwx,d:o::r-x {} +
  getfacl /srv/media                                           # verifica: user:qm-jellyfin:rwx + default
  sudo setfacl --restore=/root/media-acl-backup-20261222.txt   # permessi precedenti (solo finché i percorsi non cambiano)
  ```
  In Jellyfin può eliminare solo l'utente `Admin` (6.2).
* `AddDevice=/dev/dri/renderD128`: GPU Intel per transcodifica hardware. In Jellyfin → Dashboard → Playback → Transcoding: *Intel QuickSync (QSV)*, device `/dev/dri/renderD128`.
* Dati: volumi `jellyfin-config` / `jellyfin-cache` in `/home/qm-jellyfin/.local/share/containers/storage/volumes/`.

Verifica transcodifica hardware (Quick Sync), come `qm-jellyfin` (alias `qmu`, sez. 4):
```bash
cd / && qmu podman exec jellyfin-jellyfin /usr/lib/jellyfin-ffmpeg/vainfo --display drm --device /dev/dri/renderD128   # driver iHD + profili H.264/HEVC
```
Verificato 2026-12-21: encode H.264 Quick Sync 1080p di prova nel container riuscito dopo la rimozione dei driver dall'host.

### 6.1 Client: TV Samsung (Tizen, sideload) — installata 2026-12-21
App non disponibile nello store per il modello → installazione in modalità sviluppatore dal portatile.
1. TV: *Apps* → telecomando `1 2 3 4 5` → *Developer mode* **On**, *Host PC IP* = IP attuale del portatile (DHCP, `ip -4 -br a`) → riavvio completo della TV.
2. Portatile (in LAN, non solo Tailscale):
   ```bash
   podman run --rm ghcr.io/georift/install-jellyfin-tizen <IP-TV>    # errore "author certificate": disinstallare l'app dalla TV e ripetere
   podman rmi ghcr.io/georift/install-jellyfin-tizen                 # opzionale: rimuove l'immagine
   ```
3. App Jellyfin → server `https://jellyfin.familynet.fyi`.
4. Opzionale: *Apps* → `1 2 3 4 5` → *Developer mode* **Off** → riavvio (verificare che l'app si avvii ancora).

Aggiornamento dell'app: riattivare *Developer mode* e ripetere il punto 2. Controllare che *Host PC IP* sia ancora quello del portatile.

### 6.2 Librerie e utenti — 2026-12-22 (ADR-005)
| Libreria | Tipo | Cartella nel container | `Adulti` | `Bestiette` |
|---|---|---|---|---|
| Film | Movies | `/media/Adulti/Film` | sì | no |
| Serie TV | Shows | `/media/Adulti/Serie` | sì | no |
| Anime | Shows | `/media/Adulti/Anime` | sì | no |
| Film per Tutti | Movies | `/media/Bestiette/Film` | no | sì |
| Shows per bambini | Shows | `/media/Bestiette/Serie` | no | sì |
| Musica | Music | `/media/Bestiette/Musica` | no | sì |

* Utenti: `Admin` (solo amministrazione, vede tutto, unico che può eliminare i media), `Adulti` (condiviso dai due adulti), `Bestiette` (condiviso dai bambini).
* Lingua: contenuti degli adulti in inglese, dei bambini in italiano.
* `/media/Adulti/Musica` è vuota e non ha una libreria.
* Accesso per utente: Dashboard → Users → *utente* → Access, con *Enable access to all libraries* disattivato. Una libreria nuova o ricreata va spuntata di nuovo per ogni utente.

### 6.3 Tema: Nebula — 2026-12-22
Dashboard → *Branding* → *Custom CSS code* (vale per tutti i client web, app TV Samsung compresa):
```css
@import url('https://cdn.jsdelivr.net/gh/nemesbak/jellyfin-nebula@2/nebula.css');
```
* Solo CSS: nessun plugin né script. Il carosello opzionale del tema richiede JavaScript: non installato.
* `@2` = sempre l'ultima versione 2.x, caricata da jsDelivr a ogni client; per bloccarla indicare la versione esatta (es. `@2.0.0`).
* Se l'interfaccia si rompe (es. dopo un aggiornamento): eliminare la riga, salvare, ricaricare la pagina.
* Fonte: https://github.com/nemesbak/jellyfin-nebula

---

## 7. AdGuard Home (rimosso)

Provato e rimosso il 2026-12-22. Reinstallazione, configurazione e ripristino dal backup (`/etc/homelab/adguard-backup.tar.gz`, compreso in restic): [adguard.md](../runbook/adguard.md).

---

## 8. Cockpit

```bash
sudo dnf install -y cockpit cockpit-podman
sudo systemctl enable --now cockpit.socket
```
`/etc/systemd/system/cockpit.socket.d/listen.conf` — solo loopback (ex S18; Caddy e Tailscale Service si collegano a `127.0.0.1:9090`):
```ini
[Socket]
ListenStream=
ListenStream=127.0.0.1:9090
```
`/etc/cockpit/cockpit.conf`:
```ini
[WebService]
Origins = https://cockpit.familynet.fyi wss://cockpit.familynet.fyi https://cockpit.burro-tarpon.ts.net wss://cockpit.burro-tarpon.ts.net
ProtocolHeader = X-Forwarded-Proto
```
```bash
sudo systemctl restart cockpit.socket
```
* Solo TLS: Caddy e Tailscale Serve si collegano in HTTPS a `127.0.0.1:9090`.
* Container rootless dei compartment non sono nella vista *System* di cockpit-podman: gestirli da quadletman.

---

## 9. Samba (`/srv/media`)

```bash
sudo dnf install -y samba samba-client policycoreutils-python-utils
sudo systemctl enable --now smb
sudo systemctl disable --now nmb                  # NetBIOS non usato

sudo groupadd -f media
sudo useradd -M -s /sbin/nologin andrea          # utente solo-Samba
sudo usermod -aG media michaela
sudo usermod -aG media andrea
sudo smbpasswd -a michaela
sudo smbpasswd -a andrea

sudo mkdir -p /srv/media
sudo chown -R michaela:media /srv/media
sudo chmod -R 2775 /srv/media                     # setgid: i nuovi file ereditano il gruppo media

sudo semanage fcontext -a -t samba_share_t "/srv/media(/.*)?"
sudo restorecon -RFv /srv/media
```

### 9.1 Limite di spazio per `/srv/media` (quota di progetto XFS) — 2026-12-21
`/srv/media` è sul filesystem di sistema: la quota impedisce che media/torrent riempiano il disco del sistema.
```bash
# una volta: supporto quote all'avvio (richiede riavvio) — backup originali in /root/prjquota-backup-20261221/
for k in /boot/vmlinuz-[0-9]*; do sudo grubby --update-kernel="$k" --args="rootflags=prjquota"; done
sudo sed -i 's/[[:space:]]*$/ rootflags=prjquota/' /etc/kernel/cmdline       # anche per i kernel futuri
# /etc/fstab, riga "/": defaults,prjquota,x-systemd.device-timeout=0
echo "42:/srv/media" | sudo tee /etc/projects
echo "media:42"      | sudo tee /etc/projid
sudo systemctl reboot
# dopo il riavvio
sudo xfs_quota -x -c 'project -s media' /                 # marca /srv/media e sottocartelle (flag P, ereditato dai nuovi file)
sudo xfs_quota -x -c 'limit -p bhard=200g media' /        # limite modificabile in ogni momento, senza riavvio (0 = nessun limite)
sudo xfs_quota -x -c 'report -p -h' /                     # uso e limite
```
* Oltre i 200 GB le scritture in `/srv/media` falliscono con "No space left on device"; il sistema conserva ~36 GB.
* `df -h /srv/media` (e i client Samba) mostrano 200 GB come dimensione.
* Verifica 2026-12-21: con limite 50 GB scrittura bloccata, a 200 GB consentita, fuori da `/srv/media` nessun effetto.
* Se il NUC non si avvia dopo una modifica: menu di boot → `e` → togliere ` rootflags=prjquota` dalla riga `linux` → Ctrl+X.
* Il client torrent deve scrivere anche i file temporanei/incompleti dentro `/srv/media`.
`/etc/samba/smb.conf` (unica share; niente home, stampanti, usershare, accesso anonimo):
```ini
[global]
	workgroup = SAMBA
	security = user
	passdb backend = tdbsam

	# No anonymous access: no guest, no anonymous share listing
	map to guest = never
	restrict anonymous = 2

	# SMB3 only, encrypted when the client supports it
	server min protocol = SMB3
	smb encrypt = desired

	# No NetBIOS: direct SMB on 445 only (names via DNS: smb.familynet.fyi)
	disable netbios = yes
	smb ports = 445

	# No printing
	load printers = no
	printing = bsd
	printcap name = /dev/null
	disable spoolss = yes

[media]
	path = /srv/media
	valid users = @media
	browseable = yes
	read only = no
	force group = media
	create mask = 0664
	directory mask = 2775
```
```bash
sudo testparm -s && sudo systemctl restart smb
smbclient -L //smb.familynet.fyi -N                    # atteso: NT_STATUS_ACCESS_DENIED
smbclient -L //smb.familynet.fyi -U michaela           # atteso: elenco con "media"
smbclient -L //smb.familynet.fyi -N -m SMB2_10         # atteso: NT_STATUS_NOT_SUPPORTED (solo SMB3)
```
S10 applicato 2026-12-21 (copia precedente: `/etc/samba/smb.conf.pre-S10`): da portatile 139 chiusa, 445 aperta, SMB2.1 rifiutato, SMB3 negoziato. Client richiesti: Windows 8+, macOS 10.10+, Linux recenti, app mobili aggiornate; accesso per nome/IP (`\\INTEL-NUC` e la vista "Rete" non funzionano).

Client (nome coperto dal record wildcard `*` → `192.168.11.111`, nessuna configurazione Samba aggiuntiva; da remoto via subnet router):
* Linux/macOS: `smb://smb.familynet.fyi/media`
* Windows: `\\smb.familynet.fyi\media`
* Per IP: `smb://192.168.11.111/media`
```bash
sudo mount -t cifs //smb.familynet.fyi/media ~/Applications/samba -o rw,username=michaela,uid=$(id -u),gid=$(id -g)
```

### 9.2 Cartelle e nomi — 2026-12-22 (ADR-005)
```
/srv/media/
├── Adulti/{Film,Serie,Anime,Musica}
├── Bestiette/{Film,Serie,Musica}
└── Download/{incompleti,completati}      # client torrent, fuori dalle librerie Jellyfin
```
* Film: `Film/Titolo (Anno)/Titolo (Anno).ext`
* Serie e anime: `Serie/Titolo (Anno)/Season 01/Titolo S01E01 - Episodio.ext`
* Musica: `Musica/Artista/Album/brano.ext`
* L'anno distingue classici e remake (es. `Cenerentola (1950)`).
* Elenco percorsi vecchi → nuovi: `/home/michaela/media-migrazione-20261222.tsv` sul NUC.

---

## 10. Aggiornamenti automatici

| Cosa | Meccanismo | Quando |
|---|---|---|
| Pacchetti Fedora | `dnf5-automatic.timer` (sistema) | ogni giorno 06:00 (+0–60 min, o al boot se il NUC era spento); reboot solo se necessario (+5 min) |
| Tailscale | auto-update integrato | al rilascio |
| Jellyfin | `podman-auto-update.timer` (utente `qm-jellyfin`) | ogni giorno ~00:00; rollback automatico se il nuovo container non parte; immagini vecchie rimosse (`podman image prune`, incluso nell'unità di sistema) |
| Caddy | `caddy-rebuild.timer` (utente `qm-caddy`) | il 1° del mese 04:30 (+0–60 min) e quando si salva il `Containerfile` (`caddy-rebuild.path`); riavvio solo se l'immagine cambia |

**Pacchetti Fedora** — `/etc/dnf/automatic.conf` (sovrascrive `/usr/share/dnf5/dnf5-plugins/automatic.conf`):
```ini
[commands]
apply_updates = yes
download_updates = yes
upgrade_type = default
reboot = when-needed
reboot_command = "shutdown -r +5 'Rebooting after applying package updates'"

[emitters]
emit_via = stdio
```
```bash
sudo systemctl enable --now dnf5-automatic.timer
journalctl -u dnf5-automatic -n 30          # esito ultimo run
```
Reboot non presidiato sicuro: disco sbloccato da TPM, tutti i servizi/compartment ripartono da soli.

**Jellyfin** (richiede `AutoUpdate=registry` nel container, impostato da quadletman):
```bash
cd / && sudo -u qm-jellyfin XDG_RUNTIME_DIR=/run/user/984 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/984/bus systemctl --user enable --now podman-auto-update.timer
# verifica senza aggiornare
cd / && sudo -u qm-jellyfin XDG_RUNTIME_DIR=/run/user/984 podman auto-update --dry-run
```

**Caddy** — `/home/qm-caddy/build/rebuild.sh`:
```sh
#!/bin/sh
set -eu
IMG=localhost/caddy-cloudflare:latest
old=$(podman image inspect -f '{{.Id}}' "$IMG" 2>/dev/null || true)
podman build --pull=newer -t "$IMG" "$HOME/builds/caddy-cloudflare"
new=$(podman image inspect -f '{{.Id}}' "$IMG")
if [ "$old" != "$new" ]; then
    systemctl --user restart caddy.service
    echo "Caddy image updated: ${old#sha256:} -> ${new#sha256:}"
else
    echo "Caddy image unchanged"
fi
podman image prune -f
```
`/home/qm-caddy/.config/systemd/user/caddy-rebuild.service`:
```ini
[Unit]
Description=Rebuild Caddy image (Cloudflare DNS plugin) and restart if changed
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
ExecStart=/bin/sh %h/build/rebuild.sh
TimeoutStartSec=30min
```
`/home/qm-caddy/.config/systemd/user/caddy-rebuild.timer`:
```ini
[Unit]
Description=Monthly Caddy image rebuild

[Timer]
OnCalendar=*-*-01 04:30
RandomizedDelaySec=1h
Persistent=true

[Install]
WantedBy=timers.target
```
`/home/qm-caddy/.config/systemd/user/caddy-rebuild.path` (rebuild al salvataggio da quadletman):
```ini
[Unit]
Description=Rebuild Caddy image when the Containerfile is saved in quadletman

[Path]
PathChanged=%h/builds/caddy-cloudflare/Containerfile

[Install]
WantedBy=default.target
```
```bash
cd / && sudo -u qm-caddy XDG_RUNTIME_DIR=/run/user/985 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/985/bus systemctl --user daemon-reload
cd / && sudo -u qm-caddy XDG_RUNTIME_DIR=/run/user/985 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/985/bus systemctl --user enable --now caddy-rebuild.timer caddy-rebuild.path
```
(La build usa ~3,5 GB di RAM per qualche minuto.)

**Stato di tutti i timer:**
```bash
systemctl list-timers dnf5-automatic.timer
for u in qm-caddy qm-jellyfin; do id=$(id -u $u); cd / && sudo -u $u XDG_RUNTIME_DIR=/run/user/$id DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$id/bus systemctl --user list-timers --no-pager; done
```

---

## 11. Verifiche rapide

```bash
sudo ss -tulpnH | grep -E ':(80|443|8080|8096|9090) '
curl -sI https://jellyfin.familynet.fyi | head -1
dig +short jellyfin.familynet.fyi                 # → 192.168.11.111
sudo tailscale serve status
tailscale status
curl -sI https://cockpit.burro-tarpon.ts.net | head -1
curl -sI https://quadletman.burro-tarpon.ts.net | head -1
```

---

## 12. Backup (restic → Cloudflare R2)

Decisione: [ADR-003](../adr/ADR-003-backup-restic-r2.md). Unico strumento nativo aggiunto; nessun processo residente.

```bash
sudo dnf install -y restic
```

Cloudflare: R2 → *Create bucket* `familynet-backup` · R2 → *Manage API tokens* → *Create API token*: **Object Read & Write**, *Apply to specific buckets only* → `familynet-backup`, TTL *Forever* (non usare la pagina generale *API Tokens*: non dà chiavi S3 e non limita al bucket).

File (tutti `root`, `0600`/`0700`):

| File | Contenuto |
|---|---|
| `/etc/restic/password` | password del repository (generata con `openssl rand -base64 33`), copia nel password manager |
| `/etc/restic/r2.env` | `RESTIC_REPOSITORY=s3:https://<account-id>.r2.cloudflarestorage.com/familynet-backup`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION=auto` |
| `/etc/restic/include.txt` | `/etc` · `/usr/local` · `/var/lib/quadletman` · `/var/backups/homelab-db` · `/home/qm-*` · `/home/michaela/.ssh` · `/var/lib/samba/private` |
| `/etc/restic/exclude.txt` | immagini/storage container (`overlay*`, `libpod`, `db.sql`), `.cache`, `jellyfin-cache`, log Jellyfin, DB SQLite live (sostituiti dalle copie) |
| `/usr/local/sbin/homelab-backup` | copia SQLite coerente di `quadletman.db` e `jellyfin.db` in `/var/backups/homelab-db` → `restic backup` → `forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune` → la domenica `check --read-data-subset=10%` → `touch /var/lib/homelab/last-backup-ok` (sez. 13) |
| `/etc/systemd/system/homelab-backup.{service,timer}` | ogni giorno 03:30 (+0–15 min), `Persistent=true` (se il NUC era spento parte al boot), `Nice=19`, I/O idle |

```bash
sudo restic init                                   # una volta (con le variabili di r2.env e RESTIC_PASSWORD_FILE)
sudo systemctl enable --now homelab-backup.timer
```

Uso (come root, con le variabili caricate):
```bash
sudo -i
set -a; . /etc/restic/r2.env; set +a; export RESTIC_PASSWORD_FILE=/etc/restic/password
systemctl start homelab-backup.service             # backup manuale
restic snapshots                                   # elenco snapshot
restic restore latest --target /var/tmp/r --include /etc/samba/smb.conf   # ripristino di un file
```

Avviso di spesa Cloudflare (2026-12-22, ex open point 12): email quando il consumo a pagamento di **tutto l'account** supera 1, 2, 5 e 10 USD nel periodo di fatturazione. Creato da Cloudflare, gestito in `OpenTofu/cloudflare/notifications.tf`.
* Arriva il giorno dopo e non blocca nulla. Non avvisa prima dei 10 GB gratuiti di R2 (gli avvisi Cloudflare sui GB richiedono un piano Professional): per quello c'è la soglia di 5 GB nel controllo giornaliero del NUC (sez. 13). Uso attuale ~0,13 GB.
* Soglie: il provider ne documenta una sola per avviso, quindi una modifica da OpenTofu potrebbe essere rifiutata.

Ripristino completo su NUC nuovo (sintesi): Fedora + quadletman + restic → `restic restore latest --target /` dei percorsi necessari → copiare `/var/backups/homelab-db/quadletman.db` in `/var/lib/quadletman/` e `jellyfin.db` nel volume `jellyfin-config/_data/data/` → resync dei compartment da quadletman.

Verifica (2026-12-20): primo backup 130 MB (104 MB in R2), `check` senza errori, ripristino di prova OK (`smb.conf` identico, `quadletman.db` e `jellyfin.db` integri, secret Caddy presenti). Esecuzione: 7 s, 3,3 s CPU, 85 MB RAM di picco.

---

## 13. Notifiche (ntfy)

Notifiche push sul telefono tramite il servizio gratuito `ntfy.sh` (nessun account). App **ntfy** → *Subscribe to topic* → nome del topic in `/etc/homelab/ntfy.conf` (`sudo cat /etc/homelab/ntfy.conf`). I messaggi non contengono segreti; il nome del topic è l'unica protezione → non condividerlo.

| File | Ruolo |
|---|---|
| `/etc/homelab/ntfy.conf` | `NTFY_URL=https://ntfy.sh/nuc-<casuale>` (root, 0600) |
| `/usr/local/sbin/homelab-notify` | `homelab-notify "titolo" "messaggio" [priorità] [tag]` → `curl` verso ntfy |
| `/etc/systemd/system/notify-failure@.service` | notifica "unità fallita" (priorità massima) |
| `/etc/systemd/system/{homelab-backup,dnf5-automatic}.service.d/notify.conf` | `OnFailure=notify-failure@%n.service` → notifica immediata se falliscono |
| `/usr/local/sbin/homelab-healthcheck` + `homelab-healthcheck.{service,timer}` | ogni giorno alle 09:00 (`Persistent=true`); notifica **solo** se trova problemi |
| `/usr/local/sbin/homelab-spazio` + `homelab-spazio.{service,timer}` | ogni 10 minuti; spazio di `/srv/media` (sui 200 GB della quota) e del disco di sistema |

Spazio disco (2026-12-22): **una notifica per soglia** a 80%, 90% e 95% (priorità 3, 4, 5). Si riarma quando l'uso scende di oltre 2 punti sotto la soglia segnalata; stato in `/var/lib/homelab/spazio-*`; se l'invio fallisce riprova al giro dopo.

Pianificazione: **timer systemd** (non crontab), in `/etc/systemd/system/homelab-spazio.{timer,service}`; parte 3 minuti dopo l'avvio, poi ogni 10. Le soglie sono nello script (`for t in 80 90 95`).
```bash
systemctl list-timers homelab-spazio.timer        # ultimo e prossimo controllo
sudo journalctl -u homelab-spazio -n 10           # esiti recenti
sudo systemctl disable --now homelab-spazio.timer # disattivare
```

Controlli giornalieri (ripetuti finché il problema resta):
* unità fallite del sistema e di tutti i compartment `qm-*` (comprende `podman-auto-update`, `caddy-rebuild`, healthcheck dei container);
* quota `/srv/media` ≥ 90%;
* disco di sistema ≥ 85%;
* certificato `*.familynet.fyi` in scadenza entro 14 giorni (Caddy rinnova ~30 giorni prima);
* nessun backup riuscito da oltre 4 giorni (`/var/lib/homelab/last-backup-ok`, aggiornato alla fine di `homelab-backup`);
* permessi di `quadletman.db*` diversi da `600`;
* backup su R2 ≥ 5 GB (`R2_MAX_GB` nello script; gratuiti 10 GB), oppure dimensione non leggibile. Misura i dati restic, non altri file eventualmente messi nel bucket.

Prove:
```bash
sudo /usr/local/sbin/homelab-notify "NUC: test" "prova" 3                                   # notifica di prova
sudo systemd-run --unit=t -p OnFailure=notify-failure@t.service.service /bin/false; sudo systemctl reset-failed t   # finta unità fallita
sudo /usr/local/sbin/homelab-healthcheck                                                     # controllo manuale ("OK" se tutto bene)
sudo /usr/local/sbin/homelab-spazio                                                          # percentuali attuali e soglia già segnalata
sudo STATE=$(mktemp -d) TEST_PCT=92 /usr/local/sbin/homelab-spazio                            # notifica di prova al 92%
```
Verifica 2026-12-21: notifica di prova inviata, notifica su unità fallita e allarme del controllo giornaliero funzionanti.

Limite: se il NUC è spento o senza rete non arriva nulla (nessun "dead man's switch"); il controllo del backup segnala al primo avvio utile.
