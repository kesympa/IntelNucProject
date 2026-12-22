# ADR-005 — Gerarchia delle cartelle media

* **Stato:** accettata
* **Data:** 2026-12-22
* **Correlati:** [runbook 6.2, 9, 9.2](../project-plan/runbook_home_lab.md) · open point 1 (torrent)

## Contesto

`/srv/media` aveva cartelle con nomi misti, per tipo e per persona (`Anime`, `Film Miki`, `Film per Tutti`, `Music`). I bambini condividono l'account Jellyfin `Bestiette` e hanno film, serie e musica propri; i due adulti condividono gli stessi contenuti e un unico account (`Adulti`), e non vogliono vedere quelli dei bambini. La struttura va fissata prima del client torrent.

## Opzioni valutate

| Opzione | Pro | Contro |
|---|---|---|
| **A. Prima il pubblico, poi il tipo** (`Bestiette/Film`) | Chiaro a chi è destinato ogni file; una libreria per cartella, accesso per utente | Un contenuto per tutti va messo da una sola parte |
| **B. Prima il tipo, poi il pubblico** (`Film/Bestiette`) | Stesso risultato in Jellyfin | Contenuti della stessa persona sparsi in più cartelle |
| **C. Librerie uniche + classificazione per età** | Meno cartelle | Una classificazione mancante o errata mostra ai bambini un film per adulti |

## Decisione

**Opzione A**, una libreria Jellyfin per cartella, accesso alle librerie per utente. Gli anime hanno cartella e libreria proprie (`Adulti/Anime`). Download del torrent in `Download/`, fuori dalle librerie ma nella stessa quota.

## Conseguenze

* Un nuovo contenuto va nella cartella del suo pubblico, con i nomi della convenzione Jellyfin.
* La separazione vale solo in Jellyfin: via Samba gli utenti del gruppo `media` vedono tutto.
* Spostamenti tra `Download/` e le librerie immediati (stesso filesystem e stessa quota).
