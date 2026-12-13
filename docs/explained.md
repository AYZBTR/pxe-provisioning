# The project in plain language

A walkthrough of what this lab does and why, from the beginning, without
the jargon.

## The problem

A data center receives hundreds of new servers. Each one arrives with an
**empty disk**: no operating system, nothing. Installing them one by one
from a USB stick would take forever, and many sit in rooms or countries
where nobody is standing next to them.

So this lab builds a system where you **switch on an empty server, and it
installs itself over the network.** That is called **PXE booting**
(Preboot eXecution Environment). Every server's network card has a tiny
program built in that can ask the network for something to boot.

## The pretend data center

There are no real servers here, so VMware plays the hardware:

- **pxe-server**: the helper machine that knows how to install other
  machines. Ubuntu was installed on it by hand, the normal way.
- **node01 and node02**: empty VMs that play new servers fresh out of the
  box. No disc, no operating system.
- **pxenet**: a private cable between them (a VMware LAN Segment). It is
  isolated, so nothing here can disturb the home network.

## What was built, step by step

**1. An address giver and file sender (dnsmasq).**
When an empty node wakes up, it shouts "I need an IP address!" dnsmasq
answers: "You are 192.168.50.12, and here is a small program to start
with." That is **DHCP** (giving addresses) and **TFTP** (sending small
files). The first success was the blue boot menu, which proved this part
worked.

**2. A boot menu and bootloader (PXELINUX).**
That small program shows the menu and can load Linux. "Boot from local
disk" is the default, so a machine never wipes itself by accident.

**3. A web server with the Ubuntu installer (nginx).**
The node downloads the Linux kernel, then the whole 2.9 GB Ubuntu ISO
over the network. This is where the kernel panic happened: the node keeps
the ISO in its memory, and 4 GB was not enough. More RAM fixed it.

**4. An answer sheet for the installer (autoinstall).**
Normally the installer asks questions: language, username, disk, SSH.
All the answers are written in one file, so it installs with **nobody
pressing a key**. node01 installed itself and came up with
`node01 login:`.

**5. Internet for the nodes (nftables).**
pxenet has no internet of its own, so pxe-server became a **router** and
passes the nodes' traffic out. That is how the nodes download
node_exporter and updates.

**6. Fixing the disk.**
node01 used only 9.75 GB of its 25 GB disk. It was grown **while
running** with `lvextend`, and the answer sheet was fixed so future nodes
use the whole disk.

**7. One command to register a server (`add-node`).**
In a real data center you know a server's **MAC address** (its network
card's unique ID) before switching it on.
`add-node node02 <MAC> <IP>` sets everything up for that one machine: its
name, a fixed IP, and a personal boot file, so it skips the menu and
installs immediately. node02 proved it: right name, right IP, full disk,
all automatic.

**8. Automatic monitoring.**
`add-node` also writes the node into a list that **Prometheus** (from the
dc-monitoring lab) reads every 30 seconds. A new server appears in
monitoring by itself. This needed one more piece: a **route on Windows**,
so Prometheus could reach the private pxenet.

**9. GitHub.**
Configs, scripts, README, diagrams, screenshots and a troubleshooting
guide, with the password hash removed.

## The whole thing in one picture

```
You: add-node node02 <MAC> <IP>
        │
        ▼
Switch on empty node02
        │
        ├─ "Give me an IP"             → dnsmasq: "192.168.50.12"
        ├─ "Give me boot files"        → dnsmasq: bootloader + kernel
        ├─ "Give me Ubuntu + answers"  → nginx: ISO + autoinstall file
        ▼
Installs itself, reboots, comes online
        │
        ▼
Prometheus finds it automatically → shows UP
```

## Why it matters

This is what "taking a server **from unboxing to fully online**" means in
a data center job posting. Things worth being able to explain:

- **The boot chain:** firmware → PXE → DHCP → TFTP → bootloader → kernel
  → installer
- **DORA**, the four DHCP steps: Discover, Offer, Request, Ack
- **Real problems debugged:** the memory panic, the half-used disk, the
  config typo that took DHCP down, and reaching an isolated network
  through a jump host (see [troubleshooting.md](troubleshooting.md))

The debugging stories often count for more in an interview than the
working result, because they show how you think when something breaks.
