<p class="callout info">WARNING: Do not leave HE0 or HE1 connected.
There have been reports of Octopus boards coming preloaded with a firmware that turns on all heaters and fans as soon as you power up the board. As a result, we recommend leaving the heaters disconnected until after loading the klipper firmware</p>
The firmware update process for both Octopus and Octopus Pro is the same so the guides have been combined.

### Prerequisites
* Klipper must be installed onto the Raspberry Pi
* It is desirable, though not strictly necessary to have a small sdcard available
* Even if you intend to power your Pi with the Octopus, during this flashing process, you will find it far more convenient to power your Pi from some other source, such as a regular * USB power supply
* Voron Design recommends using USB to control the Octopus, which simply requires connecting a USB-A to USB-C cable between the Octopus and Pi. If you prefer a UART connection, please consult the [BigTreeTech documentation](https://github.com/bigtreetech/BIGTREETECH-OCTOPUS-V1.0/tree/master/Octopus%20works%20on%20Voron%20v2.4/Firmware/Klipper) for the necessary configuration adjustments

### Build Firmware Image
* Login to the Raspberry Pi
* Run the following:
```
 sudo apt install make
 cd ~/klipper
 make clean
 make menuconfig
```
* In the menu structure there are a number of items to be selected.
1. Select “Enable extra low-level configuration options”
2. Set the micro-controller architecture is set to `STMicroelectronics STM32`
3. Set the Processor model to `STM32F446` or `STM32F429` (Depends on the MCU of your motherboard)
4. Set the Bootloader offset to `32KiB bootloader`
5. Set the Clock Reference to `12 MHz crystal(for STM32F446)` or `8 MHz crystal (for STM32F429`)
6. Set the Communication interface to USB (on `PA11/PA12`) (note: see [BigTreeTech documentation ](https://github.com/bigtreetech/BIGTREETECH-OCTOPUS-V1.0/tree/master/Octopus%20works%20on%20Voron%20v2.4/Firmware/Klipper)if you intend to use UART rather than USB)
* Once the configuration is selected, press q to exit, and “Yes” when asked to save the configuration.
* Run the command `make`
* The make command, when completed, creates a firmware file klipper.bin which is stored in the folder `/home/pi/klipper/out`.

### DFU FIRMWARE INSTALL
* Requires a USB connection
* Requires the installation of an extra jumper on the Octopus
* Does NOT require an sdcard


1. Power off Octopus
2. Install the BOOT0 jumper
3. Connect Octopus & Pi via USB-C
4. Power on Octopus
5. From your ssh session, run `cd ~/klipper` to make sure you are in the correct directory
6. Run `lsusb`. and find the ID of the dfu device. The device is typically named STM Device in DFU mode.
7. If you do not see a DFU device in the list, press the reset button next to the USB connector and run `lsusb` again.
8. Run `make flash FLASH_DEVICE=1234:5678` replace `1234:5678` with the ID from the previous step. Note that the ID is in hexadecimal, it only contains the numbers 0-9 and letters A-F.
9. Power off the Octopus
10. Remove the jumper from BOOT0 and 3.3V
11. Power on the Octopus
12. You can confirm that the flash was successful by running `ls /dev/serial/by-id`. If the flash was successful, this should now show a klipper device.