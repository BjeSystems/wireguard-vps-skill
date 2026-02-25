# Skill: WireGuard VPN on Your VPS

Use when a user or agent needs to provision a WireGuard VPN server on a remote VPS over SSH. Outcome: a working WireGuard interface (hub) on the VPS, with IP forwarding and firewall rules; no client/peer configuration in this skill.

---

## Prerequisites

- A VPS with Ubuntu 22.04+ and root (or sudo) SSH access
- Locally: SSH client; for non-interactive password auth, `sshpass` (e.g. `apt install sshpass`)

---

## 1. Gather access (do not proceed without)

Obtain and store securely (e.g. in a gitignored `.env`):

- `VPS_IP` — server public IP
- `VPS_PORT` — SSH port (default 22)
- `VPS_USER` — e.g. `root` or a user with sudo
- Auth: either path to SSH private key, or password (for scripts, sshpass)

Confirm sudo if not root.

---

## 2. Connect and audit

- Connect: `ssh -p $VPS_PORT $VPS_USER@$VPS_IP` (or `ssh -i /path/to/key ...`).
- Record: hostname, public IP (`curl -s ifconfig.me`), main interface (e.g. `ip route | grep default` → use the interface name, often `eth0` or `ens1`).
- Run: `lsb_release -a`, `uname -r`, `whoami`, `sudo -l` (if not root).
- Check: `sysctl net.ipv4.ip_forward`, `ufw status`, `iptables -L` (optional).
- Ensure your chosen VPN subnet (e.g. `10.20.0.0/24`) does not conflict with existing routes or Docker networks; adjust if needed.

---

## 3. Install WireGuard on VPS

```bash
# On VPS (via SSH)
sudo apt update && sudo apt install wireguard -y
wg --version
```

---

## 4. Generate server keys on VPS

```bash
# On VPS
sudo umask 077
sudo wg genkey | sudo tee /etc/wireguard/server_private.key | sudo wg pubkey | sudo tee /etc/wireguard/server_public.key
sudo chmod 600 /etc/wireguard/server_private.key
```

Do not log or publish the private key. The public key is safe to share with peers later.

---

## 5. Configure WireGuard interface (e.g. wg0)

Choose a subnet (e.g. `10.20.0.0/24`), server address (e.g. `10.20.0.1/24`), and port (e.g. `51820`). Set `MAIN_IF` to the main outbound interface from step 2 (e.g. `eth0` or `ens1`).

Create `/etc/wireguard/wg0.conf`:

```ini
[Interface]
Address = 10.20.0.1/24
ListenPort = 51820
PrivateKey = <contents of /etc/wireguard/server_private.key>
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o MAIN_IF -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o MAIN_IF -j MASQUERADE
```

Replace `MAIN_IF` with the actual interface name. Restrict permissions: `chmod 600 /etc/wireguard/wg0.conf`.

---

## 6. Enable IP forwarding persistently

```bash
# On VPS
echo 'net.ipv4.ip_forward=1' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

---

## 7. Firewall

Open only what is needed (WireGuard + SSH):

```bash
# On VPS
sudo ufw allow 51820/udp
sudo ufw allow 22/tcp
sudo ufw --force enable
sudo ufw status
```

---

## 8. Start and enable WireGuard

```bash
# On VPS
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
wg show
```

---

## Validation

- `wg show` — interface listed, listening on chosen port
- `ip a show wg0` — address e.g. `10.20.0.1/24`
- `sysctl net.ipv4.ip_forward` — `1`
- `sudo systemctl is-active wg-quick@wg0` — `active`
- UFW (if used): `51820/udp` and SSH allowed

---

## Constraints

- Do not add peer/client blocks in this skill; that is a separate step.
- Do not modify Docker or other stacks unless required.
- Never log or commit private keys or passwords.

---

## Error cases

- **sshpass missing** — install locally: e.g. `sudo apt install sshpass`
- **Heredoc / variable** — when writing config over SSH, expand variables on the server (e.g. `PRIVATE_KEY=$(cat /etc/wireguard/server_private.key)` then use `$PRIVATE_KEY` in the heredoc), or paste key contents carefully without logging
- **UFW blocks SSH** — ensure `ufw allow 22/tcp` (or your SSH port) before enabling UFW
