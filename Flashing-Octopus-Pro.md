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

1. Change directories into the klipper directory via `cd ~/klipper`
2. type `make menuconfig` and adjust things so it looks like the screenshot below
## Klipper USB-CAN-Bridge Config

[![221378034-ac82a51e-6ba7-4288-8186-91a6733dbd2f.png](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/scaled-1680-/221378034-ac82a51e-6ba7-4288-8186-91a6733dbd2f.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/221378034-ac82a51e-6ba7-4288-8186-91a6733dbd2f.png)

3. Exit, saving the changes, then build klipper by typing
```
make clean
make
```

4. **⚠️ CRITICAL STEP**: After flashing the Octopus Pro in DFU mode, you **MUST** connect it via CAN bus (not USB). 
   - Disconnect any USB connection to the Octopus Pro
   - Connect the Octopus Pro to your CAN bus network (via U2C or directly)
   - The CAN network will **ONLY** work when connected via CAN bus after initial flash
   - This is the most common mistake - USB connection will prevent CAN bus from working

5. Find your UUID by running this command:
```
sudo service klipper stop
python3 ~/katapult/scripts/flashtool.py -i can0 -q
```
6. It should return something like:
```
"Detected UUID: XXXXXXXXXX, Application: Katapult"
```
7. Record the UUID. This is YOUR uuid and will be used for the next step and in your cfg files.
8. Now its time to flash klipper via CAN! Run the following command, substituting your uuid:
```
python3 ~/katapult/scripts/flashtool.py -i can0 -u b6d9de35f24f -f ~/klipper/out/klipper.bin
```
9. The Mainboard will be flashed and you should see a message about success, etc. Requery for uuids again via:
```
 python3 ~/katapult/scripts/flashtool.py -i can0 -q
```
but now, notice how it shows **Klipper** for the application! Yay!
10. Restart klipper via
```
sudo service klipper start
```