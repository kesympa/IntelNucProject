# ADR-004 — Accesso alle interfacce di amministrazione

* **Stato:** accettata
* **Data:** 2026-12-21
* **Correlati:** [runbook 2.1, 4, 5, 8](../project-plan/runbook_home_lab.md) · [ADR-002](ADR-002-topologia-rete.md) · security_issues S4 (chiuso da questa decisione), S18

## Contesto

Sul NUC ci sono interfacce web con poteri di amministrazione:
* **quadletman** (`127.0.0.1:8080`, HTTP): gestisce tutti i compartment, Caddy compreso; può eseguire azioni come root.
* **Cockpit** (`:9090`, HTTPS proprio): amministrazione dell'host, terminale, login dell'utente `michaela` (gruppo `wheel`).
* **AdGuard Home** e servizi futuri con una propria pagina di amministrazione, oggi dietro Caddy.

Va deciso da dove sono raggiungibili, bilanciando sicurezza e comodità in una rete familiare. La revisione di sicurezza (S4) segnalava Cockpit raggiungibile da tutta la LAN tramite Caddy.

## Opzioni valutate

| Opzione | Pro | Contro |
|---|---|---|
| **A. Dietro Caddy** (`<nome>.familynet.fyi`) | Nome semplice e uniforme; accesso diretto dalla LAN senza Tailscale né tunnel; certificato valido | Pagina di login visibile a tutta la LAN e a tutti i membri della tailnet; la policy Tailscale non distingue i servizi sulla stessa porta 443; dipende da Caddy |
| **B. Solo Tailscale Service** (`<nome>.burro-tarpon.ts.net`) | Raggiungibile solo da dispositivi Tailscale, limitabile per servizio nella policy; indipendente da Caddy | Dalla LAN senza Tailscale serve un tunnel SSH; secondo dominio da ricordare; un Service da definire per ogni interfaccia |
| **C. Tunnel SSH** (`ssh -L …`) | Nulla esposto; solo con la chiave SSH | Scomodo come accesso abituale; solo riserva |
| **D. Porta diretta in LAN limitata per IP** (es. 9090 dal portatile) | Accesso diretto da un solo dispositivo | IP fissi da mantenere, certificato self-signed, in contrasto con S18 |
| **E. fail2ban / protezione dai tentativi** | Rallenta i tentativi di password | Dietro proxy (Caddy, Tailscale Serve) vede solo `127.0.0.1`: inefficace; servizio residente in più. (`pam_faillock` resta un'opzione possibile, indipendente dall'IP) |

## Decisione

* **quadletman: solo Tailscale Service** (opzione B), riservato all'admin nella policy Tailscale (ADR-002), con tunnel SSH come riserva (opzione C).
  Motivo principale: il **problema uovo-gallina** — quadletman gestisce Caddy; se fosse raggiungibile solo tramite Caddy, un errore di Caddy renderebbe irraggiungibile lo strumento per correggerlo.
* **Cockpit, AdGuard e ogni altra interfaccia: dietro Caddy** (opzione A), con nome semplice `*.familynet.fyi` e accesso diretto dalla LAN, protetti dal proprio login.
  * Cockpit mantiene anche il Tailscale Service `cockpit.burro-tarpon.ts.net` come accesso indipendente da Caddy.
* Servizi futuri con pagina di amministrazione (come AdGuard): **dietro Caddy per default**. Metterli tutti solo dietro Tailscale sarebbe eccessivo per una rete familiare e creerebbe troppe eccezioni al dominio abituale (`*.familynet.fyi` per l'uso, `*.ts.net` per l'amministrazione, tunnel dalla LAN). Eccezioni solo per strumenti con lo stesso problema uovo-gallina di quadletman.

## Conseguenze

* S4 (Cockpit esposto alla LAN tramite Caddy) è **accettato**: chiunque in LAN o nella tailnet vede la pagina di login di Cockpit. Mitigazioni: password robusta, SSH solo con chiave, nessun ospite con ruolo admin in Tailscale.
* La sicurezza delle interfacce dietro Caddy dipende dal login di ciascun servizio: usare password robuste e diverse per Cockpit, AdGuard e i servizi futuri.
* S18 (Cockpit solo su `127.0.0.1`) resta compatibile: Caddy e Tailscale Serve raggiungono Cockpit via loopback.
* Possibile rafforzamento futuro senza cambiare questa decisione: `pam_faillock` (blocco temporaneo dell'account dopo N password errate, indipendente dall'IP).
* Da rivalutare se la LAN ospitasse dispositivi non fidati in numero rilevante (es. rete ospiti non separata) o se entrassero nella tailnet persone esterne alla famiglia.
