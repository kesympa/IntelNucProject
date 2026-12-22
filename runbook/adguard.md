# AdGuard Home: installare, configurare, rimuovere

DNS che blocca pubblicità e tracker. Provato e rimosso a dicembre 2026; questa procedura serve a rimetterlo.

* **Solo opt-in**: lo usano i dispositivi configurati a mano. Non impostarlo sul router senza un secondo DNS: con il NUC spento tutta la casa resterebbe senza Internet.
* Blocca nomi, non parti di pagina: restano spazi vuoti, pubblicità di YouTube e annunci serviti dal sito stesso. Per il browser rendono di più Firefox + uBlock Origin o Brave.

## 1. Host
`/etc/sysctl.d/99-rootless-ports.conf`:
```ini
net.ipv4.ip_unprivileged_port_start=53
net.ipv4.ip_nonlocal_bind=1
```
```bash
sudo sysctl --system
sudo firewall-cmd --permanent --zone=FedoraServer --add-service=dns && sudo firewall-cmd --reload
```
La prima riga permette al container rootless di usare la porta 53; la seconda di partire anche se l'IP non è ancora attivo al boot. `systemd-resolved` non va toccato.

## 2. Compartment
quadletman → *New* compartment `adguard` → container `ad-guard-home`:

| Campo | Valore |
|---|---|
| Image | `docker.io/adguard/adguardhome:latest` |
| Network | `pasta` |
| Ports | `192.168.11.111:53:53/tcp` · `192.168.11.111:53:53/udp` · `127.0.0.1:3000:3000/tcp` |
| Volume `adguardhome-work` | `/opt/adguardhome/work` (`:Z`) |
| Volume `adguardhome-conf` | `/opt/adguardhome/conf` (`:Z`) |
| Auto update / Restart | `registry` / `always` |

Aggiornamenti automatici (una tantum):
```bash
U=qm-adguard; ID=$(id -u $U); cd / && sudo -u $U XDG_RUNTIME_DIR=/run/user/$ID DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$ID/bus systemctl --user enable --now podman-auto-update.timer
```

## 3. Caddy
quadletman → `caddy` → *Volumes* → `proxy-conf` → *Files* → `Caddyfile`, prima di `handle { abort }`:
```text
	@adguard host adguard.familynet.fyi
	handle @adguard {
		reverse_proxy 127.0.0.1:3000
	}
```
Nel terminale del container `caddy validate --config /etc/caddy/Caddyfile` → `Valid configuration`, poi *Restart*.

## 4. Configurazione
### A. Dal backup
Ripristina utente, upstream, liste e regole della prova (procedura non ancora provata). Fermare il container da quadletman, poi:
```bash
sudo -i
V=/home/qm-adguard/.local/share/containers/storage/volumes/adguard-adguardhome-conf/_data
tar -xzOf /etc/homelab/adguard-backup.tar.gz "${V#/}/AdGuardHome.yaml" > $V/AdGuardHome.yaml
chown --reference=$V $V/AdGuardHome.yaml; chmod 600 $V/AdGuardHome.yaml
```
Riavviare il container. Se il file non è più sul NUC, è nei backup restic (runbook principale, sez. 12).

### B. Da zero
`https://adguard.familynet.fyi` → wizard: interfaccia web *All interfaces* porta **3000**, DNS *All interfaces* porta **53**, creare l'utente. Alla fine il browser va su un indirizzo `:3000` irraggiungibile (normale): riaprire `https://adguard.familynet.fyi`.

| Dove | Impostazione |
|---|---|
| *Settings → DNS settings → Upstream* | `https://dns.quad9.net/dns-query` e `https://cloudflare-dns.com/dns-query` |
| *Bootstrap DNS* | `9.9.9.9` e `1.1.1.1`, nessun indirizzo IPv6 (la rete non ha IPv6 verso Internet) |
| *DNSSEC* | attivo |
| *General settings* | conservazione del *Query Log*: 7 giorni |
| *Filters → DNS blocklists* | *AdGuard DNS filter* + *HaGeZi's Pro* + *HaGeZi's Threat Intelligence Feeds* |

Upstream sempre **cifrati** (`https://`): la linea Vodafone intercetta il DNS in chiaro e risponde al posto di Quad9 e Cloudflare (verificato 2026-12-22).

Più severo: *HaGeZi's Pro++* al posto di *Pro* (un solo livello alla volta: ognuno comprende i precedenti). *Ultimate* rompe spesso i siti.

*Filters → Custom filtering rules*:
```text
@@||familynet.fyi^
@@||tailscale.com^
@@||ts.net^
@@||ntfy.sh^
||googletagservices.com^
||taboola.com^
```
Facoltativa: `||imasdk.googleapis.com^` (annunci prima dei video; alcuni video potrebbero non partire).

## 5. Dispositivi
Un solo DNS, `192.168.11.111`: con un secondo DNS la pubblicità passa.

**Portatile (Linux)** — anche l'IPv6, perché il router annuncia un proprio DNS IPv6:
```bash
nmcli con mod "Wired connection 1" ipv4.dns 192.168.11.111 ipv4.ignore-auto-dns yes ipv6.ignore-auto-dns yes
nmcli con up "Wired connection 1"
# annullare
nmcli con mod "Wired connection 1" ipv4.dns "" ipv4.ignore-auto-dns no ipv6.ignore-auto-dns no
nmcli con up "Wired connection 1"
```
**Android** — *Private DNS* su *Off*; Wi-Fi → rete → *IP settings: Static*, IP attuale del telefono, gateway `192.168.11.1`, prefisso `24`, DNS 1 `192.168.11.111`, DNS 2 vuoto. Annullare: *DHCP* e *Private DNS* su *Automatic*.

**iPhone** — Wi-Fi → ⓘ → *Configure DNS* → *Manual* → solo `192.168.11.111`; *iCloud Private Relay* spento per la rete. Annullare: *Automatic*.

**Browser** — DNS sicuro (*DNS over HTTPS*) disattivato in Firefox, Chrome e Brave, altrimenti saltano AdGuard.

## 6. Verifiche
```bash
dig +short @192.168.11.111 fedoraproject.org                 # un IP
dig +short @192.168.11.111 doubleclick.net                   # 0.0.0.0
dig @192.168.11.111 dnssec-failed.org | grep status          # SERVFAIL
dig +short @192.168.11.111 jellyfin.familynet.fyi            # 192.168.11.111
```
* Dal dispositivo: `http://doubleclick.net` non si apre e compare bloccato nel *Query Log*.
* `https://www.dnsleaktest.com` (test esteso): solo Cloudflare e Quad9. Quad9 può apparire come **Namex Consorzio**, *WoodyNet* o *PCH*. Se compare Vodafone, qualcosa salta AdGuard.

| Sintomo | Cosa fare |
|---|---|
| Un sito non funziona | *Query Log* → nome bloccato → *Unblock* |
| Si vede ancora pubblicità | svuotare la cache del browser; controllare *Query Log*, DNS 2, *Private DNS*, DNS sicuro del browser, VPN |
| Il dispositivo non naviga | NUC spento o container fermo: rimettere il DNS automatico |

## 7. Backup
Solo configurazione, senza *Query Log* (cronologia di navigazione). In `/etc/homelab`, quindi compreso nel backup restic. Contiene l'hash della password: non copiarlo nei repository.
```bash
sudo -i
umask 077
V=/home/qm-adguard/.local/share/containers/storage/volumes/adguard-adguardhome-conf/_data
tar -czf /etc/homelab/adguard-backup.tar.gz -C / "${V#/}/AdGuardHome.yaml" \
  home/qm-adguard/.config/containers/systemd \
  var/lib/quadletman/volumes/caddy/proxy-conf/Caddyfile \
  etc/sysctl.d/99-rootless-ports.conf && tar -tzf /etc/homelab/adguard-backup.tar.gz
systemctl start homelab-backup && echo BACKUP-OK
```
Nell'elenco deve comparire `AdGuardHome.yaml`.

## 8. Rimozione
Nell'ordine:
1. **Dispositivi**: rimettere il DNS automatico (sez. 5), altrimenti restano senza Internet.
2. **Backup** (sez. 7), controllando elenco e `BACKUP-OK`.
3. **Caddy**: togliere il blocco `@adguard` dal `Caddyfile`, validare, *Restart*.
4. **quadletman**: eliminare il compartment `adguard` (elimina anche utente e volumi).
5. **Host**: porte da 80 in su (serve a Caddy), niente bind non locale, firewall chiuso sulla 53:
   ```bash
   sudo -i
   printf '%s\n' '# Rootless containers may bind ports >= 80 (Caddy 80/443)' 'net.ipv4.ip_unprivileged_port_start=80' > /etc/sysctl.d/99-rootless-ports.conf
   sysctl --system >/dev/null; sysctl -w net.ipv4.ip_nonlocal_bind=0
   firewall-cmd --permanent --zone=FedoraServer --remove-service=dns && firewall-cmd --reload
   homelab-healthcheck
   ```
   (`sysctl --system` da solo non riporta a 0 il valore tolto dal file.)
