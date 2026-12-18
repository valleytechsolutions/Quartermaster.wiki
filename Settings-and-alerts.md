This page covers Quartermaster 1.5.9 settings, themes, alert tones, recording protection, Drive Alerts, Recon, adult devices, Flock camera detection, Deep scan and Power guard. It is written for the CardputerZero first. The last part, **On a DIY Pi**, says what is different on a Raspberry Pi with a Waveshare HAT.

The defaults work well. You only need to change a setting when you want something different.

## Changes in 1.5.9

**Screen > Language** chooses one of the separate offline interface packs. English stays first in the language list, whose title remains Language in every locale. On CardputerZero, press **L** anywhere in Settings to open it. Language changes do not change scan settings, node roles, GPS, saved records or API keys. See [[Interface languages|Interface-languages]] for coverage and review status.

**Wi-Fi bands are automatic.** Hardware shows each radio's capabilities and status. The manual per-adapter band picker has been removed. Existing limits return to Auto when loaded; disabled-radio choices and Bluetooth controller selection are retained. **USB monitor mode** still offers Off, On and Debug all USB, with Off as the default. Scout's own Scanner band choices remain separate and unchanged.

The explicit experimental **Aircraft source > HackRF** option uses compatible optional Linux receiver tools. Its setup, USB ownership and acceptance limits are explained in [[Aircraft and LoRa|Aircraft-and-LoRa#hackrf-and-portapack-hrf-mode-experimental]]. Stop + save retains the final accepted aircraft frames from either HackRF or RTL-SDR.

## Changes introduced in 1.5.8

**The manual Wi-Fi band choices introduced in 1.5.8 have been removed in 1.5.9.** Existing limits return to Auto; explicit disabled-radio and Bluetooth-controller choices are retained. See [[automatic scanning|Wi-Fi-adapters]].

**USB monitor mode** adds **Debug all USB** beside Off and On. It temporarily gives each eligible USB monitor its full enabled-channel list while retaining saved assignments, disabled radios and connection protection. Use it to compare planned channels with measured visits, then return to your ordinary mode. It can cost more CPU and USB work. See [[USB monitor diagnostics|USB-monitor-mode#usb-monitor-debug]].

After saving a recording, **Scout Cap > Connection status > Recover C5** can check a fresh link after the previous session expires. GPS keeps its own power and UART. Recovery is explicit and can fail safely; the native session record limit and hardware faults remain possible. See [[the recovery procedure|Scout-GPIO-Flow#if-the-link-is-interrupted]].

With **Send logs > Only when asked**, an accepted WDGWars job now continues bounded status checks after one Upload press. Other waiting files are not included. Damaged delivery history remains held for review; see [[Uploads]]. Alert volume has no additional change in this release.

## Changes introduced in 1.5.7

[[Nodes]] explains the **Role > Scanner / Hub** picker and a ready hub's **Add a wireless node** action. The role is a saved choice, separate from live connection and readiness. A dedicated hub does not scan locally.

On CardputerZero, the [[Scout Cap|Scout-Cap]] entry can use the experimental GPIO image after explicit [[host setup|Scout-GPIO-Flow]]. The existing USB profile remains separate. **Settings > Scout Cap status** opens the same managed entry. **Interrupted / Recovery required** identifies an ambiguous link transfer without falsely saying the cap was unplugged; there is no automatic retry. Installing or opening Quartermaster does not enable boot changes or flash a Scout.

## Changes introduced in 1.5.6

**Settings > Deep scan > USB monitor mode** now has explicit **Off** and **On** choices. Off restores ordinary scans; **All adapters listen > Off** only limits the number of monitor adapters. Saved choices are preserved. **Settings > Diagnostics** exports a support report after collection stops, and saved drives have a **Performance** view. See [[Performance and diagnostics|Performance-and-diagnostics]].

**Node > My nodes** offers per-node band settings and the CardputerZero-only [[Scout Cap|Scout-Cap]] factory status entry when its separate host connection is prepared. [[Recording recovery|Recording-recovery]] explains save failures and retained recovery files.

## Changes in 1.5.5

Ordinary CardputerZero alert sounds use the calibrated output level confirmed on a device, with buffered playback and smooth preview transitions. System volume and mute still apply. Battery, storage and GPS warnings keep their previous levels.

**Settings > System clock**, under Uploads, shows network time, synchronization and any discrepancy with a fresh GPS timestamp. Stop recording before requesting **Enable**. The screen distinguishes a successful request from actual clock synchronization. See [[Clock and upload recovery|Clock-and-upload-recovery]].

**Settings > USB load warning** offers **1,000 mA** (default) and **1,500 mA** for the estimated-load advisory. It does not change port capacity or the existing Power guard. See [[Power and USB load|Power-and-USB-load]]. These two settings apply to CardputerZero.

**All adapters listen > All USB** adds experimental automatic monitoring on eligible USB adapters when **Deep scan** is On and **Monitor adapter** is Auto. It covers every kernel-enabled 2.4, 5 and 6 GHz frequency across channel rounds. Deep scan stays off by default; turning it off restores ordinary scanning. See [[USB monitor mode|USB-monitor-mode]] for hotplug, channel sharing, CPU fallback and the physical test limits.

## Recording protection in 1.5.3

Warnings about low storage, read-only storage and recording failures appear across screens. **Storage sounds** defaults to **On**. A write-failure warning means new records may not be saved; check storage and the saved log before continuing an important recording.

**GPS fix sounds** defaults to **Off**. When enabled, it sounds after 15 seconds of sustained fix loss following a usable fix, and confirms restoration after 3 seconds of stable recovery. Visual notices remain available with sounds off. Location logging still follows the selected GPS requirements.

On CardputerZero, 5% battery or less off the charger triggers an emergency alarm and saves and stops the wardrive. The message distinguishes a successful save from a failure. Plug in or charge above 5% before starting again. **Quiet** leaves battery protection and enabled storage/GPS warning sounds available. DIY battery behavior remains unchanged.

**KARR car alarms** is available under **Alert me about**. Choosing or previewing its sound does not confirm a physical detection. Detection uses the existing evidence and repeat rules.

## How Settings works

1. On the menu, press **S**.
2. Move with **F** and **X**. The line at the bottom explains the setting you are on.
3. Press **Z** or **C** to step through the choices.
4. Press **OK** to open a list of choices when there are more than two, or to switch between two.
5. Some lines open their own screen, such as **Ignored networks**, **Keys** and **About**. On those, the bottom of the screen says **OK** Open.

Settings are saved at once. The section names show in capitals, such as **SCANNING**.

The settings in **SCANNING**, **DEEP SCAN**, **LOGGING** and **GPS** cannot be changed while a wardrive runs, except **Ignored networks**. The help line then says "Stop the wardrive to change this setting." Stop the wardrive first. In the same way, the **DEEP SCAN** settings cannot be changed while Recon runs. The help line then says "Stop Recon to change this setting." All other settings change at once, even during a wardrive or Recon.

![Settings, on the SCANNING section](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/settings.png)

In the tables below, the default is in **bold**.

## Keys are in Settings now

Since 1.4.17, **Keys** is a line in Settings, the line above **About**. Before 1.4.17, Keys was a tile on the menu, with the key **K**. Its place on the menu now belongs to [[Stats]].

To reach **Keys** fast, press **S** on the menu and move up twice with **F**. The list goes round to its end, so the second step lands on **Keys**. **K** still opens Keys from the summary of a wardrive and from the **Uploads** screen. See [KEYS AND ABOUT](#keys-and-about).

## Nodes are in the Node menu now

Since 1.4.10, Settings has no **Nodes** section. Everything about nodes is in the **Node** menu: press **N** on the menu, or open **Node**, the last tile.

| In the Node menu | What it does |
| --- | --- |
| **My nodes** | ESP32 boards that scan Wi-Fi beside your adapters, on USB or wireless. Add, name, update or remove them here. |
| **Flash a node** | Puts the node firmware on an ESP32-C5, C3, C6 or S3 board, or updates a node. |
| **Biscuit node** | Makes Quartermaster the 6 GHz node of a Biscuit, Biscuit Pro or Biscuit Ultra, with a 6 GHz USB adapter. |
| **JCMK node** | Makes Quartermaster the 6 GHz node of an ESP32 Dual Band Wardriver in Core mode, with a 6 GHz USB adapter. |

The old **Settings > Name on the Biscuit** setting is gone too. To change the name, press **N** on the **Biscuit Node** screen while the node is off. Your earlier choice is kept.

See [[Radios and nodes|Radios-and-nodes]], [[6 GHz node mode|6-GHz-node-mode]], [[Biscuit node|Biscuit-node]] and [[JCMK node|JCMK-node]].

## SCANNING

| Setting | Choices | What it does |
| --- | --- | --- |
| **Wi-Fi adapters** | **All**, USB only, Built-in only | Which Wi-Fi radios scan. All uses every adapter at once. |
| **Radio assignments** | Wi-Fi: **Auto** or **Disabled**. Bluetooth: **Auto**, **Use this radio**, or **Disabled** | Wi-Fi scans supported bands automatically. Bluetooth controller selection remains separate. See [[automatic radio choices|Wi-Fi-adapters#automatic-wi-fi-and-radio-choices]]. |
| **Wi-Fi bands kept** | **All**, 2.4 GHz, 5 GHz, 6 GHz, 5 + 6 GHz | Networks on other bands are left out of the log. It never finds more. |
| **Pause between sweeps** | **None**, 1 s, 3 s, 10 s | A rest after each sweep. None finds the most. A pause saves battery. |
| **Power guard** | **On**, Off | Starts USB radios one by one, and eases extra adapters when USB power runs short, so the GPS keeps going. See [Power guard](#power-guard). |
| **USB hub power** | **Auto**, Hub has power | Pick Hub has power if your USB hub has its own power supply plugged in, even if the hub says it does not. |
| **Weakest signal kept** | **Everything**, -90 dBm, -85 dBm, -80 dBm, -70 dBm | Ignores sightings weaker than this. (dBm is signal strength: -50 is strong, -90 is weak.) |
| **Bluetooth scan** | **On**, Off | Logs Bluetooth LE and classic devices. |
| **Bluetooth radio** | **Auto**, USB only, Built-in only | Selects the Bluetooth controller outside collection. Auto preserves the existing selection behavior; attached scanner nodes remain independent. |
| **Random BLE addresses** | **Log**, Skip | Phones change their Bluetooth address often. Skip keeps logs smaller. |
| **Bluetooth check** | 0.5 s, **1 s**, 2 s, 5 s | How often Bluetooth results are read. |
| **Aircraft (ADS-B)** | **Auto**, On, Off | Logs aircraft with the selected receiver. Auto listens when it is plugged in. The aircraft viewer on the Hardware screen works with any choice when no wardrive runs. |
| **Aircraft source** | **Default (RTL / system)**, HackRF (experimental) | Select an experimental HackRF/PortaPack receiver in HRF mode. Compatible optional Linux tools and extra CPU/USB load apply; see [[setup and acceptance limits|Aircraft-and-LoRa#hackrf-and-portapack-hrf-mode-experimental]]. |
| **HackRF receiver** | **Only connected HackRF**, selected USB serial | Select one serial when several are attached. A saved choice remains selected while unplugged. Stop the wardrive and close Aircraft before changing it. |
| **LoRa mesh** | **Auto**, On, Off | Logs Meshtastic and MeshCore nodes with a Cap LoRa-1262. Auto listens when one is found. |
| **Country** | **United States**, 43 other countries, or Anywhere else | Where you are. Nodes use the Wi-Fi channels allowed there, and the cap uses the LoRa band allowed there. It never changes the country of the Cardputer's own Wi-Fi adapters. |

For the most networks, leave **Wi-Fi bands kept** on **All**, **Weakest signal kept** on **Everything**, **Pause between sweeps** on **None** and **Hidden networks** on **Log**. These are the defaults.

With **Pause between sweeps** on **None**, Quartermaster adds no wait of its own, and each adapter sweeps again as soon as it can. A pause starts when a sweep is over, so the radio rests for the whole time you chose. No setting makes a radio sweep faster. See [How fast an adapter scans](/valleytechsolutions/Quartermaster/wiki/Radios-and-nodes#how-fast-an-adapter-scans).

## DEEP SCAN

See [How Deep scan works](#how-deep-scan-works) below for what these do.

| Setting | Choices | What it does |
| --- | --- | --- |
| **USB monitor mode** | **Off**, On, Debug all USB | Off uses ordinary scans. On uses the saved passive-monitor policy. Debug all USB gives each eligible disconnected USB radio its complete enabled-channel sweep while CPU/power protections remain active. See [[USB monitor diagnostics|USB-monitor-mode#usb-monitor-debug]]. |
| **Listen pattern** | **Balanced**, Flock first | Balanced also covers busy 5 GHz channels. Flock first stays on channels 1, 6 and 11. |
| **All adapters listen** | **Auto**, Off, All USB | Auto reserves ordinary coverage per band. Off uses one eligible monitor. All USB schedules every enabled channel on eligible USB radios when Monitor adapter is Auto. To disable monitoring, set USB monitor mode Off. |
| **Monitor adapter** | **Auto**, or one of your USB adapters | Auto picks a spare adapter, and never the only 6 GHz one. |
| **Direct scans** | **Off**, On | USB adapters scan through Quartermaster's radio helper instead of NetworkManager, for fresher results. |
| **Radio tuning** | **Off**, During a wardrive | Power saving off and full legal transmit power on USB adapters, put back afterward. The country is never changed. |

If the radio helper is not ready, the help line starts with "Helper:" and says what to do.

## LOGGING

| Setting | Choices | What it does |
| --- | --- | --- |
| **Rows per device** | **Closest + furthest**, Full track | Closest + furthest keeps two rows per device: its strongest and its weakest sighting. Full track adds rows as you move. |
| **Log when signal changes** | 2 dB, **4 dB**, 6 dB, 10 dB | Full track only. A sighting this much stronger or weaker adds a row. |
| **Log again after moving** | 10 m, **25 m**, 50 m, 100 m | Full track only. Extra rows as you move help WiGLE place the device. |
| **Shortest time between rows** | 5 s, 10 s, **30 s**, 60 s | Full track only. Per device. Lower means bigger logs. |
| **Hidden networks** | **Log**, Skip | Networks that do not send a name. |
| **Ignored networks** | A list (empty) | Names or addresses that are never written to a log, such as your home network. Up to 64. |

**Rows per device** does not change how many networks you find. **Full track** only adds more rows for the same networks.

**Ignored networks** opens its own screen. Press **A** to add a Wi-Fi name or MAC address, typed exactly as it is shown, capitals included. Press **D** to remove one. Ignored networks still show on screen, marked **IGNORED**, but they are never logged or uploaded. You can also paste a long list on the phone setup page. See [[Logs and uploads|Logs-and-uploads]].

## GPS

| Setting | Choices | What it does |
| --- | --- | --- |
| **GPS source** | **Auto**, gpsd, USB (ttyUSB0), USB (ttyACM0), Cap / Grove, Off | Auto finds a USB, Cap LoRa or Grove GPS by itself. Off means nothing can be logged. |
| **GPS accuracy needed** | **Any fix**, Fair, Good, Best | Rows wait until the fix is at least this good. Fair, Good and Best mean an HDOP of 10, 5 and 2 or lower. HDOP is a number for how precise the fix is. Lower is better. |
| **Cap and Grove power** | **When needed**, Leave off | Switches on 5 V power for a GPS on the cap or the Grove port. |

A stricter **GPS accuracy needed** can delay the start of logging. When the fix is not good enough, the wardrive screen says "GPS fix is too weak. Logging waits for a better one."

## UPLOADS

| Setting | Choices | What it does |
| --- | --- | --- |
| **Send logs** | **Automatic**, Only when asked | Automatic sends finished logs whenever the Cardputer is online. With Only when asked, you send them from **Logs** or **Uploads**. |

Your upload keys are in **Keys**, near the end of Settings. See [KEYS AND ABOUT](#keys-and-about) and [[Logs and uploads|Logs-and-uploads]].

## DRIVE ALERTS

See [How Drive Alerts work](#how-drive-alerts-work) below for how alerts work.

| Setting | Choices | What it does |
| --- | --- | --- |
| **Alerts while wardriving** | **On**, Off | Warns you about the devices you pick while you wardrive, from what the scan already hears. |
| **Alert me about** | A list | Which kinds of device alert, and the tone of each. By default 5 of 22: Flock cameras, Axon body cams, Meta glasses, My alerts and KARR car alarms. |
| **Alert tones** | **On**, Off | Off shows alerts on screen without a sound. |
| **Tone volume** | Loud, **Medium**, Quiet | How loud alert tones play, in wardrive alerts and in Recon. |
| **Alert position** | **Bottom**, Top | Where alert banners show, in wardrive alerts and in Recon. |
| **Alert from** | **Medium evidence**, Strong only, Weak hints | How sure Quartermaster must be before a wardrive alert. Weaker finds are still saved. |
| **Alert again (moving devices)** | **After 15 min**, After 1 h, Once per drive | When a body camera or other moving device may alert again after it has gone. Fixed cameras alert once per drive. |
| **Only when signal is above** | **Any**, -85 dBm, -75 dBm | Weaker finds are saved but do not alert. |
| **My alerts** | A list (empty) | Up to 8 Wi-Fi or Bluetooth names, patterns or MAC addresses that always alert, each up to 32 characters. |
| **No alerts for** | A list (empty) | Up to 32 devices you silenced from an alert with **N**, such as your own glasses. They are still logged. **D** removes one. |

![Settings, on the DRIVE ALERTS section](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/settings-alerts.png)

## RECON

| Setting | Choices | What it does |
| --- | --- | --- |
| **Show devices from** | **Weak hints**, Medium evidence, Strong only | The weakest evidence listed in Recon. |
| **Alert from** | **Medium evidence**, Strong only, Weak hints | The evidence needed before Recon alerts you. |
| **Alert sound** | **On**, Off | Turns Recon sounds on or off. Flock, body camera and adult device alerts use their tones from **Alert me about**. Other alerts use the Recon beep. |
| **Watch list** | A list | The kinds of device Recon looks for. By default 15 of 18: all but Proximity beacons, Smart speakers and Adult devices. |
| **Fox hunt sound** | **Medium**, Loud, Quiet, Off | How loud a [fox hunt](#fox-hunt) beeps. **V** changes it during a hunt. |

## SCREEN

| Setting | Choices | What it does |
| --- | --- | --- |
| **Language** | **English**, twelve translation-preview packs | Changes the interface immediately and saves the choice. English stays first in the language list. On CardputerZero, **L** opens it from anywhere in Settings. See [[Interface languages|Interface-languages]]. |
| **Theme** | **Dark**, Light, BWM, WDGWars | The colors of every screen. See [Themes](#themes). |
| **Live list shows** | **Wi-Fi + BLE**, Wi-Fi, Bluetooth | What scrolls on the wardrive screen. |
| **Start wardrive on launch** | **No**, Yes | Skip the menu and start scanning when Quartermaster opens. |
| **Boot animation** | **On**, Off | Show the ship at launch. |

## KEYS AND ABOUT

| Setting | What it does |
| --- | --- |
| **Check for updates** | Asks the AppStore and GitHub for a newer version. Nothing is downloaded. On Gh0st OS, it says to press **R** in the Store to refresh first, because that Store lists a new version only after a refresh. |
| **Keys** | Your WiGLE, WDGWars and Wardrift keys, and the setup page for a phone or PC. The line shows how many of the 3 sites have a key, such as **2 of 3 set**. The keys send your logs. The WiGLE and WDGWars keys also read your [Stats](/valleytechsolutions/Quartermaster/wiki/Stats). For Wardrift stats, you sign in on the Stats page. See [Logs and uploads](/valleytechsolutions/Quartermaster/wiki/Logs-and-uploads). Before 1.4.17, Keys was a tile on the menu. |
| **About** | The last line of Settings. It shows the version, who made Quartermaster, its license and the thanks. **T** on that screen opens the tips. Before 1.4.0, About was a tile on the menu. |

To reach **About** fast, press **S** on the menu and move up once. The list goes round to its last line. Move up twice for **Keys**.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/settings-keys.png" width="320" alt="The end of Settings: Check for updates, then Keys with 2 of 3 set, then About">
</p>

Your settings are kept in `~/.config/quartermaster/config.json`, and your upload keys in `~/.config/quartermaster/accounts.json`. Only your user can read them. What [[Stats]] read last is in `stats.json` in the same folder. See [[Logs and uploads|Logs-and-uploads]].

Settings are saved in a way that a power cut cannot leave half written, and Quartermaster keeps the last good copy of your settings as a backup. If the settings file is ever damaged, it loads the backup and says "Settings were damaged. The backup was loaded." The damaged file is kept as `config.json.bad`. With no good copy to load, it says "Settings were damaged and are back to defaults."

## Themes

**Settings > Theme** changes the colors of every screen. The change shows at once, even during a wardrive, and is kept for the next start.

| Theme | What it looks like |
| --- | --- |
| **Dark** | Black and brass gold. This is the classic look, and the one a new install starts with. |
| **Light** | A light background with dark text, for bright daylight. |
| **BWM** | Black and red. |
| **WDGWars** | Black with the cyan, purple and pink of the WDGWars site. |

| Dark | Light |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/theme-dark.png" width="320" alt="A wardrive in the Dark theme: black with brass gold"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/theme-light.png" width="320" alt="The same wardrive in the Light theme"> |
| **BWM** | **WDGWars** |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/theme-bwm.png" width="320" alt="The same wardrive in the BWM theme: black and red"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/theme-wdgwars.png" width="320" alt="The same wardrive in the WDGWars theme: black with cyan, purple and pink"> |

- A theme changes colors only. Every screen keeps its layout, and takes the same time to draw in every theme.
- Each theme has its own color for good news, for a warning and for each Wi-Fi band, so the marks keep their meaning. In BWM, a GPS fix is white, because red is the color of the theme.
- The boot animation is the same black and gold ship in every theme.

## How Drive Alerts work

Quartermaster can warn you about cameras, trackers and other gear it hears. There are two ways:

- **Drive Alerts** run during a normal wardrive, from what the wardrive already hears. They use no radio of their own and never change your logs. The one exception is **LoRaWAN networks**: when it is on, the Cap LoRa-1262 adds a 30-second LoRaWAN turn to its listening.
- **Recon** is a separate mode that only looks for such devices. See [How Recon works](#how-recon-works) below.

A match is broadcast evidence. It is not proof that a device is recording, who owns it, or what it is for. Many products share radio parts, so weak hints are common. Open an alert's details to see why it matched before you draw a conclusion.

![A Flock camera alert banner on the wardrive screen](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/wardrive-alert.png)

### The 22 kinds of device

The first 20 are SquachWatch's detection types, with its names and in its order. **Adult devices** and **KARR car alarms** are Quartermaster's own.

| Kind | What it covers | Drive Alerts default | In Recon |
| --- | --- | --- | --- |
| Flock cameras | Flock cameras, batteries and accessories | On | On |
| Axon body cams | Evidence linked to Axon, WatchGuard and Digital Ally equipment | On | On |
| Meta glasses | Ray-Ban Meta, Oakley Meta, Snap Spectacles and other camera glasses | On | On |
| Card skimmers | Serial Bluetooth modules found in card skimmers | Off | On |
| Raven sensors | Raven gunshot sensors | Off | On |
| AirTags | AirTags and other Find My accessories | Off | On |
| Drones | Remote ID broadcasts and drone makers | Off | On |
| ALPR cameras | License plate readers other than Flock | Off | On |
| Cameras | Security cameras, dashcams and hidden camera hotspots | Off | On |
| Samsung tags | Samsung SmartTag | Off | On |
| Google tags | Find Hub trackers such as Chipolo, Pebblebee and Moto Tag | Off | On |
| Tile trackers | Tile | Off | On |
| Ring cameras | Ring doorbells and cameras | Off | On |
| Deauth floods | Bursts of Wi-Fi disconnect messages | Off | Wardrive only |
| Evil twin APs | One network name open on one access point and protected on another | Off | Wardrive only |
| Proximity beacons | iBeacons | Off | Off |
| Hacker hardware | Flipper Zero, Pwnagotchi, WiFi Pineapple, deauthers and the like, and bursts of fake Bluetooth adverts | Off | On |
| LoRaWAN networks | The operator of a LoRaWAN network in range, with the Cap LoRa-1262 | Off | Wardrive only |
| My alerts | Your own names and addresses | On | Wardrive only |
| Smart speakers | Sonos, HomePod, and Echo or Google speakers in setup | Off | Off |
| Adult devices | Connected adult toys and the remotes of LoveSpouse toys. Its alert says ADULT DEVICE. See [Adult devices](#adult-devices) | Off | Off |
| KARR car alarms | The remote module of a KARR Security car alarm, which car dealers fit to the cars they sell. See [KARR car alarms](#karr-car-alarms) | On | On |

Turn Drive Alerts on or off with **Settings > Alerts while wardriving**. They are on by default.

### Choose kinds and tones

1. Open **Settings > Alert me about**.
2. Move to a kind with **F** and **X**.
3. Use the keys below.

| Key | What it does |
| --- | --- |
| **OK** | Turn alerts for this kind on or off |
| **Z** / **C** | Pick a tone. It plays as you pick. |
| **P** | Play the tone again |
| **T** | Mute this kind. The alert still shows. |
| **D** | Restore the defaults |

![Alert me about: each kind with its tone and switch](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/alert-types.png)

Fresh settings use **Crow caw** for Flock cameras, **Siren** for Axon body cams, **Ping** for Meta glasses, **Oo la la** for adult devices and **Blip** for the other kinds. An upgrade keeps every saved tone. The one exception: if adult devices still have **Wolf whistle**, their old tone, 1.5.2 gives them **Oo la la**.

### The 17 alert tones

There are 17 tones and **Silent**. Quartermaster makes every tone itself. None of them is a recording. **Oo la la**, **Power up** and **Arcade alarm** are new in 1.4.19. Power up and Arcade alarm sound like an 80s video game, and they are the loudest tones.

| Tone | What you hear |
| --- | --- |
| Siren | A slow siren that rises and falls once |
| Yelp | A fast siren that rises and falls four times |
| Chirp | Three short high chirps, then one that falls |
| Crow caw | Two rough caws of a crow |
| Shutter | Two clicks of a camera, then a rising whirr |
| Ping | Two notes of a glass bell, the second one higher |
| Blip | Two short, quiet beeps |
| Scream | One long "aaaa", like the scream from the meme |
| Hi-lo | A two-note siren, high then low, three times |
| Sonar | A ping with two echoes that fade |
| Laser | Three quick zaps that fall |
| Owl hoot | Two short hoots and a long one |
| Ship horn | One long, deep horn |
| Wolf whistle | A whistle that rises, then one that rises and falls |
| Oo la la | A voice that sings "oo-la-la": a low "oo", a high "la" and a lower one |
| Power up | An 8-bit power-up: four quick runs up the scale, then a sparkle |
| Arcade alarm | An 8-bit alarm that jumps between two notes, four times |
| Silent | Nothing. The alert still shows. |

- **Settings > Alert tones** turns off Drive Alerts sounds. Alerts still show on screen.
- **Settings > Tone volume** sets the volume for Drive Alerts and Recon: Loud, Medium or Quiet.
- If no speaker is found, a note says "No speaker found: alerts show on screen only".
- The first tone after Quartermaster opens can come up to a second late, because the part that makes the tones loads only then. This saves memory.

### The alert banner

An alert shows as a card at the bottom of the screen, above the key hints, for 6 seconds (10 for a body camera). **Settings > Alert position** can put it at the top instead. It never covers the counters, and **OK** still stops the wardrive.

- More alerts of the same kind add to the card (for example ×3) instead of replacing it.
- A more urgent kind takes its place at once. Several waiting together show as one card, such as "3 new alerts".
- **A** on the wardrive screen lists the alerts of the drive, newest first. It keeps the newest 100. **OK** on one shows its details: kind, evidence, name, address, signal, when and where.

### Dismiss, quiet and silence

| Key | Where | What it does |
| --- | --- | --- |
| **Del** | While a banner shows | Hides it now. It stays in the alert list. |
| **Q** | On the wardrive screen, in the alert list, or while a banner shows | No tones and no banners for 10 minutes. The wardrive screen shows the time left, such as **Q 9m**. Alerts are still listed and logged. Press **Q** again to end it. |
| **N** | On an alert's details screen | No more alerts for that device. It is still logged and uploaded. |

To use **N**, press **A** on the wardrive screen, press **OK** on the alert, then press **N**. **N** is not offered for floods (such as "30 flock cameras in 1 min"), deauth floods or bursts of fake adverts. The device is kept in **Settings > No alerts for**, which holds up to 32. If its Bluetooth address keeps changing, its name is kept instead. A device with a changing address and no name, like most Meta glasses, is silenced for this drive only.

### Not too many alerts

- A device alerts once while it is around. Flock and other fixed cameras alert once per drive. Moving devices, such as body cameras, may alert again after they have been gone for 15 minutes (**Settings > Alert again (moving devices)**).
- Weak hints are saved but do not alert (**Settings > Alert from**). Signals below **Settings > Only when signal is above** are saved but do not alert.
- No tones play in the first minute of a wardrive. Those alerts still show.
- A Flock tone plays at most once a minute, a My alert every 30 seconds, Meta glasses every 2 minutes, and body cameras and other kinds every 5 minutes. In a busy town, a kind sounds less often.
- A flood of new devices of one kind mutes that kind for 5 minutes. Flock cameras, body cameras, Meta glasses and My alerts are never muted.

### My alerts

**Settings > My alerts** holds up to 8 Wi-Fi or Bluetooth names, patterns or MAC addresses that always alert, whatever kind of device they are. Each entry can be up to 32 characters. Press **A** to add and **D** to remove.

- A plain name matches every name that starts with it. For example, `veh` matches every name that starts with veh.
- `*` matches any text and `?` matches any one character.
- Capitals do not matter.

### Dragon Detector

Plug a Dragon Detector into USB and its alerts join in. Quartermaster says "Dragon Detector found. Its alerts join wardrive alerts."

## How Recon works

Recon is a separate mode that only looks for cameras, trackers and other surveillance gear. It has a list and a signal finder. Recon and a wardrive never run together. Recon hears Wi-Fi and Bluetooth (plus nodes and Deep scan), so its watch list leaves out deauth floods, evil twins, LoRaWAN networks and My alerts.

1. On the menu, press **R**. The first screen shows your radios, how many kinds it watches, the GPS and where flagged devices are logged.
2. To pick what Recon looks for, press **T** before you start. In the watch list, **OK** turns a kind on or off, and **A** turns all on.
3. Press **Space** or **OK** to start.
4. Press **OK** on a device for its details. Press **OK** again to [fox hunt](#fox-hunt) it, or **T** for the signal finder: a big meter to walk toward the device while Recon keeps running.

| Key | What it does |
| --- | --- |
| **Space** | Start or stop Recon |
| **T** (before starting) | Watch list |
| **A** | Show only flagged devices, or all devices heard |
| **S** | Sort by threat, signal or most recent |
| **OK** | Details of a device |
| **H** | Fox hunt the device the list has chosen |
| **OK** again (in details) | Fox hunt the device |
| **T** (in details) | The signal finder. **R** resets the peak. |
| **Esc** | Back to the menu. Recon keeps running. |

![Recon with four flagged devices](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/recon.png)

Each match is graded as a **Weak indicator**, **Medium evidence** or **Strong signature**, and the details show what matched. A device heard at several places you have been, over ten minutes or more, is marked **FOLLOWING**.

On other screens, a Recon alert shows as a card at the bottom (or top), like Drive Alerts. **Del** hides it. A device that stays nearby alerts once, and again only after it has been gone for 15 minutes, or when it starts to follow you. Recon uses the Flock, body camera and adult device tones and mutes from **Alert me about**. Other kinds use the Recon beep. **Settings > Alert sound** turns Recon sounds on or off.

Recon and Drive Alerts save their findings in separate files on the device. See [[Logs and uploads|Logs-and-uploads]].

## Fox hunt

New in 1.5.2. Pick a device in Recon and press **H**, or open its details and press **OK**. Recon stops, so that every radio can listen for that one device, and the fox hunt screen opens. Walk, and watch the heat.

| | |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/fox-hunt-0.png" width="320" alt="Fox hunt at VERY COLD, with snow falling"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/fox-hunt-3.png" width="320" alt="Fox hunt at WARMER, with a sun"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/fox-hunt-6.png" width="320" alt="Fox hunt at HOLY MOLY!, with flames and a flashing frame"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/fox-hunt-map.png" width="320" alt="The fox hunt map, with the trail walked and the hottest spot ringed"> |

- **The heat scale** goes **VERY COLD**, **COLD**, **WARM**, **WARMER**, **HOT**, **VERY HOT** and **HOLY MOLY!** The big word says where you are, the gauge and the small arrow over the scale show how far through that level, and every level has its own look: snow when it is very cold, a sun when it is warm, heat haze when it is hot, flames when it is very hot, and a flashing frame when you are right on top of it.
- **Up close**, **HOLY MOLY!** has a bar of its own that fills from **STEPS AWAY** through **WITHIN REACH** to **RIGHT HERE**, so the last few steps still tell you hotter or colder.
- **The beeps** come faster and higher as you get closer, from one slow beep every second and a half to nearly a steady tone, and a short fanfare plays when you reach **HOLY MOLY!** No sound means the device is not being heard. **V** goes through Medium, Loud, Quiet and Off.
- **The numbers**: the smoothed signal in dBm, whether it is getting **WARMER** or **COLDER**, and the strongest signal so far. With a GPS fix, the peak line also says how far away and in which direction the hottest spot is. **R** resets the peak and the trail.
- **The map** (**M**): with a GPS fix, every few meters you walk is drawn, north up, in the color of the heat heard there. A ring marks the hottest spot, and a dotted line leads from you to it. Walk a loop around the area and the map shows which side is hot.
- **D** lists the radios that listen and how often each hears the device. **Esc** ends the hunt and starts Recon again.

Which radios listen:

- **A Wi-Fi device** is heard best by a USB adapter, such as an AC1200, in monitor mode on the device's own channel, which hears every beacon it sends, about ten a second. The hunt sets this up by itself, whatever **Deep scan** is set to, and puts the adapter back when it ends. Every other adapter that covers the device's band scans for it too, the built-in Wi-Fi included.
- **A Bluetooth device** is heard by the built-in Bluetooth and by any USB Bluetooth adapter at once, read ten times a second.
- The radio that hears the device most often steers the meter. If it goes quiet, the next one takes over. An adapter plugged in or pulled out during a hunt joins or leaves it within a few seconds.

Good to know:

- Readings are smoothed, so the meter moves about a second after you do. Turn slowly, and stop for a moment when it changes.
- Your body blocks the signal. If it gets colder when you turn around, the device is behind you.
- Wi-Fi devices send louder than Bluetooth ones, so their levels sit higher: **HOLY MOLY!** starts at -40 dBm for Wi-Fi and -48 dBm for Bluetooth.
- Phones, AirTags and many trackers change their Bluetooth address every 15 minutes or so. When such a device goes quiet for 6 seconds, the screen says **SEARCHING** and the hunt listens for a new address that advertises just as the device did. When it finds one, it says "It changed its address. Still following it." If several lookalikes are around, it waits for the one whose signal matches the last reading.
- The fox hunt only listens. Nothing is sent to the device.
- On a DIY Pi, **OK** twice in Recon still opens the signal finder. The fox hunt comes to the square screens in a later version.

The fox hunt follows [ChimeraBLE](https://github.com/MatthewKuKanich/ChimeraBLE) by Matthew Kukanich and the Fox Hunt of [POOM](https://github.com/The-POOM/the_poom). See [[Credits]].

## KARR car alarms

**KARR car alarms** covers the remote module of a KARR Security car alarm. Car dealers fit these modules to the cars they sell. This kind is new in 1.5.2 and is on from the start, in Drive Alerts and in Recon. Its alert says **KARR car alarm** and its tone is **Blip**, which you can change in **Settings > Alert me about**.

- A module is known by its Bluetooth name: `QT ` and eight characters for the Bluetooth model, `DR ` and eight characters for the model with Bluetooth and a cellular modem. The pattern comes from the wardriving survey in the paper "BLE Theft Auto" by researchers at UC San Diego.
- The match is on the name alone, so it is graded medium: another device could use such a name. Quartermaster only listens. It never connects to a module and never sends it anything.
- A module alerts once it has been heard twice, at least two seconds apart.
- A car lot can have dozens of them. When more than 15 new ones are heard within a minute, the kind goes quiet for five minutes, as for every kind.
- An update from an older version switches this kind on once. Switched off after that, it stays off.

## Adult devices

**Adult devices** covers connected adult toys and the remotes of LoveSpouse toys. Its alert says **ADULT DEVICE**. Until 1.4.19 this kind was called **18+**. It is off until you turn it on:

- For Drive Alerts, turn it on in **Settings > Alert me about**. Its tone is **Oo la la**, and you can pick another one. Like most kinds, it needs two sightings before it alerts.
- For Recon, turn it on in the **Watch list**. Recon plays the same tone, and alerts at the first sighting, as it does for every kind.

| What is heard | Graded as |
| --- | --- |
| The Bluetooth service that Lovense toys, and toys made from the same parts, advertise | Strong signature |
| A LoveSpouse command: the advert that the LoveSpouse phone app sends to these toys, and that radio tools such as a PortaPack with Mayhem or a Flipper Zero with BLE Spam send too | Strong signature |
| The Bluetooth service of a We-Vibe, Satisfyer, MysteryVibe or Kiiroo toy | Medium evidence |
| The maker data of a Lovense or Svakom toy | Medium evidence |
| A product name that only such a toy uses, such as a name that starts with `LVS-`, `We-Vibe` or `OhMiBod`, or names such as `The Handy` and `KEON` | Medium evidence |
| A Lovense name: `LOVE-` and then only letters and digits, such as `LOVE-Lush`, together with the serial service of Lovense toys | Medium evidence |
| A Kiiroo name that other products use too, such as `Cliona` or `Pearl 3`, together with Kiiroo's service | Medium evidence |
| A Satisfyer name, which starts with `SF` and a space, together with the maker ID of its Bluetooth chip | Medium evidence |

- LoveSpouse toys only listen. What Quartermaster hears is their remote: the phone app, or a radio tool that sends the same commands. So that alert means someone nearby is sending commands to such a toy, or trying out a tool that sends them.
- The signatures come from Dragon Detector, the Adult Toys app of Mayhem for the PortaPack, and the device list of the open source buttplug.io project. Short and common names, such as "Lush", "Pearl" or "Wand", are left out on purpose, because other products use them too. A `LOVE-` name or a Kiiroo name such as `Cliona` counts only together with the toy's own service, for the same reason.
- Quartermaster only hears the adverts these toys and remotes send to everyone nearby. It never connects to one and cannot control one.
- In Recon's **All** list, a device of a kind that is off shows its name or address, never the name of the kind.
- An alert tells you something private about a person nearby, so use it with care. The wardrive log is the same with adult devices on or off.

## How Flock cameras are found

A Flock camera is quiet most of the time, so Quartermaster uses every sign that a scan can hear.

**With Deep scan off**, a normal wardrive and Recon find a Flock camera from the Bluetooth adverts of its battery and from its own Wi-Fi network. Nothing needs to be set up.

| What is heard | Graded as |
| --- | --- |
| A Bluetooth advert with the service of a Flock accessory | Strong signature |
| A Bluetooth advert with the maker ID of Flock's batteries (Xuntong, 0x09C8), with no name or with a battery, serial number, `FS-` or Flock name | Medium evidence |
| A Bluetooth battery name: `Penguin-` and 10 digits, or `FS Ext Battery` | Medium evidence |
| A Bluetooth name of exactly 10 digits, the serial number of a battery, with no maker ID and on a random address that stays the same | Medium evidence |
| A Wi-Fi network named `Flock-` and the last six characters of its own address, the name of a camera's own access point | Medium evidence |
| A Wi-Fi network or Bluetooth device with the address prefix of Flock Safety itself (B4:1E:52) | Medium evidence |
| Only a name with "Flock" or "Penguin" in it, a 10-digit name on any other kind of address, or an address prefix that Flock shares with other makers | Weak hint |

With the default settings, medium evidence and strong signatures alert. Weak hints are saved without an alert, because fitness machines, office gear and home networks match them too.

**With Deep scan on**, all of that still works, and a spare USB adapter also hears the probe requests a camera sends while it looks for its network. A normal scan cannot hear those. This finds cameras that show no network and no Bluetooth of their own. A Dragon Detector on USB hears the probes too.

### What cannot be detected

- Flock cameras often show no network or Bluetooth signal of their own as you pass. Without Deep scan (or a Dragon Detector), they are only found when they do.
- Meta glasses and other Bluetooth devices are only seen while they send Bluetooth adverts.
- A device that sends nothing while you pass, such as a camera recording to a memory card with its radio off, cannot be seen at all.
- LoRaWAN is heard on one channel and one data rate only, so many networks are missed.
- Detection is best effort. A device may simply be quiet as you pass it.

## How Deep scan works

Normally each Wi-Fi adapter **scans**: it asks the air, channel by channel, which networks are there. With Deep scan, a spare USB adapter **listens** instead, in "monitor mode". It hears every Wi-Fi message on its channel, not only the answers to a scan. It never sends anything.

Deep scan is **off** until you turn it on in **Settings > Deep scan**. It runs during a wardrive and during Recon.

**What it needs:**

- A USB Wi-Fi adapter that can listen: MediaTek MT7921AU, MT7925U, MT7612U or MT7610U, Realtek RTL8812BU / 8822BU or RTL8811CU / 8821CU, or Atheros AR9271. The built-in Wi-Fi cannot listen.
- Usually a **second** USB adapter, or some nodes, so every band stays covered by normal scans.
- The radio helper, which the install adds. Restart the Cardputer once after the first install. Until then, Settings and the Hardware screen say "Restart the Cardputer once so the new permission applies."

**What it finds:**

- **Every network it hears goes into the log**, as the same kind of row a normal scan writes. A network found both ways still counts once.
- **Flock cameras from their probes**, even when they show no network of their own.
- **Disconnect floods (deauth)**, which can be an attack that knocks people off their Wi-Fi.
- **Drones over Wi-Fi.** Drones that send Remote ID in Wi-Fi beacons or Wi-Fi NAN frames are heard, with their ID and position, in Recon and Drive Alerts.
- **More evidence for evil twins.** The evil twin check runs on every normal sweep. Deep scan adds evidence to such an alert. On its own, it never alerts.

**Which adapter listens:** never the built-in Wi-Fi, never an adapter that is connected to a network, and never the only adapter that can scan 6 GHz. Every band of the listening adapter must still be covered. For example, with an ALFA AWUS036AXM and a second USB adapter, the second one listens and the ALFA keeps 2.4, 5 and 6 GHz. With only the ALFA, Deep scan is not available, and everything scans as before.

**All adapters listen:** with **Auto** (the default), **Monitor adapter** on **Auto**, and two or more USB adapters that can listen, Quartermaster keeps the fewest adapters scanning normally that still cover every band. Every other USB adapter listens on its own share of the channels. At the start of a drive, at most 3 adapters listen. Later the limit can rise to 6. **Off** keeps one listening adapter.

**Listen pattern:** **Balanced** listens on channels 11, 6 and 1 for 250 ms each, then the other 2.4 GHz channels by how busy they are, then the busy 5 GHz channels. **Flock first** stays on 11, 6 and 1, with a pass over the other 2.4 GHz channels every fourth round.

While it listens, the wardrive screen shows **DEEP**, and the Hardware screen marks the listening adapter **MON**. When Deep scan cannot run, a **DEEP** line on the Hardware screen says why, for example "Needs a second USB adapter; X keeps 6 GHz". If the processor gets too busy on a crowded street, listening adapters go back to normal scans one at a time.

More detail: [Deep scan and the radio helper](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/deep-scan.md)

## Power guard

The Cardputer runs on its battery, and its USB port can only give about 1 A (1,000 mA). Many Wi-Fi adapters take much more than they tell Linux. When everything together asks for more than the port gives, devices drop off, and the GPS can drop off with them.

**Power guard** is **on** by default (**Settings > Power guard**). When power is fine, it changes nothing: every adapter scans and the logs are the same. During a wardrive it:

1. **Starts radios one by one.** When two or more power-hungry devices (USB Wi-Fi adapters, the RTL-SDR stick, nodes) take power from the Cardputer's port or an unpowered hub, they start about 1.5 seconds apart, so their start-up peaks do not add up.
2. **Watches for trouble**, such as a device restarting, an adapter that goes away and comes back, a hub dropping off, the system's under-voltage alarm, or sharp dips in battery voltage. Unplugging something by hand does not count.
3. **Eases the extra adapters, step by step, only while trouble lasts.** First it undoes Radio tuning on them, then it spaces out their scans, then it pauses the adapter whose bands the others cover best. The GPS, the built-in Wi-Fi and the nodes are never touched. The adapter that keeps 6 GHz is not paused while another can be.
4. **Tries again.** After a few minutes of steady power, it tries a paused adapter once more. If trouble comes back, that adapter stays paused while it is plugged in. Unplug it, or move it to a powered hub, and it scans again.
5. **Resets a stuck adapter.** If an adapter that worked earlier stops working, the radio helper resets its USB port, up to 3 times, after 10, 30 and 90 seconds. This only happens while Deep scan, Direct scans or Radio tuning is on, and only for the 7 adapters that can listen. After that, the Hardware screen says "X needs power".

The wardrive screen tells you once with a short pop-up, such as "X paused: not enough USB power". While an adapter is paused, an amber line stays on the wardrive screen: "X paused to save USB power. Use a powered hub."

Power guard never changes the country and never adds a node. A paused adapter still draws a little power while plugged in. For many adapters, the real fix is a **powered USB hub** that can give 3 to 4 A. If your powered hub says it has no power of its own, set **Settings > USB hub power** to **Hub has power**.

More detail: [Power and USB hubs](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/power.md)

## On a DIY Pi

The Settings screen on a Pi shows one setting at a time. At the top is its section, such as **SCANNING**. Under it are the setting, its value and a line about it.

1. Move the joystick up and down to go from setting to setting.
2. Move it left or right to step through the choices.
3. Press **OK** (the joystick or **K1**) to open a list of choices when there are more than two.

During a wardrive, a setting that cannot be changed says "Stop the wardrive to change this." During Recon, the Deep scan settings say "Stop Recon to change this."

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/128/settings.png" width="256" alt="Settings on the 1.44inch HAT: the Wi-Fi adapters setting in the SCANNING section"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/240/settings.png" width="240" alt="Settings on the 1.3inch HAT: the Wi-Fi adapters setting in the SCANNING section"> |

What is different on a Pi:

- **LoRa mesh** and **Cap and Grove power** are not there, and **GPS source** has no **Cap / Grove** choice. They are for the Cap LoRa-1262 and the Grove port of the CardputerZero.
- **Alert me about** has no **LoRaWAN networks**, because LoRaWAN needs the cap. It lists 20 kinds, and 4 of them are on by default.
- **Country** sets the Wi-Fi channels that nodes use and that Deep scan listens on. There is no LoRa band. It does not change the Pi's own Wi-Fi country.
- **Send logs** on **Automatic** sends finished logs whenever the Pi is online.
- **Check for updates** asks GitHub for a newer Pi release. It does not ask the AppStore.
- **Keys** is the setting before **About**. **OK** opens the Keys screen. From the first setting, move the joystick up twice to reach it. See [Where Keys is on a Pi](/valleytechsolutions/Quartermaster/wiki/Logs-and-uploads#where-keys-is-on-a-pi) in Logs and uploads.
- **About** is the last setting. **OK** opens it. On that screen, holding **K3** offers **Tips**.
- **Theme** changes the colors of the square screens too.
- The lists, such as **Ignored networks**, **My alerts** and **Alert me about**, show the CardputerZero layout. Their letter keys are in the **K3** list, such as **Add** and **Remove**.
- The HATs have no speaker. Alert tones play on the Pi's default sound output, if there is one. Alerts always show on the screen.
- An alert shows as a box with a short line, such as "Flock camera", at the bottom of the screen. **Settings > Alert position** can put it at the top.
- Deep scan works the same way. On a ready SD card image, no restart is needed for the radio helper.

| On the CardputerZero | On a DIY Pi |
| --- | --- |
| **Del** while a banner shows | Hold **K3**, then **Dismiss alert** |
| **Q** while a banner shows | Hold **K3**, then **Quiet 10 min** |
| **Q** on the wardrive screen during a quiet time | Hold **K3**, then **End quiet** |
| **A** on the wardrive screen | Hold **K3**, then **Alerts** |
| **N** on an alert's details screen | Hold **K3**, then **No alerts** |
| **Z** / **C** in **Alert me about** | Move the joystick left or right |
| **P**, **T** and **D** in **Alert me about** | Hold **K3**, then **Play**, **Mute** or **Defaults** |
| **A** and **D** in **My alerts** | Hold **K3**, then **Add** or **Remove** |
| **D** in **No alerts for** | Hold **K3**, then **Remove** |
| **R** on the menu | Choose **Recon** and press **OK** |
| **Space** in Recon | Hold **K3**, then **Start** or **Stop** |
| **T** in Recon, before starting | Hold **K3**, then **Watch list**. In the watch list, holding **K3** offers **All on**. |
| **A** in Recon | Hold **K3**, then **All** or **Flagged** |
| **S** in Recon | Hold **K3**, then the sort, such as **Threat** |
| **R** in the signal finder | Hold **K3**, then **Reset peak** |

Recon, the alert list and the alert settings lists show the CardputerZero layout on a Pi. Hold **K3** and choose **Pan details** to look across them.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/128/alert.png" width="256" alt="A wardrive on the 1.44inch HAT with an alert box that says Flock camera"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.9/docs/screens/diy/240/alert.png" width="240" alt="A wardrive on the 1.3inch HAT with an alert box that says Flock camera"> |

## Draft GPIO adapter settings

Version 1.5.4 adds CardputerZero-only **Top board**, **Adapter module** and **Top board status** settings. These board profiles are experimental and opt-in. Standard keeps the existing connector behavior. BabelFin and CardConverter V2 reserve the shared pins, start with power off and pause top USB, LoRa-cap probing and Cap/Grove GPS. The C5 Node module option uses Quartermaster Node firmware at 921600 baud after deliberate power-on; None leaves module data disabled. Saved choices take effect next launch, and hardware is changed with the Cardputer powered off.

See [[BabelFin settings and bench checks|BabelFin]] for the C5 firmware choice, USB first-install steps, manual power controls and physical acceptance procedure. Marauder is a different protocol. The Standard profile retains the existing connector behavior.

## PALPack and Waveshare settings

These settings are included in 1.5.4. Expansion-board profiles remain experimental and require physical qualification.

| Setting | Platform | Behaviour |
| --- | --- | --- |
| Top board > PALPack | CardputerZero only | USB C5 scanner plus gated GPIO GPS; manual host power; applies next launch |
| Display rotation | The two Waveshare DIY profiles only | 0/90/180/270 degrees; rotates HAT joystick directions with the view |
| Expansion board > HG HAT | Waveshare DIY on Raspberry Pi Zero 2 W only | Battery and board status after I2C setup; existing USB GPS and radio discovery |

**Standard** remains the CardputerZero default; **None** and **0 degrees** remain the DIY defaults.
See [[PALPack]] for its jumper and USB/header power requirements, [[Waveshare rotation|Waveshare-display-rotation]]
for controls, and [[HG HAT|HG-HAT]] for GPS, I2C, RTC, USB mode and battery limits.

## More detail

The project's own pages: [Settings](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/settings.md) · [Drive Alerts and Recon](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/alerts.md) · [Deep scan](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/deep-scan.md) · [Power and USB hubs](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.9/docs/guide/power.md)

See also [[First drive and controls|First-drive-and-controls]] · [[Logs and uploads|Logs-and-uploads]] · [[Troubleshooting]]
