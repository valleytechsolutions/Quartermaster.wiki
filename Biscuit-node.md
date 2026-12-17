Biscuit node mode makes Quartermaster a **6 GHz node** for a **Biscuit**, **Biscuit Pro** or **Biscuit Ultra** from [BiscuitShop](https://biscuitshop.us). The Biscuit runs the wardrive and logs everything with its own GPS. Quartermaster adds the 6 GHz band, which most Biscuits cannot hear.

Quartermaster joins the Biscuit as a **Hak5 Pager node**. To the Biscuit, it looks and talks like the Biscuit Pager node for the Hak5 Pager by GSHD and [CodeHedge](https://github.com/CodeHedge), so the Biscuit treats every Quartermaster the same way.

This page is for Quartermaster 1.5.8, on the CardputerZero and on a DIY Raspberry Pi. For an overview of both node modes, see [[6 GHz node mode|6-GHz-node-mode]].

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/biscuit.png" width="320" alt="The Biscuit Node screen before the node is started: what to do, and what the node reports as">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/biscuit-node.png" width="320" alt="The Biscuit Node screen while it scans 6 GHz for a Biscuit Pro: 148 networks heard and 131 sent">
</p>

## What Biscuit node mode does

- It reports to the Biscuit as a Pager node, with the words `Pager:v1.1.0`, and sends only what the Pager node sends.
- It says `Pager:v1.1.0` again when the Biscuit adds it, gives it a job or answers it again, and every 30 seconds. So the Biscuit always shows it as a Pager.
- The Biscuit finds it and pairs with it from a node search, as it does with the Pager. Pairing is done on the Biscuit, not on Quartermaster.
- It scans **6 GHz only**. Once a second it goes back to 2.4 GHz channel 6 for a moment to talk to the Biscuit. A network it hears there is never sent.
- For each 6 GHz network it hears, it sends the network's address, name, security, channel and signal. The Biscuit logs it with its own GPS.
- The Hak5 Pager version of Quartermaster has the same mode, on its **Biscuit** tile.

## What you need

- A **6 GHz USB Wi-Fi adapter**: a Wi-Fi 6E adapter with an **MT7921AU** or **MT7925U** chip, such as the ALFA AWUS036AXM. The built-in Wi-Fi has no 6 GHz. See [The 6 GHz adapters that work](#the-6-ghz-adapters-that-work).
- A Wi-Fi country that allows 6 GHz. In most countries it does. On a DIY Pi, set the Pi's own Wi-Fi country (see [On a DIY Raspberry Pi](#on-a-diy-raspberry-pi)).
- A Biscuit, Biscuit Pro or Biscuit Ultra with firmware **v1.7.0 or newer**, the release that added Pager nodes.
- The Biscuit set to **Extended** node mode. Secure node mode does not take Pager nodes.
- Deep scan's radio helper. It comes with Quartermaster. Node mode uses it even when Deep scan is off. On the CardputerZero, restart once after the first install of Quartermaster so that Quartermaster may use it.
- No wardrive and no Recon running on Quartermaster, and JCMK node mode off.

Quartermaster's own GPS is not used. The Biscuit logs with its own GPS.

## Step 1: Get ready

1. Plug the 6 GHz adapter into Quartermaster. On a Pi Zero, use an OTG hub if the Pi has other USB devices too.
2. Open **Hardware** (press **H** on the CardputerZero menu, or choose **Hardware** on a Pi). Check that the adapter's line shows **6 GHz**.
3. Make sure the adapter is not connected to a Wi-Fi network.
4. Turn on the Biscuit. Set it to **Extended** node mode.

## Step 2: Start node mode on Quartermaster

**On the CardputerZero:**

1. On the menu, press **N**. Or move to **Node**, the last tile, and press **OK**.
2. Move to **Biscuit node** with **F** and **X**, and press **OK**. The **Biscuit Node** screen opens.
3. Press **OK** again to start. The screen says **Starting** for a moment, then **Waiting**.

**On a DIY Pi:**

1. On the menu, move the joystick down to **Node**, the last item, and press the joystick or **K1** (**OK**).
2. Move to **Biscuit node** and press **OK**.
3. Press **OK** again to start. The screen says **Waiting**.

## Step 3: Add Quartermaster on the Biscuit

As with the Pager node, pairing is done on the Biscuit.

1. In the Biscuit manager app, search for nodes.
2. Quartermaster shows up as a **Pager** node. Add it.
3. On Quartermaster, the screen says **Joined** and names the Biscuit, such as **Biscuit Pro 4C1E**.

## Step 4: Wardrive with the Biscuit

1. Start a wardrive on the Biscuit.
2. Quartermaster's screen says **Scanning**. It counts:
   - **6 GHz heard**: networks the adapter heard on 6 GHz.
   - **Sent**: networks sent to the Biscuit.
   - **Updates**: every send, counting a network again each time it is sent. A network that keeps being heard is sent again, at most every 5 seconds.
   - **Waiting**: networks waiting for the next moment on channel 6.
3. On the CardputerZero, the right side of the screen also shows the Biscuit's name, the adapter in use (such as **Adapter wlan1**), the 6 GHz channel it is listening on, what the node reports as, and how long node mode has been on.

## Leave it running, or stop it

- **To leave the screen,** press **Esc** (**K2** on a Pi). Node mode keeps running, and the menu shows its state under the **Node** tile.
- **To stop node mode,** open **Node > Biscuit node** again and press **OK**. The screen says **Stopping**, and the adapter goes back to normal.
- **Closing Quartermaster** also stops node mode and puts the adapter back. Start it again the next time you open Quartermaster.

While node mode runs, a wardrive and Recon wait: node mode scans 6 GHz and nothing else. Stop it first. Only one node mode runs at a time, so stop [[JCMK node|JCMK-node]] mode before you start this one.

## Every screen state and what to do

While node mode runs, the big colored word on the Biscuit Node screen is the state: at the top right on the CardputerZero, and at the top on a Pi. The Node menu shows the same word beside **Biscuit node**, and the menu shows it under the **Node** tile.

| The screen says | What it means | What to do |
| --- | --- | --- |
| **Off** (in the Node menu) | Node mode is not running. The screen shows the heading **Biscuit Node** and what to do. | Press **OK** to start. |
| **Starting** | "Putting the 6 GHz adapter in node mode." | Wait a moment. |
| **Waiting** | "Search for nodes in the Biscuit manager app and add this one. It shows as a Pager." | Search for nodes in the Biscuit manager app and add this one. The Biscuit must be on, in Extended node mode. |
| **Joined** | "Start a wardrive on the Biscuit to scan 6 GHz for it." | Start a wardrive on the Biscuit. |
| **Scanning** | "Scanning 6 GHz for the Biscuit." | All is fine. The counts go up as networks are heard and sent. |
| **Secure mode** | "Set the Biscuit to Extended node mode." | Set the Biscuit to Extended node mode. |
| **Old firmware** | "This Biscuit takes no 6 GHz nodes. Update it to v1.7.0 or newer." | Update the Biscuit's firmware to v1.7.0 or newer. |
| **Stopping** | "Putting the adapter back." | Wait a moment. |
| **Stopped** (in the Node menu) | Node mode could not start, or it stopped by itself. The Biscuit Node screen shows the reason in red. | Read the reason and see the next table. Then press **OK** to start again. |

If the Biscuit stops answering, for example because it was switched off, the screen goes back to **Waiting** after a short while, and the node looks for it again.

## When node mode cannot run

When node mode cannot start, or stops by itself, the Node menu says **Stopped**. The Biscuit Node screen then shows one of these messages in red.

| Message | What to do |
| --- | --- |
| Plug in a 6 GHz USB adapter, such as an ALFA AWUS036AXM. | No USB adapter is plugged in. Plug in a 6 GHz adapter. |
| No 6 GHz channels on the USB adapter. It needs a Wi-Fi 6E chip (MT7921AU or MT7925U) and a country that allows 6 GHz. | The adapter has no Wi-Fi 6E chip, or the Wi-Fi country allows no 6 GHz. On a DIY Pi, set the Pi's own Wi-Fi country (see below). |
| Node mode needs a 6 GHz adapter with an MT7921AU or MT7925U chip. | The adapter has 6 GHz, but node mode works only with these two chips, such as the ALFA AWUS036AXM. |
| The 6 GHz adapter has no monitor mode. | The adapter's driver has no monitor mode (the way of listening that node mode uses), so it cannot hear or send node messages. |
| Node mode talks on 2.4 GHz channel 6, and the 6 GHz adapter does not have it. | The Wi-Fi country leaves out channel 6. |
| The 6 GHz adapter is in use for a network. Disconnect it first. | Disconnect the adapter from the network first. Before 1.4.17, node mode said this for every 6 GHz adapter it could not use. On an older version, also check that the adapter has an MT7921AU or MT7925U chip. |
| The 6 GHz adapter went away. Plug it back in and press OK to start again. | The adapter was pulled out or lost power while node mode ran. Node mode stopped at once. Plug the adapter back in and press **OK**. |
| The radio helper is still the last version. Try again in a minute. | You updated Quartermaster a moment ago and chose the longer name. The helper of the older version is still running, and it closes by itself. Wait a minute and press **OK** again. |
| Radio helper not installed. Update Quartermaster in the AppStore. | The helper is missing. Install or update Quartermaster. On a Pi this message is "Radio helper not found. Reinstall the Pi package from GitHub." (see below). |
| Restart the Cardputer once so the new permission applies. | Restart the CardputerZero once. On a Pi it says "Restart the Pi once so the new permission applies.": restart the Pi. |
| Radio helper failed: ... | Restart the CardputerZero or the Pi. If it stays, report it with `errors.log`. |
| Node mode hit a problem. See errors.log. | Report it with `~/quartermaster/errors.log`. |
| The radio helper stopped. | Press **OK** to start node mode again. |

## Other messages

These show for a few seconds at the bottom of the screen.

| Message | What it means |
| --- | --- |
| Stop the wardrive first: node mode scans 6 GHz only. | A wardrive runs. Stop it, then start node mode. |
| Stop Recon first: node mode scans 6 GHz only. | Recon runs. Stop it, then start node mode. |
| Stop the JCMK node first: one node mode at a time. | JCMK node mode runs. Stop it under **Node > JCMK node**. |
| Biscuit node mode is on. Stop it under Node. | You started a wardrive or Recon. Stop node mode first. On a Pi this says "Biscuit node mode is on. Stop it under Node > Biscuit node first." |
| Stop the node to change its name. | You pressed **N** while the node runs. Stop it first. |
| Reports as Pager:v1.1.0 QUARTERMASTER | You pressed **N** and the name changed. See the next section. **N** again shows "Reports as Pager:v1.1.0". |

## The name on the Biscuit

Quartermaster tells the Biscuit that it is a Pager node, with the words `Pager:v1.1.0`. That is the name the Biscuit knows, and the one that has been tested with a Biscuit.

You can add QUARTERMASTER after it. The node then reports as `Pager:v1.1.0 QUARTERMASTER`.

**On the CardputerZero:**

1. Open **Node > Biscuit node**. The node must be off.
2. Press **N**. A message shows what the node reports as now: "Reports as Pager:v1.1.0 QUARTERMASTER". The line at the bottom of the screen shows it too.
3. Press **N** again to take QUARTERMASTER off. The node then reports as `Pager:v1.1.0` again.

**On a DIY Pi:**

1. Open **Node > Biscuit node**. The node must be off.
2. Hold **K3** and choose **Name**. Do the same again to take QUARTERMASTER off.

Good to know:

- Your choice is kept. Before version 1.4.10 this was also a setting, **Settings > Name on the Biscuit**.
- The name cannot be changed while the node runs. Stop the node first. While it runs, the screen shows the name that is really being sent.
- The Biscuit decides how it lists a node, and its firmware is not open source. So **Pager** stays the name a new install uses. If your Biscuit does not find Quartermaster with the longer name, or does not list it as a Pager, go back to **Pager**.
- Quartermaster scans and sends in the same way with either name.

## On a DIY Raspberry Pi

Node mode works the same way on a Pi with a 6 GHz USB adapter. Choose **Node**, the last item of the menu, then **Biscuit node**. It has its own layout on both HATs.

| What you want | CardputerZero | DIY Pi |
| --- | --- | --- |
| Open the Node menu | **N** on the menu, or the **Node** tile and **OK** | **Node**, the last item, and **OK** |
| Open Biscuit node | **F** / **X** to **Biscuit node**, then **OK** | Joystick to **Biscuit node**, then **OK** |
| Start or stop node mode | **OK** | **OK** (press the joystick or **K1**) |
| Go back, node keeps running | **Esc** | **K2** |
| Add or take off QUARTERMASTER (node off) | **N** | hold **K3** > **Name** |
| See the CardputerZero layout, with **Updates** | Always shown | hold **K3** > **Pan details**, then move the joystick. **K2** ends it. |

The square screens show one column. While the node waits for the Biscuit, the screen says what to do next. Once it has joined, it names the Biscuit, and while it scans it shows **6 GHz heard**, **Sent**, **Waiting** and the 6 GHz channel. The 1.44inch screen has room for seven short lines, so a line that does not fit whole is left out. The 1.3inch screen also says what the node reports as.

**Set the Pi's Wi-Fi country.** A ready SD card image does not set one. Until you set it, Wi-Fi keeps to the channels that are allowed everywhere, which leaves out 6 GHz, and node mode says "No 6 GHz channels on the USB adapter." Set it in Raspberry Pi Imager when you write the card (choose your capital city on its **Localisation** page), or log in to the Pi and run this, with your own two-letter country code in place of `US`:

```sh
sudo raspi-config nonint do_wifi_country US
```

**Radio helper messages on a Pi.** For "Restart the Pi once so the new permission applies.", log in and type `sudo reboot`. For "Radio helper not found. Reinstall the Pi package from GitHub.", log in and switch the helper on with `sudo systemctl enable --now quartermaster-radio.socket`. If the message stays, reinstall the Pi package as [[DIY Raspberry Pi|DIY-Raspberry-Pi]] shows.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/128/node-menu.png" width="256" alt="The Node menu on the 1.44inch HAT: My nodes, Flash a node, Biscuit node and JCMK node"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/240/node-menu.png" width="240" alt="The Node menu on the 1.3inch HAT: My nodes, Flash a node, Biscuit node and JCMK node"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/128/biscuit.png" width="256" alt="Biscuit Node on the 1.44inch HAT before the node is started: what to do, with the Biscuit Shop logo"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/240/biscuit.png" width="240" alt="Biscuit Node on the 1.3inch HAT before the node is started: what to do, and what the node reports as"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/128/biscuit-node.png" width="256" alt="Biscuit Node on the 1.44inch HAT while it scans: 148 networks heard on 6 GHz, 131 sent and 17 waiting"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/240/biscuit-node.png" width="240" alt="Biscuit Node on the 1.3inch HAT while it scans: 148 networks heard on 6 GHz, 131 sent and 17 waiting"> |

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
| The Biscuit manager app does not find Quartermaster | 1. Check that the Biscuit Node screen says **Waiting**. If it says **Off** or **Stopped**, press **OK** to start. 2. Check that the Biscuit is on, in **Extended** node mode, with firmware v1.7.0 or newer. 3. If you added Quartermaster before version 1.4.8, remove the old node in the Biscuit manager app and add it again from Nearby. From 1.4.8 the node sends from a new address that starts like a Pager's. 4. If the node reports as `Pager:v1.1.0 QUARTERMASTER`, go back to **Pager**. |
| The Biscuit lists Quartermaster, but not as a Pager | Go back to the name **Pager** (**N** on the CardputerZero, hold **K3** > **Name** on a Pi, with the node off). |
| The screen says **Secure mode** | Set the Biscuit to Extended node mode. |
| The screen says **Old firmware** | Update the Biscuit to v1.7.0 or newer. |
| The screen says **Joined** but nothing is scanned | Start a wardrive on the Biscuit. The screen then says **Scanning**. |
| The screen went back to **Waiting** | The Biscuit stopped answering. Check that it is on. The node looks for it again by itself. |
| The Node menu says **Stopped** | Open **Node > Biscuit node** and read the red message. See [When node mode cannot run](#when-node-mode-cannot-run). |
| "No 6 GHz channels on the USB adapter" on a Pi | Set the Pi's own Wi-Fi country. See [On a DIY Raspberry Pi](#on-a-diy-raspberry-pi). |
| A wardrive or Recon will not start | Node mode is on. Open **Node > Biscuit node** and press **OK** to stop it. |
| There is no **Node** tile, or no **Biscuit node** in it | You have a version older than 1.4.10. Check **Settings > About**. In versions from 1.4.0, the last tile is **Biscuit Node** (key **B**). From 1.2.12, the mode is under **Settings > Biscuit node**. Update to 1.5.3. |

If you report a problem, attach `~/quartermaster/errors.log` and say which Biscuit, which firmware and which adapter you use. [Quartermaster issues](https://github.com/valleytechsolutions/Quartermaster/issues)

## FAQ

**Does Quartermaster need its own GPS for this?**

No. The Biscuit runs the wardrive and logs everything with its own GPS. Quartermaster only adds the 6 GHz networks.

**Does Quartermaster save a log of its own?**

No. A wardrive cannot run on Quartermaster while node mode runs. The Biscuit keeps the log.

**Can I use the built-in Wi-Fi?**

No. The built-in Wi-Fi of the CardputerZero and of every supported Pi has no 6 GHz. You need a USB adapter with an MT7921AU or MT7925U chip.

**Which Biscuits work?**

The Biscuit, Biscuit Pro and Biscuit Ultra, with firmware v1.7.0 or newer, in Extended node mode.

**Why does the Biscuit list Quartermaster as a Pager?**

Quartermaster tells the Biscuit it is a Pager node, `Pager:v1.1.0`. That is the name the Biscuit knows and the one that has been tested. It repeats it every 30 seconds, so the Biscuit always shows it as a Pager.

**Can it show QUARTERMASTER on the Biscuit?**

It can report as `Pager:v1.1.0 QUARTERMASTER`. Press **N** on the Biscuit Node screen while the node is off (hold **K3** > **Name** on a Pi). The Biscuit decides how it lists a node, so go back to **Pager** if it does not find Quartermaster or does not list it as a Pager.

**Does Quartermaster send anything on 6 GHz?**

No. On 6 GHz it only listens. It sends only its own messages to the Biscuit, on 2.4 GHz channel 6, while node mode runs.

**Are the 2.4 GHz networks it hears on channel 6 sent too?**

No. A network it hears on channel 6 is never sent. Only 6 GHz networks are sent.

**Can I wardrive or use Recon on Quartermaster at the same time?**

No. A wardrive and Recon wait while node mode runs. Stop node mode first.

**Can I run Biscuit node and JCMK node at the same time?**

No. Only one node mode runs at a time.

**Does node mode keep running when I leave the screen?**

Yes. Press **Esc** (**K2** on a Pi) and it keeps running. The menu shows its state under the **Node** tile. Closing Quartermaster stops it.

**Where did Settings > Biscuit node go?**

In version 1.4.10 it moved to the **Node** menu: press **N** on the menu and choose **Biscuit node**.

**My Biscuit stopped seeing Quartermaster after an update.**

If you added Quartermaster before version 1.4.8, remove the old node in the Biscuit manager app and add it again from Nearby. In 1.4.8 the node started to send from an address that starts like a Pager's.

**Does it work on a DIY Raspberry Pi?**

Yes, the same way, with a 6 GHz USB adapter. Set the Pi's own Wi-Fi country first.

## Credits

- Biscuit node mode works like the Biscuit Pager node for the Hak5 Pager by GSHD and [CodeHedge](https://github.com/CodeHedge): the [Pineapple Pager node for Biscuit](https://github.com/hak5/wifipineapplepager-payloads/pull/396). It showed what a Pager node says to a Biscuit, which is what Quartermaster says too.
- The Biscuit, Biscuit Pro and Biscuit Ultra come from [BiscuitShop](https://biscuitshop.us). The Biscuit Shop logo on the Node tile belongs to BiscuitShop.
- Quartermaster's README also thanks [CodeHedge](https://github.com/CodeHedge) and [justcallmekoko](https://github.com/justcallmekoko).

Quartermaster is made by Valleytech Solutions. If something does not work in Quartermaster's Biscuit node mode, please report it on the [Quartermaster issues page](https://github.com/valleytechsolutions/Quartermaster/issues). See also [[6 GHz node mode|6-GHz-node-mode]] and [[JCMK node|JCMK-node]].
