# Implementing a network attached storage server using Linux and Samba

**Skyler Watson**

> This is the Markdown version of the original write-up, [`NAS-Implementation-Guide.pdf`](NAS-Implementation-Guide.pdf). It follows the same steps, with the commands corrected. Linux commands are case-sensitive, and the PDF's word processor capitalized the first word of most of them (`Sudo`, `Ls`, `Cd`). This version also replaces a `parted` command that no longer exists, fixes the Vim save keys and the read-only share, and adds a few prerequisite steps the PDF skipped. Added steps are marked **Added**. [Changes from the PDF](#changes-from-the-pdf) lists every change.

The original build used VMware Workstation 17 Player and Ubuntu 22.04.1 Desktop, with a 50 GB virtual disk as the NAS storage.

## Contents

1. [Install VMware](#install-vmware)
2. [Install Ubuntu Linux](#install-ubuntu-linux)
3. [Creating the disk partition for the NAS](#creating-the-disk-partition-for-the-nas)
4. [Format the new partition using mkfs](#format-the-new-partition-using-mkfs)
5. [Mount the drive to be accessed by regular file system commands](#mount-the-drive-to-be-accessed-by-regular-file-system-commands)
6. [Reload fstab mounts and create sub-directory](#reload-fstab-mounts-and-create-sub-directory)
7. [Configuring Samba server](#configuring-samba-server)
8. [Creating user accounts for the NAS](#creating-user-accounts-for-the-nas)
9. [Testing the NAS](#testing-the-nas)
10. [Changes from the PDF](#changes-from-the-pdf)

## Install VMware

To begin you need either a virtual machine (VM) or a physical computer. A VM is the easiest route: install VMware, then install Ubuntu Linux in a VM that will run the network attached storage (NAS) server.

The PDF linked VMware Workstation Player, which VMware has since discontinued. Its replacement, VMware Workstation Pro, is now free:
https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion

Any other hypervisor, such as [VirtualBox](https://www.virtualbox.org/), works too. Only the menu names differ.

## Install Ubuntu Linux

You can install Ubuntu on a spare computer or in a VM. These steps use a VMware VM.

Download the Ubuntu Desktop ISO file: https://ubuntu.com/download/desktop

An ISO file is a disk image that contains the Ubuntu installer.

1. In VMware, choose **Create a New Virtual Machine**.
2. Select **Installer disc image file (iso)** and browse to the downloaded Ubuntu ISO.
3. Give the VM a name, and set the username and password you'll use to log in. VMware's Easy Install asks for these up front; otherwise the Ubuntu installer does.
4. Give the operating system disk at least 20 GB.
5. The new VM now shows in VMware's library. Power it on (**Play virtual machine** in Player).
6. The operating system can take a few minutes to install after the first boot.

## Creating the disk partition for the NAS

1. In the VM, search for and open the **Terminal** app.

2. Attach the storage the NAS will use. This can be a USB flash drive or hard drive plugged into the host computer and connected to the VM (VMware's **Removable Devices** menu), or a second virtual disk (VM settings > **Add** > **Hard Disk**). The original used a 50 GB virtual disk.

3. List the disks and find the logical name of the one you want to use:

   ```bash
   sudo lshw -C disk
   ```

   In the original, the 50 GB virtual disk was `disk:1` with the logical name `/dev/sdb`. `lsblk` gives a shorter list. Your device name may differ. The commands below use `/dev/sdb` and its first partition, `/dev/sdb1`, so substitute yours.

   > **Warning:** the next steps erase the disk. Check the device name and size before you run them.

4. Check how the disk is partitioned. Open `parted` on the disk, then print its partition table at the `(parted)` prompt:

   ```bash
   sudo parted /dev/sdb
   ```

   ```text
   (parted) print
   ```

   A new, blank disk reports `unrecognised disk label`.

5. The disk needs a disk label (a partition table) and one partition. Still at the `(parted)` prompt, run:

   ```text
   (parted) mklabel msdos
   (parted) mkpart primary ext4 0% 100%
   (parted) print
   (parted) quit
   ```

   - `mklabel msdos` writes an MBR partition table. For a disk larger than 2 TiB, use `mklabel gpt` instead.
   - `mkpart primary ext4 0% 100%` creates one primary partition that fills the disk. Percentages let `parted` align the partition correctly; a start of `0` triggers an alignment warning. The `ext4` here only sets the partition type. The file system itself is created in the next section.
   - If you type `mkpart` on its own, `parted` prompts for the same values: partition type `primary`, file system type `ext4`, start `0%`, end `100%`.

6. `print` should now show the partition table as `msdos`, with one primary partition, number 1, that spans the disk.

> The PDF created a partition with `mkpartfs primary ext3 0 5`, deleted it with `rm 1`, and then created the real one with `mkpart`. `mkpartfs` was removed in parted 3.0 (the PDF's screenshots show parted 3.4), so that command no longer works, and the create-then-delete detour isn't needed.

## Format the new partition using mkfs

1. Create an ext4 file system on the new partition:

   ```bash
   sudo mkfs.ext4 /dev/sdb1
   ```

   This is the same as the PDF's `sudo mkfs -t ext4 /dev/sdb1`. Point it at the partition (`/dev/sdb1`), not the whole disk (`/dev/sdb`).

## Mount the drive to be accessed by regular file system commands

1. Look at the existing mount directories, then create a directory to mount the NAS drive on. The original named it `network_share`. Any name works, but the rest of this guide uses that one.

   ```bash
   ls /mnt
   ls /media
   sudo mkdir /media/network_share
   ```

2. Install Vim to edit configuration files. Ubuntu Desktop ships only a minimal `vi`; `nano` also works if you prefer it.

   ```bash
   sudo apt install vim
   ```

3. Editing `/etc/fstab` and `/etc/samba/smb.conf` needs root. Run the editor with `sudo`, as shown below; you don't need a root password. The PDF set one with `sudo -i passwd` (printed as `Sudo -I passwd`) and then logged in with `su -`. Ubuntu keeps the root account locked by default, and `sudo -i` gives you a root shell without unlocking it.

4. Set the drive to mount on that directory at boot by adding it to `/etc/fstab`. First get the partition's UUID. It stays the same even when device names change; a USB drive might be `/dev/sdb` on one boot and `/dev/sdc` on the next.

   ```bash
   sudo blkid /dev/sdb1
   ```

   Copy the `UUID="..."` value, then open the file:

   ```bash
   sudo vim /etc/fstab
   ```

5. Add this line at the end of the file, with your UUID in place of `your-partition-uuid`:

   ```text
   UUID=your-partition-uuid  /media/network_share  ext4  defaults,nofail  0  2
   ```

   In Vim:

   1. Press `G` to jump to the last line, then `o` to open a new line below it in insert mode.
   2. Type or paste the line.
   3. Press `Esc`, type `:wq`, and press `Enter` to save and quit.

   The PDF's line was `/dev/sdb1 /media/network_share ext4 defaults 0 0`, which works only as long as the device name doesn't change. `nofail` lets the system finish booting if the drive is missing (useful for a USB drive), and the final `2` has the drive checked at boot after the root file system.

   The PDF's save step (`Shift` + `:`, then `X`) doesn't save: in Vim, `:X` asks for an encryption key. Use `:wq`, or lowercase `:x`.

## Reload fstab mounts and create sub-directory

1. Reload systemd's copy of fstab, mount everything listed in it, and check the result:

   ```bash
   sudo systemctl daemon-reload
   sudo mount -a
   findmnt /media/network_share
   ls -lha /media/network_share/
   ```

   `findmnt` should show `/dev/sdb1` mounted on `/media/network_share`, and the directory should contain `lost+found`, which `mkfs` creates. `systemctl daemon-reload` is **Added**: without it, recent Ubuntu releases warn that systemd is still using the old fstab.

2. Change to the network share and create a sub-directory called `nas` to hold the NAS files:

   ```bash
   cd /media/network_share
   sudo mkdir /media/network_share/nas
   ```

## Configuring Samba server

Samba is the Linux implementation of SMB, the file-sharing protocol Windows uses. Client computers talk to the NAS over SMB.

1. Install Samba:

   ```bash
   sudo apt update && sudo apt install samba
   ```

2. Change to the new `nas` sub-directory:

   ```bash
   cd /media/network_share/nas/
   ```

3. **Added.** Create the folders the shares below point at, and the `shareuser` account that the Anonymous share writes files as. The PDF's configuration uses both but never creates them, and Samba refuses connections to a share whose folder or forced user doesn't exist.

   ```bash
   sudo useradd -M -s /usr/sbin/nologin shareuser
   sudo mkdir /media/network_share/nas/anonymous /media/network_share/nas/read_only_files
   sudo chown shareuser:shareuser /media/network_share/nas/anonymous
   ```

   `shareuser` has no home directory and can't log in; it only owns the Anonymous files. `read_only_files` stays owned by root, so connected users can read it but only an admin on the server can add files to it (for example with `sudo cp`). The per-user folders are created in [Creating user accounts for the NAS](#creating-user-accounts-for-the-nas).

4. Back up the Samba configuration file (**Added**), then open it to configure how file sharing is managed:

   ```bash
   sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
   sudo vim /etc/samba/smb.conf
   ```

5. Under the `[global]` section, add a NetBIOS name so other computers can reach the share by name later. Press `i` to start typing, and add the `netbios name` line directly under `[global]` (which is already in the file):

   ```ini
   [global]
      netbios name = networkshare
   ```

   You can use any name you like, up to 15 characters.

6. Scroll to the bottom of the file to add a section for each folder you want in the network share. The original has three:

   1. **Anonymous**: anyone can use it, even a guest.
   2. **ReadOnly**: an admin puts important files here that users can't change or delete.
   3. **homes**: a private folder for each user.

7. Paste these sections below the last line of the file. They set the permissions for each kind of folder.

   ```ini
   [homes]
      comment = Home Directories
      browseable = no
      read only = no
      create mask = 0700
      directory mask = 0700
      valid users = %S
      guest ok = no
      path = /media/network_share/nas/users/%S

   [Anonymous]
      comment = Anything here is sharable and editable across all users
      path = /media/network_share/nas/anonymous
      browseable = yes
      writeable = yes
      public = yes
      create mask = 0644
      directory mask = 0755
      force user = shareuser

   [ReadOnly]
      comment = You can only read files in this directory
      path = /media/network_share/nas/read_only_files
      browseable = yes
      read only = yes
      guest ok = no
   ```

   The PDF's screenshot of this block had `read only = no` under `[ReadOnly]`, which made the read-only share writable. It's `read only = yes` here. To let one specific account write to it over the network, add a `write list = username` line to that section.

   `writeable = yes` and `public = yes` are synonyms for `read only = no` and `guest ok = yes`. Guests can reach Anonymous because Ubuntu's default `smb.conf` sets `map to guest = bad user` under `[global]`, and `force user = shareuser` makes every file there owned by `shareuser`. In `[homes]`, `%S` is the name of the user who connected.

8. Save and quit: press `Esc`, type `:wq`, and press `Enter`.

9. **Added.** Check the file for mistakes. The comment at the top of `smb.conf` recommends this after every change.

   ```bash
   testparm -s
   ```

10. Restart Samba so the settings take effect. Do this after every change to `smb.conf`.

    ```bash
    sudo systemctl restart smbd nmbd
    ```

    The PDF used `sudo service smbd restart`, which still works. Restarting `nmbd` too makes the new NetBIOS name take effect.

11. **Added.** If Ubuntu's firewall is on (`sudo ufw status` reports `Status: active`), allow Samba through it. Ubuntu Desktop ships with the firewall off.

    ```bash
    sudo ufw status
    sudo ufw allow samba
    ```

## Creating user accounts for the NAS

Users can connect either as a guest or as a registered user. A guest can only use the Anonymous folder.

The example below uses the original's names: a user called `skyler-test` in a group called `homeshare`. Use your own.

1. Add the user and the group, and set the user's Linux password:

   ```bash
   sudo useradd skyler-test
   sudo groupadd homeshare
   sudo passwd skyler-test
   ```

2. Add the user to the group, then add it to Samba's internal user list. `smbpasswd` sets the password that clients enter when they connect; it's separate from the Linux password.

   ```bash
   sudo usermod -aG homeshare skyler-test
   sudo smbpasswd -a skyler-test
   ```

3. Create the directory in `nas` that holds the user folders:

   ```bash
   sudo mkdir /media/network_share/nas/users
   ```

4. Change to it:

   ```bash
   cd /media/network_share/nas/users
   ```

5. Create the user's folder and make it private to that user. The folder name must match the username, because the `[homes]` path ends in `%S`.

   ```bash
   sudo mkdir skyler-test
   sudo chown -R skyler-test:homeshare skyler-test
   sudo chmod 700 skyler-test
   ```

## Testing the NAS

How you open the share depends on the client's operating system.

### From Windows

1. Open the **Run** program (press `Win` + `R`).

2. Type `\\` followed by the NetBIOS name you set under `[global]`. Windows ignores case, so this is the same as the original's `\\NETWORKSHARE`.

   ```text
   \\networkshare
   ```

3. Click **OK**. When asked, sign in with the Samba username and the password you set with `smbpasswd`.

4. The network share opens with three folders:
   - **Anonymous**: usable by anyone who connects to the NAS.
   - **ReadOnly**: a read-only folder for updates or files that won't change.
   - **skyler-test**: the signed-in user's own folder for private files.

5. Add a text file to your folder. You can open it from any computer on the network by signing in as the same user. **Added:** also try creating a file in ReadOnly; Windows should refuse with an access-denied error.

If it doesn't connect (**Added**):

- If the name doesn't resolve, use the server's IP address instead. Run `hostname -I` on the server, then type `\\` followed by that address in **Run**.
- If other computers can't reach the VM at all, set the VM's network adapter to **Bridged**. VMware's default NAT mode lets only the host computer reach the VM.
- Windows 11 Pro (24H2 and later) and the Enterprise and Education editions block guest access to SMB shares by default. Sign in with a Samba account; it can use Anonymous too.

### From Linux

**Added.** The PDF covered only Windows. On an Ubuntu client:

```bash
sudo apt install smbclient
smbclient -L //networkshare -U skyler-test
smbclient //networkshare/skyler-test -U skyler-test
```

The first `smbclient` command lists the shares. The second opens the user's folder at an `smb: \>` prompt, where `ls` lists the files and `exit` quits. In the Files app, press `Ctrl` + `L` and enter `smb://networkshare/` to browse the share instead.

You now have a working network share that the computers on your local network can reach.

## Changes from the PDF

- Commands are lowercase. Linux commands are case-sensitive, and the PDF capitalized the first word of most of them (`Sudo`, `Lshw`, `Ls`, `Cd`, `Vim`, `Mkpart`, `Rm`, `Print`).
- Partitioning uses `mklabel msdos` and `mkpart primary ext4 0% 100%`. The PDF's `mkpartfs` was removed in parted 3.0, and its create-then-delete partition step is gone.
- `mkfs -t ext4` is written as the equivalent `mkfs.ext4`.
- No root password: the editors run with `sudo` instead of `sudo -i passwd` and `su -`.
- `/etc/fstab` mounts the partition by UUID with `nofail`, and `systemctl daemon-reload` runs before `mount -a`.
- Vim saves with `:wq`. The PDF's `:X` asks for an encryption key instead of saving.
- `[ReadOnly]` has `read only = yes`. The PDF's screenshot had `read only = no`.
- Added the missing steps that create `shareuser` and the `anonymous` and `read_only_files` folders the configuration depends on.
- The `smb.conf` share sections are text instead of a screenshot.
- Added a backup of `smb.conf`, a `testparm` check, an `nmbd` restart, and the `ufw` rule.
- Added troubleshooting notes and testing from a Linux client.
- VMware Workstation Player is discontinued, so the link points to Workstation Pro.
- Fixed typos.
