So your CAN network is now running and you can see the CAN boards on it, everything is coming up Milhouse.

There are some last things you need to complete before your Klipper (on pi) will talk to the boards though.

# Update Config

You will need to add some settings to your printer.cfg in order for Klipper (on the Pi) to actually talk to your new CAN nodes.

If you are running a dedicated USB Can adapter (like a U2C) then you don't need to do anything for this device, it won't be used/seen in the printer.cfg.

## Configuration for Hybrid Setup (Current Setup)

**This repository uses a Hybrid setup:**
- **Octopus Pro**: USB serial connection (mainboard)
- **SB2209**: CAN bus connection (toolhead)

### Mainboard Configuration (Octopus Pro)

Your main `[mcu]` section should use the USB serial path:

**Example:**
```
[mcu]
serial: /dev/serial/by-id/usb-Klipper_stm32f446xx_XXXXXXXX-if00
restart_method: command
```

Find your serial path by running: `ls -l /dev/serial/by-id/`

### Toolhead Configuration (SB2209)

For your toolhead, you will need to add a new mcu section. Since this is an ["extra" mcu](https://www.klipper3d.org/Config_Reference.html#mcu-my_extra_mcu), you need to give it a name. The name is arbitrary, but keeping it similar to what the manufacturer uses in their sample config files makes it easier later.

1. Find your SB2209 UUID by running:
```
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
```

2. Update the `[mcu EBBCan]` section in `SB2209.cfg` (or create it in `printer.cfg`) with your UUID:

**Example:**
```
[mcu EBBCan]
canbus_uuid: a863bc1811c2
```

3. All pins for the toolhead should be prefixed with the MCU name (e.g., `EBBCan: PD0` for the extruder step pin).

Most toolheads will have a sample.cfg on their github, so it's usually a simple case of copy-pasting the required information from the sample into your own printer.cfg.

---

## Alternative: Full CAN Bus Setup

If you configured the Octopus Pro as a USB-CAN-Bridge (full CAN setup), then your main `[mcu]` section should use:

```
[mcu]
canbus_uuid: YOUR_OCTOPUS_PRO_UUID_HERE
```

Note that the mainboard **must** be simply called `[mcu]`. And also note that there is no `restart_method` or anything else in this section, just the `canbus_uuid`.