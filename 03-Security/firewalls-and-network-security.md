# Domain 3.1: Firewalls, SSH Hardening & Network Security (CompTIA Linux+ XK0-006)

## 1. Linux Host Firewall Architecture

Modern Linux kernels filter network packets using the **Netfilter** framework in kernel space. Userspace tools configure Netfilter rules:

- **`nftables`:** The modern kernel packet-filtering framework replacing legacy `iptables`.

- **`firewalld`:** Dynamic zone-based firewall daemon (default on **RHEL, Rocky, Fedora**); uses `nftables` as its backend.

- **`ufw` (Uncomplicated Firewall):** Simplified firewall frontend commonly used on Ubuntu; availability and default activation vary by distribution and installation.

---

## 2. `firewalld` Commands (RHEL / Rocky / Fedora)

`firewalld` groups network interfaces into trust **zones** (such as `public`, `trusted`, `dmz`, `drop`, `block`). Rules added without `--permanent` take effect immediately but **disappear on reboot**.

| Command | Purpose / What It Does |
| :--- | :--- |
| `firewall-cmd --state` | Checks whether the `firewalld` daemon is running. |
| `firewall-cmd --get-default-zone` | Shows the active default zone (usually `public`). |
| `firewall-cmd --list-all` | Displays all active interfaces, allowed services, and open ports in the default zone. |
| `firewall-cmd --add-service=https --permanent` | Permanently allows HTTPS (`443/tcp`) traffic in the default zone. |
| `firewall-cmd --add-port=8080/tcp --permanent` | Permanently opens a custom TCP port (`8080`) in the default zone. |
| `firewall-cmd --remove-service=cockpit --permanent` | Permanently removes an allowed service from the zone. |
| `firewall-cmd --reload` | Applies `--permanent` rules to the live running firewall without dropping existing sessions. |
| `firewall-cmd --runtime-to-permanent` | Saves temporary live rules so they persist across reboots. |

---

## 3. `ufw` & `iptables` / `nftables` Reference

- **Ubuntu / Debian (`ufw`):**

  - `ufw status verbose` — Checks if `ufw` is active and lists all numbered rules and default policies.

  - `ufw enable` / `ufw disable` — Enables or disables the firewall across reboots.

  - `ufw allow 22/tcp` or `ufw allow ssh` — Allows incoming SSH traffic.

  - `ufw allow from 192.168.1.50 to any port 3306` — Restricts MySQL access to a single trusted IP.

  - `ufw deny 23/tcp` — Blocks Telnet traffic.

  - `ufw delete allow 80/tcp` — Removes an existing rule.

- **Legacy `iptables` / Modern `nftables`:**

  - `iptables -L -n -v` — Lists all active `iptables` chains (`INPUT`, `FORWARD`, `OUTPUT`) with numeric IPs/ports and packet counters.

  - `nft list ruleset` — Displays the complete active `nftables` tables, chains, and rules.

---

## 4. SSH Hardening & Key-Based Authentication

- **Server Config File:** `/etc/ssh/sshd_config` (and drop-in files in `/etc/ssh/sshd_config.d/*.conf`).

- **Essential Hardening Directives in `/etc/ssh/sshd_config`:**

  - `PermitRootLogin no` — Prevents direct root login over SSH (admins must log in as standard users and use `sudo`).

  - `PasswordAuthentication no` — Disables password logins, enforcing cryptographic SSH key pairs.

  - `PubkeyAuthentication yes` — Enables SSH public-key authentication.

  - `Port 2222` — Moves SSH off default port 22 to reduce automated bot scans (requires updating firewall & SELinux port labels).

  - `AllowUsers jalisa admin` — Whitelists only specific user accounts permitted to connect via SSH.

  - `MaxAuthTries 3` — Disconnects after 3 failed authentication attempts.

- **Generating & Deploying SSH Keys (Client -> Server):**

  1. Generate key pair on client: `ssh-keygen -t ed25519` (creates private key `~/.ssh/id_ed25519` and public key `~/.ssh/id_ed25519.pub`).

  2. Copy public key to remote server: `ssh-copy-id jalisa@192.168.1.20` (appends `.pub` into `~/.ssh/authorized_keys` on the server).

- **Mandatory SSH File Permissions (StrictMode):**

  - `~/.ssh` directory: **`700`** (`drwx------`)

  - `~/.ssh/authorized_keys`: **`600`** (`-rw-------`)

  - `~/.ssh/id_ed25519` (private key): **`600`** (`-rw-------`)

---

## 5. Intrusion Prevention & Tunneling (`fail2ban` & VPNs)

- **`fail2ban`:** Monitors authentication logs (`/var/log/secure` or `/var/log/auth.log`) for repeated failed login attempts and dynamically adds firewall rules to ban offending IPs.

  - Config files: `/etc/fail2ban/jail.conf` (default) -> override settings in **`/etc/fail2ban/jail.local`**.

  - `fail2ban-client status sshd` — Shows currently banned IPs for the SSH jail.

- **SSH Port Forwarding (Tunneling):**

  - **Local Port Forwarding (`-L`):** `ssh -L 8080:localhost:80 user@server` — Forwards local port `8080` on your machine through an encrypted SSH tunnel to port `80` on the remote server.

- **WireGuard (`wg` / `wg-quick`):** Modern, lightweight kernel-level VPN configured via `/etc/wireguard/wg0.conf` (`wg-quick up wg0`, `wg show`).

---

## 6. Exam Tips & Troubleshooting Gotchas

- **Firewall Rule Works Now, Disappears After Reboot:** In `firewalld`, forgetting `--permanent` only modifies the runtime firewall. Conversely, adding `--permanent` without running `firewall-cmd --reload` means the rule won't work until the next reboot. Always use **both** `--permanent` and `--reload`.

- **SSH Key Authentication Ignored (Still Asking for Password):** Check ownership and permissions on the remote server. If `~/.ssh` or `authorized_keys` is writable by group or others, `sshd` may reject the key. Use `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys`; ensure the account owns both paths.

- **Test SSH Config Before Restarting `sshd`:** Always run `sshd -t` after editing `/etc/ssh/sshd_config` to check for syntax typos so you don't lock yourself out of a remote server.
