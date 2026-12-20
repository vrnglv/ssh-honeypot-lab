# 01 – Setup: VPS, Hardening, and Cowrie

## Environment
- DigitalOcean droplet, Ubuntu 24.04 LTS, 1 vCPU / 1 GB RAM, Amsterdam
- Managed over SSH from a Windows desktop

## 1. Harden the host first
Before exposing anything, I locked down my own access so the honeypot never shares a door with real admin.

- Created a non-root sudo user with a generic (non-personal) name
- Copied my SSH public key to it
- In `/etc/ssh/sshd_config`: moved real SSH to a high port `<ADMIN_PORT>`, set `PermitRootLogin no` and `PasswordAuthentication no`
- **Ubuntu 24.04 gotcha:** the `Port` change is ignored until you reload socket activation:
  ```
  sudo systemctl daemon-reload
  sudo systemctl restart ssh.socket
  ```
- Tested the new login in a second terminal **before** closing the first (avoids lockout)
- Firewall: `ufw allow <ADMIN_PORT>/tcp`, `ufw allow 22/tcp`, `ufw enable`

![sshd hardened + listening on admin port](images/ssh-hardened.png)

## 2. Install Cowrie
```
sudo apt-get install -y python3-pip python3-venv libssl-dev libffi-dev build-essential libpython3-dev authbind git
sudo adduser --disabled-password cowrie
sudo su - cowrie
mkdir ~/my-honeypot && cd ~/my-honeypot
python3 -m venv cowrie-env
source cowrie-env/bin/activate
python -m pip install --upgrade pip
python -m pip install cowrie
cowrie init
cowrie start
```
Verified the fake shell locally with `ssh -p 2222 root@localhost`.

![Cowrie fake shell](images/cowrie-shell.png)

## 3. Redirect port 22 → Cowrie
```
sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222
sudo apt-get install -y iptables-persistent   # saves the rule across reboots
```
Confirmed from an external machine: connecting to port 22 now lands in Cowrie. (SSH warned the host key "changed", which is expected, port 22 now presents Cowrie's key, not the real host's.)

## 4. Auto-start on reboot
Cowrie must survive a reboot or collection silently dies. systemd unit at `/etc/systemd/system/cowrie.service`:
```
[Service]
Type=oneshot
RemainAfterExit=yes
User=cowrie
Group=cowrie
WorkingDirectory=/home/cowrie/my-honeypot
Environment=PATH=/home/cowrie/my-honeypot/cowrie-env/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
ExecStart=/home/cowrie/my-honeypot/cowrie-env/bin/cowrie start
ExecStop=/home/cowrie/my-honeypot/cowrie-env/bin/cowrie stop
```
Then `systemctl enable --now cowrie`. Verified it comes back after `sudo reboot`.

![cowrie.service active + listening on 2222](images/cowrie-service.png)

## Issues and fixes
| Issue | Cause | Fix |
|-------|-------|-----|
| `Port 50022` ignored, connection refused | Ubuntu 24.04 socket activation ignores sshd_config Port until reload | `systemctl daemon-reload` + `restart ssh.socket` |
| Host key "has changed" warning on port 22 | Port 22 now serves Cowrie's key, not the real host | `ssh-keygen -R <ip>`, reconnect (expected behaviour) |
| systemd start failed: `FileNotFoundError` on twistd | venv not on PATH under systemd | Added `Environment=PATH=...cowrie-env/bin:...` to the unit |

## What I learned
WIP
