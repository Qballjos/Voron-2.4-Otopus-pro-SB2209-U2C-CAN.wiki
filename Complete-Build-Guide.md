# Complete Step-by-Step Build Guide

This is a comprehensive guide to build and configure your **Voron 2.4 R2 300mm** with **Octopus Pro**, **EBB SB2209**, and **U2C** using the hybrid CAN bus setup.

> **Note**: This guide is current as of 2025. MainsailOS v2.1.0+ includes preconfigured CANBUS support, which may simplify some steps. Always check for the latest software versions.

## 📋 Prerequisites

Before starting, ensure you have:

### Hardware
- ✅ Voron 2.4 R2 300mm (assembled or in progress)
- ✅ BigTreeTech Octopus Pro v1.1 (or compatible)
- ✅ BigTreeTech EBB SB2209 v1.0
- ✅ BigTreeTech U2C v2.1
- ✅ **BigTreeTech Raspberry Pad 5 with Compute Module 4 (CM4)** - Recommended setup
  - Alternative: Raspberry Pi 4B (4GB+), Raspberry Pi 3B+, or other compatible SBC
- ✅ **CM4 eMMC storage** (32GB+ recommended) or MicroSD card (32GB+ recommended, Class A1 or better)
- ✅ StealthBurner toolhead
- ✅ Voron Tap probe
- ✅ Bambu hotend (or compatible)
- ✅ TMC2209 stepper drivers (UART mode)

### Software/Tools
- ✅ Computer with SSH client
- ✅ Raspberry Pi Imager (latest version)
- ✅ **Slicer Software**: **OrcaSlicer** or **BambuLab Studio** (recommended for KAMP compatibility)
- ✅ USB-C cable (for U2C)
- ✅ USB cable (for Octopus Pro)
- ✅ CAN bus wires (CANH/CANL)
- ✅ SD card reader

### Knowledge
- Basic Linux command line knowledge
- Understanding of 3D printer electronics
- Ability to follow technical instructions

---

## 🎯 Complete Installation Steps

Follow these steps **in order** for a successful setup:

### Phase 1: Software Setup

#### Step 1: Install MainsailOS
**Time: ~30-45 minutes**

**Note**: This guide is optimized for **BigTreeTech Raspberry Pad 5 with Compute Module 4 (CM4)**. If using a different CM4 carrier board or Raspberry Pi model, the process is similar but may have minor differences.

1. Download and flash MainsailOS to your Raspberry Pad 5 / CM4
   - **For CM4 with eMMC**: Flash to eMMC storage using CM4 IO Board or compatible carrier
   - **For CM4 Lite**: Flash to MicroSD card
   - **For standard Pi**: Flash to MicroSD card
2. Configure network settings (Wi-Fi/Ethernet)
3. Enable SSH access
4. Complete first boot and updates

📖 **Detailed Guides**:
- **[Flashing CM4 MainsailOS](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Flashing-CM4-MainsailOS)** - **Use this guide for BigTreeTech Raspberry Pad 5 with CM4!**
- [Mainsail OS Installation](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Mainsail-OS-install) - General guide for standard Raspberry Pi

**Verification**: Access Mainsail web interface at `http://mainsailos.local` or your Pi's IP address

---

#### Step 2: (Optional) Set Custom Boot Screen
**Time: ~15 minutes**

Customize your Raspberry Pi boot screen with Voron branding.

📖 **Detailed Guide**: [Voron Raspberry Pi Boot Screens](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Voron-Raspberry-Pi-Boot-Screens)

**Verification**: Reboot and see custom boot screen

---

### Phase 2: CAN Bus Network Setup

#### Step 3: Setup CAN Network
**Time: ~20 minutes**

Configure the CAN bus network interface on your Raspberry Pi.

1. Create `can0` network interface configuration
2. Set CAN bus bitrate (1Mbps recommended)
3. Configure transmit queue length
4. Reboot to activate CAN interface

📖 **Detailed Guide**: [Setup CAN Network](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Setup-CAN-network)

**Verification**: After reboot, run `ifconfig` and verify `can0` interface exists

---

#### Step 4: Install Katapult (Recommended)
**Time: ~15 minutes**

Install Katapult bootloader for easy firmware updates over CAN bus.

1. Clone Katapult repository
2. Build Katapult (for SB2209)
3. Prepare for firmware flashing

📖 **Detailed Guide**: [Install Katapult](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Install-Katapult)

**Verification**: Katapult directory exists at `~/katapult`

---

### Phase 3: Hardware Configuration & Firmware

#### Step 5: Configure and Flash U2C
**Time: ~20 minutes**

**⚠️ CRITICAL**: Remove the 120R jumper on U2C v2.1 before connecting to CAN bus!

1. **Remove 120R termination resistor jumper** on U2C board
2. Flash U2C firmware (recommended)
3. Verify U2C is detected

📖 **Detailed Guide**: [U2C Firmware Update](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/U2C-Firmware-update)

**Verification**: U2C appears as USB device, `can0` interface works after CAN network setup

---

#### Step 6: Flash Octopus Pro Firmware
**Time: ~30 minutes**

**Note**: For USB serial setup, Katapult is **NOT required** for Octopus Pro.

1. Compile Klipper firmware for Octopus Pro:
   - Micro-controller: `STM32F446`
   - Bootloader offset: `32KiB bootloader`
   - Clock Reference: `12 MHz crystal` (enable "extra low-level configuration options")
   - Communication interface: `USB (on PA11/PA12)`
2. Flash firmware via SD card (easiest) or DFU mode
3. Connect Octopus Pro to Raspberry Pi via USB

📖 **Detailed Guide**: [Flashing Octopus Pro](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Flashing-Octopus-Pro)

**Verification**: 
- Find serial path: `ls -l /dev/serial/by-id/`
- Should see: `usb-Klipper_stm32f446xx_XXXXXXXX-if00`

---

#### Step 7: Flash EBB SB2209 Firmware
**Time: ~45 minutes**

**Note**: Katapult **IS recommended** for SB2209 to enable CAN bus firmware updates.

1. Flash Katapult bootloader to SB2209 (via USB/DFU first)
2. Compile Klipper firmware for SB2209:
   - Micro-controller: `STM32G0B1`
   - Clock Reference: `8 MHz crystal`
   - Communication interface: `CAN bus (on PB0/PB1)`
3. Flash Klipper firmware to SB2209
4. Connect SB2209 to CAN bus network

📖 **Detailed Guide**: [Firmware SB2209](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Firmware-SB2209)

**Verification**: After connecting to CAN bus, query UUID:
```bash
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
```
Should see your SB2209 UUID (e.g., `a863bc1811c2`)

---

### Phase 4: Physical Connections

#### Step 8: Connect Hardware
**Time: ~30 minutes**

1. **Physical connections**:
   - Connect U2C to Raspberry Pi via USB-C
   - Connect Octopus Pro to Raspberry Pi via USB (for mainboard)
   - Connect EBB SB2209 to CAN bus network via U2C:
     - CANH wire from U2C to SB2209
     - CANL wire from U2C to SB2209
   - Ensure proper CAN bus termination (120R at each end)
   - Connect all other printer components (steppers, heaters, sensors, etc.)

2. **Power up sequence**:
   - Power on U2C first
   - Power on Octopus Pro (via USB or main power)
   - Power on EBB SB2209

3. **Verify CAN bus connection**:
   ```bash
   ~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
   ```
   - You should see the CAN UUIDs of connected devices
   - Note the UUID for your EBB SB2209

📖 **Connection Reference**: [Connection Schematics](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Connection-schema)

**Verification**: Both Octopus Pro (via USB) and SB2209 (via CAN) are detected

---

### Phase 5: Klipper Configuration

#### Step 9: Download Configuration Files
**Time: ~10 minutes**

1. **Clone or download this repository**:
   ```bash
   # On your computer
   git clone https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN.git
   ```
   
   Or download as ZIP from GitHub and extract.

2. **Review the configuration files**:
   - `backup/printer.cfg` - Main printer configuration
   - `backup/Macros.cfg` - G-code macros
   - `backup/SB2209.cfg` - Toolhead configuration
   - `backup/steppers.cfg` - Stepper motor configuration
   - `backup/Mainsail.cfg` - Mainsail UI macros
   - `backup/timelaps.cfg` - Timelapse functionality
   - `backup/stealthburner_leds.cfg` - LED control
   - `backup/KAMP_Settings.cfg` - Adaptive meshing settings
   - `backup/moonraker.conf` - Moonraker API configuration

---

#### Step 10: Upload Configuration to Printer
**Time: ~15 minutes**

1. **Connect to your Raspberry Pi via SSH**:
   ```bash
   ssh USERNAME@mainsailos.local
   # or
   ssh USERNAME@IP_ADDRESS
   ```

2. **Upload configuration files**:
   
   **Method A: Via SCP (from your computer)**:
   ```bash
   # From your computer, navigate to the repository folder
   cd Voron-2.4-Otopus-pro-SB2209-U2C-CAN
   
   # Copy all config files
   scp backup/*.cfg USERNAME@mainsailos.local:~/printer_data/config/
   scp backup/moonraker.conf USERNAME@mainsailos.local:~/printer_data/
   
   # Copy KAMP folder if present
   scp -r backup/KAMP USERNAME@mainsailos.local:~/printer_data/config/
   ```
   
   **Method B: Via Mainsail Web Interface**:
   - Navigate to "Machine" → "Config Files"
   - Click "Upload" for each file
   - Upload all `.cfg` files from the `backup/` folder
   - Upload `moonraker.conf` to the root of `printer_data/`

3. **Verify files are uploaded**:
   ```bash
   ls -la ~/printer_data/config/
   ```

---

#### Step 11: Configure Klipper Settings
**Time: ~20 minutes**

1. **Update `printer.cfg` main `[mcu]` section**:
   ```bash
   nano ~/printer_data/config/printer.cfg
   ```
   
   Find the `[mcu]` section and update:
   ```ini
   [mcu]
   serial: /dev/serial/by-id/usb-Klipper_stm32f446xx_YOUR_DEVICE_ID-if00
   restart_method: command
   ```
   
   Replace `YOUR_DEVICE_ID` with your actual Octopus Pro serial path (found in Step 6).

2. **Update `SB2209.cfg`**:
   ```bash
   nano ~/printer_data/config/SB2209.cfg
   ```
   
   Find the `[mcu EBBCan]` section and update:
   ```ini
   [mcu EBBCan]
   canbus_uuid: YOUR_SB2209_UUID
   ```
   
   Replace `YOUR_SB2209_UUID` with your actual SB2209 UUID (found in Step 8).

3. **Review and customize other settings**:
   - Check thermistor types in `[extruder]` and `[heater_bed]` sections
   - Verify Z endstop configuration in `[safe_z_home]`
   - Review probe settings for Voron Tap
   - Check stepper motor directions and limits
   - Verify build volume (300mm for your printer)
   - **CM4 Temperature Fan**: The configuration includes `[temperature_fan CM4]` for monitoring and cooling the Compute Module 4. This is already configured for Raspberry Pad 5 with CM4 setup.

4. **Verify all include paths are correct** in `printer.cfg`:
   ```ini
   [include Macros.cfg]
   [include Mainsail.cfg]
   [include SB2209.cfg]
   [include steppers.cfg]
   [include timelaps.cfg]
   [include stealthburner_leds.cfg]
   [include KAMP/*cfg]
   ```

📖 **Detailed Guide**: [Final Steps for CAN](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Final-steps-for-CAN)

---

#### Step 12: Critical Configuration Fixes
**Time: ~15 minutes**

**⚠️ IMPORTANT**: Before restarting Klipper, fix these critical configuration issues:

1. **Enable Object Processing in Moonraker** (Required for KAMP):
   ```bash
   nano ~/printer_data/moonraker.conf
   ```
   
   Find the `[file_manager]` section and change:
   ```ini
   [file_manager]
   enable_object_processing: True  # Must be True for KAMP!
   ```
   
   Save and restart Moonraker:
   ```bash
   sudo systemctl restart moonraker
   ```

2. **Enable KAMP Features**:
   ```bash
   nano ~/printer_data/config/KAMP/KAMP_Settings.cfg
   ```
   
   Uncomment the KAMP includes you want to use:
   ```ini
   [include ./KAMP/Adaptive_Meshing.cfg]       # Enable adaptive meshing
   [include ./KAMP/Voron_Purge.cfg]            # Enable adaptive Voron logo purging
   # [include ./KAMP/Line_Purge.cfg]           # Alternative: line purge (choose one)
   [include ./KAMP/Smart_Park.cfg]             # Enable Smart Park feature
   ```
   
   **Note**: Set `variable_verbose_enable: False` once KAMP is working to reduce console spam.

3. **Verify PRINT_START Macro** (Critical for KAMP):
   ```bash
   nano ~/printer_data/config/Macros.cfg
   ```
   
   Check your `PRINT_START` macro. It should call `SETUP_KAMP_MESHING` but **NOT** call `BED_MESH_CALIBRATE` directly:
   
   **✅ CORRECT**:
   ```gcode
   SETUP_KAMP_MESHING DISPLAY_PARAMETERS=1 LED_ENABLE=1 FUZZ_ENABLE=1
   # KAMP will automatically create adaptive mesh - don't call BED_MESH_CALIBRATE here
   ```
   
   **❌ WRONG** (remove these lines if present):
   ```gcode
   BED_MESH_CLEAR
   BED_MESH_CALIBRATE  # Remove this - KAMP handles it!
   ```

4. **Add Input Shaper Configuration** (If you have saved values):
   ```bash
   nano ~/printer_data/config/printer.cfg
   ```
   
   Add after `[resonance_tester]` section:
   ```ini
   [input_shaper]
   shaper_type_x = mzv
   shaper_freq_x = 58.8
   shaper_type_y = mzv
   shaper_freq_y = 42.0
   ```
   
   **Note**: If you haven't run input shaper calibration, skip this and run it later.

5. **Uncomment PID Values** (If you have saved values):
   ```bash
   nano ~/printer_data/config/printer.cfg
   ```
   
   Find the `[extruder]` and `[heater_bed]` sections and uncomment PID values if they're commented out:
   ```ini
   [extruder]
   control: pid
   pid_Kp: 39.833
   pid_Ki: 13.976
   pid_Kd: 28.382
   
   [heater_bed]
   control: pid
   pid_kp: 38.385
   pid_ki: 1.662
   pid_kd: 221.675
   ```
   
   **Note**: If you don't have saved PID values, run PID calibration later.

---

#### Step 13: Restart and Verify
**Time: ~10 minutes**

1. **Restart Klipper**:
   ```bash
   sudo systemctl restart klipper
   ```

2. **Check Klipper status**:
   ```bash
   sudo systemctl status klipper
   ```

3. **Check Klipper logs**:
   ```bash
   tail -f ~/printer_data/logs/klippy.log
   ```
   
   Look for:
   - ✅ "mcu 'mcu': Starting serial connect"
   - ✅ "mcu 'EBBCan': Starting CAN connect"
   - ✅ "Printer is ready"
   - ❌ Any error messages (address these before proceeding)

4. **Verify in Mainsail**:
   - Open Mainsail web interface
   - Check that all MCUs are connected (should show "mcu" and "EBBCan")
   - Verify temperature sensors are reading
   - Check that stepper motors are detected

**Verification**: All MCUs connected, no errors in logs, Mainsail shows printer as "Ready"

---

### Phase 6: Additional Features Setup

#### Step 14: Setup KAMP (Klipper Adaptive Meshing & Purging)
**Time: ~30 minutes**

KAMP automatically creates bed meshes only where your print will be, saving time and reducing probe wear.

1. **Configure your slicer** (OrcaSlicer or BambuLab Studio):
   - Set firmware type to **Klipper** (not Marlin)
   - Ensure start G-code calls `PRINT_START` macro
   - **Do NOT** include `BED_MESH_CALIBRATE` in start G-code (KAMP handles this)
   - Enable G-code thumbnails for KlipperScreen (optional)
2. Install KAMP via Moonraker Update Manager or manually
3. Configure KAMP settings
4. Verify object labeling is working in your slicer

📖 **Detailed Guide**: [KAMP Setup](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/KAMP-Setup) - Includes detailed slicer configuration instructions

**Verification**: 
- KAMP creates adaptive meshes when starting prints
- Object labeling verified in sliced G-code files

---

#### Step 15: Setup KlipperScreen (Optional)
**Time: ~30 minutes**

If you have a touchscreen display connected to your Raspberry Pad 5, set up KlipperScreen for local control.

1. Install KlipperScreen via Moonraker Update Manager or KIAUH
2. Configure display settings
3. Customize KlipperScreen interface

📖 **Detailed Guide**: [KlipperScreen Setup](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/KlipperScreen-Setup)

**Verification**: KlipperScreen displays on your touchscreen

---

#### Step 16: Setup Webcam with Crowsnest
**Time: ~20 minutes**

Set up a webcam for monitoring your prints remotely.

1. Connect USB webcam to Raspberry Pad 5
2. Install Crowsnest via Moonraker Update Manager
3. Configure camera settings
4. Add webcam to Mainsail interface

📖 **Detailed Guide**: [Webcam/Crowsnest Setup](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Webcam-Crowsnest-Setup)

**Verification**: Webcam feed visible in Mainsail interface

---

### Phase 7: Initial Calibration & Testing

#### Step 17: Initial Calibration
**Time: ~1-2 hours**

1. **PID Tune Heater Bed**:
   ```gcode
   PID_CALIBRATE HEATER=heater_bed TARGET=100
   ```
   Save the values to your config.

2. **PID Tune Hotend**:
   ```gcode
   PID_CALIBRATE HEATER=extruder TARGET=250
   ```
   Save the values to your config.

3. **Home All Axes**:
   ```gcode
   G28
   ```

4. **Probe Calibration** (Voron Tap):
   ```gcode
   PROBE_CALIBRATE
   ```
   Follow on-screen instructions to set Z-offset.

5. **Quad Gantry Level**:
   ```gcode
   QUAD_GANTRY_LEVEL
   ```

6. **Bed Mesh**:
   ```gcode
   BED_MESH_CALIBRATE
   ```

7. **Test Movement**:
   - Test X, Y, Z movement
   - Test extruder movement
   - Verify endstops work correctly

---

#### Step 18: Backup Your Configuration
**Time: ~10 minutes**

**⚠️ IMPORTANT**: Always backup your working configuration!

1. **Create a backup** of your working configuration:
   ```bash
   # On Raspberry Pi
   cd ~/printer_data/config
   git init
   git add .
   git commit -m "Initial working configuration"
   ```

2. **Or copy to your computer**:
   ```bash
   # From your computer
   scp -r USERNAME@mainsailos.local:~/printer_data/config/* ~/voron-backups/
   ```

📖 **Detailed Guide**: [Backup Best Practices](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Backup-Best-Practices)

---

## ✅ Verification Checklist

Use this checklist to verify your setup is complete:

### Hardware
- [ ] U2C connected to Raspberry Pi via USB-C
- [ ] Octopus Pro connected to Raspberry Pi via USB
- [ ] SB2209 connected to CAN bus (CANH/CANL)
- [ ] 120R jumper removed from U2C v2.1
- [ ] All stepper motors connected
- [ ] All heaters and sensors connected
- [ ] Voron Tap probe connected

### Software
- [ ] MainsailOS installed and accessible
- [ ] CAN network configured (`can0` interface exists)
- [ ] U2C firmware flashed
- [ ] Octopus Pro firmware flashed (USB serial)
- [ ] SB2209 firmware flashed (CAN bus)
- [ ] Katapult installed (optional but recommended)

### Configuration
- [ ] All configuration files uploaded
- [ ] `printer.cfg` updated with correct serial path
- [ ] `SB2209.cfg` updated with correct CAN UUID
- [ ] All include paths correct
- [ ] **`moonraker.conf` has `enable_object_processing: True`** ⚠️ Critical for KAMP!
- [ ] **KAMP includes uncommented in `KAMP_Settings.cfg`** ⚠️ Critical!
- [ ] **`PRINT_START` macro doesn't call `BED_MESH_CALIBRATE` directly** ⚠️ Critical!
- [ ] Input shaper configured (if calibrated)
- [ ] PID values uncommented (if calibrated)
- [ ] Klipper starts without errors
- [ ] All MCUs connected (mcu + EBBCan)

### Additional Features
- [ ] KAMP installed and configured
- [ ] KlipperScreen working (if using touchscreen)
- [ ] Webcam/Crowsnest configured and streaming

### Calibration
- [ ] PID tuned for bed and hotend
- [ ] Z-offset calibrated
- [ ] Quad gantry leveled
- [ ] Bed mesh created (or KAMP adaptive mesh working)
- [ ] All axes home correctly
- [ ] Movement tested in all directions

### Backup
- [ ] Working configuration backed up
- [ ] Backup verified and accessible

---

## 🐛 Troubleshooting

If you encounter issues, check the troubleshooting sections in:

- [README Troubleshooting](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN#troubleshooting)
- Individual wiki pages for specific issues
- [Klipper Documentation](https://www.klipper3d.org/)

### Common Issues

**Octopus Pro not detected**:
- Verify USB connection
- Check serial path: `ls -l /dev/serial/by-id/`
- Verify firmware was flashed correctly

**EBB SB2209 not detected**:
- Verify CAN UUID is correct in `SB2209.cfg`
- Check CAN bus wiring (CANH/CANL)
- Verify U2C is connected and working
- Run: `~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0`

**U2C issues**:
- Check that 120R jumper is removed on U2C v2.1
- Verify U2C firmware is flashed
- Check `can0` interface exists: `ifconfig`

**Connection errors**:
- Verify CAN bus wiring (CANH/CANL)
- Check termination resistors (120R at each end)
- Verify power up sequence

---

## 📚 Additional Resources

- [Voron Design Documentation](https://docs.vorondesign.com)
- [Klipper Documentation](https://www.klipper3d.org/)
- [Mainsail Documentation](https://docs.mainsail.xyz/)
- [BigTreeTech EBB GitHub](https://github.com/bigtreetech/EBB)
- [BigTreeTech U2C GitHub](https://github.com/bigtreetech/U2C)

---

## 🎉 Next Steps

Once your printer is fully configured and calibrated:

1. **Print a test cube** to verify everything works
2. **Fine-tune settings** based on your prints
3. **Explore advanced features**:
   - Input Shaper calibration
   - Pressure Advance tuning
   - Advanced macros
   - Timelapse setup
4. **Join the community**:
   - Voron Discord
   - Reddit r/voroncorexy
   - Voron Users Facebook group

---

**Congratulations!** You've successfully set up your Voron 2.4 R2 with hybrid CAN bus configuration! 🚀

