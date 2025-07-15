## With YAMDCC

**You probably want to use this method if you have an MSI laptop.**

Open the YAMDCC config editor, and load the config corresponding to your laptop model
(9th-gen or older, or 10th-gen or newer):

*TODO: screenshot*

Go to `Options` > `Get default fan profile from EC...`:

*TODO: screenshot*

Click `Yes` on the message box that appears, then reboot your laptop.

After rebooting, open YAMDCC again, and you should see a message box like this:

*TODO: screenshot. The message will say:*
*"Your laptop's default fan profiles have been saved*
*to the currently applied config successfully.*
*Make sure to save your config! (using the "Save config" button)"*

Do as it asks (save your new config). Name it after your laptop, e.g. `MSI-GF63-Thin-11SC.xml`.

## Manually (based on other config)

For MSI laptops, one of the included template configs will already have all the correct EC
registers for you, and all you need to do is fill the default temperature thresholds.

Open an Administrator Command Prompt to YAMDCC's install directory, and run `ec-inspect dump`
(you can also shorten every ec-inspect command, i.e. `ec-inspect d` is equivalent to `ec-inspect dump`).
You will see output similar to the following (I have added notes for where the fan profiles and temp
thresholds are located):

```
YAMDCC EC inspector

 0x | 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F
----|-------------------------------------------------
 00 | 00 80 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 10 | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 20 | 6A 00 00 00 00 00 00 00 0A 05 00 00 00 04 09 0B  j...............
 30 | 03 03 00 05 00 00 50 81 94 11 88 2C C2 01 80 00  ......P....,....
 40 | FC 08 2A 00 1A 0C D8 03 0C 05 63 2E 68 0B FA 32  ..*.......c.h..2
 50 | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 60 | 00 00 00 00 00 00 00 00 28 00 2E 34 3A 40 46 4C  ........(..4:@FL    <-- CPU temp up thresholds (0x69-0x6F)
 70 | 64 00 00 20 2A 36 43 52 64 64 03 03 03 03 03 03  d.. *6CRdd......    <-- CPU fan profile (0x72-0x78), CPU temp down thresholds (0x7A-0x7F)
 80 | 22 00 2E 32 37 3C 41 46 63 00 00 20 2A 36 43 52  "..27<AFc.. *6CR    <-- GPU temp up thresholds (0x81-0x87), GPU fan profile (0x8A-0x90)
 90 | 64 64 03 03 03 03 03 03 06 0F 64 06 0F 64 1B 00  dd........d..d..    <-- GPU temp down thresholds (0x92-0x97)
 A0 | 31 36 52 36 45 4D 53 31 2E 31 30 34 31 31 31 34  16R6EMS1.1041114
 B0 | 32 30 32 31 31 35 3A 35 36 3A 33 31 00 00 00 28  202115:56:31...(
 C0 | 00 00 01 33 00 00 00 00 00 00 00 00 00 00 00 00  ...3............    <-- Fan RPMs (0xC8-0xC9)
 D0 | 00 00 C0 81 8D 00 05 BC 00 01 00 00 00 00 00 00  ................
 E0 | E2 00 00 1A 0C 00 00 40 00 00 00 00 00 83 00 01  .......@........
 F0 | 40 00 70 00 00 64 00 00 64 00 00 00 00 00 00 00  @.p..d..d.......

```

To get the decimal number, open Windows' built in programmer calculator, switch to Hex input,
copy and paste your value in, then switch to Dec(imal) input:

*TODO: screenshots*

### Calculating temperature down thresholds

You may notice that the CPU/GPU temp down thresholds are stored in the EC as an offset of the
CPU/GPU up thresholds.

YAMDCC stores temperature thresholds as actual values (not offsets), so the true thresholds must
be calculated.

The formula for calculating the true down threshold is as follows:

T<sub>down</sub> = T<sub>up</sub> - T<sub>offset</sub>

In the case of my laptop, the full temperature thresholds for the CPU fan
would look like this:

- Up threshold: 0, down threshold: 0 (this will always be the same across YAMDCC configs)
- Up threshold: 55, down threshold: 47
- Up threshold: 64, down threshold: 61
- Up threshold: 73, down threshold: 70
- Up threshold: 76, down threshold: 73
- Up threshold: 82, down threshold: 79
- Up threshold: 88, down threshold: 85

And for the GPU fan:

- Up threshold: 0, down threshold: 0
- Up threshold: 55, down threshold: 47
- Up threshold: 61, down threshold: 58
- Up threshold: 67, down threshold: 64
- Up threshold: 73, down threshold: 70
- Up threshold: 79, down threshold: 76
- Up threshold: 85, down threshold: 82

### Writing the config

You will then need to copy your obtained values into the appropriate section of the config
(CPU Fan or GPU Fan). Note that no matter how many physical fans your laptop has, there will
always be controls for two "virtual" fans. An example fan profile config follows:

```xml
<FanCurveConfs>
    <FanCurveConf>
        <Name>Default</Name>
        <Desc>The manufacturer default CPU fan profile.</Desc>
        <TempThresholds>
            <TempThreshold>
                <UpThreshold>0</UpThreshold>
                <DownThreshold>0</DownThreshold>
                <FanSpeed>38</FanSpeed>
            </TempThreshold>
            <TempThreshold>
                <UpThreshold>55</UpThreshold>
                <DownThreshold>47</DownThreshold>
                <FanSpeed>43</FanSpeed>
            </TempThreshold>
            <TempThreshold>
                <UpThreshold>64</UpThreshold>
                <DownThreshold>61</DownThreshold>
                <FanSpeed>48</FanSpeed>
            </TempThreshold>
            <TempThreshold>
                <UpThreshold>73</UpThreshold>
                <DownThreshold>70</DownThreshold>
                <FanSpeed>54</FanSpeed>
            </TempThreshold>
            <TempThreshold>
                <UpThreshold>76</UpThreshold>
                <DownThreshold>73</DownThreshold>
                <FanSpeed>60</FanSpeed>
            </TempThreshold>
            <TempThreshold>
                <UpThreshold>82</UpThreshold>
                <DownThreshold>79</DownThreshold>
                <FanSpeed>70</FanSpeed>
            </TempThreshold>
            <TempThreshold>
                <UpThreshold>88</UpThreshold>
                <DownThreshold>85</DownThreshold>
                <FanSpeed>85</FanSpeed>
            </TempThreshold>
        </TempThresholds>
    </FanCurveConf>
    ...
</FanCurveConfs>
```

## Manually (from scratch)

You're on your own. See [NBFC's wiki](https://github.com/hirschmann/nbfc/wiki/How-to-create-a-NBFC-config)
for a comprehensive guide on how to reverse-engineer your laptop's EC for fan control purposes.

You can read more about YAMDCC's config layout [[here|Fan-config-layout]].
