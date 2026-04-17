# 01 - Initial Server Setup

**Date:** 2026-04-16
**Environment:** Rocky Linux 10 VM on Proxmox

## Steps Completed
1. Installed Rocky Linux 10 (Minimal) as a Proxmox VM
2. Verified network connectivity
3. Enabled and confirmed sshd running
4. Created non-root user `jonathan` with wheel/sudo access
5. Disabled root SSH login via sshd_config

## Commands Used
- `systemctl enable --now sshd`
- `useradd -m -G wheel jonathan`
- `sed -i 's/#PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config`
- `systemctl restart sshd`

## Notes
Always SSH as a named user, never root. Root SSH disabled as security hardening.
