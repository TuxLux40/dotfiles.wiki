# How to Mount a NAS via SSH on Linux (Persistent Mount Point & Symlink Compatibility)

This guide explains how to mount your NAS (Network Attached Storage) on a Linux system using SSH, ensuring persistence across reboots and compatibility with symlinks for applications like Calibre and DigiKam.

## Prerequisites

- SSH access to your NAS (the NAS must support SSH/SFTP).
- `sshfs` installed on your Linux system.
- User permissions to mount filesystems.

## 1. Install sshfs

First, install `sshfs` (if not already installed):

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install sshfs
```

**Fedora:**
```bash
sudo dnf install sshfs
```

**Arch:**
```bash
sudo pacman -S sshfs
```

## 2. Create a Persistent Mount Point

Choose a directory for your NAS mount, e.g. `/mnt/nas`:

```bash
sudo mkdir -p /mnt/nas
sudo chown $USER:$USER /mnt/nas
```

## 3. Manual Mount Test

To test the mount, run:

```bash
sshfs username@nas_ip:/remote/path /mnt/nas
```
- Replace `username` with your NAS username.
- Replace `nas_ip` with your NAS's IP address.
- Replace `/remote/path` with the NAS directory you wish to mount.

**Unmount:**  
```bash
fusermount -u /mnt/nas
```

## 4. Auto-Mount at Boot

### Option A: Use `/etc/fstab` for Automatic Mounting

Add a line to your `/etc/fstab` to mount via sshfs on boot. Use the `noauto,x-systemd.automount` flags for reliability:

```bash
username@nas_ip:/remote/path /mnt/nas fuse.sshfs defaults,_netdev,users,idmap=user,IdentityFile=/home/YOURUSER/.ssh/id_rsa,allow_other,uid=YOURUSER,gid=YOURUSER,umask=0022 0 0
```

**Notes:**
- Replace all variables (`username`, `nas_ip`, `/remote/path`, `/home/YOURUSER/.ssh/id_rsa`, `YOURUSER`) appropriately.
- Ensure your SSH key does not require a passphrase (or set up an agent) for seamless auto-mounting.
- You may need `allow_other` and set `user_allow_other` in `/etc/fuse.conf`.

### Option B: Systemd Mount Units (Recommended for Reliability)

Create a systemd [mount unit](https://wiki.archlinux.org/title/SSHFS#Automount_with_systemd):

```bash
sudo nano /etc/systemd/system/mnt-nas.mount
```

Paste:

```ini
[Unit]
Description=NAS SSHFS Mount
After=network-online.target

[Mount]
What=username@nas_ip:/remote/path
Where=/mnt/nas
Type=fuse.sshfs
Options=IdentityFile=/home/YOURUSER/.ssh/id_rsa,allow_other,uid=YOURUSER,gid=YOURUSER,umask=0022,reconnect,x-systemd.mount-timeout=30,_netdev

[Install]
WantedBy=multi-user.target
```

Activate and enable the mount:

```bash
sudo systemctl daemon-reload
sudo systemctl start mnt-nas.mount
sudo systemctl enable mnt-nas.mount
```

## 5. Symlink Compatibility for Applications (Calibre, DigiKam, etc.)

By mounting your NAS to a standard directory (e.g., `/mnt/nas`), you can create symlinks freely:

```bash
ln -s /mnt/nas/myphotos ~/Pictures/NAS_Photos
ln -s /mnt/nas/calibre ~/Library/NAS_Calibre
```

Applications like Calibre and DigiKam can then use these symlinks as normal folders.

## 6. Troubleshooting

- Ensure `sshfs` and SSH keys work without a password prompt.
- Check permissions for `allow_other` (edit `/etc/fuse.conf` and add `user_allow_other`).
- Mount after the network is online; systemd's `After=network-online.target` helps.

## References

- [ArchWiki: SSHFS](https://wiki.archlinux.org/title/SSHFS)
- [systemd Mount Units](https://wiki.archlinux.org/title/Fstab#Use_systemd_mount_units_instead_of_/etc/fstab)
- [Calibre FAQ: Network Drives](https://manual.calibre-ebook.com/faq.html#how-do-i-use-calibre-with-books-on-a-networked-drive)

---

**Author:** [TuxLux40](https://github.com/TuxLux40)