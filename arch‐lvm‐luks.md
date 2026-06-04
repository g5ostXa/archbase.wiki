## Preparation
Set temporary root password:
```bash
# passwd
```
Configure mirrors using reflector:
```bash
# reflector --country Canada --protocol https --latest 20 --age 6 --sort rate --save /etc/pacman.d/mirrorlist
```
Refresh/sync repositories:
```bash
# pacman -Sy
```
Enable network time protocol and set timezone:
```bash
# timedatectl set-ntp true && timedatectl set-timezone America/Toronto
```

<br>

## Partitions
> [!CAUTION]
> - The following sections will **delete** all data on your computer.
> - This example assumes `nvme0n1` is the disk name, but you can verify yours by typing `lsblk`.

Wipe the disk properly to later use with Luks encryption:
```bash
# dd if=/dev/zero of=/dev/nvme0n1 status=progress
```
```ruby
# sync
```
Now, let's create the EFI and LVM partitions:
```bash
# gdisk /dev/nvme0n1
```
- `o` (Delete all partitions and create new protective mbr)
- `n` (for new)
- `accept defaults` (1)
- `accept defaults` (first sector)
- `+1G` (last sector)
- `ef00` (EFI code)
- `n` (for new)
- `accept` defaults (all)
- `8e00` (LVM code)
- `w` (for write)
- `y` (for comfirmation)

Expected layout:

| Mount points | Parition | Partition type | Suggested size |
|:-------------|:--------:|:---------------|:---------------|
| /mnt/boot        | /dev/nvme0n1p1| EFI (ef00)     | 1G           |           
| /mnt            | /dev/nvme0n1p2| Linux LVM (8e00)| Remainder of the device |

<br>

## Formatting
Set up full disk encryption:

```bash
# cryptsetup luksFormat /dev/nvme0n1p2
```
Open the newly created encryted disk:
```bash
# cryptsetup open /dev/nvme0n1p2 "name of encrypted disk"
```
Create lvm group:
```bash
# pvcreate /dev/mapper/"name of encrypted disk"
```
Create lvm volume group:
```bash
# vgcreate "name of volume group" /dev/mapper/"name of encrypted disk"
```
Create lvm root (`/`):
```bash
# lvcreate -L 150G "name of volume group" -n root
```
Create lvm swap:
```bash
# lvcreate -L 4G "name of volume group" -n swap
```
Create lvm `/home`:
```bash
# lvcreate -l 100%FREE "name of volume group" -n home
```
Format your boot partition:
```bash
# mkfs.fat -F32 /dev/nvme0n1p1
```
Format both your isolated home and root partitions:
```bash
# mkfs.ext4 /dev/"name of volume group"/root
# mkfs.ext4 /dev/"name of volume group"/home
```
Format swap partition:
```bash
# mkswap /dev/"name of volume group"/swap
```
Mount your root partition on `/mnt`:
```bash
# mount /dev/"name of volume group"/root /mnt
```
Create `/mnt/home/` directory:
```bash
# mkdir /mnt/home/
```
Moount your `/home` partition on `/mnt/home`:
```bash
# mount /dev/"name of volume group"/home /mnt/home
```
Create `/mnt/boot` directory:
```bash
# mkdir /mnt/boot
```
Mount your boot partition on `/mnt/boot`:
```bash
# mount /dev/nvme0n1p1 /mnt/boot
```
Activate swap:
```bash
# swapon /dev/"name of volume group"/swap
```

<br>

## Base Isntallation
Install the system base:
```bash
# pacstrap -K /mnt base linux linux-firmware vim intel-ucode lvm2
```
Generate the fstab config file:
```bash
# genfstab -U /mnt >> /mnt/etc/fstab
```
Enter Installation:
```bash
# arch-chroot /mnt
```

<br>

## Locales
Configure time zone:
```bash
# ln -sf /usr/share/zoneinfo/America/Toronto /etc/localtime
```
Configure system clock:
```bash
# hwclock --systohc
```
To set the locales, edit `/etc/locale.gen` and uncomment the following line:
```md
en_US.UTF-8
```
Generate the locales:
```bash
# locale-gen
```
Append to locale.conf:
```bash
# echo "LANG=en_US.UTF-8" >> /etc/locale.conf
```

<br>

## Hosts and hostname
Set the machine name:
```bash
# echo HOSTNAME >> /etc/hostname
```
To configure localhosts, edit `/etc/hosts` and use the following example:

| Addresses |  Hosts       |
|:-------- | :-----------: |
| 127.0.0.1|  localhost    |
| ::1      |  localhost    |
| 127.0.1.1|  "hostname".localdomain  "hostname"

<br>

## Root password and system install
To set root password:
```ruby
# passwd
```
Install main system:
```bash
# pacman -S --needed --noconfirm grub efibootmgr networkmanager network-manager-applet wireless_tools wpa_supplicant dialog os-prober mtools dosfstools base-devel linux-headers git reflector xdg-utils xdg-user-dirs vim openssh 
```

<br>

## Kernel hooks and grub configuration
Edit `/etc/mkinitcpio.conf` to add the `"encrypt"` and `"lvm2"` hooks using the following order:
```md
HOOKS=(base udev autodetect microcode modconf kms keyboard keymap block encrypt lvm2 filesystems fsck)
```
Now, regenerate the kernel image:
```bash
# mkinitcpio -P linux
```
Install the grub bootloader:
```bash
# grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
```

Next, we need to edit `/etc/default/grub` to configure `GRUB_CMDLINE_LINUX`:
> [!NOTE]
> Replace `PASTE-UUID-HERE`, `NAME-OF-ENCRYPTED-DISK` and `NAME-OF-VOLUME-GROUP` with the correct values.  
```vim
GRUB_CMDLINE_LINUX="cryptdevice=UUID=[PASTE-UUID-HERE]:[NAME-OF-ENCRYPTED-DISK] root=/dev/[NAME-OF-VOLUME-GROUP]/root"
```
Finally, generate the new grub configuration:
```bash
# grub-mkconfig -o /boot/grub/grub.cfg
```

<br>

## Systemd services
To create user with systemd-homed:
```bash
# systemctl enable systemd-homed.service
```
Enable NetworkManager at system startup:
```bash
# systemctl enable NetworkManager.service
```
Enable file system trim timer:
```bash
# systemctl enable fstrim.timer
```
To automatically refresh pacman mirrors once a week, we need to edit `/etc/xdg/reflector/reflector.conf`. \
Then, enable reflector with the following command:
```bash
# systemctl enable reflector.timer
```

<br>

## Users
Creating a regular user with `UID=1000` right now is recommended:
```bash
# useradd USERNAME -m -G wheel
```
Set password for initial user:
```bash
# passwd USERNAME
```
Create main user with systemd-homed `UID=60186` (this step needs to be done after reboot):
```bash
# homectl create USERNAME --disk-size=BYTES --storage=luks --umask=0077 --member-of=audio,avahi,dbus,git,groups,input,libvirt,lp,optical,power,users,uucp,uuidd,video,wheel
```

<br>

## Wheel and sudo
Access the sudoers file using vim:
```bash
# EDITOR=vim visudo
```
> [!NOTE]
> To let anyone in the wheel group use sudo, uncomment this line:
```vim
%wheel ALL=(ALL:ALL) ALL
```

<br> 

## Exit installation and reboot
```bash
# exit
```
```bash
# umount -R /mnt
```
```bash
# reboot
```
