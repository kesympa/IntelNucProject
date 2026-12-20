# ADR-003 — Backup: restic nativo sull'host verso Cloudflare R2

* **Stato:** accettata (applicata 2026-12-20)
* **Data:** 2026-12-20
* **Correlati:** [runbook 12](../runbook_home_lab.md) · [ADR-001](ADR-001-dns-record-pubblico.md)

## Contesto

Nessun backup (ex security_issues S3). Da proteggere solo configurazioni e dati piccoli (~130 MB): definizione dei compartment (`quadletman.db`), volumi dei compartment (Jellyfin, AdGuard, Caddy), secret Podman, `/etc`, password Samba. I media (`/srv/media`) sono esclusi. Il NUC non è acceso 24/7.

## Opzioni valutate

* **Destinazione**
  * Cloudflare R2: 10 GB gratuiti, nessun costo di download, account Cloudflare già esistente (dominio). ✅
  * Backblaze B2: 10 GB gratuiti, nato per i backup; account in più.
  * Google Drive / OneDrive via `rclone`: spazio personale, non pensato per backup.
  * Disco USB / NAS: nessuna copia fuori casa.
* **Strumento**
  * `restic`: binario unico, nessun demone, cifratura lato client, deduplica, supporto S3 nativo (R2). ✅
  * `borg`: richiede un server SSH remoto (non R2/B2).
* **Dove gira**
  * Nativo sull'host come root. ✅
  * Container: servirebbe comunque accesso root a tutte le home `qm-*` → nessun isolamento reale, più complessità.

## Decisione

* `restic` (pacchetto Fedora) eseguito da un timer systemd di sistema, repository su **Cloudflare R2** (bucket dedicato, token R2 *Object Read & Write* limitato a quel bucket).
* Copia coerente dei database SQLite in uso (`quadletman.db`, `jellyfin.db`) con l'API di backup SQLite prima di ogni snapshot → nessun servizio fermato.
* Retention 7 giornalieri / 4 settimanali / 6 mensili; `restic check` del 10% dei dati ogni domenica.

## Conseguenze

* Terzo componente nativo sull'host oltre a quadletman e Cockpit (eccezione consapevole all'obiettivo "tutto in container").
* Costo risorse trascurabile: nessun processo residente; un'esecuzione ≈ 7 s, 3 s di CPU, 85 MB di RAM di picco.
* Il provider vede solo dati cifrati, compresi i secret Podman.
* La **password restic** (`/etc/restic/password`) va conservata fuori dal NUC (password manager): senza, il backup è illeggibile.
* Credenziali R2 in `/etc/restic/r2.env` (root, 0600); se il NUC è compromesso l'attaccante può cancellare il bucket → accettato (in alternativa: token senza `delete` + regola di lifecycle, non necessario oggi).
* Nessun avviso in caso di errore (security_issues S7): controllare periodicamente `systemctl status homelab-backup` o i risultati in Cockpit.
* `/srv/media` non è protetto: perdita accettata o da gestire separatamente (open point 9).
