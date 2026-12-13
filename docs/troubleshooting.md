# Troubleshooting

Problems hit while building this lab, in the order they happened.

## 1. dnsmasq fails to start right after installation

**Symptom:** `apt install dnsmasq` ends with "Failed to start dnsmasq.service".

**Cause:** dnsmasq starts a DNS server on port 53 by default. Ubuntu's
`systemd-resolved` already listens there.

**Fix:** This lab only needs DHCP and TFTP, so DNS is turned off with
`port=0` in `dnsmasq/pxe.conf`. Nodes get public DNS servers through DHCP
option 6 instead.

## 2. Red "Link lo is loopback device" line in the dnsmasq log

**Symptom:** `Failed to set DNS configuration: Link lo is loopback device`
every time dnsmasq starts.

**Cause:** A helper script tries to register dnsmasq as the system's DNS
server. With DNS turned off there is nothing to register.

**Fix:** Harmless. To silence it:
`echo 'DNSMASQ_EXCEPT="lo"' | sudo tee -a /etc/default/dnsmasq`

## 3. Kernel panic: "System is deadlocked on memory"

**Symptom:** The node loads the kernel over TFTP, starts Linux, then stops
with `Kernel panic - not syncing: System is deadlocked on memory`.

**Cause:** With `url=` on the kernel command line, the live installer
downloads the whole ISO (2.9 GB) into RAM, because a blank node has no
disk to keep it on. The installer itself also needs memory, and 4 GB was
not enough.

**Fix:** Node RAM raised to 6 GB. Rule of thumb: RAM must be well above
the ISO size.

**Proof that the network part worked:** a panic inside the Linux kernel
means DHCP, TFTP and the bootloader had already done their jobs.

## 4. Root filesystem is 9.75 GB on a 25 GB disk

**Symptom:** `df -h /` on node01 showed 9.75 GB.

**Cause:** Ubuntu's default LVM layout gives the root volume only part of
the disk and leaves the rest of the volume group unallocated.

**Fix on the running node, no reboot:**

```
sudo vgs                                                  # VFree shows the unused space
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv    # -r grows the filesystem too
df -h /
```

**Fix for future nodes:** `sizing-policy: all` under `storage: layout:` in
the autoinstall template. node02 came out with 22.47 GB.

## 5. dnsmasq won't start after registering a host by hand

**Symptom:** `systemctl restart dnsmasq` fails with "control process
exited with error code". Every node loses DHCP.

**Cause:** A placeholder was left in the config:
`dhcp-host=MAC-HERE,node01,192.168.50.11`. dnsmasq rejects the invalid
MAC and refuses to start at all.

**Fix:** Correct the line, and always validate before restarting:

```
sudo dnsmasq --test && sudo systemctl restart dnsmasq
```

**Related trap:** a MAC copied from an example (`00:0c:29:ab:cd:ef`) passes
the syntax check because it looks valid, but matches no machine. The real
MAC is in VMware under Settings, Network Adapter, Advanced.

## 6. A node doesn't get its newly reserved IP

**Symptom:** After adding `dhcp-host` for node01, the leases file still
didn't list it.

**Cause:** A client only asks for an address when it boots or renews its
lease. node01 was powered off, and its old lease (12 hours) had expired.

**Fix:** Boot or reboot the node, then check:

```
cat /var/lib/misc/dnsmasq.leases
sudo journalctl -u dnsmasq -f     # watch DHCPDISCOVER/OFFER/REQUEST/ACK live
```

## 7. Can't reach the nodes from Windows

**Symptom:** `ssh ayzbtr@192.168.50.12` fails from PowerShell.

**Cause:** pxenet is an isolated LAN segment. Only pxe-server is on it,
so Windows has no path there.

**Fix, option 1:** use pxe-server as a jump host (bastion):

```
ssh -J ayzbtr@192.168.79.10 ayzbtr@192.168.50.12
```

**Fix, option 2:** add a route on Windows (administrator PowerShell), so
Windows and Docker can reach the nodes directly. Prometheus needs this:

```
route -p add 192.168.50.0 mask 255.255.255.0 192.168.79.10
```

## 8. pxe-server's address changed on its own

**Symptom:** pxe-server was `192.168.79.130` during installation and
`192.168.79.131` afterwards. Everything that points at it (the Windows
route, the Prometheus URL, SSH commands) breaks when that happens.

**Cause:** ens33 got its address from VMware's DHCP server, which can hand
out a different one at any time. It also hands out addresses from `.128`
upwards, so another VM could be given the same one.

**Fix:** A fixed address outside VMware's DHCP pool, set with netplan
(`netplan/00-installer-config.yaml`): `192.168.79.10`, gateway and DNS
`192.168.79.2`. Applied from the VM console with:

```
sudo netplan generate    # no output means the file is valid
sudo netplan try         # rolls back after 120 s unless you press Enter
```

`netplan try` is the safe way to change a server's network: a mistake
can't lock you out, because it undoes itself. It is run from the console,
not over SSH, because the SSH session dies the moment the address changes.

After the change, the Windows route and the Prometheus URL were updated
to `.10`.

## Useful commands

| Command | Where | Shows |
|---|---|---|
| `sudo journalctl -u dnsmasq -f` | pxe-server | Live DHCP and TFTP activity |
| `cat /var/lib/misc/dnsmasq.leases` | pxe-server | Which MAC has which IP |
| `sudo dnsmasq --test` | pxe-server | Config syntax check |
| `curl -I http://192.168.50.1/iso/ubuntu-server.iso` | pxe-server | nginx serves the ISO |
| `curl -s http://<node>:9100/metrics \| grep node_uname_info` | pxe-server | node_exporter answers |
| `ip -br a` | any | Interfaces and addresses |
