# M30 2.4G (81CA) on macOS

`m30flash.c` is `sn30flash.c` adapted for the 8BitDo M30 2.4G (81CA), for when its update mode (`8BitDo Receiver Fw`, USB ID `2dc8:320f`) shows no USB drive.

> **Warning:** unofficial, not affiliated with or endorsed by 8BitDo. Flashing can leave a controller unusable. Use at your own risk.

## Status

Tested on one M30 (81CA) with a Mac mini M4: flashed 2.06 to 3.01 (Analogue Dock firmware).
Other controllers, other Macs and going back to standard firmware are untested.

## Firmware

Not included. Download it from 8BitDo and unzip it:
<https://download.8bitdo.com/Firmware/analogue/Dock/2.4g/M30_81CA_Fw_V3_01_For_Analogue.zip>

The tool only accepts `M30_81CA_Fw_V3_01_For_Analogue.dat` with SHA-256
`d72698c0488e32c0d19efc9ef08a96f4bb27808962dcccef95af5f9b6cc38dab`.
This firmware is for the Analogue Dock. 8BitDo says to restore standard firmware for other systems, which this tool cannot do.

## Build

Needs the Xcode Command Line Tools.

    clang -std=c11 -O1 -o m30flash m30flash.c -framework IOKit -framework CoreFoundation

## Flash

1. Turn the controller off (hold Start for 3 seconds).
2. Hold L + R and press Start. The LEDs blink.
3. Connect it by USB.
4. Check the file and the connection (neither writes anything):

        ./m30flash selftest M30_81CA_Fw_V3_01_For_Analogue.dat
        ./m30flash probe

5. Flash, and leave the cable alone until it finishes:

        caffeinate -i ./m30flash flash M30_81CA_Fw_V3_01_For_Analogue.dat --yes

6. Unplug, re-enter update mode and run `probe` again. It should report 3.01.

If a flash stops partway, don't retry until you have checked `m30flash.log`.

## Differences from the SN30 tool

USB ID `320f` instead of `3214`, firmware marker `ee2222ee` instead of `ee6666ee`, and its own pinned file hash. The packet sequence was checked against 8BitDo's `M30_24G_Update.exe`.

## Diagnostics

`./watch_usb.sh usb-watch` records USB changes while you connect a device, and sends nothing to it. Its logs can contain serial numbers and your computer name, so check them before sharing.

## Credits

Adapted from [sgoldburg/macos-sn30-updater](https://github.com/sgoldburg/macos-sn30-updater), which did the original work on the protocol and the macOS tool. Adapted with help from Claude.

## License

[MIT](LICENSE). This covers the code in this repo, not 8BitDo's firmware or tools.
