# KAMP (Klipper Adaptive Meshing & Purging) Setup

KAMP (Klipper Adaptive Meshing & Purging) is a powerful tool that automatically creates bed meshes only where your print will be, saving time and reducing wear on your probe. It also provides adaptive purging that adjusts based on your print size.

## What is KAMP?

**KAMP** provides:
- **Adaptive Meshing**: Creates bed meshes only in the area where your print will be
- **Adaptive Purging**: Adjusts purge lines/logo based on print size
- **Smart Park**: Parks the printhead near the print area for final heating
- **Time Savings**: Faster mesh probing for smaller prints

## Prerequisites

- Klipper installed and running
- Bed probe configured (Voron Tap, Klicky, etc.)
- MainsailOS or compatible Klipper setup
- **`[exclude_object]` section** must be defined in `printer.cfg` (required for KAMP to work)
- **`enable_object_processing: True`** must be set in `moonraker.conf` (required for KAMP to detect objects)
- **Slicer must label objects** in G-code - **OrcaSlicer** and **BambuLab Studio** both support object labeling automatically

## Installation

### Method 1: Via Moonraker Update Manager (Recommended)

1. **Add KAMP to Moonraker Update Manager**:
   - Edit `moonraker.conf`:
     ```bash
     nano ~/printer_data/moonraker.conf
     ```
   
   - Add the following section (if not already present):
     ```ini
     [update_manager Klipper-Adaptive-Meshing-Purging]
     type: git_repo
     channel: dev
     path: ~/Klipper-Adaptive-Meshing-Purging
     origin: https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging.git
     managed_services: klipper
     primary_branch: main
     ```
   
   - Save and exit (`Ctrl+X`, `Y`, `Enter`)

2. **Install via Mainsail Update Manager**:
   - Open Mainsail web interface
   - Navigate to **Machine** → **Update Manager**
   - Click the **refresh** button
   - Find **Klipper-Adaptive-Meshing-Purging** in the list
   - Click **Update** to install

3. **Or install via command line**:
   ```bash
   cd ~
   git clone https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging.git
   ```

### Method 2: Manual Installation

1. **Clone the repository**:
   ```bash
   cd ~/printer_data/config
   git clone https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging.git KAMP
   ```

2. **Or download and extract**:
   - Download from: https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging
   - Extract to `~/printer_data/config/KAMP/`

## Configuration

### Step 1: Enable Exclude Object and Object Processing (Required - Do This First!)

**⚠️ CRITICAL**: KAMP requires both `[exclude_object]` in `printer.cfg` AND `enable_object_processing: True` in `moonraker.conf` to work properly.

1. **Edit your `printer.cfg`**:
   ```bash
   nano ~/printer_data/config/printer.cfg
   ```

2. **Add or verify `[exclude_object]` section** (can be empty, just needs to exist):
   ```ini
   [exclude_object]
   ```
   This section must exist in your `printer.cfg` for KAMP to work.

3. **Edit your `moonraker.conf`**:
   ```bash
   nano ~/printer_data/moonraker.conf
   ```

4. **Enable object processing** in the `[file_manager]` section:
   ```ini
   [file_manager]
   enable_object_processing: True
   ```
   
   **Note**: This is required for KAMP to detect objects in your G-code files. Without this, KAMP cannot create adaptive meshes.

5. **Restart Moonraker**:
   ```bash
   sudo systemctl restart moonraker
   ```

### Step 2: Verify Slicer Object Labeling

**⚠️ IMPORTANT**: Your slicer must label objects in the G-code for KAMP to work. Both **OrcaSlicer** and **BambuLab Studio** support object labeling automatically.

**OrcaSlicer**:
- Object labeling is enabled by default
- No additional configuration needed
- Works seamlessly with KAMP

**BambuLab Studio**:
- Object labeling is enabled by default
- No additional configuration needed
- Works seamlessly with KAMP

**Verify object labeling**:
1. Slice a model with multiple objects in your slicer (OrcaSlicer or BambuLab Studio)
2. Open the generated G-code file in a text editor
3. Search for `EXCLUDE_OBJECT_DEFINE` or `EXCLUDE_OBJECT_START`
4. If you see these commands, object labeling is working correctly

### Step 3: Include KAMP in printer.cfg

1. **Edit your `printer.cfg`** (if not already open):
   ```bash
   nano ~/printer_data/config/printer.cfg
   ```

2. **Add the KAMP include** (usually near the top with other includes):
   ```ini
   [include KAMP/*cfg]
   ```
   
   **If installed via Update Manager** (recommended):
   ```ini
   [include Klipper-Adaptive-Meshing-Purging/Adaptive_Meshing.cfg]
   ```
   
   **If installed manually to config folder**:
   ```ini
   [include KAMP/*cfg]
   ```

3. **Save and restart Klipper**:
   ```bash
   sudo systemctl restart klipper
   ```

### Step 4: Configure KAMP Settings

1. **Edit KAMP Settings file**:
   
   **If installed via Update Manager** (recommended):
   ```bash
   nano ~/Klipper-Adaptive-Meshing-Purging/KAMP_Settings.cfg
   ```
   
   **If installed manually to config folder**:
   ```bash
   nano ~/printer_data/config/KAMP/KAMP_Settings.cfg
   ```

2. **Review and adjust settings**:

   **Basic Settings**:
   ```ini
   variable_verbose_enable: False  # Set to True for debugging
   variable_mesh_margin: 0         # Expand mesh size in mm (0 to disable)
   variable_fuzz_amount: 0         # Randomize mesh points to spread wear
   ```

   **Adaptive Purge Settings**:
   ```ini
   variable_purge_height: 0.8      # Z position during purge
   variable_tip_distance: 0        # Distance between filament tip and nozzle
   variable_purge_margin: 10       # Distance purge is in front of print area
   variable_purge_amount: 30       # Amount of filament to purge
   variable_flow_rate: 12          # Purge flow rate in mm3/s
   ```

   **Smart Park Settings**:
   ```ini
   variable_smart_park_height: 10  # Z position for Smart Park
   ```

3. **For dockable probes** (Klicky, Euclid, etc.):
   ```ini
   variable_probe_dock_enable: True
   variable_attach_macro: 'Attach_Probe'  # Your attach macro name
   variable_detach_macro: 'Dock_Probe'    # Your detach macro name
   ```

### Step 5: Enable KAMP Features

In `KAMP_Settings.cfg`, you can enable/disable specific features by including/excluding config files:

```ini
# Enable adaptive meshing
[include ./KAMP/Adaptive_Meshing.cfg]

# Enable adaptive line purging
[include ./KAMP/Line_Purge.cfg]

# Enable adaptive Voron logo purging (choose one purge method)
[include ./KAMP/Voron_Purge.cfg]

# Enable Smart Park feature
[include ./KAMP/Smart_Park.cfg]
```

**Note**: You typically want either `Line_Purge.cfg` OR `Voron_Purge.cfg`, not both.

### Step 6: Update Your Macros (Optional)

KAMP works with your existing `PRINT_START` macro. Make sure your `PRINT_START` macro calls the KAMP meshing:

**Example PRINT_START macro** (should already work with KAMP):
```ini
[gcode_macro PRINT_START]
gcode:
    # Home all axes
    G28
    
    # KAMP will automatically create adaptive mesh
    # Your existing PRINT_START code continues here...
```

KAMP automatically hooks into the mesh creation process, so you don't need to manually call `BED_MESH_CALIBRATE` - KAMP will create an adaptive mesh based on your print area.

## Usage

### Slicer Configuration

**Important**: Your slicer must label objects in the G-code for KAMP to work. Both **OrcaSlicer** and **BambuLab Studio** handle this automatically.

**OrcaSlicer**:
- Object labeling is automatic - no configuration needed
- Simply slice your models as normal
- KAMP will automatically detect object boundaries from the G-code

**BambuLab Studio**:
- Object labeling is automatic - no configuration needed
- Simply slice your models as normal
- KAMP will automatically detect object boundaries from the G-code

**Note**: Both slicers generate `EXCLUDE_OBJECT_DEFINE` and `EXCLUDE_OBJECT_START` commands in the G-code, which KAMP uses to determine print areas.

### Using KAMP

1. **Start a print** as normal through Mainsail
2. **KAMP automatically**:
   - Detects your print area from object labels in the G-code
   - Creates a bed mesh only in that area
   - Performs adaptive purging based on print size
   - Parks the printhead near the print area (if Smart Park enabled)

**Note**: If KAMP doesn't create an adaptive mesh, check that:
- `[exclude_object]` is in your `printer.cfg`
- Your slicer (OrcaSlicer or BambuLab Studio) is labeling objects (should be automatic)
- Object processing is enabled in Moonraker (`enable_object_processing: True`)
- You're slicing models with multiple objects or using object exclusion features

### Manual Commands

You can also use KAMP commands manually:

- **Create adaptive mesh for a specific area**:
  ```gcode
  ADAPTIVE_MESH AREA_MIN=10,10 AREA_MAX=100,100
  ```

- **Run adaptive purge**:
  ```gcode
  ADAPTIVE_PURGE
  ```

## Configuration Examples

### Example 1: Basic Setup (Voron Tap)

```ini
# In KAMP_Settings.cfg
variable_verbose_enable: False
variable_mesh_margin: 0
variable_fuzz_amount: 0
variable_purge_height: 0.8
variable_purge_margin: 10
variable_purge_amount: 30
variable_flow_rate: 12
variable_smart_park_height: 10
```

### Example 2: With Dockable Probe (Klicky)

```ini
# In KAMP_Settings.cfg
variable_probe_dock_enable: True
variable_attach_macro: 'Attach_Probe'
variable_detach_macro: 'Dock_Probe'
# ... other settings
```

## Troubleshooting

### KAMP Not Creating Meshes

1. **Check `[exclude_object]` is enabled**: Verify `[exclude_object]` section exists in `printer.cfg`
2. **Check object processing**: Verify `enable_object_processing: True` in Moonraker `[file_manager]` section
3. **Check slicer object labeling**: 
   - **OrcaSlicer/BambuLab Studio**: Object labeling should be automatic
   - Verify by opening a sliced G-code file and searching for `EXCLUDE_OBJECT_DEFINE`
   - If not present, ensure you're slicing models with multiple objects
4. **Check include path**: Verify KAMP include is in `printer.cfg`
5. **Check KAMP files exist**: 
   - Update Manager: `ls ~/Klipper-Adaptive-Meshing-Purging/`
   - Manual: `ls ~/printer_data/config/KAMP/`
6. **Check Klipper logs**: `tail -f ~/printer_data/logs/klippy.log`
7. **Enable verbose mode**: Set `variable_verbose_enable: True` in `KAMP_Settings.cfg`

### Mesh Area Too Small/Large

- Adjust `variable_mesh_margin` to expand the mesh area
- Check that your print area detection is working correctly

### Purge Not Working

1. **Check purge is enabled**: Verify `Line_Purge.cfg` or `Voron_Purge.cfg` is included
2. **Check purge settings**: Verify `variable_purge_amount` and `variable_flow_rate`
3. **Check PRINT_START macro**: Ensure it's calling the purge correctly

### Update KAMP

If installed via Update Manager:
- Go to Mainsail → Machine → Update Manager
- Click refresh
- Update **Klipper-Adaptive-Meshing-Purging**

If installed manually:
```bash
cd ~/printer_data/config/KAMP
git pull
# Or
cd ~/Klipper-Adaptive-Meshing-Purging
git pull
```
Then restart Klipper: `sudo systemctl restart klipper`

## Best Practices

1. **Always enable `[exclude_object]`** in `printer.cfg` - KAMP requires this
2. **Enable object processing** in Moonraker `[file_manager]` section
3. **Use recommended slicers**: **OrcaSlicer** or **BambuLab Studio** for best KAMP compatibility
4. **Use Update Manager** for easy updates and maintenance
5. **Test with small prints first** to verify KAMP is working correctly
6. **Adjust purge settings** based on your filament and print needs
7. **Monitor mesh creation** - KAMP should create smaller meshes for smaller prints
8. **Slice models with multiple objects** to fully utilize KAMP's adaptive meshing capabilities

## Additional Resources

- [KAMP GitHub Repository](https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging)
- [KAMP Documentation](https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging/wiki)
- [KAMP Discord Support](https://discord.gg/voron)

---

**Next Step**: After setting up KAMP, proceed to [KlipperScreen Setup](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/KlipperScreen-Setup) or [Webcam/Crowsnest Setup](https://github.com/Qballjos/Voron-2.4-Otopus-pro-SB2209-U2C-CAN/wiki/Webcam-Crowsnest-Setup).

