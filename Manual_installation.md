# Manual Arch configuration

> [!NOTE]
> For reference:
> - [Arch wiki - Installation guide](https://wiki.archlinux.org/title/Installation_guide)
> - [Arch wiki - dm-crypt](https://wiki.archlinux.org/title/Dm-crypt)

## Check if time is correct

```bash
timedatectl set-ntp true
timedatectl status
date
```

## Partition the disk using gdisk - Option 1

- preferred method

```bash
lsblk
gdisk /dev/nvme0n1
n - ENTER - ENTER - +250M - ef00  # for EFI
n - ENTER - ENTER -  +16G - 8200  # for swap partition
n - ENTER - ENTER -  +20G - ENTER # for root partition
n - ENTER - ENTER - ENTER - ENTER # home partition
w # to write the changes
y # to confirm with the changes
lsblk
```

## Partition the disk using cgdisk - Option 2

```bash
lsblk
cgdisk /dev/nvme0n1
# delete any partitions you do not need
# select 'free space' and...
NEW - ENTER - 300MB - ef00 - efilinux - ENTER
NEW - ENTER - ENTER - 8300 - root - ENTER
WRITE - ENTER - yes
QUIT - ENTER
lsblk
```

## Partition the disk using fdisk - Option 3

> [!WARNING]
> This option follows one big encrypted partition

```bash
lsblk
fdisk /dev/nvme0n1
# delete any partitions you do not need
g # to create a new empty GPT partition table
n - 1 - 2048 - +1G - t - 1 # 1 for EFI boot partition
n - 2 - default - default - t - 44 # 44 for Linux LVM
p # to check the partition table
w # to write the partition table
lsblk
cryptsetup luksFormat /dev/nvme0n1p2 # start the encryption setup
YES # to overwrite data on the disk
# ENTER your passphrase
cryptsetup open /dev/nvme0n1p2 cryptlvm
# ENTER your passphrase
pvcreate /dev/mapper/cryptlvm
lsblk
vgcreate <username> /dev/mapper/cryptlvm
# note: can resize later
lvcreate -L 16G <username> -n swap # create swap
lvcreate -L 32G <username> -n root # create root
lvcreate -L 200G <username> -n home # create home
lvdisplay
```

> [!IMPORTANT]
> Command to remember:
> - `lvresize /dev/<username>/home -L 1000G` command will resize the volume
> - `resize2fs /dev/<username>/home` command will resize the filesystem to max
> - `lvremove /dev/<username>/<name>` command will remove the volume

#### Format the partitions - Options 1 and 2

```bash
mkfs.vfat /dev/nvme0n1p1 - ENTER
# OR
mkfs.fat -F32 /dev/nvme0n1p1 - ENTER

mkswap /dev/nvme0n1p2 - ENTER
swapon /dev/nvme0n1p2 - ENTER

mkfs.ext4 /dev/nvme0n1p3 - ENTER
mkfs.ext4 /dev/nvme0n1p4 - ENTER
lsblk
```

#### Format the partitions - Option 3

```bash
mkfs.ext4 /dev/<username>/root - ENTER
mkfs.ext4 /dev/<username>/home - ENTER
mkswap /dev/<username>/swap - ENTER
lsblk
mkfs.fat -F32 /dev/nvme0n1p1 - ENTER
```

#### Mount the partitions - Options 1 and 2

```bash
mount /dev/nvme0n1p3 /mnt # installation directory
mkdir -p /mnt/boot/efi
mkdir /mnt/home
mount /dev/nvme0n1p1 /mnt/boot/efi
mount /dev/nvme0n1p4 /mnt/home
lsblk
```

#### Mount the partitions - Option 3

```bash
mount --mkdir /dev/nvme0n1p1 /mnt/boot
mount /dev/<username>/root /mnt
mount --mkdir /dev/<username>/home /mnt/home
swapon /dev/<username>/swap # activate the swap partition
lsblk
```

## Install the absolute basic packages

```bash
pacstrap -K /mnt base linux linux-firmware git neovim amd-ucode
```

## Generate the FSTAB file with

```bash
genfstab -U /mnt >> /mnt/etc/fstab
cat /mnt/etc/fstab
```

## Then chroot into /mnt

```bash
arch-chroot /mnt /bin/bash
```

## Fix the time

```bash
ln -sf /usr/share/zoneinfo/Region/City /etc/locattime
hwclock --systohc
```

## Localization

```bash
locale-gen
```

> [!IMPORTANT]
> i need to generate the public ssh key first for github

## Download help installation repo into your HOME directory:

```bash
cd ~
git clone git@github.com:jokyv/dotfiles.git
cd dotfiles/.install
./system_bootstrap.sh
```

## Final steps

```bash
exit
umount -a
umount -R /mnt
reboot
```

## If no internet after rebooting

- follow this [link](https://wiki.archlinux.org/index.php/NetworkManager)
