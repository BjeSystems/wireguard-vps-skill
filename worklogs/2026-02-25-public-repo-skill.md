# Public repo: WireGuard VPS skill

**Date**: 2026-02-25  
**Task**: Publish public repo with anonymized skill and MD for "VPN on your VPS".

## Context

Internal provisioning was done in a private repo (wireguard-hub). This task extracts a reusable, public-facing skill and documentation with all secrets removed and instructions generalized for humans and agents.

## Decisions

- **New repo**: wireguard-vps-skill (not converting private repo to public, to avoid history leaks).
- **Two audiences**: README for humans; `docs/skills/wireguard-vps-provision/SKILL.md` for agents.
- **Placeholders**: VPS_IP, VPS_USER, VPS_PORT, MAIN_IF; no real hostnames or keys.
- **Interface**: Document detection via `ip route | grep default`; examples use eth0/ens1.

## Validation

- No IP addresses in committed files.
- No passwords, tokens, or key material.
- README and SKILL reference only generic values and paths.
- Public push after scan.

## Constraints followed

- Workflow: Sync → Definition → Architecture → Plan → Implementation → Validation → Commit.
- One logical task, one commit.
- Public only after explicit user request and secret scan.
