# Webcam Setup with Crowsnest

Crowsnest is the recommended webcam streaming solution for Klipper/Mainsail. It replaces the older mjpg-streamer and provides better performance and features.

## What is Crowsnest?

**Crowsnest** is a webcam streaming service that provides:
- Multiple camera support
- Automatic camera detection
- WebRTC, MJPG, and snapshot support
- RTSP streaming (optional)
- Better performance than mjpg-streamer
- Easy configuration via config file

## Prerequisites

- MainsailOS or compatible Klipper setup
- USB webcam (or compatible camera)
- Raspberry Pad 5 with CM4 (or compatible Raspberry Pi)

## Installation

### Method 1: Via Moonraker Update Manager (Recommended)

1. **Add Crowsnest to Moonraker Update Manager**:
   - Edit `moonraker.conf`:
     ```bash
     nano ~/printer_data/moonraker.conf
     ```
   
   - Add the following section (if not already present):
     ```ini
     [update_manager crowsnest]
     type: git_repo
     path: ~/crowsnest
     origin: https://github.com/mainsail-crew/crowsnest.git
     managed_services: crowsnest
     install_script: tools/pkglist.sh
     ```
   
   - Save and exit (`Ctrl+X`, `Y`, `Enter`)

2. **Install via Mainsail Update Manager**:
   - Open Mainsail web interface
   - Navigate to **Machine** → **Update Manager**
   - Click the **refresh** button
   - Find **crowsnest** in the list
   - Click **Update** to install

3. **Or install via KIAUH**:
   ```bash
   cd ~
   git clone https://github.com/th33xitus/kiauh.git
   cd kiauh
   ./kiauh.sh
   ```
   - Select option to install Crowsnest
   - Follow the prompts

### Method 2: Manual Installation

1. **Clone the repository**:
   ```bash
   cd ~
   git clone https://github.com/mainsail-crew/crowsnest.git
   ```

2. **Run installation script**:
   ```bash
   cd crowsnest
   ./tools/pkglist.sh
   ```

## Configuration

### Step 1: Configure Crowsnest

1. **Edit Crowsnest configuration**:
   ```bash
   nano ~/printer_data/config/crowsnest.conf
   ```
   
   Or if the file doesn't exist, create it:
   ```bash
   nano ~/crowsnest/crowsnest.conf
   ```

2. **Basic configuration** (example for Logitech C920):
   ```ini
   [crowsnest]
   log_path: ~/printer_data/logs/crowsnest.log
   log_level: verbose
   delete_log: false
   no_proxy: false

   [cam 1]
   name: c920
   mode: camera-streamer
   enable_rtsp: true
   rtsp_port: 8554
   port: 8080
   device: /dev/video0
   resolution: 640x480
   max_fps: 15
   v4l2ctl: focus_auto=0,focus_absolute=30
   ```
   
   **⚠️ Performance Note**: For Raspberry Pi/CM4, it's recommended to use:
   - **Resolution**: 640x480 (or maximum 800x600) to prevent excessive CPU usage
   - **FPS**: 15-30 fps (lower is better for system performance)
   - Higher resolutions may cause print quality issues due to CPU load

### Step 2: Find Your Camera Device

1. **List available video devices**:
   ```bash
   ls -l /dev/video*
   ```

2. **Or check with v4l2**:
   ```bash
   v4l2-ctl --list-devices
   ```

3. **Test camera** (optional):
   ```bash
   v4l2-ctl --device=/dev/video0 --all
   ```

### Step 3: Configure Camera Settings

**Common camera configurations**:

#### Logitech C920 (USB Webcam) - Recommended Settings
```ini
[cam 1]
name: c920
mode: camera-streamer
enable_rtsp: true
rtsp_port: 8554
port: 8080
device: /dev/video0
resolution: 640x480
max_fps: 15
v4l2ctl: focus_auto=0,focus_absolute=30
```

**Performance Note**: 640x480 @ 15fps is recommended for Raspberry Pi/CM4. Higher resolutions may impact print quality.

#### Raspberry Pi Camera Module (CSI) - Recommended Settings
```ini
[cam 1]
name: rpi_cam
mode: camera-streamer
enable_rtsp: true
rtsp_port: 8554
port: 8080
device: /dev/video0
resolution: 640x480
max_fps: 15
```

**Performance Note**: Lower resolution and FPS help maintain system performance during printing.

#### Multiple Cameras
```ini
[cam 1]
name: c920
mode: camera-streamer
port: 8080
device: /dev/video0
resolution: 640x480
max_fps: 15

[cam 2]
name: rpi_cam
mode: camera-streamer
port: 8081
device: /dev/video1
resolution: 640x480
max_fps: 15
```

**Note**: When using multiple cameras, keep resolutions and FPS lower to maintain system performance.

### Step 4: Start Crowsnest Service

1. **Enable and start Crowsnest**:
   ```bash
   sudo systemctl enable crowsnest
   sudo systemctl start crowsnest
   ```

2. **Check status**:
   ```bash
   sudo systemctl status crowsnest
   ```

3. **View logs**:
   ```bash
   tail -f ~/printer_data/logs/crowsnest.log
   ```

## Integration with Mainsail and KlipperScreen

### Step 1: Add Webcam to Mainsail

1. **Open Mainsail web interface**
2. **Navigate to Settings** (gear icon)
3. **Go to Webcams** section
4. **Add new webcam**:
   - **Name**: `c920` (or your camera name)
   - **URL**: `http://YOUR_PRINTER_IP:8080/?action=stream`
   - **Snapshot URL**: `http://YOUR_PRINTER_IP:8080/?action=snapshot`
   - **Flip Horizontal**: Enable if needed
   - **Flip Vertical**: Enable if needed
   - **Rotation**: Adjust if needed

5. **Save settings**

### Step 2: Add Webcam to KlipperScreen (Optional)

If you're using KlipperScreen and want to view the webcam on the touchscreen:

1. **Edit KlipperScreen configuration**:
   ```bash
   nano ~/printer_data/config/KlipperScreen.conf
   ```

2. **Add camera URL** to your printer section:
   ```ini
   [printer _PRINTER_]
   camera_url: http://127.0.0.1/webcam/?action=stream
   ```
   
   **Note**: 
   - Replace `_PRINTER_` with your actual printer name (or use the default)
   - The URL should match your Crowsnest webcam port (default: 8080)
   - Use `127.0.0.1` (localhost) for local access
   - For remote access, use your printer's IP address

3. **Restart KlipperScreen**:
   ```bash
   sudo systemctl restart KlipperScreen
   ```

**Troubleshooting KlipperScreen webcam**:
- Ensure the camera URL matches your Crowsnest configuration
- Check that Crowsnest is running: `sudo systemctl status crowsnest`
- Verify the webcam stream works in a browser first
- Some KlipperScreen versions may require absolute URLs instead of relative

### Step 3: Test Webcam

1. **Check webcam stream**:
   - Open browser and navigate to: `http://YOUR_PRINTER_IP:8080/?action=stream`
   - You should see the camera feed

2. **Check snapshot**:
   - Navigate to: `http://YOUR_PRINTER_IP:8080/?action=snapshot`
   - You should see a still image

## Advanced Configuration

### Camera Modes

**camera-streamer** (Recommended for Raspberry Pi):
- Supports WebRTC, MJPG, and snapshots
- Better performance on Raspberry Pi
- Requires Raspberry Pi OS or compatible

**ustreamer** (Universal):
- Works on all systems
- Supports MJPG and snapshots
- Good fallback option

### RTSP Streaming

Enable RTSP for advanced streaming:

```ini
[cam 1]
enable_rtsp: true
rtsp_port: 8554
```

Access RTSP stream:
```
rtsp://YOUR_PRINTER_IP:8554/stream.h264
```

### V4L2 Controls

Adjust camera settings using v4l2-ctl parameters:

```ini
[cam 1]
v4l2ctl: focus_auto=0,focus_absolute=30,brightness=128,contrast=128
```

**Common v4l2 controls**:
- `focus_auto=0` - Disable auto focus
- `focus_absolute=30` - Set manual focus value
- `brightness=128` - Adjust brightness (0-255)
- `contrast=128` - Adjust contrast (0-255)
- `saturation=128` - Adjust saturation (0-255)

**Find available controls**:
```bash
v4l2-ctl --device=/dev/video0 --list-ctrls
```

### Custom Flags

Add custom flags for camera-streamer or ustreamer:

```ini
[cam 1]
custom_flags: --timeout=5 --format=MJPEG
```

## Troubleshooting

### Camera Not Detected

1. **Check camera is connected**:
   ```bash
   lsusb
   ```
   Look for your camera in the list

2. **Check video devices**:
   ```bash
   ls -l /dev/video*
   ```

3. **Check permissions**:
   ```bash
   groups
   ```
   Ensure user is in `video` group:
   ```bash
   sudo usermod -a -G video $USER
   ```
   Log out and back in

### No Video Feed

1. **Check Crowsnest service**:
   ```bash
   sudo systemctl status crowsnest
   ```

2. **Check logs**:
   ```bash
   tail -f ~/printer_data/logs/crowsnest.log
   ```

3. **Test camera directly**:
   ```bash
   v4l2-ctl --device=/dev/video0 --stream-mmap --stream-count=10
   ```

4. **Check port is available**:
   ```bash
   netstat -tuln | grep 8080
   ```

### Poor Video Quality

1. **Adjust resolution** (recommended: 640x480 for Raspberry Pi):
   ```ini
   resolution: 640x480  # Recommended for Raspberry Pi/CM4
   # Maximum recommended: 800x600
   ```

2. **Adjust FPS** (recommended: 15fps):
   ```ini
   max_fps: 15  # Recommended for Raspberry Pi/CM4
   ```

3. **Check USB bandwidth**: Use USB 2.0 port if having issues

4. **Adjust camera focus** (for USB webcams):
   ```ini
   v4l2ctl: focus_auto=0,focus_absolute=30
   ```
   Adjust `focus_absolute` value (0-255) to improve focus

**Important**: Higher resolutions (1920x1080) can cause excessive CPU usage and may affect print quality. Stick to 640x480 or maximum 800x600 for best performance.

### Camera Freezes or Disconnects

1. **Check USB power**: Ensure adequate power supply
2. **Try different USB port**: Some ports may have better power delivery
3. **Check USB cable**: Use a quality USB cable
4. **Reduce resolution/FPS**: Lower settings may be more stable

### Update Crowsnest

If installed via Update Manager:
- Go to Mainsail → Machine → Update Manager
- Click refresh
- Update **crowsnest**

If installed manually:
```bash
cd ~/crowsnest
git pull
./tools/pkglist.sh
```

## Configuration File Reference

Your `crowsnest.conf` should be located at:
- `~/printer_data/config/crowsnest.conf` (recommended)
- `~/crowsnest/crowsnest.conf` (if using default location)

**Example complete configuration** (optimized for Raspberry Pi/CM4):
```ini
[crowsnest]
log_path: ~/printer_data/logs/crowsnest.log
log_level: verbose
delete_log: false
no_proxy: false

[cam 1]
name: c920
mode: camera-streamer
enable_rtsp: true
rtsp_port: 8554
port: 8080
device: /dev/video0
resolution: 640x480
max_fps: 15
v4l2ctl: focus_auto=0,focus_absolute=30
```

**Performance Recommendations**:
- **Resolution**: 640x480 (recommended) or maximum 800x600
- **FPS**: 15 fps (recommended) or maximum 30 fps
- Higher settings may cause CPU load issues and affect print quality

## Best Practices

1. **Resolution**: Use 640x480 (recommended) or maximum 800x600 for Raspberry Pi/CM4
2. **Frame Rate**: Use 15 fps (recommended) or maximum 30 fps
3. **Multiple cameras**: Keep resolutions and FPS lower when using multiple cameras
4. **USB bandwidth**: Use USB 2.0 ports if experiencing issues
5. **Lighting**: Ensure adequate lighting for better image quality
6. **Camera placement**: Position camera to minimize reflections and shadows
7. **Use Update Manager**: Install and update via Moonraker Update Manager for easy maintenance
8. **Test performance**: Monitor CPU usage and adjust settings if print quality is affected

**⚠️ Important**: Higher resolutions (1920x1080) can cause excessive CPU usage on Raspberry Pi/CM4 and may negatively impact print quality. Stick to recommended settings for best performance.

## Additional Resources

- [Crowsnest GitHub](https://github.com/mainsail-crew/crowsnest)
- [Crowsnest Documentation](https://github.com/mainsail-crew/crowsnest/blob/master/README.md)
- [Mainsail Webcam Setup](https://docs.mainsail.xyz/features/webcam)
- [Optimal Camera Setup Guide](https://www.obico.io/docs/user-guides/webcam-streaming-resolution-framerate-klipper/)

---

**Next Step**: After setting up your webcam, your printer setup is nearly complete! Review the [Complete Build Guide](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Complete-Build-Guide) for final steps.

