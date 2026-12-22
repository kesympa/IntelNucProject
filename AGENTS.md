# Contesto per agenti AI — Home-Lab Intel NUC

File di passaggio di consegne per qualunque agente (Claude Code, Antigravity, …). Leggerlo **prima** di fare qualsiasi cosa. Aggiornato al 2026-12-22.

## 1. Il progetto in breve

Intel NUC (NUC7i5DNKPC) con **Fedora Server 45** come media server di casa.

* Sul sistema: solo quadletman, Cockpit, Tailscale, Samba, sshd. Eccezioni accettate: restic (backup) e gli script di notifica ntfy.
* Tutto il resto: **compartment Podman rootless gestiti da quadletman** (Caddy, Jellyfin).
* **Caddy** fa da reverse proxy per `*.familynet.fyi` con HTTPS (certificato wildcard Let's Encrypt via DNS-01 Cloudflare).
* Accesso: da casa direttamente sulla LAN (`192.168.11.111`), da fuori casa con **Tailscale** (route `/32` verso il NUC).
* quadletman raggiungibile solo come Tailscale Service; Cockpit e Jellyfin dietro Caddy.

## 2. Dove trovare cosa

| Cosa | Dove |
|---|---|
| Configurazione attuale, comandi, verifiche | `Docs/project-plan/runbook_home_lab.md` (fonte di verità) |
| Procedure passo passo | `Docs/runbook/` (`cambio-subnet.md` con lo script `homelab-subnet`; `adguard.md`) |
| Decisioni e motivazioni | `Docs/adr/ADR-001…005` (DNS pubblico, topologia di rete, backup restic→R2, accesso interfacce admin, gerarchia media) |
| Cosa resta da fare | `Docs/project-plan/open_points.md` |
| Progetto torrent (open point 1) | `Docs/project-plan/torrent_project.md` (progetto), `torrent_plan.md` (passi) |
| Revisione di rete | `Docs/project-plan/network_findings.md` (nessuna voce aperta; esito e alternative valutate) |
| Revisione di sicurezza | `Docs/project-plan/security_issues.md` (vuoto: S1–S22 chiusi o accettati) |
| Cloudflare e Tailscale come codice | repository `OpenTofu/`, una sottocartella per provider: `cloudflare/`, `tailscale/` |
| Quadlet di riferimento | `Other/quadlets/` |
| Obsoleto, non usare | `Docs/old/` |

## 3. Regole di lavoro (concordate con l'utente)

* **Mai `git push`**, in nessun repository. Solo commit locali con messaggi chiari; l'utente li controlla e fa il push.
* Ogni modifica ai documenti → commit nel repository `Docs/`.
* Documentazione **in italiano**, runbook **sintetico** ("configurato questo, questo comando fa quello"), senza lunghi ragionamenti.
* **Segreti**: mai stamparli, mai scriverli nei documenti o nei commit, mai farli passare dall'agente. Le credenziali le inserisce l'utente. Riguarda: token Cloudflare (Caddy, restic, OpenTofu), password restic, chiavi R2, passphrase dello stato OpenTofu, topic ntfy, ID account/zona Cloudflare.
* **sudo** sul NUC: chiede la password. Per lavori amministrativi l'utente abilita una regola temporanea `/etc/sudoers.d/99-claude-temp` e dice lui quando rimuoverla; rimuoverla solo su sua indicazione. Con la regola attiva l'utente **non deve salvare secret da quadletman** (la password finirebbe nel secret, runbook 4).
* Compartment e container: si gestiscono **tramite quadletman** (il suo DB `/var/lib/quadletman/quadletman.db` è la fonte di verità), non modificando a mano le unit generate.
* Modifiche al DNS Cloudflare e alla console Tailscale (policy, tag, route, Services): **nel codice** (`OpenTofu/cloudflare/`, `OpenTofu/tailscale/`, `tofu plan` → `tofu apply`), non dalla dashboard; dopo ogni apply, commit di `terraform.tfstate` (cifrato).
* Voci di revisione (`security_issues.md`, `network_findings.md`): si discutono una alla volta con l'utente; quando risolte o accettate si **rimuovono** dal file e si aggiorna il runbook. Open point completati: tolti da `open_points.md`, procedura spostata nel runbook.
* Decisioni importanti → un **ADR** in `Docs/adr/` (problema, opzioni, decisione, conseguenze).
* Prima di dichiarare qualcosa fatto: **verificarlo** (comando, output) e riportare onestamente gli esiti.
* Prima di cambi rischiosi (rete, boot, firewall): backup del file originale e piano di rollback; chiedere conferma all'utente.
* Preferenze: soluzioni semplici adatte a una rete familiare; niente complessità inutile (no split DNS, ACL Tailscale minime).

## 4. Accesso

* SSH: alias `fedora-srv` (`192.168.11.111`, utente `michaela`) dal portatile; funziona anche via Tailscale (`intel-nuc`). Tailscale SSH è disattivato.
* Portatile dell'utente: Fedora **Silverblue** → strumenti CLI in `~/.local/bin` (es. `tofu`, `cf-terraforming`), niente pacchetti di sistema.
* Il server MCP "linux" non si autentica sul NUC: usare `ssh -o BatchMode=yes fedora-srv '…'` per i controlli.
* Interfacce: `https://cockpit.familynet.fyi`, `https://jellyfin.familynet.fyi`; quadletman solo via Tailscale Service (fallback: `ssh -L 8080:127.0.0.1:8080 fedora-srv`).

## 5. Configurazione Tailscale (riepilogo; dettagli e comandi in runbook sez. 2)

La parte **console** è gestita da OpenTofu (`OpenTofu/tailscale/`, dal 2026-12-22); quella **sul nodo** (`tailscale set/serve`) è manuale.

**Console admin (tailnet `burro-tarpon.ts.net`)**
* Nodo `intel-nuc` (`100.65.136.68`) con tag **`tag:server`** (owner: `autogroup:admin`) → chiave senza scadenza.
* Route **`192.168.11.111/32`** approvata: da fuori casa si raggiunge solo il NUC, non tutta la LAN (ADR-002).
* **Policy (grants)**, volutamente minima:
  * `autogroup:admin` → tutto (`*`) + Services `svc:quadletman`, `svc:cockpit` su `tcp:443`
  * `autogroup:member` → propri dispositivi (`autogroup:self`)
  * `autogroup:member` → `tag:server` e `192.168.11.111/32` solo su `tcp:80`, `tcp:443`, `udp:443`, `tcp:445` (niente SSH, niente quadletman)
  * `autogroup:member` → `svc:cockpit` su `tcp:443`
  * nessun altro utente deve avere ruolo *Admin*
* **Tailscale Services** `svc:cockpit` e `svc:quadletman` (endpoint `tcp:443`), host `intel-nuc` approvato. Ogni Service ha un proprio IP (VIP), quindi nessun conflitto con Caddy sulla 443.

**Sul nodo (`intel-nuc`)**
* `tailscale up --hostname=intel-nuc`; `tailscale set --advertise-routes=192.168.11.111/32`; `tailscale set --ssh=false` (Tailscale SSH spento, SSH va a `sshd` con chiave).
* `tailscale serve --service=svc:cockpit --https=443 https+insecure://127.0.0.1:9090` e `--service=svc:quadletman --https=443 http://127.0.0.1:8080`.
* `tailscale0` nella zona firewalld `FedoraServer`.

**Client**: Linux con `--accept-routes` (in casa il traffico verso il NUC passa comunque da `tailscale0`, accettato: N5); altri sistemi accettano le route di default.

## 6. Stato attuale

Fatto (dettagli nel runbook): hardening di sistema, firewall, Tailscale con route `/32` e grants, Caddy con header di sicurezza, Jellyfin con transcodifica QSV e app sulla TV Samsung, Samba solo SMB3, quota XFS 200 GB su `/srv/media`, cartelle media e librerie Jellyfin separate per adulti e bambini, backup restic giornaliero su Cloudflare R2, notifiche ntfy + healthcheck giornaliero, record DNS anti-spoofing (SPF/DMARC/null MX), CAA, Cloudflare e Tailscale gestiti con OpenTofu, accensione a distanza via Alexa (Wake-on-LAN, runbook 1.8).

In sospeso (vedi `open_points.md` per l'elenco completo):
* **Open point 1**: client torrent (qBittorrent + gluetun/CyberGhost, Prowlarr, Radarr, Sonarr; Seerr rimandato; in corso, vedi `torrent_plan.md`).
* Poi, nell'ordine: test sottotitoli/audio (18), diagramma di rete (17).
* Futuri: Wi-Fi (16, preparato), disco esterno (13), Actual Budget (20), file manager via web (19).

Prossimo passo: open point 1.
