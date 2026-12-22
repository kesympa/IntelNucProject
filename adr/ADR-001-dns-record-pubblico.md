# ADR-001 — Risoluzione dei nomi `*.familynet.fyi`: record pubblico con IP privato

> Aggiornamento 2026-12-22: la subnet di casa è ora `192.168.11.0/24` e il NUC `192.168.11.111`. Gli indirizzi `192.168.1.x` nel testo sono quelli al momento della decisione, che resta valida.

* **Stato:** accettata
* **Data:** 2026-12-20
* **Correlati:** [runbook 3](../project-plan/runbook_home_lab.md) · [network_findings.md](../project-plan/network_findings.md) · [ADR-002](ADR-002-topologia-rete.md)

## Contesto

I servizi (Jellyfin, AdGuard UI, Cockpit, Samba, futuri) devono essere raggiungibili con lo stesso nome:
* in casa, da dispositivi **senza** Tailscale (TV, ospiti);
* da fuori casa, da dispositivi **con** Tailscale.

Oggi Cloudflare pubblica `*.familynet.fyi A 192.168.1.111`: un IP privato nel DNS pubblico.

```
dispositivo → router (192.168.1.1) → Cloudflare → "192.168.1.111" → dispositivo
```

Problemi segnalati dalla revisione di rete (2026-12-19):
* contrario all'indicazione di RFC 1918 §3 (gli indirizzi privati non dovrebbero comparire nel DNS pubblico);
* rivela la subnet di casa;
* router o reti ospiti con *DNS rebind protection* possono scartare la risposta.

## Opzioni valutate

### A. Record pubblico (situazione attuale)
* ✅ Funziona in casa senza configurazione, anche per dispositivi con DNS cifrato proprio (DoH/DoT, Android *Private DNS*).
* ✅ Funziona da fuori con Tailscale (route verso `192.168.1.111`, ADR-002).
* ✅ Nessun componente in più, nessuna dipendenza da router o NUC per la risoluzione.
* ❌ Subnet di casa visibile; possibile blocco da *rebind protection*.

### B. Override DNS locale sul router
Il router risponde direttamente per `familynet.fyi` ai dispositivi di casa (es. dnsmasq `address=/familynet.fyi/192.168.1.111`); il record pubblico si può eliminare.

```
dispositivo → router: "familynet.fyi? lo so io: 192.168.1.111" → dispositivo
```
* ✅ Nulla di pubblico; router sempre acceso, nessuna ridondanza da gestire; certificato non toccato (DNS-01 non usa il record `*`).
* ❌ Il router deve supportare record locali, idealmente wildcard. **Il Vodafone Station 6 di casa non lo supporta** → opzione non disponibile.
* ❌ Dispositivi con DNS cifrato proprio scavalcano il router e non risolvono più i nomi.
* ❌ Da fuori casa serve comunque split DNS Tailscale verso un resolver raggiungibile in tailnet.

### C. AdGuard Home sul NUC come DNS
Unica alternativa a B con l'hardware attuale.
* Come DNS della casa (DHCP del router): se il NUC è spento la casa resta senza Internet → richiede ridondanza, non disponibile.
* Solo come resolver di `familynet.fyi` (split DNS Tailscale + DNS manuale in casa): un componente in più da mantenere, configurazione su ogni client o in console, stessi limiti con DNS cifrato.

## Decisione

**Opzione A: si mantiene il record pubblico `*.familynet.fyi` → `192.168.1.111`, senza AdGuard nella risoluzione dei nomi.**
Motivo: B non è possibile con il Vodafone Station 6; C aggiunge complessità (o un singolo punto di guasto) per un rischio basso. Si privilegia la semplicità.

## Conseguenze

* La subnet di casa resta visibile nel DNS pubblico (impatto basso, accettato).
* Su reti con *rebind protection* `*.familynet.fyi` può non risolvere → eccezione per `familynet.fyi` su quel router, oppure indirizzi `*.burro-tarpon.ts.net` (runbook 3).
* AdGuard non ha ruolo nella risoluzione dei nomi: tenerlo (prova opt-in) o rimuoverlo è deciso in [open_points.md](../project-plan/open_points.md) punto 3.
* Il cambio subnet di casa (network_findings N2) richiede l'aggiornamento del record `*` su Cloudflare.
* Da rivalutare se si cambia router con supporto a record DNS locali (opzione B) o se si dispone di un secondo resolver (opzione C).
