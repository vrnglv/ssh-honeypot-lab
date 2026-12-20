# SSH Honeypot Lab (Cowrie)

A Cowrie SSH honeypot on a public VPS, capturing real-world attack traffic for analysis.

**Status: deployed and collecting (Dec 2026). Analysis phase pending.**

## What this shows
- Deploying and hardening a public-facing Linux server
- Running a medium-interaction SSH honeypot (Cowrie) safely
- (Planned) Parsing the logs with my own Python tool and analysing attacker behaviour

## Design

Attackers hitting port 22 are transparently redirected to Cowrie on 2222, where they get a fake shell that logs everything. My real administrative SSH runs on a separate high port, key-only, so the honeypot never exposes the actual host.

| Thing | Value |
|-------|-------|
| Provider | DigitalOcean (1 vCPU, 1 GB RAM), Amsterdam |
| OS | Ubuntu 24.04 LTS |
| Honeypot | Cowrie (medium interaction), listening on 2222 |
| Public SSH | Port 22 → redirected to Cowrie |
| Real admin SSH | `<ADMIN_PORT>` (key-only, root login disabled) |

## Documentation
1. [01 – Setup: VPS, hardening, Cowrie](01-setup.md)
2. 02 – 
3. 03 – WIP
4. 04 – 

## Tools
DigitalOcean, Ubuntu Server, Cowrie, systemd, iptables, ufw, (planned) Python log parser

## Safety notes
- No personal data on the box; generic admin username
- Real SSH on a non-standard, key-only port
- Captured malware is never executed
