![U2C-Octopus-SB2209](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/blob/main/U2C-Octopus-SB2209.jpg)

[Colour connection schema of octopus pro](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/blob/main/octopus%20pro/BIGTREETECH-Octopus-Pro-V1.0-Color-PIN-V3.0.pdf)

## Connection Overview

**⚠️ CRITICAL**: After flashing the Octopus Pro in DFU mode, it **MUST** be connected via CAN bus (not USB).

- The Pi connects to U2C via USB (USB A to USB C cable)
- **U2C connects to Octopus Pro via CAN bus** (CANH/CANL wires) - **NOT USB**
- U2C connects to SB2209 via CAN bus (CANH/CANL wires)
- Ensure proper CAN bus termination (120R resistors at each end)

**Note**: The Octopus Pro should NOT be connected via USB after initial firmware flash. USB connection will prevent the CAN network from working.