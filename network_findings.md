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
* AdGuard: nessun ruolo nel design di rete → in prova, open point 3.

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
| N2 | media | Cambiare la subnet di casa (ex open point 5) | pronto da eseguire (serve casa vuota) |

### N2 — Cambiare la subnet di casa
Elimina il conflitto residuo della route `/32` (rete esterna con un proprio `.111`). Nuova subnet (decisa 2026-12-22): **`192.168.11.0/24`**, router `192.168.11.1`, NUC `192.168.11.111`. Script: [scripts/homelab-subnet](scripts/homelab-subnet) (`status`, `prepare`, `switch`, `finish`, `rollback`; provato solo in simulazione). In ordine:
1. NUC, **prima del router**: `sudo homelab-subnet prepare` (aggiunge il nuovo IP, il vecchio resta)
2. Router: IP LAN `192.168.11.1/24` e range DHCP; riservare `.111` al NUC
3. Portatile: `~/.ssh/config` → `HostName 192.168.11.111`
4. NUC: `sudo homelab-subnet switch` (gateway, DNS, route Tailscale annunciata, `homelab-wifi`, commenti sysctl)
5. OpenTofu: `nuc_lan_ip` in `OpenTofu/tailscale/nuc.tf` e record `*` in `OpenTofu/cloudflare/dns.tf`; `tofu plan` → `tofu apply` in entrambe, commit degli stati
6. AdGuard: le due `PublishPort` DNS su `192.168.11.111` (quadletman)
7. NUC: `sudo homelab-subnet finish` (toglie il vecchio IP), poi **riavvio** (i container riprendono il DNS nuovo)
8. Verifiche: `https://*.familynet.fyi`, Cockpit, Samba, DNS AdGuard, backup e notifiche, da casa e da remoto
9. Documenti: occorrenze di `192.168.1.` in runbook, `AGENTS.md`, open points, ADR; eliminare lo script

Fonti: https://tailscale.com/kb/1019/subnets · https://tailscale.com/kb/1054/dns · https://tailscale.com/kb/1324/grants · https://tailscale.com/kb/1552/tailscale-services · https://www.rfc-editor.org/rfc/rfc1918
