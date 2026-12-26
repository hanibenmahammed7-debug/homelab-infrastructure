# Homelab & SMB Infrastructure Blueprint

A documented, reproducible infrastructure design for a VLAN-segmented network with centralized **monitoring, uptime checks, and container management** — deployable on Proxmox VE, VMware ESXi, or a dedicated Linux host.

## 🗺️ Network Topology

```mermaid
flowchart TB
    ISP[ISP Fiber / ONT] --> FW[Edge Firewall / Router<br/>MikroTik or pfSense]
    FW --> SW[Managed Core Switch<br/>802.1Q Trunking]

    SW -->|VLAN 10 Mgmt| AP1[Admin Laptop / Jump Host]
    SW -->|VLAN 20 Users| AP2[Workstations & Wi-Fi]
    SW -->|VLAN 30 Servers| HV[Proxmox / VMware Host]

    subgraph HV[Virtualization Host — VLAN 30]
        AD[Windows Server 2022<br/>AD DS + DNS]
        SRV[Ubuntu Server 24.04 VM<br/>Docker Stack]
        MON[Prometheus + Grafana]
    end

    SRV --- AD
    SRV --- MON
```

## 🌐 IP & VLAN Plan

| VLAN ID | Name | Subnet | Gateway | Purpose |
|---|---|---|---|---|
| 10 | MGMT | `192.168.10.0/24` | `192.168.10.1` | Network gear management, hypervisor admin, jump hosts |
| 20 | USERS | `192.168.20.0/24` | `192.168.20.1` | Domain-joined workstations, isolated via ACLs |
| 30 | SERVERS | `192.168.30.0/24` | `192.168.30.1` | AD/DNS, Linux VMs, Docker services, monitoring |
| 99 | GUEST | `192.168.99.0/24` | `192.168.99.1` | Guest Wi-Fi — internet-only, no RFC1918 access |

See [`docs/network-design.md`](docs/network-design.md) for the full firewall policy matrix and 3-2-1 backup plan.

## 🐳 Quick Start — Monitoring & Ops Stack

Services included in [`docker-compose.yml`](docker-compose.yml):
- **Prometheus** — metrics collection and alerting time-series database
- **Grafana** — dashboards
- **Node Exporter** — host CPU, memory, disk, and network metrics
- **Uptime Kuma** — service/host uptime monitoring with notifications
- **Portainer CE** — web UI for Docker container management

### Deploy

```bash
# 1. Clone and enter directory
git clone https://github.com/hanibenmahammed7-debug/homelab-infrastructure.git
cd homelab-infrastructure

# 2. Create persistent bind-mount directories
mkdir -p data/prometheus data/grafana data/portainer data/uptime-kuma

# 3. Set your Grafana admin password via environment variable
export GRAFANA_ADMIN_PASSWORD="ChangeThisStrongPassword!"

# 4. Start the stack
docker compose up -d

# 5. Verify containers are running
docker compose ps
```

### Default Local URLs

| Service | URL | Notes |
|---|---|---|
| Grafana | `http://<server-ip>:3000` | User `admin`, password from `GRAFANA_ADMIN_PASSWORD` |
| Prometheus | `http://<server-ip>:9090` | Targets under **Status → Targets** |
| Uptime Kuma | `http://<server-ip>:3001` | Create admin account on first visit |
| Portainer | `https://<server-ip>:9443` | Create admin account on first visit |

> In production, put these behind a reverse proxy (Caddy / Nginx Proxy Manager / Traefik) with TLS and restrict management UIs to the MGMT VLAN.
