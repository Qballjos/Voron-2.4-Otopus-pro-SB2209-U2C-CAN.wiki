# KlipperScreen Setup for Raspberry Pad 5

KlipperScreen provides a touchscreen interface for your 3D printer, allowing you to control your printer directly from the Raspberry Pad 5's display.

## What is KlipperScreen?

**KlipperScreen** is a touchscreen GUI for Klipper that provides:
- Touchscreen control of your printer
- Real-time status monitoring
- Print control (start, pause, cancel)
- Temperature and speed adjustments
- File browser for selecting prints
- Works with various display types (DSI, HDMI, SPI)

## Prerequisites

- MainsailOS or compatible Klipper setup
- Raspberry Pad 5 with CM4
- Display connected to Raspberry Pad 5 (DSI, HDMI, or compatible)
- Touchscreen support (if using touchscreen)

## Installation

### Method 1: Via Moonraker Update Manager (Recommended)

1. **Add KlipperScreen to Moonraker Update Manager**:
   - Edit `moonraker.conf`:
     ```bash
     nano ~/printer_data/moonraker.conf
     ```
   
   - Add the following section (if not already present):
     ```ini
     [update_manager KlipperScreen]
     type: git_repo
     path: ~/KlipperScreen
     origin: https://github.com/KlipperScreen/KlipperScreen.git
     virtualenv: ~/.KlipperScreen-env
     requirements: scripts/KlipperScreen-requirements.txt
     system_dependencies: scripts/system-dependencies.json
     managed_services: KlipperScreen
     ```
   
   - Save and exit (`Ctrl+X`, `Y`, `Enter`)

2. **Install via Mainsail Update Manager**:
   - Open Mainsail web interface
   - Navigate to **Machine** → **Update Manager**
   - Click the **refresh** button
   - Find **KlipperScreen** in the list
   - Click **Update** to install

3. **Or install via KIAUH** (Klipper Installation and Update Helper):
   ```bash
   cd ~
   git clone https://github.com/th33xitus/kiauh.git
   cd kiauh
   ./kiauh.sh
   ```
   - Select option to install KlipperScreen
   - Follow the prompts

### Method 2: Manual Installation

1. **Clone the repository**:
   ```bash
   cd ~
   git clone https://github.com/KlipperScreen/KlipperScreen.git
   ```

2. **Install dependencies**:
   ```bash
   cd KlipperScreen
   ./scripts/KlipperScreen-install.sh
   ```

## Configuration

### Step 1: Enable Display on Raspberry Pad 5

**For Raspberry Pad 5 with DSI Display**:

1. **Enable DSI interface** (if not already enabled):
   ```bash
   sudo nano /boot/firmware/config.txt
   # Or for older systems: /boot/config.txt
   ```

2. **Add or verify DSI configuration**:
   ```ini
   # Enable DSI display
   dtoverlay=vc4-kms-v3d
   ```

3. **Download DSI driver** (if needed):
   ```bash
   sudo wget https://datasheets.raspberrypi.com/cmio/dt-blob-disp1-cam1.bin -O /boot/firmware/dt-blob.bin
   # Or for older systems: /boot/dt-blob.bin
   ```

4. **Reboot**:
   ```bash
   sudo reboot
   ```

### Step 2: Configure KlipperScreen

1. **Edit KlipperScreen configuration**:
   ```bash
   nano ~/printer_data/config/KlipperScreen.conf
   ```
   
   **Note**: The configuration file should be `KlipperScreen.conf` (not `.cfg`) and located in `~/printer_data/config/`

2. **Basic configuration** (example):
   ```ini
   [main]
   printer_name: Voron 2.4
   use_dpms: False
   show_heater_power: True
   print_sort_dir: date_desc
   theme: material-dark
   
   # Display settings
   screen_blanking: "screen_off"
   screen_blanking_timeout: 300
   
   # Screen rotation (if needed: 0, 90, 180, 270)
   # screen_rotation: 0
   
   [preheat PLA]
   extruder: 220
   heater_bed: 60
   
   [preheat ABS]
   extruder: 250
   heater_bed: 100
   
   [preheat PETG]
   extruder: 240
   heater_bed: 80
   ```

3. **For Raspberry Pad 5 with webcam integration**:
   ```ini
   [main]
   printer_name: Voron 2.4
   use_dpms: False
   show_heater_power: True
   print_sort_dir: date_desc
   theme: material-dark
   
   # Webcam integration (if using Crowsnest)
   [printer _PRINTER_]
   camera_url: http://127.0.0.1/webcam/?action=stream
   ```
   
   **Note**: 
   - Replace `_PRINTER_` with your actual printer name, or use the default printer name
   - The camera URL should match your Crowsnest webcam configuration
   - Use `127.0.0.1` (localhost) for local access, or your printer's IP address
   - Some KlipperScreen versions may require absolute URLs instead of relative paths

### Step 3: Start KlipperScreen Service

1. **Enable and start KlipperScreen**:
   ```bash
   sudo systemctl enable KlipperScreen
   sudo systemctl start KlipperScreen
   ```

2. **Check status**:
   ```bash
   sudo systemctl status KlipperScreen
   ```

3. **View logs** (if issues):
   ```bash
   journalctl -u KlipperScreen -f
   ```

## Display Configuration

### DSI Display (Raspberry Pad 5 Built-in)

The Raspberry Pad 5 typically has a built-in DSI display. Ensure:

1. **DSI is enabled** in `/boot/firmware/config.txt` (or `/boot/config.txt`)
2. **Display driver is installed** (dt-blob.bin)
3. **KlipperScreen detects the display** automatically

### HDMI Display

If using an external HDMI display:

1. **Connect HDMI cable** to Raspberry Pad 5
2. **KlipperScreen should detect** it automatically
3. **Configure in KlipperScreen.cfg** if needed:
   ```ini
   [main]
   display: hdmi
   ```

### Touchscreen Calibration

If touchscreen isn't working correctly:

1. **Install calibration tool**:
   ```bash
   sudo apt update
   sudo apt install xinput-calibrator
   ```

2. **Run calibration**:
   ```bash
   xinput_calibrator
   ```

3. **Follow on-screen instructions** to calibrate

4. **Save calibration** (if prompted, save to `/etc/X11/xorg.conf.d/99-calibration.conf`)

### Screen Rotation

If your display is rotated incorrectly:

1. **Edit KlipperScreen configuration**:
   ```bash
   nano ~/printer_data/config/KlipperScreen.conf
   ```

2. **Add screen rotation**:
   ```ini
   [main]
   screen_rotation: 90  # Options: 0, 90, 180, 270
   ```

3. **Or use kernel parameter** (alternative method):
   - Edit `/boot/firmware/cmdline.txt` (or `/boot/cmdline.txt`):
     ```bash
     sudo nano /boot/firmware/cmdline.txt
     ```
   - Add: `video=DSI-1:1920x1080M@60,rotate=90` (adjust as needed)
   - Reboot

4. **Restart KlipperScreen**:
   ```bash
   sudo systemctl restart KlipperScreen
   ```

## Customization

### Themes

KlipperScreen supports themes. Available themes:
- `material-dark` (default dark theme)
- `material-light` (light theme)
- Custom themes

To change theme:
```ini
[main]
theme: material-dark
```

### Custom Panels

You can customize the panels shown on KlipperScreen by editing `KlipperScreen.cfg`:

```ini
[main]
default_printer: _PRINTER_
```

### Temperature Presets

Add custom temperature presets:

```ini
[preheat PLA]
extruder: 220
heater_bed: 60

[preheat ABS]
extruder: 250
heater_bed: 100

[preheat PETG]
extruder: 240
heater_bed: 80

[preheat TPU]
extruder: 230
heater_bed: 50
```

## Troubleshooting

### Display Not Working

1. **Check DSI/HDMI connection**: Ensure display is properly connected
2. **Check display is enabled**: Verify `/boot/firmware/config.txt` settings
3. **Check KlipperScreen service**: `sudo systemctl status KlipperScreen`
4. **Check logs**: `journalctl -u KlipperScreen -n 50`

### Touchscreen Not Responding

1. **Check touchscreen is detected**:
   ```bash
   xinput list
   ```

2. **Calibrate touchscreen** (see Touchscreen Calibration above)

3. **Check permissions**: Ensure user has access to input devices

### KlipperScreen Not Starting

1. **Check service status**:
   ```bash
   sudo systemctl status KlipperScreen
   ```

2. **Check logs**:
   ```bash
   journalctl -u KlipperScreen -n 100
   ```

3. **Reinstall if needed**:
   ```bash
   cd ~/KlipperScreen
   ./scripts/KlipperScreen-install.sh
   ```

### Display Shows Wrong Resolution

1. **Set resolution in config.txt**:
   ```ini
   # In /boot/firmware/config.txt or /boot/config.txt
   hdmi_group=2
   hdmi_mode=87
   hdmi_cvt=1920 1080 60 6 0 0 0
   ```

2. **Or let KlipperScreen auto-detect** (recommended)

### Update KlipperScreen

If installed via Update Manager:
- Go to Mainsail → Machine → Update Manager
- Click refresh
- Update **KlipperScreen**

If installed manually:
```bash
cd ~/KlipperScreen
git pull
./scripts/KlipperScreen-install.sh
```

## BigTreeTech Raspberry Pad 5 Specific Notes

- **Built-in Display**: The Raspberry Pad 5 typically has a built-in DSI display that should work automatically
- **Touchscreen**: Ensure touchscreen drivers are properly installed
- **Display Driver**: May need to download dt-blob.bin for DSI display (see Step 1)
- **Alternative Repository**: BigTreeTech may provide a modified KlipperScreen - check their GitHub if you encounter issues

## Best Practices

1. **Use Update Manager** for easy installation and updates
2. **Configuration file location**: `~/printer_data/config/KlipperScreen.conf` (not `.cfg`)
3. **Screen rotation**: Use `screen_rotation` in config file for software rotation
4. **Webcam URLs**: Use absolute URLs (with IP address) for KlipperScreen compatibility
5. **Theme selection**: Choose a theme that works well with your display
6. **Regular updates**: Keep KlipperScreen updated via Update Manager

## Additional Resources

- [KlipperScreen GitHub](https://github.com/KlipperScreen/KlipperScreen)
- [KlipperScreen Documentation](https://klipperscreen.readthedocs.io/)
- [KlipperScreen Configuration Guide](https://klipperscreen.readthedocs.io/en/latest/Configuration/)
- [BigTreeTech Raspberry Pad 5 Manual](https://github.com/bigtreetech/Raspberry-Pad)

---

**Next Step**: After setting up KlipperScreen, proceed to [Webcam/Crowsnest Setup](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Webcam-Crowsnest-Setup).

