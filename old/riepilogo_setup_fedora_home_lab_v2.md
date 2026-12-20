# Riepilogo Configurazione Home-Lab (Fedora Server)

## 1. Architettura e Decisioni Progettuali
* **Hardware & OS:** Intel NUC7i5DNKPC con Fedora Server, sblocco disco LUKS automatico al boot tramite TPM 2.0 (PCR 7) e accesso SSH hardened (solo chiave pubblica, login `root` disabilitato).
* **Rete:** IP statico del server impostato su `192.168.1.111`.
* **Protocollo:** Solo **HTTP** su LAN domestica per evitare avvisi sui certificati autofirmati e semplificare l'accesso interno.
* **Risoluzione Nomi (`.home`):** Gestita tramite voci statiche nel file **`/etc/hosts`** dei dispositivi client (scelta ideale poiché il server non resta acceso H24 ed evita latenze o timeout di un DNS locale spento).
* **Orchestrazione Container:** **Podman Quadlet (`systemd`)** a livello di sistema (`/etc/containers/systemd/`) per l'avvio automatico al boot, affiancato da **Cockpit + `cockpit-podman`** (vista *System*) per il monitoraggio visuale.

---

## 2. Risoluzione Nomi Client (`/etc/hosts`)
Su ogni dispositivo client (Linux/macOS in `/etc/hosts`, Windows in `C:\Windows\System32\drivers\etc\hosts`):

```text
192.168.1.111 jellyfin.home cockpit.home
```

---

## 3. Reverse Proxy (Caddy)
Caddy espone la porta `80` sull'host e smista le richieste HTTP sulla rete Podman dedicata `proxy`.

* **Rete Quadlet:** `/etc/containers/systemd/proxy.network` (`NetworkName=proxy`)
* **Unità Quadlet Caddy:** `/etc/containers/systemd/caddy.container`
* **Configurazione Caddy (`/etc/caddy/Caddyfile`):**
  ```text
  {
      auto_https off
  }

  http://jellyfin.home {
      reverse_proxy jellyfin:8096
  }

  http://cockpit.home {
      reverse_proxy host.containers.internal:9090
  }
  ```

---

## 4. Configurazione Jellyfin
* **URL di accesso:** `http://jellyfin.home`
* **Unità Quadlet:** `/etc/containers/systemd/jellyfin.container` (collegata a `proxy.network`, senza porte esposte direttamente sull'host).
* **Directory dati persistenti sul server:**
  * Configurazione e metadati: `/var/lib/jellyfin/config` (montata su `/config:Z`)
  * Cache e transcodifica: `/var/lib/jellyfin/cache` (montata su `/cache:Z`)
  * File multimediali condivisi: `/srv/media` montata su `/media` **senza flag `:z` né `:Z`**, con `SecurityLabelDisable=true` nella sezione `[Container]` per evitare che Podman sovrascriva l'etichetta SELinux `samba_share_t` al riavvio.
* **Estratto Quadlet (`/etc/containers/systemd/jellyfin.container`):**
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
* **URL di accesso:** `http://cockpit.home`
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

### 6.5 Montaggio della Share sui Client Linux (`cifs`)
Per montare manualmente la risorsa mappando `uid` e `gid` dell'utente locale:
```bash
mkdir -p ~/Applications/samba
sudo mount -t cifs //192.168.1.111/media ~/Applications/samba -o rw,username=michaela,uid=$(id -u),gid=$(id -g)
```

*(Opzionale)* Per il montaggio su richiesta in `/etc/fstab` (senza bloccare il boot quando il server è spento), salvare `username=...` e `password=...` in `~/.config/samba/credentials` (`chmod 600`) e aggiungere:
```text
//192.168.1.111/media /home/<utente>/Applications/samba cifs credentials=/home/<utente>/.config/samba/credentials,uid=1000,gid=1000,iocharset=utf8,noauto,x-systemd.automount,_netdev 0 0
```