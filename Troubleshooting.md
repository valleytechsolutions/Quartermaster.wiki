Something not working? Start at the top of this page. Most problems show up on the **Hardware** screen, in plain words. This page is for Quartermaster 1.4.10, on the CardputerZero first. The part **On a DIY Pi** near the end covers the Raspberry Pi.

## Start here

1. On the menu, press **H** to open **Hardware**. It lists everything that is plugged in. Lines in amber need your attention. Scroll with **F** and **X**.
2. When something goes wrong inside the app, the reason is written to `~/quartermaster/errors.log`. Attach that file when you report a problem.
3. In a terminal on the Cardputer, or over SSH, this command lists the adapters and GPS ports Quartermaster can see, and whether the Cap LoRa-1262 answers:

```sh
/usr/share/APPLaunch/bin/quartermaster --probe
```

**On a DIY Pi:** **Hardware** shows one device at a time. Move the joystick up and down to go through them. The commands for a Pi are in [On a DIY Pi](#on-a-diy-pi) below.

## Quick fixes

| What you see | What to do |
| --- | --- |
| **Waiting for GPS fix** stays on the screen | This is normal at the start. Nothing is logged until the first fix. Give the GPS a clear view of the sky and wait. See [GPS](#gps) below. |
| The summary says **Nothing: GPS never had a fix** | The wardrive was stopped before the first fix. Start again once the GPS has one. |
| "GPS fix lost. Logging pauses until it is back." | Give the GPS a view of the sky. Logging starts again by itself. |
| "GPS fix is too weak. Logging waits for a better one." | Wait, or lower **Settings > GPS accuracy needed**. |
| "Storage is almost full (under 32 MB free)" | Delete old logs: open **Logs**, open a log and press **D**. Or copy them off first. See [Logs and uploads](/valleytechsolutions/Quartermaster/wiki/Logs-and-uploads). |
| "No Wi-Fi adapter found and Bluetooth is off" | Plug in an adapter, or turn **Settings > Bluetooth scan** on. |
| "Stop Recon first?" | Recon and a wardrive never run together. Confirm to switch. |
| "Biscuit node mode is on. Stop it under Node." (or JCMK) | A node mode is running, so a wardrive and Recon wait. See [Biscuit node](#biscuit-node) or [JCMK node](#jcmk-node) below. |
| "Cannot write the log: ..." | Storage is full or broken. Free some space. |
| No 5 or 6 GHz networks | Open **Hardware** and check the bands of each adapter. The CardputerZero's built-in Wi-Fi covers 2.4 GHz only. For 6 GHz you need a Wi-Fi 6E adapter, such as one with an MT7921AU or MT7925U chip. Check that **Settings > Wi-Fi bands kept** is on **All**. |
| Adapters keep dropping off, or the hub disconnects | Not enough power. Use a powered USB hub of 3 to 4 A, fewer adapters, or smaller ones. See [USB power](#usb-power) below. |
| A message asks you to restart once | The install added permissions that only apply after a restart. Restart the Cardputer once. |
| Uploads do not go out | Open **Uploads** (**U**). Check the internet connection, **Settings > Send logs** and each site's key. See [Logs and uploads](/valleytechsolutions/Quartermaster/wiki/Logs-and-uploads). |
| The phone setup page says **Not on a network** | Join Wi-Fi in the CardputerZero settings first. The screen updates by itself. |
| A node does not show up | See [Nodes that do not show up after flashing](#nodes-that-do-not-show-up-after-flashing) below. |
| "That screen hit a problem. Back at the menu." | A screen failed. Scanning goes on. If it happens again, send `~/quartermaster/errors.log`. |
| "The settings could not be saved" | The home folder may be full or read-only. Free some space. |
| Some features do not work after installing with `dpkg` | Run `sudo apt install -f` to fetch what is missing. Next time, install with `apt`, not `dpkg`. |
| The AppStore shows "not found" right after a release | This has been seen when a new version had just come out. Wait a few minutes and try again. |
| The CardputerZero does not start, or needs a new system image | See [CardputerZero installation](/valleytechsolutions/Quartermaster/wiki/CardputerZero-installation). |

## GPS

These lines show on the GPS card of the **Hardware** screen.

| Message | What to do |
| --- | --- |
| The GPS name and your position, with HDOP | It has a fix. All is fine. |
| No fix yet. It needs a view of the sky. | Move it near a window, or outside. A first fix can take a few minutes. |
| X found. Waiting for it to send a position. | A USB GPS is plugged in but sends nothing yet. Wait, or plug it in again. |
| No GPS found. Plug in a USB GPS, the LoRa cap or a Grove GPS. | Plug one in. Check that **Settings > GPS source** is on **Auto**. |
| GPS is off in Settings. Rows cannot be logged without a position. | Set **Settings > GPS source** to **Auto**. |

A position also has to be fresh, and the clock has to be set, before a row is logged. See [[First drive and controls|First-drive-and-controls]].

## Wi-Fi adapters

An adapter that is plugged in but has not started after 10 seconds gets a line on the **Hardware** screen with its name and one of these. The wardrive screen also says "X is not starting. See Hardware."

| Message | What to do |
| --- | --- |
| Wi-Fi adapter in setup mode. It shows as a driver disc. Replug it. | Unplug it and plug it in again. Most switch to Wi-Fi by themselves after a few seconds. |
| No USB driver listed. | The running system has no driver for this Realtek USB family. |
| Driver lacks this USB ID. | The driver is there, but it does not list this model. |
| Driver index unavailable. | Quartermaster could not read the list of installed drivers. |
| No driver for it here. It needs Linux X. | This chip needs a newer Linux than the Cardputer has. Use another adapter for now. |
| This system has no driver for it. | This chip has no driver in this Linux. Use another adapter. |
| This model is too new for the driver here. | The chip is supported, but this model is newer than the driver. |
| Firmware missing. Install X. | Run `sudo apt install X` while online, then plug the adapter in again. |
| Firmware missing. This system needs newer firmware. | The firmware package is there but too old for this adapter. |
| Needs more power. Use a powered hub. | See [USB power](#usb-power) below. |
| On USB but not starting. Replug it or use a powered hub. | Plug it in again. If it happens again, use a powered hub. |

MT7601U, MT7610U, MT7612U and Ralink adapters need the package `firmware-misc-nonfree`. Install it once, while online, with `sudo apt install firmware-misc-nonfree`, then plug the adapter in again.

The project's [Wi-Fi adapters](https://github.com/valleytechsolutions/Quartermaster/blob/main/docs/guide/wifi-adapters.md) page lists which chips work, and how to check a Realtek adapter.

## USB power

The Cardputer's USB port gives about 1,000 mA. Many Wi-Fi adapters take much more than that together.

| Message | What it means |
| --- | --- |
| USB power: about X of Y mA. Estimate. Within what the Cardputer's port gives. | All fits. |
| USB power: about X of Y mA. Estimate. Peaks to Z mA; radios start one by one. | It fits, but start-up peaks would not, so radios start one by one. |
| Too many adapters for USB power | Use a powered USB hub. |
| Unpowered hub: about X of 900 mA | That hub is overloaded. Use a powered hub. |
| Node on the crowded hub | Run the node on its own battery, as a wireless node. |
| USB power ran short | Power guard saw trouble and eased extra adapters. The reason follows. |
| USB port at its limit | The USB port ran out of channels, or adapters show USB errors. Extra adapters are eased. |
| X paused to save USB power. Use a powered hub. | Power guard paused that adapter. Move it to a powered hub. |
| X needs power. Reset 3 times, still off. Use a powered USB hub. | Move it to a powered hub. |

The fix is almost always a powered USB hub of 3 to 4 A, or fewer or smaller adapters. If your powered hub says it has no power of its own, set **Settings > USB hub power** to **Hub has power**. See [[Settings and alerts|Settings-and-alerts]] for how Power guard works.

## Bluetooth

| Message | What to do |
| --- | --- |
| Bluetooth scan is off in Settings | Turn **Settings > Bluetooth scan** on. |
| No Bluetooth adapter found. Bluetooth devices cannot be logged. | Restart the Cardputer. |
| Bluetooth is switched off: run sudo rfkill unblock bluetooth | Run that command in a terminal. |
| Bluetooth adapter is not ready: run sudo rfkill unblock bluetooth | Run that command in a terminal. |
| No Bluetooth permission: reboot once after installing | Restart the Cardputer once. |
| Bluetooth service (bluetoothd) is not running | Restart the Cardputer. |
| No speaker found: alerts show on screen only | Alerts still show. Nothing to fix. |

## Nodes that do not show up after flashing

You flashed a board, but it does not show up, or it shows up and does not scan. Go through these steps in order.

1. **Let the flash finish.** When Quartermaster flashes a board, the screen says "Done. It starts again as a node by itself." Do not unplug the board while it says "Do not unplug the board."
2. **Add the node.** A flashed node is not used until you add it. When you plug it in, Quartermaster says "New node found. Node > My nodes to add it." Press **N** on the menu, choose **My nodes**, and press **OK** on the **New node found** line. The first time, Quartermaster asks for your country.
3. **Plug it in again.** If nothing says **New node found**, unplug the board and plug it in again. Then check **Hardware**: a new node shows there as **New node found**, with "Add it under Node > My nodes."
4. **Use the board's own USB port.** If gpsd is installed, plug the node in by the ESP32's own USB port, not a serial (UART) port. gpsd may take a serial port for a GPS.
5. **Check how it was flashed.** On the [flasher web page](https://valleytechsolutions.github.io/Quartermaster/flasher/), use **First install** for a new board. **Update, keep settings** is only for a board that already runs Quartermaster Node. On the Cardputer, use **Node > Flash a node**. If it says "This node was set up another way. Use a first install, which also clears its settings.", press **OK** for a first install.
6. **Check the board.** An Espressif ESP32-C5-DevKitC-1 needs a chip of revision v1.0 or later. An ESP32-C3 needs revision v0.3 or later. A node needs 4 MB of flash or more. **Flash a node** says so when a board cannot be a node.
7. **Check the firmware version.** Look at the node's line in **My nodes**, and its card on **Hardware**:
   - **Old firmware**, or "Needs a firmware update": update it from the node's screen (**Update firmware**), or with **Node > Flash a node**. The node must be plugged in by USB.
   - **Newer firmware**, or "Update Quartermaster to use this node": the node's firmware is newer than your Quartermaster. Update Quartermaster.
8. **Check the limits.** Quartermaster takes up to 20 nodes: up to 8 plugged in, and up to 17 wireless. Remove one first if you see "Quartermaster takes up to 20 nodes" or "Quartermaster takes up to 8 plugged-in nodes".
9. **On a Zero (DIY Pi),** plug USB nodes, and the hub node, into the OTG hub on the port marked **USB**.

**If the board does not answer while flashing,** put it in download mode and try again:

- **Seeed XIAO boards and the ESP32-C3 Super Mini:** hold BOOT while you plug it in.
- **M5Stack Stamp-C5:** hold G28 to GND while you plug it in.
- **Espressif DevKit boards:** hold BOOT and press RESET.

**A wireless node** does not show as **New node found**. It shows as **New wireless node**, and only while pairing is open:

1. One node must stay plugged in as the hub, with **Hub for wireless nodes** turned on. It needs node firmware 1.1.0 or later.
2. In **Node > My nodes**, choose **Add a wireless node**. Pairing stays open for 60 seconds. Press **OK** to open it again.
3. Power the new node from a battery or a USB charger, **not from the Cardputer**. Hold its **BOOT** button for 2 seconds (on a Stamp-C5, hold G28 to GND).
4. When it shows as **New wireless node**, press **OK** to add it.

On a Stamp-C5 whose **Light** is set to G28, the button no longer works. Plug it in and set its **Light** to something else first. More about nodes: [[Radios and nodes|Radios-and-nodes]].

### Node messages

| Message | What to do |
| --- | --- |
| **New node found**, with "Add it under Node > My nodes." | Press **OK** on it in **Node > My nodes**. |
| Ready. It scans in the next wardrive or Recon. | All is fine. |
| Not plugged in | It is in your list but not connected. Plug it in, or remove it from the list. |
| Stopped answering. Plug it in again. | Plug it in again. |
| Did not take its channels | Plug it in again. If it stays, flash it again. |
| No Bluetooth: the node is short of memory | Boards without extra memory (PSRAM), such as the Stamp-C5, may scan Wi-Fi only. |
| No hub. Make a plugged-in node the hub. | Turn on **Hub for wireless nodes** on a USB node. |
| Not heard for 30 s. Out of range or off? | A wireless node is out of range or off. Its channels go to the others until it is heard again. |
| Waiting for the hub. Plug it in. | The hub node is unplugged. Plug it in. |
| Not on this hub. Add it again. | Hold BOOT on the node for 2 seconds and add it again. |
| Needs a firmware update to be a hub | Update the node's firmware. |
| Could not start as a hub. Plug it in again. | Plug it in again. |
| The hub takes up to 17 wireless nodes | Remove one first. A hub with node firmware 1.1.x takes only 8 wireless nodes: update it. |

## Biscuit node

Biscuit node mode makes Quartermaster the 6 GHz node of a Biscuit, Biscuit Pro or Biscuit Ultra. See [[Biscuit node|Biscuit-node]] for how to set it up.

Check these first:

- A **6 GHz USB Wi-Fi adapter** is plugged in: a Wi-Fi 6E adapter with an MT7921AU or MT7925U chip, such as the ALFA AWUS036AXM. The built-in Wi-Fi has no 6 GHz.
- The Wi-Fi country allows 6 GHz.
- The Biscuit is in **Extended** node mode, with firmware v1.7.0 or newer.
- No wardrive, Recon or JCMK node runs. Only one node mode runs at a time.
- After the first install of Quartermaster, you restarted the Cardputer once, so the radio helper can be used.

| The screen says | What to do |
| --- | --- |
| Waiting | Search for nodes in the Biscuit manager app and add this one. It shows as a Pager node. The Biscuit must be on, in Extended node mode. |
| Joined | All is fine. Start a wardrive on the Biscuit. |
| Secure mode | Set the Biscuit to Extended node mode. |
| Old firmware | This Biscuit's firmware takes no 6 GHz nodes. Update it to v1.7.0 or newer. |
| Plug in a 6 GHz USB adapter | No USB adapter is plugged in. |
| No 6 GHz channels on the USB adapter | The adapter has no Wi-Fi 6E chip, or the Wi-Fi country allows no 6 GHz. |
| The 6 GHz adapter is in use for a network | Disconnect the adapter from the network first. |
| The radio helper is still the last version. Try again in a minute. | You updated Quartermaster a moment ago. The old helper closes by itself. Wait a minute and press **OK** again. |
| Stop the wardrive first: node mode scans 6 GHz only. | Stop the wardrive (or Recon), then start the node. |
| Stop the JCMK node first: one node mode at a time. | Stop JCMK node mode under **Node > JCMK node** first. |
| Stop the node to change its name. | Press **OK** to stop the node, then press **N**. |

**The Node tile says Stopped.** Node mode stopped, and the **Biscuit Node** screen says why. Fix that, then press **OK** to start again. If it keeps stopping, check `~/quartermaster/errors.log`.

**The Biscuit does not find Quartermaster, or does not list it as a Pager.** If you added QUARTERMASTER to the name with **N**, go back to the plain name (`Pager:v1.1.0`). That is the name that has been tested with a Biscuit.

**It worked before you updated.** Since 1.4.8, the Biscuit node sends from a new address. If you added Quartermaster to your Biscuit before 1.4.8, remove the old node in the Biscuit manager app and add it again from **Nearby**.

**A wardrive or Recon will not start.** Quartermaster says "Biscuit node mode is on. Stop it under Node." Open **Node > Biscuit node** and press **OK** to stop it.

## JCMK node

JCMK node mode makes Quartermaster the 6 GHz node of an ESP32 Dual Band Wardriver in Core mode. See [[JCMK node|JCMK-node]] for how to set it up.

Check these first:

- A **6 GHz USB Wi-Fi adapter** is plugged in: a Wi-Fi 6E adapter with an MT7921AU or MT7925U chip. The built-in Wi-Fi has no 6 GHz.
- The Wi-Fi country allows 6 GHz.
- The Dual Band Wardriver is in **Core** mode, with **ESP-NOW encryption off**. Firmware v2.4.1 or newer confirms each network it gets.
- No wardrive, Recon or Biscuit node runs. Only one node mode runs at a time.
- After the first install of Quartermaster, you restarted the Cardputer once, so the radio helper can be used.

| The screen says | What to do |
| --- | --- |
| Pick a core | Move to your core with **F** and **X** and press **OK**. A core shows its own address on its **Nodes** screen. If no core is listed, set the Dual Band Wardriver to Core mode with ESP-NOW encryption off. **S** stops the node. |
| No core has answered yet. | No core is listed yet. Check that the core is on, in Core mode, with encryption off, and near. |
| That core stopped answering. Pick one again. | The core stopped answering as you pressed **OK**. Pick it again. |
| Waiting | The core does not answer. Turn it on, set it to Core mode with ESP-NOW encryption off, and keep it near. |
| Scanning | All is fine. Start a wardrive on the Dual Band Wardriver. On the core's **Nodes** screen, Quartermaster shows as **6G EXT**. |
| Encryption on | Turn ESP-NOW encryption off on the core. Its 6 GHz nodes need it off. Nothing is sent while it is on. |
| Not confirmed | The core confirms none of the networks it gets. Turn its encryption off, or update the Dual Band Wardriver to v2.4.1 or newer. Quartermaster keeps sending every network. |
| Plug in a 6 GHz USB adapter | No USB adapter is plugged in. |
| No 6 GHz channels on the USB adapter | The adapter has no Wi-Fi 6E chip, or the Wi-Fi country allows no 6 GHz. |
| The 6 GHz adapter is in use for a network | Disconnect the adapter from the network first. |
| The radio helper is still the last version. Try again in a minute. | You updated Quartermaster a moment ago. Wait a minute and press **OK** again. |
| Stop the Biscuit node first: one node mode at a time. | Stop Biscuit node mode under **Node > Biscuit node** first. |
| Stop the node to pick another core. | Stop the node first, then press **P**. |

**It keeps waiting for the wrong core.** Quartermaster keeps the core you picked, and every later start joins the same one. To pick another core, stop the node and press **P**. The next start lists the cores again.

**You cannot stop the node while it lists the cores.** While the screen says **Pick a core**, **OK** picks a core. Press **S** to stop the node instead.

**The Node tile says Stopped.** The **JCMK Node** screen says why. Fix that, then press **OK** to start again. If it keeps stopping, check `~/quartermaster/errors.log`.

## Deep scan and the radio helper

Deep scan, Direct scans, Radio tuning and both node modes use the radio helper that the install adds.

| Message | What to do |
| --- | --- |
| Restart the Cardputer once so the new permission applies. | Restart the Cardputer once. |
| Radio helper not installed. Update Quartermaster in the AppStore. | Install or update Quartermaster. |
| Radio helper failed: ... | Restart the Cardputer. If it stays, report it with `errors.log`. |
| The radio helper stopped. Scanning normally. | The wardrive goes on with normal scans. |

**Deep scan does not listen.** Check the **DEEP** line on the **Hardware** screen. It says why, for example "Needs a USB Wi-Fi adapter with monitor mode" or "Needs a second USB adapter; X keeps 6 GHz". Most often you need a second USB adapter that can listen, or a restart after the first install. See [[Settings and alerts|Settings-and-alerts]].

## Uploads

| Message | What to do |
| --- | --- |
| No internet connection | The Cardputer is offline. It tries again later. |
| The clock is not set yet. Will try again | It tries again later. |
| WiGLE did not accept the name and token | Check your WiGLE API name and token under **Keys**. Press **T** to test. |
| Too large for Wardrift (10 MB limit) | Wardrift does not take files this large. |
| Nothing to send. No node gave its own position | A mesh file with nothing WDGWars can take. Nothing to fix. |
| Wardrift takes mesh nodes only from a node key | Wardrift refused mesh nodes with this kind of key. |

Aircraft and mesh files never go to WiGLE. With **Settings > Send logs** on **Only when asked**, nothing goes out until you press **U** on **Logs** or **OK** on **Uploads**. More: [[Logs and uploads|Logs-and-uploads]].

## On a DIY Pi

### The screen stays blank

1. Wait. The first start of a new card takes a few minutes, and the Pi may restart once.
2. Switch the Pi off. Check that the HAT sits fully on the 40-pin header, with pin 1 lined up.
3. If you chose **Quit** on the menu, Quartermaster stays closed until the Pi starts again. Restart the Pi.
4. After a manual install, check that you ran every command of steps 3 to 5 of [Assemble and install manually](https://github.com/valleytechsolutions/Quartermaster/blob/main/docs/diy.md#assemble-and-install-manually) and restarted the Pi.
5. Still blank? Log in and read the app's log (see the commands below). A line such as "Cannot open st7735-128 display or controls" says what went wrong.

### The picture is wrong

If the text is not readable, the colors are wrong or an edge of the menu is missing, the display setting may not match your HAT.

- **1.44inch HAT (128×128):** `st7735-128`, the default.
- **1.3inch HAT (240×240):** `st7789-240`.

On a ready image, change the last line of `quartermaster.txt` on the card's **bootfs** drive, or log in and run `sudo nano /boot/firmware/quartermaster.txt`, then restart the Pi. After a manual install, write the right setting into `/etc/quartermaster/display` and restart the Pi.

### The Pi never shows up on the network

- Wait until the menu shows on the HAT.
- The Pi needs a network: the Wi-Fi you gave Raspberry Pi Imager, or an Ethernet cable on a 3B, 3B+ or 4B.
- If `quartermaster.local` is not found, look for the Pi in your router's list of devices, then type `ssh pi@<address>`.
- A Zero W, Zero 2 W or 3B can only join a 2.4 GHz network.
- To join a network from the Pi, log in and run `sudo nmtui`.

If your computer refuses to connect after you flashed the card again, the Pi made new SSH keys. Run `ssh-keygen -R quartermaster.local` on your computer once, then connect again.

### No GPS fix on a Pi

- "No GPS found. Plug in a USB GPS or connect a receiver through gpsd.": plug the GPS into the Pi. On a Zero, use the port marked **USB**. The port marked **PWR IN** is only for power. To plug in a GPS and a Wi-Fi adapter together, use an OTG hub. Check that **Settings > GPS source** is on **Auto**.
- "Waiting for it to send a position": wait a minute. If it never sends one, the GPS may not send standard NMEA data.
- "No fix yet. It needs a view of the sky.": take it outside and wait.

### Wi-Fi misses networks, channels or 6 GHz

Set the Pi's own Wi-Fi country. Until you do, Wi-Fi keeps to the channels that are allowed everywhere, which leaves out 6 GHz and a few other channels. Log in and run this, with your own two-letter country code in place of `US`:

```sh
sudo raspi-config nonint do_wifi_country US
```

**Settings > Country** in Quartermaster is a different setting. It does not change the Pi's Wi-Fi country. The built-in Wi-Fi of a Pi has no 6 GHz. For 6 GHz, add an MT7921AU or MT7925U adapter.

### Power problems on a Pi

When the power supply is too weak, the Pi reports under-voltage. During a wardrive, the Hardware screen then shows "USB power ran short", with the reason "The Pi reports under-voltage". Use a stronger power supply, and a powered USB hub for the adapters.

### Quartermaster closed

After **Quit** on the menu, Quartermaster stays closed until the Pi starts again. Restart the Pi with `sudo reboot`. On a ready image you can also run `sudo systemctl start quartermaster@_quartermaster.service`. If Quartermaster stops because of an error, it starts again by itself after a few seconds.

### Raspyjack on the same card

Only one app at a time can use the screen and the buttons. Stop Raspyjack's display service before you start Quartermaster.

### Commands for a Pi

Log in to the Pi first, as [[DIY Raspberry Pi|DIY-Raspberry-Pi]] shows.

| What | On a ready SD card image | After a manual install |
| --- | --- | --- |
| The version | `quartermaster --version` | `quartermaster --version` |
| What Quartermaster can see: the display setting, adapters and GPS ports | `quartermaster --probe` | `quartermaster --probe` |
| The reason, when something goes wrong | `sudo cat ~/quartermaster/errors.log` | `cat ~/quartermaster/errors.log` |
| The app's own log | `sudo journalctl -b -u quartermaster@_quartermaster.service` | `journalctl -b -u "quartermaster@$USER.service"` |
| The display setting | `cat /etc/quartermaster/display` | `cat /etc/quartermaster/display` |
| Whether SPI is there | `ls -l /dev/spidev0.0` | `ls -l /dev/spidev0.0` |

On a ready image, `cat /etc/quartermaster/image-release` also shows the HAT the image was made for and the day it was built. `quartermaster --probe` shows the display setting, not the HAT on the Pi. To check the screen itself, look for readable text, the right colors, and all four edges of the menu.

### Messages that ask you to restart, update or reinstall

| Where a message says | What to do on a Pi |
| --- | --- |
| Restart the Pi once, such as "Restart the Pi once so the new permission applies." | Restart the Pi with `sudo reboot`. |
| Update Quartermaster | Install the newest Pi package: run only step 3 of [Assemble and install manually](https://github.com/valleytechsolutions/Quartermaster/blob/main/docs/diy.md#assemble-and-install-manually), then restart the Pi. |
| Reinstall Quartermaster | Run the commands of step 3 of [Assemble and install manually](https://github.com/valleytechsolutions/Quartermaster/blob/main/docs/diy.md#assemble-and-install-manually), but type the last one with `--reinstall`: `sha256sum --check SHA256SUMS && sudo apt install --reinstall ./quartermaster-pi_1.4.10_all.deb`. Then restart the Pi. Without `--reinstall`, apt does nothing when this version is already installed. |
| Radio helper not found. Reinstall the Pi package from GitHub. | Run `sudo systemctl enable --now quartermaster-radio.socket`. If the message stays, reinstall the Pi package as the line above shows. |

## Asking for help

If you are still stuck, open an issue on the [project's GitHub page](https://github.com/valleytechsolutions/Quartermaster/issues). Please include:

- your Quartermaster version (from **About**, the last line of **Settings**),
- your device: CardputerZero, or the Pi model and HAT size,
- the adapter chip or its USB ID, if it is about an adapter,
- the exact message on the screen,
- your `errors.log`.

Remove your upload keys and any locations you want to keep private before you attach a file. Never attach `accounts.json`.

The project's own [Troubleshooting](https://github.com/valleytechsolutions/Quartermaster/blob/main/docs/guide/troubleshooting.md) page lists every message of the Hardware screen.
