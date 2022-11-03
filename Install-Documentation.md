# Contents
1. [Archlinux Install](#1-Archlinux-Install)
   1. [Installing ArchISO and First Boot](#1.1-Installing-ArchISO-and-First-Boot)
   2. [Disk Partitioning](#1.2-Disk-Partitioning)
   3. [Mounting The Disk Partitions](#1.3-Mounting-The-Disk-Partitions)
   4. [Complete The Arch Install](#1.4-Complete-The-Arch-Install)
   5. [Final Configurations](#1.5-Final-Configurations)
2. [GNOME Install](#2-GNOME-Install)
   1. [Update to latest version of arch](#2.1-Update-to-latest-version-of-arch)
   2. [Download GNOME](#2.2-Download-GNOME)
   3. [Start the GNOME service](#2.3-Start-the-GNOME-service)
3. [Image of terminal](#3-Image-of-terminal)
# Archlinux Install

## Installing ArchISO and First Boot

Begin by downloading an Arch ISO file and booting it in the virtual machine. Once the environment first boots, set the date and time with the timedatectl command.

## Disk Partitioning

Partition the disk on the machine by starting with the "cfdisk /dev/sda" command and choosing the type dos. Continue by creating a 500MB partition and setting the boot flag for it. Then, create a second partition with the rest of the disks space. Save the partitions and return to the terminal. The next step is to configure the partitions, now named /dev/sda1 and /dev/sda2 using mfks.ext4 command. 

## Mounting The Disk Partitions

Mount the second partition in the mount directory using "mount /dev/sda2 /mnt". Then continue by creating a boot folder in the /mnt directory. Finish mounting by mounting the boot partition to the boot folder using "mount /dev/sda1 /mnt/boot". 
Verify that everything is in the correct position using lsblk. This command will show the name of the partitions, their size, and their mountpoint. 

## Complete The Arch install

With the partitions mounted properly, run the "pacstrap /mnt base base-devel linux linux-firmware nano" command to finish downloading and installing necessary arch files as well as nano for necessary file editing. Once the download completes, configure fstab and arch-chroot. 

## Final Configurations

Some final configurations include setting the time zone, setting the LANG variable to your specific locale, setting the keyboard layout, downloading a network manager, setting the root password, installing a boot loader (I chose grub), and rebooting the system. The next time the system reboots, it will boot into a default, configured arch shell. The next step is to download and install a working desktop environment. For this machine, I will be using GNOME desktop environment.

# GNOME Install

## Update to latest version of arch

To update to the latest version of arch, use the "pacman -Syu" command and reboot the system.

## Download GNOME

Download the GNOME package with "pacman -S gnome"

## Start the GNOME service

Start the the GNOME desktop environment with the command "systemctl start gdm.service". Once the environment opens, open a command console and use the command "systemctl enable gdm.service" to boot directly into the desktop environment. Reboot the system to ensure this works and install/customize whatever applications you want. 

# Image of terminal

![](https://github.com/Kameron-Eaton/ArchlinuxInstall/blob/main/Screenshot%20(72).png)

