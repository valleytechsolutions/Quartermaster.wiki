Quartermaster is a wardriving app for the M5Stack CardputerZero and for DIY Raspberry Pi handhelds with a Waveshare 1.44inch or 1.3inch LCD HAT. Plug in your radios and a GPS, press one key, and drive. Quartermaster coordinates eligible Wi-Fi radios, counts each device once, and writes logs in the format WiGLE expects. When the handheld is back online, the logs go to WiGLE, WDGWars and Wardrift by themselves.

This wiki describes **Quartermaster 1.5.13**. The CardputerZero and DIY versions have separate releases and packages. The **About** screen shows which version you have. It is the last line of **Settings**. See [release availability and validation](Release-1.5.13) before choosing a download.

The 1.5.13 CardputerZero and Pi app packages are available. The latest published Waveshare SD-image pair remains 1.5.12; after flashing one of those images, update its app with the 1.5.13 Pi package. New 1.5.13 images are not available yet. See [Downloads](#downloads) below for the separate choices.

The update reduces long-drive memory retention and display stalls, keeps final summary counts with their original visits, and corrects aircraft upload requests and receipts. [Controlled channel assignments](Channel-priority) cover every eligible band while internal Wi-Fi continues scanning independently, with its overlap reported separately. Popular choices add a learned 5 GHz revisit focus and bounded optional monitor dwell. [Wi-Fi availability](6-GHz-availability) explains the OS country and Linux band limits without changing them.

Saved preferences, including Monitor On/Off, are preserved; Auto and Monitor Off remain the defaults for a new installation. Long-drive hardware acceptance is still required. Interface translations and the native HackRF receiver retain their separate acceptance limits. The [HackRF host-tools guide](HackRF-host-tools) covers One and Pro setup. The [Scout GPIO guide](Scout-GPIO-Flow) covers the existing FLOW2 path. The separate [Pingequa Companion path](Scout-Companion) includes Python SYNC-2W v4 support and source for an explicitly built, verified native worker; migration remains experimental and explicit.

Version 1.5.12 introduced [capability-aware channel sharing](Channel-priority) to all three normal Channel priority choices, including Auto. Eligible radios receive different settled channel shares; brief overlap during handoffs preserves coverage, and independent receivers remain identified separately. [Radio tuning](Getting-the-most-networks#radio-tuning) uses the same scan owner. The update also added bounded automatic [Scout recovery](Scout-GPIO-Flow), [saved upload batches from one request](Uploads), and clearer saved-offline-node labels. Existing preferences are retained and Monitor remains Off by default. See [the 1.5.12 release notes](Release-1.5.12) for its release-time acceptance limits.

Version 1.5.11 introduced compact [Waveshare list menus and live totals](DIY-Raspberry-Pi#screens), opt-in [local recording without GPS](Local-recordings-without-GPS), [per-adapter band choices](Wi-Fi-adapters#automatic-wi-fi-and-radio-choices), [popular-channel revisits with full sweeps](Channel-priority), [remembered hidden-network names](Hidden-networks-and-names), clearer Wi-Fi diagnostics, and the [Kali framebuffer startup correction](Kali-framebuffer-startup). It also carried the [Scout recovery and transport safeguards](Scout-GPIO-Flow), recording lifecycle and upload fixes. At that release, ordinary Auto scanning, USB Monitor Off and recording without GPS Off were the defaults. [What changed in 1.5.11](Release-1.5.11).

Version 1.5.8 introduced explicit [[Scout C5 recovery|Scout-GPIO-Flow#if-the-link-is-interrupted]] and [[USB monitor diagnostics|USB-monitor-mode#usb-monitor-debug]]. One manual Upload follows accepted WDGWars jobs through bounded status checks; [[upload-history recovery|Uploads#recovering-upload-history]] protects confirmed receipts and holds uncertain entries for review. Saved preferences, node firmware and the separate GPS path are retained. See [[what changed and what still needs testing|Release-1.5.8]].

Version 1.5.7 introduced opt-in experimental [[Scout Cap GPIO operation|Scout-GPIO-Flow]] on CardputerZero, alongside its separate USB image and factory identity check. On one tested system, the official application and persistent setup passed one normal cold boot and two app reconnects, then saved Scout/internal-radio and dual-USB recordings. Scout stayed connected through one USB adapter replug; the dual-USB report also recorded brief usable-GPS gaps and USB scan errors, whose causes remain unconfirmed. The [[hardware acceptance table|Scout-GPIO-Flow#what-has-been-checked-on-hardware]] gives the results and limits. Further cold starts, wireless hub traffic, Recon and broader loads remain open checks. [[My nodes|Nodes]] now makes the **Scanner** and dedicated **Hub** roles explicit; a hub forwards wireless observations and does not scan locally.

The [[Scout installation guide|Scout-GPIO-Flow#first-installation-on-cardputerzero]] covers the on-device USB flasher, explicit host setup and exact-owned rollback. Installing the app does not enable Scout boot changes. Runtime C5 data and GPS can use the top connector, but firmware installation and recovery use the Scout's own USB socket while detached.

Version 1.5.6 introduced clearer AIR and MESH upload controls, [[recording recovery|Recording-recovery]], [[performance diagnostics|Performance-and-diagnostics]], per-node band settings and corrected node identities. The detached Scout USB node profile and HackRF ADS-B reception remain experimental.

Version 1.5.5 added calibrated alert playback, [[clock recovery|Clock-and-upload-recovery]], clearer Bluetooth status and [[optional full-channel USB monitoring|USB-monitor-mode]]. Deep scan remains off by default, and existing settings, logs and keys are retained. Full-channel monitoring remains experimental pending a physical field test.

Version 1.5.4 added [[PALPack]] and other optional CardputerZero board profiles, plus [[Waveshare display rotation|Waveshare-display-rotation]] and experimental [[HG HAT|HG-HAT]] status for Zero 2 W. Standard remains the CardputerZero default.

See [[Radio in 1.5.3|Radio-1.5.3]] for public LoRa messaging, radio selection, short spectrum checks and the remaining hardware-verification limits. The release also includes recording protection and the updated Waveshare controls.

| CardputerZero | DIY, Waveshare 1.44inch LCD HAT | DIY, Waveshare 1.3inch LCD HAT |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.13/docs/screens/home.png" width="300" alt="The CardputerZero menu: eight tiles, from Wardrive to Node"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.13/docs/screens/diy/128/menu.png" width="160" alt="The DIY menu on the 1.44inch HAT, with Wardrive chosen"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.13/docs/screens/diy/240/menu.png" width="160" alt="The DIY menu on the 1.3inch HAT, with Wardrive chosen"> |

*Screens shown here are rendered examples using sample data; they are not physical test captures.*

For a tri-band adapter with missing 6 GHz results, start with [Wi-Fi availability on Linux](6-GHz-availability).

## Start with the hardware you have

| What you have | Where to start |
| --- | --- |
| A CardputerZero that opens to its home screen | [Install the CardputerZero app](/valleytechsolutions/Quartermaster/wiki/CardputerZero-installation) from the AppStore with share code **WARD**, or with one command. |
| A new CardputerZero-Lite, a blank microSD card, or a system that needs recovery | [Write the CardputerZero system image](/valleytechsolutions/Quartermaster/wiki/CardputerZero-installation#write-or-restore-the-system-image), then install the app. |
| A Raspberry Pi and a Waveshare 1.44inch or 1.3inch LCD HAT | [Build a DIY Quartermaster](/valleytechsolutions/Quartermaster/wiki/DIY-Raspberry-Pi). Start with the published 1.5.12 SD image for your HAT, then update the app to 1.5.13. |
| A RaspyJack handheld | [Use your Pi and HAT for Quartermaster too](/valleytechsolutions/Quartermaster/wiki/DIY-Raspberry-Pi#troubleshooting), on a second card or on your RaspyJack card. Only one app can use the HAT at a time. |
| A PINGEQUA Scout Cap for CardputerZero | [Installation, GPS, firmware choices and current limits](Scout-Cap). |
| An ESP32-C5, C3, C6 or S3 board | [Flash it and add it as a Quartermaster Node](/valleytechsolutions/Quartermaster/wiki/Radios-and-nodes), an extra Wi-Fi scanner on USB or wireless. |
| A 6 GHz USB adapter and a Biscuit or a Dual Band Wardriver | [Make Quartermaster its 6 GHz node](/valleytechsolutions/Quartermaster/wiki/6-GHz-node-mode). The adapter needs an MT7921AU or MT7925U chip, such as the ALFA AWUS036AXM. |
| An RTL-SDR stick, or a Cap LoRa-1262 on a CardputerZero | [Log aircraft and LoRa mesh nodes](/valleytechsolutions/Quartermaster/wiki/Radios-and-nodes) too. |

## What Quartermaster does

Both versions do all of this, except LoRa mesh and a GPS on the Cap LoRa-1262 or the Grove port. Those need the CardputerZero.

**Radios**

- **Coordinated Wi-Fi scanning.** Eligible USB adapters and verified supported nodes receive shares within their supported and selected bands. Built-in Wi-Fi keeps scanning independently and carrying its internet connection, so its scans can overlap the controlled shares. Receiver changes trigger bounded reassignment; transitions can briefly overlap and older or independent receivers remain visible. See [channel sharing and coverage limits](Channel-priority).
- **Scan completion notifications.** Linux can wake an adapter's waiting worker when a sweep finishes. Quartermaster retains fallback polling, request spacing, deadlines and partial-result handling. NetworkManager and the driver still determine when another scan can start. Normal GPS and recording filters continue to apply. See [Getting the most networks](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.13/docs/guide/more-networks.md#how-fast-an-adapter-scans).
- **Bluetooth beside it.** The built-in radio logs Bluetooth LE and classic devices in every wardrive.
- **No adapter needed.** The built-in Wi-Fi, Bluetooth and a GPS make a full wardriver.
- **Nodes.** Small ESP32-C5, C3, C6 and S3 boards scan Wi-Fi beside your adapters, and Quartermaster shares the channels out between them. You can use up to 20 nodes: up to 8 plugged in and up to 17 wireless through one hub node.
- **A 6 GHz node for a Biscuit or a Dual Band Wardriver.** With a 6 GHz USB adapter, Quartermaster can add the 6 GHz band to another wardriver. See [The two 6 GHz node modes](#the-two-6-ghz-node-modes) below.
- **Aircraft.** Plug in an RTL-SDR stick and the aircraft around you are logged. The aircraft viewer lists them live and shows the route each one flew.
- **LoRa mesh and public messaging.** On the CardputerZero, use the Cap LoRa-1262 or a compatible MeshStick, MeshToad or Glytch USB radio. A wardrive only listens and logs mesh nodes. Outside collection, **Radio > LoRa > Messaging** can receive and, once enabled, send public Meshtastic or MeshCore messages.
- **Short spectrum checks.** **Radio > Spectrum** offers bounded receive-only band checks with RTL-SDR or HackRF-compatible USB hardware. Collection has priority; continuous SDR sweeping during wardriving is not enabled.
- **GPS from anything.** A USB receiver or gpsd, and on the CardputerZero also the Cap LoRa-1262 or a Grove GPS unit. Quartermaster finds it by itself.

**Logs and uploads**

- **The closest and the furthest sighting.** Each device is logged once at its strongest and once at its weakest sighting, each with its own position.
- **Logs WiGLE accepts.** WigleWifi-1.6 files require a usable GPS fix and clock. Optional [unlocated recordings](Local-recordings-without-GPS) stay local and are excluded from every upload destination.
- **Uploads by themselves.** Wi-Fi and Bluetooth go to WiGLE, WDGWars and Wardrift. Aircraft and mesh nodes go to WDGWars and Wardrift. Every log shows what each site did with it.
- **Keys from your phone.** Scan a QR code, enter the PIN and paste your keys. You can also type them on the handheld and test each one there. **Keys** is in **Settings**, the line above **About**.
- **Your stats.** The **Stats** tile shows your own numbers and ranks on WiGLE, WDGWars and Wardrift, with a full page for each site. WiGLE and WDGWars answer with your upload keys. Wardrift asks you to sign in once. See [[Stats]].

**Alerts and more**

- **Drive Alerts.** While you wardrive, a banner and a tone warn you about Flock cameras, Axon body cams, Meta glasses and any other kind you pick. Each kind can have its own tone from the available tone list. Alerts use only what the wardrive already hears.
- **Recon.** A separate mode that watches for cameras, trackers such as AirTags, Remote ID drones and more. It grades the evidence, warns you, tells you if a device seems to follow you, and has a signal finder and a [fox hunt](/valleytechsolutions/Quartermaster/wiki/Settings-and-alerts#fox-hunt) to walk it down. Recon and a wardrive never run at the same time.
- **Deep scan.** Off until you turn it on. A spare USB adapter listens in monitor mode during a wardrive or Recon. It adds every network it hears to the log and finds Flock cameras from their probes. With it on, Recon and Drive Alerts also hear drones that send Remote ID over Wi-Fi.
- **Four themes.** **Settings > Theme** offers **Dark**, **Light**, **BWM** and **WDGWars**. The change shows at once, also during a wardrive.
- **Recording protection.** On CardputerZero, 5% battery or less off the charger sounds an alarm, saves and stops the wardrive. Storage failures and low space produce prominent warnings; GPS warning sounds are optional. A DIY Pi retains its earlier low-battery saving behavior when its power supply reports a battery.

| Dark | Light |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.13/docs/screens/theme-dark.png" width="300" alt="A wardrive in the Dark theme: black with brass gold"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.13/docs/screens/theme-light.png" width="300" alt="The same wardrive in the Light theme: a light background with dark text"> |
| **BWM** | **WDGWars** |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.13/docs/screens/theme-bwm.png" width="300" alt="The same wardrive in the BWM theme: black and red"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.13/docs/screens/theme-wdgwars.png" width="300" alt="The same wardrive in the WDGWars theme: black with cyan, purple and pink"> |

## The Node menu

Everything about nodes is in one place, the **Node** menu. On the CardputerZero, **Node** is the last tile of the menu, with the Biscuit Shop and JCMK logos. Press **N** to open it. On a DIY Pi, **Node** is the last item of the menu. Move to it and press **OK**.

The Node menu has four parts:

1. **My nodes**: your Quartermaster Nodes on USB or wireless, plus the prepared Scout top connector on CardputerZero. Add and name nodes, choose **Scanner** or **Hub**, or open a connected hub to add wireless nodes. See [[Nodes]].
2. **Flash a node**: put the node firmware on an ESP32-C5, C3, C6 or S3 board. When a new board is back as a node, **OK** adds it to **My nodes**.
3. **Biscuit node**: Quartermaster becomes the 6 GHz node of a Biscuit.
4. **JCMK node**: Quartermaster becomes the 6 GHz node of a Dual Band Wardriver.

The line under the tile says what is going on: the state of a node mode while one runs, new nodes to add, or how many nodes you have. In versions before 1.4.10, **Nodes**, **Flash a node** and **Biscuit node** are in **Settings**, and the last tile is **Biscuit Node**.

| CardputerZero | DIY, 1.44inch HAT | DIY, 1.3inch HAT |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.13/docs/screens/node-menu.png" width="300" alt="The Node menu: My nodes, Flash a node, Biscuit node and JCMK node"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.13/docs/screens/diy/128/node-menu.png" width="160" alt="The Node menu on the 1.44inch HAT"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.13/docs/screens/diy/240/node-menu.png" width="160" alt="The Node menu on the 1.3inch HAT"> |

## The two 6 GHz node modes

Most Biscuits cannot hear 6 GHz, and the nodes of a Dual Band Wardriver scan 2.4 and 5 GHz. With a 6 GHz USB adapter, Quartermaster can be the 6 GHz node of either one. The other device runs the wardrive and logs everything with its own GPS. Quartermaster scans 6 GHz only, and goes back to 2.4 GHz channel 6 for a moment, again and again, to send what it heard.

| | Biscuit node | JCMK node |
| --- | --- | --- |
| Works with | A Biscuit, Biscuit Pro or Biscuit Ultra from [BiscuitShop](https://biscuitshop.us), with firmware v1.7.0 or newer, set to **Extended** node mode | justcallmekoko's [ESP32 Dual Band Wardriver](https://github.com/justcallmekoko/ESP32DualBandWardriver) in **Core** mode, with ESP-NOW encryption off. Firmware v2.4.1 or newer confirms each network it gets. |
| Quartermaster joins as | A Pager node, `Pager:v1.1.0`, exactly like the Biscuit Pager node for the Hak5 Pager by GSHD and CodeHedge | An external 6 GHz node, listed on the core as **6G EXT**, like justcallmekoko's own Pager node |
| How you pair | On the Biscuit: search for nodes in the Biscuit manager app and add it | On Quartermaster: the first start lists the cores that answer, and you pick yours once |
| Step-by-step guide | [Biscuit node](/valleytechsolutions/Quartermaster/wiki/Biscuit-node) | [JCMK node](/valleytechsolutions/Quartermaster/wiki/JCMK-node) |

Both modes need:

- A 6 GHz USB Wi-Fi adapter with an MT7921AU or MT7925U chip, such as the ALFA AWUS036AXM. The built-in Wi-Fi has no 6 GHz.
- A Wi-Fi country that allows 6 GHz. In most countries it does.
- For JCMK node, Quartermaster 1.4.10 or newer. JCMK node and the **Node** menu are new in 1.4.10.

While a node mode runs, a wardrive and Recon wait, and only one node mode runs at a time. Both modes work the same way on a DIY Pi with a 6 GHz USB adapter.

| Biscuit node, scanning 6 GHz | JCMK node, scanning 6 GHz |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.13/docs/screens/biscuit-node.png" width="320" alt="Biscuit Node while it scans 6 GHz for a Biscuit Pro"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.13/docs/screens/jcmk-node.png" width="320" alt="JCMK Node while it scans 6 GHz for a Dual Band Wardriver core"> |

Start with [[6 GHz node mode|6-GHz-node-mode]]. It explains both modes step by step. These modes exist thanks to [justcallmekoko](https://github.com/justcallmekoko) and [CodeHedge](https://github.com/CodeHedge). See [[Credits]].

## Using Quartermaster

- [[First drive and controls|First-drive-and-controls]] covers the GPS, the controls and saving a drive.
- [[Wi-Fi adapters and radio assignments|Wi-Fi-adapters]] explains automatic scanning, supported bands, Bluetooth controller selection and helper diagnostics.
- [[Radios and nodes|Radios-and-nodes]] covers Wi-Fi adapters and bands, aircraft and the LoRa cap. [[Nodes]] covers ESP32 flashing, saved roles, pairing and current node status.
- [[Scout Cap|Scout-Cap]] covers PINGEQUA hardware, GPS and firmware choices. [[Scout GPIO setup|Scout-GPIO-Flow]] explains first installation, updates and rollback; the [[GPIO protocol reference|Scout-GPIO-Protocol]] documents the bounded transport for developers.
- [[6 GHz node mode|6-GHz-node-mode]], [[Biscuit node|Biscuit-node]] and [[JCMK node|JCMK-node]] cover Quartermaster as the 6 GHz node of another wardriver.
- [[Top port USB board|Top-port-USB-board]] explains the Valleytech expansion board, its 10 µF capacitor and how the extra USB socket works.
- [[CardConverter V2 integration|CardConverter-V2]] covers experimental C5 Flipper adapter support, connector routing and the physical acceptance plan.
- [[BabelFin settings and bench checks|BabelFin]] covers experimental adapter/module settings, C5 Node setup, pin maps and bench checks. These board profiles are opt-in and physically unverified.
- [[PALPack for CardputerZero|PALPack]] covers the experimental USB-scanner/GPIO-GPS arrangement and power qualification.
- [[Waveshare display rotation|Waveshare-display-rotation]] and [[HG HAT for Zero 2 W|HG-HAT]] cover separate DIY-only features.
- [[Settings and alerts|Settings-and-alerts]] explains the settings, Drive Alerts and Recon.
- [[Uploads]] explains queued jobs, accepted receipts and recovery of damaged upload history.
- [[Logs and uploads|Logs-and-uploads]] covers the files, backups, phone setup, and sending logs to WiGLE, WDGWars and Wardrift.
- [[Stats]] shows your own numbers and ranks on WiGLE, WDGWars and Wardrift, and how to sign in to Wardrift.
- [[Troubleshooting]] covers blank screens, missing GPS fixes, empty logs, and USB or upload problems.
- [WiGLE stuck on Waiting with a clock error](Logs-and-uploads#wigle-clock-error) · [Built-in Bluetooth on Gh0st OS](Troubleshooting#built-in-bluetooth-on-gh0st-os)
- [[Credits]] thanks the people and projects that Quartermaster builds on, and has the license.

The project's [user guide](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.13/docs/guide/README.md) has every detail, and the [changelog](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.13/CHANGELOG.md) says what each version brought.

## Quartermaster inside RaspyJack

RaspyJack's Quartermaster menu entry opens the installed app on CardputerZero or either Waveshare HAT. Select **Payload > Reconnaissance > Quartermaster**. Choose **Quit** on Quartermaster's menu to return to RaspyJack. Use a RaspyJack build that includes the complete Quartermaster display handoff. On Waveshare it reuses RaspyJack's display configuration and returns control on exit. See [DIY troubleshooting](DIY-Raspberry-Pi#troubleshooting) for a missing display bridge or black screen, and the [upstream integration](https://github.com/7h30th3r0n3/Raspyjack/pull/124) for its history. CardputerZero uses its separate launcher path.

The 1.5.13 bundled payload update is ready for review in [RaspyJack PR 132](https://github.com/7h30th3r0n3/Raspyjack/pull/132) and is not merged as of December 26, 2026. Updating standalone Quartermaster does not replace RaspyJack's vendored payload source.

## Downloads

- **CardputerZero:** the AppStore, share code **WARD**, or the [CardputerZero package](https://github.com/valleytechsolutions/Quartermaster/releases/latest), the GitHub release with the **Latest** badge. This package is only for the CardputerZero.
- **DIY app update:** the [Quartermaster Pi 1.5.13 package and checksum](https://github.com/valleytechsolutions/Quartermaster/releases/tag/pi-v1.5.13). Install this package on an existing compatible DIY system; it does not replace the OS or kernel.
- **DIY SD images:** the [1.5.12 paired Waveshare images and Imager manifest](https://github.com/valleytechsolutions/Quartermaster/releases/tag/pi-v1.5.12) remain the latest published pair. Flash the correct HAT image, then update its app to 1.5.13. The DIY releases retain their **Pre-release** label pending physical acceptance.
- **Nodes:** the [Quartermaster Node web flasher](https://valleytechsolutions.github.io/Quartermaster/flasher/), for ESP32-C5, C3, C6 and S3 boards, in Chrome or Edge on a computer or Chrome on Android.

[Project README](https://github.com/valleytechsolutions/Quartermaster#readme) · [[Credits and license|Credits]]
