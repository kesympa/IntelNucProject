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
  * File multimediali: cartella locale montata in sola lettura su `/media:ro,Z` (es. `/srv/media`).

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