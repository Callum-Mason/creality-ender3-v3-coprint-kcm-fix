# CoPrint KCM Set (8-Colour) on Creality Ender 3 V3 (Non-Plus) — Configuration Fix Guide

> **Applies to:** Creality Ender 3 V3 (standard, non-Plus) with CoPrint KCM Set 8-colour upgrade  
> **Firmware:** CoPrint firmware V1.2.3.63  
> **Interface:** Fluidd / Klipper  
> **Author:** Callum Mason  

---

## Background

The CoPrint KCM Set is a multi-colour upgrade for Klipper-based 3D printers. CoPrint distributes a combined firmware image for both the Ender 3 V3 and the Ender 3 V3 **Plus**, but the configuration files bundled with that firmware are written for the **Plus variant (300×300mm bed)**. If you install this on a standard non-Plus V3 (220×220mm bed), you will hit a series of errors out of the box when operating through Fluidd.

The printer's own touchscreen UI bypasses Klipper's config-enforced limits, so operations that work fine from the touchscreen (self-check, native levelling) will fail when triggered through Fluidd or when a print is started. This is expected and not a hardware fault.

This guide documents every configuration change required to get the KCM Set working correctly on the non-Plus V3.

---

## Symptoms

| Symptom | Error |
|---|---|
| Bed level via Fluidd fails immediately | `key243: Move out of range: 10.000 280.000 4.998 [0.000]` |
| Print fails before starting with filament check | `key60: Internal error on command: CHECK_FILAMENT` |
| Print fails after filament load during purge line | `key243: Move out of range: 29.935 175.601 3.665 [56.000]` |
| Purge line error persists after raising Y limit | `key243: Move out of range: 23.572 184.297 3.054 [0.000]` |

All of these are caused by configuration files referencing 300mm bed dimensions rather than the non-Plus V3's actual travel limits.

---

## File Changes Required

There are **three files** that need to be edited. All are accessible via **Fluidd → Machine → Config Files**.

---

### 1. `bed_mesh.cfg`

**Problem:** `mesh_max` is set to `280, 280`, targeting the Plus's 300mm bed. Klipper rejects any probe point beyond the stepper's `position_max`, causing an immediate range error when bed levelling is triggered from Fluidd.

**Original:**
```ini
[bed_mesh]
mesh_min: 10, 10
mesh_max: 280, 280
```

**Fix:**
```ini
[bed_mesh]
mesh_min: 10, 10
mesh_max: 190, 170
algorithm: bicubic
speed: 100
probe_count: 6,6
horizontal_move_z: 10
split_delta_z: 0.025
fade_start: 0.6
fade_end: 10
fade_target: 0
move_check_distance: 5
```

> **Note:** The `stepper_y` in the CoPrint `printer.cfg` sets `position_max: 175`. The mesh Y max of 170 respects this limit with a small safety margin. If you physically verify your carriage travel and raise `position_max`, you can increase `mesh_max` Y accordingly, but do not exceed your verified physical limit.

---

### 2. `gcode_macro.cfg` — `_CO_PRINT_DRAW_LINE`

**Problem:** The `_CO_PRINT_DRAW_LINE` macro contains hardcoded XY coordinates for a 300mm bed. Specifically it targets `Y210`, which is far beyond the non-Plus V3's physical travel. This causes the purge/prime line routine to crash with a range error every time a print is started.

This macro is called by `CO_PRINT_DRAW_LINE`, which is itself called by `START_PRINT` after filament loading. The firmware cannot proceed to print without completing this routine.

**Original (relevant section):**
```ini
[gcode_macro _CO_PRINT_DRAW_LINE]
gcode:
    {% if printer.virtual_sdcard.co_print_err_code == 0 %}
        G90
        G92 E0
        G1 X2 Y210 Z0.4 F900    ; <-- Y210 is out of range on non-Plus
        G92 E0
        G1 Y135 E88 F900
        ...
        G1 X200 E30 F900        ; <-- X200 may also exceed position_max: 200
        ...
        G1 Y210 E20 F900        ; <-- Y210 again at end of purge
```

**Fix — replace the entire `_CO_PRINT_DRAW_LINE` macro:**
```ini
[gcode_macro _CO_PRINT_DRAW_LINE]
gcode:
    {% if printer.virtual_sdcard.co_print_err_code == 0 %}
        G90
        G92 E0
        G1 X2 Y160 Z0.4 F900
        G92 E0
        G1 Y100 E88 F900
        G92 E0
        G1 Y40 E20 F900
        G92 E0
        G1 Y2 E20 F900
        G92 E0
        G1 X100 E30 F900
        G92 E0
        G1 X190 E30 F900
        G92 E0
        G1 Y4 F900
        G92 E0
        G1 X104 E30 F900
        G92 E0
        G1 X4 E30 F900
        G92 E0
        G1 Y100 E20 F900
        G92 E0
        G1 Y160 E20 F900
        G92 E0
    {% elif printer.virtual_sdcard.co_print_err_code == 2 %}
        M118
    {% else %}
        PAUSE
    {% endif %}
```

> **Why not use `rename_existing` to override the firmware version?** `CO_PRINT_DRAW_LINE` is a Klipper macro defined in `gcode_macro.cfg`, not a compiled firmware command. `_CO_PRINT_DRAW_LINE` (with the underscore prefix) is the internal helper that contains the actual motion code. Editing `_CO_PRINT_DRAW_LINE` directly is the correct approach.

---

### 3. `gcode_macro.cfg` — `PRINTER_PARAM` and `STRUCTURE_PARAM`

**Problem:** Two variable macros define the bed dimensions used by park positions, end print routines, and other macros. Both are set to Plus dimensions (300×300×330).

**Original:**
```ini
[gcode_macro PRINTER_PARAM]
variable_max_x_position: 300.0
variable_max_y_position: 300.0
variable_max_z_position: 330.0
...

[gcode_macro STRUCTURE_PARAM]
variable_bed_length: 300.0
variable_bed_width: 300.0
variable_bed_hight: 330.0
```

**Fix:**
```ini
[gcode_macro PRINTER_PARAM]
variable_max_x_position: 200.0
variable_max_y_position: 190.0
variable_max_z_position: 250.0
...

[gcode_macro STRUCTURE_PARAM]
variable_bed_length: 200.0
variable_bed_width: 190.0
variable_bed_hight: 250.0
```

> **Note:** The non-Plus V3 has a physical build volume of 220×220×250mm. The X and Y values here are set slightly below the physical maximum to account for the ChromaHead mount displacing the nozzle position relative to the stock carriage, which reduces usable travel. Adjust these if you physically verify more travel is available.

---

## Additional Notes

### Stepper axis limits in `printer.cfg`

The CoPrint `printer.cfg` for the non-Plus V3 sets the following axis limits:

```ini
[stepper_x]
position_max: 200

[stepper_y]
position_max: 175   ; may need raising to 190 depending on ChromaHead mount
```

The Y limit of 175 is conservative. During testing, raising it to 190 was required to give the purge line routine enough room even after the macro fix, depending on your specific ChromaHead mount configuration. To raise it safely:

1. Home the printer (`G28`)
2. Manually jog Y towards maximum in Fluidd in 5–10mm increments
3. Stop when the nozzle reaches the physical back edge of the bed
4. Note the Y coordinate shown in Fluidd — set `position_max` to that value

### CHECK_FILAMENT and single-filament printing

`CHECK_FILAMENT` is a native firmware routine called by `START_PRINT` before the purge line. It verifies filament state across all configured extruders. With only one filament loaded on an 8-colour system, this can cause a `key60: Internal error` shutdown before printing begins.

The `printer.cfg` includes a delayed gcode that disables the filament sensor on startup:

```ini
[delayed_gcode set_tn]
initial_duration: 2.
gcode:
  FIRST_SET_TN
  SET_FILAMENT_SENSOR SENSOR=filament_sensor ENABLE=0
```

If you still hit `CHECK_FILAMENT` errors, run this manually in the Fluidd console before starting the print:

```
SET_FILAMENT_SENSOR SENSOR=filament_sensor ENABLE=0
```

### Bed levelling observations

After applying the fixes, a full `BED_MESH_CALIBRATE` will likely reveal significant tilt on the non-Plus V3 with the ChromaHead installed — in testing, the left side (X=10) was reading approximately 0.5–0.65mm higher than the centre-right of the bed. The mesh compensation handles this during printing, but physically levelling the bed screws to reduce the variance will improve first layer consistency.

### Firmware updates

If you update the CoPrint firmware in future, the following files will likely be overwritten with Plus defaults and will need re-applying:

- `bed_mesh.cfg`
- `gcode_macro.cfg` (specifically `_CO_PRINT_DRAW_LINE`, `PRINTER_PARAM`, `STRUCTURE_PARAM`)

It is recommended to keep a backup of your corrected versions before updating.

---

## Summary of Changes

| File | Section | Change |
|---|---|---|
| `bed_mesh.cfg` | `[bed_mesh]` | `mesh_max` changed from `280, 280` to `190, 170` |
| `gcode_macro.cfg` | `[gcode_macro _CO_PRINT_DRAW_LINE]` | All hardcoded Y210/X200 coordinates replaced with non-Plus safe values |
| `gcode_macro.cfg` | `[gcode_macro PRINTER_PARAM]` | `max_x/y/z_position` corrected from 300/300/330 to 200/190/250 |
| `gcode_macro.cfg` | `[gcode_macro STRUCTURE_PARAM]` | `bed_length/width/hight` corrected from 300/300/330 to 200/190/250 |

---

## Recommended Order of Operations

1. Apply all config changes above
2. Save and restart Klipper (FIRMWARE_RESTART in Fluidd console)
3. Run `BED_MESH_CALIBRATE` from Fluidd to confirm bed levelling completes without errors
4. Run `SAVE_CONFIG` to persist the mesh
5. Slice a single-colour test print (e.g. a small calibration cube) using the correct start gcode for the CoPrint firmware:
   ```
   start_print EXTRUDER=[initial_extruder] EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single]
   ```
6. Confirm the purge line completes and printing begins without errors

---

## Environment

| Component | Version / Model |
|---|---|
| Printer | Creality Ender 3 V3 (non-Plus) |
| Multi-colour upgrade | CoPrint KCM Set 8-colour |
| Firmware | CoPrint V1.2.3.63 |
| Web interface | Fluidd |
| Slicer | OrcaSlicer (CoPrint profile) |

---

*If this guide helped you, consider opening a PR or issue on the CoPrint wiki or Creality community forum to get these corrections documented upstream.*