If you use systemd-networkd

check >[systemd-networkd](https://maz0r.github.io/klipper_canbus/extras/systemd-networkd.html)< 

### U2C
Flash the lastets firmware on your U2C from [bigtreetech](https://github.com/bigtreetech/U2C/blob/master/firmware/U2C_V2_STM32G0B1.bin) with [STM32Cubeprogrammer](https://www.st.com/en/development-tools/stm32cubeprog.html)

Press the button on your U2C when connecting it to your computer to set it in DFU mode.
Open STM32Cubprogrammer and click the connect button.

Select full erase and then select the downloaded firmware file Start programming.

when completed disconnect the U2C from your system en connect it to you klipper system.

SSH in to your pi running klipper.

create a CAN interface:

sudo nano `/etc/network/interfaces.d/can0`

add the following:
```
allow-hotplug can0
iface can0 can static
 bitrate 500000
 up ifconfig $IFACE txqueuelen 256
 pre-up ip link set can0 type can bitrate 500000
 pre-up ip link set can0 txqueuelen 256
```
and press Ctrl+X to save.
you can now reboot the pi with sudo reboot

Once the pi has rebooted you can run the `ip -s link show can0` command to check your network status.

The key thing to note is that the network is UP for now.

### Create Canboot firmware for EBB36
Generate the CANboot firmware file

1. clone the CanBoot repository to your pi  
`cd ~/`  
`git clone https://github.com/Arksine/CanBoot`  

2. run the following  
`cd CanBoot`  
`make menuconfig`  

3. Configure your makefile for the EBB 36 / 42 v1.1/v1.2 with STM32G0B1  
![ebb36-42_v1 1_make](https://user-images.githubusercontent.com/1911646/215279848-6f03c628-66c8-45d9-9d3e-7e5d7d393e03.png)  
Exit using ESC or Q, confirm with yes(Y)

4. Build the firmware  
`make clean`  
`make`  
![g0b1_canboot_make](https://user-images.githubusercontent.com/1911646/215279873-55809f8c-138a-4ae0-8959-9a596449b5a5.png)

### Flashing Canboot firmware on EBB36

1. Add the 5v jumper to the pins highlighted below.  
![ebb36_v1 1_reset](https://user-images.githubusercontent.com/1911646/215280222-92c3123a-b94d-4cf1-8456-4b16a9c222b9.png)

2. Connect your device to your PI via USB

3. Hold the RESET button and BOOT shown above
* Release reset
* Release boot

4. Verify the device is in bootloader moad by using `lsusb`  
* you should see something like  
`Bus 001 Device 005: ID 0483:df11 STMicroelectronics STM Device in DFU Mode`  

5. Flash the canboot bootloader to the board YOUR DeviceID (0483:df11) may be different CHECK IT! (see step 2)  

6. ERASE AND FLASH THE CANBOOT FIRMWARE  
`sudo dfu-util -a 0 -D ~/CanBoot/out/canboot.bin --dfuse-address 0x08000000:force:mass-erase:leave -d 0483:df11`  
![canboot_bootloader_flash](https://user-images.githubusercontent.com/1911646/215281769-e5eb7282-68cb-4414-bebc-752703ece8e6.png)

> NOTE: If you see an error after the above, don’t worry its fine, provided you have the “File Downloaded Sucessfully” and text above

### Making Klipper Firmware for EBB36

1. Power off the Board, and insert the CANBUS cable

2. Wait for the device to boot and ensure your CAN0 network is up and you can see the device  
`~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0`  
**OR**  
`~/CanBoot/scripts/flash_can.py -i can0 -q`  
You should see something like  
`"Found canbus_uuid=XXXXXXXXXX, Application: CanBoot"`  

3. Assuming the above gave you a UUID you can now flash Klipper to your board via CanBoot…  
`cd ~/klipper`  
`make menuconfig`  

Enable low level configuratation set the following.  
![g0b1_klipper_make](https://user-images.githubusercontent.com/1911646/215310365-3e9f7466-6ab2-46ff-97ae-ea239021f9c8.png)  

Hit Q to exit and select Y to save changes.  

`make clean`  
`make`  

### Flashing Klipper firmware on EBB36

`python3 ~/CanBoot/scripts/flash_can.py -i can0 -f ~/klipper/out/klipper.bin -u MYUUID`  
![canboot_flash](https://user-images.githubusercontent.com/1911646/215310453-97444346-3df3-4b57-9170-f2cf292b5fda.png)  

If all is well you now have a klipper firmware on your SHT.

To verify this you can query the canbus uuid with  
`~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0`  

You should see something like  
`"Found canbus_uuid=XXXXXXXXXX, Application: Klipper"`  

> The ebb36.cfg can be found in the klipper folder

### Wiring the U2C an EBB36 for CAN

_**Pay attention to the pinout for power and communications!!! **_
![ebb36 wiring](https://user-images.githubusercontent.com/1911646/215311009-5111cb71-326f-4e28-ba19-f4d0e6dcfa3c.png)
![U2C wiring](https://user-images.githubusercontent.com/1911646/215311011-03679f55-7ac7-4bd1-91dd-3a2dbeaeebae.png)





