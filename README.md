<div align="center">

# ⚡ Stark Linux Toolkit

### Server automation, diagnostics & premium system customization

[![Platform](https://img.shields.io/badge/Platform-Linux-111827?style=for-the-badge&logo=linux&logoColor=white)](https://www.linux.org/)
[![Shell](https://img.shields.io/badge/Shell-Bash-1f2937?style=for-the-badge&logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Author](https://img.shields.io/badge/Author-Stark%20Coder-7c3aed?style=for-the-badge)](https://github.com/Stark-Coder)

**A curated collection of powerful Bash utilities for Linux servers.**

</div>

---

> [!CAUTION]
> These scripts can modify SSH, PAM, repositories, system packages, networking, and systemd services. Always review the source and keep remote recovery access before running system-level tools on production servers.

## ✦ Toolkit highlights

| | Capability | Tools |
|:---:|---|---|
| 🔐 | **Secure remote access** | SSH configuration, root password setup, custom MOTDs |
| 🖥️ | **Infrastructure automation** | Proxmox VE installation and server setup |
| 🌐 | **Tunneling & networking** | fxTunnel and LocaltoNet automation |
| 📊 | **System intelligence** | Hardware, OS, virtualization and provider detection |
| ⚙️ | **Environment setup** | Ubuntu PRoot environment and Fastfetch |

---

## 📦 Script directory

| Script | Purpose | Access |
|---|---|:---:|
| `root.sh` | Ubuntu 22.04 PRoot environment for amd64 and arm64 | User |
| `ssh.sh` | Secure SSH setup with backup and root credential update | Root |
| `ssh-crinix.sh` | CrinixCloud SSH setup with premium MOTD | Root |
| `rdp.sh` | Reserved placeholder — implementation not yet available | — |
| `fastfetch.sh` | Fastfetch installation for Debian amd64/arm64 | Sudo |
| `detect-server.sh` | OS, hardware and virtualization analysis | User |
| `fxtunnel-installer.sh` | fxTunnel install and systemd service manager | Root |
| `localtonet.sh` | LocaltoNet install and token authentication | Root |
| `proxmox-installer.sh` | Proxmox VE 8/9 installer for fresh Debian hosts | Root |
| `test.sh` | Stark Proxmox VE installer variant v3.1.1 | Root |
| `crinix.sh` | CrinixCloud custom MOTD installer | Root |
| `starkcoder.sh` | Stark Coder premium MOTD installer | Root |

---

## 🚀 Quick start

### 1. Prepare the scripts

```bash
git clone https://github.com/itscryzix/Stark-Linux.git
cd Stark-Linux
chmod +x *.sh
```

### 2. Run a script

```bash
sudo bash root.sh
```

### 3. Run as a standard user

```bash
bash detect-server.sh
```

---

## 🧰 Popular commands

### Server & hardware detection

```bash
bash detect-server.sh
```

Detects OS details, CPU, memory, disk, virtualization technology, server type and estimated hosting provider.

### Fastfetch installer

```bash
sudo bash fastfetch.sh
```

Automatically downloads and installs the official package for supported Debian architectures.

### SSH configuration

```bash
sudo bash ssh.sh
```

> Creates `/etc/ssh/sshd_config.bak`, applies SSH settings, restarts the service and prompts for a new root password.

### Ubuntu PRoot environment

```bash
bash root.sh
```

Downloads Ubuntu 22.04 rootfs, extracts it into the current directory and launches a prepared PRoot environment.

### fxTunnel manager

```bash
sudo bash fxtunnel-installer.sh
```

Includes installation, tunnel creation, service listing, restart/stop controls and stuck-service repair.

### LocaltoNet

```bash
sudo bash localtonet.sh
```

After authentication, tunnels can be started with:

```bash
localtonet http 80
localtonet tcp 25565
```

---

## <img src="https://cdn.simpleicons.org/proxmox/E57000" width="22" /> Proxmox installation

Designed for fresh Debian systems:

| Debian release | Target |
|---|---|
| Debian 12 — Bookworm | Proxmox VE 8 |
| Debian 13 — Trixie | Proxmox VE 9 |

```bash
sudo bash proxmox-installer.sh
```

The installer performs repository setup, hostname/IP validation, configuration backup and package installation. A reboot is recommended after completion.

**Before running:**

- Use a fresh Debian host
- Remove existing Proxmox packages or cluster configuration
- Verify the management IPv4 address
- Keep console/access recovery available
- Review the backup and log location: `/var/log`

---

## 🎨 Premium MOTD

Install a branded SSH login banner:

```bash
sudo bash crinix.sh
sudo bash starkcoder.sh
```

Reconnect through SSH to view the customized MOTD. These scripts may disable default MOTD scripts and modify PAM behavior.

---

## 🛡️ Requirements

- Linux environment
- Bash shell
- `sudo` or direct root access
- Internet connectivity
- Debian/Ubuntu support for package-based tools
- `amd64` or `arm64` for supported scripts

## ⚠️ Safety checklist

- [ ] Take a complete server snapshot or backup
- [ ] Confirm SSH recovery access
- [ ] Review scripts before execution
- [ ] Avoid running Proxmox tools on existing clusters
- [ ] Test on a staging server first
- [ ] Keep service credentials private

---

<div align="center">

### Built for the Stark ecosystem

**Stark Coder** · Linux Automation · Server Tools

[![Made in Bash](https://img.shields.io/badge/Made%20with-Bash-1f2937?style=flat-square&logo=gnu-bash&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Status-Active-16a34a?style=flat-square)](#)

</div>
