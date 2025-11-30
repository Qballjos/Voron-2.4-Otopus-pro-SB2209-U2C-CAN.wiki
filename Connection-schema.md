![U2C-Octopus-SB2209](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/blob/main/U2C-Octopus-SB2209.jpg)

[Colour connection schema of octopus pro](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/blob/main/octopus%20pro/BIGTREETECH-Octopus-Pro-V1.0-Color-PIN-V3.0.pdf)

## Connection Overview

**This setup uses a Hybrid approach:**
- The Pi connects to U2C via USB (USB A to USB C cable)
- **The Pi connects to Octopus Pro via USB** (USB A to USB C cable) - for mainboard communication
- U2C connects to SB2209 via CAN bus (CANH/CANL wires) - for toolhead communication
- Ensure proper CAN bus termination (120R resistors at each end of the CAN bus)

**Connection Summary:**
- **Octopus Pro**: USB connection to Raspberry Pi (mainboard)
- **SB2209**: CAN bus connection via U2C (toolhead)
- **U2C**: USB-to-CAN bridge for the toolhead only

**Note**: This hybrid setup uses USB for the mainboard and CAN bus only for the toolhead. This is simpler and works well for most setups.