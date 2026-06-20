# 🖥️ Born2beRoot

> *"This project aims to introduce you to the wonderful world of virtualization."*

A system administration project from [42 School](https://42.fr) — set up your first virtual machine under strict rules, and discover the basics of Linux system administration.

---

## 📚 About

**Born2beRoot** is an introduction to virtualization and system administration. You will install and configure a **Debian** virtual machine from scratch, applying security policies, user management, and automated monitoring — all without a graphical interface.

---

## 🛠️ Technical Stack

| Component | Choice |
|---|---|
| Hypervisor | VirtualBox (or UTM on Apple Silicon) |
| OS | Debian (latest stable) |
| Partitioning | LVM with encrypted partitions |
| Firewall | UFW |
| Remote access | SSH |
| Password policy | PAM (`libpam-pwquality`) |
| Sudo policy | Custom `/etc/sudoers.d/` rules |
| Monitoring | Custom `monitoring.sh` (cron) |

---

## 📋 Requirements

### Partitioning

The disk must use **LVM** (Logical Volume Manager) with at least the following encrypted partitions:

```
sda1          → /boot  (not encrypted)
sda5 (LVM)
  ├── root    → /
  ├── swap    → [SWAP]
  ├── home    → /home
  ├── var     → /var
  ├── srv     → /srv
  ├── tmp     → /tmp
  └── var-log → /var/log
```

> Verify with: `lsblk`

---

### SSH

- Runs on port **4242** only
- Root login via SSH is **disabled**

```bash
# /etc/ssh/sshd_config
Port 4242
PermitRootLogin no
```

> Verify with: `sudo systemctl status ssh`

---

### UFW Firewall

- Only port **4242** is open

```bash
sudo ufw status verbose
```

---

### Password Policy

Configured via `/etc/security/pwquality.conf` and `/etc/pam.d/common-password`:

| Rule | Value |
|---|---|
| Expires every | 30 days |
| Minimum days before change | 2 days |
| Warning before expiry | 7 days |
| Minimum length | 10 characters |
| Must contain uppercase | yes |
| Must contain digit | yes |
| Max consecutive identical chars | 3 |
| Cannot contain username | yes |
| New password differs from old | at least 7 characters |
| Root follows same rules | yes |

```bash
# /etc/login.defs
PASS_MAX_DAYS   30
PASS_MIN_DAYS   2
PASS_WARN_AGE   7
```

---

### Sudo Policy

Configured in `/etc/sudoers.d/sudoconfig`:

```
Defaults    passwd_tries=3
Defaults    badpass_message="Wrong password. Try again."
Defaults    logfile="/var/log/sudo/sudo.log"
Defaults    log_input, log_output
Defaults    requiretty
Defaults    secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
```

---

### User & Groups

- A user with your **login** exists (not root)
- That user belongs to `sudo` and `user42` groups

```bash
# Create user
sudo adduser <username>

# Add to groups
sudo usermod -aG sudo <username>
sudo usermod -aG user42 <username>

# Verify
groups <username>
```

---

## 📊 Monitoring Script

A `monitoring.sh` script runs every **10 minutes** via cron and broadcasts system info to all terminals using `wall`.

### Content displayed

```
#Architecture    : Linux debian 6.1.0-21-amd64 #1 SMP ...
#CPU physical    : 1
#vCPU            : 1
#Memory Usage    : 512/1987MB (25.76%)
#Disk Usage      : 1.2/8.0GB (15%)
#CPU load        : 12.5%
#Last boot       : 2024-01-15 09:32
#LVM use         : yes
#Connections TCP : 1 ESTABLISHED
#User log        : 1
#Network         : IP 10.0.2.15 (08:00:27:ab:cd:ef)
#Sudo            : 42 cmd
```

### Cron setup

```bash
sudo crontab -u root -e
```

```
*/10 * * * * /usr/local/bin/monitoring.sh
```

---

## 🔍 Useful Commands (Defense)

```bash
# Check OS and kernel version
uname -a
cat /etc/os-release

# Check LVM partitions
lsblk
sudo lvdisplay

# Check UFW rules
sudo ufw status verbose

# Check SSH status
sudo systemctl status ssh
ss -tlnp | grep 4242

# Check password policy
sudo chage -l <username>

# Check user groups
groups <username>
getent group sudo
getent group user42

# Check sudo log
sudo cat /var/log/sudo/sudo.log

# Check hostname
hostname

# Change hostname
sudo hostnamectl set-hostname <new_name>
sudo nano /etc/hosts   # update 127.0.1.1 line

# Cron jobs
sudo crontab -u root -l
```

---

## ✅ Defense Checklist

- [ ] Signature of the VM matches `signature.txt`
- [ ] OS is Debian (no GUI)
- [ ] Hostname is `your_login42`
- [ ] Correct LVM partition structure visible with `lsblk`
- [ ] SSH running on port 4242, root login disabled
- [ ] UFW active, only port 4242 open
- [ ] Password policy correctly applied
- [ ] `sudo` group and `user42` group exist and your user is in both
- [ ] Sudo logging works (`/var/log/sudo/sudo.log`)
- [ ] `monitoring.sh` runs every 10 minutes via cron
- [ ] Can create a new user and assign a group live during defense

---

## 👤 Author

| Name | GitHub |
|------|--------|
| Your Name | [@Maxou911](https://github.com/Maxou911) |

---

## 📝 License

This project is part of the 42 School curriculum and is for educational purposes only.
