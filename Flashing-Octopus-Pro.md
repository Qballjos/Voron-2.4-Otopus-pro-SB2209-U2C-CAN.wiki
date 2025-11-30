# 120 ohm Termination Resistor

There is a permanent 120 ohm termination resistor soldered to the board, no need to add a jumper to enable it and also no ability to disable it.

# DFU Mode
To put the octopus into DFU mode you need to put in the boot jumper and press the reset button. The "power over USB" jumper isn't needed if you already have 24v hooked up to the octopus.

[![Scherm­afbeelding 2024-03-07 om 13.38.54.png](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/scaled-1680-/schermafbeelding-2024-03-07-om-13-38-54.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/schermafbeelding-2024-03-07-om-13-38-54.png)

**The BTT Octopus comes in many variations of MCU chip. Make sure you pick the correct config for the MCU chip you have**

---

# Flash Klipper (USB Serial Setup - Current Configuration)

**⚠️ Important**: For USB serial setup, **Katapult is NOT required**. You can flash directly via SD card or DFU mode.

**This setup uses USB serial for the Octopus Pro (not USB-CAN-Bridge). The toolhead (SB2209) uses CAN bus.**

## Step 1: Configure Klipper

1. Change directories into the klipper directory via `cd ~/klipper`
2. Type `make menuconfig` and configure:

**Klipper USB Serial Config (for Hybrid Setup):**
- Micro-controller: `STM32F446`
- Bootloader offset: `32KiB bootloader`
- Clock Reference: `12 MHz crystal` (enable "extra low-level configuration options")
- Communication interface: `USB (on PA11/PA12)`

3. Exit, saving the changes, then build klipper by typing:
```
make clean
make
```

## Step 2: Flash the Octopus Pro

Choose one of the following methods:

### Method A: SD Card (Easiest - Recommended)

1. Copy the generated `klipper.bin` file from `~/klipper/out/klipper.bin` to an SD card
2. Rename it to `firmware.bin` on the SD card
3. Insert the SD card into the Octopus Pro
4. Power on or restart the board
5. The firmware will flash automatically (LED will blink during flashing)

### Method B: DFU Mode

1. Put the Octopus Pro in DFU mode (boot jumper + reset button)
2. Verify DFU mode via `lsusb` command:
   ```
   Bus 001 Device 005: ID 0483:df11 STMicroelectronics STM Device in DFU Mode
   ```
3. Flash using one of these methods:
   - **Option 1**: `make flash FLASH_DEVICE=0483:df11` (replace with your device ID)
   - **Option 2**: Use STM32CubeProgrammer GUI
   - **Option 3**: Use `dfu-util`:
     ```
     sudo dfu-util -a 0 -D ~/klipper/out/klipper.bin --dfuse-address 0x08008000:leave -d 0483:df11
     ```

## Step 3: Connect and Configure

1. **Connection**: After flashing, connect the Octopus Pro via **USB** to your Raspberry Pi
   - This hybrid setup uses USB for the mainboard
   - The SB2209 toolhead will use CAN bus (configured separately)

2. Find your serial path by running:
   ```
   ls -l /dev/serial/by-id/
   ```
   Look for a device like: `usb-Klipper_stm32f446xx_XXXXXXXX-if00`

3. **Update your `printer.cfg`**:
   - In the `[mcu]` section, set the `serial:` path to the one you found above
   - Example: `serial: /dev/serial/by-id/usb-Klipper_stm32f446xx_XXXXXXXX-if00`
   - Keep `restart_method: command`

4. Restart klipper via:
   ```
   sudo service klipper start
   ```

---

## Alternative: USB-CAN-Bridge Setup (Full CAN Bus)

If you prefer to use CAN bus for the Octopus Pro as well (full CAN setup), **then Katapult IS required**:

### Step 1: Flash Katapult Bootloader

1. Install Katapult (if not already installed):
   ```
   cd ~
   git clone https://github.com/Arksine/katapult
   ```

2. Go into your Katapult directory and start the config:
   ```
   cd katapult
   make menuconfig
   ```

3. Configure Katapult for USB-CAN-Bridge:
   - Micro-controller: `STM32F446`
   - Bootloader offset: `32KiB bootloader`
   - Clock Reference: `12 MHz crystal`
   - Communication interface: `CAN bus (on PB12/PB13)` or `USB-CAN-Bridge`

4. Exit, saving the changes, then build:
   ```
   make clean
   make
   ```

5. Put the Octopus Pro in DFU mode and verify:
   ```
   lsusb
   ```
   Should show: `ID 0483:df11 STMicroelectronics STM Device in DFU Mode`

6. Flash Katapult:
   ```
   sudo dfu-util -a 0 -D ~/katapult/out/katapult.bin --dfuse-address 0x08000000:force:mass-erase:leave -d 0483:df11
   ```

### Step 2: Flash Klipper via CAN Bus

1. Configure Klipper as USB-CAN-Bridge in menuconfig (instead of USB)
2. Build Klipper: `make clean && make`
3. Connect the Octopus Pro via CAN bus (not USB)
4. Find your UUID by running:
   ```
   sudo service klipper stop
   python3 ~/katapult/scripts/flashtool.py -i can0 -q
   ```
5. Flash Klipper via CAN using the UUID:
   ```
   python3 ~/katapult/scripts/flashtool.py -i can0 -u YOUR_UUID -f ~/klipper/out/klipper.bin
   ```
6. Update `printer.cfg` to use `canbus_uuid:` instead of `serial:`

**Note**: The current configuration files in this repository use the hybrid setup (USB for mainboard, CAN for toolhead). Katapult is only needed for the SB2209 toolhead in this setup.