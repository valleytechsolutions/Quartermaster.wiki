This page walks you through your first wardrive with Quartermaster 1.5.7: the menu, the GPS, starting a drive and stopping it. It is written for the CardputerZero first. Where a DIY Raspberry Pi works differently, look for the parts marked **On a DIY Pi**.

You need no extra Wi-Fi adapter to start. The built-in Wi-Fi, the built-in Bluetooth and a GPS are a full wardriver. Quartermaster only listens. It never joins a network and never pairs with a Bluetooth device.

> **Which version do you have?** The **About** screen shows it. About is the last line of **Settings**. The AppStore can give you an older version than 1.4.17. Then some things on this page, such as the **Stats** tile, the **Node** tile, the themes and **Stop, don't save**, may not be there yet. In versions before 1.4.17, **Keys** is a tile on the menu, with the key **K**. See [[CardputerZero installation|CardputerZero-installation]] or [[DIY Raspberry Pi|DIY-Raspberry-Pi]] to update.

## Open Quartermaster

1. Open **Quartermaster** from the launcher.
2. A short animation of a ship plays while Quartermaster loads. Press any key while the ship sails to skip it. You can turn it off with **Settings > Boot animation**.
3. The menu opens. It has eight tiles. Press the letter on a tile to jump straight to it.

![The CardputerZero menu: eight tiles from Wardrive to Node](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/home.png)

| Key | Tile | What it is for |
| --- | --- | --- |
| **W** | **Wardrive** | Start a wardrive, or go back to the one that is running. |
| **R** | **Recon** | Look for cameras, trackers and other surveillance gear. See [Settings and alerts](/valleytechsolutions/Quartermaster/wiki/Settings-and-alerts). |
| **L** | **Logs** | Your saved wardrives. See [Logs and uploads](/valleytechsolutions/Quartermaster/wiki/Logs-and-uploads). |
| **A** | **Radio** | Aircraft, public LoRa messaging, SDR Listen, receiver checks and Spectrum. Upload status and controls remain under **Logs**. |
| **H** | **Hardware** | Everything that is plugged in, and any problem with it. |
| **S** | **Settings** | Every setting. See [Settings and alerts](/valleytechsolutions/Quartermaster/wiki/Settings-and-alerts). |
| **T** | **Stats** | Your own numbers and ranks on WiGLE, WDGWars and Wardrift. See [Your stats](#your-stats) below and [Stats](/valleytechsolutions/Quartermaster/wiki/Stats). |
| **N** | **Node** | Your own ESP32 nodes, the node flasher, and the two modes where Quartermaster is the 6 GHz node of a Biscuit or of a Dual Band Wardriver. See [Radios and nodes](/valleytechsolutions/Quartermaster/wiki/Radios-and-nodes) and [6 GHz node mode](/valleytechsolutions/Quartermaster/wiki/6-GHz-node-mode). |

The line under each tile tells you how things stand. For example, **Wardrive** says how many radios will scan, **Hardware** says **GPS fix**, **GPS searching** or **No GPS**, and **Stats** says how many of the 3 sites are linked, such as **2 of 3 linked**.

**About** is not a tile. It is the last line of **Settings**, with the version, the credits and **T** for tips. To get there fast, press **S** and move up once. The list goes round to its last line. In older versions, About was a tile on the menu.

**Keys** is not a tile either. It is the line above About in **Settings**, with your upload keys. The line shows how many of the 3 sites have a key, such as **2 of 3 set**. To get there fast, press **S** and move up twice. **K** still opens Keys from the summary of a wardrive and from **Uploads**, but on the menu it does nothing. Before 1.4.17, Keys was a tile on the menu, with the key **K**.

If you have not added any upload keys yet, a note says "Add your upload keys under Settings > Keys". You can add them later. See [[Logs and uploads|Logs-and-uploads]].

**On a DIY Pi:** the menu is a list of the same eight items: **Wardrive**, **Recon**, **Logs**, **Uploads**, **Hardware**, **Settings**, **Stats** and **Node**. Move through it with the joystick, and press the joystick or **K1** to open an item. The line under the list tells you about the item you are on. Any button skips the boot animation. If you have not added keys yet, the same note shows as on the CardputerZero: "Add your upload keys under Settings > Keys". **Keys** is the setting before **About**: open **Settings**, move the joystick up twice and press **OK**. A ready SD card image opens Quartermaster by itself each time the Pi starts.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/128/menu.png" width="256" alt="The DIY menu on the 1.44inch HAT, with Wardrive chosen"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/240/menu.png" width="240" alt="The DIY menu on the 1.3inch HAT, with Wardrive chosen"> |

## Check your hardware first

1. Plug in your GPS, and any Wi-Fi adapters you have.
2. On the menu, press **H** to open **Hardware**.
3. Scroll with **F** and **X**. You should see:
   - each Wi-Fi adapter, with the bands it covers (2.4, 5 or 6 GHz),
   - your GPS, which turns green once it has a fix,
   - Bluetooth,
   - your nodes, the RTL-SDR stick and the Cap LoRa-1262, if you have them.
4. A line in amber needs your attention. See [[Troubleshooting]].
5. Press **Esc** to go back to the menu.

![The Hardware screen: two USB adapters, the built-in Wi-Fi, a USB GPS with a fix, and Bluetooth](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/hardware.png)

**On a DIY Pi:** **Hardware** shows one device at a time. Its place in the list is in the top right corner, such as "4 / 5". Move the joystick up and down to go through the devices. Press **K2** to go back.

## The GPS

Quartermaster works with:

- any USB GPS that sends standard NMEA data, for example u-blox or Quectel LC29H,
- the GPS on the Cap LoRa-1262,
- a Grove GPS unit,
- gpsd, a Linux program that shares a GPS between apps.

With **Settings > GPS source** on **Auto** (the default), Quartermaster finds the GPS by itself. You can plug a GPS in at any time, even during a wardrive.

The top right of every screen shows the GPS:

| You see | It means |
| --- | --- |
| **GPS** and a number, in green | It has a fix, with that many satellites. |
| **GPS --**, in amber | A GPS is there but has no fix yet. |
| **NO GPS**, in amber | No GPS was found. |

A first fix can take a few minutes. Give the GPS a clear view of the sky.

**On a DIY Pi:** use a USB GPS or gpsd. There is no Cap or Grove GPS on a Pi. On a Zero, plug the GPS into the port marked **USB**. The port marked **PWR IN** is only for power. The small screen has no GPS mark at the top. To check the GPS, move to **Hardware** on the menu: the line under the list says **GPS fix**, **GPS searching** or **No GPS**.

## Set your country

If you use nodes or the Cap LoRa-1262, set **Settings > Country** to where you are. It decides which Wi-Fi channels the nodes may use, and which LoRa band the cap listens on. Until you choose, Quartermaster uses United States. It asks you the first time you open **Node > My nodes**, or start a wardrive with the cap fitted.

This setting never changes the country of the Cardputer's own Wi-Fi adapters.

**On a DIY Pi:** **Settings > Country** sets the Wi-Fi channels for nodes and for Deep scan. There is no LoRa band. The Pi's own Wi-Fi country is a separate setting of the Pi. See [[DIY Raspberry Pi|DIY-Raspberry-Pi]].

## Start a wardrive

1. On the menu, press **W** or **Space**.
2. If the GPS has no fix yet, the screen says **Waiting for GPS fix**. The top bar shows **GPS WAIT** instead of the timer.
3. Wait for the fix. At the first fix, the timer starts at 00:00:00, the counters start from zero and the log opens.
4. Drive (or walk).

![A wardrive waiting for its first GPS fix](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/wardrive-waiting.png)

### Nothing is logged until the first fix

While the wardrive waits for a fix:

- The radios start so they are ready, but nothing is counted or logged, and no log file is made. Aircraft and mesh logs wait too.
- The screen names the GPS it is using and how many satellites it sees. With no GPS found, it tells you what to plug in.
- Drive Alerts already work, because they are there to warn you.

A "good" fix means as good as **Settings > GPS accuracy needed** asks. The default is **Any fix**. A position also has to be fresh (under 5 seconds old), and the clock has to be set, so that WiGLE accepts every row.

If the fix is lost later, logging pauses and the screen says "GPS fix lost. Logging pauses until it is back." The timer keeps running.

### The wardrive screen

![A wardrive with 412 Wi-Fi networks, 187 Bluetooth devices and 1,677 rows logged](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/wardrive.png)

At the top are three counters:

- **WI-FI**: Wi-Fi networks heard.
- **BLUETOOTH**: Bluetooth devices heard.
- **LOGGED**: rows written to the log.

Under them:

- **2.4 GHz**, **5 GHz** and **6 GHz**, each with a number: networks per band.
- **!3** (for example): alerts on this drive. It is red when one of them is urgent.
- **Q 9m** (for example): alerts are quiet for 9 more minutes.
- **DEEP**: Deep scan is listening. **DEEPx3** means three adapters listen. **F2** means it heard Flock frames twice. This counts sightings, not cameras.
- On the right: how many radios and nodes scan, and the number of aircraft and mesh nodes when you have them.

One line in amber or red shows when something needs your attention, such as "GPS fix lost. Logging pauses until it is back."

The list at the bottom shows the newest devices heard. Wi-Fi rows show the band, the name, the security, the channel and the signal. A network that sends no name shows "(hidden)". Bluetooth rows show **BT**. Networks on your ignore list show **IGNORED** and are never written to the log.

### Keys on the wardrive screen

| Key | What it does |
| --- | --- |
| **OK** or **S** | Stop the wardrive. It asks first. |
| **Tab**, **Z** or **C** | Show Wi-Fi and Bluetooth, only Wi-Fi, or only Bluetooth. This only changes the screen, not the log. |
| **A** | The alerts of this wardrive (when Drive Alerts are on). |
| **Q** | No alert tones or banners for 10 minutes. Press it again to end the quiet time. |
| **Del** | Hide the alert banner. With no banner showing, **Del** goes back like **Esc**. |
| **Esc** | Back to the menu. The wardrive keeps running. Press **W** to come back to it. |

While a wardrive runs:

- The **Wardrive** tile shows **REC** and the time, or **No fix yet** while it waits for a fix.
- Settings in the **SCANNING**, **DEEP SCAN**, **LOGGING** and **GPS** sections cannot be changed. Settings says "Stop the wardrive to change this setting." **Ignored networks** and all other settings, such as Drive Alerts, still change at once.
- Recon cannot run. If you start Recon during a wardrive, or a wardrive during Recon, Quartermaster asks first and stops the other one.
- If a Biscuit or JCMK node mode is running, a wardrive cannot start. Quartermaster says, for example, "Biscuit node mode is on. Stop it under Node." See [[6 GHz node mode|6-GHz-node-mode]].

While Recon runs, the settings in the **DEEP SCAN** section are locked the same way. Settings then says "Stop Recon to change this setting."

## Stop and save a wardrive

1. On the wardrive screen, press **OK**.
2. The question "Stop the wardrive?" shows three choices: **Cancel**, **Stop + save** and **Stop, don't save**. **Stop + save** is already picked.
3. Press **OK** again. The wardrive stops and the log is saved. If you have added upload keys, the log is sent once the Cardputer is online.

So pressing **OK** twice always saves.

![The stop question with Cancel, Stop + save and Stop, don't save](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/confirm.png)

While the wardrive still waits for its first GPS fix, the choice says **Stop** instead of **Stop + save**, because there is nothing to save yet. If you stop before there was ever a fix, nothing is saved, and the summary says **Nothing: GPS never had a fix**.

### The summary

After you stop, the summary shows the numbers of the drive and the file it was saved as. It also says what happens next, for example "Uploading to WiGLE, WDGWars." or "Press K to add your upload keys." If Drive Alerts found something, a short note lists the alerts of the drive.

![The summary of a saved wardrive](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/summary.png)

| Key | What it does |
| --- | --- |
| **L** | Open **Logs** |
| **U** | Open **Uploads** |
| **K** | Open **Keys** |
| **W** | Start a new wardrive |
| **Esc** or **OK** | Back to the menu |

## Stop without saving

Use this for a test drive you do not want to keep.

1. On the wardrive screen, press **OK**.
2. Press **C** (or move right) to **Stop, don't save**, then press **OK**.
3. Quartermaster asks "Throw away this wardrive?" and says how many networks will be lost. **Cancel** is picked first.
4. Move to **Throw away** and press **OK**.

That wardrive's log, summary, aircraft, mesh and alert files are removed from the device, and nothing more of it is uploaded. Files from earlier wardrives are not touched. This cannot be undone.

Good to know:

- On a very long drive, the log is split into parts of 8 MB, and a finished part may be uploaded while you still drive. Such a part stays on the upload site. The question then says "Parts already uploaded stay on the upload sites".
- If a file could not be removed, the notice says "Some files of this wardrive could not be removed". What stays can come back as a log the next time Quartermaster starts. Delete it then on the **Logs** screen.

## Start a wardrive by itself

Set **Settings > Start wardrive on launch** to **Yes**. Quartermaster then skips the menu and starts scanning when it opens.

## Battery

The battery level is at the top of every screen. You get a notice at 20 % and at 10 %.

- On CardputerZero, at 5 % or less off the charger, an emergency alarm sounds and an active wardrive saves and stops. The message reports whether saving succeeded. Plug in or charge above 5 % before starting another drive. Quiet does not silence this protection.
- At 3 %, a running wardrive is saved and Quartermaster closes, so the Cardputer can switch off safely. Plug in a charger in time and it stays open.

**On a DIY Pi:** a Pi has no battery of its own. The battery level shows only when the Pi's power supply reports a battery to Linux. The earlier behavior is retained: at 5 %, after 15 seconds off the charger, a running wardrive saves and keeps recording, with further saves every few seconds. Without a reported battery, there are no battery notices and no early saving.

## Your stats

Press **T** on the menu to open **Stats**. It shows your own numbers and ranks on WiGLE, WDGWars and Wardrift. Stats is new in 1.4.17.

Stats has four pages. The first has all three sites, each with its main number and how much it grew this week. After it, each site has a full page of its own. It shows the logo of the site, who you are there, the main number, your ranks, the bar that matters most on that site and six more numbers.

![The first Stats page: WiGLE with 48,211 Wi-Fi networks, WDGWars with 39,174 found and Wardrift with 41,077 networks, each with how much it grew this week](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/stats.png)

| Key | What it does |
| --- | --- |
| **Z** and **C**, or the left and right arrows | The page before and the next page |
| **F** and **X**, or the up and down arrows | On the first page: choose a site |
| **OK** | On the first page: open the page of the chosen site. On the page of a site that is not linked yet: add its key, or sign in. |
| **R** | Ask the sites again |
| **D** | On the Wardrift page: sign out. After Wardrift ended the sign-in, **D** erases what is left of it. |
| **Esc** | Back to the menu |

WiGLE and WDGWars answer with the keys you already use for uploads. Wardrift's upload key cannot read stats, so the Wardrift page asks you to sign in once with your Wardrift account. Only the sign-in is kept on the device, never the password. The sites are asked only while Stats is open. Without internet, the pages show the numbers they read last, with how old they are. [[Stats]] explains every number, how to sign in to Wardrift and what is kept on the device.

**On a DIY Pi:** **Stats** is in the menu list, where **Keys** was. Move the joystick left and right through the four pages. On the first page, move up and down to choose a site, and press **OK** to open its page. On the page of a site, move up and down to scroll through its numbers. Holding **K3** offers **Refresh** and, on the Wardrift page, **Sign out**. **K2** goes back to the menu.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/128/stats.png" width="256" alt="Stats on the 1.44inch HAT, the first page: WiGLE with 48,211 Wi-Fi, WDGWars with 39,174 found and Wardrift with 41,077 networks"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/240/stats.png" width="240" alt="Stats on the 1.3inch HAT, the first page: the three sites with their main numbers and how much each grew this week"> |

## Quit Quartermaster

Press **Esc** or **Q** on the menu. Quartermaster asks "Quit Quartermaster?" with **Cancel** picked. Move to **Quit** with **Z** or **C** and press **OK**, or press **Y**.

## CardputerZero keys

Every screen shows its own keys along the bottom. When in doubt, look there.

| Key | What it does |
| --- | --- |
| **F X Z C** or the arrow keys | Up, down, left, right. F, X, Z and C have arrows printed on them. |
| **OK** (Enter) | Open or confirm |
| **Esc** | Back |
| **Space** | On the menu: start or stop a wardrive |
| **W R L U H S T N** | On the menu: jump to Wardrive, Recon, Logs, Uploads, Hardware, Settings, Stats or Node |

In a text box, for example when you type an upload key:

| Key | What it does |
| --- | --- |
| **Sym**, then a key | Types the symbol printed on that key |
| **Tab** | Opens a list of every symbol to pick from |
| **Del** | Erases |
| **OK** | Saves |
| **Esc** | Cancels |

## On a DIY Pi: the joystick and K1, K2, K3

The Waveshare HATs have a joystick and three buttons. The line at the bottom of each screen shows what they do there.

| On the CardputerZero | On a DIY Pi |
| --- | --- |
| **F X Z C** or the arrow keys | Move the joystick |
| **OK** (Enter) | Press the joystick, or press **K1** |
| **Esc** | **K2** |
| A letter key, **Space**, **Tab** or **Del** | Hold **K3** and choose from the list |
| Return Home without ending the drive | Tap **K3** |

**The K3 list.** Hold **K3** for 0.6 seconds to open actions. On the CardputerZero these actions have their own letter keys. Move to an action and press **OK**. **K2** closes the list. Tapping **K3** returns Home without stopping a drive. From Home, hold **K3** and choose **Check controls** to test each direction and button.

**Pan details.** The screens you use most have their own layout for the small square screen. Other screens, such as **Uploads**, **Recon** and the alert list, show the CardputerZero screen at its real size, so only part of it fits. Hold **K3**, choose **Pan details**, then move the joystick to look across the screen. Press **K2** when you are done. On a screen with its own small layout, **Pan details** shows the CardputerZero version of it, which has more details.

**Typing.** In a text box, hold **K3** to open a keyboard on the screen. Move to a character and press **OK** to type it. **⌫** erases a character and **✓** saves. **K2** closes the keyboard. With the keyboard closed, **OK** saves and **K2** cancels.

**A USB keyboard** works too, with the same keys as on the CardputerZero, except that its **Tab** opens actions, like holding **K3**, and up and down work like the joystick. Plug it in before you switch the Pi on, because Quartermaster looks for a keyboard only when it starts.

### A wardrive on a Pi

1. On the menu, choose **Wardrive** and press **OK**. You can also hold **K3** and choose **Start wardrive**.
2. Until the GPS has a fix, the screen says **Waiting for GPS fix**.
3. Then the screen shows the timer, **GPS fix** or **No fix**, and three counts: **Wi-Fi**, **Bluetooth** and **Rows**. At the bottom are the devices heard last. When something is wrong, a warning shows there instead, such as "GPS fix lost. Logging pauses until it is back."
4. Move the joystick left or right to show all devices, only Wi-Fi, or only Bluetooth. **Filter** in the **K3** list does the same.
5. **K2** goes back to the menu while the wardrive keeps running. Choose **Wardrive** again to come back to it.

The band counts, **DEEP** and the alert count are only on the CardputerZero layout. To see them, hold **K3** and choose **Pan details**.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/128/wardrive.png" width="256" alt="A wardrive on the 1.44inch HAT: the timer, GPS fix, and the Wi-Fi, Bluetooth and Rows counts"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/240/wardrive.png" width="240" alt="A wardrive on the 1.3inch HAT: the timer, GPS fix, the counts and the newest devices"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/128/actions.png" width="256" alt="The K3 list during a wardrive on the 1.44inch HAT"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/240/actions.png" width="240" alt="The K3 list during a wardrive on the 1.3inch HAT"> |

### Stopping on a Pi

The stop question shows one choice at a time, with what that choice does.

1. Press **OK** on the wardrive screen. **Stop + save** comes first.
2. To save, press **OK** again.
3. To throw the drive away instead, move the joystick right to **Stop, don't save** and press **OK**. Quartermaster asks once more, with **Cancel** picked. Move right to **Throw away** and press **OK**.
4. To keep driving, move left to **Cancel**, or press **K2**.

When the text is long, move the joystick up and down to read all of it.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/128/stop.png" width="256" alt="The stop question on the 1.44inch HAT, with Stop + save picked"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/240/stop.png" width="240" alt="The stop question on the 1.3inch HAT, with Stop + save picked"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/128/stop-no-save.png" width="256" alt="The stop question on the 1.44inch HAT, with Stop, don't save picked"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/240/stop-no-save.png" width="240" alt="The stop question on the 1.3inch HAT, with Stop, don't save picked"> |

After **Stop + save**, a summary shows every number of the wardrive and where its log went. Move the joystick up or down when it does not all fit. Holding **K3** offers **Logs**, **Uploads** and **New wardrive**. **OK** or **K2** goes back to the menu. When no upload keys are saved, the summary says "Add your upload keys under Settings > Keys."

### Quitting on a Pi

**K2** on the menu asks "Quit Quartermaster?", with **Cancel** picked. Move to **Quit** and press **OK**. Quartermaster then stays closed until the Pi starts again.

## Next steps

- [[Settings and alerts|Settings-and-alerts]]: every setting, themes, Drive Alerts and Recon.
- [[Logs and uploads|Logs-and-uploads]]: your files, and sending them to WiGLE, WDGWars and Wardrift.
- [[Stats]]: your own numbers and ranks on WiGLE, WDGWars and Wardrift.
- [[Radios and nodes|Radios-and-nodes]]: more adapters, nodes, aircraft and LoRa.
- [[Troubleshooting]]: when something does not work.

The project's own pages have every detail: [First start and the GPS](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.7/docs/guide/first-start.md) · [The wardrive screen and keys](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.7/docs/guide/wardrive.md) · [Stats](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.7/docs/guide/stats.md)
