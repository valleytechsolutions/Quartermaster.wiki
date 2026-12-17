With a 6 GHz USB Wi-Fi adapter, Quartermaster can work as the **6 GHz node** of another wardriver. The other device runs the wardrive and logs everything with its own GPS. Quartermaster listens on the 6 GHz band for it and sends it the 6 GHz networks it hears.

There are two node modes, one for each kind of device:

| Node mode | For this device | How Quartermaster joins it |
| --- | --- | --- |
| [Biscuit node](/valleytechsolutions/Quartermaster/wiki/Biscuit-node) | A **Biscuit**, **Biscuit Pro** or **Biscuit Ultra** from [BiscuitShop](https://biscuitshop.us) | As a Hak5 Pager node. The Biscuit adds it like a Pager. |
| [JCMK node](/valleytechsolutions/Quartermaster/wiki/JCMK-node) | justcallmekoko's [ESP32 Dual Band Wardriver](https://github.com/justcallmekoko/ESP32DualBandWardriver) in **Core** mode | As an external 6 GHz node. The core lists it as **6G EXT**. |

Both modes are on the **Node** tile of Quartermaster 1.4.10 and newer, on the CardputerZero and on a DIY Raspberry Pi. They work the same way on both.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/home.png" width="320" alt="The CardputerZero menu: eight tiles, the last one is Node, with the Biscuit Shop and JCMK logos">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/node-menu.png" width="320" alt="The Node menu: My nodes, Flash a node, Biscuit node and JCMK node">
</p>

## Where to find it

**On the CardputerZero:**

1. On the menu, press **N**. You can also move to **Node**, the last tile, and press **OK**. The tile has the Biscuit Shop and JCMK logos.
2. Move to **Biscuit node** or **JCMK node** with **F** and **X**, and press **OK**.

**On a DIY Raspberry Pi:**

1. On the menu, move the joystick down to **Node**, the last item. Press the joystick or **K1** (this is **OK** on the Pi).
2. Move the joystick to **Biscuit node** or **JCMK node** and press **OK**.

In the Node menu, the line beside each mode says what it is doing: **Off**, or a state such as **Waiting** or **Scanning**. While a mode runs, the line under the **Node** tile of the menu says the same thing. On a DIY Pi, the line under the Node menu list is about the item you are on.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/128/node-menu.png" width="256" alt="The Node menu on the 1.44inch HAT: My nodes, Flash a node, Biscuit node and JCMK node"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/240/node-menu.png" width="240" alt="The Node menu on the 1.3inch HAT: My nodes, Flash a node, Biscuit node and JCMK node"> |

## Which one do I need?

- **You have a Biscuit, Biscuit Pro or Biscuit Ultra:** use [[Biscuit node|Biscuit-node]].
- **You have an ESP32 Dual Band Wardriver:** use [[JCMK node|JCMK-node]].
- **You want a Dual Band Wardriver to scan for Quartermaster's own wardrive instead:** you do not need a node mode. Quartermaster's hub takes Dual Band Wardriver nodes as wireless nodes. See [[Radios and nodes|Radios-and-nodes]]. JCMK node mode is the other way round.

## Biscuit node and JCMK node side by side

| | Biscuit node | JCMK node |
| --- | --- | --- |
| **The other device** | A Biscuit, Biscuit Pro or Biscuit Ultra from [BiscuitShop](https://biscuitshop.us) | justcallmekoko's [ESP32 Dual Band Wardriver](https://github.com/justcallmekoko/ESP32DualBandWardriver), also called the C5 Wardriver |
| **What you need on Quartermaster** | A 6 GHz USB adapter with an MT7921AU or MT7925U chip. This wiki follows Quartermaster 1.5.7. Versions from 1.2.12 have the mode too, in another place (see [Older versions](#older-versions)). | A 6 GHz USB adapter with an MT7921AU or MT7925U chip, and Quartermaster 1.4.10 or newer |
| **Firmware on the other device** | v1.7.0 or newer, the release that added Pager nodes | v2.4.1 or newer, so that the core confirms each network it gets. justcallmekoko's Pager node needs it too. |
| **How to set up the other device** | **Extended** node mode. Secure node mode does not take Pager nodes. | **Core** mode, with **ESP-NOW encryption off** |
| **Works like** | The Biscuit Pager node for the Hak5 Pager by GSHD and [CodeHedge](https://github.com/CodeHedge) | justcallmekoko's own Pager node, the C5 Wardriver node payload in his [Hak5 Pager payloads](https://github.com/justcallmekoko/wifipineapplepager-payloads) |
| **How it joins** | As a Pager node. It tells the Biscuit it is `Pager:v1.1.0`. | As an external 6 GHz node, as the Pager node does |
| **How you pick the device** | On the Biscuit. Start node mode, then search for nodes in the Biscuit manager app and add Quartermaster. | On Quartermaster. The first start lists the cores that answer, and you pick yours once. Quartermaster keeps it. |
| **What the other device shows** | A Pager node | **6G EXT** on the core's **Nodes** screen, after the last two parts of the node's address |
| **What is sent** | Each 6 GHz network it hears: its address, name, security, channel and signal. A network that keeps being heard is sent again, at most every 5 seconds. | Each 6 GHz network it hears: its address, name, security, channel and signal. A network the core does not confirm is sent again. A network is sent again at most every 30 seconds. |
| **When it talks to the other device** | Once a second, for a moment, on 2.4 GHz channel 6 | About every 1.5 seconds, for a moment, on 2.4 GHz channel 6 |
| **Encryption** | The Biscuit must be in Extended node mode. In Secure node mode the screen says **Secure mode**. | ESP-NOW encryption must be off on the core. Its 6 GHz nodes only work with it off, as with the Pager node. Otherwise the screen says **Encryption on**, and nothing is sent. |
| **Who logs the networks** | The Biscuit, with its own GPS | The Dual Band Wardriver, with its own GPS |
| **The name it reports** | `Pager:v1.1.0`. **N** on its screen (hold **K3** > **Name** on a Pi) can add QUARTERMASTER after it. | Nothing to set |
| **One node mode at a time** | Yes. Stop JCMK node mode first. | Yes. Stop Biscuit node mode first. |
| **What waits while it runs** | A wardrive and Recon | A wardrive and Recon |

## How a node mode works

1. You start node mode on Quartermaster. Quartermaster takes the 6 GHz USB adapter and puts it into a listening mode.
2. The adapter listens on **6 GHz only**.
3. For a moment at a time, it goes to **2.4 GHz channel 6** to talk to the other device. It sends what it heard on 6 GHz. A network it hears on channel 6 is never sent.
4. The other device logs the networks with its own GPS position.
5. When you stop node mode, the adapter goes back to normal.

Good to know:

- Node mode uses the radio helper that comes with Quartermaster, the same helper as Deep scan. It uses it even when Deep scan is off.
- The only Wi-Fi messages the radio helper ever sends are the messages of Biscuit node and JCMK node mode to the other device, on 2.4 GHz channel 6, while one of those modes runs. Nothing is sent on 6 GHz.
- Quartermaster never joins a network and never pairs with a Bluetooth device.
- Quartermaster writes no log of its own in node mode, because a wardrive cannot run at the same time. The other device keeps the log.

## The 6 GHz adapters that work

Node mode needs a **6 GHz USB Wi-Fi adapter**: a Wi-Fi 6E adapter with a **MediaTek MT7921AU** or **MT7925U** chip. The chip inside the adapter matters, not the brand. Different versions sold under the same name can use different chips, so look up the chip before you buy.

| Chip | Example adapters | Bands |
| --- | --- | --- |
| MediaTek MT7921AU | ALFA AWUS036AXM, ALFA AWUS036AXML, Netgear A8000, COMFAST CF-952AX, Panda PAU0F, HackerGadgets AC1200 USB-C WiFi Card | 2.4, 5 and 6 GHz |
| MediaTek MT7925U | Netgear A9000 | 2.4, 5 and 6 GHz |

The built-in Wi-Fi has no 6 GHz. That is true for the CardputerZero and for every Pi that Quartermaster runs on (Zero W, Zero 2 W, 3B, 3B+ and 4B).

**Check your adapter.** Plug it in and open **Hardware** (**H** on the CardputerZero menu). The adapter's line shows a **6 GHz** tag next to **2.4 GHz** and **5 GHz**. A "Wi-Fi 6" or "Wi-Fi 7" label alone does not tell you which bands work for that model and country.

**Pick a free adapter.** Node mode cannot use an adapter that is connected to a Wi-Fi network. Disconnect it from the network first. If more than one suitable adapter is plugged in, Quartermaster uses one of them, and the node screen shows which one, such as **Adapter wlan1**.

**Power.** A tri-band MT7921AU adapter takes about 600 mA, and up to 900 mA when it starts. The CardputerZero's USB port gives about 1,000 mA. Large adapters with several antennas, such as the ALFA AWUS036AXML, can draw more than the port gives. One ALFA AWUS036AXML did not start on the test device. Small adapters are the safest choice. A powered USB hub helps. [Power and USB hubs](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.7/docs/guide/power.md)

**Your country must allow 6 GHz.** In most countries it does. **Settings > Country** in Quartermaster does not change the Wi-Fi country of the adapters.

- **On a DIY Pi,** set the Pi's own Wi-Fi country. A ready SD card image does not set one. Until you set it, Wi-Fi keeps to the channels that are allowed everywhere, which leaves out 6 GHz. Node mode then says "No 6 GHz channels on the USB adapter." Set the country in Raspberry Pi Imager when you write the card (choose your capital city on its **Localisation** page). Or log in to the Pi and run this, with your own two-letter country code in place of `US`:

  ```sh
  sudo raspi-config nonint do_wifi_country US
  ```

- **On a Pi Zero,** there is only one USB port for data. Plug the adapter into an OTG hub when the Pi has other USB devices too.
- **In the United States,** 6 GHz may only be scanned by listening. Node mode only listens on 6 GHz.

More about adapters: [[Radios and nodes|Radios-and-nodes]] and the [Wi-Fi adapter guide](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.7/docs/guide/wifi-adapters.md).

## Before you start

- Quartermaster **1.4.10** or newer. To check, open **Settings** and go to its last line, **About**. An older version has no **Node** tile and no JCMK node. See [Older versions](#older-versions).
- On the CardputerZero, you restarted it once after the first install of Quartermaster. This lets Quartermaster use the radio helper. A ready Pi image needs no restart for this. After a manual install on a Pi, the restart at the end of the install does it.
- A 6 GHz USB adapter from the table above, plugged in, with **6 GHz** on the Hardware screen.
- The other device on, with the right firmware and in the right mode (see the table above).
- No wardrive and no Recon running on Quartermaster.

## Rules for both modes

- **Only one node mode runs at a time.** To switch, stop the one that runs first. Otherwise Quartermaster says "Stop the JCMK node first: one node mode at a time." or "Stop the Biscuit node first: one node mode at a time."
- **A wardrive and Recon wait while node mode runs,** because node mode scans 6 GHz and nothing else. If you start a wardrive or Recon, the CardputerZero says, for example, "Biscuit node mode is on. Stop it under Node." A Pi says "Biscuit node mode is on. Stop it under Node > Biscuit node first."
- **Node mode does not start during a wardrive or Recon.** Quartermaster says "Stop the wardrive first: node mode scans 6 GHz only." or "Stop Recon first: node mode scans 6 GHz only."
- **You can leave the screen.** Press **Esc** on the CardputerZero or **K2** on a Pi. Node mode keeps running, and the menu shows its state under the **Node** tile.
- **To stop node mode,** open its screen again and press **OK**. On the JCMK Node screen, while it lists cores, press **S** instead (hold **K3** > **Stop node** on a Pi). The adapter goes back to normal.
- **Closing Quartermaster stops node mode** and puts the adapter back. The next time you open Quartermaster, start node mode again.
- **If node mode cannot start,** its screen shows the reason in red and the Node menu says **Stopped**. Each detailed page lists every message and what to do.

## Older versions

The CardputerZero AppStore can give you an older version than 1.5.7. The **About** screen shows which version you have. In older versions:

- Biscuit node mode first came in version 1.2.12, under **Settings > Biscuit node**.
- From 1.4.0, the last tile of the menu is **Biscuit Node**, with the key **B**, and the name on the Biscuit is also a setting, **Settings > Name on the Biscuit**.
- Before 1.4.10, **Nodes**, **Flash a node** and **Biscuit node** are in **Settings**.
- JCMK node mode and the **Node** menu are new in 1.4.10.
- In 1.4.8 the Biscuit node started to send from an address that starts like a Pager's. If you added Quartermaster to your Biscuit before 1.4.8, remove the old node in the Biscuit manager app and add it again from Nearby.
- Before 1.4.17, node mode says "The 6 GHz adapter is in use for a network." for every 6 GHz adapter it cannot use. Check that the adapter is not connected to a network and has an MT7921AU or MT7925U chip.
- Before 1.4.17, pulling out the adapter while node mode runs can show "OSError: [Errno 100] Network is down". Plug the adapter back in and start node mode again.

To update, see [[CardputerZero installation|CardputerZero-installation]], or get the newest package from the [CardputerZero release](https://github.com/valleytechsolutions/Quartermaster/releases/latest) (AppStore share code **WARD**). For a DIY Pi, use the [Raspberry Pi release pi-v1.5.7](https://github.com/valleytechsolutions/Quartermaster/releases/tag/pi-v1.5.7) and see [[DIY Raspberry Pi|DIY-Raspberry-Pi]].

## The detailed guides

- [[Biscuit node|Biscuit-node]]: every step, every screen state, the name on the Biscuit, the DIY Pi keys, troubleshooting and questions.
- [[JCMK node|JCMK-node]]: every step, picking your core, every screen state, the DIY Pi keys, troubleshooting and questions.
- [[Radios and nodes|Radios-and-nodes]]: adapters and bands, the Node menu, your own ESP32 nodes, wireless nodes, aircraft and LoRa.

The project's own pages: [Biscuit node](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.7/docs/guide/biscuit.md) · [JCMK node](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.7/docs/guide/jcmk.md) · [Nodes](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.7/docs/guide/nodes.md)

## Credits

Both node modes are built on the work of others:

- **Biscuit node** works like the Biscuit Pager node for the Hak5 Pager, the [Pineapple Pager node for Biscuit](https://github.com/hak5/wifipineapplepager-payloads/pull/396) by GSHD and [CodeHedge](https://github.com/CodeHedge). It showed what a Pager node says to a Biscuit. The Biscuit, Biscuit Pro and Biscuit Ultra come from [BiscuitShop](https://biscuitshop.us), and the Biscuit Shop logo on the Node tile belongs to BiscuitShop.
- **JCMK node** works like the Pager node of the [ESP32 Dual Band Wardriver](https://github.com/justcallmekoko/ESP32DualBandWardriver) by [justcallmekoko](https://github.com/justcallmekoko), in his [Hak5 Pager payloads](https://github.com/justcallmekoko/wifipineapplepager-payloads). It showed what an external 6 GHz node says to a Dual Band Wardriver core. The JCMK logo on the Node tile belongs to justcallmekoko.

Quartermaster is made by Valleytech Solutions. If something does not work in Quartermaster's node modes, please report it on the [Quartermaster issues page](https://github.com/valleytechsolutions/Quartermaster/issues).
