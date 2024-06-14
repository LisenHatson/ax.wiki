# My Artix Linux Installation Guide

*This is my own guide to setting up Artix Linux by my own preferences*
*(to guide myself)*


I'll be using:
- runit
- btrfs with root and home subvolume (optionally snapshot subvolumes for each subvolume)
- snapper
- grub (probably with grub-btrfs)

I'm not going to give you full guide from choosing the ISO, because you could just check the actual wiki.

## Assuming you already having internet connection and booted the ISO

### Checking for available block devices
```sh
lsblk
```
_sd*, vd*, nvme*_

### Edit the disk partition 
```sh 
fdisk /dev/sd*
```
> delete previous, create _sd*1_ for +300MiB and _sd*2_ for the rest of the size
> setting up swap partition if you're using SSD is not good for your SSD's health, use zramen instead

Format partitions
```sh 
mkfs.fat -F 32 /dev/sd*1 
mkfs.btrfs /dev/sd*2
```

### Creating btrfs subvolume (root and home) and mount partitions
> mount the btrfs partition
```sh
mount /dev/sd*2 /mnt
cd /mnt
```
> creating subvolumes 
```sh
btrfs su cr @root
btrfs su cr @home
```
>optional subvolumes
```sh
btrfs su cr @rootsnaps
btrfs su cr @homesnaps
```

> unmount the btrfs partition
```sh
cd
umount -R /mnt
```
> remount btrfs subvolumes with options
```sh
mount -o ssd,noatime,autodefrag,compress=lzo,subvol=@ /dev/sd*2 /mnt
mkdir -p /mnt/home
mount -o compress=zstd,ssd,discard=async,space_cache=v2,subvol=@home /dev/sd*2 /mnt/home
```
> mount the optional partitions by your way

> mount the efi boot partition
```sh
mkdir -p /mnt/boot
mount /dev/sd*1 /mnt/boot
```

### Installing the Base System
> you could exclude packages that you don't wanted
```sh
basestrap -i /mnt base base-devel runit elogind-runit linux linux-firmware linux-headers \
networkmanager-runit tlp-runit ufw-runit zramen-runit neovim terminus-font grub efibootmgr curl \
```
### Generating fstab ***IMPORTANT!!*** 

```sh
fstabgen -U /mnt >> /mnt/etc/fstab
```
> DO EDIT AND VERIFY IT!

### Setting Up the New System
chrooting into it  
```sh
artix-chroot /mnt
```
> you could use bash and put it after /mnt for better PS1

Setting the timezone
```sh
ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
```
> /Region/City could be something that is near you like _"America/New_York"_

Generate /etc/adjtime
```sh
hwclock --systohc
```

Localization
```sh
vim /etc/locale.gen
```
> select your preferred locale
```sh
locale-gen
```

### Setting Up the Grub
```sh
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=yourpreferredname
grub-mkconfig -o /boot/grub/grub.cfg
```

### Setting Up Root Password ***IMPORTANT!!***
```sh
passwd
```
> type your preferred password (make sure it is not simple)

### Network Configuration
```sh
vim /etc/hostname
```
> type your preferred hostname

```sh
vim /etc/hosts
```
> set it up like this:
```sh
 127.0.0.1        localhost
 ::1              localhost
 127.0.1.1        *yourpreferredhostname*.localdomain  *yourpreferredhostname*
```

Linking up the NetworkManager
```sh
ln -s /etc/runit/sv/NetworkManager /etc/runit/runsvdir/default
```

### Exit and reboot
```sh
exit
```
> get out from current chroot
```sh
umount -R /mnt
```
> unmount the installed system
```sh
reboot
```
or 
```sh
poweroff
```

## Post Installation

### Setting up snapper
```sh
snapper -c root create-config /
```

Snapshot for home (optional)
```sh
snapper -c home create-config /home
```

### Setting up UFW 
Add UFW to runit
```sh
ln -s /etc/runit/sv/ufw /run/runit/service
sv start ufw
```
Basic UFW rules
```sh
ufw limit 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw default deny incoming
ufw default allow outgoing
ufw enable
```

### Deploy ax
[ax](https://github.com/LisenHatson/ax)