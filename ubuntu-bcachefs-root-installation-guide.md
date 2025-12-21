中文 | [English](./ubuntu-bcachefs-root-installation-guide-en.md)

这是一个非常硬核（Hardcore）的需求。由于 Ubuntu 的官方安装程序（Ubiquity 或 Subiquity）目前不支持将根目录直接安装在 `bcachefs` 上，且你需要处理内核模块（DKMS）的问题，**你需要通过命令行手动进行安装（类似 Arch Linux 的安装方式，即 Debootstrap）**。

鉴于截图中的信息提示 `bcachefs` 需要通过 DKMS 安装，且不再包含在内核主线中（在该特定语境下），我们需要确保在 Live 环境和最终系统中都配置好对应的软件源。

以下是详细的操作方案：

### 准备工作

1. **下载镜像**：建议下载 **Ubuntu 24.04 LTS (Noble)** 的 ISO，因为新版对较新的硬件和工具链支持更好。
2. **制作启动盘**：使用 Rufus 或 Ventoy 制作。
3. **网络连接**：进入 Live 环境后，必须确保有稳定的网络连接（有线或 WiFi），因为整个过程需要从网络下载系统文件。

---

### 第一阶段：在 Live 环境中配置 bcachefs 工具

启动进入 Ubuntu Live USB ("Try Ubuntu")，打开终端 (`Ctrl+Alt+T`)。

因为 Live 系统内核默认可能不支持 bcachefs 或没有工具，我们需要先在这个临时的 Live 环境里安装工具，以便能格式化磁盘。

```bash
# 1. 切换到 root 权限
sudo -i

# 2. 安装必要的依赖 (根据截图中的提示，添加 bcachefs 的官方源)
# 注意：这是为了在 Live 环境中获得 mkfs.bcachefs 工具
apt update
apt install -y software-properties-common curl

# 添加 bcachefs 官方源 (根据截图中的 apt.bcachefs.org)
curl -fsSL https://apt.bcachefs.org/KEY.gpg | gpg --dearmor -o /etc/apt/trusted.gpg.d/bcachefs.gpg
echo "deb [arch=amd64] https://apt.bcachefs.org/ noble main" > /etc/apt/sources.list.d/bcachefs.list

# 更新并安装工具
apt update
apt install -y bcachefs-tools
# 注意：在 Live 环境可能不需要安装 DKMS 模块，只要能格式化即可，但为了保险起见，如果报错 mount 不了，可能需要安装 bcachefs-dkms

```

---

### 第二阶段：磁盘分区

假设你的目标磁盘是 `/dev/nvme0n1`（如果是 SATA 盘可能是 `/dev/sda`，请通过 `lsblk` 确认）。

**警告：以下操作会清空磁盘数据！**

```bash
# 设置变量，请根据实际情况修改 DISK
export DISK="/dev/nvme0n1"

# 使用 gdisk 或 parted 分区 (这里使用 sgdisk 快速操作)
# 1. 清空分区表
sgdisk -Z $DISK

# 2. 创建 100MiB EFI 分区 (Hex Code EF00)
sgdisk -n 1:0:+100M -t 1:EF00 -c 1:"EFI System Partition" $DISK

# 3. 创建 1GiB EXT4 /boot 分区 (Hex Code 8300)
sgdisk -n 2:0:+1G -t 2:8300 -c 2:"Linux Boot" $DISK

# 4. 创建剩余空间为 bcachefs 分区 (Hex Code 8300 Linux Filesystem)
sgdisk -n 3:0:0 -t 3:8300 -c 3:"Linux Root" $DISK

# 刷新分区表
partprobe $DISK

```

---

### 第三阶段：格式化与挂载

这一步落实你的文件系统需求。

```bash
# 1. 格式化 EFI 分区 (fat32)
mkfs.vfat -F32 ${DISK}p1

# 2. 格式化 /boot 分区 (ext4)
mkfs.ext4 ${DISK}p2

# 3. 格式化 / 分区 (bcachefs)
# --compression=zstd 是推荐选项，开启压缩
bcachefs format --label=ubuntu_root --compression=zstd ${DISK}p3

# --- 挂载分区准备安装 ---

# 挂载根目录
mount -t bcachefs ${DISK}p3 /mnt

# 创建挂载点
mkdir -p /mnt/boot
mkdir -p /mnt/boot/efi

# 挂载 /boot
mount ${DISK}p2 /mnt/boot

# 挂载 /boot/efi
mount ${DISK}p1 /mnt/boot/efi

```

---

### 第四阶段：安装基础系统 (Debootstrap)

我们需要手动拉取 Ubuntu 的基础文件系统。

```bash
# 安装 debootstrap
apt install -y debootstrap

# 开始安装 Ubuntu 24.04 (noble) 到 /mnt
# 如果你想装 22.04 请把 noble 改为 jammy
debootstrap --arch=amd64 noble /mnt http://archive.ubuntu.com/ubuntu/

```

---

### 第五阶段：配置新系统 (Chroot)

现在基础文件已经下载好了，我们需要进入新系统进行配置，这是最关键的一步，特别是内核和 DKMS 的安装。

```bash
# 1. 挂载必要的系统目录
mount --bind /dev /mnt/dev
mount --bind /dev/pts /mnt/dev/pts
mount --bind /proc /mnt/proc
mount --bind /sys /mnt/sys
mount --bind /run /mnt/run

# 2. 复制 DNS 配置，确保 chroot 后能上网
cp /etc/resolv.conf /mnt/etc/

# 3. 复制 Live 环境的 bcachefs 源配置进去 (非常重要！)
cp /etc/apt/trusted.gpg.d/bcachefs.gpg /mnt/etc/apt/trusted.gpg.d/
cp /etc/apt/sources.list.d/bcachefs.list /mnt/etc/apt/sources.list.d/

# 4. 进入新系统环境
chroot /mnt /bin/bash

```

**(以下命令都在 chroot 环境 `(root) /#` 下执行)**

```bash
# --- 系统基础配置 ---

# 设置主机名
echo "ubuntu-bcachefs" > /etc/hostname

# 配置 apt 源 (Debootstrap 只配置了 main，我们需要 restricted universe multiverse)
cat <<EOF > /etc/apt/sources.list
deb http://archive.ubuntu.com/ubuntu/ noble main restricted universe multiverse
deb http://archive.ubuntu.com/ubuntu/ noble-updates main restricted universe multiverse
deb http://archive.ubuntu.com/ubuntu/ noble-backports main restricted universe multiverse
deb http://security.ubuntu.com/ubuntu/ noble-security main restricted universe multiverse
EOF

# 更新源
apt update

# 安装 locales
apt install -y locales
locale-gen en_US.UTF-8
update-locale LANG=en_US.UTF-8

# --- 安装内核、DKMS 和 bcachefs ---

# 1. 安装基础构建工具 (编译 DKMS 需要)
apt install -y build-essential dkms git

# 2. 安装 bcachefs-tools 和内核
# 这里的关键是：因为 bcachefs 是 DKMS 提供的，你需要确保内核头文件 (headers) 和内核版本匹配
apt install -y linux-image-generic linux-headers-generic bcachefs-tools

# *关键检查点*：
# 观察终端输出，确保 dkms build 过程成功执行。
# 你应该会看到类似 "Building module bcachefs..." 的信息。

# --- 配置 fstab ---

# 这一步必须手动正确配置，否则无法启动
# 使用 blkid 获取 UUID
# 建议新开一个终端窗口运行 blkid 查看，或者手动复制

# 获取 UUID 的简单方法（假设 nvme0n1p3 是根目录，p2 是 boot，p1 是 efi）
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

# --- 安装 Grub ---

apt install -y grub-efi-amd64 signed-grub-efi-amd64 shim-signed

# 即使 /boot 是 ext4，Grub 也需要知道如何加载内核。
# 更新 initramfs 以确保包含 bcachefs 模块 (虽然 dkms 安装时通常会自动做，但再做一次无妨)
update-initramfs -u -k all

# 安装 grub 到磁盘
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=UBUNTU --recheck

# 生成 grub 配置文件
update-grub

# --- 安装 Ubuntu Desktop ---

# 安装标准桌面环境 (这会花点时间)
apt install -y ubuntu-desktop

# --- 创建用户 ---

# 替换 'yourusername' 为你的用户名
adduser yourusername
# 将用户添加到 sudo 组
usermod -aG sudo yourusername

```

---

### 第六阶段：收尾与重启

1. 清理环境：
```bash
# 退出 chroot
exit

```


2. 卸载分区：
```bash
umount -R /mnt

```


3. 重启：
```bash
reboot

```



### 方案核心逻辑解释 (Why this works):

1. **关于内核移除 bcachefs**：正如你提供的截图，既然主线内核没有或被移除，我们必须依赖外部模块。通过在系统中添加 `https://apt.bcachefs.org/` 源并安装 `bcachefs-tools` (通常包含 DKMS 源码)，系统会在安装内核时自动编译 `bcachefs.ko` 模块。
2. **独立的 `/boot` (ext4)**：这是本方案最聪明的点。
* Grub 并不总是完美支持 bcachefs 的高级特性或最新版本。
* 通过将 `/boot` 设为 ext4，Grub 可以轻松读取内核 (`vmlinuz`) 和初始内存盘 (`initrd.img`)。
* Grub 加载内核和 initrd -> initrd 加载 DKMS 编译进去的 bcachefs 模块 -> 挂载 bcachefs 根分区 -> 启动系统。
* 这完全规避了 "Grub 不认识 bcachefs" 导致无法引导的问题。



### 故障排除预案

* **如果重启后进入 Grub Rescue**：说明 Grub 没装好，重新用 Live USB 启动，mount 所有分区，bind dev/proc/sys，chroot 进去重装 grub。
* **如果启动时卡在 initramfs (无法挂载 root)**：说明 `initrd` 里面没有包含 `bcachefs` 模块。需要在 chroot 环境下检查 `/etc/initramfs-tools/modules`，添加一行 `bcachefs`，然后运行 `update-initramfs -u -k all`。
