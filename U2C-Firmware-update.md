# 120 ohm Termination Resistor
The header for the 120R termination resistor is circled in purple
[![301372927-c7044a7f-db00-42a1-b75f-c449c44a13ca.png](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/scaled-1680-/301372927-c7044a7f-db00-42a1-b75f-c449c44a13ca.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/301372927-c7044a7f-db00-42a1-b75f-c449c44a13ca.png)

# Wiring
[![U2C wiring.png](https://wiki.josvisserict.nl/uploads/images/gallery/2023-01/scaled-1680-/u2c-wiring.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2023-01/u2c-wiring.png)

# Bad Firmware
The U2C came stock with bad firmware that would cause flashing problems down the line. This was mainly back in early 2023 so if you have purchased a board _recently_ this may not be an issue, but flashing this firmware can’t hurt anyway and is very simple to do.

I have copied a fixed version of the firmware here, you can download it to your pi by running:
```cd ~/
wget https://github.com/Esoterical/voron_canbus/raw/main/can_adapter/BigTreeTech%20U2C%20v2.1/G0B1_U2C_V2.bin
```
(you can read about the error at https://github.com/Arksine/katapult/issues/44)

If you used the wget link the firmware should now be in your home directory. Press the boot button on the U2C while plugging it in to your Pi to put it into DFU mode.
[![239667458-ad3a5d48-fc30-4dea-9b9e-96fb1eec37e3.png](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/scaled-1680-/239667458-ad3a5d48-fc30-4dea-9b9e-96fb1eec37e3.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/239667458-ad3a5d48-fc30-4dea-9b9e-96fb1eec37e3.png)

Confirm it is connected in DFU mode by running `sudo dfu-util -l`.

If you can see it there then just run this command to flash the fixed firmware to the U2C:

`sudo dfu-util -D ~/G0B1_U2C_V2.bin -a 0 -s 0x08000000:leave`

You may see an “error during download get-status” down the bottom. You can ignore that as long as everything else is successful.

Once flashed, unplug the U2C from the Pi then plug it back in. Run an `ifconfig` and you should see a “can0” interface (assuming you have already set the /etc/network/interfaces.d/can0 file). If so, then congratulations your U2C is succesfully flashed with the fixed firmware.