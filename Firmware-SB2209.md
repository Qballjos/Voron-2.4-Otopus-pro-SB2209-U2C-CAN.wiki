# 120 ohm Termination Resistor
The header for the 120R termination resistor is circled in purple

[![301382994-2eddc105-c64f-4d00-9b8d-6f0ba0c23a82.png](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/scaled-1680-/301382994-2eddc105-c64f-4d00-9b8d-6f0ba0c23a82.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/301382994-2eddc105-c64f-4d00-9b8d-6f0ba0c23a82.png)

# DFU mode

Add a jumper as shown in the image below so the board can be powered via a USB connection
[![226155311-c90b3571-72db-4f77-8b35-5e825cba9937.png](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/scaled-1680-/226155311-c90b3571-72db-4f77-8b35-5e825cba9937.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/226155311-c90b3571-72db-4f77-8b35-5e825cba9937.png)
2. Connect your device to your Pi via USB
3. 1. Press and hold the `RESET` and `BOOT` buttons down (button locations shown in step 1)
    a. Release `RESET` button
    b. Release `BOOT` button
4. The device should now be in DFU mode. Verify this via the `lsusb` command, which should look something like this: 
``` 
Bus 001 Device 005: ID 0483:df11 STMicroelectronics STM Device in DFU Mode
```

*If this doesn't work try dubbel pressing the reset button*
# Flashing Katapult

1. Go into your Katapult directory and start the config.
   ```
   cd katapult
   make menuconfig  
   ```
[![228764307-36da2c3a-393d-43d9-b370-4eb31d231c27.png](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/scaled-1680-/228764307-36da2c3a-393d-43d9-b370-4eb31d231c27.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/228764307-36da2c3a-393d-43d9-b370-4eb31d231c27.png)
2. Exit using `ESC` or `Q`, then confirm with yes (`Y`)

3. build the firmware:
   ```
   make clean
   make      

4. with the SB2209 in DFU mode, Verify this via the `lsusb` command, which should look something like this:
```
Bus 001 Device 005: ID 0483:df11 STMicroelectronics STM Device in DFU Mode
```

5. Record the device ID (the part after `ID` above, but yours may be different)
   
6. Run the following command to erase and flash the EBB with Katapult (again, VERIFY your device ID. The ID is at the end of the command below):

```
sudo dfu-util -a 0 -D ~/katapult/out/katapult.bin --dfuse-address 0x08000000:force:mass-erase:leave -d 0483:df11
```

7. The board will now be flashed. It will look similar to what is shown below. NOTE: If you see any mention of an error after the `File downloaded successfully` message, it can be ignored.

# Flashing Klipper

1. Change directories into the klipper directory via `cd ~/klipper`
2. type `make menuconfig` and adjust things so it looks like the screenshot below
[![221349102-cd2f4060-9c29-44aa-b722-9883262b2fc3.png](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/scaled-1680-/221349102-cd2f4060-9c29-44aa-b722-9883262b2fc3.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/221349102-cd2f4060-9c29-44aa-b722-9883262b2fc3.png)

4. Exit, saving the changes, then build klipper by typing
```
make clean
make
```

4. **⚠️ CRITICAL**: After flashing Katapult via USB/DFU, connect the SB2209 via CAN bus (not USB).
   - Disconnect any USB connection to the SB2209
   - Connect the SB2209 to your CAN bus network
   - The CAN network will only work when connected via CAN bus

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
9. The SB2209 will be flashed and you should see a message about success, etc. Requery for uuids again via:
```
 python3 ~/katapult/scripts/flashtool.py -i can0 -q
```
but now, notice how it shows **Klipper** for the application! Yay!
10. Restart klipper via
```
sudo service klipper start
```



# Sample Configuration
A sample configuration file can be found at https://github.com/bigtreetech/EBB/tree/master/EBB%20SB2240_2209%20CAN