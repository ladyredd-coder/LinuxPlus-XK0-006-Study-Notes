# Domain 2.4: Networking & Name Resolution (CompTIA Linux+ XK0-006)

## 1. Network Configuration Files & Management Frameworks

Modern Linux distributions manage networking through three primary frameworks:

- **NetworkManager (`nmcli` / `nmtui`):** Default on RHEL, Rocky, Fedora, and Ubuntu Desktop. Stores connection profiles in `/etc/NetworkManager/system-connections/*.nmconnection` (or legacy `/etc/sysconfig/network-scripts/ifcfg-*`).

- **Netplan (`netplan apply`):** Default YAML network configuration frontend on Ubuntu Server (`/etc/netplan/*.yaml`), which renders configs for `systemd-networkd` or `NetworkManager`.

- **`systemd-networkd`:** Lightweight native `systemd` network daemon configured via `/etc/systemd/network/*.network`.
| File Path | Purpose & What It Controls |
| :--- | :--- |
| `/etc/hostname` | Stores the system's static hostname (`hostnamectl set-hostname web01.lab.local`). |
| `/etc/hosts` | Local static IP-to-hostname mapping file (lookup order is controlled by the `hosts:` entry in `/etc/nsswitch.conf`). |
| `/etc/nsswitch.conf` | Name Service Switch config; `hosts: files dns` controls lookup order (`/etc/hosts` first, then DNS). |
| `/etc/resolv.conf` | Lists active DNS nameserver IPs (`nameserver 1.1.1.1`) and search domains (`search lab.local`). |
| `/etc/services` | Maps standard service names to their default TCP/UDP port numbers (e.g., `ssh 22/tcp`, `https 443/tcp`). |

---

## 2. Must-Know IP, Routing & Interface Commands (`iproute2`)

The modern `iproute2` suite (`ip`, `ss`) replaces deprecated `net-tools` (`ifconfig`, `route`, `netstat`).
| Command | Purpose / What It Does |

| :--- | :--- |
| `ip a` (or `ip addr show`) | Displays all network interfaces, MAC addresses (`link/ether`), and IPv4/IPv6 addresses. |
| `ip link set eth0 up` / `down` | Enables or disables a physical/virtual network interface. |
| `ip addr add 192.168.1.50/24 dev eth0` | Temporarily assigns an IPv4 address and subnet mask to `eth0` (resets on reboot). |
| `ip r` (or `ip route show`) | Displays the kernel IP routing table and default gateway (`default via 192.168.1.1`). |
| `ip route add default via 192.168.1.1` | Sets or adds a temporary default gateway route. |
| `ip neigh` | Displays the ARP / NDP neighbor cache (IP-to-MAC address mappings on the local subnet). |
| `nmcli con show` | Lists all NetworkManager connection profiles and their bound interfaces. |
| `nmcli con up "System eth0"` | Activates or reloads a NetworkManager connection profile after making changes. |
| `nmcli dev status` | Shows physical/virtual network device states (`connected`, `disconnected`, `unmanaged`). |

---

## 3. Socket Inspection & Network Diagnostics

| Command | Purpose / What It Does |

| :--- | :--- |
| `ss -tulnp` | Lists all listening **T**CP (`-t`) and **U**DP (`-u`) **l**istening (`-l`) sockets with **n**umeric ports (`-n`) and **p**rocess names/PIDs (`-p`). |
| `ping -c 4 8.8.8.8` | Tests basic Layer 3 ICMP connectivity and round-trip latency (always use `-c` on Linux so it stops). |
| `traceroute` / `tracepath` / `mtr` | Traces every router hop along the path to a destination IP/host (`mtr` combines `ping` + `traceroute` live). |
| `dig example.com` / `dig +short` | Queries DNS servers for A, AAAA, MX, PTR (`dig -x <IP>`), and NS records. |
| `host example.com` / `nslookup` | Quick DNS forward and reverse lookup utilities. |
| `curl -I https://example.com` | Fetches HTTP response headers to test web connectivity, status codes (`200`, `404`), and TLS. |
| `nc -zv 192.168.1.10 22` | `netcat` zero-I/O port scan to verify whether a remote TCP port is open or blocked by a firewall. |
| `tcpdump -i eth0 port 80 -nn` | Captures and inspects live network packets on an interface (`-w capture.pcap` saves for Wireshark). |

---

## 4. Network Bonding, Teaming & Bridging

- **NIC Bonding / Teaming:** Combines multiple physical NICs into a single logical interface (`bond0` or `team0`) for **redundancy (failover)** or **increased throughput (LACP)**:

  - **Mode 1 (`active-backup`):** One NIC active, secondary NIC on standby for fault tolerance (requires no special switch config).

  - **Mode 4 (`802.3ad` / LACP):** Aggregates bandwidth across all NICs simultaneously (requires LACP configured on the switch).

- **Network Bridge (`br0`):** Connects multiple network segments at Layer 2; heavily used by **KVM/QEMU virtual machines** and **containers** so guests share the host's physical network.

---

## 5. Exam Tips & Troubleshooting Gotchas

- **Can Ping IP (`8.8.8.8`) but Cannot Ping Domain (`google.com`):** Layer 3 routing works, so the issue is **DNS resolution**. Check `/etc/resolv.conf` for valid `nameserver` entries and check `/etc/nsswitch.conf` to ensure `dns` is listed on the `hosts:` line.

- **Cannot Ping Outside Local Subnet:** Check `ip route` to verify a `default via <gateway-IP>` route exists and that the gateway IP is in the same subnet as the host's IP.

- **`/etc/resolv.conf` Keeps Getting Overwritten on Reboot:** When `NetworkManager` or `systemd-resolved` manages DNS, manual edits to `/etc/resolv.conf` get wiped. Configure DNS permanently via `nmcli con mod <name> ipv4.dns "1.1.1.1 8.8.8.8"` or inside `/etc/netplan/*.yaml`.

- **Verify What Service Owns a Port:** Run `sudo ss -tulnp | grep :80` to immediately see if a port is bound to `127.0.0.1` (localhost only) vs. `0.0.0.0` (all interfaces) and which process owns it.
