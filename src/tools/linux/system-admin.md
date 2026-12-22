# System Administration for FRC Linux Systems

Practical Linux administration for keeping driver-station/programming laptops and robot controllers healthy during build season and competitions.

## User Permissions & Hardware Access

On Linux laptops, tools like CANable/USB-to-CAN adapters and serial devices require membership in the `dialout` (or `uucp` on Arch) group:

```bash
# Check your user and groups
whoami
groups

# Grant serial / USB hardware access (log out & back in afterward)
sudo usermod -aG dialout "$USER"

# Make a script executable
chmod +x scripts/check.sh
```

## Network Configuration for Robot & Radio Testing

When connecting directly over Ethernet to a robot radio or controller without DHCP, set a static IP in Team 1757's subnet (`10.17.57.x`, e.g., `10.17.57.50/24`), then switch back to automatic DHCP when returning to school/home Wi-Fi!

### Using `nmcli` (NetworkManager — Ubuntu, Fedora, etc.)

```bash
# List interfaces and connection profiles
ip addr show
nmcli connection show

# Create a reusable static profile for direct Ethernet robot testing
nmcli connection add type ethernet con-name "frc-static" ifname eth0 \
  ip4.addresses 10.17.57.50/24 ip4.gateway 10.17.57.1 ip4.method manual

# Switch to static robot Ethernet, then back to normal DHCP later:
nmcli connection up "frc-static"
nmcli connection up "Wired connection 1"
```

### Quick Network Diagnostics

```bash
# Verify reachability to radio (10.17.57.1) or robot (10.17.57.2 / mDNS)
ping -c 3 10.17.57.1
ping -c 3 roborio-1757-frc.local

# Inspect open ports (e.g., verify NT4 port 5810 or SSH port 22)
ss -tuln
```

## SSH Keys & Config (`~/.ssh/config`)

Generating an `ed25519` key and adding a `~/.ssh/config` entry lets you type `ssh robot` without remembering hostnames or passwords:

```bash
# Generate an SSH key (one-time)
ssh-keygen -t ed25519 -C "you@example.com"

# Copy your public key to the robot controller
ssh-copy-id admin@roborio-1757-frc.local
```

Add to `~/.ssh/config`:

```sshconfig
Host robot
    HostName roborio-1757-frc.local
    User admin
    IdentityFile ~/.ssh/id_ed25519
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
```

> **Why `UserKnownHostsFile /dev/null` only for `roborio-*`?** Re-imaging a robot controller regenerates its host key, which otherwise triggers scary SSH key-mismatch errors in the pit. Keep strict checking enabled for GitHub and normal servers!

## Resource & Log Maintenance

Keeping disk space clean prevents failed deploys and lost `.wpilog` recordings:

```bash
# Check free disk space and memory
df -h
free -h

# Find largest folders inside /home/lvuser on the robot
du -sh /home/lvuser/* | sort -h

# Remove old fallback logs after copying them off the robot
rm -f /home/lvuser/pyLogs/*.wpilog
```

## Installing Packages on Development Laptops

### Debian / Ubuntu (`apt`)
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl lazygit openssh-client
```

### Fedora (`dnf`)
```bash
sudo dnf install -y git curl openssh-clients
```

### Arch Linux (`pacman`)
```bash
sudo pacman -Syu git curl lazygit openssh
```

*(Install `uv` via the official installer in [Python Development Environment](./python-dev.md) rather than distro Python packages so you get the latest `uv` and Python `3.12+` support.)*

## Official Documentation

- [NetworkManager `nmcli` Reference](https://networkmanager.dev/docs/api/latest/nmcli.html)
- [OpenSSH Client Config Manual](https://man.openbsd.org/ssh_config)
- [WPILib Networking Basics](https://docs.wpilib.org/en/stable/docs/networking/networking-introduction/ip-configurations.html)
