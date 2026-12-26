# Network Design & Security Policy

## 1. Inter-VLAN Firewall Policy Matrix

Rows = source zone, Columns = destination zone.

| Source \ Destination | Internet (WAN) | MGMT (10) | USERS (20) | SERVERS (30) | GUEST (99) |
|---|---|---|---|---|---|
| **MGMT (10)** | Allow | Allow | Allow (admin) | Allow (admin) | Allow |
| **USERS (20)** | Allow (80/443/53) | Deny | Allow internal only | Allow only required ports (DNS 53, Kerberos 88, LDAP 389/636, SMB 445 to DC/File) | Deny |
| **SERVERS (30)** | Allow (updates/NTP) | Deny (initiated) | Allow (AD/DNS replies & push agents) | Allow | Deny |
| **GUEST (99)** | Allow (80/443/53 only) | Deny | Deny | Deny | Deny (client isolation) |

### Design Principles
1. **Default deny inbound / inter-zone forwarding** — open only the exact ports and subnets required by applications.
2. **Management plane isolation** — SSH, WinBox, HTTPS admin UIs, and iDRAC/iLO interfaces are reachable **only** from VLAN 10 (MGMT).
3. **Guest isolation** — guest clients cannot reach private RFC1918 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`); DNS resolves via public resolvers or filtered resolver.

## 2. Active Directory & DNS Layout

- Two Domain Controllers recommended for redundancy (`DC01` at `192.168.30.10`, `DC02` at `192.168.30.11`), both Global Catalog.
- Clients use AD-integrated DNS (`192.168.30.10`, `192.168.30.11`) — never public DNS directly on domain-joined workstations.
- Conditional forwarders or external DNS forwarders configured on DCs to upstream resolvers.
- FSMO roles documented and monitored via `repadmin /replsummary` and scheduled health scripts.

## 3. 3-2-1 Backup Strategy

- **3 copies** of critical data: production VM + local backup repository + off-site/cloud copy.
- **2 different media/formats:** local NAS/iSCSI or virtual disk repository + object storage (S3-compatible / rsync to remote site).
- **1 off-site or air-gapped copy:** immutable repository or rotated offline USB/external disk.

### Suggested Schedule (Veeam Agent / Proxmox Backup Server / restic)
| Target | Frequency | Retention | Method |
|---|---|---|---|
| Windows Server AD VMs | Daily 02:00 | 14 daily, 4 weekly, 6 monthly | Veeam Agent / Proxmox Backup Server |
| Linux Docker volumes (`./data`) | Daily 03:00 | 7 daily, 4 weekly | `restic` to S3 + local repo |
| Router / Switch configs | Weekly + on change | Last 12 versions | Automated export to Git private repo |
