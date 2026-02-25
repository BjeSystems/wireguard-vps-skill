# WireGuard VPN on Your VPS

How to set up a personal WireGuard VPN server on your own VPS. No real credentials or keys are stored in this repo; use your own.

---

## What you get

- A WireGuard server (hub) on your VPS: one interface, e.g. `10.20.0.1/24`, listening on UDP (e.g. port `51820`).
- IP forwarding and NAT so clients can use the server to reach the internet.
- Firewall (UFW) with only WireGuard and SSH ports open.

You will add clients/peers yourself later (not covered here).

---

## What you need

- A VPS (Ubuntu 22.04 or similar), with root or sudo over SSH.
- Your VPS IP, SSH user, and either an SSH key or password.
- On your machine: SSH client; for automation with password, `sshpass` (e.g. `sudo apt install sshpass` on Linux).

---

## Quick steps (human)

1. **Collect**  
   VPS IP, SSH port, SSH user, and key path or password. Keep them out of git (e.g. a local `.env` or notes).

2. **Connect and check**  
   SSH in and note:
   - Hostname and public IP (`curl -s ifconfig.me`).
   - Main network interface (`ip route | grep default` — use the interface name, e.g. `eth0` or `ens1`).

3. **On the VPS**
   - Install: `sudo apt update && sudo apt install wireguard -y`
   - Generate keys:
     ```bash
     sudo umask 077
     sudo wg genkey | sudo tee /etc/wireguard/server_private.key | sudo wg pubkey | sudo tee /etc/wireguard/server_public.key
     sudo chmod 600 /etc/wireguard/server_private.key
     ```
   - Create `/etc/wireguard/wg0.conf` with:
     - `Address = 10.20.0.1/24` (or your chosen subnet)
     - `ListenPort = 51820`
     - `PrivateKey = <paste contents of server_private.key>`
     - `PostUp` / `PostDown`: forward and NAT via the main interface (replace `eth0` with your interface if different):
       - `PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`
       - `PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE`
   - Enable forwarding: `echo 'net.ipv4.ip_forward=1' | sudo tee -a /etc/sysctl.conf && sudo sysctl -p`
   - Firewall: `sudo ufw allow 51820/udp` and `sudo ufw allow 22/tcp`, then `sudo ufw --force enable`
   - Start: `sudo systemctl enable wg-quick@wg0 && sudo systemctl start wg-quick@wg0`
   - Check: `wg show` and `ip a show wg0`

4. **Security**  
   Do not commit `.env`, keys, or passwords. Use placeholders (e.g. `YOUR_VPS_IP`) in any docs you publish.

---

## For agents / automation

The machine-readable procedural skill is in:

**`docs/skills/wireguard-vps-provision/SKILL.md`**

It uses placeholders (`VPS_IP`, `VPS_USER`, `MAIN_IF`, etc.). Replace them with your environment or user input; never store real secrets in the repo.

---

## License

Use and adapt as you like. No warranty; you are responsible for securing your VPS and keys.
