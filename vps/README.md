# Headscale on a VPS

Self-hosted [Headscale](https://github.com/juanfont/headscale) control server, run with
rootless Podman and systemd Quadlets. Domains, IPs and IDs are placeholders.

| Container | Role |
|---|---|
| `headscale` | Tailnet control server, with an embedded DERP relay and STUN |
| `headplane` | Web UI for Headscale, at `https://headplane.example.com/admin` |
| `traefik` | Reverse proxy and Let's Encrypt TLS |
| `crowdsec` | Reads Traefik's access log and blocks bad IPs through a Traefik plugin |

Logins use OIDC. The provider here is VoidAuth (`voidauth.service`, on the `traefik_net`
network), which is **not included**. To use another one, change the `issuer` values and the
`voidauth` references in the unit files.

## Ports

Open these in both the cloud provider's firewall and the host firewall:

| Port | Purpose |
|---|---|
| 80/tcp | Let's Encrypt HTTP challenge, redirect to HTTPS |
| 443/tcp | Headscale API, DERP relay, Headplane |
| 3478/udp | STUN |
| 22/tcp | SSH administration of the VPS |

## Setup

1. Prepare the host for rootless containers:

   ```sh
   echo 'net.ipv4.ip_unprivileged_port_start=80' | sudo tee /etc/sysctl.d/90-rootless-ports.conf
   sudo sysctl --system
   sudo loginctl enable-linger "$USER"
   systemctl --user enable --now podman.socket
   ```

2. Copy the files to the paths the units mount, under `~/containers/`:

   | File | Destination |
   |---|---|
   | `headscale/config.yaml.example` | `headscale/config/headscale/config.yaml` |
   | `headscale/acl.hujson.example` | `headscale/config/headscale/acls.json` |
   | `headscale/headplane-config.yaml.example` | `headscale/config/headplane/config.yaml` |
   | `traefik/traefik.yml` | `traefik/config/traefik/traefik.yml` |
   | `traefik/configs/` | `traefik/config/traefik/configs/` |
   | `traefik/crowdsec-acquis.yaml` | `traefik/config/crowdsec/acquis.yaml` |

   Also create the directories `headscale/lib/headscale`, `headscale/lib/headplane` and
   `traefik/data/crowdsec`, and a file `headscale/dns/extra_records.json` containing `[]`.

3. Put the `.container`, `.network` and `.volume` files (or symlinks to them) in
   `~/.config/containers/systemd/`, and `essential.target` in `~/.config/systemd/user/`.

4. Register one OIDC client with the ID `headscale`, shared by both apps, with these redirect URLs:
   - `https://headscale.example.com/oidc/callback`
   - `https://headplane.example.com/admin/oidc/callback`

   Save the client secret in `headscale/private/oidc_client_secret` (mode 600).

5. Create the Podman secrets, for example
   `openssl rand -hex 16 | tr -d '\n' | podman secret create headplane-cookie-secret -`:

   | Secret | Value |
   |---|---|
   | `headplane-cookie-secret`, `headplane-info-secret` | 32 random characters each |
   | `headplane-oidc-client-secret` | The same client secret as in step 4 |
   | `crowdsec-lapi-key` | `podman exec crowdsec cscli bouncers add traefik-bouncer` |
   | `headplane-headscale-api-key` | `podman exec headscale headscale apikeys create` |

   The last two need their container running first.

6. Start it:

   ```sh
   systemctl --user daemon-reload
   systemctl --user start crowdsec.service     # then create crowdsec-lapi-key
   systemctl --user enable --now essential.target
   systemctl --user start headplane.service    # after creating its API key
   ```

   `essential.target` does not include Headplane. To start it at boot, add
   `Wants=headplane.service` to the target.

## Joining a homelab node

On the VPS, find the user ID and create a one-time key (valid for 1 hour):

```sh
podman exec headscale headscale users list
podman exec headscale headscale preauthkeys create --user <user-id>
```

On the node, with the Tailscale client installed:

```sh
sudo tailscale up --login-server https://headscale.example.com --auth-key <key>
```

Without `--auth-key`, `tailscale up` prints a link for logging in through OIDC.

## SSH to a node

This is ordinary OpenSSH over the tailnet, not Tailscale SSH. The node needs `sshd` and your
public key, but no port forwarding. From any other tailnet device:

```sh
tailscale status                # shows node names and 100.64.x.x addresses
ssh <user>@<node-name>          # MagicDNS name, or use the tailnet IP
```
