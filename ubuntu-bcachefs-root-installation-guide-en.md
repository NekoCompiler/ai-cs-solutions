[中文](./ubuntu-bcachefs-root-installation-guide.md) | English

This is a very hardcore requirement. Since Ubuntu's official installers (Ubiquity or Subiquity) do not currently support installing the root directory directly onto `bcachefs`, and you need to handle kernel modules (DKMS), **you must perform a manual installation via the command line (similar to an Arch Linux installation, i.e., Debootstrap).**

Given the information in your screenshot indicating that `bcachefs` requires installation via DKMS and is no longer included in the mainline kernel (in this specific context), we must ensure that the corresponding software sources are configured in both the Live environment and the final system.

Here is the detailed operational plan:

### Preparation

1. **Download Image**: It is recommended to download the **Ubuntu 24.04 LTS (Noble)** ISO, as newer versions have better support for newer hardware and toolchains.
2. **Create Boot Media**: Use Rufus or Ventoy to create the bootable USB.
3. **Network Connection**: After entering the Live environment, you must ensure a stable network connection (Ethernet or WiFi), as the entire process requires downloading system files from the network.

---

### Phase 1: Configure bcachefs tools in the Live Environment

Boot into the Ubuntu Live USB ("Try Ubuntu") and open a terminal (`Ctrl+Alt+T`).

Because the Live system kernel likely does not support bcachefs by default or lacks the tools, we need to install the tools in this temporary Live environment first to format the disks.

```bash
# 1. Switch to root privileges
sudo -i

# 2. Install necessary dependencies (Add bcachefs official repo based on your screenshot)
# Note: This is to obtain the mkfs.bcachefs tool in the Live environment
apt update
apt install -y software-properties-common curl

# Add bcachefs official repo (per apt.bcachefs.org in screenshot)
curl -fsSL https://apt.bcachefs.org/KEY.gpg | gpg --dearmor -o /etc/apt/trusted.gpg.d/bcachefs.gpg
echo "deb [arch=amd64] https://apt.bcachefs.org/ noble main" > /etc/apt/sources.list.d/bcachefs.list

# Update and install tools
apt update
apt install -y bcachefs-tools
# Note: In the Live environment, installing the DKMS module might not be strictly necessary just to format, but if mounting fails, you may need to install bcachefs-dkms.

```

---

### Phase 2: Disk Partitioning

Assuming your target disk is `/dev/nvme0n1` (if it's a SATA drive, it might be `/dev/sda`; confirm with `lsblk`).

**WARNING: The following operations will wipe all data on the disk!**

```bash
# Set variable, please modify DISK according to your actual situation
export DISK="/dev/nvme0n1"

# Use gdisk or parted for partitioning (using sgdisk here for speed)
# 1. Clear partition table
sgdisk -Z $DISK

# 2. Create 100MiB EFI partition (Hex Code EF00)
sgdisk -n 1:0:+100M -t 1:EF00 -c 1:"EFI System Partition" $DISK

# 3. Create 1GiB EXT4 /boot partition (Hex Code 8300)
sgdisk -n 2:0:+1G -t 2:8300 -c 2:"Linux Boot" $DISK

# 4. Create remaining space as bcachefs partition (Hex Code 8300 Linux Filesystem)
sgdisk -n 3:0:0 -t 3:8300 -c 3:"Linux Root" $DISK

# Refresh partition table
partprobe $DISK

```

---

### Phase 3: Formatting and Mounting

This step implements your file system requirements.

```bash
# 1. Format EFI partition (fat32)
mkfs.vfat -F32 ${DISK}p1

# 2. Format /boot partition (ext4)
mkfs.ext4 ${DISK}p2

# 3. Format / partition (bcachefs)
# --compression=zstd is the recommended option to enable compression
bcachefs format --label=ubuntu_root --compression=zstd ${DISK}p3

# --- Mount partitions in preparation for installation ---

# Mount root directory
mount -t bcachefs ${DISK}p3 /mnt

# Create mount points
mkdir -p /mnt/boot
mkdir -p /mnt/boot/efi

# Mount /boot
mount ${DISK}p2 /mnt/boot

# Mount /boot/efi
mount ${DISK}p1 /mnt/boot/efi

```

---

### Phase 4: Install Base System (Debootstrap)

We need to manually pull the Ubuntu base file system.

```bash
# Install debootstrap
apt install -y debootstrap

# Start installing Ubuntu 24.04 (noble) to /mnt
# If you want 22.04, change 'noble' to 'jammy'
debootstrap --arch=amd64 noble /mnt http://archive.ubuntu.com/ubuntu/

```

---

### Phase 5: Configure New System (Chroot)

Now that the base files are downloaded, we need to enter the new system for configuration. This is the most critical step, especially for the kernel and DKMS installation.

```bash
# 1. Mount necessary system directories
mount --bind /dev /mnt/dev
mount --bind /dev/pts /mnt/dev/pts
mount --bind /proc /mnt/proc
mount --bind /sys /mnt/sys
mount --bind /run /mnt/run

# 2. Copy DNS config to ensure internet access after chroot
cp /etc/resolv.conf /mnt/etc/

# 3. Copy the bcachefs repo config from Live env to the new system (Very Important!)
cp /etc/apt/trusted.gpg.d/bcachefs.gpg /mnt/etc/apt/trusted.gpg.d/
cp /etc/apt/sources.list.d/bcachefs.list /mnt/etc/apt/sources.list.d/

# 4. Enter the new system environment
chroot /mnt /bin/bash

```

**(The following commands are executed inside the chroot environment `(root) /#`)**

```bash
# --- System Basic Configuration ---

# Set hostname
echo "ubuntu-bcachefs" > /etc/hostname

# Configure apt sources (Debootstrap only configured main, we need restricted universe multiverse)
cat <<EOF > /etc/apt/sources.list
deb http://archive.ubuntu.com/ubuntu/ noble main restricted universe multiverse
deb http://archive.ubuntu.com/ubuntu/ noble-updates main restricted universe multiverse
deb http://archive.ubuntu.com/ubuntu/ noble-backports main restricted universe multiverse
deb http://security.ubuntu.com/ubuntu/ noble-security main restricted universe multiverse
EOF

# Update sources
apt update

# Install locales
apt install -y locales
locale-gen en_US.UTF-8
update-locale LANG=en_US.UTF-8

# --- Install Kernel, DKMS, and bcachefs ---

# 1. Install build essentials (required for compiling DKMS)
apt install -y build-essential dkms git

# 2. Install bcachefs-tools and kernel
# Key point: Since bcachefs is provided by DKMS, you must ensure kernel headers match the kernel version
apt install -y linux-image-generic linux-headers-generic bcachefs-tools

# *Critical Checkpoint*:
# Observe the terminal output to ensure the 'dkms build' process executes successfully.
# You should see a message similar to "Building module bcachefs..."

# --- Configure fstab ---

# This step must be configured manually and correctly, otherwise the system will not boot.
# Use blkid to get UUIDs
# It is recommended to open a new terminal window to run blkid, or copy manually.

# Simple method to get UUIDs (Assuming nvme0n1p3 is root, p2 is boot, p1 is efi)
ROOT_UUID=$(blkid -s UUID -o value ${DISK}p3)
BOOT_UUID=$(blkid -s UUID -o value ${DISK}p2)
EFI_UUID=$(blkid -s UUID -o value ${DISK}p1)

cat <<EOF > /etc/fstab
# /etc/fstab: static file system information.
# <file system> <mount point>   <type>  <options>       <dump>  <pass>

# Root partition (bcachefs)
UUID=$ROOT_UUID  /               bcachefs defaults,noatime,compression=zstd 0 0

# Boot partition (ext4)
UUID=$BOOT_UUID  /boot           ext4    defaults        0 2

# EFI partition (vfat)
UUID=$EFI_UUID   /boot/efi       vfat    umask=0077      0 1
EOF

# --- Install Grub ---

apt install -y grub-efi-amd64 signed-grub-efi-amd64 shim-signed

# Even though /boot is ext4, Grub needs to know how to load the kernel.
# Update initramfs to ensure the bcachefs module is included (although dkms install usually does this, doing it again hurts nothing)
update-initramfs -u -k all

# Install grub to disk
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=UBUNTU --recheck

# Generate grub configuration
update-grub

# --- Install Ubuntu Desktop ---

# Install standard desktop environment (this will take some time)
apt install -y ubuntu-desktop

# --- Create User ---

# Replace 'yourusername' with your desired username
adduser yourusername
# Add user to sudo group
usermod -aG sudo yourusername

```

---

### Phase 6: Cleanup and Reboot

1. Clean up the environment:

```bash
# Exit chroot
exit

```

2. Unmount partitions:

```bash
umount -R /mnt

```

3. Reboot:

```bash
reboot

```

### Explanation of Core Logic (Why this works):

1. **Regarding Kernel Removal of bcachefs**: As shown in your screenshot, since the mainline kernel lacks or has removed bcachefs support, we must rely on external modules. By adding the `https://apt.bcachefs.org/` source and installing `bcachefs-tools` (which typically includes the DKMS source), the system will automatically compile the `bcachefs.ko` module when the kernel is installed.
2. **Independent `/boot` (ext4)**: This is the smartest part of this plan.
* Grub does not always perfectly support the advanced features or latest versions of bcachefs.
* By setting `/boot` as ext4, Grub can easily read the kernel (`vmlinuz`) and initial RAM disk (`initrd.img`).
* Grub loads Kernel and initrd -> initrd loads the DKMS-compiled bcachefs module -> mounts bcachefs root partition -> system boots.
* This completely bypasses the "Grub doesn't recognize bcachefs" issue that causes boot failures.



### Troubleshooting Plan

* **If you reboot into Grub Rescue**: This means Grub wasn't installed correctly. Boot from the Live USB again, mount all partitions, bind dev/proc/sys, chroot in, and reinstall grub.
* **If stuck at initramfs (cannot mount root)**: This means `initrd` does not contain the `bcachefs` module. You need to check `/etc/initramfs-tools/modules` inside the chroot environment, add a line `bcachefs`, and then run `update-initramfs -u -k all`.
