# Problemi di sicurezza e affidabilità — Home-Lab Intel NUC

Origine: revisioni indipendenti del 2026-12-19 (sola lettura, senza `sudo`): S1–S16 revisione generale, S17–S22 revisione del design di rete con confronto best practice.
Gestione: ogni voce si discute insieme; una volta risolta (o accettata) si **rimuove** da questo file e si aggiorna il runbook. Quando il file è vuoto si chiude il punto aperto collegato in [open_points.md](open_points.md).

| ID | Gravità | Problema |
|---|---|---|
| S18 | 🟢 Bassa | Cockpit in ascolto su tutte le interfacce (`*:9090`) |
| S20 | 🟢 Bassa | Nessun record CAA; token Cloudflare con accesso a tutta la zona |
| S21 | 🟢 Bassa | Caddy `Network=host` raggiunge i servizi di amministrazione su loopback |
| S22 | 🟢 Bassa | `ip_nonlocal_bind=1` globale |

---

## S18 — Cockpit in ascolto su tutte le interfacce
* **Evidenza:** `ss` → `*:9090`; `cockpit.socket` senza drop-in. Oggi bloccato solo dal firewall.
* **Correzione:** drop-in `/etc/systemd/system/cockpit.socket.d/listen.conf` con `[Socket]` / `ListenStream=` / `ListenStream=127.0.0.1:9090` (Caddy e Tailscale Service usano già loopback).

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
