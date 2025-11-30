# Flashing MainsailOS to Raspberry Pi 5 with CM4

This guide covers how to flash MainsailOS to a **Raspberry Pi 5 with Compute Module 4 (CM4)**. This guide is optimized for **Raspberry Pad 5** and other CM4 carrier boards. The CM4 can use either eMMC storage or a MicroSD card.

## 📋 Prerequisites

### Hardware
- ✅ Raspberry Pi 5 with CM4 carrier board
- ✅ Compute Module 4 (CM4) - with or without eMMC
- ✅ CM4 flashing tool/adapter (if using eMMC)
  - Official Raspberry Pi CM4 IO Board
  - Or compatible CM4 carrier board with USB boot support
- ✅ MicroSD card (32GB+ recommended, Class A1 or better) - if not using eMMC
- ✅ USB-C cable (for power and/or data)
- ✅ Computer (Windows, macOS, or Linux)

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

### Step 1: Prepare CM4 for Flashing

**For Raspberry Pad 5**:
1. **Power off** your Raspberry Pad 5
2. **Set CM4 to Bootloader Mode**:
   - Locate the `nRPIBOOT` pin on your Raspberry Pad 5
   - **Connect this pin to `GND`** to enable bootloader mode
   - This prevents the CM4 from booting from eMMC and allows it to be recognized as a USB device

**For other CM4 carrier boards**:
1. **Power off** your Raspberry Pi 5 and remove the CM4 from the carrier board
2. **Insert CM4 into flashing tool**:
   - Use the official Raspberry Pi CM4 IO Board, or
   - Use a compatible CM4 carrier board that supports USB boot mode
3. **Set boot mode**:
   - On CM4 IO Board: Set the `nRPI_BOOT` jumper to enable USB boot mode
   - Or follow your carrier board's instructions for USB boot mode

### Step 2: Connect to Computer

**For Raspberry Pad 5**:
1. **Connect Raspberry Pad 5 to your computer**:
   - Use a USB cable to connect the Raspberry Pad 5's USB port to your computer
   - Provide power to the Raspberry Pad 5 to turn it on
   - The CM4 should appear as a USB mass storage device

**For CM4 IO Board**:
1. **Connect CM4 IO Board to your computer**:
   - Use USB-C cable to connect the CM4 IO Board to your computer
   - The CM4 should appear as a USB mass storage device

2. **Verify connection**:
   - On Windows: Check Device Manager for "USB Mass Storage Device"
   - On macOS: Check Disk Utility for the CM4 device
   - On Linux: Check `lsblk` or `dmesg` for the device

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

**For Raspberry Pad 5**:
1. **Safely eject** the CM4 device from your computer
2. **Disconnect the `nRPIBOOT` pin from `GND`** to disable bootloader mode
3. **Power cycle** the Raspberry Pad 5
4. The CM4 should now boot from the newly flashed MainsailOS on the eMMC

**For other CM4 carrier boards**:
1. **Safely eject** the CM4 device from your computer
2. **Remove CM4 from flashing tool**
3. **Insert CM4 into your Raspberry Pi 5 carrier board**
4. **Remove boot jumper** (if you set one) - CM4 should now boot normally

### Step 5: First Boot

1. **Connect power supply** to Raspberry Pi 5:
   - Use a 5V/5A USB-C power supply (27W minimum)
   - Ensure power supply is compatible with Raspberry Pi 5
2. **Connect peripherals**:
   - Network cable (if using Ethernet) or ensure Wi-Fi is configured
   - USB cable to your printer (Octopus Pro)
   - USB cable for U2C (if using CAN bus)
   - Webcam (optional)
3. **Power on** the Raspberry Pi 5
4. **Wait for first boot** (3-5 minutes):
   - System will expand file system
   - Complete initial setup
   - Configure network settings
   - LED activity will indicate boot progress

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

### Step 1: Prepare MicroSD Card

1. **Insert MicroSD card** into your computer's card reader
2. **Use Raspberry Pi Imager** (same as Method 1, but select MicroSD card instead)

### Step 2: Flash MainsailOS

Follow the same steps as Method 1, but:
- **Choose Storage**: Select your **MicroSD card** instead of eMMC
- All other steps remain the same

### Step 3: Insert MicroSD into CM4

1. **Safely eject** MicroSD card from your computer
2. **Insert MicroSD card** into the CM4 carrier board's MicroSD slot
   - **Note**: Some CM4 carrier boards have MicroSD slots
   - If your carrier board doesn't have a MicroSD slot, you'll need to use eMMC or a different carrier board

### Step 4: Boot and Verify

Follow the same boot and verification steps as Method 1.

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
3. **Insert CM4** into Raspberry Pi 5 carrier board
4. **Boot** and verify

---

## 🔧 Troubleshooting

### CM4 Not Detected in USB Boot Mode

**Symptoms**: CM4 doesn't appear as USB device

**Solutions**:
1. **Check boot mode jumper**: Ensure `nRPI_BOOT` is set correctly
2. **Try different USB port**: Use a USB 2.0 port if available
3. **Check USB cable**: Use a data-capable USB-C cable (not charge-only)
4. **Verify CM4 IO Board**: Ensure it's properly connected and powered
5. **Check drivers**: On Windows, you may need to install drivers

### Flashing Fails or Hangs

**Symptoms**: Flashing process stops or fails

**Solutions**:
1. **Check power supply**: Ensure CM4 IO Board has adequate power
2. **Try different USB port**: Some USB ports may not provide enough power
3. **Use shorter USB cable**: Long cables can cause issues
4. **Check eMMC health**: If using eMMC, it may be corrupted (try MicroSD instead)
5. **Retry the flash**: Sometimes a second attempt works

### CM4 Won't Boot After Flashing

**Symptoms**: CM4 doesn't boot, no LED activity

**Solutions**:
1. **Verify boot mode**: Remove any boot jumpers after flashing
2. **Check power supply**: Raspberry Pi 5 needs 5V/5A (27W minimum)
3. **Verify CM4 insertion**: Ensure CM4 is properly seated in carrier board
4. **Check for shorts**: Inspect carrier board for any issues
5. **Try re-flashing**: The image may not have flashed correctly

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

### CM4 vs Standard Raspberry Pi

- **CM4 advantages**:
  - Faster eMMC storage (if using eMMC)
  - More compact form factor
  - Better for embedded applications
  - Can use eMMC or MicroSD

- **CM4 considerations**:
  - Requires carrier board
  - Flashing process is different
  - May need special tools for eMMC flashing

### Power Requirements

- **Raspberry Pi 5**: Requires 5V/5A USB-C power supply (27W minimum)
- **CM4 IO Board**: May need separate power supply during flashing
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

