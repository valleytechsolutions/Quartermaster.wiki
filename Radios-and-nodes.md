Quartermaster finds your radios by itself and scans on all of them at the same time. This page covers Wi-Fi adapters and bands, the **Node** menu, your own ESP32 nodes (plugged in or wireless), Quartermaster as a 6 GHz node of a Biscuit or a Dual Band Wardriver, aircraft, and LoRa mesh.

It is written for Quartermaster 1.5.9. To see your version, open **Settings** and go to its last line, **About**. An older version may not have the **Node** tile yet. See [Older versions](#older-versions).

| Radio | What it adds | CardputerZero | DIY Raspberry Pi |
| --- | --- | --- | --- |
| Built-in Wi-Fi | Wi-Fi networks | 2.4 GHz | Zero W, Zero 2 W and 3B: 2.4 GHz. 3B+ and 4B: 2.4 and 5 GHz. |
| USB Wi-Fi adapters | More Wi-Fi, on 2.4, 5 and 6 GHz, depending on the chip | Yes | Yes. On a Zero, use an OTG hub. |
| Built-in Bluetooth | Bluetooth LE and classic devices | Yes | Yes |
| ESP32 nodes | Extra Wi-Fi scanners, and Bluetooth LE if you ask, plugged in or wireless | Yes | Yes |
| A 6 GHz USB adapter in node mode | Quartermaster becomes the 6 GHz node of a Biscuit or a Dual Band Wardriver | Yes | Yes |
| RTL-SDR stick (RTL2832U) | Aircraft (ADS-B) | Yes | Yes |
| M5Stack Cap LoRa-1262 | Meshtastic and MeshCore nodes, LoRaWAN alerts, and a GPS | Yes | No. The cap only fits the CardputerZero. |
| USB-EXPANSION board on the top port | One more USB socket. See [[Top port USB board|Top-port-USB-board]]. | Yes | No. A Pi has no top port. |
| GPS | The position of everything you log | A USB GPS, gpsd, the Cap LoRa-1262 or a Grove GPS unit | A USB GPS or gpsd |

## Check your radios on the Hardware screen

Open **Hardware** before your first drive. It shows every Wi-Fi adapter with the bands it covers, Bluetooth, the GPS, your nodes, the RTL-SDR stick and the LoRa cap. Lines in amber need your attention.

- **On the CardputerZero,** press **H** on the menu. Scroll with **F** and **X**.
- **On a DIY Pi,** choose **Hardware** on the menu and press **OK**. It shows one device at a time. Move the joystick up and down to go through them.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/hardware.png" width="320" alt="The Hardware screen: a tri-band ALFA adapter with 2.4, 5 and 6 GHz, a dual-band adapter, the built-in Wi-Fi, a USB GPS and Bluetooth">
</p>

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/128/hardware.png" width="256" alt="The Hardware screen on the 1.44inch HAT on its GPS card"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/240/hardware.png" width="240" alt="The Hardware screen on the 1.3inch HAT on its GPS card"> |

## Automatic radio scanning in 1.5.9

Wi-Fi adapters use their supported bands through the normal automatic scan path. The manual per-adapter band picker has been removed from Hardware and Settings. Previous limits return to Auto on load; explicitly disabled radios and Bluetooth controller choices are retained. This does not change Scout's own Scanner band setting.

**USB monitor mode** remains selectable as Off, On or Debug all USB. Off is the default and existing preferences are retained. Monitor mode can perform differently from normal scanning; higher network counts are not guaranteed. See [[Wi-Fi adapters|Wi-Fi-adapters]] and [[USB monitor mode|USB-monitor-mode]].

The [[aircraft guide|Aircraft-and-LoRa]] covers RTL-SDR and the explicit experimental HackRF / PortaPack HRF receiver, together with normal GPS, saving and upload requirements.

## Wi-Fi adapters and bands

The short version:

- **The chip inside the adapter matters, not the brand.** Look up the chip of a model before you buy it. Different versions sold under the same name can use different chips.
- **Plug adapters in or out at any time,** even during a wardrive. They join or leave within seconds.
- **Every adapter sweeps every band it supports.** A tri-band adapter covers 2.4, 5 and 6 GHz in one sweep, while the built-in Wi-Fi keeps sweeping 2.4 GHz beside it.
- **Each adapter sweeps again as soon as it can.** With the default settings, Quartermaster adds no wait of its own between sweeps. See [How fast an adapter scans](#how-fast-an-adapter-scans).
- **Small "nano" adapters are the safest choice for power.** Big adapters with several antennas may need a powered USB hub.

### Which chips work

| Chip | Example adapters | Works? |
| --- | --- | --- |
| MediaTek MT7921AU | ALFA AWUS036AXM / AXML, Netgear A8000, COMFAST CF-952AX, HackerGadgets AC1200 USB-C | Yes, 2.4, 5 and 6 GHz |
| MediaTek MT7925U | Netgear A9000 | Yes, 2.4, 5 and 6 GHz |
| MediaTek MT7612U, MT7610U, MT7601U | ALFA AWUS036ACM, Netgear A6210, ALFA AWUS036ACHM | Yes, after installing firmware-misc-nonfree |
| Realtek RTL8812AU, RTL8811AU / 8821AU | ALFA AWUS036ACH, TP-Link Archer T2U, Netgear A6100 | Yes |
| Realtek RTL8814AU | ALFA AWUS1900, Netgear A7000 | Yes, with enough power |
| Realtek RTL8812BU / 8822BU, RTL8822CU | TP-Link Archer T3U / T3U Plus | Yes |
| Realtek RTL8811CU / 8821CU, RTL8723DU | Most "AC600" and "AC650" nano adapters | Yes |
| Realtek RTL8851BU, RTL8832BU / RTL8852BU | TP-Link Archer TX10UB Nano, TX20U, ALFA AWUS036AXER | Driver available for the listed USB IDs, including the ALFA's `0bda:b832` on the CardputerZero |
| Realtek RTL8192EU, RTL8188EU, RTL8192CU, RTL8192FU and other N150 / N300 chips | TP-Link TL-WN722N v2/v3, TL-WN822N, Edimax EW-7811Un | Yes, 2.4 GHz |
| Atheros AR9271, AR9170 | ALFA AWUS036NHA | Yes, 2.4 GHz |
| Ralink RT2800 family (RT3070, RT5370, RT5572) | ALFA AWUS036NH, Panda PAU09 | Yes, after installing firmware-misc-nonfree |
| Realtek RTL8852AU / RTL8832AU, RTL8852CU / RTL8832CU, RTL8922AU / RTL8912AU (Wi-Fi 7) | ASUS USB-AX56, D-Link DWA-X1850 A1, TP-Link Archer TX50U, some ASUS and Edimax Wi-Fi 7 models | No driver on the stock CardputerZero system. Newer Linux versions have them. See the [adapter guide](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/wifi-adapters.md#which-chips-work). |

Recommended: an MT7921AU adapter, such as the HackerGadgets AC1200 USB-C WiFi Card, for 2.4, 5 and 6 GHz in one. Simple extras: TP-Link Archer T2U or T3U, TP-Link Archer TX10UB Nano, RTL8811CU nano adapters.

**Firmware.** The **MT7601U, MT7610U, MT7612U** and **Ralink** adapters need a package that the CardputerZero image leaves out. Install it once, while online, then unplug the adapter and plug it in again:

```sh
sudo apt install firmware-misc-nonfree
```

The Hardware screen names the package when one is missing: "Firmware missing. Install firmware-misc-nonfree."

**"Driver CD" adapters.** Many cheap Realtek adapters first show up as a small disc with a Windows driver on it. Quartermaster installs a small tool that switches most of them to Wi-Fi after a few seconds. If one stays a disc, the Hardware screen says "Wi-Fi adapter in setup mode. It shows as a driver disc. Replug it."

**Power.** A tri-band adapter takes about 600 mA, and up to 900 mA when it starts. The CardputerZero's USB port gives about 1,000 mA. The Hardware screen adds up what is plugged in and tells you when to use a powered USB hub. During a wardrive, **Power guard** (on by default, in **Settings**) starts radios one by one and eases extra adapters when power runs short. [Power and USB hubs](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/power.md)

**Settings that choose adapters and bands.** **Settings > Wi-Fi adapters** (**All**, **USB only**, **Built-in only**) chooses which adapters scan. **Settings > Wi-Fi bands kept** (**All**, **2.4 GHz**, **5 GHz**, **6 GHz**, **5 + 6 GHz**) only leaves networks out of the log. It never finds more. Leave both on **All** to find the most.

### 6 GHz

- To scan 6 GHz, you need a USB adapter with **6 GHz** in its bands on the Hardware screen. The **MediaTek MT7921AU** and **MT7925U** are examples. A "Wi-Fi 6" or "Wi-Fi 7" label alone does not tell you which bands work for that model and country.
- The built-in Wi-Fi of the CardputerZero and of every supported Pi has no 6 GHz.
- In the United States, 6 GHz may only be scanned by listening: the adapter waits to hear each network instead of calling out to it. Linux enforces this rule, and Quartermaster leaves it alone.
- **Settings > Country** sets the Wi-Fi channels your nodes use, the LoRa cap's band and the channels Deep scan listens on. It never changes the country (regulatory domain) that Linux uses for your adapters.
- **On a DIY Pi, set the Pi's own Wi-Fi country.** A ready SD card image does not set one. Until you set it, Wi-Fi keeps to the channels that are allowed everywhere, which leaves out 6 GHz and a few other channels. Set it in Raspberry Pi Imager when you write the card (choose your capital city on its **Localisation** page), or log in and run `sudo raspi-config nonint do_wifi_country US` with your own two-letter country code in place of `US`.
- Deep scan never takes the only 6 GHz adapter away from normal scans.

The full list of chips, kernel notes and USB IDs is in the [Wi-Fi adapter guide](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/wifi-adapters.md).

### How fast an adapter scans

A sweep is one pass of an adapter over every channel it has. How long a sweep takes is up to the adapter and its bands. No setting makes a radio sweep faster. On a CardputerZero, the built-in Wi-Fi sweeps 2.4 GHz in about 0.7 seconds. An MT7921AU adapter sweeps all three bands in about 5 seconds: 0.8 for 2.4 GHz, 1.8 for 5 GHz and 2.6 for 6 GHz.

What Quartermaster does is add no wait of its own between sweeps:

- **The next sweep is asked for right away.** Linux tells Quartermaster the moment an adapter has finished a sweep. Quartermaster reads the results right then and asks for the next sweep. NetworkManager (the program that manages Wi-Fi connections) takes that request only from 1.5 seconds after the last sweep began. Asked any sooner, it can hold the request back for seconds. So after a very short sweep, like the 0.7 seconds of the built-in Wi-Fi on 2.4 GHz, Quartermaster asks 1.6 seconds after the last sweep began.
- **Long sweeps are read as they go.** A sweep over three bands can take several seconds. Every 2 seconds, Quartermaster reads what the adapter has heard so far. So a network reaches the screen and the alerts within about 2 seconds of being heard.
- **Nothing heard in between is lost.** Everything an adapter heard since its results were last read goes into the log, up to 25 seconds back. Each network is logged at the place where it was heard.
- **It falls back by itself.** Where Quartermaster cannot hear from Linux when a sweep ends, it reads the results once a second until no new ones arrive, as older versions always did.

An adapter that is connected to a network sweeps about every 8 seconds, because NetworkManager allows a connected adapter no more. That is the built-in Wi-Fi while it is on your home network. Away from the networks it knows, it is not connected, and it sweeps again as soon as NetworkManager allows. A DIY Pi works the same way. A Pi whose built-in Wi-Fi is connected to your network sweeps with it about every 8 seconds.

**Pause between sweeps** (in **Settings**) adds a rest after each sweep, to save battery. The rest starts when a sweep is over, so the radio rests for the whole time you chose. Before 1.4.17, part of the pause could fall inside a long sweep. **Power guard** spaces out the sweeps of an adapter only while USB power runs short. To hear each channel more often, add adapters or [nodes](#esp32-nodes).

**What 1.4.17 changed.** Before 1.4.17, Quartermaster read the results once a second and went on only when their number had stopped growing. That took a second or two after every sweep. Measured on a CardputerZero with an MT7921AU adapter, in the same place for 90 seconds with the old and with the new way of scanning, the adapter swept 16 times instead of 6, and Quartermaster heard 61 networks instead of 32.

**Measure your own adapters.** To see how fast the adapters of your own device sweep, the repository has a tool, [scan_probe.py](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/tools/scan_probe.py). Stop the wardrive, then run it on the device, in a copy of the repository:

```sh
python3 tools/scan_probe.py
```

With two USB adapters it takes about a quarter of an hour. It prints numbers only, never a network name or an address, and it changes no setting. The report is also saved in `/tmp/qm-scan-probe.txt`. It says how often each adapter sweeps, how many networks the old and the new way of scanning hear, how soon a network is handed on after it was heard, and whether USB power ran short or a radio stopped answering during the run. More in [Getting the most networks](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/more-networks.md#how-fast-an-adapter-scans).

## The Node menu

Everything about nodes is in the **Node** menu. It is the last tile of the menu, with the Biscuit Shop and JCMK logos.

- **On the CardputerZero,** press **N** on the menu, or move to the **Node** tile and press **OK**.
- **On a DIY Pi,** choose **Node**, the last item of the menu, and press **OK**.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/home.png" width="320" alt="The CardputerZero menu: the last tile is Node, with the Biscuit Shop and JCMK logos">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/node-menu.png" width="320" alt="The Node menu: My nodes, Flash a node, Biscuit node and JCMK node">
</p>

The Node menu has four parts:

| Entry | What it does |
| --- | --- |
| **My nodes** | Your own Quartermaster Nodes, on USB or wireless. Add, name, update or remove them here. |
| **Flash a node** | Puts the node firmware on an ESP32-C5, C3, C6 or S3 board, or updates a node. |
| **Biscuit node** | Quartermaster joins a Biscuit as a Pager and scans 6 GHz for it. See [Biscuit node](/valleytechsolutions/Quartermaster/wiki/Biscuit-node). |
| **JCMK node** | Quartermaster joins a Dual Band Wardriver and scans 6 GHz for it. See [JCMK node](/valleytechsolutions/Quartermaster/wiki/JCMK-node). |

The line under the **Node** tile says what is going on: the state of a node mode while one runs, new nodes to add (such as **1 new**), how many nodes you have (such as **3 nodes**), or **ESP32 · 6 GHz** when you have none. In the Node menu, the right side of each entry shows its own state, such as how many nodes you have, **Flashing**, or **Off**.

On a DIY Pi, every node screen has its own layout on both HATs: the Node menu, **My nodes** with the state of each node, a node's screen, **Flash a node**, flashing with its progress bar, adding a wireless node, and both node modes. Every step uses the joystick and **OK**, and **K2** goes back. A node's screen says in full what is wrong with the node, such as why the hub would not add it, or that the hub is unplugged. To type a node's name, hold **K3** for the keyboard on the screen. Holding **K3** also offers **Pan details**, which shows the wider CardputerZero layout of the same screen.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/128/node-menu.png" width="256" alt="The Node menu on the 1.44inch HAT: My nodes, Flash a node, Biscuit node and JCMK node, and how many nodes there are"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/240/node-menu.png" width="240" alt="The Node menu on the 1.3inch HAT: My nodes, Flash a node, Biscuit node and JCMK node, and how many nodes there are"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/128/nodes.png" width="256" alt="My nodes on the 1.44inch HAT: a new node and a node of your own, with a line under the list that says OK adds the new node"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/240/nodes.png" width="240" alt="My nodes on the 1.3inch HAT: a new node to add, and a node that scans"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/128/flashed.png" width="256" alt="Flashing done on the 1.44inch HAT: the board is back as a node, and OK adds it"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/240/flashed.png" width="240" alt="Flashing done on the 1.3inch HAT: the board is back as a node, and OK adds it"> |

### Older versions

The CardputerZero AppStore can give you an older version than 1.5.9. In versions before 1.4.10, **Nodes**, **Flash a node** and **Biscuit node** are in **Settings**. From 1.4.0, the last tile of the menu is **Biscuit Node**, with the key **B**. JCMK node mode is new in 1.4.10. Before 1.4.17, a flashed board is added under **Node > My nodes**, not from the flashing screen. On a DIY Pi, **My nodes**, a node's screen, **Flash a node**, the flashing screen and adding a wireless node then show the CardputerZero layout. To update, see [[CardputerZero installation|CardputerZero-installation]], or get the [newest CardputerZero package](https://github.com/valleytechsolutions/Quartermaster/releases/latest) (AppStore share code **WARD**). For a DIY Pi, see the [Raspberry Pi release pi-v1.5.9](https://github.com/valleytechsolutions/Quartermaster/releases/tag/pi-v1.5.9) and [[DIY Raspberry Pi|DIY-Raspberry-Pi]].

## CardConverter V2 and BabelFin work

The first target is the JustCallMeKoko C5 Flipper adapter. CardConverter V2 and Rabbit-Labs BabelFin publish matching 18-pin routes. UART communication through the assembled hardware still needs a physical test. See [[CardConverter V2 integration|CardConverter-V2]] for the implementation plan and [[BabelFin settings and bench checks|BabelFin]] for the read-only diagnostic and different auxiliary socket mappings. [The 1.5.4 integration](https://github.com/valleytechsolutions/Quartermaster/pull/25) added opt-in board selection and a C5 Quartermaster Node UART profile, with manual power and shared-pin reservation. Marauder is not supported by that protocol. These optional settings have been included since 1.5.4; physical UART acceptance remains outstanding.

## PINGEQUA Scout Cap on CardputerZero

[[Scout Cap|Scout-Cap]] describes the factory-firmware identity check, detached USB node image and separate
**Scout Cap GPIO (experimental)** image included in Quartermaster 1.5.9. The GPIO image uses the prepared
top connector for C5 data while GPS stays on its separate UART. Follow [[first installation and recovery|Scout-GPIO-Flow#first-installation-on-cardputerzero]];
the app package does not enable boot changes automatically. This support is exclusive to CardputerZero.

After setup, use **Node > My nodes > Scout Cap > Connect C5**. The saved entry remains when disconnected,
with its settings intact. A cached factory **Last verified** result is not a live scanner. **Role > Scanner**
collects local observations; **Role > Hub** selects a dedicated relay that does not scan locally.
[[Nodes]] explains the shared role and pairing controls.

The exp.3 GPIO profile at 38400 baud passed a five-minute idle check and a short wardrive with one USB
adapter removal/reinsertion and GPS retained. Persistent normal-boot setup, wireless hub traffic, Recon
and broader loads still need physical acceptance. Only time-bounded observations with covering GPS
history receive GPIO geotags; BLE and legacy wireless-relay observations currently remain unplaced.

<img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/scout-managed-nodes.png" width="320" alt="My nodes shows one saved Scout Cap entry with its current connection state">

*Rendered example using sample nodes and status data; it is not a physical test capture.*

## ESP32 nodes

A **node** is a small ESP32 board running the Quartermaster Node firmware. In its **Scanner** role it scans Wi-Fi, and Bluetooth LE if you ask, beside your adapters. In its **Hub** role it forwards wireless nodes and does not scan locally. The [[Nodes]] guide covers current flashing, role selection and pairing in full. Quartermaster shares the channels out between the nodes, so with more nodes each channel is heard more often. Nodes have no GPS and keep no logs: Quartermaster adds its own position and writes the log.

| Chip | Wi-Fi | Bluetooth LE | Which channels Quartermaster gives it |
| --- | --- | --- | --- |
| ESP32-C5 | 2.4 and 5 GHz | Yes | The many 5 GHz channels, and 2.4 GHz too when that finishes a sweep sooner |
| ESP32-C3 | 2.4 GHz | Yes | 2.4 GHz channels |
| ESP32-C6 | 2.4 GHz | Yes | 2.4 GHz channels |
| ESP32-S3 | 2.4 GHz | Yes | 2.4 GHz channels |

Any mix of chips works. Because the C3, C6 and S3 nodes take the 2.4 GHz channels, the C5s are free for the many 5 GHz channels.

**How many?** Up to **20 nodes** in all: up to **8 plugged in** by USB, and up to **17 wireless** through one hub.

**Supported boards:**

- **Seeed XIAO ESP32-C5**
- **Espressif ESP32-C5-DevKitC-1**, with a chip of revision v1.0 or later. Early boards carry a v0.1 sample chip, which cannot run the node firmware.
- **M5Stack Stamp-C5**
- **Seeed XIAO ESP32-C3**
- **Espressif ESP32-C3-DevKitM-1**
- **ESP32-C3 Super Mini**
- **Seeed XIAO ESP32-C6**
- **Espressif ESP32-C6-DevKitC-1**
- **Seeed XIAO ESP32-S3**
- **Espressif ESP32-S3-DevKitC-1**

Other boards with one of these chips and 4 MB of flash or more may work too. An ESP32-C3 needs a chip of revision v0.3 or later.

Good to know:

- **Bluetooth** on a node halves its time for Wi-Fi. Boards without extra memory (PSRAM), such as the Stamp-C5, may scan Wi-Fi only.
- **Power:** a node takes about 150 mA, and up to 350 mA. Wireless nodes take no power from the CardputerZero or the Pi at all.
- Quartermaster 1.5.9 includes standard node firmware **1.3.1**, the separate Scout USB image **1.3.1-scout.1**, and the experimental Scout GPIO image **1.3.2-scout-gpio-exp.3**. Scout profiles are CardputerZero-only and require explicit board selection. **Node > Flash a node** preserves the detected firmware family during updates; switching family uses **First install** and erases board settings. See [[Scout Cap|Scout-Cap]] for the acceptance limits.

## Flash a node

Before a board can be a node, it needs the Quartermaster Node firmware. A first install erases everything on the board, so save anything you need from it first. These generic steps apply to standard ESP32 boards. A Scout uses its explicit USB or GPIO profile and detached USB flashing; follow [[the Scout installation guide|Scout-GPIO-Flow#first-installation-on-cardputerzero]]. The generic browser flasher does not install Scout images.

### From Quartermaster

1. Stop any wardrive or Recon. Flashing restarts the board, so it waits until no wardrive or Recon runs.
2. Plug the board in with a USB cable that carries data.
3. Open **Node > Flash a node**. The list shows each board with its state, such as **No node firmware** or **Up to date**. Move to the board and press **OK**. Quartermaster finds out which chip it has and writes that chip's firmware.
   - A board without the node firmware asks **Install the node firmware?**. Choose **Install**. This erases the board and takes about a minute.
   - A node you already have asks **How to flash it?**. Choose **Update**, which keeps its settings, or **First install**, which erases it.
   - A first install on the hub of your wireless nodes, or on a wireless node, asks once more before it starts. It says which wireless nodes must then be added to the hub again.
4. A progress bar shows how far it is. Do not unplug the board.
5. When it is done, the board starts again as a node by itself. As soon as it is back, the screen says "Done. It is back as a node" with its name. Press **OK** to add it. **My nodes** opens with the new node chosen. **Esc** leaves it for later. A node you already added needs nothing more.

If the board has not come back as a node 30 seconds after flashing, the screen says "Done, but it has not come back as a node yet." Unplug it and plug it in again. **OK** opens **My nodes**, where it shows up.

If it says **It did not work**, read the message under it (see [Messages while flashing](#messages-while-flashing)). When the screen offers **Try again**, press **OK**. A node update or first install that does not work restarts the board, so it runs its old firmware again and still shows in **My nodes**.

On a DIY Pi, **Flash a node** and the flashing screen have their own layout. Use the joystick and **OK**. When the board is back as a node, **OK** adds it and **K2** leaves it for later. When a flash did not work, move the joystick up and down to read the whole message, such as every step of download mode on the 1.44inch HAT.

A node whose firmware is older than the one that came with Quartermaster shows **Old firmware**, and **Update firmware** on its own screen in **Node > My nodes**.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/flashing.png" width="320" alt="Flashing a node: a Stamp-C5 firmware update in progress">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/flashed.png" width="320" alt="Flashing done: the Stamp-C5 is back as a node, and OK adds it to My nodes">
</p>

### From a computer or an Android phone

The [node flasher web page](https://valleytechsolutions.github.io/Quartermaster/flasher/) works in Chrome or Edge on a computer, or Chrome on Android. Safari, and every browser on iPhone and iPad, cannot flash a board.

1. Plug the board into the computer or phone with a USB cable that carries data.
2. Open the [flasher](https://valleytechsolutions.github.io/Quartermaster/flasher/).
3. Press **First install** for a new board, or one that runs something else. Press **Update, keep settings** for a board that already runs Quartermaster Node.
4. Pick the board in the list that opens. When a first install asks to erase the board, say yes, so nothing old is left behind.
5. Wait until it says it is done. Then plug the board into Quartermaster and [add it](#add-a-node).

**First install** clears the node's settings on the board, such as its light and hub. **Update, keep settings** keeps them. It is only for boards that already run Quartermaster Node. If the board does not start after an update, use **First install**.

If the board is not found, try another cable, as some only charge, and close other programs and tabs that use the board.

### If the board does not answer

Put it in download mode and try again:

- **Seeed XIAO boards and the ESP32-C3 Super Mini:** hold **BOOT** while you plug it in.
- **M5Stack Stamp-C5:** hold G28 to GND while you plug it in.
- **Espressif DevKit boards:** hold **BOOT**, press and let go of **RESET**, then let go of **BOOT**.

### Messages while flashing

| Message | What to do |
| --- | --- |
| No ESP32 answered. Hold BOOT, plug the board in again, and retry. | Use download mode, above. |
| This is not an ESP32-C5, C3, C6 or S3. | Use a board with one of these chips. |
| The board answered but would not get ready for flashing. Plug it in again and retry. | Plug it in again and retry. |
| A part of Quartermaster is missing (python3-serial). Reinstall Quartermaster. | Reinstall Quartermaster. |
| The node firmware does not fit on this board. | Use a board with more flash. |
| The flash chip of this board did not answer. | Plug it in again and retry. If it stays, the board may be faulty. |
| The board's port could not be opened. / The board stopped answering. | Plug it in again and retry. |
| Something else is using this board's port. | Plug it in again and retry. |
| This ESP32-... is an early sample (revision ...) and cannot run the node firmware. | This board cannot be a node. |
| This ESP32-... is a newer revision (...) than the node firmware knows. Update Quartermaster. | Update Quartermaster. |
| This board has ... of flash. A node needs 4 MB or more. | Use a board with more flash. |
| This ESP32-... is locked against flashing (secure download mode). | This board cannot be flashed. |
| This node was set up another way. Use a first install, which also clears its settings. | Press **OK** for a first install. |
| Writing the firmware failed. Plug the board in again and retry. / The firmware on the board did not check out after writing. Retry. | Plug it in again and retry. |
| The node firmware that came with Quartermaster is damaged. Reinstall Quartermaster. | Reinstall Quartermaster. |

### By hand

If you use the ESP32 tools yourself, write the merged image of the board's chip at offset 0. For an ESP32-C5:

```sh
esptool.py --chip esp32c5 write_flash 0x0 quartermaster-node-1.3.1-esp32c5.bin
```

For an ESP32-C3, C6 or S3, use `esp32c3`, `esp32c6` or `esp32s3` and that chip's image. The images are in [docs/flasher](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/flasher): use the file without `-app` in its name. More in [firmware/README.md](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/firmware/README.md).

## Add a node

If you flashed the board with Quartermaster and pressed **OK** when it was done, it is added already. Otherwise:

1. Plug the flashed board into Quartermaster. Quartermaster says "New node found. Node > My nodes to add it."
2. Open **Node > My nodes**. On the CardputerZero, press **N** on the menu, then **OK** on **My nodes**. On a DIY Pi, choose **Node**, then **My nodes**.
3. The first time, Quartermaster asks **Where are you?**. Pick your country and press **OK**. The country decides which Wi-Fi channels the nodes may use. Until you choose, it uses United States. You can change it later in **Settings > Country**.
4. Move to **New node found** and press **OK** ("OK to add").
5. The node scans in every wardrive and in Recon from then on. The **Hardware** screen has a card for each node, with the channels it scans.

If **My nodes** says **No nodes yet**, no board that runs the node firmware is plugged in. Press **OK** there to open **Flash a node** and flash it first.

If gpsd is installed, plug a node in by its own USB port, not by a serial (UART) port, because gpsd may take a serial port for a GPS. On a Pi Zero, plug USB nodes into the OTG hub.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/nodes.png" width="320" alt="My nodes: a new node found, OK to add, and one node scanning">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/node-detail.png" width="320" alt="A node's screen: name, Bluetooth, light, identify and update firmware">
</p>

### A node's screen

Press **OK** on a node in **Node > My nodes**:

| Row | What it does |
| --- | --- |
| **Name** | The name shown in lists and on the Hardware screen. On a Pi, hold **K3** for the keyboard on the screen. |
| **Bluetooth** | Lets the node scan Bluetooth too. This halves its time for Wi-Fi. |
| **Light** | Which light the board has. A node uses no light until you choose one. |
| **Identify** | Blinks its light for 5 seconds, to tell it from the others. |
| **Wi-Fi bands** | All supported, 2.4 GHz only, or 5 GHz only on a capable C5. Country and global band limits still apply; hidden for a hub. |
| **Role** | Choose **Scanner** or **Hub** for a managed wired node with hub support. The selected role is separate from readiness. A hub does not scan locally. |
| **Add a wireless node** | Appears on a connected, ready hub's detail screen and opens pairing through that hub. |
| **Update firmware** | Shows when the node's firmware is older than Quartermaster's, and only while the node is plugged in by USB. A wireless node must be plugged in first. Settings stay. |
| **Remove** | Quartermaster stops using it. Press **OK** on it in My nodes to add it back. |

The wardrive **Nodes** count includes confirmed active scanners, including wireless scanners. Saved or disconnected nodes and the dedicated hub do not increase it. A chosen role or band preference alone does not establish a live scan.

## Wireless nodes and the hub

Nodes do not have to be plugged in. One node stays plugged into the CardputerZero or the Pi as the **hub**. Up to 17 more run on a battery or a USB charger and send what they hear to the hub by radio. Each wireless node scans its own share of the channels where it is.

1. Open the node that stays connected (**Node > My nodes**, then **OK** on it). Choose **Role > Hub** and wait until it is connected and ready. The hub does not scan itself. There is one selected hub; changing hubs requires confirmation and can require pairing wireless nodes again. It needs node firmware 1.1.0 or later.
2. On the ready hub's detail screen, choose **Add a wireless node**. Pairing stays open for 60 seconds. Press **OK** to open it again.
3. Power the new node from a battery or a USB charger, **not from the CardputerZero or the Pi**. Hold its **BOOT** button for 2 seconds. On a Stamp-C5, hold G28 to GND.
4. It shows up as **New wireless node**. Press **OK** to add it.

On a Stamp-C5 whose **Light** is set to G28, the button no longer works, so holding it cannot add the node. Quartermaster warns you before you pick G28. To add such a node, plug it in and set its **Light** to something other than G28 first.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/pairing.png" width="320" alt="Add a wireless node: hold BOOT on the new node for 2 seconds, with 35 seconds of pairing left">
</p>

Good to know:

- **Power:** wireless nodes take no power from the CardputerZero or the Pi. This is the easiest way to add scanning without a bigger USB hub.
- Wireless nodes start and stop with every wardrive and Recon.
- A wireless node's screen and the Hardware screen say when it was last heard and how well the hub hears it.
- A node not heard for 30 seconds says "Not heard for 30 s. Out of range or off?" and hands its channels to the others until it is heard again.
- When the hub is unplugged, wireless nodes wait for it ("Waiting for the hub. Plug it in.") and the USB nodes scan every channel.
- On the ordinary USB route, a wireless node is somewhere within radio range of the hub, not at the CardputerZero. Its rows use the CardputerZero's position with an accuracy 50 m wider and are never used as a device's furthest row. The experimental Scout GPIO route does not assign that position to timing-unknown relay observations: they remain unplaced. See [[FLOW timing limits|Scout-GPIO-Flow]].
- A wireless node plugged in by USB scans as a USB node until it is unplugged.
- Removing a wireless node makes the hub forget it. Hold **BOOT** on it for 2 seconds to add it again.
- Moving the hub to another node means adding every wireless node again. Quartermaster asks first.
- On a Pi Zero, plug the hub into the OTG hub. Wireless nodes need no USB port on the Pi.

### Relaying

A wireless node that cannot reach the hub reaches it through other wireless nodes, up to **3 hops**. It picks the path with the fewest hops and the strongest weakest link, and goes back to the hub as soon as the hub answers it again. Its screen says which node it is heard through. It gets a slightly smaller share of the channels, as it has further to send.

### Limits and firmware versions

| What | Needs |
| --- | --- |
| Being the hub | Node firmware 1.1.0 or later |
| Relaying, and 17 wireless nodes on one hub | Node firmware 1.2.0 or newer |
| Dual Band Wardriver and Piglet nodes on the hub | Node firmware 1.2.0 or newer on the hub |
| Networks from Dual Band Wardriver and Piglet nodes logged as protected, not as open, when the node cannot name the protection | Node firmware 1.2.1 on the hub |
| A hub with node firmware 1.1.x | Takes 8 wireless nodes |

A node with 1.1.x keeps working. Update it with **Node > Flash a node**.

## Dual Band Wardriver and Piglet nodes

Quartermaster's hub also takes nodes of other wardrivers, as wireless nodes:

- Nodes of [justcallmekoko](https://github.com/justcallmekoko)'s [ESP32 Dual Band Wardriver](https://github.com/justcallmekoko/ESP32DualBandWardriver), in node mode with encryption off.
- [Piglet](https://github.com/Hamspiced/piglet) mesh nodes.

To add one:

1. Make one of your plugged-in nodes the hub, with node firmware 1.2.0 or newer (see above).
2. Open the connected, ready hub's detail screen and choose **Add a wireless node** to open pairing.
3. The Dual Band Wardriver or Piglet node shows up, named **C5 Wardriver** or **Piglet**. Press **OK** to add it, like any wireless node.

Quartermaster gives each one a range of channels to scan, as a Dual Band Wardriver core does for its own nodes. They keep their own lights and settings, they do not relay, and they count toward the 17 wireless nodes. Like every wireless node, they talk to the hub on 2.4 GHz channel 6.

Here Quartermaster runs the wardrive and keeps the log. To make Quartermaster a 6 GHz node of a Dual Band Wardriver instead, the other way round, see [[JCMK node|JCMK-node]].

## Node messages

| Message | What to do |
| --- | --- |
| New node found. Node > My nodes to add it. | Press **OK** on it in **Node > My nodes**. Right after flashing, **OK** on the flashing screen adds it. |
| Ready. It scans in the next wardrive or Recon. | All is fine. |
| Hub for N wireless nodes. It does not scan. | This node is the hub. |
| Needs a firmware update / Old firmware | Update it from its screen or with **Flash a node**. |
| Update Quartermaster to use this node | The node's firmware is newer than Quartermaster. Update Quartermaster. |
| Stopped answering. Plug it in again. | Replug it. |
| Not plugged in | It is in your list but not connected. Plug it in, or remove it from the list. |
| Did not take its channels | Replug it. If it stays, flash it again. |
| No Bluetooth: the node is short of memory | Boards without extra memory (PSRAM), such as the Stamp-C5, may scan Wi-Fi only. |
| Quartermaster takes up to 20 nodes / Quartermaster takes up to 8 plugged-in nodes / The hub takes up to 17 wireless nodes | Remove one first. A hub with node firmware 1.1.x takes only 8 wireless nodes: update it. |
| No hub. Make a plugged-in node the hub. | Turn on **Hub for wireless nodes** on a USB node. |
| Not on this hub. Add it again. | Hold **BOOT** for 2 seconds and add it again. |
| Needs a firmware update to be a hub | Update the node's firmware. |
| Could not start as a hub. Plug it in again. | Replug it. |

## Quartermaster as a 6 GHz node

With a 6 GHz USB adapter (MT7921AU or MT7925U), Quartermaster can itself be the **6 GHz node** of another wardriver. That device runs the wardrive and logs with its own GPS, and Quartermaster sends it the 6 GHz networks it hears.

| Node mode | For | How it joins |
| --- | --- | --- |
| [Biscuit node](/valleytechsolutions/Quartermaster/wiki/Biscuit-node) | A Biscuit, Biscuit Pro or Biscuit Ultra from [BiscuitShop](https://biscuitshop.us) | As a Hak5 Pager node (`Pager:v1.1.0`). You add it in the Biscuit manager app. |
| [JCMK node](/valleytechsolutions/Quartermaster/wiki/JCMK-node) | justcallmekoko's [ESP32 Dual Band Wardriver](https://github.com/justcallmekoko/ESP32DualBandWardriver) in Core mode | As an external 6 GHz node. The core lists it as **6G EXT**. You pick the core once on Quartermaster. |

Only one node mode runs at a time, and a wardrive and Recon wait while one runs. The full comparison is in [[6 GHz node mode|6-GHz-node-mode]].

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/biscuit-node.png" width="320" alt="Biscuit Node while it scans 6 GHz for a Biscuit Pro">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/jcmk-node.png" width="320" alt="JCMK Node while it scans 6 GHz for a Dual Band Wardriver core">
</p>

## Aircraft (ADS-B)

Aircraft send out their position with a signal called ADS-B. With an **RTL-SDR stick** (a cheap USB radio with the RTL2832U chip), Quartermaster logs the aircraft around you, on both versions, for **WDGWars and Wardrift**. WiGLE does not take aircraft, so they are never sent there.

1. Nothing to install. The radio tools (`rtl-sdr`) come with Quartermaster, and nothing runs until a wardrive listens or you open the aircraft viewer.
2. On the CardputerZero, restart it once after the first install. This keeps the TV driver off the stick and gives you access to it. A ready Pi image needs no restart for this. After a manual Pi install, the restart at the end of the install does it.
3. Plug in the stick, before or during a wardrive. On a Pi Zero, use an OTG hub when the GPS is plugged in too.
4. Start a wardrive. The wardrive screen counts the aircraft, and the Hardware screen shows the stick.

**Settings > Aircraft (ADS-B):** **Auto** (the default) listens whenever a stick is plugged in. **On** always listens and says when the stick is missing. **Off** never listens.

When the wardrive stops, an `.aircraft.json.gz` file goes beside the WiGLE log and is sent to WDGWars and Wardrift. Each aircraft is kept once, with its closest and its furthest position. Wardrift only gives points for aircraft heard in the last 3 days, so keep uploads on.

You do not need to install readsb. If a readsb or dump1090 that you set up yourself already runs, and its `aircraft.json` in `/run` is up to date, Quartermaster reads that and starts nothing.

### The aircraft viewer

The viewer shows the aircraft the stick hears right now, with or without a wardrive.

- **On the CardputerZero:** open **Hardware**. When the RTL-SDR card says "Ready" or "Running", press **A**. **OK** on an aircraft shows all it sent, and **OK** again shows its received ground track. **Tab** changes the order. **S** starts a capture and **S** again ends it. **L** lists the captures, and **D** there deletes one.
- **On a DIY Pi:** open **Hardware** and move to the card **Radio for aircraft (RTL-SDR)**. Hold **K3** and choose **Aircraft**. In the viewer, holding **K3** offers **Save capture** (or **End capture**), **Sort** and **Captures**. In the list of captures, holding **K3** offers **Delete**.

**The track.** Press **OK** again. The north-up diagram fits the received aircraft positions, with a scale bar in metres or kilometres. A hollow marker identifies the first retained position; the latest position is cyan, or amber when older than a minute. A direction arrow uses the aircraft's reported true ground track; when that is unknown, a diamond marks its position. A green cross shows you only when your GPS position is inside the fitted view; otherwise the screen says you are off map or have no fix. The position list is newest first. Gaps longer than two minutes stay disconnected. The diagram retains up to 240 positions; older points are thinned on long tracks. It is a local ground-track diagram, with approximate scale over large areas, not a basemap or an extrapolated route.

In 1.5.6, **U > Upload logs** from the aircraft list or **Local Captures** opens saved wardrive AIR logs. It does not upload the track/frame capture. See [[Find aircraft and mesh uploads|Logs-and-uploads#find-aircraft-and-mesh-uploads]].

Captures are saved in `~/quartermaster/aircraft` and are never uploaded. During a wardrive, the viewer reads the same frames the wardrive hears, so it takes nothing from the wardrive. Starting a wardrive closes the viewer first.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/hardware-aircraft.png" width="320" alt="The RTL-SDR stick on the Hardware screen, running, with 23 aircraft">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/aircraft.png" width="320" alt="The aircraft viewer: six aircraft with height, speed, distance and age">
</p>

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/128/aircraft.png" width="256" alt="The aircraft viewer on the 1.44inch HAT"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/240/aircraft.png" width="240" alt="The aircraft viewer on the 1.3inch HAT"> |

What the Hardware screen says about the stick:

| Message | Meaning |
| --- | --- |
| Ready. It listens in the next wardrive. | All is fine. |
| Running | It is listening now. |
| Uses the aircraft program that already runs | A readsb or dump1090 of your own is used. |
| Not plugged in | No stick found (with the setting on **On**). |
| Off in Settings | The setting is **Off**. |
| No permission yet. Restart the Cardputer once. | Restart once after installing. On a Pi: "No permission yet. Restart the Pi once." |
| Restart the Cardputer once to use it | The TV driver still holds the stick. Restart once. On a Pi: "Restart the Pi once to use it". |
| In use by another program | Close the other program that uses the stick. |
| rtl-sdr is missing. Reinstall Quartermaster | Reinstall Quartermaster. |
| It stopped. Trying again soon. | It restarts by itself. |

More: [Aircraft and LoRa mesh](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/aircraft-and-lora.md)

## HackRF and PortaPack HRF mode (experimental)

Quartermaster **1.5.6** adds an optional experimental HackRF aircraft source. It receives 1090 MHz ADS-B through the
existing aircraft decoder, wardrive log and viewer. The default **Aircraft source > Default (RTL / system)**
keeps the existing RTL-SDR and system-feed behavior. Physical reception and simultaneous scanning performance
still require acceptance on each host.

1. Connect the HackRF to a Linux host. On a PortaPack, enter **HRF / HackRF USB mode**; the standalone ADS-B
   application on the PortaPack does not expose the host receiver. HackRF Pro and H4M Pro must present a
   compatible HackRF USB identity and a complete USB serial number.
2. Install the optional **hackrf** host tools and a compatible **FlightAware dump1090-fa** build for your host.
   Quartermaster looks for `hackrf_transfer` and `dump1090-fa` (or a FlightAware build named `dump1090`).
   Distribution packages differ; use the distribution or FlightAware installation instructions if the decoder
   is absent. An arbitrary `dump1090` fork is not interchangeable. Quartermaster checks the required file input,
   raw output and version capabilities before opening USB.
3. Stop the wardrive and close the aircraft viewer. In **Settings > Aircraft source**, select
   **HackRF (experimental)**. Under **HackRF receiver**, choose the connected serial, or use **Only connected
   HackRF** when exactly one is attached. A saved serial is retained when unplugged and is never silently
   replaced by another receiver.
4. Leave **Aircraft (ADS-B)** on **Auto**, or select **On** to see status even when unplugged. Open
   **Radio > Aircraft** to listen, or start a normal wardrive to record uploadable AIR logs. A usable GPS fix
   and **Stop + save** retain the existing wardrive requirements.
5. During a wardrive, the viewer shares the same receiver and frames. Close the viewer without ending the
   wardrive; reception continues. Save and stop before a Spectrum check. Both features share a serial lock,
   and other programs holding USB are reported rather than terminated.

This profile uses **2.4 MS/s**, or **4.8 MB/s of IQ bytes**, at 1090 MHz. Signed samples are converted in bounded
memory chunks to the unsigned samples expected by the decoder; no IQ file is written. The RF amplifier and
antenna power stay off. The decoder uses CRC checks without two-bit error correction, and Quartermaster keeps
its existing valid-frame admission rules. A missing, incompatible, busy or disconnected receiver is shown
explicitly; selecting HackRF does not silently switch to an unrelated RTL receiver or system feed.

The 2.4 MS/s profile follows the working low-rate integration, but HackRF's hardware documentation recommends
at least 8 MS/s because of ADC and analog-filter behavior. It is not a claim of maximum sensitivity.
Higher-rate sampling with filtered decimation would add load and is not part of this profile.
See the [HackRF sampling-rate guidance](https://hackrf.readthedocs.io/en/latest/sampling_rate.html) and
[FlightAware decoder source](https://github.com/flightaware/dump1090).

On a **CardputerZero or Zero 2 W**, this receiver adds CPU work and USB traffic alongside Wi-Fi, Bluetooth and
GPS. Software tests do not establish RF reception, power stability or wardrive throughput. Use an appropriate
1090 MHz antenna and suitable USB power, and compare the saved performance report, GPS freshness, screen/audio
responsiveness and network collection before relying on it. Switch **Aircraft source** back to **Default** to
return to the existing receiver path. Optional tools do not become mandatory dependencies for regular users.

Hackberry Lite needs a build pinned to a core that includes this backend; Desktop has a separate Linux adapter.
The CardputerZero package alone does not update either application. Their own development guides identify the
matching integration and test status. Native Windows reception is not provided by this Linux backend.

## LoRa mesh (CardputerZero only)

With the **M5Stack Cap LoRa-1262** fitted or a supported USB LoRa radio connected, Quartermaster logs nearby Meshtastic and MeshCore nodes for **WDGWars and Wardrift**. WiGLE does not take them. A wardrive only listens. Outside collection, **Radio > LoRa > Messaging** supports public messages after sending is explicitly enabled. See [[Radio in 1.5.3|Radio-1.5.3]] for MeshStick/Glytch setup, cap/USB selection, fixed-network listening and MeshCore time requirements.

The cap only fits the CardputerZero. A DIY Pi has no **LoRa mesh** setting, no **LoRaWAN networks** alert and no LoRa card on the Hardware screen, and its wardrives make no mesh files.

1. Nothing to install.
2. Restart the CardputerZero once after the first install.
3. Fit the cap. Quartermaster checks that the radio on the cap answers when it opens, and on **Auto** it keeps looking while the cap is not found: a cap fitted while Quartermaster runs is found within about 10 seconds, during a wardrive too, and says "LoRa cap found". The wardrive then listens on it, whichever GPS gives the position, such as a USB GPS. M5Stack does not make its caps for plugging in while switched on, so fit it with the Cardputer off when you can.
4. **Settings > LoRa mesh** is on **Auto**, so every wardrive listens when the cap was found. **On** always listens and says when the cap is missing. **Off** never listens.
5. Set **Settings > Country**. Quartermaster asks the first time you start a wardrive with the cap.

The country picks the band:

| Country | Meshtastic (LongFast, default channel) | MeshCore (public) |
| --- | --- | --- |
| United States, Canada, Mexico | 906.875 MHz | 910.525 MHz |
| Europe and the United Kingdom | 869.525 MHz | 869.618 MHz |
| Australia | 919.875 MHz | 915.800 MHz |
| New Zealand | 919.875 MHz | 917.375 MHz |
| South Korea | 922.875 MHz | |
| Brazil | 903.875 MHz | 923.125 MHz, receive-only |

The cap cannot reach the bands of other countries (such as Japan, Taiwan or India), and has no band for the country choice **Anywhere else**. There it does not listen, and the Hardware screen says "No LoRa band for this country". Where there are both Meshtastic and MeshCore, Quartermaster listens to each in turn, 30 seconds at a time.

What is kept:

- **Meshtastic:** every node heard on the default channel. Messages that came over the internet (MQTT) are skipped.
- **MeshCore:** nodes that send an advert with a correct signature.
- Each node once, with its closest and furthest sighting, the signal and how many hops away it was.

When the wardrive stops, a `.mesh.json.gz` file goes beside the WiGLE log. **WDGWars** gets each node at the position the node gives out about itself (nodes that give no position are not sent). **Wardrift** gets every node, with its position when it gives one. **Logs** shows mesh files with a **MESH** tag. The cap's GPS still works while it listens.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/hardware-mesh.png" width="320" alt="The Cap LoRa-1262 on the Hardware screen, listening on Meshtastic LongFast 906.875 MHz">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/wardrive-mesh.png" width="320" alt="A wardrive with 412 Wi-Fi networks, 187 Bluetooth devices, 23 aircraft and 9 mesh nodes">
</p>

What the Hardware screen says about the cap:

| Message | Meaning |
| --- | --- |
| Ready. It listens in the next wardrive. | All is fine. |
| The channel and frequency in green, such as "Meshtastic LongFast 906.875 MHz", with a packet count | It is listening now, on that channel. |
| Off in Settings | **LoRa mesh** is set to **Off**. |
| Set your country in Settings. | Choose a country first. |
| Not found. Plug it in, then switch on. | Fit the cap with the CardputerZero off. |
| No permission yet. Restart once. | Restart once after installing. |
| In use by another app | Close the other app. |
| No LoRa band for this country | The cap cannot listen in your country. |
| It stopped. Trying again soon. | It restarts by itself. |

### LoRaWAN networks

LoRaWAN is used by sensors and meters that report over long distances. It is off by default.

1. Turn on **LoRaWAN networks** in **Settings > Alert me about**.
2. Keep **Settings > Alerts while wardriving** on (it is on by default). If Drive Alerts are off, LoRaWAN is not listened to.
3. Wardrive with the cap. Quartermaster also listens for LoRaWAN messages for 30 seconds after each Meshtastic and MeshCore turn.

Quartermaster alerts once per network operator, such as The Things Network, Helium or a utility, not once per device. The content stays encrypted and is never read. LoRaWAN devices are not written to the mesh file and are not uploaded. It listens on one channel and one data rate only (903.9 MHz in the US, 868.1 MHz in Europe, 916.8 MHz in Australia, New Zealand and Brazil, 922.1 MHz in South Korea), so networks that use other channels or slower rates may not be heard.

## Plugging in and pulling out during a wardrive

From 1.5.2 you can plug in or pull out a device while a wardrive runs. The wardrive keeps going, and a short notice says what changed:

| Device | Pulled out | Plugged back in |
| --- | --- | --- |
| A USB Wi-Fi adapter | "MT7921AU adapter removed." Its channels go to the adapters that are left. | "MT7921AU adapter plugged in." It scans within a few seconds. |
| The GPS | "GPS lost. Rows wait for a fix." | "GPS found." Any GPS that is plugged in is used. |
| The RTL-SDR stick | "RTL-SDR stick removed. Aircraft paused." | "RTL-SDR stick plugged in." Aircraft are heard again within about 5 seconds. |
| The Cap LoRa-1262 | "LoRa cap removed. LoRa paused." | "LoRa cap found. Mesh nodes are logged." LoRa listens again within about 5 seconds. |

The notice names the adapter by its chip, as the Hardware screen does. When several devices change at once, such as a USB hub pulled out, the notice says "3 devices changed. See Hardware." What a device heard before it was pulled out stays in the wardrive.

## More help

- [[6 GHz node mode|6-GHz-node-mode]], [[Biscuit node|Biscuit-node]] and [[JCMK node|JCMK-node]]
- [[Troubleshooting]] and [[Settings and alerts|Settings-and-alerts]]
- The project's guide pages: [Wi-Fi adapters](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/wifi-adapters.md) · [Getting the most networks](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/more-networks.md) · [Nodes](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/nodes.md) · [Power and USB hubs](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/power.md) · [Aircraft and LoRa mesh](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/aircraft-and-lora.md) · [Node firmware](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/firmware/README.md)

## Credits

- The [ESP32 Dual Band Wardriver](https://github.com/justcallmekoko/ESP32DualBandWardriver) is by [justcallmekoko](https://github.com/justcallmekoko). The hub's side of its node protocol is written from its MIT-licensed sources. JCMK node mode works like his Pager node, in his [Hak5 Pager payloads](https://github.com/justcallmekoko/wifipineapplepager-payloads).
- [Piglet](https://github.com/Hamspiced/piglet) mesh nodes: its sources were only read for how its nodes behave. None of its code is used.
- Biscuit node mode works like the Biscuit Pager node for the Hak5 Pager by GSHD and [CodeHedge](https://github.com/CodeHedge), the [Pineapple Pager node for Biscuit](https://github.com/hak5/wifipineapplepager-payloads/pull/396). The Biscuit comes from [BiscuitShop](https://biscuitshop.us).
