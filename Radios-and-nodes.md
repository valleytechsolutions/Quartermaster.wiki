Open **Hardware** before your first drive. It shows which Wi-Fi adapters Linux started, their bands, the Bluetooth adapter, GPS, and optional receivers.

| Hardware | What Quartermaster does with it |
| --- | --- |
| Onboard Wi-Fi or supported USB Wi-Fi | Surveys the bands the adapter and its Linux driver expose. Each active adapter can scan alongside the others. |
| Bluetooth | Records Bluetooth LE and classic observations during a drive. |
| GPS | Reads USB NMEA or local gpsd on either host. CardputerZero can also use a Grove GPS or the GPS on its LoRa cap. |
| ESP32-C5 Quartermaster Node | Adds a 2.4/5 GHz Wi-Fi receiver. With multiple nodes the host divides the channels between them. Per-node Bluetooth shares the node’s scan time. |
| RTL2832U USB SDR | Receives aircraft ADS-B during a drive. |
| M5Stack Cap LoRa-1262 | CardputerZero-only receive support for public Meshtastic/MeshCore traffic. The cap also provides GPS. |

## Wi-Fi bands and power

An adapter’s chipset, USB device ID, kernel driver, installed firmware, and power supply determine which bands work. For example, the project lists supported MediaTek MT7921AU adapters for 2.4, 5, and 6 GHz. Check **Hardware** for the bands available on your unit. Set **Settings → Country** for the region where your nodes and LoRa cap operate. [Supported chipsets and adapter notes](https://github.com/valleytechsolutions/Quartermaster#wi-fi-adapters)

## Add an ESP32-C5 node

The project lists the **Seeed XIAO ESP32-C5**, **M5Stack Stamp-C5**, and **Espressif ESP32-C5-DevKitC-1** with chip revision v1.0 or newer. The early v0.1 sample chip is incompatible. A node is optional. Before installing it, save any existing firmware or data you need from that board. A first installation erases its flash.

1. Connect the C5 to a computer with a USB data cable. Open the node flasher in a supported Web Serial browser such as desktop Chrome or Edge. It also works in supported Chrome on Android. [Quartermaster Node flasher](https://valleytechsolutions.github.io/Quartermaster/flasher/)
2. Choose **First install** for a new node or **Update, keep settings** for an existing Quartermaster Node. Select the board’s serial port and wait for completion.
3. Alternatively, attach the C5 to your Quartermaster host. With the drive and Recon stopped, use **Settings → Flash a node**, select the board and choose the appropriate install or update action.
4. Leave the flashed node connected and open **Settings → Nodes**. Select **New node found** and press **OK** to add it. Set your country, then check the node listing under **Hardware**.
5. To update later, open the saved node and use **Update firmware** when offered. You can rename it and choose whether it also scans Bluetooth.

For a node that needs bootloader mode, the XIAO uses **BOOT** while plugging in, the DevKitC-1 uses **BOOT** plus **RESET**, and the Stamp-C5 uses G28 held to GND while connecting. Check your board’s exact identity before flashing. [Node firmware, pin and board documentation](https://github.com/valleytechsolutions/Quartermaster/blob/main/firmware/README.md)

### Wireless nodes

One USB node can act as the hub for up to eight paired wireless nodes. In **Settings → Nodes**, open the plugged-in node and enable **Hub for wireless nodes**. Choose **Add a wireless node**. During the 60-second pairing window, power the remote node separately and hold its BOOT control for two seconds. Confirm the new node on the host. Hub mode needs node firmware 1.1.0 or newer. The hub receives reports while the remote nodes scan.

Wireless observations use the host position at the time of reception with a wider accuracy estimate because the node can be some distance away. [Wireless node behavior](https://github.com/valleytechsolutions/Quartermaster#wireless-nodes)

## Aircraft and LoRa

An RTL2832U stick adds an aircraft count and aircraft files to a drive. **Aircraft (ADS-B) → Auto** uses a receiver when available. Quartermaster can also read local results from supported readsb or dump1090 installations. Aircraft files are eligible for WDGWars and Wardrift. [Aircraft support](https://github.com/valleytechsolutions/Quartermaster#aircraft)

On the CardputerZero, fit the Cap LoRa-1262 while powered off. At launch Quartermaster checks for the cap. **LoRa mesh → Auto** listens during the drive when available. The selected country determines supported LoRa bandwidth/frequency profiles. Public Meshtastic nodes and verified MeshCore adverts go in a separate mesh file. Optional LoRaWAN network alerts cover a subset of uplinks. The cap’s GPS remains available while listening. [Mesh radio support](https://github.com/valleytechsolutions/Quartermaster#mesh-nodes)
