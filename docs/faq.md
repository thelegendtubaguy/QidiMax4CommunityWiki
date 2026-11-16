# FAQ
- [Can I control the RGB light under the heated bed?](#rgb-light-under-heated-bed)
- [Can I use the Qidi Box's drying function while printing?](#qidi-box-drying-while-printing)
- [Does the Max 4 toolhead hit a wall when moving away from the waste chute like the Q2?](#max4-toolhead-wall-hit-q2)
- [Does the Polar Cooler send any feedback to the printer?](#polar-cooler-feedback)
- [How can I make sure that spool runout with the Qidi Box will do what I want?](#qidi-box-spool-runout-behavior)
- [How do I add filaments to the screen app and Fluidd?](#add-custom-filaments)
- [How do I adjust the belts on the Max 4?](#how-do-i-adjust-the-belts-on-the-max-4)
- [How do I adjust the heat bed corner screws?](#how-do-i-adjust-the-heat-bed-corner-screws)
- [How do I bypass the box and use an external spool?](#bypass-qidi-box-external-spool)
- [How do I control the fans via the console or gcode? What are all the fan addresses?](#fan-control-console-gcode)
- [How do I get root access?](#how-do-i-get-root-access)
- [How do I keep the polar cooler tube from rubbing the glass?](#how-do-i-keep-the-polar-cooler-tube-from-rubbing-the-glass)
- [How do I open the log ZIP exported from the touchscreen?](#how-do-i-open-the-log-zip-exported-from-the-touchscreen)
- [How do I remove the output PTFE tube from the box hub?](#remove-output-ptfe-tube-box-hub)
- [How do I set a Z offset?](#how-do-i-set-a-z-offset)
- [How do I turn the polar cooler on and off via the console or gcode?](#polar-cooler-console-gcode)
- [I saw the Max 4 has closed-loop X/Y motors, can it recover from step loss?](#max4-closed-loop-step-loss)
- [Is the chamber mostly air tight?](#is-the-chamber-mostly-air-tight)
- [Is the Qidi Box hub that comes with the Max 4 the same as the Q2 and/or Plus 4?](#max4-qidi-box-hub-same-q2-plus4)
- [Is there a way to reduce CPU usage?](#reduce-cpu-usage)
- [Where can I download the original models that Qidi shipped with the machine?](#download-original-models)
- [Where can I find stock/vanilla Klipper configs after I messed with them?](#stock-klipper-configs)
- [Where is the WiFi antenna located?](#wifi-antenna-location)
- [Why are OTA updates not working on my new Max 4?](#new-max4-ota-updates)
- [Why don't I see my bed mesh in Fluidd?](#enable-fluidd-bed-mesh)
- [Why is my bed skirt warping?](#bed-skirt-warping)
- [Why is the printer not respecting my DHCP DNS settings?](#dhcp-dns-settings)

<a name="rgb-light-under-heated-bed"></a>
## Can I control the RGB light under the heated bed?

Yes. See [NeoPixel Control](./neopixel_control.md).

<a name="qidi-box-drying-while-printing"></a>
## Can I use the Qidi Box's drying function while printing?

You can use the Qidi Box's heater, but do **not** use the drying function while printing.  The printer explicitly states that the filament must be unloaded prior to using the drying functiion as it will rotate the spools.

![Qidi Box warning against using the drying function while printing](../assets/qidi_box_drying_warning.jpg)

<a name="max4-toolhead-wall-hit-q2"></a>
## Does the Max 4 toolhead hit a wall when moving away from the waste chute like the Q2?

No, the design of the printer avoids this entirely.

![Waste Chute Parking](../assets/waste_chute_parking.jpg)

<a name="polar-cooler-feedback"></a>
## Does the Polar Cooler send any feedback to the printer?

No. It is simply on or off.

<a name="qidi-box-spool-runout-behavior"></a>
## How can I make sure that spool runout with the Qidi Box will do what I want?

In Fluidd, open `Control Box`. Click `AUTO` on the active spool to see the automatic reload cycle that will run after spool runout. Click `CONFIG` to turn `Automatic Reload` on or off.

![Qidi Box Control Box overview](../assets/qidi_box_control_box.png)

![Qidi Box automatic reload cycle](../assets/qidi_box_control_box_auto_reload.png)

![Qidi Box config settings](../assets/qidi_box_control_box_settings.png)

<a name="add-custom-filaments"></a>
## How do I add filaments to the screen app and Fluidd?

Custom filaments are defined in `/home/qidi/QIDI_Client/resource/filament_config/filament-0.4.json` on the printer.

If you have [Valve Oil](https://github.com/thelegendtubaguy/Valve-Oil) installed, you can edit this file directly in Fluidd: open `Configuration Files`, click `qidi_filament_config`, and edit `filament-0.4.json`. Otherwise, [SSH into the printer](./ssh_os.md#ssh-access) and edit it there. Back it up first:

```bash
cp /home/qidi/QIDI_Client/resource/filament_config/filament-0.4.json /home/qidi/QIDI_Client/resource/filament_config/filament-0.4.json.bak
```

To add a filament:

1. Add a new entry to the file. The easiest approach is to copy an existing entry and change its values.
2. Give the new filament a unique `filament_id`. You can make one up, but it **must** start with `QFL` and must not match any existing ID in the file.
3. Restart the printer.

After the restart, the new filament will be available on the printer's screen and in Fluidd.

<a name="how-do-i-adjust-the-belts-on-the-max-4"></a>
## How do I adjust the belts on the Max 4?

The Max 4 uses auto tensioners. See [this page](https://wiki.qidi3d.com/en/Max4/Adjustment-belt).

<a name="how-do-i-adjust-the-heat-bed-corner-screws"></a>
## How do I adjust the heat bed corner screws?

See [this page](./heated_bed_screws.md).

<a name="bypass-qidi-box-external-spool"></a>
## How do I bypass the box and use an external spool?

In Fluidd's console, disable Qidi Box filament handling:

```gcode
SAVE_VARIABLE VARIABLE=enable_box VALUE=0
```

Load the external spool manually before starting the print. With `enable_box = 0`, startup and runout handling use the external-filament path instead of Qidi Box loading, unloading, automatic reload, or slot switching.

To enable the box again:

```gcode
SAVE_VARIABLE VARIABLE=enable_box VALUE=1
```

<a name="fan-control-console-gcode"></a>
## How do I control the fans via the console or gcode? What are all the fan addresses?

See [this page](./fan_assignments.md).

<a name="how-do-i-get-root-access"></a>
## How do I get root access?

See [this page](./ssh_os.md#root-access).

<a name="how-do-i-keep-the-polar-cooler-tube-from-rubbing-the-glass"></a>
## How do I keep the polar cooler tube from rubbing the glass?

You can use the included cable ties wrapped around the highest points on the tube as Qidi instructs, or [see the tube routing section here](./polar_cooler.md#tubing-rubs-on-glass).

<a name="how-do-i-open-the-log-zip-exported-from-the-touchscreen"></a>
## How do I open the log ZIP exported from the touchscreen?

The archive the touchscreen app writes to a USB drive is AES-encrypted. The password is hardcoded in the touchscreen app, not something you set and not derived from your printer: `Qidi65519528`.

Any zip tool that supports AES encryption (7-Zip, `7zz`, recent `unzip`) can open it:

```bash
7zz x -pQidi65519528 B89FD2CC8480627C_S5_log_..._enc.ZIP
```

The archive contains `logs/klippy.log`, `logs/moonraker.log`, `mks-dmesg.log`, the touchscreen app log, and the Moonraker database which should be enough to diagnose most problems without SSH access.

<a name="remove-output-ptfe-tube-box-hub"></a>
## How do I remove the output PTFE tube from the box hub?

See [this page](./max_4_qidi_box_hub.md#why-is-it-hell-to-get-the-output-ptfe-tube-disconencted).

<a name="how-do-i-set-a-z-offset"></a>
## How do I set a Z offset?

See [our page about Z offset](./faq/z_offset.md).

<a name="polar-cooler-console-gcode"></a>
## How do I turn the polar cooler on and off via the console or gcode?

See [the polar cooler control section](./polar_cooler.md#console-and-gcode-control).

<a name="max4-closed-loop-step-loss"></a>
## I saw the Max 4 has closed-loop X/Y motors, can it recover from step loss?

Not on stock firmware. Each X/Y motor's driver runs field-oriented control from its own encoder, but it doesn't undo a slip. A motor that skips stays behind by whole steps and reports how far, and QIDI's software never asks. [Valve Oil](https://github.com/thelegendtubaguy/Valve-Oil) adds an optional monitor that reads it and pauses the print on a slip. Recovery is theoretically possible too, because the reported slip is exact, so Klipper's position could be corrected by that amount without re-homing. See [this page](./faq/max4_closed_loop_step_loss.md) for more information.

<a name="is-the-chamber-mostly-air-tight"></a>
## Is the chamber mostly air tight?

No. See [this page](./faq/chamber_air_leaks.md) for more information.

<a name="max4-qidi-box-hub-same-q2-plus4"></a>
## Is the Qidi Box hub that comes with the Max 4 the same as the Q2 and/or Plus 4?

No, it is not. A LOT of people are under the impression it's the same as the Q2.  It is not.  See [this page](./max_4_qidi_box_hub.md).

<a name="reduce-cpu-usage"></a>
## Is there a way to reduce CPU usage?

Yes, there are two easy ways to reduce CPU usage. See [process hardening and optimizations](./mods/process_hardening_optimiztion.md#optimizations).

<a name="download-original-models"></a>
## Where can I download the original models that Qidi shipped with the machine?

You can download them [here](https://drive.google.com/file/d/1bM73t7GBGKObBbPRcIpSM3DMn7CrRfbv/view?usp=sharing).

<a name="stock-klipper-configs"></a>
## Where can I find stock/vanilla Klipper configs after I messed with them?

You can reference the stock configurations at [this repository](https://github.com/thelegendtubaguy/Qidi-Max4-Defaults)

<a name="wifi-antenna-location"></a>
## Where is the WiFi antenna located?

It comes off the AP board in the top left of the printer and goes toward the front.  It's the small black wire circled in red below.

![WiFi antenna location](../assets/wifi_antenna_location.png)

<a name="new-max4-ota-updates"></a>
## Why are OTA updates not working on my new Max 4?

See [this page](./faq/initial_offline_firmware_update.md).

<a name="enable-fluidd-bed-mesh"></a>
## Why don't I see my bed mesh in Fluidd?

You need to check "Enable Full Display" in your Fluidd settings.

![Fluidd Full Display](../assets/fluidd_enable_full_display.png)

<a name="bed-skirt-warping"></a>
## Why is my bed skirt warping?

See [this page](./faq/bed_skirt_warping.md).

<a name="dhcp-dns-settings"></a>
## Why is the printer not respecting my DHCP DNS settings?

See [DNS Resolution](./mods/process_hardening_optimiztion.md#dns-resolution) in the process hardening doc.
