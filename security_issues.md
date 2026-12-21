# Problemi di sicurezza e affidabilità — Home-Lab Intel NUC

Origine: revisioni indipendenti del 2026-12-19 (sola lettura, senza `sudo`): S1–S16 revisione generale, S17–S22 revisione del design di rete con confronto best practice.
Gestione: ogni voce si discute insieme; una volta risolta (o accettata) si **rimuove** da questo file e si aggiorna il runbook. Quando il file è vuoto si chiude il punto aperto collegato in [open_points.md](open_points.md).

| ID | Gravità | Problema |
|---|---|---|
| S22 | 🟢 Bassa | `ip_nonlocal_bind=1` globale → **in attesa della decisione su AdGuard (open point 3)** |

---

## S22 — `ip_nonlocal_bind=1` globale
* **Evidenza:** `/etc/sysctl.d/99-rootless-ports.conf`.
* **Rischio:** basso; impostazione di sistema usata solo per il bind DNS di AdGuard al boot.
* **Correzione:** se AdGuard viene rimosso (open point 3) si toglie; se resta, rimuoverla e affidarsi a `Restart=always` del container, verificando dopo un riavvio.
