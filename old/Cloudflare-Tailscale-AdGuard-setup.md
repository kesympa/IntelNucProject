# Home server setup: Cloudflare domain + Tailscale (+ optional AdGuard Home)

## 1. Advantages of Cloudflare domain + Tailscale

### Access and security
- **Private by default.** Services are reachable only over your tailnet. Nothing is exposed to the public internet, so there are no port scans, bots or brute-force attempts against your server.
- **No port forwarding.** Nothing to open on your router, which also removes the risk of a misconfigured firewall.
- **Works without a static public IP.** Tailscale connects outbound, so dynamic IPs and CGNAT (common on some home and 4G connections) are not a problem.
- **Encrypted end to end.** Device-to-device traffic uses WireGuard. Even when a relay (DERP) is needed, the relay cannot read the traffic.
- **Identity-based access.** Login goes through your existing identity provider (Google, Microsoft, GitHub, etc.). You can restrict who reaches which device or service with ACLs.
- **Any protocol works,** not only web: SSH, file shares, media, databases.

### Clean names and valid HTTPS
- **Real domain names for each service**, such as `jellyfin.home.yourdomain.net` and `photos.home.yourdomain.net`, instead of IPs, ports or `/etc/hosts` edits on every device.
- **Valid HTTPS certificates with no browser warnings.** Caddy can use the Cloudflare DNS challenge (Let's Encrypt) to get certificates, including wildcards (`*.home.yourdomain.net`), without exposing any port.
- **One place to manage names.** DNS records live in Cloudflare, so there is no local DNS server to run or keep online.
- **Works from anywhere.** The same names resolve at home, on Wi-Fi elsewhere and on mobile data, as long as Tailscale is connected.
- **Scales easily.** Adding a service means adding one Caddy entry (or relying on the wildcard record) and nothing on client devices.

### Reliability and low maintenance
- **No always-on DNS dependency at home.** Cloudflare DNS is hosted, so name resolution does not break if your server or home line goes down.
- **Low overhead on mobile.** Only traffic to your services goes through Tailscale. Normal browsing is unaffected (unless you enable an exit node).
- **Free tier is enough** for personal and family use. Tailscale has a free personal plan (check current user and device limits) and Cloudflare DNS is free. The only cost is the domain itself, roughly a few euros per year.
- **Portable.** If you change server, ISP or home, update one DNS record or reinstall Tailscale. The names stay the same.
- **Cloudflare Registrar sells domains at cost,** with no markup on renewals, and DNS is configured automatically.

### Optional extras
- **Subnet router** to reach devices that cannot run Tailscale (printers, routers).
- **Exit node** to route all your traffic through home while travelling.
- **Tailscale Serve** to publish a local service to your tailnet quickly.

### Trade-offs to keep in mind
- Every family device that needs access must have Tailscale installed and signed in.
- The domain is a small recurring cost.
- A DNS record pointing to a `100.x.y.z` address is publicly visible, but unreachable without access to your tailnet.

---

## 2. AdGuard Home (optional add-on)

### What it is
AdGuard Home is free, open-source software you run yourself (Docker, a Raspberry Pi, a server). It acts as a DNS server for your network. Devices ask it to resolve names, and it refuses to resolve domains on its blocklists (ads, trackers, malware).

It is not the same as:
- **AdGuard Ad Blocker**, a browser extension or app that filters page content on one device.
- **AdGuard DNS**, a hosted DNS service run by AdGuard that cannot see or resolve your private network.

### What it adds
- **Network-wide ad and tracker blocking** for every device using it, including TVs, consoles and IoT gadgets that cannot run extensions.
- **Per-service local names** through DNS rewrites, such as `*.home.arpa` pointing to your server, which replaces `/etc/hosts` edits without needing a domain.
- **Query logs and statistics**, to see which devices contact what.
- **Per-device rules and parental filtering.**
- **Encrypted upstream DNS** (DoH/DoT) built in, plus caching for faster repeat lookups.
- **Works with Tailscale:** set its Tailscale IP as the nameserver in the Tailscale admin console, and your devices use it from anywhere.

### Limits
- DNS blocking works by domain name only. It cannot remove ads served from the same domain as the content (for example Prime Video or YouTube video ads).
- Aggressive blocklists can occasionally break apps or sign-ins, so you may need to allow-list some domains.

### Main drawback: it must run 24/7
AdGuard Home is a DNS server, and every device that uses it depends on it for every lookup.

- **If the server is off, rebooting or crashes, DNS fails.** Devices set to use it as their only DNS server will appear to have no internet at all, not just no access to your private services.
- **Away from home,** if you set it as the global nameserver in Tailscale, your phone and laptop also depend on your home internet connection and server being up.
- **Added latency on mobile.** Each lookup travels to your home and back, which adds delay on slow 4G connections.
- **Maintenance:** updates, backups and monitoring are your responsibility.

### Ways to reduce the risk
- Use **split DNS** in Tailscale, so the server is used only for your private domain and normal sites use the device's own DNS.
- Keep a **fallback resolver** (for example `1.1.1.1`) configured, accepting that blocking is bypassed when the fallback is used.
- Run a **second instance** (another Pi or a small VPS) for redundancy.
- Use **hosted DNS filtering** (AdGuard DNS or NextDNS) for ad blocking away from home, and keep AdGuard Home for the house.
- Give the server a **UPS and automatic restart** after power cuts.

---

## 3. Recommended path

1. Install Tailscale on the server and on family devices.
2. Buy a domain on Cloudflare and point `*.home.yourdomain.net` to the server's Tailscale IP.
3. Configure Caddy with the Cloudflare DNS challenge for valid HTTPS.
4. Add AdGuard Home later only if you want house-wide ad blocking, and make sure the server is reliable enough to stay on 24/7.
