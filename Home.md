Quartermaster records nearby Wi-Fi and Bluetooth devices with a GPS position. You can run it on an M5Stack CardputerZero or build a handheld with a Raspberry Pi and one of the two Waveshare joystick displays used by Raspyjack. Start with the hardware you have.

| What you have | Where to start |
| --- | --- |
| A CardputerZero that opens to its home screen | [Install the CardputerZero app](/valleytechsolutions/Quartermaster/wiki/CardputerZero-installation) with AppStore code **WARD** or the GitHub package. |
| A new CardputerZero-Lite, a blank microSD, or a system that needs recovery | [Write the CardputerZero system image](/valleytechsolutions/Quartermaster/wiki/CardputerZero-installation#write-or-restore-the-system-image), then install the app. |
| A Raspberry Pi and the Waveshare 1.44″ or 1.3″ LCD HAT | [Build a DIY Quartermaster](/valleytechsolutions/Quartermaster/wiki/DIY-Raspberry-Pi) on Raspberry Pi OS Lite Trixie, 32-bit or 64-bit on compatible models. |
| A RaspyJack handheld running Raspberry Pi OS Bookworm 32-bit | [Reuse your existing Pi and SD card](/valleytechsolutions/Quartermaster/wiki/DIY-Raspberry-Pi#reuse-an-existing-raspyjack-card). Both apps use the HAT one at a time. |
| An ESP32-C5 board to use as an extra radio | [Flash and add a Quartermaster Node](/valleytechsolutions/Quartermaster/wiki/Radios-and-nodes#add-an-esp32-c5-node). |

## Using Quartermaster

- [[Record your first drive|First-drive-and-controls]] covers GPS, controls, and saving a session.
- [[Radios and nodes|Radios-and-nodes]] covers Wi-Fi bands, USB receivers, aircraft, and the LoRa cap.
- [[Settings and alerts|Settings-and-alerts]] explains what the filters change, how evidence is graded, and which options affect logging.
- [[Logs and uploads|Logs-and-uploads]] covers file formats, local backups, phone setup, and sending a log to WiGLE, WDGWars, or Wardrift.
- [[Troubleshooting]] covers blank displays, missing GPS fixes, empty logs, and USB or upload problems.

## Quartermaster inside RaspyJack

A proposed RaspyJack menu entry opens the installed Quartermaster app on CardputerZero or either Waveshare HAT. On a build containing the change, select **Payload → Reconnaissance → Quartermaster**. Choose **Quit** on Quartermaster’s home screen to return to RaspyJack. Availability in an official RaspyJack release depends on upstream review and packaging. [RaspyJack contribution and release status](https://github.com/7h30th3r0n3/Raspyjack/pull/114)

The CardputerZero uses one Quartermaster app package, available under AppStore code **WARD**. For a DIY Raspberry Pi handheld, choose the SD image for the Waveshare display you fitted, either 1.3″ or 1.44″. [CardputerZero package](https://github.com/valleytechsolutions/Quartermaster/releases/latest) · [DIY Pi images](https://github.com/valleytechsolutions/Quartermaster/releases/tag/pi-v1.2.10) · [Project README](https://github.com/valleytechsolutions/Quartermaster#readme) · [Credits and license](https://github.com/valleytechsolutions/Quartermaster#credits)
