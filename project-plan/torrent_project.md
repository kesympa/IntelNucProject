# Progetto torrent — dalla ricerca alla TV

* **Stato:** approvato il 2026-12-22, nulla installato (open point 1)
* **Piano:** [torrent_plan.md](torrent_plan.md)
* **Aggiornato:** 2026-12-22

## 1. Obiettivo

Chiedere un film o una serie, trovarlo già in Jellyfin sulla TV, con il nome giusto. Oggi i passaggi più fastidiosi sono, in ordine: **trovare il torrent**, **trovare i sottotitoli**, **rinominare i file**.

**Obiettivi**
* Ricerca, download, rinomina e archiviazione automatici, con la possibilità di scegliere il torrent a mano.
* Tutto il traffico torrent solo attraverso **CyberGhost**.
* Notifica **ntfy** quando il titolo è pronto da vedere.
* Contenuti nella libreria giusta: `Adulti` o `Bestiette` (runbook 9.2).

**Fuori dal progetto**
* Libri e musica; Bazarr: i sottotitoli restano al plugin Open Subtitles di Jellyfin (lo configura l'utente).
* Interruttore per spegnere la VPN; accesso da Internet senza Tailscale.

**Da evitare assolutamente**
* Traffico torrent con l'IP di casa, anche solo per pochi secondi all'avvio.
* Contenuti per adulti nelle cartelle di `Bestiette`.
* Disco di sistema pieno o altri servizi bloccati.

## 2. Vincoli

* **NUC non sempre acceso**: i download riprendono da soli all'avvio; si accende con Alexa (runbook 1.8).
* **Spazio**: quota di 200 GB su `/srv/media`, circa 142 GB liberi.
* **Memoria**: circa 6,9 GB disponibili. Radarr, Sonarr e Prowlarr usano ~400 MB a riposo (dati di altri utenti), gli altri tre sono stimati sotto 1 GB in totale.
* **CPU**: quasi zero a riposo. In download il costo è la cifratura della VPN; lo streaming diretto pesa poco e la transcodifica usa la GPU. Download e streaming insieme sono previsti.
* **Niente port forwarding** con CyberGhost: due utenti si collegano solo se almeno uno accetta connessioni in arrivo, quindi i titoli rari possono non completarsi. Spegnere la VPN non aiuterebbe (linea dietro CGNAT). Accettato.
* **Regole del progetto** (AGENTS.md): compartment quadletman, segreti inseriti dall'utente come secret, immagini aggiornate come gli altri servizi.

## 3. Opzioni valutate

| | A. qBittorrent con plugin di ricerca | A + mnamer | **B. Stack completo** (scelta) |
|---|---|---|---|
| Ricerca | a mano, più siti insieme | come A | automatica, oppure a mano da un elenco |
| Rinomina | a mano | automatica, indovina dal nome del file | automatica, titolo e anno noti in partenza |
| Container | 2 | 2 + script nostro | 6 |
| Impegno | basso | medio | configurazione iniziale più lunga |

**Scelta dell'utente (2026-12-22): B senza Bazarr**, perché elimina ricerca e rinomina a mano. Dallo stack di Mauro si riprende l'idea, non il file: lì non c'è VPN e più container montano `docker.sock`.

## 4. Container

Un solo compartment `torrent` (utente `qm-torrent`), rete interna comune.

| Container | Compito | Vede `/srv/media` | Indirizzo |
|---|---|---|---|
| gluetun | tunnel CyberGhost e blocco se cade | no | — |
| qBittorrent | scarica, **solo** nella rete di gluetun | sì | `torrent.familynet.fyi` |
| Prowlarr | siti di ricerca per Radarr e Sonarr | no | `prowlarr.familynet.fyi` |
| Radarr | film: cerca, sceglie, rinomina, archivia | sì | `radarr.familynet.fyi` |
| Sonarr | lo stesso per serie e anime | sì | `sonarr.familynet.fyi` |
| Seerr (**rimandato**, 2026-12-22) | pagina semplice per chiedere i titoli | no | `seerr.familynet.fyi` |

Byparr (siti con controlli anti-bot) solo se un sito lo richiede.

```
Seerr ─▶ Radarr / Sonarr ─▶ Prowlarr ─(proxy di gluetun)─▶ siti di ricerca
              │
              ├─▶ qBittorrent ══ gluetun ══▶ CyberGhost ─▶ Internet
              │        └─ Download/incompleti → Download/completati
              └─ a fine download: collega e rinomina ─▶ Adulti/… o Bestiette/… ─▶ Jellyfin ─▶ TV
                                                   └─▶ ntfy "pronto"
```

## 5. VPN

* gluetun con OpenVPN. Servono utente, password, certificato e chiave di una **configurazione manuale** creata nell'account CyberGhost: diversi dal login. Li inserisce l'utente come secret; gluetun li legge dai file dei secret, non da variabili d'ambiente.
* Paese: uno in cui CyberGhost consente il torrent, impostato sia nella configurazione CyberGhost sia in gluetun.
* **Due protezioni indipendenti** se la VPN cade: il firewall di gluetun lascia uscire il traffico solo dalla VPN; qBittorrent è impostato per usare solo la VPN (interfaccia `tun0`). Il download si ferma e riprende quando la VPN torna. qBittorrent parte solo quando gluetun è attivo e viene **riavviato insieme a lui** (anche dopo un aggiornamento automatico), altrimenti resterebbe senza rete.
* Anche le ricerche di Prowlarr passano dalla VPN, con il proxy HTTP interno di gluetun. Radarr, Sonarr e Seerr usano la linea normale (solo dati sui titoli).
* Nella rete della VPN stanno **solo** gluetun e qBittorrent.
* La pagina di qBittorrent è pubblicata dal container gluetun, solo su `127.0.0.1` e su una porta diversa da 8080 (quadletman).
* Nessuna porta aperta sul router o in firewalld.

## 6. File e permessi

* qBittorrent, Radarr e Sonarr montano **`/srv/media` nello stesso percorso** (`/data`): necessario per collegare i file senza copiarli.
* A fine download Radarr/Sonarr creano un *hard link* nella libreria: il torrent continua a condividere e lo spazio è occupato una volta sola.
* Condivisione: si ferma a rapporto 1,0 o dopo 7 giorni, poi il torrent viene rimosso da `Download`. I giorni potrebbero contare solo a NUC acceso. Il film resta in libreria.
* Eliminando un film da Jellyfin prima di quel momento, lo spazio si libera solo quando viene rimosso anche il torrent.
* Scrittura: ACL per `qm-torrent` su `/srv/media`, come per Jellyfin (runbook 6). Nei container si usa l'utente root del container, che sull'host è `qm-torrent`.
* `SecurityLabelDisable` solo per i tre container che montano `/srv/media`, per lo stesso motivo di Jellyfin (etichetta Samba); per gluetun solo se la fase 1 mostra che serve per `/dev/net/tun`.
* Nomi come da runbook 9.2: `Titolo (Anno)/Titolo (Anno).ext`, `Season 01/Titolo S01E01 - Episodio.ext`. Le cartelle nuove avranno il titolo **inglese** anche per i bambini (Radarr e Sonarr usano una sola lingua per i nomi); Jellyfin mostra comunque il titolo italiano. Le cartelle esistenti non cambiano nome. Alla fine si aggiorna il runbook 9.2.
* I titoli già presenti vengono importati in Radarr/Sonarr **senza rinominarli**, così non vengono scaricati di nuovo.
* Un titolo eliminato da Jellyfin non deve essere riscaricato: in Radarr/Sonarr si attiva l'opzione che smette di seguire i titoli eliminati.

## 7. Destinazioni e qualità

| Per chi | Cartelle | Lingua originale del titolo | Audio | Profilo |
|---|---|---|---|---|
| Adulti | `Adulti/Film`, `Adulti/Serie`, `Adulti/Anime` | inglese, giapponese, italiano | originale | `Originale` (predefinito) |
| Adulti | le stesse | tutte le altre | italiano | `Italiano` |
| Bambini | `Bestiette/Film`, `Bestiette/Serie` | qualsiasi | **italiano obbligatorio** | `Italiano` |

* Il profilo non cambia da solo in base alla lingua originale: per un titolo di altra lingua (es. francese, coreano) si sceglie `Italiano` nella richiesta.
* **Un titolo, una destinazione**: ogni film o serie esiste una volta sola, per gli adulti o per i bambini.
* Serie: **una stagione per richiesta**. Eliminazione a mano; avviso ntfy a 80%, 90% e 95% di spazio usato.
* Siti di ricerca: solo pubblici.

* Qualità: 1080p preferita, 720p accettata, **niente 4K**; massimo indicativo 15 GB a film, 4 GB a episodio.
* Nessuna sostituzione automatica con versioni migliori: evita download doppi e conserva i sottotitoli già scaricati.
* Radarr e Sonarr non avviano nuovi download sotto 20 GB liberi. Più download insieme possono superare la soglia: la protezione vera resta la quota (runbook 9.1).
* Se la ricerca automatica non trova o sceglie male: ricerca interattiva in Radarr/Sonarr, si sceglie dall'elenco.

## 8. Accesso e notifiche

* Interfacce dietro Caddy con login proprio, da LAN e Tailscale (ADR-004).
* Seerr: si entra con l'account Jellyfin `Adulti`. `Bestiette` **non** viene abilitato.
* Seerr si collega a Jellyfin una volta con l'account `Admin`, inserito dall'utente.
* ntfy: da Radarr e Sonarr all'**archiviazione** (titolo pronto), non a fine download; più gli avvisi di errore. Argomento ntfy separato da quello di sistema, così lo può seguire anche il marito senza gli avvisi del server.
* Dopo l'archiviazione Radarr e Sonarr avvisano Jellyfin di aggiornare la libreria (chiave API dedicata, come secret o inserita dall'utente), così alla notifica il titolo è già visibile.
* Seerr, Radarr e Sonarr raggiungono Jellyfin passando da Caddy (`jellyfin.familynet.fyi`): Jellyfin è in un altro compartment e ascolta solo su `127.0.0.1`. Percorso da provare in fase 3.

## 9. Fasi

Ogni fase si ferma se la verifica non passa.

1. **Prova della VPN** (usa e getta): gluetun rootless si collega a CyberGhost. È il punto più incerto (`NET_ADMIN`, `/dev/net/tun`, SELinux). Se non funziona ci si ferma e si decide insieme: nessun ripiego automatico su container con privilegi di root.
2. **qBittorrent + gluetun**, con un torrent libero di prova (es. immagine Fedora).
3. **Prowlarr, Radarr, Sonarr**, prima un film e una serie per `Adulti`, poi uno per `Bestiette`.
4. **Seerr**: rimandato, si usano Radarr e Sonarr direttamente.
5. **Chiusura**: copia coerente dei database delle nuove applicazioni nel backup restic (`/home/qm-*` è già incluso), controlli nell'healthcheck, runbook, ADR.

**Ritorno indietro:** riassegnare i file scaricati a `michaela:media`, poi eliminare il compartment `torrent`, i blocchi in Caddy e l'ACL. Jellyfin e i file esistenti non dipendono da questo progetto.

## 10. Verifiche finali

* IP visto da qBittorrent = CyberGhost, diverso da quello di casa; nessun DNS leak.
* gluetun fermo, riavviato, e dopo un riavvio del NUC: qBittorrent **mai** in rete senza VPN, e torna a funzionare da solo.
* Un film aggiunto in Radarr arriva in Jellyfin con nome corretto, visibile solo all'account giusto, con notifica ntfy.
* Hard link: spazio occupato una sola volta; file modificabili da Samba ed eliminabili da Jellyfin.
* Streaming fluido durante un download.

## 11. Da verificare durante la costruzione

* Rete condivisa in quadletman: rete del container gluetun oppure pod con soli gluetun e qBittorrent. Si sceglie quella che supera le verifiche della sezione 10.
* Seerr: scelta di cartella e profilo per singola richiesta. Se non è possibile, i titoli per bambini si aggiungono da Radarr/Sonarr.

## Fonti

* gluetun: https://github.com/qdm12/gluetun-wiki (CyberGhost, secret, proxy HTTP, port forwarding)
* Percorsi e hard link: https://trash-guides.info/File-and-Folder-Structure/
* Radarr, Sonarr, Prowlarr: https://wiki.servarr.com/ · Seerr: https://docs.seerr.dev/
