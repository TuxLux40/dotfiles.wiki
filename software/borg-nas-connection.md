# How to connect Pika Backup to borg backup folder on NAS

The `borg mount` command requires a mount point, which is a directory in your file system where the backup archive will be mounted for access. Your command is missing this parameter.

**Corrected command:**
```bash
borg mount /path/to/borg/repository /mnt/backup
```
- `/mnt/backup` is an example mount point directory. Make sure this directory exists (e.g., with `mkdir -p /mnt/backup`).
- Optionally, you can specify a particular archive name, e.g., `/path/to/borg/repository::archive-name`, if you only want to mount a specific archive.

**Steps:**
1. Create the mount point directory if it does not exist:
   ```bash
   mkdir -p /mnt/backup
   ```
2. Run the mount command:
   ```bash
   borg mount /path/to/borg/repository /mnt/backup
   ```
3. Check the contents under `/mnt/backup`.
4. Unmount after use:
   ```bash
   borg umount /mnt/backup
   ```

**Notes:**
- Make sure the Borg key or password (if used) is available. You can set it with `BORG_PASSPHRASE='your-password'` before the command.
- The command requires write permissions for the mount point.
- If you only want to mount a specific archive, list available archives with `borg list /path/to/borg/repository`.