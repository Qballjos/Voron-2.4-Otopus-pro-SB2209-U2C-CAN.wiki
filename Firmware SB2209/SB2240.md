1.) After SSH is successfully connected to Raspberry Pi, run cd ~/klipper/
`make menuconfig`

Compile the firmware with the following configuration (if the options below are not available, please update your Klipper source code to the newest version).

[*] Enable extra low-level configuration options  
Micro-controllerArchitecture(STMicroelectronicsSTM32) --->  
Processor model (STM32G0B1) --->

If you do not use CanBoot  
Bootloader offset (No bootloader) --->

If CanBoot is used  
Bootloaderoffset(8KiBbootloader) --->  
ClockReference(8MHzcrystal) --->

If USB communication on Type-C is used  
Communicationinterface(USB(onPA11/PA12)) --->

If CAN-Bus communication is used  
Communicationinterface(CANbus(onPB0/PB1)) --->  
(1000000) CAN bus speed

2.)Press 'q' to exit, and "Yes" when asked to save the configuration.

3.)Run make to compile firmware, "klipper. bin" file will be generated in home/pi/klipper/out folder when make is finished, download it onto your computer using the SSH application.