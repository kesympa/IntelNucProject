# Cambiare la subnet di casa

Procedura usata il 2026-12-22 (`192.168.1.0/24` → `192.168.11.0/24`). Si cambiano i primi tre numeri; il NUC resta `.111` e il router `.1`.

Esempio usato sotto: da `192.168.11` a `192.168.50`. **Sostituire `192.168.50` con la subnet scelta** (evitare `192.168.0`, `192.168.1` e altre molto comuni).

## Prima di iniziare
* Farlo da casa, quando nessuno usa la rete. Durata dell'interruzione: dal passo 2 al 6.
* Monitor e tastiera pronti per il NUC.
* Portatile collegato alla LAN, comandi `tp`/`ta` funzionanti (`tp tail` e `tp cloud` → `No changes`).
* ⚠️ **Il NUC va preparato prima del router.** Ha IP e gateway statici: cambiando prima il router non sarebbe più raggiungibile.

## Procedura

### 1. NUC: aggiungere il nuovo IP
```bash
cd ~/Documents/Inte_NUC_Project/Docs/runbook
scp homelab-subnet fedora-srv:
ssh -t fedora-srv 'sudo install -m 700 homelab-subnet /usr/local/bin/ && sudo homelab-subnet prepare 192.168.11 192.168.50'
```
Atteso: entrambi gli IP su `eno1` e `OK` finale. Altrimenti fermarsi qui.

### 2. Router
* IP LAN `192.168.50.1/24`, nuovo range DHCP, `.111` riservato al NUC o escluso.
* Ricollegare il portatile e controllare che abbia un IP `192.168.50.x` (`ip -4 -br a`).

### 3. Portatile
`~/.ssh/config` → `HostName 192.168.50.111`. Alla prima connessione SSH chiede di confermare l'host.

Se il portatile usa AdGuard come DNS manuale:
```bash
nmcli con mod "Wired connection 1" ipv4.dns 192.168.50.111
```
Va applicato (`nmcli con up "Wired connection 1"`) solo dopo il passo 6; fino ad allora tornare al DNS del router (`ipv4.dns "" ipv4.ignore-auto-dns no`).

### 4. NUC: passare alla nuova rete
```bash
ssh -t fedora-srv 'sudo homelab-subnet switch 192.168.11 192.168.50'
```
Cambia gateway, DNS, route annunciata a Tailscale, variabili di `homelab-wifi` (e profilo `home-wifi`, se esiste). Se il nuovo router non risponde non modifica nulla.

### 5. OpenTofu: Tailscale e DNS
| File | Valore |
|---|---|
| `OpenTofu/tailscale/nuc.tf` | `nuc_lan_ip = "192.168.50.111"` |
| `OpenTofu/cloudflare/dns.tf` | record `*`: `content = "192.168.50.111"` |

```bash
ta tail     # atteso: 0 to add, 2 to change, 0 to destroy (policy e route)
ta cloud    # atteso: 0 to add, 1 to change, 0 to destroy (record *)
```
Rispondere `yes` solo se il riepilogo coincide. I nomi `*.familynet.fyi` possono impiegare ~5 minuti. Commit dei due file e dei due `terraform.tfstate`.

### 6. AdGuard (se presente)
quadletman (`https://quadletman.burro-tarpon.ts.net`) → compartment `adguard` → le due `PublishPort` sulla 53 (tcp e udp) su `192.168.50.111`, poi riavviare il container. Non toccare `127.0.0.1:3000`.

### 7. NUC: togliere il vecchio IP e riavviare
```bash
ssh -t fedora-srv 'sudo homelab-subnet finish 192.168.11 192.168.50 && sudo reboot'
```
Si rifiuta se AdGuard ascolta ancora sul vecchio IP o se c'è una sessione SSH aperta su di esso. **Il riavvio è necessario**: i container riprendono il DNS nuovo e Tailscale si ricollega con il nuovo IP.

### 8. Altri dispositivi
Quelli con IP fisso (stampanti, ecc.), con DNS AdGuard manuale o con Samba collegato via IP.

## Verifiche
```bash
tp tail; tp cloud                                           # No changes
ssh fedora-srv 'bash homelab-subnet status 192.168.11 192.168.50; systemctl --failed'
dig +short jellyfin.familynet.fyi                           # → 192.168.50.111
curl -sI https://jellyfin.familynet.fyi | head -1           # risposta HTTP (302)
dig +short @192.168.50.111 doubleclick.net                  # AdGuard → 0.0.0.0
ip route show table 52 | grep 192.168.50.111                # route Tailscale attiva
ssh -t fedora-srv 'sudo homelab-notify "NUC: test" "nuova subnet" 3 && sudo systemctl start homelab-backup && sudo homelab-healthcheck'   # notifica, backup, "OK"
```
* Jellyfin dalla TV, cartella Samba.
* **Da fuori casa**: telefono in rete mobile con Tailscale → `https://jellyfin.familynet.fyi`.

## Pulizia e documenti
```bash
ssh -t fedora-srv 'sudo rm -f /usr/local/bin/homelab-subnet ~/homelab-subnet'
```
* Aggiornare gli indirizzi in `Docs/AGENTS.md`, `Docs/project-plan/` e in questo file (`grep -rn '192\.168\.11\.' Docs --include=*.md`); negli ADR solo la nota iniziale.
* Dopo qualche giorno: `sudo rm -rf /root/homelab-subnet-backup-192.168.50` sul NUC.

## Tornare indietro
1. Router: IP LAN e DHCP di prima; `HostName` di prima nel portatile.
2. `ssh -t fedora-srv 'sudo homelab-subnet rollback 192.168.11 192.168.50'` (stessi argomenti, nello stesso ordine).
3. Se già fatti: rimettere i valori di prima in OpenTofu (`ta tail`, `ta cloud`) e in AdGuard.
4. Riavviare il NUC. Resta anche il nuovo IP; per toglierlo: `sudo nmcli con mod "Wired connection 1" ipv4.addresses 192.168.11.111/24 && sudo nmcli device reapply eno1`.

Se il NUC non è raggiungibile: gli stessi comandi da monitor e tastiera.

## Problemi già visti
| Sintomo | Causa |
|---|---|
| Un nome risolve ancora al vecchio IP dopo l'apply | cache DNS, attendere ~5 minuti |
| Prima del riavvio il NUC risulta offline in Tailscale o manca la nuova route | connessione rimasta legata al vecchio IP: si risolve con il passo 7 |
| Errori `i/o timeout` di AdGuard nel log subito dopo l'avvio | normali se spariscono e il DNS risponde |
