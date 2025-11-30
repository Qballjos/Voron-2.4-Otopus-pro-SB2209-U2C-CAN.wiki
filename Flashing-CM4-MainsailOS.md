# Flashing MainsailOS to BigTreeTech Raspberry Pad 5 with CM4

This guide covers how to flash MainsailOS to a **BigTreeTech Raspberry Pad 5** with **Compute Module 4 (CM4)**. The Raspberry Pad 5 is a CM4 carrier board designed by BigTreeTech. The CM4 can use either eMMC storage or a MicroSD card.

> **Note**: This guide is specifically optimized for the **BigTreeTech Raspberry Pad 5** carrier board. If you're using a different CM4 carrier board, the process may vary slightly.

## 📋 Prerequisites

### Hardware
- ✅ **BigTreeTech Raspberry Pad 5** - CM4 carrier board
- ✅ Compute Module 4 (CM4) - with or without eMMC
- ✅ MicroSD card (32GB+ recommended, Class A1 or better) - if not using eMMC
- ✅ USB cable (for connecting to computer during flashing)
- ✅ USB-C power supply (5V/5A, 27W minimum) - for Raspberry Pad 5 with CM4
- ✅ Computer (Windows, macOS, or Linux)
- ✅ Access to USBOTG and BOOT switches on Raspberry Pad 5 (or jumper wire if using nRPIBOOT pin method)

### Software
- ✅ Raspberry Pi Imager (latest version)
- ✅ USB boot support (if using eMMC flashing method)

---

## 🔍 Determine Your CM4 Setup

First, determine which type of CM4 you have:

1. **CM4 with eMMC**: Has built-in eMMC storage (8GB, 16GB, 32GB, etc.)
2. **CM4 Lite**: No eMMC, requires MicroSD card

**Check your CM4**:
- Look at the CM4 module - if it has eMMC, it will be listed on the label
- CM4 Lite modules will say "Lite" or have no eMMC capacity listed

---

## Method 1: Flashing to CM4 eMMC (Recommended)

If your CM4 has eMMC storage, this is the recommended method as it's faster and more reliable than MicroSD.

### Step 1: Prepare BigTreeTech Raspberry Pad 5 for Flashing

1. **Power off** your BigTreeTech Raspberry Pad 5 (if it's currently powered on)

2. **Set CM4 to Bootloader Mode**:
   - Locate the **`USBOTG`** and **`BOOT`** switches on your Raspberry Pad 5
   - **Set both switches to the `ON` position**:
     - `USBOTG` switch → **ON**
     - `BOOT` switch → **ON**
   - This enables USB bootloader mode and prevents the CM4 from booting from eMMC
   - The CM4 will now be recognized as a USB mass storage device when connected to your computer
   
   > **Important**: Keep both switches in the ON position during the entire flashing process. Only switch them back to OFF after flashing is complete and you're ready to boot normally.
   
   > **Alternative Method**: Some Raspberry Pad 5 boards may have an `nRPIBOOT` pin instead. If you see an `nRPIBOOT` pin header, connect it to `GND` using a jumper wire or shorting block.

### Step 2: Connect BigTreeTech Raspberry Pad 5 to Computer

1. **Connect Raspberry Pad 5 to your computer**:
   - Use a **USB cable** to connect the Raspberry Pad 5's USB port to your computer
   - **Provide power** to the Raspberry Pad 5 (connect USB-C power supply)
   - The Raspberry Pad 5 should power on
   - The CM4 should now appear as a USB mass storage device on your computer

2. **Verify connection**:
   - **On Windows**: 
     - Open Device Manager
     - Look for "USB Mass Storage Device" or "USB Disk" under "Disk drives"
     - Or check "This PC" / "My Computer" for a new drive
   - **On macOS**: 
     - Open Disk Utility
     - Look for the CM4 device in the list
     - It may appear as "USB Mass Storage" or similar
   - **On Linux**: 
     - Run `lsblk` to list block devices
     - Or check `dmesg | tail` for USB device connection messages
     - Look for a new `/dev/sdX` device

### Step 3: Flash MainsailOS Using Raspberry Pi Imager

1. **Open Raspberry Pi Imager** on your computer

2. **Choose Operating System**:
   - Click **"CHOOSE OS"**
   - Scroll down to **"Other specific-purpose OS"**
   - Select **"3D printing"**
   - Choose **"Mainsail OS"** (latest version)

3. **Choose Storage**:
   - Click **"CHOOSE STORAGE"**
   - Select your **CM4 eMMC device** from the list
   - **⚠️ WARNING**: Make sure you select the correct device! All data will be erased!

4. **Configure Settings** (Click the gear icon ⚙️):
   - **Hostname**: Set a memorable name (e.g., `voron-printer` or `mainsailos`)
   - **Enable SSH**: ✅ **CHECK THIS BOX** - Essential for remote access!
   - **Set username and password**: Create credentials for SSH access
   - **Configure wireless LAN** (if using Wi-Fi):
     - Enter your Wi-Fi network name (SSID)
     - Enter your Wi-Fi password
     - Select your country code
   - **Set locale settings**: Choose your timezone and keyboard layout
   - Click **"SAVE"**

5. **Write the Image**:
   - Click **"WRITE"**
   - Accept the warning (this will erase all data on the eMMC)
   - Wait for the flashing process to complete (may take 5-10 minutes)
   - You'll see "Write Successful" when done

### Step 4: Eject and Finalize Setup

1. **Safely eject** the CM4 device from your computer:
   - **Windows**: Right-click the drive and select "Eject"
   - **macOS**: Drag the device to Trash or use Disk Utility to eject
   - **Linux**: Use `sudo umount /dev/sdX` (replace X with your device letter)

2. **Disconnect USB-C cable** from your computer

3. **Set switches back to normal boot mode**:
   - **Set both `USBOTG` and `BOOT` switches to the `OFF` position**
   - This disables bootloader mode and allows normal boot from eMMC
   - **Important**: The board will NOT boot if these switches are still ON!
   - (If using `nRPIBOOT` pin method instead, disconnect it from `GND`)

4. **Power cycle** the BigTreeTech Raspberry Pad 5:
   - Disconnect and reconnect the power supply, or
   - Press the reset button (if available)

5. **The CM4 should now boot** from the newly flashed MainsailOS on the eMMC

### Step 5: First Boot

1. **Ensure power supply is connected** to BigTreeTech Raspberry Pad 5:
   - Use a 5V/5A USB-C power supply (27W minimum)
   - Ensure power supply is compatible with CM4 (5V/5A, 27W minimum)

2. **Connect peripherals**:
   - Network cable (if using Ethernet) or ensure Wi-Fi is configured
   - USB cable to your printer (Octopus Pro)
   - USB cable for U2C (if using CAN bus)
   - Webcam (optional)

3. **Power on** the BigTreeTech Raspberry Pad 5

4. **Wait for first boot** (3-5 minutes):
   - System will expand file system
   - Complete initial setup
   - Configure network settings
   - LED activity on the Raspberry Pad 5 will indicate boot progress
   - You may see activity LEDs or status indicators on the board

### Step 6: Verify Installation

1. **Access Mainsail**:
   - Open web browser
   - Navigate to: `http://mainsailos.local` or `http://YOUR_HOSTNAME.local`
   - Or use the IP address from your router
2. **Verify SSH access**:
   ```bash
   ssh YOUR_USERNAME@mainsailos.local
   ```

---

## Method 2: Flashing to MicroSD Card (CM4 Lite or Alternative)

If your CM4 is a Lite version (no eMMC) or you prefer using MicroSD, follow this method.

**Note**: The BigTreeTech Raspberry Pad 5 should have a MicroSD card slot for CM4 Lite modules.

### Step 1: Prepare MicroSD Card

1. **Insert MicroSD card** into your computer's card reader
2. **Use Raspberry Pi Imager** (same as Method 1, but select MicroSD card instead)

### Step 2: Flash MainsailOS

Follow the same steps as Method 1, but:
- **Choose Storage**: Select your **MicroSD card** instead of eMMC
- **No need to set nRPIBOOT pin** - this is only needed for eMMC flashing
- All other configuration steps remain the same

### Step 3: Insert MicroSD into BigTreeTech Raspberry Pad 5

1. **Safely eject** MicroSD card from your computer
2. **Insert MicroSD card** into the MicroSD slot on the BigTreeTech Raspberry Pad 5
   - Locate the MicroSD card slot on the Raspberry Pad 5
   - Insert the card with the contacts facing down (toward the board)

### Step 4: Boot and Verify

1. **Connect power supply** to Raspberry Pad 5
2. **Power on** and wait for first boot (3-5 minutes)
3. Follow the same verification steps as Method 1

---

## Method 3: Using rpiboot (Advanced - Linux/Mac)

If you're on Linux or macOS and prefer command-line tools, you can use `rpiboot` to flash the CM4.

### Step 1: Install rpiboot

**On Linux**:
```bash
sudo apt update
sudo apt install usbutils
git clone --depth=1 https://github.com/raspberrypi/usbboot
cd usbboot
make
```

**On macOS**:
```bash
brew install libusb
git clone --depth=1 https://github.com/raspberrypi/usbboot
cd usbboot
make
```

### Step 2: Prepare CM4 for USB Boot

1. **Power off** and remove CM4 from carrier board
2. **Insert CM4 into CM4 IO Board** (or compatible carrier)
3. **Set boot mode** (enable USB boot)

### Step 3: Boot CM4 in USB Mass Storage Mode

1. **Connect CM4 IO Board to computer** via USB-C
2. **Run rpiboot**:
   ```bash
   cd usbboot
   sudo ./rpiboot
   ```
   The CM4 should now appear as a USB mass storage device.

### Step 4: Flash MainsailOS

1. **Use Raspberry Pi Imager** or `dd` command:
   ```bash
   # Find the device (be careful!)
   lsblk  # Linux
   diskutil list  # macOS
   
   # Flash using dd (replace /dev/sdX with your device)
   sudo dd if=mainsailos.img of=/dev/sdX bs=4M status=progress
   sync
   ```

2. **Or use Raspberry Pi Imager** and select the CM4 device

### Step 5: Eject and Boot

1. **Safely eject** the device
2. **Remove CM4** from flashing tool
3. **Insert CM4** into Raspberry Pad 5 carrier board
4. **Boot** and verify

---

## 🔧 Troubleshooting

### CM4 Not Detected in USB Boot Mode

**Symptoms**: CM4 doesn't appear as USB device on BigTreeTech Raspberry Pad 5

**Solutions**:
1. **Check switch positions**: Ensure both `USBOTG` and `BOOT` switches are set to **ON**
   - Verify both switches are in the correct position
   - Try toggling them off and on again
   - If your board has `nRPIBOOT` pin instead, ensure it's connected to `GND`
2. **Check power**: Ensure Raspberry Pad 5 is receiving power (USB-C power supply connected)
3. **Try different USB port**: 
   - Use a USB 2.0 port on your computer if available
   - Try the USB-C port on the Raspberry Pad 5 (if using USBOTG)
4. **Check USB cable**: Use a data-capable USB-C cable (not charge-only)
5. **Verify CM4 is properly seated**: Ensure the CM4 module is correctly inserted in the Raspberry Pad 5
6. **Check drivers**: On Windows, you may need to install USB drivers
7. **Try power cycling**: Disconnect power, wait 10 seconds, reconnect power with switches still ON
8. **Use rpiboot utility**: If direct USB connection doesn't work, try using the `rpiboot` utility (see Method 3)

### Flashing Fails or Hangs

**Symptoms**: Flashing process stops or fails

**Solutions**:
1. **Check power supply**: Ensure CM4 IO Board has adequate power
2. **Try different USB port**: Some USB ports may not provide enough power
3. **Use shorter USB cable**: Long cables can cause issues
4. **Check eMMC health**: If using eMMC, it may be corrupted (try MicroSD instead)
5. **Retry the flash**: Sometimes a second attempt works

### CM4 Won't Boot After Flashing

**Symptoms**: BigTreeTech Raspberry Pad 5 doesn't boot, no LED activity

**Solutions**:
1. **Verify switches are OFF**: Ensure both `USBOTG` and `BOOT` switches are set to **OFF** after flashing
   - This is the most common issue - the board won't boot if these switches are still ON
   - If using `nRPIBOOT` pin method, ensure it's disconnected from `GND`
2. **Check power supply**: CM4 needs 5V/5A USB-C power supply (27W minimum)
3. **Verify CM4 insertion**: Ensure CM4 is properly seated in the Raspberry Pad 5
4. **Check for shorts**: Inspect Raspberry Pad 5 for any issues or loose connections
5. **Try re-flashing**: The image may not have flashed correctly - repeat the flashing process
6. **Check eMMC/MicroSD**: 
   - If using eMMC: Verify eMMC is working
   - If using MicroSD: Try a different MicroSD card
7. **Check LEDs**: Look for any error indicators on the Raspberry Pad 5
8. **Verify switch positions**: Double-check that both switches are in the OFF position

### Can't Access Mainsail After Boot

**Symptoms**: Can't access web interface or SSH

**Solutions**:
1. **Check network**: Verify Wi-Fi/Ethernet is configured correctly
2. **Find IP address**: Check your router's admin panel for connected devices
3. **Try hostname**: Use `http://mainsailos.local` or your configured hostname
4. **Check SSH**: Verify SSH was enabled during flashing
5. **Wait longer**: First boot can take 5-10 minutes

### eMMC Not Recognized

**Symptoms**: eMMC doesn't appear as storage device

**Solutions**:
1. **Verify CM4 has eMMC**: Check CM4 label for eMMC capacity
2. **Try MicroSD method**: If eMMC isn't working, use MicroSD instead
3. **Check CM4 IO Board**: Ensure it supports eMMC flashing
4. **Update firmware**: Some carrier boards need firmware updates

---

## 📝 Additional Notes

### BigTreeTech Raspberry Pad 5 Features

- **CM4 carrier board** designed specifically for 3D printer applications
- **Compact form factor** suitable for Voron builds
- **Supports both eMMC and MicroSD** storage options
- **USB boot mode** via nRPIBOOT pin for easy flashing
- **Designed for CM4** with Raspberry Pi 5 compatible specifications

### CM4 vs Standard Raspberry Pi

- **CM4 advantages**:
  - Faster eMMC storage (if using eMMC)
  - More compact form factor
  - Better for embedded applications like 3D printers
  - Can use eMMC or MicroSD
  - Integrated into carrier board (no separate Pi needed)

- **CM4 considerations**:
  - Requires carrier board (like Raspberry Pad 5)
  - Flashing process is different (requires nRPIBOOT pin)
  - May need to remove CM4 for some operations

### Power Requirements

- **Raspberry Pad 5 with CM4**: Requires 5V/5A USB-C power supply (27W minimum)
- **During flashing**: Ensure Raspberry Pad 5 is properly powered
- **During operation**: Ensure adequate power for all connected devices

### Storage Recommendations

- **eMMC**: Faster, more reliable, recommended for production use
- **MicroSD**: Easier to flash, good for testing, can be slower
- **Size**: 32GB+ recommended for either option

---

## 🔗 Related Guides

- [Mainsail OS Installation](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Mainsail-OS-install) - General MainsailOS installation
- [Complete Build Guide](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Complete-Build-Guide) - Full setup walkthrough
- [Raspberry Pi CM4 Documentation](https://www.raspberrypi.com/documentation/computers/compute-module.html) - Official CM4 documentation
- [BigTreeTech Raspberry Pad 5](https://github.com/bigtreetech) - BigTreeTech GitHub (check for latest documentation)

---

## ✅ Verification Checklist

After flashing, verify:

- [ ] MainsailOS flashed successfully
- [ ] CM4 boots without errors
- [ ] Can access Mainsail web interface
- [ ] SSH access works
- [ ] Network connectivity (Wi-Fi/Ethernet) works
- [ ] All services are running
- [ ] Ready to proceed with next steps in build guide

---

**Next Step**: After successfully flashing MainsailOS, proceed to [Step 2: Set Custom Boot Screen](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Voron-Raspberry-Pi-Boot-Screens) or continue with [Complete Build Guide](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Complete-Build-Guide).

