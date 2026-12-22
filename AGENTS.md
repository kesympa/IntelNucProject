# Contesto per agenti AI — Home-Lab Intel NUC

File di passaggio di consegne per qualunque agente (Claude Code, Antigravity, …). Leggerlo **prima** di fare qualsiasi cosa. Aggiornato al 2026-12-22.

## 1. Il progetto in breve

Intel NUC (NUC7i5DNKPC) con **Fedora Server 45** come media server di casa.

* Sul sistema: solo quadletman, Cockpit, Tailscale, Samba, sshd. Eccezioni accettate: restic (backup) e gli script di notifica ntfy.
* Tutto il resto: **compartment Podman rootless gestiti da quadletman** (Caddy, Jellyfin, AdGuard Home).
* **Caddy** fa da reverse proxy per `*.familynet.fyi` con HTTPS (certificato wildcard Let's Encrypt via DNS-01 Cloudflare).
* Accesso: da casa direttamente sulla LAN (`192.168.1.111`), da fuori casa con **Tailscale** (route `/32` verso il NUC).
* quadletman raggiungibile solo come Tailscale Service; Cockpit, Jellyfin e AdGuard dietro Caddy.

## 2. Dove trovare cosa

| Cosa | Dove |
|---|---|
| Configurazione attuale, comandi, verifiche | `Docs/runbook_home_lab.md` (fonte di verità) |
| Decisioni e motivazioni | `Docs/adr/ADR-001…004` (DNS pubblico, topologia di rete, backup restic→R2, accesso interfacce admin) |
| Cosa resta da fare | `Docs/open_points.md` |
| Revisione di rete ancora aperta | `Docs/network_findings.md` (resta N2: cambio subnet, rimandato) |
| Revisione di sicurezza | `Docs/security_issues.md` (vuoto: S1–S22 chiusi o accettati) |
| Cloudflare e Tailscale come codice | repository `OpenTofu/`, una sottocartella per provider: `cloudflare/` (attivo), `tailscale/` (import da eseguire, open point 23) |
| Quadlet di riferimento | `quadlets/` |
| Obsoleto, non usare | `Docs/old/` |

## 3. Regole di lavoro (concordate con l'utente)

* **Mai `git push`**, in nessun repository. Solo commit locali con messaggi chiari; l'utente li controlla e fa il push.
* Ogni modifica ai documenti → commit nel repository `Docs/`.
* Documentazione **in italiano**, runbook **sintetico** ("configurato questo, questo comando fa quello"), senza lunghi ragionamenti.
* **Segreti**: mai stamparli, mai scriverli nei documenti o nei commit, mai farli passare dall'agente. Le credenziali le inserisce l'utente. Riguarda: token Cloudflare (Caddy, restic, OpenTofu), password restic, chiavi R2, passphrase dello stato OpenTofu, topic ntfy, ID account/zona Cloudflare.
* **sudo** sul NUC: chiede la password. Per lavori amministrativi l'utente abilita una regola temporanea `/etc/sudoers.d/99-claude-temp` e dice lui quando rimuoverla; rimuoverla solo su sua indicazione.
* Compartment e container: si gestiscono **tramite quadletman** (il suo DB `/var/lib/quadletman/quadletman.db` è la fonte di verità), non modificando a mano le unit generate.
* Modifiche al DNS Cloudflare: **nel codice** (`OpenTofu/cloudflare/`, `tofu plan` → `tofu apply`), non dalla dashboard; dopo ogni apply, commit di `terraform.tfstate` (cifrato).
* Voci di revisione (`security_issues.md`, `network_findings.md`): si discutono una alla volta con l'utente; quando risolte o accettate si **rimuovono** dal file e si aggiorna il runbook. Open point completati: tolti da `open_points.md`, procedura spostata nel runbook.
* Decisioni importanti → un **ADR** in `Docs/adr/` (problema, opzioni, decisione, conseguenze).
* Prima di dichiarare qualcosa fatto: **verificarlo** (comando, output) e riportare onestamente gli esiti.
* Prima di cambi rischiosi (rete, boot, firewall): backup del file originale e piano di rollback; chiedere conferma all'utente.
* Preferenze: soluzioni semplici adatte a una rete familiare; niente complessità inutile (no split DNS, ACL Tailscale minime).

## 4. Accesso

* SSH: alias `fedora-srv` (`192.168.1.111`, utente `michaela`) dal portatile; funziona anche via Tailscale (`intel-nuc`). Tailscale SSH è disattivato.
* Portatile dell'utente: Fedora **Silverblue** → strumenti CLI in `~/.local/bin` (es. `tofu`, `cf-terraforming`), niente pacchetti di sistema.
* Il server MCP "linux" non si autentica sul NUC: usare `ssh -o BatchMode=yes fedora-srv '…'` per i controlli.
* Interfacce: `https://cockpit.familynet.fyi`, `https://jellyfin.familynet.fyi`, `https://adguard.familynet.fyi`; quadletman solo via Tailscale Service (fallback: `ssh -L 8080:127.0.0.1:8080 fedora-srv`).

## 5. Configurazione Tailscale (riepilogo; dettagli e comandi in runbook sez. 2)

Destinata a passare sotto OpenTofu (open point 23). Oggi è tutta manuale: in parte nella **console admin** Tailscale, in parte **sul nodo** (`tailscale set/serve`).

**Console admin (tailnet `burro-tarpon.ts.net`)**
* Nodo `intel-nuc` (`100.65.136.68`) con tag **`tag:server`** (owner: `autogroup:admin`) → chiave senza scadenza.
* Route **`192.168.1.111/32`** approvata: da fuori casa si raggiunge solo il NUC, non tutta la LAN (ADR-002).
* **Policy (grants)**, volutamente minima:
  * `autogroup:admin` → tutto (`*`) + Services `svc:quadletman`, `svc:cockpit` su `tcp:443`
  * `autogroup:member` → propri dispositivi (`autogroup:self`)
  * `autogroup:member` → `tag:server` e `192.168.1.111/32` solo su `tcp:80`, `tcp:443`, `udp:443`, `tcp:445` (niente SSH, niente quadletman)
  * `autogroup:member` → `svc:cockpit` su `tcp:443`
  * nessun altro utente deve avere ruolo *Admin*
* **Tailscale Services** `svc:cockpit` e `svc:quadletman` (endpoint `tcp:443`), host `intel-nuc` approvato. Ogni Service ha un proprio IP (VIP), quindi nessun conflitto con Caddy sulla 443.

**Sul nodo (`intel-nuc`)**
* `tailscale up --hostname=intel-nuc`; `tailscale set --advertise-routes=192.168.1.111/32`; `tailscale set --ssh=false` (Tailscale SSH spento, SSH va a `sshd` con chiave).
* `tailscale serve --service=svc:cockpit --https=443 https+insecure://127.0.0.1:9090` e `--service=svc:quadletman --https=443 http://127.0.0.1:8080`.
* `tailscale0` nella zona firewalld `FedoraServer`.

**Client**: Linux con `--accept-routes` (in casa il traffico verso il NUC passa comunque da `tailscale0`, accettato: N5); altri sistemi accettano le route di default.

## 6. Stato attuale

Fatto (dettagli nel runbook): hardening di sistema, firewall, Tailscale con route `/32` e grants, Caddy con header di sicurezza, Jellyfin con transcodifica QSV e app sulla TV Samsung, Samba solo SMB3, quota XFS 200 GB su `/srv/media`, backup restic giornaliero su Cloudflare R2, notifiche ntfy + healthcheck giornaliero, record DNS anti-spoofing (SPF/DMARC/null MX), CAA, Cloudflare gestito con OpenTofu (Tailscale non ancora).

In sospeso (vedi `open_points.md` per l'elenco completo):
* **N2**: cambio della subnet di casa (rimandato, serve che nessuno sia in casa).
* **Open point 3**: tenere o rimuovere AdGuard (decide anche su `ip_nonlocal_bind`; prove DNSSEC/DoT).
* **Open point 15 → 1**: gerarchia delle cartelle media, poi client torrent (qBittorrent + gluetun/CyberGhost, eventuale stack Seerr).
* **Open point 23**: configurazione Tailscale in OpenTofu.
* Altri: tema Jellyfin per la TV, test sottotitoli/audio, Wi-Fi (preparato), Wake-on-LAN, Actual Budget, diagramma di rete, avviso R2, pulizia backup migrazione dopo il 2027-01-16.

Prossimo passo: lo sceglie l'utente.
