# HomeLabOS — Installation Guide

HomeLabOS is a small appliance image (Buildroot, Linux 6.1 LTS, systemd) with the whole stack preinstalled.
Import or flash the disk, boot it, open your browser.

## 1. Supported platforms

| Platform | Status | Image |
|---|---|---|
| Proxmox VE | Supported | `.qcow2` |
| KVM: libvirt, virt-manager, plain QEMU | Supported | `.qcow2` |
| VirtualBox | Not tested | `.img` converted to VDI |
| x86_64 PC / mini PC | Not validated on real hardware | `.img` |
| Raspberry Pi and other ARM boards | **Not supported** (see [section 7](#7-raspberry-pi-and-arm-boards)) | none |

**Requirements:** x86_64, **UEFI** firmware, **Secure Boot disabled**, wired network with DHCP.
Recommended: 2 vCPU, 2 GB RAM. Internet access is needed on first start (Python integrations).

## 2. Download and verify

From the latest GitHub release, get the image you need and `SHA256SUMS`:

| File | Use |
|---|---|
| `homelab-os-<v>.qcow2` | Virtual machines |
| `homelab-os-<v>.img.xz` | Physical disks, USB sticks, VirtualBox |

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

## 3. Install

### 3.1 Proxmox VE

Copy the `.qcow2` to the Proxmox host, then run (adjust the VM ID `200`, the storage `local-lvm` and the bridge `vmbr0`):

```bash
qm create 200 --name homelab --memory 2048 --cores 2 --bios ovmf --machine q35 \
  --efidisk0 local-lvm:1,efitype=4m,pre-enrolled-keys=0 \
  --net0 virtio,bridge=vmbr0 --serial0 socket --agent enabled=1
qm importdisk 200 homelab-os-<v>.qcow2 local-lvm
qm set 200 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-200-disk-1 --boot order=scsi0
qm resize 200 scsi0 +8G      # optional, the root filesystem grows at boot
qm start 200
```

`pre-enrolled-keys=0` disables Secure Boot (GRUB is not signed). Check the disk name printed by `importdisk`
and use it in `qm set` if it differs.

The image ships the QEMU guest agent: the IP address appears in the VM **Summary** tab, or with
`qm guest cmd 200 network-get-interfaces`.

For Zigbee, Z-Wave or Bluetooth USB sticks, add a USB passthrough device to the VM.

### 3.2 libvirt / virt-manager

```bash
sudo cp homelab-os-<v>.qcow2 /var/lib/libvirt/images/homelab-os.qcow2
sudo qemu-img resize /var/lib/libvirt/images/homelab-os.qcow2 +8G    # optional

sudo virt-install --name homelab --memory 2048 --vcpus 2 --import --osinfo linux2022 \
  --disk path=/var/lib/libvirt/images/homelab-os.qcow2,bus=virtio \
  --boot firmware=efi,firmware.feature0.name=secure-boot,firmware.feature0.enabled=no \
  --network bridge=br0 --noautoconsole

virsh console homelab        # shows the access token; exit with Ctrl+]
```

`br0` is a host bridge, so the VM is reachable from your LAN. Without one, use `--network network=default`
(the VM is then reachable from the host only).

In **virt-manager**: *Import existing disk image* → tick *Customize configuration before install* →
Firmware **UEFI** without Secure Boot.

### 3.3 Plain QEMU (quick test)

```bash
cp /usr/share/OVMF/OVMF_VARS_4M.fd ovmf-vars.fd
qemu-system-x86_64 -machine q35,accel=kvm -cpu host -m 2048 -smp 2 \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd \
  -drive if=pflash,format=raw,file=ovmf-vars.fd \
  -drive file=homelab-os-<v>.qcow2,if=virtio \
  -nic user,hostfwd=tcp::8080-:8080 -nographic
```

Open `http://localhost:8080`. OVMF paths vary between distributions. Exit QEMU with `Ctrl+A` then `X`.

### 3.4 VirtualBox (not tested)

```bash
xz -dk homelab-os-<v>.img.xz
VBoxManage convertfromraw homelab-os-<v>.img homelab-os.vdi --format VDI
```

Create a Linux 64-bit VM with this disk, **Enable EFI** and a **bridged** network adapter.

### 3.5 Physical machine

> **Warning:** this erases the whole target disk. Check the device name with `lsblk` first.

```bash
xz -dc homelab-os-<v>.img.xz | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress
```

Boot from that disk in UEFI mode with Secure Boot disabled. The image includes no firmware blobs:
**Wi-Fi is not available**, and some network or storage chips may not work.

## 4. First boot

1. The console shows the **IP address** and an **access token** before the `homelab login:` prompt.
2. Open `http://homelab.local:8080` (or `http://<IP>:8080`).
3. Enter the token, then create your account.
4. Change the system password on the console: log in as `root` / `homelab`, then run `passwd`.

SSH accepts `root` **with a key only**. To enable it, add your public key to `/root/.ssh/authorized_keys`.

The web UI uses plain HTTP: keep it on your LAN, or put it behind a TLS reverse proxy. Never expose it directly to the Internet.

## 5. Data, backup and upgrade

| Path | Content |
|---|---|
| `/var/lib/homelab` | Data and user accounts |
| `/etc/homelab` | Configuration and token |

To add space, enlarge the virtual disk and reboot.

There is **no in-place upgrade**. Back up, deploy the new image, restore.

**Back up** (on the current VM):

```bash
systemctl stop homelab-ui homelab-supervisor homelab-core
tar -czf /tmp/homelab-backup.tgz /var/lib/homelab /etc/homelab
```

Copy it to your computer: `scp root@<IP>:/tmp/homelab-backup.tgz .`

**Restore** (on the new VM, after copying the archive to `/tmp`):

```bash
systemctl stop homelab-ui homelab-supervisor homelab-core
tar -xzf /tmp/homelab-backup.tgz -C /
systemctl start homelab-core homelab-supervisor homelab-ui
```

Keep the old VM (or a snapshot) until the new one is validated.

## 6. Troubleshooting

| Symptom | Fix |
|---|---|
| Black screen or UEFI shell | Use UEFI firmware and disable Secure Boot |
| No token on screen | Check the VM display and the serial console (`qm terminal 200`, `virsh console homelab`), or read `/etc/homelab/homelab.env` |
| `homelab.local` not found | Use the IP (`ip -4 a`); your network may block mDNS |
| Only admin account lost | `rm /var/lib/homelab/users.json && systemctl restart homelab-ui`, then sign in with the token. This removes **all** accounts |
| "No guest agent configured" (Proxmox) | `qm set 200 --agent enabled=1`, then shut down and start the VM |
| Python integration fails on `pip` | Check Internet access, then `journalctl -u homelab-core` |
| "Name or service not known" | `resolvectl status`, then `resolvectl query pypi.org`; check the DNS given by your DHCP server |
| Disk not expanded | `journalctl -u homelab-growfs` |

## 7. Raspberry Pi and ARM boards

The published images are **x86_64 only**, so they **do not boot** on a Raspberry Pi or any other ARM board.
There is no ARM build yet. Use an x86_64 mini PC or a virtual machine.

## 8. Build the image yourself

Debian or Ubuntu, about 30 GB of free disk space and 1 hour or more:

```bash
sudo apt-get install build-essential git curl wget cpio unzip rsync bc file python3 libncurses-dev libssl-dev \
  libelf-dev flex bison xz-utils qemu-system-x86 qemu-utils ovmf e2fsprogs dosfstools mtools

# dist/ must contain the three binaries, homelab-web-<v>.tar.gz and integrations-py-<v>.tar.gz
FORCE_UNSAFE_CONFIGURE=1 os/scripts/build-os.sh <v> 6.1     # -> build/os/homelab-os.{img,qcow2}
os/scripts/smoke-qemu.sh build/os/homelab-os.qcow2          # boot test
```

Optional variables: `BR_VERSION` (default 2024.02.9), `KERNEL_FULL` (default 6.1.115), `BR2_DL_DIR`, `JOBS`.