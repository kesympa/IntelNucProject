# Progetto torrent — dalla ricerca alla TV

* **Stato:** in progettazione, nulla installato (open point 1)
* **Aggiornato:** 2026-12-22

## 1. Obiettivo

Trovare un film o una serie, scaricarlo sul NUC e vederlo in TV con Jellyfin, senza passare dal computer.

Problemi da risolvere, in ordine di fastidio:
1. **trovare il torrent**
2. **trovare i sottotitoli**
3. ~~vederlo in TV~~: già risolto con Jellyfin

## 2. Requisiti

* Tutto il traffico torrent passa da **CyberGhost** (abbonamento attivo): se la VPN cade, il download si ferma.
* Notifica **ntfy** a download completato.
* I file finiti arrivano nella libreria giusta, `Adulti` o `Bestiette` (runbook 9.2).
* Adulti in inglese, bambini in italiano (runbook 6.2).
* Tutto in compartment quadletman, interfacce dietro Caddy, segreti come secret (mai nei documenti).
* Semplice da mantenere.

## 3. Vincoli

* **Il NUC non è sempre acceso**: a NUC spento i download si fermano e riprendono all'avvio. Si accende anche da fuori casa con Alexa (runbook 1.8).
* **Spazio**: quota di 200 GB su `/srv/media`, circa 142 GB liberi.
* **Memoria**: 8 GB, circa 6,9 GB disponibili: non è un limite per nessuna delle opzioni.
* **Niente port forwarding con CyberGhost** (sezione 4).

## 4. Port forwarding: cosa cambia

Due computer si scambiano un torrent solo se almeno uno dei due accetta connessioni in arrivo.

| | Altri utenti raggiungibili | Altri utenti non raggiungibili |
|---|---|---|
| **Noi con port forwarding** | sì | sì |
| **Noi senza** (CyberGhost) | sì | **no** |

* Titoli popolari: molti utenti raggiungibili, nessuna differenza pratica.
* Titoli rari o vecchi: possono essere lenti o non completarsi.
* Non dipende da quanto si condivide: anche senza port forwarding si invia agli utenti a cui si è collegati.
* Aprire una porta sul router non serve: il traffico esce dalla VPN, non dalla linea di casa.
* **Spegnere la VPN non aiuta**: la linea di casa è dietro CGNAT, quindi non riceve connessioni nemmeno senza VPN; in più mostrerebbe l'IP di casa agli altri utenti. Nessun interruttore: il blocco a VPN spenta resta sempre attivo.
* Per un titolo raro: provare un altro torrent con più fonti (*seed*) o lasciarlo in coda più a lungo.
* gluetun lo gestisce solo con Private Internet Access, ProtonVPN, Perfect Privacy e PrivateVPN. Cambiare VPN solo se diventa un problema reale.

## 5. Opzioni

| | A. qBittorrent con ricerca | B. Stack completo (come Mauro) |
|---|---|---|
| **Come si usa** | Si cerca nella pagina di qBittorrent, si sceglie un risultato e la categoria (es. *Film Adulti*) | Si chiede il titolo in Seerr; il resto è automatico |
| **Trovare il torrent** | una sola ricerca su più siti, scelta a mano | automatico, secondo regole di qualità e lingua |
| **Nomi e cartelle** | cartella dalla categoria, nome da sistemare a mano | automatici |
| **Sottotitoli** | plugin Open Subtitles di Jellyfin | plugin di Jellyfin oppure Bazarr |
| **Container** | 2: gluetun, qBittorrent | 6–8: + Prowlarr, Radarr, Sonarr, Seerr, eventuali Bazarr e Byparr |
| **Impegno** | basso | configurazione iniziale lunga, più parti che si possono rompere |

**Proposta: partire da A e aggiungere B solo se serve.** gluetun, qBittorrent, cartelle e notifiche restano gli stessi. Se scegliere i risultati e rinominare i file diventa noioso, si aggiungono Prowlarr, Radarr e Sonarr; Seerr per ultimo.

### Ricerca nell'opzione A (plugin Python)
* I plugin sono piccoli script Python, uno per sito, eseguiti da qBittorrent: nessun container in più.
* L'immagine `linuxserver/qbittorrent` contiene già Python 3; ricerca e installazione dei plugin sono disponibili nella pagina web (scheda *Search* → *Search plugins*).
* I plugin restano nel volume `/config`, quindi sopravvivono agli aggiornamenti dell'immagine.
* La ricerca passa anch'essa dalla VPN, perché usa la rete di qBittorrent.
* Sicurezza: codice di terzi. Partire da quelli ufficiali; gli altri solo dopo averli letti. Il container vede solo `/srv/media`.
* I plugin si rompono quando un sito cambia: vanno aggiornati ogni tanto.
* Evoluzione possibile senza passare a B: Prowlarr come unica fonte di ricerca, con un plugin per qBittorrent.

### Container dell'opzione B
| Container | Compito | Serve? |
|---|---|---|
| gluetun | tunnel VPN, blocca tutto se cade | sì (anche in A) |
| qBittorrent | scarica | sì (anche in A) |
| Prowlarr | elenco dei siti di ricerca, condiviso con Radarr e Sonarr | sì |
| Radarr | film: cerca, sceglie, passa a qBittorrent, rinomina e archivia | sì |
| Sonarr | come Radarr, per le serie, compresi i nuovi episodi | sì |
| Seerr | pagina semplice per richiedere i titoli | facoltativo: si può usare direttamente Radarr/Sonarr |
| Bazarr | sottotitoli | facoltativo (sezione 6) |
| Byparr | aiuta Prowlarr con i siti protetti da controlli anti-bot | solo se un sito lo richiede |

Di Mauro non interessano: Grimmory e il suo database, LazyLibrarian (libri).

### Dallo stack di Mauro (`Other/Mauro/arrstack.yaml`)
* Da riprendere: una sola radice per download e librerie (spostamenti immediati).
* Da **non** copiare: nel file non c'è una VPN e qBittorrent pubblica la porta 6881 direttamente; Prowlarr, Radarr, Sonarr e Bazarr montano `docker.sock`, che dà il controllo dell'host.

## 6. Sottotitoli: Jellyfin o Bazarr

Si sovrappongono: usarne **uno solo**.

| | Plugin Open Subtitles | Bazarr |
|---|---|---|
| Fonti | solo OpenSubtitles | molte |
| Automatico | sì, attività pianificata *Download Missing Subtitles* | sì, e sostituisce i sottotitoli se ne trova di migliori |
| Richiede | solo le credenziali (già installato) | un container in più; è pensato per affiancare Radarr e Sonarr |

**Proposta:** plugin di Jellyfin; Bazarr solo con l'opzione B e se i sottotitoli trovati non bastano.

## 7. Schema dell'opzione A

```
telefono/PC → https://torrent.familynet.fyi → Caddy → qBittorrent (ricerca, scelta, categoria)
                                                        │ rete solo attraverso gluetun
                                                        ▼
                                                 gluetun → CyberGhost → Internet
download → Download/incompleti → cartella della categoria (es. Adulti/Film) → Jellyfin → TV
                                   └→ notifica ntfy
```

## 8. Da verificare prima di costruire

* gluetun con CyberGhost in un container **rootless** (`NET_ADMIN`, `/dev/net/tun`): è il punto più incerto, da provare per primo.
* gluetun usa CyberGhost via OpenVPN: servono utente, password, certificato e chiave di una configurazione manuale creata nell'account CyberGhost (non il login normale).
* Quali Paesi CyberGhost permettono il torrent.
* quadletman: container che usa la rete di un altro container.
* Permessi di scrittura su `/srv/media` (ACL come per Jellyfin, runbook 6).
* Prove finali: IP visto dal container = CyberGhost; a gluetun fermo qBittorrent non ha rete; nessun DNS leak.

## 9. Decisioni

| Decisione | Esito |
|---|---|
| Opzione A o B | **da decidere** |
| Sottotitoli | proposta: plugin di Jellyfin |
| File finiti | proposta: direttamente nella libreria, tramite la categoria |

## Fonti

* gluetun, CyberGhost: https://github.com/qdm12/gluetun-wiki/blob/main/setup/providers/cyberghost.md
* gluetun, port forwarding: https://github.com/qdm12/gluetun-wiki/blob/main/setup/advanced/vpn-port-forwarding.md
* qBittorrent, plugin di ricerca: https://github.com/qbittorrent/search-plugins/wiki
* Bazarr: https://www.bazarr.media/ · Seerr: https://docs.seerr.dev/ · Attività di Jellyfin: https://jellyfin.org/docs/general/server/tasks
