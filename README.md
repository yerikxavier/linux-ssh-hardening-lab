# Linux SSH Hardening & Host Baseline Lab

![Domain](https://img.shields.io/badge/Domain-System%20Hardening%20%26%20Defense-blue)
![OS](https://img.shields.io/badge/OS-Debian%20%2F%20Ubuntu%20Linux-yellow)
![Tools](https://img.shields.io/badge/Tools-OpenSSH%20%7C%20UFW%20%7C%20Fail2Ban-green)

## 📌 Overview

This repository documents a practical, reproducible **Linux Server Hardening** baseline focused on securing **OpenSSH**, restricting network exposure with a host firewall (**UFW**), and deploying automated brute-force mitigation (**Fail2Ban**). It also includes a brief forensic preservation checklist for post-incident triage.

> **Scope & Disclaimer:** Executed strictly in an isolated virtual lab environment (Debian/Ubuntu) for defensive portfolio and interview preparation. Always verify SSH key access in a secondary terminal session before closing your active session.

---

## 🎯 Hardening Objectives

- Eliminate password-based and direct `root` SSH login vectors.
- Restrict inbound network exposure to strictly required administrative ports and subnets.
- Reduce automated brute-force noise with active ban policies.
- Maintain a clean baseline checklist aligned with **CIS Benchmark** principles.

---

## 🔄 Before vs. After Baseline

| Control | Default / Before | Hardened / After |
| :--- | :--- | :--- |
| **Root Login** | `PermitRootLogin yes` (or default) | `PermitRootLogin no` |
| **Password Auth** | `PasswordAuthentication yes` | `PasswordAuthentication no` (Key-only) |
| **Empty Passwords** | Unspecified / default | `PermitEmptyPasswords no` |
| **Max Auth Tries** | `6` | `3` |
| **Host Firewall** | Open / inactive | `ufw` active (`default deny incoming`) |
| **Brute-Force Protection** | None | `fail2ban` active on `sshd` jail |

---

## 🛠️ Step-by-Step Hardening Configuration

### 1. SSH Key-Based Authentication (Client → Server)
Generate an Ed25519 key pair on your workstation and copy the public key to the server before disabling passwords.

```bash
ssh-keygen -t ed25519 -C "admin-lab"
ssh-copy-id <user>@<server-ip>
```

### 2. Harden OpenSSH Daemon (`/etc/ssh/sshd_config`)
Back up the original config, apply the hardened directives, validate syntax, and restart `sshd`.

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo tee /etc/ssh/sshd_config.d/99-hardening.conf > /dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
PermitEmptyPasswords no
KbdInteractiveAuthentication no
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
AllowAgentForwarding no
EOF

sudo sshd -t && sudo systemctl reload sshd
```

### 3. Host Firewall (`ufw`)
Enforce a default-deny inbound policy and allow SSH only from your trusted management subnet or IP.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.0.0/24 to any port 22 proto tcp
sudo ufw enable
sudo ufw status verbose
```

### 4. Automated Brute-Force Mitigation (`fail2ban`)
Enable `fail2ban` with a local jail override for `sshd`.

```bash
sudo apt update && sudo apt install -y fail2ban
sudo tee /etc/fail2ban/jail.local > /dev/null <<'EOF'
[sshd]
enabled = true
port = 22
maxretry = 3
findtime = 10m
bantime = 1h
EOF

sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

---

## 🔍 Basic Verification & Audit Commands

Confirm that the active SSH daemon and firewall reflect the hardened baseline:

```bash
sudo sshd -T | grep -E "permitrootlogin|passwordauthentication|maxauthtries|x11forwarding"
sudo ufw status numbered
sudo fail2ban-client status sshd
```

---

## 🧾 Quick Forensic Preservation Checklist (Bonus)

If unauthorized access is suspected prior to hardening, preserve volatile and disk evidence before making destructive changes:

- Capture active network connections and listening ports (`ss -tunap`).
- Review active sessions and login history (`who`, `last`, `lastb`).
- Export `/var/log/auth.log` and inspect suspicious `cron` jobs (`crontab -l`, `/etc/cron.*`).
- Check newly added SSH keys in `~/.ssh/authorized_keys` and modified accounts in `/etc/passwd`.
- For deeper offline analysis, acquire disk/memory images for triage with **FTK Imager**, **Autopsy**, or **Volatility**.

---

## 👤 Author

**Yerik Xavier Chaparro Guaraca**  
*Cybersecurity Student — Collège Herzing (Montreal, QC)*  
*Focus: Linux/Windows Hardening, SOC Tier 1 Triage, OT/ICS Security & Digital Forensics*
