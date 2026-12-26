This page is for the M5Stack CardputerZero. If your CardputerZero opens to its home screen, install Quartermaster as an app. Writing a system image is only for a blank card, a new CardputerZero-Lite, or a system you want to restore.

Building a Raspberry Pi handheld instead? The DIY version is installed another way. See [[DIY Raspberry Pi|DIY-Raspberry-Pi]].

This wiki covers Quartermaster 1.5.13. [Check your version](#check-your-version-and-updates) after installing. The official stock listing is **WARD**; the [GitHub release](https://github.com/valleytechsolutions/Quartermaster/releases/tag/v1.5.13) provides the CardputerZero 1.5.13 package and checksums. See [release availability and validation](Release-1.5.13) for stock and Gh0st OS catalog status.

## Install from the AppStore (easiest)

1. Connect the CardputerZero to Wi-Fi.
2. Open the **AppStore** app from the home screen.
3. Search for **Quartermaster**, or enter the share code **WARD**.
4. Install it.
5. Restart the CardputerZero once. See [After the first install](#after-the-first-install-restart-once).

**To update later,** open the **AppStore** app again. It lists the apps that have a newer version. Press **7** to update them.

**"Not found" (404) right after a new release.** This has been seen when a new version had just come out. Wait a few minutes and try again. This message comes from the AppStore, not from Quartermaster.

## Install or update with one command

New versions reach GitHub first, and the AppStore after a review. To get the newest version now:

1. Connect the CardputerZero to Wi-Fi.
2. Open a terminal on the CardputerZero, or connect to it with SSH from another computer.
3. Paste this command and press **Enter**. Type your password if it asks for it.

```sh
(cd "$(mktemp -d)" && chmod 755 . && wget -q https://github.com/valleytechsolutions/Quartermaster/releases/download/v1.5.13/quartermaster.deb https://github.com/valleytechsolutions/Quartermaster/releases/download/v1.5.13/SHA256SUMS && sha256sum --check --ignore-missing SHA256SUMS && sudo apt install -y --no-remove "$PWD/quartermaster.deb")
```

The same command also updates Quartermaster.

This command is only for the CardputerZero. It downloads the CardputerZero 1.5.13 package into a new temporary folder and checks the published SHA-256 before installation. Never run it on a Raspberry Pi.

**Earlier release:** [CardputerZero 1.5.9 and its checksums](https://github.com/valleytechsolutions/Quartermaster/releases/tag/v1.5.9) remain available on GitHub. Before any reinstall or rollback, save a copy of your logs and settings. Accessory profiles remain optional. Returning ordinary accessory settings to **Standard** does not remove the separate Scout boot setup; use its [guarded disable procedure](Scout-GPIO-Flow#updates-and-disabling-the-host-setup) if it was enabled.

<a id="use-apt-not-dpkg"></a>

**Use apt, not dpkg.** Quartermaster needs a few other packages, for example `rtl-sdr` for aircraft and `usb-modeswitch` for some Wi-Fi adapters. `sudo apt install` fetches them for you. The older command `sudo dpkg -i` does not, so parts of Quartermaster may not work. If you already used `dpkg -i`, run `sudo apt install -f` to fetch what is missing.

## After the first install: restart once

Restart the CardputerZero once after the first install. You can switch it off and on again, or type `sudo reboot` in a terminal. The install gives your user new permissions, for the RTL-SDR stick, the Cap LoRa-1262, Bluetooth, the speaker and the radio helper. They only apply after a restart. Until then you may see messages such as "No permission yet. Restart the Cardputer once."

If you update from version 1.2.6 or older, restart once more, so the USB reset permission that came with 1.2.7 applies.

Then open **Quartermaster** from the launcher:

1. A short animation of a ship plays while Quartermaster loads. Press any key while the ship sails to skip it.
2. The menu shows eight tiles: **Wardrive**, **Recon**, **Logs**, **Radio**, **Hardware**, **Settings**, **Stats** and **Node**. Press the letter on a tile to jump to it. Uploads are available from **Logs**.
3. Plug in your GPS and press **H** to open **Hardware**. The GPS turns green when it has a fix.

Your upload keys are in **Keys**, the line above **About** at the end of **Settings**. To get there, press **S** on the menu and move up twice. Before 1.4.17, Keys was a tile on the menu, with the key **K**. Its place on the menu now belongs to **Stats**, with the key **T**. See [[Stats]].

Next, [[record your first drive|First-drive-and-controls]].

## Install on Gh0st OS

**[Gh0st OS 0.6.0 and newer](https://github.com/therezor/CardPuterZeroOS/releases/tag/v0.6.0)** read the stock M5 catalog directly. Refresh Store and check the version offered before updating. The catalog follows the deployed stock M5 listing, which can update after GitHub. **Older Gh0st versions using the separate signed catalog** may need the [maintainer's refresh](https://github.com/therezor/CardPuterZeroOS/issues/24) if a download is stale. The direct package below remains available.

[Download Quartermaster for Gh0st OS (.deb)](https://github.com/valleytechsolutions/Quartermaster/releases/latest/download/quartermaster.deb). This is the CardputerZero app. You can install it directly on Gh0st Stable while its Store is showing an older version.

**Install directly on the handheld.** Connect to Wi-Fi, open **Terminal**, and run the commands below. To paste them from a computer, enable SSH under **Settings > System** and connect to the CardputerZero first.

```sh
sudo apt update
(cd "$(mktemp -d)" && chmod 755 . && curl -fLO https://github.com/valleytechsolutions/Quartermaster/releases/download/v1.5.13/quartermaster.deb && curl -fLO https://github.com/valleytechsolutions/Quartermaster/releases/download/v1.5.13/SHA256SUMS && sha256sum --check --ignore-missing SHA256SUMS && sudo apt install --no-remove "$PWD/quartermaster.deb")
```

If you downloaded the file on a computer, copy `quartermaster.deb` to your home folder on the CardputerZero and run `sudo apt install "$HOME/quartermaster.deb"` there. After a first install, restart once so your device permissions take effect. Open **Quartermaster** from Home. You can check the installed version in Terminal with `dpkg-query -W quartermaster`.

**Install from the native Store.**

1. Connect to Wi-Fi and open **Store**. On Gh0st OS v0.2.0 and later, press **R** from the Store home screen to refresh the local catalog. If the screen says **No app list yet**, press **Enter** to fetch it.
2. Press **S** and search for **WARD** or **Quartermaster**. You can also browse **Radio & Comms**. Press **Enter** to open the listing and **Enter** again to install. The Store may ask for confirmation and your account password. [Gh0st OS Store controls](https://github.com/therezor/CardPuterZeroOS/blob/37c9fca2defcac4698ec24545a32758243a66ed0/docs/store.md#the-app)

**Choose Quartermaster 1.2.5-1 or later.** From that version, the CardputerZero package accepts the Wi-Fi firmware installed by Gh0st OS Stable. Stock M5 installations continue to use the standard Realtek, MediaTek and Atheros packages. The Gh0st firmware bundle covers a subset of external adapters. Check **Hardware** if an adapter fails to start. [CardputerZero 1.2.5-1 release](https://github.com/valleytechsolutions/Quartermaster/releases/tag/v1.2.5-1)

Gh0st OS versions before 0.6.0 use a separately published catalog derived from M5's registry. Refreshing those handhelds cannot repair a stale entry until the maintainer refreshes that catalog. [Legacy store catalog](https://therezor.github.io/CardPuterZeroOS/store/catalog) · [Gh0st OS Stable backport](https://github.com/therezor/CardPuterZeroOS/pull/5)

Gh0st OS v0.1.0 used M5's AppStore under the **Store** tile. On that version press **5**, enter **WARD**, press **Enter**, then **7** to install. [M5 AppStore controls](https://github.com/CardputerZero/Store/blob/1ceeaed715766d336b1a885f58d03d5e4c33d6fa/README.md#share-code-flow)

**Update on Gh0st OS.** Open **Store** and press **R** on its home screen to refresh the catalog, then press **7** to update. The Store lists a new version only after a refresh. When the Store has a newer version, **Settings > Check for updates** in Quartermaster says so: "X is ready. Open the Store, press R to refresh, then 7 to update."

Gh0st OS freezes an app in the background instead of closing it, so the Store can update Quartermaster while it is still open. Quartermaster notices the newer install, saves your work and starts the new version by itself. It says "Updated from X to Y." During a wardrive, Recon, a flash or node mode it waits until you stop. Before 1.4.17, going back to Quartermaster after a Store update brought the old version back.

## Check your version and updates

The **About** screen shows your version and says "for the CardputerZero". **About** is the last line of **Settings**. To get there fast, press **S** on the menu and move up once: the list goes round to its last line. In older versions, **About** is a tile on the menu.

If **About** still shows a version older than 1.4.17, update before following the current guide. Those older installations lack some features described here, such as the **Stats** tile, the themes, the **Node** tile, **JCMK node**, **Power guard**, **Stop, don't save** and the aircraft viewer. In versions before 1.4.17, **Keys** is a tile on the menu, with the key **K**.

**Settings > Check for updates** asks the AppStore and GitHub if there is a newer version. It never downloads anything. You see one of these messages:

| Message | What it means |
| --- | --- |
| "X is ready. Open the AppStore and press 7 to update it." | The AppStore has a newer version. |
| "X is ready. Open the Store, press R to refresh, then 7 to update." | The same on Gh0st OS. Its Store lists a new version only after a refresh. |
| "X is on GitHub. It reaches the AppStore after review." | Only GitHub has it so far. Use the one command above, or wait. |
| "You have the latest version (X)." | Nothing to do. |
| "Could not check. Is Wi-Fi connected?" | The CardputerZero is not online. |
| "Could not check. Try again later." | A site did not answer properly. |

Press **OK** on that screen to check again.

From 1.4.17, Quartermaster notices when a newer version is installed while it is still open, for example frozen in the background on Gh0st OS. It saves your work and starts the new version by itself. It says "Updated from X to Y." During a wardrive, Recon, a flash or node mode it waits. It says "Quartermaster X is installed. It starts when you stop." and restarts once you stop.

## Remove Quartermaster

Open a terminal or an SSH session and run:

```sh
sudo apt remove quartermaster
```

Your logs and settings stay where they are. [[Find and back up your files|Logs-and-uploads]]

## Write or restore the system image

1. If the current card still works, copy any logs and settings you want to keep. Writing the system image erases the selected card. A spare microSD card also lets you keep the original installation.
2. On your computer, install **M5 Imager** and insert the microSD card in a card reader. M5Stack recommends a card reader for this job. [M5 Imager releases](https://github.com/CardputerZero/m5stack-imager/releases)
3. In M5 Imager, choose **CardputerZero** as the device, select the CardputerZero image, and select your microSD card as the target. Check its capacity before writing.
4. Set your username, password and Wi-Fi details. Enable SSH if you want remote access. Start the write and wait for the imager to finish before you eject the card.
5. Insert the card with the CardputerZero powered off, slide its power switch on, and give the first boot time to complete. Finish the setup wizard if it appears.
6. Install Quartermaster from the AppStore or with the one command above.

M5Stack's illustrated guide also covers writing through the device's USB port when a card reader is unavailable. [Official image flashing guide](https://docs.m5stack.com/en/compute/cardputerzero/image) · [Official first-boot guide](https://docs.m5stack.com/en/compute/cardputerzero/usage)

## What next

- [[First drive and controls|First-drive-and-controls]]: check the GPS and record a short drive.
- [[Radios and nodes|Radios-and-nodes]]: add USB Wi-Fi adapters, ESP32 nodes, an RTL-SDR stick for aircraft, or the Cap LoRa-1262 for LoRa mesh.
- [[6 GHz node mode|6-GHz-node-mode]]: with a 6 GHz USB adapter, make your CardputerZero the 6 GHz node of a Biscuit or a Dual Band Wardriver.
- The [Quartermaster Node web flasher](https://valleytechsolutions.github.io/Quartermaster/flasher/) puts the node firmware on an ESP32-C5, C3, C6 or S3 board from Chrome or Edge on a computer, or Chrome on Android. You can also flash a board from the CardputerZero with **Node > Flash a node**.

## PINGEQUA Scout Cap

See [[Scout Cap|Scout-Cap]] for the CardputerZero-only connection choices, GPS behavior, firmware images and sample screens. Version 1.5.7 introduced a separate **Scout Cap GPIO (experimental)** image in **Node > Flash a node** and an explicit, reversible host setup. Follow [[GPIO first installation, updates and recovery|Scout-GPIO-Flow#first-installation-on-cardputerzero]]. The app package does not change boot configuration automatically. The helper supports only the reviewed kernel and overlay profile, reserves BCM7/22, and requires a manual normal boot. Persistent setup, wireless hub traffic and Recon still need physical acceptance.

The CardputerZero can flash the detached Scout itself using a USB data cable. A PC is not required, but seated GPIO-only flashing is not supported. The original factory-firmware [[one-boot identification trial|Scout-GPIO-Trial]] is a separate developer procedure; it does not enable node scanning.

## Kali startup troubleshooting

If the launcher spins or a terminal reports a framebuffer ioctl buffer error, read [Kali framebuffer startup](Kali-framebuffer-startup). The correction is in the application display initialization. It does not require reflashing the OS, renaming framebuffer devices, or changing Scout/GPS settings. Physical Kali acceptance remains separate from software tests.


## What the 1.5.13 update preserves

Use the package for your platform. An ordinary package upgrade retains saved settings, recordings and upload credentials, including your Channel priority and Monitor selection. It does not flash nodes, migrate Scout firmware or change the host's Wi-Fi country. Scout's experimental Companion migration remains a separate CardputerZero-only procedure.

If a tri-band adapter is detected but 6 GHz is unavailable, open Hardware or Performance and follow the [6 GHz availability guide](6-GHz-availability). Linux driver and country restrictions are separate from Quartermaster's Country setting. Updating the application does not itself make disabled channels usable.
