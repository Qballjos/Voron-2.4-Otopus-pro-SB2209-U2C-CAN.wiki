# Backup Best Practices

Regular backups are essential to protect your Klipper configuration and prevent data loss. This guide covers best practices for backing up your Voron printer configuration.

## Why Backup?

- **Configuration changes**: Before making any changes to your printer configuration
- **System updates**: Before updating Klipper, Moonraker, or other components
- **Hardware failures**: SD card corruption or Raspberry Pi failure
- **Accidental deletion**: Mistakes happen - backups save time and frustration
- **Version control**: Track changes and revert to previous working configurations

## What to Backup

### Critical Files (Must Backup)

1. **Klipper Configuration Files**
   - `printer.cfg` - Main printer configuration
   - All included configuration files:
     - `Macros.cfg`
     - `Mainsail.cfg`
     - `SB2209.cfg`
     - `steppers.cfg`
     - `timelaps.cfg` (or `timelapse.cfg`)
     - `stealthburner_leds.cfg`
     - `KAMP_Settings.cfg` (and other KAMP files)
     - Any other custom `.cfg` files

2. **Moonraker Configuration**
   - `moonraker.conf` - Moonraker API server configuration

3. **Mainsail Configuration**
   - `mainsail.cfg` - Mainsail UI settings (if separate file)
   - Mainsail custom settings and macros

4. **KlipperScreen Configuration**
   - `klipperscreen.cfg` - Touchscreen UI configuration

5. **Other Service Configurations**
   - `crowsnest.conf` - Camera streaming configuration
   - `sonar.conf` - WiFi keepalive configuration
   - Any other service configuration files

### Important Files (Should Backup)

1. **Firmware Files**
   - Compiled Klipper firmware (`.bin` files)
   - U2C firmware
   - EBB SB2209 firmware
   - Octopus Pro firmware

2. **Custom Scripts**
   - Any custom shell scripts
   - Python scripts for custom functionality

3. **System Configuration**
   - `/boot/firmware/config.txt` or `/boot/config.txt` - Raspberry Pi boot configuration (path depends on system version)
   - `/boot/firmware/cmdline.txt` or `/boot/cmdline.txt` - Kernel command line parameters (path depends on system version)
   - Custom boot screen images

4. **Calibration Data**
   - Bed mesh data (if stored separately)
   - PID tuning values (usually in config files)
   - Z-offset values
   - Extruder rotation distance (E-steps)

## Backup Methods

### Method 1: Manual File Copy (Quick & Simple)

**Best for**: Quick backups before making changes

1. **Via SSH/SCP**:
   ```bash
   # Create backup directory on your computer
   mkdir -p ~/voron-backups/$(date +%Y%m%d)
   
   # Copy configuration files
   scp -r USERNAME@mainsailos.local:~/printer_data/config/* ~/voron-backups/$(date +%Y%m%d)/
   scp USERNAME@mainsailos.local:~/printer_data/moonraker.conf ~/voron-backups/$(date +%Y%m%d)/
   ```

2. **Via Mainsail Web Interface**:
   - Navigate to the "Machine" tab
   - Click on "Config Files"
   - Download individual files or use the backup feature

3. **Via USB Drive**:
   - Mount USB drive on Raspberry Pi
   - Copy files to USB drive
   - Safely eject and store

### Method 2: Git Repository (Recommended)

**Best for**: Version control, tracking changes, easy restoration

Using Git allows you to track changes, see what was modified, and easily revert to previous versions.

1. **Initialize Git repository on Raspberry Pi**:
   ```bash
   ssh USERNAME@mainsailos.local
   cd ~/printer_data/config
   git init
   git config user.name "Your Name"
   git config user.email "your.email@example.com"
   ```

2. **Create .gitignore** (optional, to exclude temporary files):
   ```bash
   nano ~/printer_data/config/.gitignore
   ```
   Add:
   ```
   *.log
   *.tmp
   __pycache__/
   ```

3. **Initial commit**:
   ```bash
   git add .
   git commit -m "Initial backup - working configuration"
   ```

4. **Regular commits**:
   ```bash
   # Before making changes
   git add .
   git commit -m "Backup before [description of changes]"
   
   # After successful changes
   git add .
   git commit -m "Updated [description of changes]"
   ```

5. **Push to remote repository** (GitHub, GitLab, etc.):
   ```bash
   # Create repository on GitHub/GitLab first
   git remote add origin https://github.com/YOUR_USERNAME/voron-config.git
   git branch -M main
   git push -u origin main
   ```

6. **Regular updates**:
   ```bash
   git add .
   git commit -m "Regular backup - $(date +%Y-%m-%d)"
   git push
   ```

**Benefits**:
- Version history
- Easy rollback
- Remote backup (cloud)
- Collaboration (if sharing)

### Method 3: Automated Backup Script

**Best for**: Regular automated backups without manual intervention

Create a backup script that runs automatically:

1. **Create backup script**:
   ```bash
   nano ~/backup-klipper.sh
   ```

2. **Add script content**:
   ```bash
   #!/bin/bash
   
   # Configuration
   BACKUP_DIR="$HOME/klipper-backups"
   DATE=$(date +%Y%m%d_%H%M%S)
   BACKUP_PATH="$BACKUP_DIR/$DATE"
   CONFIG_DIR="$HOME/printer_data/config"
   
   # Create backup directory
   mkdir -p "$BACKUP_PATH"
   
   # Backup configuration files
   cp -r "$CONFIG_DIR"/* "$BACKUP_PATH/" 2>/dev/null
   
   # Backup moonraker config
   cp "$HOME/printer_data/moonraker.conf" "$BACKUP_PATH/" 2>/dev/null
   
   # Backup other important files
   cp "$HOME/.klipperscreenrc" "$BACKUP_PATH/" 2>/dev/null
   cp "$HOME/crowsnest.conf" "$BACKUP_PATH/" 2>/dev/null
   
   # Create archive
   cd "$BACKUP_DIR"
   tar -czf "${DATE}.tar.gz" "$DATE"
   rm -rf "$DATE"
   
   # Keep only last 10 backups
   ls -t | tail -n +11 | xargs rm -f
   
   echo "Backup completed: ${DATE}.tar.gz"
   ```

3. **Make script executable**:
   ```bash
   chmod +x ~/backup-klipper.sh
   ```

4. **Test the script**:
   ```bash
   ~/backup-klipper.sh
   ```

5. **Set up cron job for automatic backups**:
   ```bash
   crontab -e
   ```
   Add line to run daily at 2 AM:
   ```
   0 2 * * * /home/USERNAME/backup-klipper.sh >> /home/USERNAME/backup.log 2>&1
   ```

6. **Optional: Sync to cloud storage**:
   Add to script to sync to cloud (rclone, rsync, etc.):
   ```bash
   # Example with rclone (configure rclone first)
   rclone copy "$BACKUP_DIR" remote:voron-backups
   ```

### Method 4: Mainsail Built-in Backup

**Best for**: Quick backups via web interface

1. **Via Mainsail Web Interface**:
   - Navigate to "Machine" → "Update Manager"
   - Some versions have a backup/restore feature
   - Or manually download all config files

2. **Via Moonraker API**:
   ```bash
   # List all config files
   curl http://mainsailos.local:7125/server/files/list?root=config
   
   # Download specific file
   curl http://mainsailos.local:7125/server/files/config/printer.cfg > printer.cfg
   ```

### Method 5: Full System Image Backup

**Best for**: Complete system recovery (SD card failure)

1. **Using Raspberry Pi Imager** (on another computer):
   - Insert SD card into computer
   - Use "Use custom image" option
   - Create image file of entire SD card

2. **Using `dd` command** (Linux/Mac):
   ```bash
   # Find SD card device (be careful!)
   diskutil list  # Mac
   lsblk  # Linux
   
   # Create backup image
   sudo dd if=/dev/sdX of=~/voron-sd-backup-$(date +%Y%m%d).img bs=4M status=progress
   
   # Compress image
   gzip voron-sd-backup-*.img
   ```

3. **Using `rpi-clone`** (on Raspberry Pi):
   ```bash
   git clone https://github.com/billw2/rpi-clone.git
   cd rpi-clone
   sudo ./rpi-clone sda  # Replace sda with your backup drive
   ```

## When to Backup

### Before Making Changes
- **Always** backup before modifying configuration files
- Before updating Klipper, Moonraker, or other components
- Before installing new plugins or macros

### After Successful Configuration
- After completing initial setup
- After successful calibration (PID, bed mesh, etc.)
- After adding new features that work correctly

### Regular Schedule
- **Daily**: Automated backups (if using script)
- **Weekly**: Manual verification of backups
- **Monthly**: Full system image backup
- **Before major updates**: Always backup before system updates

## Backup Storage Locations

### Local Storage
- **Computer**: Store backups on your main computer
- **External Drive**: USB drive or external hard drive
- **Network Storage**: NAS (Network Attached Storage)

### Cloud Storage
- **GitHub/GitLab**: For Git-based backups (public or private repos)
- **Google Drive / Dropbox**: For file-based backups
- **OneDrive / iCloud**: Alternative cloud storage
- **Self-hosted**: Nextcloud, ownCloud, etc.

### Best Practice: 3-2-1 Rule
- **3 copies** of your data
- **2 different media types** (e.g., local + cloud)
- **1 off-site backup** (cloud or different location)

## Restoring from Backup

### Restore Individual Files

1. **Via SSH/SCP**:
   ```bash
   # Copy file back to Raspberry Pi
   scp ~/voron-backups/20240101/printer.cfg USERNAME@mainsailos.local:~/printer_data/config/
   ```

2. **Via Mainsail Web Interface**:
   - Navigate to "Machine" → "Config Files"
   - Upload the backup file
   - Restart Klipper

3. **Via Git** (if using Git method):
   ```bash
   ssh USERNAME@mainsailos.local
   cd ~/printer_data/config
   git log  # View commit history
   git checkout COMMIT_HASH -- printer.cfg  # Restore specific file
   # Or restore entire directory
   git reset --hard COMMIT_HASH
   ```

### Restore from Archive

1. **Extract archive**:
   ```bash
   tar -xzf backup-20240101.tar.gz
   ```

2. **Copy files back**:
   ```bash
   cp -r backup-20240101/* ~/printer_data/config/
   ```

3. **Restart services**:
   ```bash
   sudo systemctl restart klipper
   sudo systemctl restart moonraker
   ```

### Restore Full System Image

1. **Write image to new SD card**:
   ```bash
   # Using Raspberry Pi Imager
   # Or using dd command
   sudo dd if=voron-sd-backup.img of=/dev/sdX bs=4M status=progress
   ```

2. **Insert SD card and boot**

## Verification

After creating a backup, verify it's working:

1. **Check file integrity**:
   ```bash
   # List files in backup
   ls -la ~/voron-backups/latest/
   
   # Verify important files exist
   test -f ~/voron-backups/latest/printer.cfg && echo "OK" || echo "MISSING"
   ```

2. **Test restore** (optional):
   - Restore to a test location
   - Verify files are correct
   - Check that configuration is valid

## Recommended Backup Strategy

### For Beginners
1. **Manual backup** before any changes
2. **Git repository** for version control
3. **Weekly** full backup to external drive

### For Advanced Users
1. **Git repository** with remote (GitHub/GitLab)
2. **Automated daily backups** via script
3. **Monthly** full system image
4. **Cloud sync** for off-site backup

### Quick Reference Commands

```bash
# Quick backup (manual)
scp -r USERNAME@mainsailos.local:~/printer_data/config/* ~/backups/

# Git backup (if using Git)
cd ~/printer_data/config && git add . && git commit -m "Backup $(date)" && git push

# Automated backup (if script exists)
~/backup-klipper.sh

# Verify backup
ls -la ~/backups/
```

## Troubleshooting

### Backup Fails
- Check disk space: `df -h`
- Check file permissions
- Verify network connection (if remote backup)

### Restore Doesn't Work
- Verify file paths are correct
- Check file permissions after restore
- Restart Klipper/Moonraker services
- Check logs for errors: `journalctl -u klipper -n 50`

### Git Issues
- Check Git is installed: `git --version`
- Verify remote repository exists
- Check authentication (SSH keys or tokens)

## Additional Resources

- [Klipper Configuration Reference](https://www.klipper3d.org/Config_Reference.html)
- [Git Documentation](https://git-scm.com/doc)
- [Mainsail Documentation](https://docs.mainsail.xyz/)

---

**Remember**: A backup is only as good as your last successful restore test. Periodically verify your backups work!

