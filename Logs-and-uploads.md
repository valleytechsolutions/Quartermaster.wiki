A drive saves under `~/quartermaster/logs/` in the home directory of the user running Quartermaster. On a DIY Pi with automatic startup, this is the user named in the service. **Logs** lists recordings and upload results. A GPS fix and usable time are required for WiGLE rows.

| File | Contents and destination |
| --- | --- |
| `*.wigle.csv` | Geotagged Wi-Fi and Bluetooth observations in WigleWifi-1.6 format. Eligible for WiGLE, WDGWars and Wardrift. |
| `*.summary.csv` | One row per device with names, signal extremes, times, and positions for local review. |
| `*.aircraft.json.gz` and `*.aircraft.csv` | Aircraft observations and a readable summary. WDGWars and Wardrift accept the aircraft data. |
| `*.mesh.json.gz` and `*.mesh.csv` | Mesh observations and a readable summary, from supported Cardputer LoRa hardware. WDGWars uses nodes reporting a position; Wardrift can accept additional nodes. |
| `~/quartermaster/recon/*.jsonl` | Separate local findings from Recon and drive alerts. |

WiGLE files split at about 8 MB. With the default logging mode, Quartermaster collects candidate observations during the drive and finishes the strongest/weakest rows when it closes the file. After an interrupted drive, open Quartermaster again to let it recover pending logs.

## Configure upload keys

1. Obtain the credentials from the destination you use. WiGLE needs both the **API Name** and **API Token** from **Account → Show My Token**. WDGWars provides an API key under **Profile**. Wardrift provides keys under **Dashboard → API Keys**. [WiGLE](https://wigle.net) · [WDGWars](https://wdgwars.pl) · [Wardrift](https://wardrift.net)
2. Connect your phone or computer to the same local network as Quartermaster. On the device choose **Keys**, then the phone setup option. Scan the QR code or open the displayed address and enter the PIN.
3. Enter the credentials and save. The page closes when you leave the setup screen. You can also enter keys using the device or a USB keyboard. Each upload destination has its own credentials.
4. Choose **Settings → Send logs** for automatic uploads when online or **Only when asked**. Open **Uploads** or a file’s details in **Logs** to check which destination accepted it or to investigate a rejection.

## Copy or back up files

Open the phone setup page and download a log, or copy files over SFTP using your normal account. Before replacing or rewriting an SD card, back up `~/quartermaster/` for observations and `~/.config/quartermaster/` for settings if you want to restore them. That configuration directory includes `accounts.json`, which can contain private upload credentials. Keep that file out of shared logs and support attachments.

The project describes each export and retention option in its format reference. [Logs reference](https://github.com/valleytechsolutions/Quartermaster#logs)
