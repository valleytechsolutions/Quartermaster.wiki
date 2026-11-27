If your M5Stack CardputerZero opens to its home screen, install Quartermaster as an app. Writing an operating system image is for a blank card, a new CardputerZero-Lite, or a system you want to restore.

## Install from the AppStore

1. Connect the CardputerZero to Wi-Fi. Open **AppStore** from the home screen.
2. Search for **Quartermaster** or enter share code **WARD**. Open its listing and choose **Install**.
3. Restart the CardputerZero once after installation. This applies access to devices such as an RTL-SDR or the optional Cap LoRa-1262.
4. Choose **Quartermaster** on the home screen and press **OK**. Connect a GPS and open **Hardware** to check it.

The AppStore lists available updates. Use the update action shown there. Quartermaster’s own **Settings → Check for updates** reports available versions. [Project installation instructions](https://github.com/valleytechsolutions/Quartermaster#install)

## Install on Gh0st OS

1. Connect to Wi-Fi and open **Store**. On Gh0st OS v0.2.0 and later, press **R** from the Store home screen to refresh the local catalog. If the screen says **No app list yet**, press **Enter** to fetch it.
2. Press **S** and search for **WARD** or **Quartermaster**. You can also browse **Radio & Comms**. Press **Enter** to open the listing and **Enter** again to install. The Store may ask for confirmation and your account password. [Gh0st OS Store controls](https://github.com/therezor/CardPuterZeroOS/blob/37c9fca2defcac4698ec24545a32758243a66ed0/docs/store.md#the-app)

**Choose Quartermaster 1.2.5-1 or later.** This CardputerZero package accepts the Wi-Fi firmware installed by Gh0st OS Stable. Stock M5 installations continue to use the standard Realtek, MediaTek and Atheros packages. The Gh0st firmware bundle covers a subset of external adapters. Check **Hardware** if an adapter fails to start. [CardputerZero 1.2.5-1 release](https://github.com/valleytechsolutions/Quartermaster/releases/tag/v1.2.5-1)

**If WARD is missing or still shows 1.2.5**, you can stay on Gh0st OS Stable and use the [GitHub install commands below](#install-or-update-from-github) to install the newer CardputerZero package. Gh0st OS rebuilds its own Store catalog from M5’s. Both the bundled firmware and the full vendor packages are covered in the upstream discussion. [Original report](https://github.com/therezor/CardPuterZeroOS/issues/2) · [Gh0st OS Stable backport](https://github.com/therezor/CardPuterZeroOS/pull/5)

Gh0st OS v0.1.0 used M5’s AppStore under the **Store** tile. On that version press **5**, enter **WARD**, press **Enter**, then **7** to install. [M5 AppStore controls](https://github.com/CardputerZero/Store/blob/1ceeaed715766d336b1a885f58d03d5e4c33d6fa/README.md#share-code-flow)

## Install or update from GitHub

The CardputerZero asset is named `quartermaster.deb`. On the device, or in an SSH session connected to it, run the following commands. Connecting to the internet lets APT resolve any missing dependencies.

```sh
sudo apt update
wget -O /tmp/quartermaster.deb https://github.com/valleytechsolutions/Quartermaster/releases/latest/download/quartermaster.deb && sudo apt install /tmp/quartermaster.deb
```

Restart once after the first installation and launch Quartermaster from the home screen. To remove the app, use `sudo apt remove quartermaster`. Your drive files belong to your login user. [[Find and back up your files|Logs-and-uploads]]. [GitHub Releases](https://github.com/valleytechsolutions/Quartermaster/releases)

## Write or restore the system image

1. If the current card still works, copy any logs and settings you want to keep. Writing the OS erases the selected card. A spare microSD also lets you keep the original installation.
2. On your computer, install **M5 Imager** and insert the microSD in a card reader. M5Stack recommends a card reader for this job. [M5 Imager releases](https://github.com/CardputerZero/m5stack-imager/releases)
3. In M5 Imager choose **CardputerZero** as the device, select the CardputerZero image, and select your microSD as the target. Check its capacity before writing.
4. Set your username, password, and Wi-Fi details. Enable SSH if you want remote access. Start the write and wait for the imager to finish before ejecting the card.
5. Insert the card with the CardputerZero powered off, slide its power switch on, and give the first boot time to complete. Finish the setup wizard if it appears, then install Quartermaster using either method above.

M5Stack’s illustrated guide also covers writing through the device’s USB port when a card reader is unavailable. [Official image flashing guide](https://docs.m5stack.com/en/compute/cardputerzero/image) · [Official first-boot guide](https://docs.m5stack.com/en/compute/cardputerzero/usage)

The browser-based Quartermaster Node flasher writes firmware to an optional ESP32-C5 radio board. [[ESP32-C5 installation|Radios-and-nodes#add-an-esp32-c5-node]].
