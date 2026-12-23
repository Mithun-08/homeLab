# Nimbus (HomeServer)

**20+ self-hosted services on a 16GB Intel N150 mini PC, behind Indian CGNAT, with no ports forwarded.**

I first started self-hosting hoping to get an ad blocker on my home 
Wi-Fi to block YouTube ads on the TV — but after digging in, I found 
that my ISP (Airtel) locks the router settings to prevent me from 
using my own DNS.

The second reason was escaping Google Drive's 15GB free tier, 40% of 
which was already eaten up by WhatsApp backups alone.

I've been doing this since December 2025.

---

## Hardware

- **Machine**: ASUS Intel N150 Mini PC
- **RAM**: 16GB
- **OS Drive**: 128GB SSD
- **Storage**: Salvaged HDD from old laptop
- **Running**: Headless, 24/7
- [Buy Link(ForIndia)](https://nationalpc.in/pre-built-mini-pc/asus-nuc14-essential-kit-nuc14mnk-b-n150-processor-16gb-ddr5-laptop-ram-128gb-m-2-nvme-ssd-windows-11pro)

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/207c2269-2665-4e03-b9be-e9143c3537b3" />

---

## Architecture

```mermaid
flowchart LR
    user([Me, anywhere]) -->|HTTPS| cf[Cloudflare]
    cf <-->|outbound-only tunnel| cfd[cloudflared]

    subgraph nimbus[Nimbus - Ubuntu Server + Docker]
        cfd --> cloud[Nextcloud + OnlyOffice]
        cfd --> photos[Immich]
        cfd --> media[Jellyfin + arr stack]
        cfd --> other[Other services]
        seanime[Seanime] --> vpn[ProtonVPN container]
        kuma[Uptime Kuma] -.->|monitors| other
        kuma -->|alerts| postfix[Postfix]
        watchtower[Watchtower] -->|update reports| gotify[Gotify]
    end

    subgraph vps[Oracle VPS - rootless Podman]
        traefik[Traefik + CrowdSec] --> headscale[Headscale]
    end

    user -->|join tailnet| traefik
    nimbus -->|join tailnet| traefik
    user -.->|SSH over tailnet| nimbus

    vpn --> internet([Internet])
    cloud --> hdd[(HDD)]
    photos --> hdd
    media --> hdd
```

---

## Services

| Service | Description |
|---|---|
| **Nextcloud** | Self hosted Google Drive, without the 15GB limit |
| **OnlyOffice** | Open, edit and save files in the browser — no downloading, editing and re-uploading |
| **Jellyfin** | Self hosted OTT platform, no quality cap |
| **arr Stack** | Automates content acquisition for Jellyfin |
| **Dispatcharr + EPG grabber** | IPTV streams and TV guide data |
| **Seanime** | Anime server, routed through the VPN container |
| **Immich** | Google Photos replacement |
| **Speedtest-tracker** | Monitor System's Network Speed |
| **Pihole** | Ad Blocker |
| **Home Assistant** | Smart home automation |
| **CouchDB** | Obsidian Vault synchronized in the cloud |
| **Beszel** | Resource monitoring for the server and containers |
| **[Uptime Kuma](https://status.mithn.in/)** | Monitors all services and alerts on downtime |
| **Portainer** | Docker management UI |
| **Watchtower** | Auto-updates all containers |
| **Gotify** | Self-hosted push notifications |
| **Cloudflared** | Cloudflare Tunnel — everything is HTTPS, zero open ports to escape CGNAT |
| **[Headscale](vps/)** | Self-hosted Tailscale control server on an Oracle VPS, for private SSH access |
| **Postfix** | Self-hosted mail server — emails me on failures, restarts or updates |
| **[Wordle](https://wordly.mithn.in/)** | Forked and self-hosted with the cooldown removed |
| **[BentoPDF](https://pdf.mithn.in/)** | PDF tools |
| **Portfolio** / **Resume** | Personal sites, built from their own repos |

---

## Repository Layout

One folder per stack, mirroring `~/server` on the machine. `vps/` is the exception: it runs on a separate Oracle VPS.

```
beszel/          gotify/          homeassistant/   immich-app/
nextcloud/       obsidian-sync/   onlyoffice/      portainer/
portfolio/       resume/          seanime/         servarr/
tunnel/          uptime-kuma/     watchtower/      wordle/
vps/
```

- `bentoPDF/`, `monitoring/`, `pihole/` and `speedtest/` are kept for reference and are not in `~/server` right now
- `vps/` holds Headscale and its reverse proxy, run with Podman Quadlets instead of Docker Compose ([setup](vps/README.md))
- `servarr/` holds Jellyfin, the arr apps, Dispatcharr and the VPN container
- `.env.example` lists the variables a stack needs
- Databases, media, logs and app-generated config are not included

### Running a stack

```bash
cd <stack>
cp .env.example .env   # if the stack has one, then fill it in
docker compose up -d
```

Start these first, as other stacks depend on them:

1. `uptime-kuma` creates `kuma_network`, which most stacks join
2. `servarr` runs the `protonvpn` container that `seanime` uses for networking

For `obsidian-sync`, also copy `couchdb-etc/docker.ini.example` to `couchdb-etc/docker.ini`.
Paths such as `/mnt/data`, `/dev/sda` and `/dev/dri` are specific to my hardware.

---

## Security & Maintenance

- Zero open ports at home — web apps go through Cloudflare Tunnel, SSH goes over the Headscale tailnet
- Secrets are never committed: compose files here read them from `.env` files
- Watchtower updates containers nightly at 4am
- Weekly cron runs `apt update && upgrade` to keep system packages fresh
- Server auto-restarts every 6 months via cron
- Postfix emails me on any failures, restarts or updates

---

## References
- [Setting up Cloudflare tunnel](https://youtu.be/ey4u7OUAF3c)
- [Setting up CouchDB for Obsidian LiveSync](https://pinggy.io/blog/self_hosting_obsidian/)
- [Setting up piHole in Airtel GPON Router if you can get admin access](https://medium.com/@rishikeshu/pihole-on-airtel-g-2425g-a-modem-fb716ece2ea3)
- [Forked Wordle - removed cooldown - made docker image](https://github.com/Mithun-08/react-wordle)
- [Setting up Postfix](https://www.youtube.com/watch?v=uNss377DK88&t=426s&pp=ygUScG9zdGZpeCBob21lc2VydmVy)

---

## Learned the Hard Way

**Proxmox vs Ubuntu Server**
Started setting up Proxmox but found out halfway through that it 
cannot recognise the Intel N150's integrated GPU. Since I needed GPU 
hardware acceleration for media transcoding, I switched to Ubuntu Server.

**Own Domain vs Tailscale**
Having your own domain makes it much easier to publicly access and 
navigate your services. Without a domain you can still access services 
from anywhere using Tailscale's Magic DNS, but the client device needs 
to stay connected to the Tailscale network.

I ended up using both: the domain for web apps, and a self-hosted 
[Headscale](vps/) server for private SSH access.

**Indian ISPs and CGNAT**
Indian ISPs are behind CGNAT, meaning your router doesn't have its own 
public IP — so you can't expose ports to host services publicly. This 
is where Cloudflare Tunnel comes in. It creates a secure tunnel between 
your server and Cloudflare without exposing any ports, letting you 
access your services from anywhere.

**Pihole + Airtel**
Hosting Pihole is effectively useless with Airtel as your ISP. Most 
router settings are greyed out and customer support was no help. Without 
the ability to change the DNS provider to Pihole, you have to manually 
point each device to use it as its DNS — which defeats the purpose.

**Nextcloud + OnlyOffice**
Just running Nextcloud isn't enough. Without an office suite you still 
have to download, edit and re-upload documents. OnlyOffice lets you open 
and save files directly in the browser — no hassle.

---

## License

[MIT](LICENSE)
