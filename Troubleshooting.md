| What you see | What to check |
| --- | --- |
| A new CardputerZero will not reach the launcher | Ensure the microSD contains the CardputerZero system image. Allow the first boot to finish. Use the official image recovery steps if needed. [CardputerZero installation](/valleytechsolutions/Quartermaster/wiki/CardputerZero-installation) |
| A Waveshare HAT stays blank or renders incorrectly | Confirm the HAT model and profile in `/etc/quartermaster/display`, the 40-pin alignment and `/dev/spidev0.0`. Enable SPI and reboot. Check that a second app is not holding the HAT. |
| The screen works but controls do not | Confirm it is the joystick LCD HAT. Check the service user’s `gpio` and `spi` group memberships, then reboot after installation. Check all directions, center press, and K1–K3. |
| **Waiting for GPS fix** stays on screen | Open **Hardware**, check the receiver or local gpsd, move outdoors, let the clock set, and review **GPS accuracy needed**. On a Zero, connect data peripherals to **USB**. |
| The drive ended with no file | The app creates its WiGLE log after the first qualifying fix and observations. Check the GPS source, accuracy, clock and enabled radios. |
| No 5 or 6 GHz appears | Open **Hardware** and inspect the bands of each detected adapter. An onboard Zero 2 W radio provides 2.4 GHz. Installed firmware, Linux drivers and adapter chipset determine external coverage. |
| Adapter is on USB but does not scan | Read the Hardware detail. It distinguishes missing driver or firmware, setup mode, unsupported USB ID, and power problems. For a high-draw adapter, try a powered hub. |
| A node is missing | Verify the USB cable carries data, identify the C5 board, and check **Settings → Nodes** after flashing. For an unresponsive board use its documented bootloader procedure. [Radios and nodes](/valleytechsolutions/Quartermaster/wiki/Radios-and-nodes) |
| Uploads stay pending or a site refuses a log | Check the internet connection, **Send logs** mode, each site’s credentials, and the file’s per-site status. Aircraft and mesh data have different destinations from Wi-Fi/Bluetooth. [Logs and uploads](/valleytechsolutions/Quartermaster/wiki/Logs-and-uploads) |

## DIY commands

Run these after logging into the Pi with the account used by the handheld service.

```sh
cat /etc/quartermaster/display
ls -l /dev/spidev0.0
id
quartermaster --probe
systemctl status "quartermaster@$USER.service"
journalctl -b -u "quartermaster@$USER.service"
```

The probe shows configured display choice and detected radios/ports. A readable menu with correct colors and complete edges, working controls, a GPS fix, and a reopened saved drive are the checks that require the assembled unit.

For a support request, include your Quartermaster version, exact Pi or Cardputer model, HAT size/profile, OS version, adapter chipset or USB IDs, and the relevant error. Remove credentials and personal location data from any attachments. [Project issues](https://github.com/valleytechsolutions/Quartermaster/issues)
