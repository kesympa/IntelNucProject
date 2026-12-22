# ADR-002 — Topologia di rete e accesso remoto

> Aggiornamento 2026-12-22: la subnet di casa è ora `192.168.11.0/24` e il NUC `192.168.11.111`. Gli indirizzi `192.168.1.x` nel testo sono quelli al momento della decisione, che resta valida.

* **Stato:** accettata (applicata 2026-12-20) · modificata 2026-12-21: contesto completato (idea iniziale, topologia finale), nessun cambio di decisione
* **Data:** 2026-12-20
* **Correlati:** [runbook 0.1, 2](../project-plan/runbook_home_lab.md) · [network_findings.md](../project-plan/network_findings.md) · [ADR-001](ADR-001-dns-record-pubblico.md) (DNS) · [ADR-004](ADR-004-accesso-interfacce-amministrazione.md) (interfacce di amministrazione)

Questo ADR descrive il quadro complessivo della rete; ADR-001 e ADR-004 approfondiscono DNS e interfacce di amministrazione.

## Idea iniziale

Tutti i servizi sotto `familynet.fyi`, con lo stesso nome ovunque:
* in casa: accesso diretto in LAN;
* fuori casa: accesso tramite Tailscale, con i nomi risolti verso l'IP Tailscale del NUC.

Non adottata così com'era:
* per far risolvere `familynet.fyi` in modo diverso ai dispositivi Tailscale serviva **AdGuard come resolver + split DNS Tailscale**: componente in più, da evitare (ADR-001);
* **quadletman dietro Caddy** ha il problema uovo-gallina: quadletman gestisce Caddy, quindi un errore di Caddy renderebbe irraggiungibile lo strumento per correggerlo (ADR-004).

## Contesto

Topologia adottata come base: record pubblico `*.familynet.fyi` → `192.168.1.111` (ADR-001); da fuori casa i dispositivi Tailscale arrivano a quell'IP tramite il NUC come subnet router. La route annunciata era `192.168.1.0/24`. Problemi segnalati dalla revisione di rete (2026-12-19):
* ogni dispositivo della tailnet raggiungeva **tutta** la LAN di casa (router, stampanti, TV, IoT);
* conflitto con reti esterne che usano `192.168.1.x` (hotel, amici, hotspot): la rete locale vince e i servizi non si caricano;
* policy Tailscale di default: ogni membro della tailnet raggiunge tutto, compresi SSH e le interfacce di amministrazione.

## Opzioni valutate

### A. Route ridotta a `192.168.1.111/32`
* ✅ Un comando; nomi e accessi invariati; la tailnet vede solo il NUC.
* ✅ La route più specifica vince su reti esterne `192.168.1.0/24`.
* ❌ Conflitto residuo solo se la rete esterna ha un proprio `.111` → risolto cambiando la subnet di casa (network_findings N2).

### B. Split DNS Tailscale (route eliminata)
Dispositivi Tailscale chiedono `familynet.fyi` a un resolver sul NUC che risponde con l'IP Tailscale `100.65.136.68`.
* ✅ Un solo nome, nessuna route, nessun forwarding.
* ❌ Richiede AdGuard (o altro DNS) come componente necessario per l'accesso remoto, configurazione in console, rewrite, porte dedicate (in contrasto con ADR-001).

### C. Due nomi (`*.familynet.fyi` LAN + `*.ts.familynet.fyi` → IP Tailscale)
* ✅ Nessun DNS interno, nessuna route.
* ❌ Due indirizzi per servizio da scegliere a mano (app, segnalibri, TV); secondo certificato wildcard; anche l'IP Tailscale finisce nel DNS pubblico.

### Restrizioni di accesso nella tailnet
* Tailscale filtra per IP/porta, non per nome: i servizi dietro Caddy (stessa porta 443) non si possono distinguere.
* quadletman gestisce i compartment, Caddy compreso: se fosse pubblicato solo tramite Caddy, un errore di Caddy renderebbe irraggiungibile proprio lo strumento per correggerlo (**problema uovo-gallina**).

## Decisione

Topologia finale:

```
                    Cloudflare DNS pubblico: *.familynet.fyi A 192.168.1.111
   CASA (LAN)                                      FUORI CASA (Tailscale)
   dispositivo ──► 192.168.1.111:443               dispositivo ──► tunnel ──► intel-nuc
                     (diretto)                       route 192.168.1.111/32 ──► 192.168.1.111:443
                         │                                                   │
                         └──────────────► Caddy ◄────────────────────────────┘
                                  jellyfin · adguard · cockpit · smb (445) · futuri

   Solo Tailscale (indipendenti da Caddy):
     quadletman.burro-tarpon.ts.net  → solo admin   (unica eccezione: uovo-gallina)
     cockpit.burro-tarpon.ts.net     → riserva
   SSH: LAN · route /32 · IP Tailscale (solo admin)
```

1. **Opzione A**: subnet route `192.168.1.111/32`. Scartate B e C per evitare complessità.
2. **Cambio della subnet di casa** in un secondo momento (network_findings N2) per eliminare il conflitto residuo.
3. **Restrizioni minime nella policy Tailscale (`grants`)**: solo **quadletman** e **SSH** riservati all'admin.
   * quadletman è esposto **solo** come Tailscale Service (`https://quadletman.burro-tarpon.ts.net`), indipendente da Caddy → sempre raggiungibile per riparare Caddy.
   * Tutti gli altri domini restano semplici, sotto Caddy (`*.familynet.fyi`), accessibili a tutti i membri della tailnet con il login di ciascun servizio.
4. Tailscale SSH disattivato: la porta 22 sull'IP Tailscale va a `sshd` (solo chiave), consentita dalla policy solo all'admin.

## Conseguenze

* La tailnet raggiunge solo il NUC; router e altri dispositivi di casa non sono più raggiungibili da remoto.
* In casa i client Linux con `--accept-routes` passano da `tailscale0` (costo minimo, accettato); con Tailscale spento vanno direttamente in LAN.
* Il forwarding IP resta attivo sul NUC (necessario per la route).
* Cockpit resta raggiungibile da tutti i membri via `cockpit.familynet.fyi` (Caddy) e `cockpit.burro-tarpon.ts.net`, protetto dal proprio login (S4 accettato, vedi ADR-004).
* quadletman non è raggiungibile dalla LAN senza Tailscale: accesso di riserva con tunnel SSH (`ssh -L 8080:127.0.0.1:8080 fedora-srv`, runbook 4). Scartati: pubblicazione via Caddy (uovo-gallina, non filtrabile dalla policy Tailscale) e bind su `192.168.1.111` (HTTP in chiaro, interfaccia con escalation a root aperta a tutta la LAN).
* Nessun altro membro deve avere ruolo *Admin* nella tailnet.
* Al cambio subnet aggiornare route, `grants` (`192.168.1.111/32`) e record Cloudflare.
* Split DNS e due nomi restano alternative documentate se in futuro servisse eliminare la route.
