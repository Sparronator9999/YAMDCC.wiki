## Initial setup

If you came here from Installation, most options will be greyed out. That's because you need to
load a config to start configuring fan settings.

In YAMDCC, click `File`, then `Load config`. Navigate to your laptop's config.

In order, you should try the following configs:

1.  The config made for your laptop, e.g. `MSI-GF63-Thin-11SC.xml` (the only laptop-specific config at the time of writing).
2.  A config made for an almost identical laptop model, e.g. if your laptop is `11UC` or `11UD` instead of `11SC`. The fan curves may be identical between these models. You shouldn't mix CPU generations, though. **If unsure, try the third option:**
3.  One of the three generic configs: `MSI-9th-gen-or-older.xml`, `MSI-10th-gen-or-newer.xml`, or `MSI-10th-gen-or-newer-nokeylight.xml`. You can use the [EC-to-config tool](https://github.com/Sparronator9999/YAMDCC/wiki/Config-tutorial#with-yamdcc) to get your laptop's fan curve.

You should now see a fan curve similar to the following:

![The "Fan control" tab of YAMDCC, with the default fan profile selected](Media/YAMDCC-FanControlTab-Default.png)

By default, you will only have one fan curve: Default. This should be the default fan curve for
your laptop, and cannot be modified.

## The configuration interface

This is where you will do most of your fan profile tweaking.

*TODO: screenshot. The points below will be marked on the image when (finally) added.*

From top to bottom, left to right, the interface elements (excluding the top toolbar) are:
1.  **Fan selection**: On MSI laptops, there will be two options here: `CPU Fan` and `GPU Fan`,
    even on laptops with only one physical fan.
2.  **Fan profile selection**: This can have any number of fan profiles, but should always have a
    `Default` option.
3.  **Fan profile add/delete**: Use these to duplicate or delete the currently selected fan profile.
4.  **Fan Speed (%)**: The target fan speed for a temperature threshold. The sliders below these
    numeric inputs mirror the fan speed input boxes.
5.  **Temperature up thresholds**: The temperature above which your fan speed will increase to the
    speed listed above it.
6.  **Temperature down thresholds**: The temperature below which your fan speed will decrease to
    the speed listed above it.
7.  **Full blast**: Checking this will set your fan speed to its maximum speed until unchecked
    (or the config app is closed).
8.  **Charge limit**: Change this from 0 to limit how much your battery will charge to. 0 means
    disabled, any value above this up to 100% will charge your laptop to that threshold, then not
    resume charging until the battery drops 10% below the threshold.
9.  **Revert button**: Click to revert your fan profile to the last time it was loaded/saved
    (using the `Load config` and `Save config` buttons).
10. **Apply button**: Click to apply your fan profile settings to your computer. This also saves a
    temporary copy of your config to the program's data folder
    (located at `C:\ProgramData\Sparronator9999\YAMDCC` on Windows)
