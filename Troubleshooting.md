Something not working? Start at the top of this page. Most problems show up on the **Hardware** screen, in plain words. This page is for Quartermaster 1.5.8, on the CardputerZero first. The part **On a DIY Pi** near the end covers the Raspberry Pi.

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
| "No GPS found. Logging pauses until one has a fix." | The GPS was unplugged, or it stopped sending, during the wardrive. Plug it in again. Logging starts again by itself once it has a fix. |
| "GPS fix is too weak. Logging waits for a better one." | Wait, or lower **Settings > GPS accuracy needed**. |
| "Storage is almost full (under 32 MB free)" | Delete old logs: open **Logs**, open a log and press **D**. Or copy them off first. See [Logs and uploads](/valleytechsolutions/Quartermaster/wiki/Logs-and-uploads). |
| "No Wi-Fi adapter found and Bluetooth is off" | Plug in an adapter, or turn **Settings > Bluetooth scan** on. |
| "Stop Recon first?" | Recon and a wardrive never run together. Confirm to switch. |
| "Stop Recon to change this setting." | The **Deep scan** settings cannot be changed while Recon runs. Stop Recon first. |
| "Biscuit node mode is on. Stop it under Node." (or JCMK) | A node mode is running, so a wardrive and Recon wait. See [Biscuit node](#biscuit-node) or [JCMK node](#jcmk-node) below. |
| "Cannot write the log: ..." | Storage is full or broken. Free some space. |
| No 5 or 6 GHz networks | Open **Hardware** and check the bands of each adapter. The CardputerZero's built-in Wi-Fi covers 2.4 GHz only. For 6 GHz you need a Wi-Fi 6E adapter, such as one with an MT7921AU or MT7925U chip. Check that **Settings > Wi-Fi bands kept** is on **All**. |
| Adapters keep dropping off, or the hub disconnects | Not enough power. Use a powered USB hub of 3 to 4 A, fewer adapters, or smaller ones. See [USB power](#usb-power) below. |
| A message asks you to restart once | The install added permissions that only apply after a restart. Restart the Cardputer once. |
| Uploads do not go out | Open **Logs** (**L**), then **Sites** (**S**). Check the internet connection, **Settings > Send logs** and each site's key. See [Uploads](#uploads) below. |
| WiGLE stays orange and the key test reports a clock error | [Check network time and retry the saved log](Logs-and-uploads#wigle-clock-error). Keep the existing key and log. |
| Internal Bluetooth appears disabled on Gh0st OS | [Check the system switch and app settings](#built-in-bluetooth-on-gh0st-os). |
| There is no **Keys** tile on the menu, or **K** does nothing there | Since 1.4.17, **Keys** is in **Settings**, the line above **About**. Press **S**, move up twice with **F** and press **OK**. **K** still opens Keys from the summary of a wardrive and from **Uploads**. The **Stats** tile took its place on the menu. See [Where Keys is](/valleytechsolutions/Quartermaster/wiki/Logs-and-uploads#where-keys-is). |
| **Stats** shows no numbers, or a message instead | See [Stats](#stats) below. |
| The phone setup page says **Not on a network** | Join Wi-Fi in the CardputerZero settings first. The screen updates by itself. |
| A node does not show up | See [Nodes that do not show up after flashing](#nodes-that-do-not-show-up-after-flashing) below. |
| "That screen hit a problem. Back at the menu." | A screen failed. Scanning goes on. If it happens again, send `~/quartermaster/errors.log`. |
| "The settings could not be saved" | The home folder may be full or read-only. Free some space. |
| "Settings were damaged. The backup was loaded." | The settings file was damaged, for example by a storage fault or by a mistake typed into it by hand. Quartermaster loaded the last good copy. Check your settings. The damaged file is kept as `config.json.bad`. |
| "Settings were damaged and are back to defaults." | The settings file was damaged, and there was no good copy to load. Set your settings again, such as your country and your ignored networks, and add your nodes again. Your upload keys are in another file and are kept. |
| "Quartermaster X is installed. It starts when you stop." | A newer version was installed while this one runs a wardrive, Recon, a flash or a node mode. Stop it, and the new version starts by itself. |
| "Updated from X to Y." | A newer version was installed while Quartermaster was open, for example in the background on Gh0st OS. It saved your work and started the new version. Nothing to do. |
| "X is ready. Open the Store, press R to refresh, then 7 to update." | **Check for updates** on Gh0st OS. Its Store lists a new version only after a refresh. |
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

The project's [Wi-Fi adapters](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.8/docs/guide/wifi-adapters.md) page lists which chips work, and how to check a Realtek adapter.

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

### Built-in Bluetooth on Gh0st OS

Gh0st OS ships with Bluetooth off and remembers the radio setting across restarts. If the built-in radio appears disabled, check both the OS and the app.

1. In **Gh0st OS > Settings > Bluetooth**, check the first switch. Turn it on if you want Bluetooth enabled.
2. In **Quartermaster > Settings**, check **Bluetooth scan** and **Bluetooth radio**. **USB only** excludes the built-in controller. **Auto** allows either type. **Built-in only** selects the internal one.
3. If Bluetooth works in the OS but Quartermaster cannot access it, check **Gh0st OS > Settings > Apps > Quartermaster > Network**. For isolated apps, turning Network off also removes access to BlueZ, the Linux Bluetooth service. This permission also grants network access. After changing it, fully close and reopen Quartermaster.

In 1.5.3 and 1.5.4, **Bluetooth scanning is enabled** on the Hardware screen reflects the app setting. It does not confirm that the OS has powered the radio. If the problem persists, report the exact Hardware message, the Gh0st OS and Quartermaster versions, and whether the controller appears in Gh0st OS.

[Gh0st OS radio defaults](https://github.com/therezor/CardPuterZeroOS/blob/7c848f586df5f3fee87c8674f5f3a85508b30bc0/docs/beta.md#L74-L77) · [App permissions](https://github.com/therezor/CardPuterZeroOS/blob/7c848f586df5f3fee87c8674f5f3a85508b30bc0/docs/isolation.md#L22-L30)

### Bluetooth messages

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

1. **Let the flash finish.** Do not unplug the board while the screen says "Do not unplug the board." When the flash is done, the screen says "Done. It starts again as a node…" for a few seconds.
2. **Add the node.** A flashed node is not used until you add it. As soon as the board is back as a node, the flashing screen says "Done. It is back as a node" with its name. Press **OK** to add it. **My nodes** then opens with the new node chosen. If you pressed **Esc** there, the board waits in **My nodes** as **New node found**. If you flashed the board somewhere else, Quartermaster says "New node found. Node > My nodes to add it." when you plug it in. Either way, press **N** on the menu, choose **My nodes**, and press **OK** on the **New node found** line. The first time, Quartermaster asks for your country.
3. **Plug it in again.** If the flashing screen says "Done, but it has not come back as a node yet.", or nothing says **New node found**, unplug the board and plug it in again. Then check **Hardware**: a new node shows there as **New node found**, with "Add it under Node > My nodes."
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
| **New node found**, with "Add it under Node > My nodes." | Press **OK** on it in **Node > My nodes**. Right after flashing, **OK** on the flashing screen adds it. |
| **No nodes yet**, in **My nodes** | No board that runs the node firmware is plugged in. Plug one in, or press **OK** to open **Flash a node** and flash a board first. |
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
| Node mode needs a 6 GHz adapter with an MT7921AU or MT7925U chip. | The adapter has 6 GHz, but node mode works only with these two chips, such as the ALFA AWUS036AXM. |
| The 6 GHz adapter has no monitor mode. | The adapter's driver has no monitor mode (the way of listening that node mode uses), so it cannot hear or send node messages. |
| Node mode talks on 2.4 GHz channel 6, and the 6 GHz adapter does not have it. | The Wi-Fi country leaves out channel 6. |
| The 6 GHz adapter is in use for a network. Disconnect it first. | Disconnect the adapter from the network first. |
| The 6 GHz adapter went away. Plug it back in and press OK to start again. | The adapter was pulled out or lost power while node mode ran. Plug it back in and press **OK**. If it keeps losing power, see [USB power](#usb-power). |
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
| Node mode needs a 6 GHz adapter with an MT7921AU or MT7925U chip. | The adapter has 6 GHz, but node mode works only with these two chips, such as the ALFA AWUS036AXM. |
| The 6 GHz adapter has no monitor mode. | The adapter's driver has no monitor mode (the way of listening that node mode uses), so it cannot hear or send node messages. |
| Node mode talks on 2.4 GHz channel 6, and the 6 GHz adapter does not have it. | The Wi-Fi country leaves out channel 6. |
| The 6 GHz adapter is in use for a network. Disconnect it first. | Disconnect the adapter from the network first. |
| The 6 GHz adapter went away. Plug it back in and press OK to start again. | The adapter was pulled out or lost power while node mode ran. Plug it back in and press **OK**. If it keeps losing power, see [USB power](#usb-power). |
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
| The clock is not set yet. Will try again | [Check network time and retry the saved log](Logs-and-uploads#wigle-clock-error). |
| Secure connection failed. Will try again | The secure connection to the site could not be made. Check the date and time of the Cardputer, and the Wi-Fi you are on. It tries again later. |
| No answer in time. Will try again | The site was too slow to answer. It tries again later. |
| Connection problem: the site closed the connection | The site, or the network on the way, ended the connection. It tries again later. "Connection problem: the answer could not be read" means the same for an answer that came only in part or made no sense. |
| WiGLE did not accept the name and token | Check your WiGLE API name and token under **Settings > Keys**. Press **T** to test. |
| Too large for Wardrift (10 MB limit) | Wardrift does not take files this large. |
| Nothing to send. No node gave its own position | A mesh file with nothing WDGWars can take. Nothing to fix. |
| Wardrift takes mesh nodes only from a node key | Wardrift refused mesh nodes with this kind of key. |

Aircraft and mesh files never go to WiGLE. With **Settings > Send logs** on **Only when asked**, nothing goes out until you press **U** on **Logs** or **OK** on **Uploads**. More: [[Logs and uploads|Logs-and-uploads]].

## Stats

**Stats** (**T** on the menu) shows your own numbers on WiGLE, WDGWars and Wardrift. It asks the sites only while it is open. When a site cannot be read, its page keeps the numbers it read last, with how old they are, or says why there are none. How it works is on the [[Stats]] page.

| Message | What it means |
| --- | --- |
| No internet connection | The Cardputer is offline. Join Wi-Fi in the CardputerZero settings, then press **R**. The page keeps the numbers it read last. |
| No answer in time | The site was too slow. Quartermaster asks again after a minute. |
| The clock is not set yet | [Check the system clock and network time](Logs-and-uploads#wigle-clock-error). A certificate date error can also cause this message. |
| Secure connection failed | The secure connection to the site could not be made. Check the date and time of the Cardputer, and the Wi-Fi you are on. Quartermaster asks again after a minute. An upload says the same, with "Will try again". |
| Connection problem: the site closed the connection | The site, or the network on the way, ended the connection. Quartermaster asks again after a minute. "Connection problem: the answer could not be read" means the same for an answer that came only in part or made no sense. |
| WiGLE did not accept the name and token | Check your WiGLE API name and token under **Settings > Keys**. |
| WDGWars did not accept the key | Check your WDGWars API key under **Settings > Keys**. WiGLE can say the same: check its API name and token. |
| WiGLE asks to wait a while | WiGLE allows each account only a few questions a day. Quartermaster asks again in 15 minutes. WDGWars and Wardrift can say the same. |
| WiGLE is busy (503) | The site has a problem of its own. Quartermaster asks again in 5 minutes. WDGWars and Wardrift can say the same. |
| WiGLE answered 404 | The site answered with an error of its own, here number 404. Quartermaster asks again later. WDGWars and Wardrift can say the same. |
| WiGLE sent an answer this version cannot read | The site changed what it sends. Look for a newer version with **Settings > Check for updates**. WDGWars and Wardrift can say the same. |
| Wardrift did not accept that username and password | Check both, then press **OK** on the Wardrift page and sign in again. |
| Wardrift ended the sign-in. Sign in again | Press **OK** on the Wardrift page and sign in again. |
| Wardrift turned the question away | Wardrift did not answer the question this time. Quartermaster asks again in 5 minutes. |
| Wardrift turned the sign-in away. Try again later | Wardrift did not take the sign-in this time. It is not about your name or password. Wait a few minutes, then press **OK** on the Wardrift page again. |
| Just asked. Try again in a minute | **R** asks each site at most once a minute. After a site asked to wait, it says how long is left, such as "Try again in 14 min" or, at the end, "Try again in a minute". After a try without internet, **R** can ask again after 5 seconds, and until then it says "Just asked. Try again in a moment". |
| It is asked again in 15 min. | The site asked to be left alone for a while, and nothing is saved from it yet. Leave Stats open, or come back later. |
| Waiting to ask | You changed a key less than a minute after the site was last asked. Leave Stats open: the site is asked with the new key by itself within a minute. |
| Already signing in | A sign-in to Wardrift is on its way. Wait a few seconds. |
| Storage problem. Wardrift is back after a restart | A sign-out or an erase could not be written to storage, which is full or broken. Free some space, then press **D** on the Wardrift page again. |
| Add a key under Settings > Keys first | No site is linked yet. On the page of WiGLE or WDGWars, it means that site has no key yet. Add your keys under **Settings > Keys**, or sign in on the Wardrift page. |

A site's logo that stays a badge with two letters is not a fault. The WiGLE and WDGWars logos are read the first time that site sends your stats, and tried again after an hour when that did not work. A site you have no key for keeps its badge, and so does a site that is busy or does not accept your key.

On a DIY Pi, the messages are the same. To join a network, log in to the Pi and run `sudo nmtui`. To ask a site again, hold **K3** and choose **Refresh**.

## On a DIY Pi

### The screen stays blank

1. Wait. The first start of a new card takes a few minutes, and the Pi may restart once.
2. Switch the Pi off. Check that the HAT sits fully on the 40-pin header, with pin 1 lined up.
3. If you chose **Quit** on the menu, Quartermaster stays closed until the Pi starts again. Restart the Pi.
4. After a manual install, check that you ran every command of steps 3 to 5 of [Assemble and install manually](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.8/docs/diy.md#assemble-and-install-manually) and restarted the Pi.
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

### Keys and the phone setup on a Pi

- **Keys** is no longer in the menu list. Since 1.4.17 it is in **Settings**, the setting before **About**. From the first setting, move the joystick up twice. On the **Uploads** screen, holding **K3** offers **Keys** too. **Stats** took its place in the menu list.
- "Connect the Pi and phone to the same network.": the phone setup screen says this while the Pi is not on a network. Log in and run `sudo nmtui` to join one. See [[Logs and uploads|Logs-and-uploads]].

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
| Update Quartermaster | Install the newest Pi package: run only step 3 of [Assemble and install manually](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.8/docs/diy.md#assemble-and-install-manually), then restart the Pi. |
| Reinstall Quartermaster | Run the commands of step 3 of [Assemble and install manually](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.8/docs/diy.md#assemble-and-install-manually), but type the last one with `--reinstall`: `sha256sum --check SHA256SUMS && sudo apt install --reinstall ./quartermaster-pi_1.5.8_all.deb`. Then restart the Pi. Without `--reinstall`, apt does nothing when this version is already installed. |
| Radio helper not found. Reinstall the Pi package from GitHub. | Run `sudo systemctl enable --now quartermaster-radio.socket`. If the message stays, reinstall the Pi package as the line above shows. |

## Asking for help

If you are still stuck, open an issue on the [project's GitHub page](https://github.com/valleytechsolutions/Quartermaster/issues). Please include:

- your Quartermaster version (from **About**, the last line of **Settings**),
- your device: CardputerZero, or the Pi model and HAT size,
- the adapter chip or its USB ID, if it is about an adapter,
- the exact message on the screen,
- your `errors.log`.

Remove your upload keys and any locations you want to keep private before you attach a file. Never attach `accounts.json` or `stats.json`.

The project's own [Troubleshooting](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.8/docs/guide/troubleshooting.md) page lists every message of the Hardware screen.

## Clock and sound improvements in 1.5.5

For a WiGLE certificate-date error, open **Settings > System clock**, stop recording and review the network-time repair. Retest the saved log after synchronization. See [[Clock and upload recovery|Clock-and-upload-recovery]]. The calibrated alert player in 1.5.5 addresses high-level breakup and repeated-preview transitions. Keep the launcher speaker level in mind when comparing loudness.

## Recording and radio diagnostics in 1.5.6

For interrupted recordings, failed saves or retained `.recovery` files, follow [[Recording recovery|Recording-recovery]]. To inspect scan timing and export a report without upload keys or location data, see [[Performance and diagnostics|Performance-and-diagnostics]]. AIR and MESH uploads are available from the filters in **Logs**; [[Logs and uploads|Logs-and-uploads#find-aircraft-and-mesh-uploads]] explains the service results.
