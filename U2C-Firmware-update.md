# 120 ohm Termination Resistor

**⚠️ IMPORTANT for U2C v2.1**: For this setup (Octopus Pro + EBB SB2209), you need to **REMOVE the 120R jumper** (not add it). The U2C should NOT have the 120R jumper installed.

The header for the 120R termination resistor is circled in purple:
[![301372927-c7044a7f-db00-42a1-b75f-c449c44a13ca.png](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/scaled-1680-/301372927-c7044a7f-db00-42a1-b75f-c449c44a13ca.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/301372927-c7044a7f-db00-42a1-b75f-c449c44a13ca.png)

**Remove the jumper before connecting to the CAN bus network.**

# Wiring
[![U2C wiring.png](https://wiki.josvisserict.nl/uploads/images/gallery/2023-01/scaled-1680-/u2c-wiring.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2023-01/u2c-wiring.png)

# Firmware Update

The U2C came stock with bad firmware that would cause flashing problems down the line. While newer boards may come with the fixed firmware, flashing the updated firmware is recommended and very simple to do. This ensures you have the latest version with all bug fixes.

(You can read about the original error at https://github.com/Arksine/katapult/issues/44)

## Download Firmware

You have two options:

**Option A: Use firmware from this repository (Recommended)**
- The firmware file `U2C_V2_STM32G0B1.bin` is available in the `u2c/` folder
- Clone or download this repository and copy the file to your Raspberry Pi
- Or download directly:
  ```bash
  cd ~
  wget https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/raw/main/u2c/U2C_V2_STM32G0B1.bin
  ```

**Option B: Download from external source**
```bash
cd ~
wget https://github.com/Esoterical/voron_canbus/raw/main/can_adapter/BigTreeTech%20U2C%20v2.1/G0B1_U2C_V2.bin
```

## Flash the Firmware

1. **Put U2C into DFU mode**:
   - Press and hold the **Boot button** on the U2C
   - While holding Boot, connect the U2C to your Raspberry Pi via USB-C cable
   - Release the Boot button
   - The U2C should now be in DFU mode

   [![239667458-ad3a5d48-fc30-4dea-9b9e-96fb1eec37e3.png](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/scaled-1680-/239667458-ad3a5d48-fc30-4dea-9b9e-96fb1eec37e3.png)](https://wiki.josvisserict.nl/uploads/images/gallery/2024-03/239667458-ad3a5d48-fc30-4dea-9b9e-96fb1eec37e3.png)

2. **Verify DFU mode**:
   ```bash
   sudo dfu-util -l
   ```
   You should see an STM32 device listed.

3. **Flash the firmware**:
   
   If you used Option A (repository firmware):
   ```bash
   sudo dfu-util -D ~/U2C_V2_STM32G0B1.bin -a 0 -s 0x08000000:leave
   ```
   
   If you used Option B (external firmware):
   ```bash
   sudo dfu-util -D ~/G0B1_U2C_V2.bin -a 0 -s 0x08000000:leave
   ```

4. **Note**: You may see an "error during download get-status" message at the bottom. You can ignore this as long as everything else appears successful.

5. **Complete the flash**:
   - Unplug the U2C from the Pi
   - Plug it back in (normal mode, not DFU mode)

6. **Verify the U2C is working**:
   - After setting up the CAN network (see [Setup-CAN-network](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Setup-CAN-network)), run:
     ```bash
     ifconfig
     ```
   - You should see a `can0` interface listed (assuming you have already configured `/etc/network/interfaces.d/can0`)
   - If you see `can0`, then congratulations! Your U2C is successfully flashed with the fixed firmware.