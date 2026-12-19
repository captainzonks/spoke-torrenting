# spoke-torrenting

<!--
==============================================================================
README.md - spoke-torrenting module documentation
==============================================================================
Description: VPN-protected torrenting and direct download Spoke module
Author: Matt Barham
Created: 2026-02-13
Modified: 2026-12-18
Version: 3.0.0
==============================================================================
Document Type: Reference
Audience: Developer
Status: Final
==============================================================================
-->

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/E1E21U3S1R)

Spoke module for VPN-protected torrenting and direct download.

## Services

| Service      | Description                    | Port  | Network            |
|--------------|--------------------------------|-------|--------------------|
| gluetun-qbit   | WireGuard VPN tunnel (qBittorrent) | 8000  | troxy                    |
| qbittorrent    | Torrent client (VPN routed)        | 8080  | container:gluetun-qbit   |
| qsticky        | VPN killswitch for qBittorrent     | -     | troxy                    |
| gluetun-slskd  | WireGuard VPN tunnel (slskd)       | 8000  | troxy                    |
| slskd          | Soulseek P2P client (VPN)          | 5030  | container:gluetun-slskd  |

## Prerequisites

- Spoke hub deployed with `troxy` network
- Traefik available as a hub service
- Two ProtonVPN WireGuard private keys in secrets, one per tunnel
  (`proton_vpn_wireguard_private_key_qbittorrent` and
  `proton_vpn_wireguard_private_key_slskd`): a config with NAT-PMP port
  forwarding enabled for each. Proton forwards one port per config, so
  qBittorrent and slskd need separate tunnels. Each file holds the bare key
  with no trailing newline.
- A Gluetun control-server auth config for each tunnel at
  `appdata/gluetun-qbit/auth/config.toml` and `appdata/gluetun-slskd/auth/config.toml`
- `/dev/net/tun` device available on host

## slskd VPN integration

slskd can follow its tunnel's forwarded port by polling the Gluetun control
server (`GET /v1/publicip/ip` and `GET /v1/portforward`). Allow those two
routes for a role in the `gluetun-slskd` auth config, then enable it in
slskd's own config file (slskd 0.26.2 uses the key `integrations`):

```yaml
integrations:
  vpn:
    enabled: true
    port_forwarding: true
    gluetun:
      url: http://127.0.0.1:8000
      api_key: <role api key>
```

Proton assigns a new forwarded port on every reconnect; slskd then rebinds to it.

## Quick Start

```bash
cp .env.example .env
# Edit .env — set download paths and VPN credentials
docker compose up -d
```

## Module Environment Variables

| Variable                      | Default                                       | Description               |
|-------------------------------|-----------------------------------------------|---------------------------|
| `GLUETUN_IMAGE`               | `qmcgaw/gluetun:v3.41.3`                     | Gluetun VPN image         |
| `QBITTORRENT_IMAGE`           | `ghcr.io/hotio/qbittorrent:release-5.3.1`    | qBittorrent image         |
| `QSTICKY_IMAGE`               | `ghcr.io/monstermuffin/qsticky:2.4.3`         | qSticky image             |
| `SLSKD_IMAGE`                 | `slskd/slskd:0.26.2`                         | Soulseek image            |
| `GLUETUN_QBIT_IP`             | `192.168.35.80`                               | qBittorrent tunnel IP     |
| `GLUETUN_SLSKD_IP`            | `192.168.35.79`                               | slskd tunnel static IP    |
| `QSTICKY_IP`                  | `192.168.35.81`                               | qSticky static IP         |
| `QBITTORRENT_WEB_UI_PORT`     | `6611`                                        | qBittorrent web UI port   |
| `GLUETUN_CONTROL_SERVER_PORT` | `6612`                                        | Gluetun control port      |
| `DL_DIR`                      | `/mnt/storage/data/downloads`                 | Downloads base directory  |
| `MUSIC_DIR`                   | `/mnt/storage/media/Music`                    | Music library (for slskd) |

## Architecture

```
Internet ─── WireGuard VPN ─── gluetun-qbit ──── qbittorrent (container network)
                                qsticky ───── monitors gluetun-qbit + qbittorrent

Internet ─── WireGuard VPN ─── gluetun-slskd ─── slskd (container network)
```

## References

- [Gluetun](https://github.com/qdm12/gluetun)
- [qBittorrent (hotio)](https://hotio.dev/containers/qbittorrent/)
- [qSticky](https://github.com/MonsterMuffin/qsticky)
- [Slskd](https://github.com/slskd/slskd)
