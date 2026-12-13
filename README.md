# PXE Provisioning Lab

Zero-touch server provisioning, built in VMware Workstation. A VM with a
blank disk boots from the network, installs Ubuntu Server with no keyboard
input, gets a hostname and a reserved IP tied to its MAC address, and is
picked up by Prometheus automatically.

This is the "unboxing to fully online" process for a new server, done on
virtual hardware.

> All servers here are virtual machines. The boot chain (DHCP, TFTP,
> bootloader, kernel, installer) is the same one used for physical servers.

New to PXE? Start with **[the project in plain language](docs/explained.md)**.

## What it does

Register a server by its MAC address before it is powered on:

```
sudo add-node node02 00:50:56:2e:28:90 192.168.50.12
```

Then power it on. About 15 minutes later it is a running Ubuntu server named
`node02` at `192.168.50.12`, with SSH and node_exporter, showing as UP in
Prometheus. Nobody touches it after pressing the power button.

**node02 after its unattended install:** correct hostname, reserved IP, and
the whole 25 GB disk in use.

![node02 logged in over SSH after provisioning](docs/screenshots/node02-login.png)

**Both provisioned nodes found by Prometheus**, with the `hostname` label
taken from the registration:

![Prometheus target health with pxe-nodes 2/2 up](docs/screenshots/prometheus-targets.png)

## Lab layout

```
 Windows host
 ├─ Docker: Prometheus + Grafana (from the dc-monitoring lab)
 └─ route 192.168.50.0/24 via 192.168.79.10
        │
        │ VMnet8 (VMware NAT, 192.168.79.0/24, internet)
        │
 ┌──────┴──────────────────────────┐
 │ pxe-server   Ubuntu Server LTS  │
 │  ens33  192.168.79.10 (NAT)     │
 │  ens34  192.168.50.1  (pxenet)  │
 └──────┬──────────────────────────┘
        │
        │ LAN segment "pxenet" (192.168.50.0/24, no VMware DHCP)
        │
   ┌────┴─────┐   ┌──────────┐
   │ node01   │   │ node02   │   ...
   │ .50.11   │   │ .50.12   │
   └──────────┘   └──────────┘
```

| VM | RAM | Disk | Network | Notes |
|---|---|---|---|---|
| pxe-server | 2 GB | 25 GB | NAT + LAN segment `pxenet` | Installed by hand from the ISO |
| node01, node02 | 6 GB | 25 GB, blank | LAN segment `pxenet` only | Firmware set to BIOS, no CD drive |

A VMware **LAN segment** is used for pxenet because VMware's NAT and
host-only networks run their own DHCP server, which would answer the nodes
before dnsmasq could.

## Components on pxe-server

| Component | Role |
|---|---|
| **dnsmasq** | DHCP (reserved IPs per MAC) and TFTP. Its DNS server is turned off (`port=0`). |
| **PXELINUX** | BIOS network bootloader and boot menu |
| **nginx** | Serves the Ubuntu ISO, the autoinstall files and the Prometheus target list over HTTP |
| **nftables** | NAT, so nodes on the isolated pxenet can reach the internet through pxe-server |
| **add-node** | Registers a server: hostname, MAC, IP |
| **update-targets** | Rebuilds the Prometheus target list from all registered servers |

## Boot sequence

```mermaid
sequenceDiagram
    participant N as Node (blank disk)
    participant D as dnsmasq (DHCP + TFTP)
    participant W as nginx (HTTP)
    participant P as Prometheus

    N->>D: DHCPDISCOVER (PXE client, MAC 00:50:56:2e:28:90)
    D-->>N: DHCPOFFER 192.168.50.12, boot file pxelinux.0
    N->>D: DHCPREQUEST
    D-->>N: DHCPACK
    N->>D: TFTP pxelinux.0 + ldlinux.c32
    N->>D: TFTP pxelinux.cfg/01-00-50-56-2e-28-90
    Note over N,D: A per-MAC file wins over pxelinux.cfg/default
    N->>D: TFTP ubuntu/vmlinuz + ubuntu/initrd
    Note over N: Linux kernel starts
    N->>W: GET /iso/ubuntu-server.iso (2.9 GB, loaded into RAM)
    N->>W: GET /autoinstall/node02/user-data + meta-data
    Note over N: Unattended install, power off, then boots from local disk
    P->>W: GET /sd/targets.json (every 30 s)
    P->>N: Scrape 192.168.50.12:9100/metrics
```

The boot menu that unregistered machines see. The default is the local
disk, so a machine that reboots never wipes itself by accident:

![PXE Lab Boot Menu on a blank node](docs/screenshots/boot-menu.png)

The unattended installer at work: bootloader written, node_exporter and
OpenSSH installed, security updates running.

![Autoinstall log](docs/screenshots/autoinstall-log.png)

## What add-node creates

| File | Purpose |
|---|---|
| `/var/www/html/autoinstall/<name>/user-data` | Installer answers, from the template, with this node's hostname |
| `/etc/dnsmasq.d/node-<name>.conf` | `dhcp-host=<mac>,<name>,<ip>`: the reserved IP |
| `/srv/tftp/pxelinux.cfg/01-<mac>` | Boot config only this MAC sees. It skips the menu and starts the automatic install. |
| `/var/www/html/sd/targets.json` | Prometheus target list, rebuilt by `update-targets` |

Unregistered machines still get an IP from the dynamic pool
(`.100` to `.150`) and the boot menu, where "Boot from local disk" is the
default. Nothing reinstalls itself by accident.

## Autoinstall

`autoinstall/user-data.template` answers every installer question:
locale, keyboard, user, SSH server, disk layout and extra packages.

- `sizing-policy: all` makes the root volume use the whole disk.
  Ubuntu's default LVM layout leaves about half of it unallocated.
- `prometheus-node-exporter` is installed, so every node can be
  monitored from its first boot.
- `shutdown: poweroff` ends the install with the VM switched off. A
  reboot could PXE boot the node straight into another install when its
  boot order is "network first", which the
  [Redfish BMC lab](https://github.com/AYZBTR/redfish-bmc-lab) sets for
  remote reinstalls.
- The password is stored as a SHA-512 hash. The repository holds the
  placeholder `__PASSWORD_HASH__`. Generate a real hash on the server
  with `openssl passwd -6`.

## Monitoring integration

Prometheus in the [dc-monitoring lab](https://github.com/AYZBTR/dc-monitoring)
uses HTTP service discovery to read the target list from pxe-server
(see `monitoring/prometheus-pxe-nodes.yml`). Each target carries a
`hostname` label taken from the registration.

`monitoring/pxe-nodes-dashboard.json` is a Grafana dashboard for these
nodes: status, uptime, root filesystem size, CPU, memory, disk and network,
one line per hostname. Import it in Grafana under Dashboards, New, Import.

![Grafana dashboard for the provisioned nodes](docs/screenshots/grafana-pxe-nodes.png)

Windows needs a route to reach the isolated network through pxe-server
(run once, in an administrator PowerShell):

```
route -p add 192.168.50.0 mask 255.255.255.0 192.168.79.10
```

## Repository layout

```
autoinstall/user-data.template   installer answers (hostname and hash are placeholders)
dnsmasq/pxe.conf                 DHCP + TFTP config     -> /etc/dnsmasq.d/
tftp/default                     boot menu              -> /srv/tftp/pxelinux.cfg/
nftables/nftables.conf           NAT for pxenet         -> /etc/
netplan/00-installer-config.yaml fixed IPs for pxe-server -> /etc/netplan/
scripts/add-node                 register a server      -> /usr/local/sbin/
scripts/update-targets           Prometheus target list -> /usr/local/sbin/
monitoring/                      Prometheus job for the monitoring lab
docs/troubleshooting.md          problems hit while building this, and fixes
```

## Building pxe-server

On a fresh Ubuntu Server VM, first give it fixed addresses with
`netplan/00-installer-config.yaml` (copy it to `/etc/netplan/`,
`sudo chmod 600` it, then run `sudo netplan try` from the VM console, not
over SSH). Then:

```
sudo apt install -y dnsmasq pxelinux syslinux-common nginx nftables

# Config files from this repository
sudo cp dnsmasq/pxe.conf /etc/dnsmasq.d/
sudo cp nftables/nftables.conf /etc/
sudo cp scripts/add-node scripts/update-targets /usr/local/sbin/
sudo chmod +x /usr/local/sbin/add-node /usr/local/sbin/update-targets

# Routing
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-pxe-router.conf
sudo sysctl --system
sudo systemctl enable --now nftables

# Bootloader and menu
sudo mkdir -p /srv/tftp/pxelinux.cfg /srv/tftp/ubuntu
sudo cp /usr/lib/PXELINUX/pxelinux.0 /srv/tftp/
sudo cp /usr/lib/syslinux/modules/bios/{ldlinux.c32,menu.c32,libutil.c32} /srv/tftp/
sudo cp tftp/default /srv/tftp/pxelinux.cfg/

# Installer: ISO over HTTP, kernel and initrd over TFTP
sudo mkdir -p /var/www/html/iso /mnt/iso
sudo cp ubuntu-*-live-server-amd64.iso /var/www/html/iso/ubuntu-server.iso
sudo mount -o loop,ro /var/www/html/iso/ubuntu-server.iso /mnt/iso
sudo cp /mnt/iso/casper/vmlinuz /mnt/iso/casper/initrd /srv/tftp/ubuntu/
sudo umount /mnt/iso

# Autoinstall template with a real password hash
sudo mkdir -p /var/www/html/autoinstall
HASH=$(openssl passwd -6)
sed "s|__PASSWORD_HASH__|$HASH|" autoinstall/user-data.template \
  | sudo tee /var/www/html/autoinstall/user-data.template > /dev/null

sudo dnsmasq --test && sudo systemctl restart dnsmasq
```

## Troubleshooting

Every problem hit while building this lab, with its cause and fix, is in
[docs/troubleshooting.md](docs/troubleshooting.md). Highlights:

- A network-booted installer kernel panicked with
  *"System is deadlocked on memory"*: the live installer loads the whole
  ISO into RAM.

  ![Kernel panic: System is deadlocked on memory](docs/screenshots/kernel-panic.png)
- A 25 GB disk produced a 9.75 GB root filesystem. Grown live with
  `lvextend -r`, then fixed in the template.
- One invalid line in a config file stopped dnsmasq, and with it DHCP for
  the whole network.

## Limitations and next steps

- **BIOS only.** UEFI clients need a different bootloader (GRUB or iPXE).
- **No "provisioned" state.** A node's personal boot file stays after
  install. It doesn't reinstall because the BIOS tries the disk before the
  network, but a node with a failed disk would reinstall itself. Tools like
  MAAS and Foreman track each machine's state for this reason.
- **Plain HTTP.** Anyone on pxenet can read the autoinstall files,
  including the password hash. SSH keys instead of a password would
  reduce what is exposed.
- **Lab addressing.** pxe-server uses a fixed address (`192.168.79.10`) on
  VMware's NAT network, chosen outside VMware's DHCP pool. If the NAT
  subnet ever changes, the Windows route and the Prometheus URL change too.
