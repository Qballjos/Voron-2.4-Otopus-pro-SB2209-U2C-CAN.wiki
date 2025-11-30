# MainsailOS Installation Guide

> **Note**: MainsailOS v2.1.0 (released August 2025) includes preconfigured CANBUS support and Wi-Fi enabled by default. This guide applies to all versions, but newer versions may have additional features enabled out of the box.

## Preparation

### Requirements
- **Raspberry Pi**: 
  - **Recommended**: BigTreeTech Raspberry Pad 5 with Compute Module 4 (CM4) - This guide is optimized for this setup
  - **Alternative**: Raspberry Pi 4B (4GB+ RAM), Raspberry Pi 3B+, or other compatible models
- **Storage**:
  - **For CM4**: eMMC storage (32GB+ recommended) or MicroSD card (32GB+ recommended, Class A1 or better)
  - **For standard Pi**: High-quality microSD card (Class A1 or better, 16GB minimum, 32GB+ recommended)
  - Recommended brands: SanDisk, Kingston, Samsung
- **Computer**: Windows, macOS, or Linux with SD card reader (or CM4 flashing tool if using eMMC)

### Download Raspberry Pi Imager
[Download](https://www.raspberrypi.com/software/) and install the latest Raspberry Pi Imager from the official website.

> **Note**: The Raspberry Pi website has moved from `raspberrypi.org` to `raspberrypi.com`. Make sure you're using the latest version of the Imager.

## Flashing MainsailOS

### Step 1: Open Raspberry Pi Imager
When opening Raspberry Pi Imager you will be presented with the following:  
[![rpi-imager-launched.png](https://wiki.josvisserict.nl/uploads/images/gallery/2023-01/scaled-1680-/rpi-imager-launched.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2023-01/rpi-imager-launched.png)

### Step 2: Choose Operating System
1. Click **"CHOOSE OS"** - a pop-up will open
2. Scroll down to **"Other specific-purpose OS"**
3. Select **"3D printing"**
4. Choose **"Mainsail OS"** (the latest version will be selected by default)

### Step 3: Choose Storage
1. Click **"CHOOSE STORAGE"**
2. Select your storage device from the list:
   - **For CM4 with eMMC**: Select your eMMC storage device (if using a CM4 flashing tool/adapter)
   - **For CM4 with MicroSD**: Select your microSD card
   - **For standard Pi**: Select your microSD card
   - **Warning**: Make sure you select the correct drive, as all data will be erased!

### Step 4: Configure Settings (IMPORTANT)
1. Click the **gear icon (⚙️)** in the bottom right corner to open the advanced settings menu
2. Configure the following settings:

   **General Settings:**
   - **Hostname**: Set a memorable name (e.g., `voron-printer` or `mainsailos`)
   - **Enable SSH**: ✅ **CHECK THIS BOX** - This is essential for remote access!
   - **Set username and password**: Create a username and password for SSH access
     - Default username is usually `pi` or `mainsail`
     - Choose a strong password
   - **Configure wireless LAN** (if using Wi-Fi):
     - Enter your Wi-Fi network name (SSID)
     - Enter your Wi-Fi password
     - Select your country code
   - **Set locale settings**: Choose your timezone and keyboard layout

   **Services:**
   - **Enable SSH**: Already enabled above
   - Other services can be configured as needed

3. Click **"SAVE"** to save your settings

> **⚠️ CRITICAL**: **Enable SSH!** Otherwise, you won't be able to connect via SSH to configure your printer. This is essential for the setup process.

### Step 5: Write the Image
1. Review your settings
2. Click **"WRITE"**
3. Accept the warning (this will erase all data on the SD card)
4. Wait for the flashing process to complete (this may take several minutes)
5. Once complete, you'll see a "Write Successful" message

### Step 6: Eject and Insert Storage / Boot
1. **For MicroSD card**: Safely eject the SD card from your computer and insert it into your Raspberry Pi
2. **For CM4 with eMMC**: If using eMMC, the image is already on the module. Insert the CM4 into your Raspberry Pad 5 carrier board
3. Connect any necessary peripherals:
   - Network cable (if using Ethernet) or ensure Wi-Fi is configured
   - USB cable to your printer (Octopus Pro)
   - USB cable for U2C (if using CAN bus)
   - Webcam (optional)
   - Power supply (ensure it's compatible with CM4 - 5V/5A, 27W minimum)

### Step 7: First Boot
1. Connect the power supply to your Raspberry Pad 5 / CM4
   - **Note**: CM4 requires a 5V/5A USB-C power supply (27W minimum)
   - Ensure your power supply is compatible with CM4
2. The first boot may take **3-5 minutes** as the system:
   - Expands the file system
   - Completes initial setup
   - Configures network settings
3. Wait for the Raspberry Pi to finish booting (LED activity will indicate boot status)
   - **Raspberry Pad 5**: LED indicators on the board will show power and boot progress

## Accessing Mainsail

### Method 1: Using Hostname (Easiest)
1. Open a web browser on any device connected to the same network
2. Navigate to: `http://mainsailos.local` or `http://YOUR_HOSTNAME.local`
   - Replace `YOUR_HOSTNAME` with the hostname you set in Step 4
   - Example: `http://voron-printer.local`

### Method 2: Using IP Address
If the hostname doesn't work, find the IP address:

**Option A: Check your router's admin panel**
- Log into your router's web interface
- Look for connected devices
- Find your Raspberry Pi by hostname or MAC address

**Option B: Use network scanner**
- Use a network scanning tool like `nmap` or `Advanced IP Scanner`
- Scan your local network for the Raspberry Pi

**Option C: Connect via SSH first**
- If you know the hostname, try: `ssh YOUR_USERNAME@mainsailos.local`
- Or use: `ssh YOUR_USERNAME@YOUR_HOSTNAME.local`
- Once connected, run: `hostname -I` to get the IP address

3. Access Mainsail by navigating to: `http://IP_ADDRESS`
   - Example: `http://192.168.1.100`

### First Access Notes
- You will see some errors regarding the non-configured state of your printer
- **These errors are normal and can be ignored for now**
- You'll configure Klipper and your printer settings in the next steps

## Software Update

As soon as you have MainsailOS loaded, it is **highly recommended** that you update all software components. The downloaded image file may contain outdated software.

### Update via Web Interface
1. Access Mainsail through a web browser (using IP or hostname as described above)
2. Click the **"Machine"** button on the left side of the screen
3. In the **"Update Manager"** panel, click the **refresh button** (circular arrow icon)
4. Review the list of components that need updating
5. Click **"Update"** for each component that needs updating, or use **"Update All"** if available
6. Wait for updates to complete (this may take several minutes)

### Update via SSH (Alternative)
If you prefer to update via command line:

```bash
ssh YOUR_USERNAME@mainsailos.local
# or
ssh YOUR_USERNAME@IP_ADDRESS
```

Then run:
```bash
sudo apt update
sudo apt upgrade -y
```

## Next Steps

After MainsailOS is installed and updated, proceed with:

1. [Setup CAN network](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Setup-CAN-network)
2. [Install Katapult](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Install-Katapult) (optional, but recommended for SB2209)
3. [Update U2C Firmware](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/U2C-Firmware-update)
4. [Flash Octopus Pro Firmware](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Flashing-Octopus-Pro)
5. [Flash SB2209 Firmware](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Firmware-SB2209)
6. [Final steps for CAN](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Final-steps-for-CAN)

## Troubleshooting

### Can't access Mainsail via hostname
- Try using the IP address instead
- Make sure your device is on the same network
- Check if mDNS/Bonjour is enabled on your network

### Can't find IP address
- Check your router's admin panel for connected devices
- Use a network scanner tool
- Connect a monitor and keyboard to the Raspberry Pi and run `hostname -I`

### SSH not working
- Verify SSH was enabled in Raspberry Pi Imager settings
- Make sure you're using the correct username and password
- Check that your computer is on the same network

### First boot taking too long
- First boot can take 5-10 minutes - be patient
- Check the LED activity on the Raspberry Pi
- If it's been more than 15 minutes, try re-flashing the SD card