Every wardrive is saved as a file on the device. Quartermaster can send it to three sites by itself: **WiGLE**, **WDGWars** and **Wardrift**. Use any one of them, or all three. This page explains the files, the **Logs** and **Uploads** screens, how to add your upload keys from a phone, and how to copy and back up your files. It is written for the CardputerZero first. The last part, **On a DIY Pi**, covers the Raspberry Pi.

## Queued uploads and history recovery in 1.5.8

**Queued / processing / pending** means WDGWars has accepted a job but has not confirmed completion. One Upload press now follows that job with bounded status checks even with **Only when asked** selected. It keeps the job ID instead of posting the queued file again. Checks can pause for connection failures, refused credentials or the manual polling limit; **Upload** then resumes the same job.

The detailed [[Uploads]] page explains the polling schedule, partial mesh receipts, aircraft batches and **Upload history needs review**. A general Upload action does not clear review holds. Check the affected file on the service before explicitly retrying it from its details; original recordings remain on the device.

## Where your files are

| What | Where |
| --- | --- |
| Logs, Recon and Drive Alert files, aircraft captures | The `quartermaster` folder in your home folder: `~/quartermaster` |
| Your settings, upload keys and what [Stats](/valleytechsolutions/Quartermaster/wiki/Stats) read last | `~/.config/quartermaster` |

Removing the app keeps all of them.

## What each file is

`<date>-<time>` is when the file starts, such as `20261118-110643`.

| File | What it is |
| --- | --- |
| `logs/quartermaster_<date>-<time>.wigle.csv` | The wardrive, in the WiGLE format (WigleWifi-1.6). This is what goes to WiGLE, WDGWars and Wardrift. |
| `logs/quartermaster_<date>-<time>.summary.csv` | One line per device: name, security, channel, first and last seen, and the strongest and weakest sighting with position and time. For you. It is not uploaded. |
| `logs/quartermaster_<date>-<time>.aircraft.json.gz` | The aircraft of the wardrive, for WDGWars and Wardrift. Needs a supported aircraft receiver; RTL-SDR is the default and HackRF is experimental. |
| `logs/quartermaster_<date>-<time>.aircraft.csv` | One line per aircraft, for you. |
| `logs/quartermaster_<date>-<time>.mesh.json.gz` | The Meshtastic and MeshCore nodes of the wardrive, for WDGWars and Wardrift. Needs a supported CardputerZero LoRa receiver. |
| `logs/quartermaster_<date>-<time>.mesh.csv` | One line per mesh node, for you. |
| `aircraft/quartermaster_<date>-<time>.track.csv` | A capture from the aircraft viewer: one line per position heard. Never uploaded. |
| `aircraft/quartermaster_<date>-<time>.frames.avr` | The raw Mode S frames of that capture. Never uploaded. |
| `recon/recon_<date>-<time>.jsonl` | What Recon flagged. |
| `recon/drive_<date>-<time>.jsonl` | What Drive Alerts found during a wardrive, alerted or not. Never uploaded. |
| `uploads.json` | Which site already has which file. |
| `errors.log` | The reason, when something goes wrong. Attach it when you report a problem. |

The settings folder, `~/.config/quartermaster`, holds:

| File | What it is |
| --- | --- |
| `config.json` | Your settings. |
| `accounts.json` | Your upload keys. Only your user can read it. |
| `stats.json` | What [[Stats]] read last from each site, one number a day for the growth, and your Wardrift sign-in. Never your password. Only your user can read it. |
| `logos` | The WiGLE and WDGWars logos that Stats read from the two sites. |

For save failures, interrupted AIR/MESH recordings and large log details, see [[Recording recovery|Recording-recovery]]. Completed drives can also include a [[performance report|Performance-and-diagnostics]].

## How the WiGLE log is made

- **Two rows per device.** By default each device gets at most two rows: its **strongest** sighting (the closest pass) and its **weakest** (the far edge of its range), each with its own position and time. A very weak sighting (below -92 dBm), or one whose position is less sure than 25 m, is not used as the far edge. With **Settings > Rows per device** on **Full track**, more rows are added as you move. See [[Settings and alerts|Settings-and-alerts]].
- **Only with a good GPS fix.** Every row needs a fresh GPS fix and a set clock, so WiGLE accepts every row. Nothing is logged before the first fix.
- **Where it was heard.** Each Wi-Fi network is logged at the place and time the adapter last heard it, not where its sweep ended. Everything an adapter heard since its results were last read goes into the log, up to 25 seconds back. See [How fast an adapter scans](/valleytechsolutions/Quartermaster/wiki/Radios-and-nodes#how-fast-an-adapter-scans).
- **Split at 8 MB.** A long drive is split into parts of 8 MB, so every site accepts it. Each new part is a new file, named after the time of its first row. A `-1`, `-2` and so on is only added when that name is already taken.
- **Saved when you stop.** Until the wardrive stops, the rows wait in a hidden file next to the log. Files in `logs` whose name starts with a dot are wardrives still being written. While the wardrive runs, **Logs** marks its log **REC**. The finished log goes to the upload sites once the wardrive stops.
- **Safe after a crash.** After a crash or a power cut, Quartermaster finishes that log the next time it opens, and says "Finished the log of your last wardrive."
- **Very long drives.** Quartermaster keeps at most 25,000 devices in memory, or 35,000 with **Full track**. Then a device that has not been heard for 2 minutes is let go. It stays in the log and the summary. If it is heard again later, it counts as a new device, so the counters and the summary can list it twice.

Every log starts with a line that names the app and the device, such as `WigleWifi-1.6,appRelease=Quartermaster 1.5.8,model=CardputerZero,...`.

## The Logs screen

Press **L** on the menu.

![The Logs screen: six logs, each with a dot for WiGLE, WDGWars and Wardrift](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/logs.png)

Each saved log shows its date and size, and one mark per upload site (**WiGLE**, **WDG**, **DRIFT**):

| Mark | Meaning |
| --- | --- |
| Green dot | Sent |
| Amber ring | Waiting to be sent |
| Red dot | Refused. Open the log to see why. |
| Dash | This file is not for that site. Aircraft and mesh files never go to WiGLE. |
| Thin empty ring | No key saved for that site |

**AIR** marks an aircraft file, **MESH** a mesh file, and **REC** the log being written now.

| Key | What it does |
| --- | --- |
| **OK** | Open the log's details |
| **U** | Upload now |
| **Tab** | Filter All, Wi-Fi / BT, Aircraft or Mesh |
| **S** | Open upload Sites |
| **Esc** | Back |

In a log's details you see the file name, its size, its rows and what each site did with it.

| Key, in a log | What it does |
| --- | --- |
| **U** | Upload it again |
| **D** | Delete it. Its summary file is deleted with it. |

![A log's details: WiGLE and WDGWars have it, and no Wardrift key is saved](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/log-detail.png)

To end a wardrive and keep none of it, choose **Stop, don't save** when you stop it. See [[First drive and controls|First-drive-and-controls]].

## What goes where

| What | WiGLE | WDGWars | Wardrift |
| --- | --- | --- | --- |
| Wi-Fi and Bluetooth logs | Yes | Yes | Yes |
| Aircraft | No | Yes | Yes |
| Mesh nodes | No | Yes | Yes |

- **WDGWars** gets each mesh node at the position the node gives out about itself. Nodes that give no position are not sent.
- **Wardrift** gets every mesh node, with its position when it gives one. Wardrift only gives points for aircraft heard in the last 3 days, so keep uploads on. Wardrift does not take files over 10 MB.

## Find aircraft and mesh uploads

Quartermaster **1.5.6** adds direct links to saved radio logs on CardputerZero and the Waveshare DIY profiles.

1. Record a normal wardrive or a LoRa-only wardrive. Wait for a usable GPS fix and decoded aircraft or mesh nodes, then choose **Stop + save**.
2. Open **Logs** and press **Tab** to cycle **All**, **Wi-Fi / BT**, **Aircraft** and **Mesh**. On Waveshare DIY, choose **Type** from the K3 actions menu.
3. From the aircraft list or **Local Captures**, **U** opens the saved **Aircraft logs**. Local Captures holds separate track/frame files; opening uploads does not convert or send those raw captures.
4. In **Radio > LoRa**, choose **Saved mesh logs**. **U** also opens them from the live nodes, chat or packet screen.
5. Open a saved log to read its result for each service. **U** requests an upload. Aircraft and mesh require a WDGWars or Wardrift key; a WiGLE key does not enable those destinations.

If the filtered list is empty, viewing aircraft or decoded packets alone is not enough. A wardrive must have recorded data after its first usable GPS fix and finished saving. Check the saved-drive summary and any storage warning. AIR/MESH files can exist without a Wi-Fi CSV, and are retained after uploading.

Mesh uploads contain identified node observations, not chat text or arbitrary raw packets. **WDGWars needs the node's own advertised position**; the receiver's GPS is not substituted. Wardrift can receive valid node identities without an advertised position. LoRaWAN/operator detections are separate alerts, not mesh-node uploads.

An accepted receipt confirms delivery to the service, not points. Wardrift mesh results distinguish confirmed nodes from accepted telemetry reports: discovery-only uploads can correctly show zero reports. Aircraft receipts distinguish accepted records from credited aircraft; a confirmed upload can earn zero new credits. Empty or malformed successful HTTP replies remain unconfirmed and retry; explicit refusals remain visible. Check the site's corresponding records when validating a fresh upload.

When WDGWars queues an import, its job ID stays with the saved log. Quartermaster checks that job on later upload passes, including after reopening the app, instead of resending the file. The log stays pending while processing is unconfirmed. Completed processing and import failures are reported separately; completed processing can still import zero new records. Original files remain on the device.

Aircraft use WDGWars' signed aircraft API and Wardrift's aircraft gzip format. WDGWars receives the aircraft's own position and recorded observation time, never the receiver's location or the time the upload was sent. Aircraft without a usable position/time cannot be submitted to that service. A partial receipt shows how many records remain unconfirmed; it does not mark the whole file as delivered.

## Get your upload keys

Each site gives you a key on its own website. Uploads never need your password. Only [[Stats]] asks for one, once, to sign in to your Wardrift account. The password is never saved. The WiGLE and WDGWars keys also read your numbers for Stats.

| Site | Where to find the key |
| --- | --- |
| [WiGLE](https://wigle.net) | Your account page, then **Show My Token**. You need both the **API Name** and the **API Token**. On the phone setup page, you can paste the "Encoded for use" line instead. |
| [WDGWars](https://wdgwars.pl) | Your profile, then **Generate API key**. |
| [Wardrift](https://wardrift.net) | Your dashboard, then **API Keys**. Create a key for a wardriving device. |

## Where Keys is

**Keys** is in **Settings**, the line above **About**. From the menu, press **S**, then move up twice with **F**. The list goes round to its end, so the second step lands on **Keys**. Press **OK**. The line shows how many of the 3 sites have a key, such as "2 of 3 set".

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/settings-keys.png" width="320" alt="The end of Settings: Check for updates, then Keys with 2 of 3 set, then About">
</p>

Two screens have a shortcut. **K** opens Keys from the summary of a wardrive and from the **Uploads** screen. **K** no longer does anything on the menu.

Before 1.4.17, Keys was a tile on the menu, with the key **K**. Its place on the menu now belongs to [[Stats]].

## Add keys from your phone or computer (easiest)

1. Join the Cardputer to Wi-Fi in the CardputerZero settings. Your phone or computer must be on the **same** Wi-Fi.
2. Open **Settings > Keys**.
3. Press **OK** on the first row, **Set up from a phone or PC**.
4. Scan the QR code with your phone. The link in the code already holds the PIN, so the page fills it in by itself.
5. Or type the address on the screen into a browser on your computer, then enter the 6-digit PIN shown on the Cardputer.
6. Paste your keys and press **Save keys**. The Cardputer says "Keys saved from the setup page".

![The phone setup screen: a QR code, the address and the PIN](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/phone-setup.png)

Good to know:

- The page only exists while that screen is open. It closes when you leave the screen.
- A new PIN is made each time. After 5 wrong PINs the page locks. Close the screen and open it again for a new PIN.
- The page never shows a saved key in full, only its last four characters. Leave a box empty to keep the key that is already saved.
- The page uses plain HTTP on your local network, protected by the PIN. Only open it on a network you trust.
- If the screen says **Not on a network**, join Wi-Fi in the CardputerZero settings first. The screen updates by itself.

The page also lets you:

- download your WiGLE logs and their summaries (tap a log),
- paste a list of networks to leave out of your logs. This is the same list as **Settings > Ignored networks**.

## Add keys on the Cardputer

1. Open **Settings > Keys**.
2. Move to a key: **WiGLE API name**, **WiGLE API token**, **WDGWars API key** or **Wardrift API key**.
3. Press **OK** and type the key. In a text box, **Sym** and a key type the symbol printed on that key, and **Tab** opens a list of every symbol.
4. Press **OK** to save. Quartermaster checks the key right away.

| Key on the Keys screen | What it does |
| --- | --- |
| **OK** | Type the key |
| **T** | Test it with the site. Nothing is uploaded. |
| **D** | Remove it. Offered only for a key that is saved. |

For WiGLE, add both the API name and the API token. Keys are stored in `~/.config/quartermaster/accounts.json`, a file only your user can read.

![The Keys screen: phone setup, then the WiGLE, WDGWars and Wardrift keys](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/keys.png)

## When logs are sent

**Settings > Send logs** decides when logs go out:

- **Automatic** (the default): finished logs are sent whenever the Cardputer is online. A wardrive's log is sent once you stop the wardrive. On a very long drive, a finished 8 MB part may be sent while you still drive.
- **Only when asked**: press **U** on the **Logs** screen, or **OK** on the **Uploads** screen.

If a site cannot be reached, Quartermaster tries again later, waiting longer each time: 1, 2, 5, 10 and 15 minutes.

## The Uploads screen

On current releases, open **Logs** (**L**), then press **S** for **Sites**. Up to 1.4.23, **U** opened **Uploads** from the menu. The top line says how things stand, for example "Every log has been sent", "2 uploads waiting" or "Add a key to start uploading". Each site shows:

- **NO KEY**, **KEY SAVED** or **KEY REFUSED**,
- how many files were sent, are waiting, or were refused,
- the last thing that happened.

| Key | What it does |
| --- | --- |
| **OK** | Upload now |
| **T** | Test your keys |
| **K** | Go to **Keys** |

![The Uploads screen for WiGLE, WDGWars and Wardrift](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/uploads.png)

To see what each site did with one file, open the log on the **Logs** screen. Press **U** there to send it again.

### Common upload messages

| Message | Meaning |
| --- | --- |
| No internet connection | The Cardputer is offline. It tries again later. |
| The clock is not set yet. Will try again | The certificate date check failed. [Check the system clock and retry](#wigle-clock-error). |
| Secure connection failed. Will try again | The secure connection to the site could not be made. Check the date and time of the Cardputer, and the Wi-Fi you are on. It tries again later. |
| No answer in time. Will try again | The site was too slow to answer. It tries again later. |
| Connection problem: the site closed the connection | The site, or the network on the way, ended the connection. It tries again later. "Connection problem: the answer could not be read" means the same for an answer that came only in part or made no sense. |
| WiGLE did not accept the name and token | Check your WiGLE API name and token under **Settings > Keys**. |
| WiGLE already had it / Wardrift already had it | Nothing to do. It counts as sent. |
| Too large for Wardrift (10 MB limit) | Wardrift does not take files this large. |
| Nothing to send. No node gave its own position | A mesh file with nothing WDGWars can take. |
| Wardrift takes mesh nodes only from a node key | Wardrift refused mesh nodes with this kind of key. |
| Wardrift is busy with another upload. Will try again | It retries by itself. |

Since 1.4.17, a connection that fails says what happened in plain words, as above. [[Stats]] uses the same words when it cannot reach a site, without "Will try again".

## WiGLE clock error

If a saved log stays orange (**Waiting**), open **Settings > Keys**, highlight the saved WiGLE key and press **T**. If the test says **“The clock is not set yet. Will try again”**, check the device date before changing the key. HTTPS checks certificate dates against the system clock. A GPS timestamp in a log can be correct while that clock is wrong.

1. Save and stop any recording. Connect the device to the internet.
2. Compare the device date and time with a trusted clock. On the stock CardputerZero, check **Settings > Date & Time > Network Time** in the launcher. Turn it on if it is off. In PuTTY or another SSH terminal, run `timedatectl status` to check the clock and synchronization.
3. If network time is inactive, this command enables the installed time service and checks its progress after 15 seconds.

   ```sh
   sudo timedatectl set-ntp true && sleep 15 && timedatectl status
   ```

4. Look for the correct date and time, **System clock synchronized: yes** and **NTP service: active**. If it still says **no**, wait a minute and run `timedatectl status` again. If it stays unsynchronized, check the internet connection and the OS time service.
5. Test the saved WiGLE key again. Open **Logs** (**L**). If the file is still waiting, press **U** once to upload. Press **S** for **Sites** or open the log to confirm WiGLE received it. On a Waveshare Pi, hold **K3** in Logs for **Upload now** or **Sites**.

A certificate-date failure leaves the log queued. If the date is correct and the same error persists, the site's certificate may be out of date. Keep certificate verification on. Report the exact message and app version without sharing keys or logs.

## Copy and back up your files

**Copy a log to your phone or computer:**

- Open the phone setup page (see above) and tap a log to download it. The page lists your 60 newest WiGLE logs, with their summaries.
- Or use SFTP (file transfer over SSH) from a computer, and copy the `~/quartermaster/logs` folder.

**Back up everything:** copy these folders to a computer.

| Folder | What is in it |
| --- | --- |
| `~/quartermaster/logs` | Your saved drives |
| `~/quartermaster/recon` | Your Recon and Drive Alert logs |
| `~/quartermaster/aircraft` | Your aircraft captures |
| `~/.config/quartermaster` | Your settings (`config.json`), upload keys (`accounts.json`) and what Stats read last (`stats.json`) |

Do this before you write a new system image to the card, because that erases it. See [[CardputerZero installation|CardputerZero-installation]].

`accounts.json` holds your private upload keys, and `stats.json` your Wardrift sign-in. Keep them to yourself, and never attach them to a problem report.

## On a DIY Pi

### Where the files are on a Pi

**On a ready SD card image,** Quartermaster runs under its own account, `_quartermaster`, not under your login. So its files are here:

| What | Where on a ready image |
| --- | --- |
| Logs, Recon and Drive Alert files, aircraft captures, `uploads.json` and `errors.log` | `/var/lib/quartermaster/quartermaster` |
| Your settings, your upload keys and what Stats read last | `/var/lib/quartermaster/.config/quartermaster` |

Your login has a link called `quartermaster` in its home folder. So `~/quartermaster/logs`, `~/quartermaster/recon` and `~/quartermaster/aircraft` are the folders above, and your login can read the files in them. The settings, the keys and `errors.log` can only be read with `sudo`, for example `sudo cat ~/quartermaster/errors.log`.

**After a manual install,** Quartermaster runs under your own login, and its files are in your home folder, as on the CardputerZero.

A Pi makes no mesh files, because it has no Cap LoRa-1262. The first line of each WiGLE log names the Pi, such as "Raspberry Pi Zero 2 W Rev 1.0", with the size of the HAT's screen.

### Wi-Fi on a Pi

The Pi uses the Wi-Fi network you entered in Raspberry Pi Imager. To join another network, such as your phone's hotspot, log in to the Pi and run `sudo nmtui`. A Zero W, Zero 2 W or 3B can only join a 2.4 GHz network. See [[DIY Raspberry Pi|DIY-Raspberry-Pi]] for how to log in.

### Where Keys is on a Pi

Open **Settings**, move the joystick up twice to **Keys** and press **OK**. On the **Uploads** screen, holding **K3** offers **Keys** too. Before 1.4.17, **Keys** was an item of the menu list. Its place there now belongs to [[Stats]].

### Add keys from your phone on a Pi

1. Open **Settings > Keys**.
2. Press **OK** on **Phone / PC setup**. The screen shows a QR code with the PIN under it.
3. Scan the code with your phone, which must be on the same network as the Pi. The page opens straight away.
4. On a computer, hold **K3** and choose **Address and PIN**. Type the address into a browser, then the PIN.
5. Paste your keys and press **Save keys**. The screen says **Keys saved**.
6. Press **K2** to close the screen. The page closes with it. While the address and PIN show, the first **K2** goes back to the QR code, so press **K2** twice.

While the Pi is not on a network, the screen says "Connect the Pi and phone to the same network." After 5 wrong PINs it says "Locked. Reopen setup."

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/128/keys.png" width="256" alt="Keys on the 1.44inch HAT: Phone / PC setup, then the WiGLE, WDGWars and Wardrift keys"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/240/keys.png" width="240" alt="Keys on the 1.3inch HAT: Phone / PC setup, then the WiGLE, WDGWars and Wardrift keys"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/128/phone-setup.png" width="256" alt="The phone setup screen on the 1.44inch HAT: a QR code with the PIN under it"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/240/phone-setup.png" width="240" alt="The phone setup screen on the 1.3inch HAT: a QR code with the PIN under it"> |

### Type keys on a Pi

1. In **Keys**, move to a key and press **OK**.
2. Hold **K3** for the keyboard on the screen, or type on a USB keyboard. What you type shows as dots.
3. Press **✓** on the keyboard to save.

On a key, holding **K3** offers **Test**, and **Remove** for a key that is saved. Under the list you see whether that key is saved, or **Not set**, and what its last test said. The **Keys** line in **Settings** says how many of the 3 sites have a key, such as **1 of 3 set**.

### Logs and Uploads on a Pi

- **Logs** lists your logs by date, newest first. The line under the list shows the size of the log you are on, with **REC** for the log being written now and **AIR** for an aircraft file. It also says **refused** when a site refused that log, or **waiting** when an upload is still to go. Holding **K3** offers **Upload now**.
- The upload marks of each site are only on the CardputerZero layout. To see them, hold **K3** and choose **Pan details**.
- **OK** opens a log. There, holding **K3** offers **Upload again** and **Delete**.
- **Uploads** shows the CardputerZero layout. **OK** uploads now, and holding **K3** offers **Test keys** and **Keys**.
- After a wardrive, when **Settings > Send logs** is on **Only when asked**, the summary says "Automatic uploads are off. Open Uploads to send it." When no site that takes the log has a key, it says "Add your upload keys under Settings > Keys."

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/128/logs.png" width="256" alt="The Logs screen on the 1.44inch HAT: saved logs by date, and the size of the one picked"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.8/docs/screens/diy/240/logs.png" width="240" alt="The Logs screen on the 1.3inch HAT: saved logs by date, and the size of the one picked"> |

### Copy files off a Pi

The easiest way is the phone setup page, as on the CardputerZero. It needs only the PIN on the screen, not the Pi's password.

To copy everything, use `scp` from your computer. Type these on your **computer**, not on the Pi. If your window is logged in to the Pi, type `exit` first.

```sh
scp -r pi@quartermaster.local:quartermaster/logs .
scp -r pi@quartermaster.local:quartermaster/recon .
scp -r pi@quartermaster.local:quartermaster/aircraft .
```

- Type the Pi's password when asked. The default login is user `pi` with password `pi`.
- If you set your own user in Raspberry Pi Imager, type it in place of `pi`.
- If `quartermaster.local` is not found, use the Pi's address from your router, such as `192.168.1.23`.
- The dot at the end means "the folder this window is in". On Windows that is normally `C:\Users\<your name>`. On a Mac it is normally your home folder.

**Before you flash the card again,** copy all three folders, because flashing erases the card. Your settings, your upload keys and the Wardrift sign-in of Stats are erased too, so set them again after flashing. On a card that was flashed with an image older than 1.2.9, your login cannot read `recon` and `aircraft` yet. Log in first and run `sudo chmod -R g+rX ~/quartermaster/recon ~/quartermaster/aircraft` on the Pi. If the Pi says one of them does not exist, there is nothing in it to copy.

## More detail

The project's own pages: [Uploads](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.8/docs/guide/uploads.md) · [Files and logs](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.8/docs/guide/files.md) · [Stats](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.8/docs/guide/stats.md)

See also [[First drive and controls|First-drive-and-controls]] · [[Settings and alerts|Settings-and-alerts]] · [[Stats]] · [[Troubleshooting]]

## Clock recovery in 1.5.5

On CardputerZero, **Settings > System clock** shows network-time health and a discrepancy with fresh GPS time. Stop recording before confirming **Enable**. Wait for synchronization before retrying a saved log. [[Clock and upload recovery|Clock-and-upload-recovery]] gives the complete steps and the terminal fallback.
