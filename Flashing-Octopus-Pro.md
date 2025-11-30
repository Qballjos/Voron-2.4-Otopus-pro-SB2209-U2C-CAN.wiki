# 120 ohm Termination Resistor

There is a permanent 120 ohm termination resistor soldered to the board, no need to add a jumper to enable it and also no ability to disable it.

# DFU Mode
To put the octopus into DFU mode you need to put in the boot jumper and press the reset button. The “power over USB” jumper isn’t needed if you already have 24v hooked up to the octopus.

[![Scherm­afbeelding 2024-03-07 om 13.38.54.png](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/scaled-1680-/schermafbeelding-2024-03-07-om-13-38-54.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/schermafbeelding-2024-03-07-om-13-38-54.png)

**The BTT Octopus comes in many variations of MCU chip. Make sure you pick the correct config for the MCU chip you have**



# Flash Katapult

1. Go into your Katapult directory and start the config.
```
cd katapult
make menuconfig
```

## Katapult Config

[![286884842-673ce3c6-5bd7-48a8-bcd4-99aeefb0f0a2.png](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/scaled-1680-/286884842-673ce3c6-5bd7-48a8-bcd4-99aeefb0f0a2.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/286884842-673ce3c6-5bd7-48a8-bcd4-99aeefb0f0a2.png)

2. Exit using `ESC` or `Q`, then confirm with yes (`Y`)
3. build the firmware:

```
make clean
make
```

4. with the Octopus pro in DFU mode, Verify this via the `lsusb` command, which should look something like this:

```
Bus 001 Device 005: ID 0483:df11 STMicroelectronics STM Device in DFU Mode
```

5. Record the device ID (the part after `ID` above, but yours may be different)
   
6. Run the following command to erase and flash the EBB with Katapult (again, VERIFY your device ID. The ID is at the end of the command below):

```
sudo dfu-util -a 0 -D ~/katapult/out/katapult.bin --dfuse-address 0x08000000:force:mass-erase:leave -d 0483:df11
```

7. The board will now be flashed. It will look similar to what is shown below. NOTE: If you see any mention of an error after the `File downloaded successfully` message, it can be ignored.



# Flash Klipper

**Note**: This setup uses USB serial for the Octopus Pro (not USB-CAN-Bridge). The toolhead (SB2209) uses CAN bus.

1. Change directories into the klipper directory via `cd ~/klipper`
2. type `make menuconfig` and adjust things so it looks like the screenshot below
## Klipper USB Serial Config (for Hybrid Setup)

**For this hybrid setup, configure:**
- Micro-controller: `STM32F446`
- Bootloader offset: `32KiB bootloader`
- Clock Reference: `12 MHz crystal` (enable "extra low-level configuration options")
- Communication interface: `USB (on PA11/PA12)`

**Note**: If you want full CAN bus setup (USB-CAN-Bridge), use the USB-CAN-Bridge config instead.

3. Exit, saving the changes, then build klipper by typing
```
make clean
make
```

4. **Connection**: After flashing, connect the Octopus Pro via **USB** to your Raspberry Pi
   - This hybrid setup uses USB for the mainboard
   - The SB2209 toolhead will use CAN bus (configured separately)

5. Find your serial path by running:
```
ls -l /dev/serial/by-id/
```
Look for a device like: `usb-Klipper_stm32f446xx_XXXXXXXX-if00`

6. **Update your `printer.cfg`**:
   - In the `[mcu]` section, set the `serial:` path to the one you found above
   - Example: `serial: /dev/serial/by-id/usb-Klipper_stm32f446xx_XXXXXXXX-if00`
   - Keep `restart_method: command`

7. Restart klipper via
```
sudo service klipper start
```

---

## Alternative: USB-CAN-Bridge Setup (Full CAN Bus)

If you prefer to use CAN bus for the Octopus Pro as well (full CAN setup), you would:

1. Configure as USB-CAN-Bridge in menuconfig (instead of USB)
2. Flash Katapult first (as shown above)
3. Connect via CAN bus after flashing (not USB)
4. Find your UUID by running:
```
sudo service klipper stop
python3 ~/katapult/scripts/flashtool.py -i can0 -q
```
5. Flash Klipper via CAN using the UUID
6. Update `printer.cfg` to use `canbus_uuid:` instead of `serial:`

**Note**: The current configuration files in this repository use the hybrid setup (USB for mainboard, CAN for toolhead).