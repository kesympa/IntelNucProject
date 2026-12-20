# Riepilogo Configurazione Home-Lab (Fedora Server)

## 1. Architettura e Decisioni Progettuali
* **Hardware & OS:** Intel NUC7i5DNKPC con Fedora Server, sblocco disco LUKS automatico al boot tramite TPM 2.0 (PCR 7) e accesso SSH hardened (solo chiave pubblica, login `root` disabilitato).
* **Rete:** IP statico LAN del server impostato su `192.168.1.111` e connettività remota tramite **Tailscale** (`100.65.136.68`, hostname MagicDNS `intel-nuc`).
* **Protocollo:** Solo **HTTP** tramite Caddy su LAN/Tailscale per evitare avvisi sui certificati autofirmati e semplificare l'accesso interno.
* **Risoluzione Nomi (`.home`):** Gestita tramite voci statiche nel file **`/etc/hosts`** dei dispositivi client (scelta ideale poiché il server non resta acceso H24 ed evita latenze o timeout di un DNS locale spento).
* **Orchestrazione Container (in migrazione verso `quadletman`):**
  * I servizi containerizzati (`caddy`, `jellyfin`, `adguardhome`) sono **in fase di migrazione** / gestione nei **compartments Podman rootless** tramite **`quadletman` (`0.5.5`)**.
  * **Cockpit + `cockpit-podman`** (vista *System*) resta disponibile per il monitoraggio dell'host e degli eventuali container rootful residui fino al completamento della migrazione.
  * **`quadletman` non è più esposto dietro Caddy** per evitare dipendenze circolari durante il riavvio o la migrazione del reverse proxy stesso: viene esposto direttamente tramite `tailscale serve`.

---

## 2. Risoluzione Nomi Client (`/etc/hosts`)
Su ogni dispositivo client (Linux/macOS in `/etc/hosts`, Windows in `C:\Windows\System32\drivers\etc\hosts`). Usare l'IP Tailscale del server (`100.65.136.68`) permette ai nomi `.home` di funzionare sia in casa che da remoto:

```text
100.65.136.68 jellyfin.home cockpit.home adguard.home
```
*(Nota: `quadletman.home` è stato rimosso poiché `quadletman` è ora raggiungibile tramite l'URL HTTPS di Tailscale Serve sulla porta `8444`.)*

---

## 3. Reverse Proxy (Caddy) e Procedura per Nuovi Servizi
Caddy espone la porta `80` sull'host e smista le richieste HTTP verso i servizi containerizzati e nativi.

* **Rete Quadlet:** `/etc/containers/systemd/proxy.network` (`NetworkName=proxy`) — *legacy, in dismissione con la migrazione a `quadletman`*.
* **Unità Quadlet Caddy:** in migrazione nel compartment rootless `caddy` su `quadletman` (ex `/etc/containers/systemd/caddy.container`).
* **Configurazione Caddy (`/etc/caddy/Caddyfile`):**
  ```text
  {
      auto_https off
  }

  http://jellyfin.home {
      reverse_proxy host.containers.internal:8096
  }

  http://cockpit.home {
      reverse_proxy host.containers.internal:9090
  }

  http://adguard.home {
      reverse_proxy host.containers.internal:3000
  }
  ```
  *(Nota: dopo il wizard iniziale di AdGuard Home, sostituire la porta `3000` con la porta web definitiva scelta durante la configurazione, tipicamente `8081` o `8082`. Se Caddy e Jellyfin/AdGuard restano nella stessa rete o nello stesso compartment `quadletman`, `reverse_proxy` può puntare direttamente a `<nome_container>:<porta>`.)*
* **Ricarica configurazione:** poiché `/etc/caddy/Caddyfile` è montato come singolo file (finché non viene montata la directory padre `/etc/caddy`), dopo le modifiche con `vi` riavviare il container/servizio per riagganciare il bind mount.

### 3.1 Runbook: Esporre un Nuovo Servizio dietro Caddy
Per aggiungere in futuro un nuovo servizio (es. `nuovoservizio.home` sulla porta interna `<PORTA>`):

1. **Rendere raggiungibile il servizio:**
   * **Se è un compartment rootless di `quadletman` o un servizio nativo sull'host Fedora:** pubblica la porta su `127.0.0.1:<PORTA>` (o sull'host) e usa `host.containers.internal:<PORTA>` come destinazione in Caddy; verifica che `firewalld` consenta il traffico dall'interfaccia bridge Podman (già in zona `trusted`).
   * **Se è nello stesso compartment/rete di Caddy:** usa direttamente `<nome_container>:<PORTA>`.
2. **Aggiungere il blocco in `/etc/caddy/Caddyfile`:**
   ```text
   http://nuovoservizio.home {
       reverse_proxy <nome_container_o_host.containers.internal>:<PORTA>
   }
   ```
3. **Riavviare Caddy.**
4. **Aggiornare `/etc/hosts` sui client:**
   ```text
   100.65.136.68 jellyfin.home cockpit.home adguard.home nuovoservizio.home
   ```

---

## 4. Configurazione Jellyfin
* **URL di accesso:** `http://jellyfin.home`
* **Stato orchestrazione:** in migrazione da `/etc/containers/systemd/jellyfin.container` al compartment rootless `jellyfin` in `quadletman` (utente dedicato es. `qm-jellyfin`).
* **Porta pubblicata (per routing tra compartments isolati):** `127.0.0.1:8096:8096`
* **Directory dati persistenti sul server:**
  * Configurazione e metadati: `/var/lib/jellyfin/config` (montata su `/config:Z`)
  * Cache e transcodifica: `/var/lib/jellyfin/cache` (montata su `/cache:Z`)
  * File multimediali condivisi: `/srv/media` montata su `/media` **senza flag `:z` né `:Z`**, con `SecurityLabelDisable=true` per evitare che Podman sovrascriva l'etichetta SELinux `samba_share_t` al riavvio.
* **Estratto Quadlet legacy (`/etc/containers/systemd/jellyfin.container`):**
  ```ini
  [Container]
  Image=docker.io/jellyfin/jellyfin:latest
  ContainerName=jellyfin
  Network=proxy.network
  SecurityLabelDisable=true

  Volume=/var/lib/jellyfin/config:/config:Z
  Volume=/var/lib/jellyfin/cache:/cache:Z
  Volume=/srv/media:/media
  ```

---

## 5. Personalizzazione Cockpit dietro Reverse Proxy
* **URL di accesso:** `http://cockpit.home` (oppure diretto su Tailscale via `https://100.65.136.68:9090`)
* **Firewalld:** Interfaccia bridge di Podman aggiunta alla zona `trusted` per consentire a Caddy di raggiungere la porta `9090` dell'host.
* **Configurazione Cockpit (`/etc/cockpit/cockpit.conf`):**
  ```ini
  [WebService]
  Origins = http://cockpit.home ws://cockpit.home
  ProtocolHeader = X-Forwarded-Proto
  AllowUnencrypted = true
  ```
* **Nota operativa su `cockpit-podman`:** I container gestiti tramite Quadlet in `/etc/containers/systemd/` sono visibili selezionando l'ambito **System** nell'interfaccia di Cockpit.

---

## 6. Condivisione File con Samba e Convivenza SELinux

### 6.1 Installazione e Firewalld (sul Server)
```bash
sudo dnf install -y samba samba-client policycoreutils-python-utils
sudo firewall-cmd --permanent --add-service=samba
sudo firewall-cmd --reload
sudo systemctl enable --now smb nmb
```

### 6.2 Gestione Utenti (`michaela` e `andrea`), Gruppo Condiviso e Permessi (`setgid`)
Samba richiede che ogni utente abbia prima un **account di sistema Linux** (per la gestione dei permessi sui file) e poi una **password dedicata nel database Samba** (`smbpasswd`):

* **`michaela` (Amministratore del server):** È già l'utente di sistema principale creato durante l'installazione di Fedora (con directory home e accesso SSH/sudo). Non va ricreato: viene semplicemente aggiunto al gruppo condiviso `media` e registrato in Samba.
* **`andrea` (Utente solo condivisione):** Viene creato come utente di sistema dedicato esclusivamente all'accesso Samba, **senza directory home (`-M`)** e **senza shell di login (`-s /sbin/nologin`)** per impedire accessi interattivi via SSH o console locale, mantenendo comunque un UID/GID valido per i permessi sul filesystem.

```bash
# 1. Creazione del gruppo condiviso
sudo groupadd -f media

# 2. Creazione dell'utente di sistema 'andrea' (senza home e senza accesso shell)
sudo useradd -M -s /sbin/nologin andrea

# 3. Aggiunta di entrambi gli utenti al gruppo 'media'
sudo usermod -aG media michaela
sudo usermod -aG media andrea

# 4. Registrazione e impostazione delle password Samba (indipendenti da quelle Linux)
sudo smbpasswd -a michaela
sudo smbpasswd -a andrea
```

Configurazione della directory `/srv/media` con proprietario `michaela`, gruppo `media` e permesso **`2775` (`setgid`)**, in modo che ogni nuovo file o sottocartella creato da `michaela` o `andrea` erediti automaticamente il gruppo `media`:

```bash
sudo mkdir -p /srv/media
sudo chown -R michaela:media /srv/media
sudo chmod -R 2775 /srv/media
```

### 6.3 Etichettatura SELinux Persistente (`samba_share_t`)
Assegnazione permanente del contesto `samba_share_t` a `/srv/media` (mantenuto intatto ai riavvii dei container grazie all'assenza di `:z`/`:Z` sul volume e a `SecurityLabelDisable=true` su Jellyfin):

```bash
sudo semanage fcontext -a -t samba_share_t "/srv/media(/.*)?"
sudo restorecon -RFv /srv/media
```

### 6.4 Configurazione Share Samba (`/etc/samba/smb.conf`)
Configurazione della sezione `[media]` con accesso riservato ai membri del gruppo `@media`, maschere di creazione coerenti (`0664` per i file, `2775` per le directory) e gruppo forzato `media`:

```ini
[media]
   path = /srv/media
   valid users = @media
   browsable = yes
   writable = yes
   read only = no
   force group = media
   create mask = 0664
   directory mask = 2775
```

Verifica e riavvio dei demoni Samba:
```bash
sudo testparm -s
sudo systemctl restart smb nmb
```

### 6.5 Accesso da Client (File Manager Grafico e CLI)
* **File Manager grafico (GNOME Files / Dolphin / Windows Explorer):** Connettersi direttamente a `smb://192.168.1.111/media` (in LAN) o `smb://100.65.136.68/media` (via Tailscale; `\\100.65.136.68\media` su Windows) e salvare nei segnalibri.
* **Montaggio manuale CLI (`cifs`):**
  ```bash
  mkdir -p ~/Applications/samba
  sudo mount -t cifs //100.65.136.68/media ~/Applications/samba -o rw,username=michaela,uid=$(id -u),gid=$(id -g)
  ```

---

## 7. Accesso Remoto con Tailscale

### 7.1 Installazione Nativa sul Server Fedora
Tailscale è installato direttamente sull'host Fedora (non containerizzato) così da fornire accesso diretto via SSH e raggiungere nativamente tutti i servizi host (`Cockpit`, `Samba`, `quadletman`) e container (`Caddy`, `Jellyfin`, `AdGuard Home`):

```bash
# 1. Installazione pacchetto e avvio servizio
sudo dnf install -y tailscale
sudo systemctl enable --now tailscaled

# 2. Registrazione nella tailnet e abilitazione Tailscale SSH
sudo tailscale up --hostname=intel-nuc
sudo tailscale set --ssh
```

* **Verifica stato:** `tailscale status` (IP assegnato: `100.65.136.68`).
* **Accesso SSH dai client:** `ssh michaela@intel-nuc` oppure `ssh michaela@100.65.136.68`.

### 7.2 Esposizione di Cockpit su Tailscale
Cockpit è raggiungibile dai dispositivi connessi alla tailnet in due modalità:

1. **Tramite Caddy (`http://cockpit.home` — consigliato):**
   * Impostare `100.65.136.68 jellyfin.home cockpit.home adguard.home` nel file `/etc/hosts` del client.
   * Caddy riceve la richiesta HTTP su `100.65.136.68:80` e la inoltra a `host.containers.internal:9090` rispettando `Origins = http://cockpit.home ws://cockpit.home` già configurato in `/etc/cockpit/cockpit.conf`.
2. **Accesso diretto sulla porta 9090 (`https://100.65.136.68:9090`):**
   * Funziona immediatamente senza configurazioni aggiuntive (accettando il certificato autofirmato nel browser).

---

## 8. Configurazione `quadletman`
* **Accesso:** **non è più esposto dietro Caddy** (`http://quadletman.home` dismesso). Viene servito direttamente sulla tailnet in HTTPS tramite `tailscale serve` (porta `8444`):
  ```bash
  sudo tailscale serve --bg --https=8444 8080
  ```
* **Installazione:** Servizio nativo sull'host Fedora (non containerizzato, pacchetto `quadletman 0.5.5`), in ascolto sulla porta `8080`.
* **Configurazione (`/etc/quadletman/quadletman.env`):**
  ```ini
  QUADLETMAN_SECURE_COOKIES=false
  ```
* **Permesso porta `80` per i container rootless:**
  * Per consentire ai container rootless gestiti tramite `quadletman` (in particolare Caddy) di fare bind sulla porta privilegiata `80`, sull'host è stato abilitato:
    ```bash
    echo 'net.ipv4.ip_unprivileged_port_start=80' | sudo tee /etc/sysctl.d/99-rootless-ports.conf
    sudo sysctl --system
    ```
  * **Nota importante (migrazione futura a HTTPS):** In caso di passaggio a HTTPS (o qualora non serva più il bind HTTP diretto sulla porta `80` da parte di container rootless), **questa configurazione `sysctl` va rimossa/ripristinata** (`sudo rm /etc/sysctl.d/99-rootless-ports.conf && sudo sysctl --system`).
* **Ambito operativo:**
  * `quadletman` gestisce **compartments Podman rootless** isolati (creati con `+ New`, `Templates` o `↑ Import`), ciascuno con il proprio utente Linux dedicato.
  * I container rootful preesistenti in `/etc/containers/systemd/` (`caddy`, `jellyfin`) **non compaiono** automaticamente in `quadletman` e vengono migrati manualmente; eventuali servizi legacy ancora attivi restano monitorabili su **Cockpit** (`http://cockpit.home`, vista *System*).

---

## 9. Installazione e Configurazione AdGuard Home

AdGuard Home viene eseguito come container **Podman** per il filtraggio DNS e il blocco di pubblicità/tracker sulla rete.

### 9.1 Prerequisito Host: Liberare la Porta `53` (`systemd-resolved`)
Su Fedora Server, `systemd-resolved` occupa di default la porta `53` (`DNSStubListener`). Per consentire ad AdGuard Home di fare bind sulla porta DNS `53`:

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
sudo tee /etc/systemd/resolved.conf.d/adguardhome.conf > /dev/null <<EOF
[Resolve]
DNS=127.0.0.1
DNSStubListener=no
EOF

sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl reload-or-restart systemd-resolved
```

### 9.2 Permesso Porta `53` per Container Rootless (se eseguito via `quadletman`)
Se AdGuard Home gira come container rootless in `quadletman`, aggiornare `ip_unprivileged_port_start` a `53` (che copre anche la porta `80` usata da Caddy):

```bash
echo 'net.ipv4.ip_unprivileged_port_start=53' | sudo tee /etc/sysctl.d/99-rootless-ports.conf
sudo sysctl --system
```

### 9.3 Directory Dati Persistenti
```bash
sudo mkdir -p /var/lib/adguardhome/work /var/lib/adguardhome/conf
```

### 9.4 Deployment Container (Podman Quadlet)
Immagine ufficiale: `docker.io/adguard/adguardhome:latest`

* **Volumi:**
  * `/var/lib/adguardhome/work:/opt/adguardhome/work:Z`
  * `/var/lib/adguardhome/conf:/opt/adguardhome/conf:Z`
* **Porte pubblicate:**
  * `53:53/tcp` e `53:53/udp` (DNS)
  * `3000:3000/tcp` (wizard di configurazione iniziale)
  * `127.0.0.1:8081:80/tcp` (interfaccia web post-configurazione, scelta per non entrare in conflitto con la porta `80` di Caddy e la `8080` di `quadletman`)

Estratto di riferimento Quadlet (`adguardhome.container`):
```ini
[Container]
Image=docker.io/adguard/adguardhome:latest
ContainerName=adguardhome
PublishPort=53:53/tcp
PublishPort=53:53/udp
PublishPort=3000:3000/tcp
PublishPort=127.0.0.1:8081:80/tcp
Volume=/var/lib/adguardhome/work:/opt/adguardhome/work:Z
Volume=/var/lib/adguardhome/conf:/opt/adguardhome/conf:Z
```

### 9.5 Firewalld (solo se il DNS è esposto sulla LAN/Tailscale)
```bash
sudo firewall-cmd --permanent --add-service=dns
sudo firewall-cmd --reload
```

### 9.6 Wizard Iniziale e Integrazione con Caddy
1. Aprire il wizard iniziale su `http://192.168.1.111:3000` (o `http://100.65.136.68:3000` via Tailscale).
2. Impostare l'interfaccia web di amministrazione sulla porta interna `80` (mappata sull'host su `8081`) e il server DNS sulla porta `53`.
3. Creare l'account amministratore.
4. Aggiornare il blocco in `/etc/caddy/Caddyfile` da `3000` a `8081` e riavviare Caddy:
   ```text
   http://adguard.home {
       reverse_proxy host.containers.internal:8081
   }
   ```
5. Raggiungere la dashboard tramite `http://adguard.home`.