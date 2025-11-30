# Voron Raspberry Pi Boot Screens

This guide will help you set up a custom boot screen for your Voron printer's Raspberry Pi. This works on Raspberry Pi OS LITE, FluiddPi, and **MainsailOS** images.

**Source PSD and images** can be found in the [GitHub repo](https://github.com/samwiseg0/misc_3dprinting/tree/main/guides/voron_rpi_bootscreen) of [samwiseg0](https://github.com/samwiseg0).

> **Note**: This procedure has been verified on Raspberry Pi OS versions including buster, bullseye, and bookworm. It should work on MainsailOS as well.

## Prerequisites

- Raspberry Pi running MainsailOS (or compatible OS)
- SSH access to your Raspberry Pi
- A boot screen image in PNG format
  - Recommended resolution: 1920x1080 or match your display resolution
  - Format: PNG (other formats may work but PNG is recommended)

## Step 1: Prepare Your Boot Image

1. **Create or download a boot screen image**
   - You can find Voron-themed boot screens in the [samwiseg0 repository](https://github.com/samwiseg0/misc_3dprinting/tree/main/guides/voron_rpi_bootscreen)
   - Or create your own image (PNG format recommended)
   - Recommended resolution: 1920x1080 or match your display resolution

2. **Transfer the image to your Raspberry Pi**
   - Connect via SSH: `ssh YOUR_USERNAME@mainsailos.local`
   - Use SCP to transfer the file:
     ```bash
     scp boot-image.png YOUR_USERNAME@mainsailos.local:~/
     ```
   - Or use SFTP client (WinSCP, FileZilla, etc.)
   - Or use USB drive
   - **Important**: Note your username - it might be `pi`, `mainsail`, or another user you configured

3. **Find your home directory**
   ```bash
   ssh YOUR_USERNAME@mainsailos.local
   pwd
   ```
   This will show your home directory (usually `/home/pi/` or `/home/mainsail/`)

4. **Place the image in your home directory**
   - Name it `boot-image.png` (or another name - you'll need to update the service file accordingly)
   - Full path will be: `/home/YOUR_USERNAME/boot-image.png`
   - Example: `/home/pi/boot-image.png` or `/home/mainsail/boot-image.png`

## Step 2: Disable Default Boot Screen

Start by removing all the default screens and Raspberry images, and disable all bootup messages.

### 2.1: Edit Boot Configuration File

**Note**: On newer Raspberry Pi systems (October 2023 and later), the boot configuration path has changed from `/boot/` to `/boot/firmware/`. Check which path exists on your system.

Edit the boot configuration to remove the color test/rainbow screen:

**For newer systems (October 2023+)**:
```bash
sudo nano /boot/firmware/config.txt
```

**For older systems**:
```bash
sudo nano /boot/config.txt
```

Add the following line (if it doesn't already exist):

```
disable_splash=1
```

Press `Ctrl+X`, then `Y` to save, and `Enter` to exit.

### 2.2: Edit Command Line Parameters

Edit the command line parameters to hide boot messages:

**For newer systems (October 2023+)**:
```bash
sudo nano /boot/firmware/cmdline.txt
```

**For older systems**:
```bash
sudo nano /boot/cmdline.txt
```

**Important**: The `cmdline.txt` file must be a **single line**. Add the following parameters to the end of the existing line (add a space before adding these):

```
logo.nologo consoleblank=0 loglevel=1 quiet vt.global_cursor_default=0
```

**Parameter explanations:**
- `logo.nologo` - Removes the Raspberry logo
- `consoleblank=0 loglevel=1 quiet` - Disables commands and various kernel messages
- `vt.global_cursor_default=0` - Removes the blinking cursor before the image loads

Press `Ctrl+X`, then `Y` to save, and `Enter` to exit.

### 2.3: Disable Login Prompt (Optional)

Remove the login prompt by running:

```bash
sudo systemctl disable getty@tty3
```

## Step 3: Install Boot Screen Manager

Install `fbi` (Frame Buffer Imageviewer), which is a frame-buffer image viewer:

```bash
sudo apt update
sudo apt install fbi -y
```

This will take a few seconds to install.

## Step 4: Create Splash Screen Service

Create a systemd service file to display the boot screen:

```bash
sudo nano /etc/systemd/system/splashscreen.service
```

Add the following content (replace `YOUR_USERNAME` with your actual username, e.g., `pi` or `mainsail`):

```ini
[Unit]
Description=Splash screen
DefaultDependencies=no
After=local-fs.target

[Service]
# ExecStartPre is a workaround for a race condition. It can be removed in most cases.
# If an error appears on the screen that says "cannot open /dev/fb0", then make sure ExecStartPre is used.
ExecStartPre=/usr/bin/sleep 2
ExecStart=/usr/bin/fbi -d /dev/fb0 --noverbose -a /home/YOUR_USERNAME/boot-image.png
StandardInput=tty
StandardOutput=tty

[Install]
WantedBy=sysinit.target
```

**Service file explanations:**
- `-d /dev/fb0` - Tells fbi which framebuffer to use for displaying
- `--noverbose` - Suppresses fbi status bar at the bottom
- `-a` - Auto-adjusts the image if it's not in proper measurements; acts as editor if needed
- `StandardInput/StandardOutput` - Allows fbi to get access to tty
- `DefaultDependencies=no` - Overrides systemd's default behavior
- `After=local-fs.target` - Ensures the file system (and hence the image) is ready before loading
- `WantedBy=sysinit.target` - Loads fbi during the boot process

**Important**: Replace `YOUR_USERNAME` in the path with your actual username. For example:
- If your username is `pi`: `/home/pi/boot-image.png`
- If your username is `mainsail`: `/home/mainsail/boot-image.png`

Press `Ctrl+X`, then `Y` to save, and `Enter` to exit.

## Step 5: Enable and Test the Service

Enable the splash screen service:

```bash
sudo systemctl enable splashscreen
```

You can test the service immediately (without rebooting) by running:

```bash
sudo systemctl start splashscreen
```

If you see your image displayed, the service is working correctly!

## Step 6: Reboot and Verify

Reboot the Raspberry Pi to see your custom boot screen:

```bash
sudo reboot
```

After rebooting, you should see your custom boot screen image during the boot process instead of the default Raspberry Pi boot messages.

## Troubleshooting

### Image not displaying / "cannot open /dev/fb0" error

1. **Check if ExecStartPre is in the service file** - The `ExecStartPre=/usr/bin/sleep 2` line helps with race conditions
2. **Verify the image path is correct** - Make sure the path in the service file matches where you placed the image
3. **Check file permissions**:
   ```bash
   ls -l /home/YOUR_USERNAME/boot-image.png
   ```
   If needed, make it readable:
   ```bash
   chmod 644 /home/YOUR_USERNAME/boot-image.png
   ```

### Wrong username in service file

1. **Find your username**:
   ```bash
   whoami
   ```
2. **Check your home directory**:
   ```bash
   echo $HOME
   ```
3. **Update the service file** with the correct path:
   ```bash
   sudo nano /etc/systemd/system/splashscreen.service
   ```
4. **Reload systemd and restart the service**:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart splashscreen
   ```

### Service not starting

1. **Check service status**:
   ```bash
   sudo systemctl status splashscreen
   ```
2. **Check service logs**:
   ```bash
   journalctl -u splashscreen -n 50
   ```
3. **Verify fbi is installed**:
   ```bash
   which fbi
   ```

### Image appears distorted

- Ensure your image matches your display resolution
- The `-a` flag in the service file will auto-adjust, but matching the resolution is best
- Recommended: 1920x1080 for most displays

### Still seeing boot messages

1. **Verify command line file is a single line** - All parameters must be on one line
   - Check `/boot/firmware/cmdline.txt` (newer systems) or `/boot/cmdline.txt` (older systems)
2. **Check that `disable_splash=1` is in the config file**
   - Check `/boot/firmware/config.txt` (newer systems) or `/boot/config.txt` (older systems)
3. **Reboot again** - Sometimes changes need a full reboot to take effect

## Additional Resources

- [samwiseg0's Voron Boot Screen Repository](https://github.com/samwiseg0/misc_3dprinting/tree/main/guides/voron_rpi_bootscreen) - Source PSD files and example images
- [File Transfer Guide](https://howchoo.com/pi/how-to-transfer-files-to-the-raspberry-pi) - Methods to transfer files to your Raspberry Pi

---

**That's it!** Your Raspberry Pi should now display your custom Voron boot screen on every boot. 🎉