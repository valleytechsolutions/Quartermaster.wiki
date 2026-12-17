JCMK node mode makes Quartermaster a **6 GHz node** for [justcallmekoko](https://github.com/justcallmekoko)'s [ESP32 Dual Band Wardriver](https://github.com/justcallmekoko/ESP32DualBandWardriver), also called the C5 Wardriver. The Dual Band Wardriver runs the wardrive in **Core** mode and logs everything with its own GPS. Its own nodes scan 2.4 and 5 GHz. Quartermaster adds the 6 GHz band.

Quartermaster joins the core as an **external 6 GHz node**, as justcallmekoko's own Pager node does (the C5 Wardriver node payload for the Hak5 Pager, in his [Hak5 Pager payloads](https://github.com/justcallmekoko/wifipineapplepager-payloads)). The core lists it on its **Nodes** screen as **6G EXT**.

This page is for Quartermaster 1.5.8, on the CardputerZero and on a DIY Raspberry Pi. JCMK node mode is new in 1.4.10. For an overview of both node modes, see [[6 GHz node mode|6-GHz-node-mode]].

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/jcmk.png" width="320" alt="The JCMK Node screen before the node is started: what to do, with the JCMK logo">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/jcmk-pairing.png" width="320" alt="JCMK Node listing two cores that answered, with how strong each one is heard">
</p>

## What JCMK node mode does

- It joins the core as an **external 6 GHz node**, as the Pager node does. The core lists it on its **Nodes** screen as **6G EXT**, after the last two parts of the node's address.
- It scans **6 GHz only**. About every 1.5 seconds it goes back to 2.4 GHz channel 6 for a moment to talk to the core. A network it hears there is never sent.
- It sends each network it hears to the core: the network's address, name, security, channel and signal. It waits for the core to confirm it, and sends it again when the core did not. A network is sent again at most every 30 seconds.
- The core gives it no channels. The core's own nodes keep their share of the 2.4 and 5 GHz channels.
- It is paired with one core. The first start lists the cores around you, and you pick yours once. Quartermaster keeps it, as the Pager node does.

## JCMK node or a Dual Band Wardriver node?

The two work the other way round:

- **JCMK node mode (this page):** the Dual Band Wardriver runs the wardrive and keeps the log. Quartermaster is its 6 GHz node.
- **A Dual Band Wardriver node on Quartermaster's hub:** Quartermaster runs the wardrive and keeps the log. A Dual Band Wardriver in node mode, with encryption off, is a wireless node of Quartermaster's hub, and Quartermaster gives it channels. See [[Radios and nodes|Radios-and-nodes]].

## What you need

- A **6 GHz USB Wi-Fi adapter**: a Wi-Fi 6E adapter with an **MT7921AU** or **MT7925U** chip, such as the ALFA AWUS036AXM. The built-in Wi-Fi has no 6 GHz. See [The 6 GHz adapters that work](#the-6-ghz-adapters-that-work).
- A Wi-Fi country that allows 6 GHz. In most countries it does. On a DIY Pi, set the Pi's own Wi-Fi country (see [On a DIY Raspberry Pi](#on-a-diy-raspberry-pi)).
- An ESP32 Dual Band Wardriver in **Core** mode, with **ESP-NOW encryption off**. Its 6 GHz nodes only work with encryption off, as with the Pager node.
- Dual Band Wardriver firmware **v2.4.1 or newer**, which justcallmekoko's Pager node needs too. It confirms each network it gets.
- Deep scan's radio helper. It comes with Quartermaster. Node mode uses it even when Deep scan is off. On the CardputerZero, restart once after the first install of Quartermaster so that Quartermaster may use it.
- Quartermaster 1.4.10 or newer, no wardrive and no Recon running, and Biscuit node mode off.

Quartermaster's own GPS is not used. The core logs with its own GPS.

## Step 1: Get ready

1. Plug the 6 GHz adapter into Quartermaster. On a Pi Zero, use an OTG hub if the Pi has other USB devices too.
2. Open **Hardware** (press **H** on the CardputerZero menu, or choose **Hardware** on a Pi). Check that the adapter's line shows **6 GHz**.
3. Make sure the adapter is not connected to a Wi-Fi network.
4. Turn on the Dual Band Wardriver. Set it to **Core** mode, with **ESP-NOW encryption off**.
5. Look at the core's **Nodes** screen. It shows the core's own address. You need it in the next step to pick the right core.

## Step 2: Start node mode and pick your core

**On the CardputerZero:**

1. On the menu, press **N**. Or move to **Node**, the last tile, and press **OK**.
2. Move to **JCMK node** with **F** and **X**, and press **OK**. The **JCMK Node** screen opens.
3. Press **OK** again to start.
4. The first time, the screen says **Pick a core**. It lists each core that answers, with its address and how strong it is heard, such as **Core 30:ED:A0:5C:41:0B** and **-48 dBm**.
5. Move to yours with **F** and **X**, and press **OK**. A message says "Paired with core" and its address.
6. The screen says **Waiting** until the core answers, then **Scanning**. On the core's **Nodes** screen, Quartermaster shows as **6G EXT**.

**On a DIY Pi:**

1. On the menu, move the joystick down to **Node**, the last item, and press the joystick or **K1** (**OK**).
2. Move to **JCMK node** and press **OK**.
3. Press **OK** again to start.
4. The first time, the screen says **Pick a core** and lists the addresses of the cores that answer.
5. Move the joystick to yours and press **OK**.
6. The screen says **Waiting** until the core answers, then **Scanning**. The core lists this node as **6G EXT**.

Good to know:

- **While the cores are listed, OK picks one.** To stop the node instead, press **S** on the CardputerZero, or hold **K3** > **Stop node** on a Pi.
- **No core listed yet?** The screen says "Looking for cores on channel 6. Set the Dual Band Wardriver to Core mode with ESP-NOW encryption off." Check the core and keep it near.
- **A core that stops answering** leaves the list after about 10 seconds. If the core you are on stops answering just as you press **OK**, the screen says "That core stopped answering. Pick one again." and picks nothing.
- **Many cores?** The CardputerZero lists four at a time. When more answer, the bottom line says how many, such as **6 answered**.
- **Every later start joins the same core.** You only pick once.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/jcmk-pairing.png" width="320" alt="JCMK Node listing two cores to pick from: the first at -48 dBm, the second at -77 dBm">
</p>

## Step 3: Wardrive with the core

1. Start a wardrive on the Dual Band Wardriver.
2. Quartermaster's screen says **Scanning** and counts:
   - **6 GHz heard**: networks the adapter heard on 6 GHz.
   - **Sent**: networks the core confirmed. With a core that confirms nothing, the networks sent to it.
   - **Updates**: the same, counting a network again each time it is sent.
   - **Waiting**: networks waiting for the next moment on channel 6.
3. On the CardputerZero, the right side of the screen also shows the core's address, the adapter in use (such as **Adapter wlan1**), the 6 GHz channel it is listening on, and how long node mode has been on.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/jcmk-node.png" width="320" alt="The JCMK Node screen while it scans 6 GHz for its core: 96 networks heard and 88 sent">
</p>

## Leave it running, or stop it

- **To leave the screen,** press **Esc** (**K2** on a Pi). Node mode keeps running, and the menu shows its state under the **Node** tile.
- **To stop node mode,** open **Node > JCMK node** again and press **OK**. While the screen says **Pick a core**, **OK** picks a core instead, so press **S** to stop (hold **K3** > **Stop node** on a Pi). The screen says **Stopping**, and the adapter goes back to normal.
- **Closing Quartermaster** also stops node mode and puts the adapter back. Start it again the next time you open Quartermaster. It joins the same core.

While node mode runs, a wardrive and Recon wait: node mode scans 6 GHz and nothing else. Stop it first. Only one node mode runs at a time, so stop [[Biscuit node|Biscuit-node]] mode before you start this one.

## Pick another core

Every start joins the core you picked. While the node is off, the JCMK Node screen shows that core's address at the bottom, such as "Core 30:ED:A0:5C:41:0B · P picks another".

**On the CardputerZero:**

1. Stop the node if it runs.
2. On the JCMK Node screen, press **P**. A message says "The next start lists the cores to pick from."
3. Press **OK** to start. The screen lists the cores again.

**On a DIY Pi:**

1. Stop the node if it runs.
2. On the JCMK Node screen, hold **K3** and choose **New core**.
3. Press **OK** to start. The screen lists the cores again.

If you press **P** while the node runs, Quartermaster says "Stop the node to pick another core."

## Every screen state and what to do

While node mode runs, the big colored word on the JCMK Node screen is the state: at the top right on the CardputerZero (at the top left while it lists cores), and at the top on a Pi. The Node menu shows the same word beside **JCMK node**, and the menu shows it under the **Node** tile.

| The screen says | What it means | What to do |
| --- | --- | --- |
| **Off** (in the Node menu) | Node mode is not running. The screen shows the heading **JCMK Node** and what to do. | Press **OK** to start. |
| **Starting** | "Putting the 6 GHz adapter in node mode." | Wait a moment. |
| **Pick a core** | "The cores that answer are listed. Pick yours and press OK." | Choose your core with **F** and **X** (the joystick on a Pi) and press **OK**. If no core is listed, set the Dual Band Wardriver to Core mode with ESP-NOW encryption off. **S** stops the node (hold **K3** > **Stop node** on a Pi). |
| **Waiting** | "Set the core to Core mode with ESP-NOW encryption off." The core does not answer. | Turn the core on, set it to Core mode with ESP-NOW encryption off, and keep it near. To pick another core, stop the node and press **P** (hold **K3** > **New core** on a Pi). |
| **Scanning** | "Scanning 6 GHz for the core. It lists this node as 6G EXT." | Start a wardrive on the Dual Band Wardriver. |
| **Encryption on** | "Turn ESP-NOW encryption off on the core. Its 6 GHz nodes need it off." The core talks to its own nodes encrypted. Nothing is sent while it is on. | Turn ESP-NOW encryption off on the core. A core with encryption on and no nodes of its own shows **Not confirmed** instead. |
| **Not confirmed** | "The core confirms nothing. Turn its encryption off, or update it to v2.4.1 or newer." | A core with ESP-NOW encryption on never confirms networks, and neither does firmware older than v2.4.1. Turn encryption off, or update the Dual Band Wardriver. Quartermaster keeps sending every network, without waiting. |
| **Stopping** | "Putting the adapter back." | Wait a moment. |
| **Stopped** (in the Node menu) | Node mode could not start, or it stopped by itself. The JCMK Node screen shows the reason in red. | Read the reason and see the next table. Then press **OK** to start again. |

If the core stops answering, the screen goes back to **Waiting** after a short while. The node stops scanning until the core answers again.

## When node mode cannot run

When node mode cannot start, or stops by itself, the Node menu says **Stopped**. The JCMK Node screen then shows one of these messages in red.

| Message | What to do |
| --- | --- |
| Plug in a 6 GHz USB adapter, such as an ALFA AWUS036AXM. | No USB adapter is plugged in. Plug in a 6 GHz adapter. |
| No 6 GHz channels on the USB adapter. It needs a Wi-Fi 6E chip (MT7921AU or MT7925U) and a country that allows 6 GHz. | The adapter has no Wi-Fi 6E chip, or the Wi-Fi country allows no 6 GHz. On a DIY Pi, set the Pi's own Wi-Fi country (see below). |
| Node mode needs a 6 GHz adapter with an MT7921AU or MT7925U chip. | The adapter has 6 GHz, but node mode works only with these two chips, such as the ALFA AWUS036AXM. |
| The 6 GHz adapter has no monitor mode. | The adapter's driver has no monitor mode (the way of listening that node mode uses), so it cannot hear or send node messages. |
| Node mode talks on 2.4 GHz channel 6, and the 6 GHz adapter does not have it. | The Wi-Fi country leaves out channel 6. |
| The 6 GHz adapter is in use for a network. Disconnect it first. | Disconnect the adapter from the network first. Before 1.4.17, node mode said this for every 6 GHz adapter it could not use. On an older version, also check that the adapter has an MT7921AU or MT7925U chip. |
| The 6 GHz adapter went away. Plug it back in and press OK to start again. | The adapter was pulled out or lost power while node mode ran. Node mode stopped at once. Plug the adapter back in and press **OK**. |
| The radio helper is still the last version. Try again in a minute. | You updated Quartermaster a moment ago. The helper of the older version is still running, and it closes by itself. Wait a minute and press **OK** again. |
| Radio helper not installed. Update Quartermaster in the AppStore. | The helper is missing. Install or update Quartermaster. On a Pi this message is "Radio helper not found. Reinstall the Pi package from GitHub." (see below). |
| Restart the Cardputer once so the new permission applies. | Restart the CardputerZero once. On a Pi it says "Restart the Pi once so the new permission applies.": restart the Pi. |
| Radio helper failed: ... | Restart the CardputerZero or the Pi. If it stays, report it with `errors.log`. |
| Node mode hit a problem. See errors.log. | Report it with `~/quartermaster/errors.log`. |
| The radio helper stopped. | Press **OK** to start node mode again. |

## Other messages

These show for a few seconds at the bottom of the screen.

| Message | What it means |
| --- | --- |
| Paired with core 30:ED:A0:5C:41:0B | You picked this core. Quartermaster keeps it. |
| No core has answered yet. | You pressed **OK** while no core is listed. Check the core and wait. |
| That core stopped answering. Pick one again. | The core you were on left the list as you pressed **OK**. Pick again. |
| The next start lists the cores to pick from. | You pressed **P**. The saved core is forgotten. |
| Stop the node to pick another core. | You pressed **P** while the node runs. Stop it first. |
| Stop the wardrive first: node mode scans 6 GHz only. | A wardrive runs. Stop it, then start node mode. |
| Stop Recon first: node mode scans 6 GHz only. | Recon runs. Stop it, then start node mode. |
| Stop the Biscuit node first: one node mode at a time. | Biscuit node mode runs. Stop it under **Node > Biscuit node**. |
| JCMK node mode is on. Stop it under Node. | You started a wardrive or Recon. Stop node mode first. On a Pi this says "JCMK node mode is on. Stop it under Node > JCMK node first." |

## On a DIY Raspberry Pi

Node mode works the same way on a Pi with a 6 GHz USB adapter. Choose **Node**, the last item of the menu, then **JCMK node**. It has its own layout on both HATs.

| What you want | CardputerZero | DIY Pi |
| --- | --- | --- |
| Open the Node menu | **N** on the menu, or the **Node** tile and **OK** | **Node**, the last item, and **OK** |
| Open JCMK node | **F** / **X** to **JCMK node**, then **OK** | Joystick to **JCMK node**, then **OK** |
| Start node mode | **OK** | **OK** (press the joystick or **K1**) |
| Move through the cores | **F** and **X** (or the arrow keys) | Joystick up and down |
| Pick your core | **OK** | **OK** |
| Stop while the cores are listed | **S** | hold **K3** > **Stop node** |
| Stop once a core is picked | **OK** | **OK** |
| Go back, node keeps running | **Esc** | **K2** |
| Pick another core next time (node off) | **P** | hold **K3** > **New core** |
| See the CardputerZero layout, with **Updates** and each core's signal | Always shown | hold **K3** > **Pan details**, then move the joystick. **K2** ends it. |

The square screens show one column. While the cores are listed, they show their addresses. While the node scans, they show the state, the core, **6 GHz heard**, **Sent**, **Waiting** and the 6 GHz channel. The 1.44inch screen has room for seven short lines, so a line that does not fit whole is left out. **New core** is in the **K3** list only while the node is off and a core is saved.

**Set the Pi's Wi-Fi country.** A ready SD card image does not set one. Until you set it, Wi-Fi keeps to the channels that are allowed everywhere, which leaves out 6 GHz, and node mode says "No 6 GHz channels on the USB adapter." Set it in Raspberry Pi Imager when you write the card (choose your capital city on its **Localisation** page), or log in to the Pi and run this, with your own two-letter country code in place of `US`:

```sh
sudo raspi-config nonint do_wifi_country US
```

**Radio helper messages on a Pi.** For "Restart the Pi once so the new permission applies.", log in and type `sudo reboot`. For "Radio helper not found. Reinstall the Pi package from GitHub.", log in and switch the helper on with `sudo systemctl enable --now quartermaster-radio.socket`. If the message stays, reinstall the Pi package as [[DIY Raspberry Pi|DIY-Raspberry-Pi]] shows.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/128/node-menu.png" width="256" alt="The Node menu on the 1.44inch HAT: My nodes, Flash a node, Biscuit node and JCMK node"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/240/node-menu.png" width="240" alt="The Node menu on the 1.3inch HAT: My nodes, Flash a node, Biscuit node and JCMK node"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/128/jcmk.png" width="256" alt="JCMK Node on the 1.44inch HAT before the node is started: what to do, with the JCMK logo"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/240/jcmk.png" width="240" alt="JCMK Node on the 1.3inch HAT before the node is started: what to do"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/128/jcmk-pairing.png" width="256" alt="JCMK Node on the 1.44inch HAT listing two cores to pick from"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/240/jcmk-pairing.png" width="240" alt="JCMK Node on the 1.3inch HAT listing two cores to pick from"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/128/jcmk-node.png" width="256" alt="JCMK Node on the 1.44inch HAT while it scans: 96 networks heard on 6 GHz, 88 sent and 4 waiting"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/240/jcmk-node.png" width="240" alt="JCMK Node on the 1.3inch HAT while it scans: 96 networks heard on 6 GHz, 88 sent and 4 waiting"> |

The 1.44inch HAT is drawn at twice its size.

## The 6 GHz adapters that work

| Chip | Example adapters |
| --- | --- |
| MediaTek MT7921AU | ALFA AWUS036AXM, ALFA AWUS036AXML, Netgear A8000, COMFAST CF-952AX, Panda PAU0F, HackerGadgets AC1200 USB-C WiFi Card |
| MediaTek MT7925U | Netgear A9000 |

The chip matters, not the brand. Different versions sold under the same name can use different chips. A tri-band adapter takes about 600 mA, and up to 900 mA when it starts. Large adapters with several antennas may need a powered USB hub. More in [[6 GHz node mode|6-GHz-node-mode]].

## Troubleshooting

| Problem | What to try |
| --- | --- |
| **Pick a core** lists no core | 1. Turn the Dual Band Wardriver on and set it to **Core** mode. 2. Turn **ESP-NOW encryption off** on it. 3. Keep it near Quartermaster. 4. Wait a few seconds. Press **S** (hold **K3** > **Stop node** on a Pi) to stop looking. |
| Two or more cores are listed | Compare the addresses with the one on your core's **Nodes** screen, and pick that one. On the CardputerZero, the list also shows how strong each core is heard. |
| The screen stays on **Waiting** | The core does not answer. Turn it on, set it to Core mode with ESP-NOW encryption off, and keep it near. If you picked the wrong core, stop the node, press **P** (hold **K3** > **New core** on a Pi) and start again. |
| The screen says **Encryption on** | Turn ESP-NOW encryption off on the core. Nothing is sent while it is on. |
| The screen says **Not confirmed** | Turn ESP-NOW encryption off on the core, or update the Dual Band Wardriver to v2.4.1 or newer. |
| The core does not show **6G EXT** | Check that Quartermaster's screen says **Scanning**, and that you picked the right core. |
| The screen went back to **Waiting** | The core stopped answering. Check that it is on and near. The node scans again when it answers. |
| The Node menu says **Stopped** | Open **Node > JCMK node** and read the red message. See [When node mode cannot run](#when-node-mode-cannot-run). |
| "No 6 GHz channels on the USB adapter" on a Pi | Set the Pi's own Wi-Fi country. See [On a DIY Raspberry Pi](#on-a-diy-raspberry-pi). |
| A wardrive or Recon will not start | Node mode is on. Open **Node > JCMK node** and press **OK** to stop it (**S** while it lists cores). |
| There is no **Node** tile, or no **JCMK node** in it | You have a version older than 1.4.10. Check **Settings > About**, and update to 1.5.3. |

If you report a problem, attach `~/quartermaster/errors.log` and say which Dual Band Wardriver firmware and which adapter you use. [Quartermaster issues](https://github.com/valleytechsolutions/Quartermaster/issues)

## FAQ

**What is a core?**

A Dual Band Wardriver in **Core** mode. It runs the wardrive and logs everything with its own GPS. Its own nodes scan 2.4 and 5 GHz.

**Does Quartermaster need its own GPS for this?**

No. The core logs everything with its own GPS. Quartermaster only adds the 6 GHz networks.

**Does Quartermaster save a log of its own?**

No. A wardrive cannot run on Quartermaster while node mode runs. The core keeps the log.

**Does Quartermaster take channels away from the core's own nodes?**

No. The core gives it no channels. The core's own nodes keep their share of the 2.4 and 5 GHz channels.

**Where do I find my core's address?**

A core shows its own address on its **Nodes** screen.

**Do I have to pick the core every time?**

No. You pick it once, and every later start joins the same core. To pick another one, press **P** while the node is off (hold **K3** > **New core** on a Pi).

**Why must ESP-NOW encryption be off?**

The core's 6 GHz nodes only work with encryption off, as with justcallmekoko's Pager node. While it is on, the screen says **Encryption on** and nothing is sent.

**What does "Not confirmed" mean?**

The core confirms none of the networks it gets. That happens with ESP-NOW encryption on, or with firmware older than v2.4.1. Quartermaster keeps sending every network, without waiting.

**Can I use the built-in Wi-Fi?**

No. The built-in Wi-Fi of the CardputerZero and of every supported Pi has no 6 GHz. You need a USB adapter with an MT7921AU or MT7925U chip.

**Does Quartermaster send anything on 6 GHz?**

No. On 6 GHz it only listens. It sends only its own messages to the core, on 2.4 GHz channel 6, while node mode runs.

**Can I wardrive or use Recon on Quartermaster at the same time?**

No. A wardrive and Recon wait while node mode runs. Stop node mode first.

**Can I run JCMK node and Biscuit node at the same time?**

No. Only one node mode runs at a time.

**Can a Dual Band Wardriver scan for Quartermaster instead?**

Yes, the other way round. Quartermaster's hub takes Dual Band Wardriver nodes (in node mode, with encryption off) as wireless nodes. See [[Radios and nodes|Radios-and-nodes]].

**Does it work on a DIY Raspberry Pi?**

Yes, the same way, with a 6 GHz USB adapter. Set the Pi's own Wi-Fi country first.

## Credits

- [justcallmekoko](https://github.com/justcallmekoko) made the [ESP32 Dual Band Wardriver](https://github.com/justcallmekoko/ESP32DualBandWardriver) and its Pager node, in his [Hak5 Pager payloads](https://github.com/justcallmekoko/wifipineapplepager-payloads). JCMK node mode works like that Pager node. It showed what an external 6 GHz node says to a Dual Band Wardriver core.
- The JCMK logo on the Node tile belongs to justcallmekoko.
- Quartermaster's hub also takes Dual Band Wardriver nodes as wireless nodes. The hub's side of their protocol is written from the Dual Band Wardriver's MIT-licensed sources.
- Drive Alerts and Recon also use details from justcallmekoko's [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder): Pwnagotchi and DULT details, the maker ID check of its Flock Sniff for the batteries of Flock cameras, and the Remote ID element that Parrot drones send.
- Quartermaster's README also thanks [justcallmekoko](https://github.com/justcallmekoko).

Quartermaster is made by Valleytech Solutions. If something does not work in Quartermaster's JCMK node mode, please report it on the [Quartermaster issues page](https://github.com/valleytechsolutions/Quartermaster/issues). See also [[6 GHz node mode|6-GHz-node-mode]] and [[Biscuit node|Biscuit-node]].
