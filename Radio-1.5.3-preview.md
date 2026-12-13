**This page documents the earlier 1.5.3 Radio Preview 1.** Use [[Radio in 1.5.3|Radio-1.5.3]] and the [stable CardputerZero release](https://github.com/valleytechsolutions/Quartermaster/releases/tag/v1.5.3) for the current update. Physical radio and display verification limits remain documented in the release.

Download the packages and checksum-verified installation commands from the [preview release](https://github.com/valleytechsolutions/Quartermaster/releases/tag/radio-preview.1). Save and stop your drive, then quit Quartermaster before updating. Reopen it afterward.

| Hardware | Package |
| --- | --- |
| CardputerZero, stock OS or Gh0st OS | `quartermaster.deb` |
| Existing DIY Raspberry Pi installation with either Waveshare HAT | `quartermaster-pi.deb` |

These historical preview assets are application packages, not SD-card images. Their Debian version is `1.5.3~rc.1`; About shows `1.5.3`. Stable `1.5.3` sorts above this preview and can replace it through a normal upgrade.

## Public LoRa messaging

On CardputerZero, the supported radio paths are the M5Stack Cap LoRa-1262 and compatible CH341 USB-to-SPI radios such as the Elecrow MeshStick SX1262 and MeshToad/Glytch Mesh Mod. These raw USB radios do not need Meshtastic or MeshCore microcontroller firmware. Serial companion nodes are a different connection and are outside this update. Existing DIY LoRa defaults remain unchanged.

1. Fit the correct antenna and set your country in Settings. Power off before fitting or removing the cap.
2. Open **Radio > LoRa > Radio device**. **Auto** keeps cap-first selection. Choose **USB LoRa only** to use the USB stick while the cap remains fitted and supplies GPS. If that USB radio is unplugged, Quartermaster waits for a USB radio instead of switching to the cap.
3. Save and stop collection. Open **Messaging** and choose a supported **Meshtastic LongFast**, **Meshtastic LongTurbo** or **MeshCore Public** network. Match your peer's region, frequency and modem preset.
4. Press **S**, enable sending when asked, type your message and press **OK**. Leave the chat open to receive replies on that network. An empty chat also offers sending with **OK**.
5. MeshCore needs valid time. Quartermaster uses GPS time first, then an OS-confirmed synchronized clock. An unset clock produces an explanation. Wardrive GPS requirements are unchanged.

Public messages are not confidential. Private channels and direct messages are outside this update. A transmission marked **Sent** does not establish delivery to or reading by a person. Chat messages are cleared when the session closes and are not saved or uploaded. Sending remains blocked during wardriving.

## Short spectrum checks

**Radio > Spectrum** performs a short receive-only check with RTL-SDR or a HackRF-compatible USB receiver. It reports relative signal levels, not identified devices or calibrated dBm. The scan has an eight-second limit and collection has priority.

HackRF users install the optional host tool with `sudo apt-get update && sudo apt-get install hackrf`. Put a PortaPack H4M/H4M Pro in **HackRF USB mode** first. Quartermaster does not control its standalone applications. HackRF amplification and antenna-port power stay off.

Save and stop collection, close other Radio sessions, choose the receiver and band, then choose **Scan once**. Closing Spectrum releases the receiver. Continuous sweeps during a wardrive are not enabled because of CPU, USB bandwidth and power demands.

## Recording protection and compatibility

The preview includes the consolidated candidate's 5% CardputerZero battery alarm and save-and-stop, storage warnings, optional GPS loss/recovery sounds, KARR alert category, Gh0st wake recovery, Bluetooth source selection and Waveshare controls. The DIY battery behavior remains unchanged.

Automated comparison against stable preserved all 57 existing settings defaults, package dependencies, install scripts and bundled assets. No stock application files were removed, and the Cardputer package excludes the DIY display drivers. Automated and simulated checks do not replace physical acceptance.

Test both directions of public messaging with a working peer on each available radio, USB reconnection, cap GPS while using USB LoRa, a normal saved wardrive, and the protection warnings. Gh0st sleep/resume and both physical Waveshare displays still need confirmation. See the [full radio setup and test guide](https://github.com/valleytechsolutions/Quartermaster/blob/radio-preview.1/docs/guide/radio-1.5.3.md).
