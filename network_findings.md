# Rete — revisione e decisioni — Home-Lab Intel NUC

Origine: revisione indipendente del design di rete del 2026-12-19 (confronto con best practice), con valutazione applicata.
Gestione: come per [security_issues.md](security_issues.md) — ogni voce si rivede insieme e, una volta applicata (o accettata), si **rimuove** da questo file aggiornando il runbook. Quando il file non ha più voci aperte si chiude il punto 10 di [open_points.md](open_points.md).

## Esito della revisione

| Area | Valutazione | Nota |
|---|---|---|
| Architettura | 🟢 | Servizi host nativi, app rootless dietro un unico proxy, nulla esposto su Internet |
| TLS / Caddy | 🟢 | Solo TLS 1.2/1.3, HTTP/3, nomi sconosciuti rifiutati (HSTS mancante → S13) |
| Rete container | 🟢/🟡 | `pasta` + `127.0.0.1` corretto; Caddy `Network=host` compromesso accettabile (S21) |
| Firewall | 🟡 | Zona giusta ma `tailscale0` implicita (S19), Cockpit su tutte le interfacce (S18) |
| DNS | 🟡 | IP privato nel DNS pubblico (contrario a RFC 1918 §3, funziona) |
| Accesso remoto | 🟡 | Subnet route `/24` più ampia del necessario, conflitti con reti `192.168.1.x` |
| IPv6 | 🟢 | Nessun IPv6 globale; IPv6 Tailscale filtrato come IPv4 |
| Efficienza | 🟡 | In casa i client Linux con Tailscale passano da `tailscale0` |

## Decisione (2026-12-20): route `/32` + nuova subnet + policy Tailscale minima

Dettaglio motivato: [ADR-001](adr/ADR-001-dns-record-pubblico.md) (DNS) · [ADR-002](adr/ADR-002-topologia-rete.md) (accesso remoto).

| Dispositivo | Risoluzione `*.familynet.fyi` | Percorso |
|---|---|---|
| In casa **senza** Tailscale (TV, ospiti) | DNS pubblico Cloudflare → `192.168.1.111` | LAN diretta (invariato) |
| **Con** Tailscale, ovunque | DNS pubblico Cloudflare → `192.168.1.111` | subnet route `/32` verso il solo NUC |

* Design attuale mantenuto (funziona), con tre correzioni: route ridotta al solo NUC (**fatto** 2026-12-20, runbook 2), SSH e quadletman riservati all'admin nella policy Tailscale (**fatto** 2026-12-20, runbook 2.1), subnet di casa non comune (N2).
* AdGuard: nessun ruolo nel design di rete → tenere o rimuovere è deciso nell'open point 3.

Alternative valutate, tenute per il futuro:
* **Split DNS Tailscale** (`familynet.fyi` → AdGuard su `100.65.136.68`, route eliminata): un solo nome ovunque, niente forwarding; richiede AdGuard su IP Tailscale, rewrite `*.familynet.fyi → 100.65.136.68`, nameserver con *Restrict to domain* in console. Da riconsiderare se servisse eliminare del tutto la route.
* **Due nomi** (`*.familynet.fyi` LAN + `*.ts.familynet.fyi` → `100.65.136.68`, secondo certificato wildcard): nessun DNS interno, ma due indirizzi per servizio.

Scartate:
* **Cloudflare Tunnel**: espone i servizi su Internet, TLS terminato da Cloudflare, limiti sui contenuti video (Jellyfin).
* **Headscale**: richiede un server sempre acceso e pubblico.
* **Certificati per servizio**: i nomi finirebbero nei log Certificate Transparency; il wildcard resta la scelta giusta.

---

## Voci aperte

| ID | Priorità | Voce | Stato |
|---|---|---|---|
| N2 | media | Cambiare la subnet di casa (ex open point 5) | rimandato (serve casa vuota) |

### N2 — Cambiare la subnet di casa
Elimina il conflitto residuo della route `/32` (rete esterna con un proprio `.111`). Nuova subnet proposta: `192.168.47.0/24` (o `10.47.0.0/24`), NUC `.111`. In ordine:
1. Router: IP LAN (es. `192.168.47.1`) e range DHCP; riservare `.111` al NUC
2. NUC: IP statico su `eno1` e sul profilo Wi-Fi `home-wifi` (se creato) + variabili in `/usr/local/sbin/homelab-wifi`; prima: (`nmcli con mod <conn> ipv4.addresses 192.168.47.111/24 ipv4.gateway 192.168.47.1`)
3. Cloudflare: record `*` → `192.168.47.111`
4. Tailscale: `sudo tailscale set --advertise-routes=192.168.47.111/32` + approvare in console, togliere la vecchia route
5. Policy Tailscale (runbook 2.1): sostituire `192.168.1.111/32` nei `grants`
6. AdGuard (se tenuto): `PublishPort` DNS su `192.168.47.111` (quadletman)
7. `~/.ssh/config` (`HostName`)
8. Verifiche: `https://*.familynet.fyi`, Cockpit, Samba, da casa e da remoto
9. Runbook, open points, questo file: tutte le occorrenze di `192.168.1.`

Fonti: https://tailscale.com/kb/1019/subnets · https://tailscale.com/kb/1054/dns · https://tailscale.com/kb/1324/grants · https://tailscale.com/kb/1552/tailscale-services · https://www.rfc-editor.org/rfc/rfc1918
