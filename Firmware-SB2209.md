# 120 ohm Termination Resistor
The header for the 120R termination resistor is circled in purple
![](Pasted%20image%2020240307110406.png)

# DFU mode

1. Add a jumper as shown in the image below so the board can be powered via a USB connection ![image](https://user-images.githubusercontent.com/124253477/226155311-c90b3571-72db-4f77-8b35-5e825cba9937.png)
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


![](Pasted%20image%2020240307110728.png)

2. Exit using `ESC` or `Q`, then confirm with yes (`Y`)

3. build the firmware:
   ```
   make clean
   make      
# Klipper Config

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

# Flashing Klipper

1. Change directories into the klipper directory via `cd ~/klipper`
2. type `make menuconfig` and adjust things so it looks like the screenshot below
![](221349102-cd2f4060-9c29-44aa-b722-9883262b2fc3.png)

3. Exit, saving the changes, then build klipper by typing
```
make clean
make
```

4. Find your UUID by running this command:
```
sudo service klipper stop
python3 ~/katapult/scripts/flashtool.py -i can0 -q
```
5. It should return something like:
```
"Detected UUID: XXXXXXXXXX, Application: Katapult"
```
6. Record the UUID. This is YOUR uuid and will be used for the next step and in your cfg files.
7. Now its time to flash klipper via CAN! Run the following command, substituting your uuid:
```
python3 ~/katapult/scripts/flashtool.py -i can0 -u b6d9de35f24f -f ~/klipper/out/klipper.bin
```
8. The Mainboard will be flashed and you should see a message about success, etc. Requery for uuids again via:
```
 python3 ~/katapult/scripts/flashtool.py -i can0 -q
```
but now, notice how it shows **Klipper** for the application! Yay!
9. Restart klipper via
```
sudo service klipper start
```



# Sample Configuration
A sample configuration file can be found at https://github.com/bigtreetech/EBB/tree/master/EBB%20SB2240_2209%20CAN