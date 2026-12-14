A Raspberry Pi, a GPS and one of the two Waveshare joystick LCD HATs that RaspyJack uses make a standalone Quartermaster. This page is for the DIY version, **Quartermaster 1.5.4 DIY for Raspberry Pi**. It has the same screens as the CardputerZero version and nearly the same settings, with the joystick and three buttons as controls.

Have an M5Stack CardputerZero instead? See [[CardputerZero installation|CardputerZero-installation]].

Both 1.5.4 images passed [image integrity and emulated first-boot checks](https://github.com/valleytechsolutions/Quartermaster/actions/runs/49218749627): the 128×128 image with the default login and the 240×240 image with Raspberry Pi Imager customisation. SSH access, setup, log permissions and the selected login and Imager settings survived a restart. These checks do not exercise a physical LCD or radio. Physical display, buttons, expansion-board power, GPS, RTC and radio operation still need confirmation; the [DIY release](https://github.com/valleytechsolutions/Quartermaster/releases/tag/pi-v1.5.4) retains its **Pre-release** label.

The [1.5.3 images and checksums](https://github.com/valleytechsolutions/Quartermaster/releases/tag/pi-v1.5.3) remain available if you need the previous image. Reflashing a card replaces its contents, so first copy your logs, settings and keys elsewhere. To stop using HG telemetry without reflashing, choose **Expansion board > None** and relaunch; **0 degrees** restores the original display orientation.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/128/wardrive.png" width="256" alt="A wardrive on the 1.44inch HAT: 26 minutes in with a GPS fix, 412 Wi-Fi networks, 187 Bluetooth devices and 1,677 rows"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/240/wardrive.png" width="240" alt="A wardrive on the 1.3inch HAT: the same counts, with the devices heard last under them"> |

## Pick your parts

| Part | What to use |
| --- | --- |
| Raspberry Pi | A Pi Zero 2 WH, or a Zero 2 W with a soldered 40-pin header. A Pi 3B, 3B+ or 4B has the header too. The original Zero W or WH also works, but it is slower and needs the 32-bit Raspberry Pi OS. |
| 1.44inch display | The Waveshare **1.44inch LCD HAT**: a 128×128 screen with an ST7735S chip. Its display setting is `st7735-128`, the default. [Waveshare product page](https://www.waveshare.com/1.44inch-lcd-hat.htm) |
| 1.3inch display | The Waveshare **1.3inch LCD HAT**: a 240×240 screen with an ST7789 chip. Its display setting is `st7789-240`. More fits on each screen. [Waveshare product page](https://www.waveshare.com/1.3inch-lcd-hat.htm) · [Waveshare hardware guide](https://www.waveshare.com/wiki/1.3inch_LCD_HAT) |
| GPS | A USB GPS that sends standard NMEA data, or a receiver that runs through `gpsd` on the Pi. Nothing is written to a log until the GPS has a fix and knows the time. |
| microSD card | 8 GB or more. |
| Power | A power supply or USB battery that is strong enough for the Pi and everything plugged into it. |
| More radios (optional) | A supported USB Wi-Fi adapter for more bands, Quartermaster nodes, or an RTL-SDR stick for aircraft. A Zero has only one USB port for data. Use an OTG hub to plug in more than one thing, and give the radios enough power. |

Both HATs plug straight onto the 40-pin header and have a joystick and three buttons, **K1**, **K2** and **K3**. Look for the **LCD HAT** version with the controls and the Raspberry Pi header.

**Wi-Fi bands.** The built-in Wi-Fi of a Zero W, Zero 2 W or 3B covers 2.4 GHz. A 3B+ or 4B also covers 5 GHz. None of them covers 6 GHz. For 6 GHz, add a USB adapter with an MT7921AU or MT7925U chip, set the Pi's own Wi-Fi country, and check the bands shown under **Hardware**. With a 6 GHz adapter, the Pi can also be the 6 GHz node of a Biscuit or a Dual Band Wardriver. See [[Radios and nodes|Radios-and-nodes]] and [[6 GHz node mode|6-GHz-node-mode]].

**No LoRa.** The Cap LoRa-1262 and the Grove port are parts of the CardputerZero. A DIY Pi has no LoRa mesh, no LoRaWAN alerts and no Cap or Grove GPS.

## Easiest way: flash a ready image

Each Raspberry Pi release has two ready SD card images, one for each HAT. They start straight into Quartermaster, and you do not need to type any commands.

1. Install the newest [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your computer.
2. Download [quartermaster.rpi-imager-manifest](https://github.com/valleytechsolutions/Quartermaster/releases/download/pi-v1.5.4/quartermaster.rpi-imager-manifest) and open it. It is a small file that tells Imager where the two images are. Imager starts with the Quartermaster images in its list.

   If opening the file does not start Imager, open Imager yourself. Click **App Options**, then **Edit** beside **Content Repository**. Choose **Use custom file**, pick the file you downloaded and click **Apply & Restart**.
3. Choose your Pi model and click **Next**.
4. Click **Quartermaster 1.5.4**, choose the image for your HAT and click **Next**. Imager downloads the image for you.

   | Your HAT | Image to choose |
   | --- | --- |
   | 1.44inch HAT (128×128) | **Quartermaster 1.5.4 for the Waveshare 1.44inch LCD HAT (128×128)** |
   | 1.3inch HAT (240×240) | **Quartermaster 1.5.4 for the Waveshare 1.3inch LCD HAT (240×240)** |
5. Choose your microSD card, 8 GB or more, and click **Next**.
6. Imager shows its setup pages one after another. Go through them with **Next**. You can leave a page empty, except **Localisation**: there **Next** works only after you choose a city. Fill in these two pages:
   - **Localisation**: choose your capital city. This sets your Wi-Fi country, so the Pi scans every Wi-Fi channel your country allows.
   - **Wi-Fi**: enter your network if you want to log in to the Pi over your network. Imager may fill in the network your computer uses, and both password boxes too. A Zero W, Zero 2 W or 3B can only join a 2.4 GHz network. If your router has a separate 5 GHz name, type the 2.4 GHz name instead. If the network for the Pi has a different password, clear both password boxes and type its password in each.

   A username and password set on the **User** page replace the default login. On the last page, **Remote access**, you can click **Next** without changing anything, because SSH is already on. If you choose public-key authentication there, fill in the **User** page too. Otherwise the login is named after your computer account, has no password and cannot use `sudo`.

   Do not use **Skip customisation** unless you want none of this. It throws away what you entered on every page, your Wi-Fi network included, and writes the card with the default login.
7. Write the card. With the Pi powered off, seat the HAT on the 40-pin header with pin 1 lined up, and plug in the GPS. On a Zero, use the micro-USB port marked **USB** for data and **PWR IN** for power.
8. Put the card in the Pi and switch it on. The first start takes a few minutes, and the Pi may restart once. Then the Quartermaster menu shows on the HAT.

The image files are also in the release, under **Assets**, each named after its HAT: `quartermaster-pi-1.5.4-waveshare-1.44inch-lcd-hat.img.xz` and `quartermaster-pi-1.5.4-waveshare-1.3inch-lcd-hat.img.xz`. You need them only to write a card without the Imager list. See **Flashing an image file yourself** under [Good to know](#good-to-know).

### Log in to the Pi

You log in to the Pi with SSH, from a computer on the same network. Some commands are typed on your computer, and some on the Pi.

1. On Windows, open **Terminal** or **PowerShell** from the Start menu. On a Mac, open **Terminal**. You type the commands in that window.
2. Type `ssh pi@quartermaster.local` and press **Enter**. If that name is not found, type `ssh pi@<address>`, with the Pi's address from your router in place of `<address>`, for example `ssh pi@192.168.1.23`.
3. The first time, your computer asks you to trust the Pi's new key. Type `yes` to go on.
4. Type the password. The default login is user `pi` with password `pi`. Nothing shows on the screen while you type a password. That is normal.
5. **Change the password right away.** Type `passwd` and follow the prompts. Anyone on the same network can log in with the default password. The Pi reminds you each time you log in until you have changed it.

Good to know:

- Once you are logged in, what you type in that window runs on the Pi, not on your computer. Type `exit` to get back to your computer. Only `ssh`, `scp` and `ssh-keygen -R` are typed on your computer.
- A username and password set in Raspberry Pi Imager replace the default, and `pi` with password `pi` then no longer works. Log in with `ssh <your user>@quartermaster.local`. A hostname set in Imager replaces `quartermaster` too.
- The Pi needs a network for SSH: the Wi-Fi you gave Imager, or an Ethernet cable on a 3B, 3B+ or 4B.

### Copy your files to your computer

Quartermaster keeps your saved drives in `~/quartermaster/logs`, Recon and Drive Alert logs in `~/quartermaster/recon`, and aircraft captures in `~/quartermaster/aircraft`. You copy them with `scp`, which you type **on your computer**, not on the Pi. If the window is logged in to the Pi, type `exit` first, or open a second Terminal window. These three commands copy the three folders:

```sh
scp -r pi@quartermaster.local:quartermaster/logs .
scp -r pi@quartermaster.local:quartermaster/recon .
scp -r pi@quartermaster.local:quartermaster/aircraft .
```

Type the Pi's password when a command asks for it. If you set your own user in Imager, type it in place of `pi`. If you log in with the Pi's address, type the address in place of `quartermaster.local`. The dot at the end of each command stands for the folder that the Terminal window is in, and the folders land there. On Windows, that is normally `C:\Users\<your name>`. On a Mac, it is normally your home folder.

You can also download your 60 newest logs from the phone setup page under **Settings > Keys**. See [[Logs and uploads|Logs-and-uploads]].

### Good to know

- **Wrong HAT?** You do not need to write the card again. Put the card in your computer. Windows may show another drive from the card and offer to format it. Click **Cancel**, because formatting it erases Quartermaster. Open the drive called **bootfs**, and open `quartermaster.txt` in a text editor. Change the last line to `display=st7735-128` for the 1.44inch HAT or `display=st7789-240` for the 1.3inch HAT. Save it, then put the card back in the Pi.
- **Wi-Fi country.** Wi-Fi and Bluetooth are on from the first start, so scanning works right away. The image does not choose a country for you. Until you set yours, Wi-Fi keeps to the channels that are allowed everywhere, which leaves out 6 GHz and a few other channels. Set it on Imager's **Localisation** page in step 6, or log in and run `sudo raspi-config nonint do_wifi_country US` with your own two-letter country code in place of `US`. The Pi reminds you at each login until a country is set.
- **Flashing an image file yourself.** Write one of the two image files with **Use custom** in Raspberry Pi Imager or with balenaEtcher. Neither needs the file unpacked. Some other tools, such as Win32 Disk Imager, need it unpacked first. Raspberry Pi Imager 2 shows no setup pages for a file chosen this way, so the card starts with the default login and without your Wi-Fi network or country. Set the country as shown above, and join a network from the Pi with `sudo nmtui`.
- The images work on the Zero W, Zero 2 W, 3B, 3B+ and 4B. The images of the newest Pi release are rebuilt every month with the latest Raspberry Pi OS updates.
- To start faster, the image does not check for system updates in the background. Run `sudo apt update && sudo apt full-upgrade` when you want them.
- The first start grows the card's file system to the full size of the card. You do not need to do anything.
- On a ready image, Quartermaster runs under its own built-in `_quartermaster` account, which has no password and cannot log in. Its files are in `/var/lib/quartermaster/quartermaster`, and your login reaches them as `~/quartermaster`. Any user in the `_quartermaster` group can read them. To add a user to the group, type `sudo usermod -aG _quartermaster <user>` on the Pi.

## Install on a card you already use

Use these steps instead of a ready image if you want Quartermaster on a card that already runs Raspberry Pi OS.

1. With the Pi powered off, line up pin 1 and seat the HAT on the 40-pin header. Plug in the GPS. On a Zero, use the micro-USB port marked **USB** for data and **PWR IN** for power.
2. For a new build, write **Raspberry Pi OS Lite (Trixie)** to the microSD card. A Zero 2 W, 3B, 3B+ or 4B can use 32-bit or 64-bit. The original Zero W needs 32-bit. In Raspberry Pi Imager, set a username, a network and SSH. If your card already runs Raspberry Pi OS Bookworm with the standard Raspberry Pi repositories, you can install on that card. Start at step 3. [Raspberry Pi OS downloads](https://www.raspberrypi.com/software/operating-systems/)
3. Start the Pi and log in over SSH with the user you set in Imager, as [Log in to the Pi](#log-in-to-the-pi) shows. Then run these commands on the Pi. The first one makes a folder for this version and moves into it. The others download the Pi package and its checksum from the release [Quartermaster 1.5.4 DIY for Raspberry Pi](https://github.com/valleytechsolutions/Quartermaster/releases/tag/pi-v1.5.4), switch on SPI for the screen, and install the package.

   ```sh
   mkdir -p ~/quartermaster-pi-1.5.4 && cd ~/quartermaster-pi-1.5.4
   release=https://github.com/valleytechsolutions/Quartermaster/releases/download/pi-v1.5.4
   wget "$release/quartermaster-pi_1.5.4_all.deb" "$release/SHA256SUMS"
   sudo apt update
   sudo raspi-config nonint do_spi 0
   sha256sum --check SHA256SUMS && sudo apt install ./quartermaster-pi_1.5.4_all.deb
   ```

   Check that the checksum command reports `OK`. The install only runs when it does. Each version gets its own folder, so the files of an older version are never checked or installed by mistake.
4. The installed display setting is for the 1.44inch HAT. For the **1.3inch HAT**, choose its setting before you restart:

   ```sh
   echo st7789-240 | sudo tee /etc/quartermaster/display
   ```

   To switch back later, write `st7735-128` to the same file.
5. For a handheld that starts Quartermaster by itself, switch on the service for your login user and restart. The restart also gives your user the SPI and device permissions.

   ```sh
   sudo systemctl enable "quartermaster@$USER.service"
   sudo reboot
   ```

The Pi now opens Quartermaster on the HAT. To start it by hand instead, leave the service off, restart once, and run `quartermaster` as your normal user. You do not need the RaspyJack software. After a manual install, Quartermaster runs under your own login, and its files are in the `quartermaster` folder of your home folder.

The DIY package is `quartermaster-pi`. The CardputerZero package, `quartermaster`, is a different package, and the two cannot be installed together.

## If you already use RaspyJack

Quartermaster runs on the same Pi and HAT as RaspyJack. You have two choices.

**A second card (easiest).** Keep your RaspyJack card as it is. [Flash a ready Quartermaster image](#easiest-way-flash-a-ready-image) to a second microSD card. To switch between the two apps, switch off the Pi and change the card.

**Both apps on one card.**

1. On the Pi, run `grep VERSION_CODENAME /etc/os-release`. If it says `trixie`, or `bookworm` on a card that uses the standard Raspberry Pi repositories, you can keep the card.
2. Follow [Install on a card you already use](#install-on-a-card-you-already-use) from step 3. Set the display in step 4 if you have the 1.3inch HAT.
3. To keep RaspyJack as the app that starts at boot, skip step 5 and leave the Quartermaster service off. Restart the Pi once with `sudo reboot`, so your user gets the new permissions.

Only one app at a time can use the screen and the buttons. Once your RaspyJack activity has finished, these commands switch the HAT to Quartermaster for one session:

```sh
sudo systemctl stop raspyjack.service
quartermaster
sudo systemctl start raspyjack.service
```

Quit Quartermaster before you start RaspyJack again: press **K2** on the menu, move to **Quit** and press **OK**.

## Update Quartermaster

There is no AppStore on a Pi. Updates come from the Raspberry Pi releases on GitHub. Their tags start with `pi-v`, their names end in "for Raspberry Pi", and they never have the **Latest** badge. A new Pi release is marked **Pre-release** until it has been tested.

Never run the CardputerZero's one command on a Pi. It always fetches the CardputerZero package from the release with the **Latest** badge.

### Check your version

Open **Settings**, move the joystick up once to go round to **About**, the last setting, and press **OK**. The **About** screen shows the version and says **Raspberry Pi DIY**.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/128/about.png" width="256" alt="The About screen on the 1.44inch HAT, with the version and the words Raspberry Pi DIY"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/240/about.png" width="240" alt="The About screen on the 1.3inch HAT, with the version and the words Raspberry Pi DIY"> |

**Settings > Check for updates** asks GitHub for a newer Pi release. It never downloads anything. You see one of these messages:

| Message | What it means |
| --- | --- |
| "X is ready. Install the Pi package from GitHub." | A newer Pi release is out. |
| "Your Pi version (X) is up to date." | Nothing to do. |
| "Could not check. Is Wi-Fi connected?" | The Pi is not online. |
| "Could not find a Raspberry Pi release with an installer." | GitHub did not give a Pi release with its package. Try again later. |

Press **OK** on that screen to check again.

### Install the new Pi package

This keeps your logs, settings and upload keys.

1. Stop any wardrive first, so its log is saved.
2. Log in to the Pi and run the commands of step 3 under [Install on a card you already use](#install-on-a-card-you-already-use).
3. Restart the Pi with `sudo reboot`.

On a ready image, skip steps 4 and 5 there, because the image has already done them. The commands on this page fetch version 1.5.4. The guide of each Pi release has the commands for its own version.

From 1.4.17, Quartermaster notices when a newer version is installed while it is open. It saves your work, starts the new version by itself and says "Updated from X to Y." During a wardrive, Recon, a flash or node mode it waits: it says "Quartermaster X is installed. It starts when you stop." and restarts once you stop.

The package does not change what the image set up. On a card flashed with an image older than 1.2.9, your login can still read only `~/quartermaster/logs` after the update. To read `~/quartermaster/recon` and `~/quartermaster/aircraft` too, flash the newest image.

### Flash the newest image

Flashing erases the card, and your settings and upload keys go with it.

1. Copy all three folders, `logs`, `recon` and `aircraft`, to your computer, as [Copy your files to your computer](#copy-your-files-to-your-computer) shows. On a card flashed with an image older than 1.2.9, your login cannot read `recon` and `aircraft` yet. Log in first and type `sudo chmod -R g+rX ~/quartermaster/recon ~/quartermaster/aircraft` on the Pi. If the Pi says that one of them does not exist, there is nothing in it to copy.
2. Flash the newest image, as [Easiest way: flash a ready image](#easiest-way-flash-a-ready-image) shows.
3. Set your settings and upload keys again.
4. The Pi has new SSH keys, so your computer may refuse to connect. Type `ssh-keygen -R quartermaster.local` on your computer once, then connect again. If you connect with another name or with the Pi's address, type that in place of `quartermaster.local`, for example `ssh-keygen -R 192.168.1.23`.

## Controls

| To do this | Do this on the HAT |
| --- | --- |
| Move | Push the joystick up, down, left or right. |
| **OK**: open, choose or confirm | Press the joystick in, or press **K1**. |
| Go back, like **Esc** | Press **K2**. |
| Return Home without stopping a drive | Tap **K3**. |
| See the actions of the screen | Hold **K3** for 0.6 seconds. |
| Type in a text box | Hold **K3** for the keyboard on the screen. Move to a character and press **OK**. **⌫** deletes, **✓** saves. |
| See all of a wide screen | Hold **K3**, choose **Pan details** and move the joystick. **K2** ends it. |

**The K3 list.** A letter key on the CardputerZero is a line in the **K3** list on a Pi, under the name of what it does. For example, **A** on the wardrive screen is **Alerts**, **Space** in Recon is **Start**, and **R** on the Stats pages is **Refresh**. While an alert shows, the list also has **Dismiss alert**, and during a wardrive **Quiet 10 min**.

**Check controls:** from Home, hold **K3** and choose **Check controls** to test the joystick and buttons. **A USB keyboard** works too, with the same keys as on the CardputerZero. Its **Tab** opens actions, like holding **K3**. Plug it in before you switch the Pi on, because Quartermaster looks for a keyboard only when it starts.

[[First drive and controls|First-drive-and-controls]] compares the CardputerZero keys and the HAT controls.

## Using Quartermaster on the HAT

### The menu

The menu shows eight items in two columns: **Wardrive**, **Recon**, **Logs**, **Radio**, **Hardware**, **Settings**, **Stats** and **Node**. Move the joystick in the direction of the item and press **OK** to open it. Upload controls are under **Logs**. **Keys**, which was an item of the menu before 1.4.17, is now a setting, the one before **About**. **About** is the last setting in **Settings**.

The line under the list tells you about the item you are on. On **Wardrive**, it says how many radios will scan, or **BLE only** when there is no Wi-Fi adapter or node. On **Stats**, it says how many of the three sites are linked. On **Hardware**, it says **GPS fix**, **GPS searching** or **No GPS**, or **Check adapter** when an adapter does not start. The small screens have no GPS mark at the top, so this is the quickest way to check the GPS.

If you have not added any upload keys yet, a note says "Add your upload keys under Settings > Keys".

**K2** on the menu asks "Quit Quartermaster?", with **Cancel** chosen. If you move to **Quit** and press **OK**, Quartermaster closes. It stays closed until the Pi starts again.

### Your first wardrive

1. Open **Hardware**. It shows one device at a time. Move the joystick up or down to the GPS card and check that it has a fix. Check that your Wi-Fi adapters show the bands you expect.
2. Press **K2** to go back. Choose **Wardrive** and press **OK**. You can also hold **K3** on the menu and choose **Start wardrive**.
3. Until the GPS has a fix, the screen says **Waiting for GPS fix**. The timer, the counts and the log start at the fix.
4. To stop, press **OK**. The question "Stop the wardrive?" shows one choice at a time, with **Stop + save** chosen first. Press **OK** again to save the drive and send it to your upload sites.
5. To throw a test drive away instead, move the joystick right to **Stop, don't save** and press **OK**. Quartermaster asks "Throw away this wardrive?". Move right to **Throw away** and press **OK**.

After **Stop + save**, a summary shows every number of the wardrive and where its log went. Move the joystick up or down when it does not all fit. Holding **K3** offers **Logs**, **Uploads** and **New wardrive**. **OK** or **K2** goes back to the menu.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/128/stop.png" width="256" alt="The stop question on the 1.44inch HAT with Stop + save chosen"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/240/stop.png" width="240" alt="The stop question on the 1.3inch HAT with Stop + save chosen"> |

### Upload keys

**Keys** is in **Settings**, the setting before **About**: open **Settings**, move the joystick up twice and press **OK**. Before 1.4.17, Keys was an item of the menu.

Press **OK** on **Phone / PC setup**. Scan the QR code with your phone, on the same network as the Pi, and paste your keys into the page that opens. On a computer, hold **K3** and choose **Address and PIN**. The Pi uses the Wi-Fi network you gave Raspberry Pi Imager. To join another one, such as your phone's hotspot, log in and run `sudo nmtui`. See [[Logs and uploads|Logs-and-uploads]].

Under the list, the Keys screen shows whether the key you are on is saved (its last characters, or **Not set**) and what its last test said. In Settings, the **Keys** setting says how many of the 3 sites have a key, such as **1 of 3 set**.

### Stats

**Stats** shows your own numbers and ranks on WiGLE, WDGWars and Wardrift. Choose **Stats** on the menu. It has four pages: all three sites first, then one page for each site. The pages have their own layout on both HATs.

- Move the joystick left or right to go through the four pages. The dots beside the title show which page you are on.
- On the first page, move up or down to choose a site, and press **OK** to open its page.
- On the page of a site, move up or down to scroll through its numbers.
- Holding **K3** offers **Refresh**, which asks the sites again. On the Wardrift page it also offers **Sign out**. After Wardrift ended the sign-in, it offers **Erase** instead, which erases your Wardrift name and the saved Wardrift numbers from the Pi.

WiGLE and WDGWars answer with the keys you saved under **Settings > Keys**. Wardrift asks you to sign in once, because its upload key cannot read stats. Press **OK** on the Wardrift page, then type your username and your password with the keyboard opened by holding **K3**. Your password goes to Wardrift only and is never saved. Only the sign-in is kept on the Pi.

The sites are asked only while Stats is open, and the Pi must be online. Without a network, the pages show the numbers they read last. [[Stats]] explains every number and every mark.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/128/stats.png" width="256" alt="Stats on the 1.44inch HAT, the first page: WiGLE with 48,211 Wi-Fi, WDGWars with 39,174 found and Wardrift with 41,077 networks"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/240/stats.png" width="240" alt="Stats on the 1.3inch HAT, the first page: the three sites with their main numbers and how much each grew this week"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/128/stats-wigle.png" width="256" alt="The WiGLE page of Stats on the 1.44inch HAT: 48,211 Wi-Fi networks, then the world rank, the month rank and this month against last month"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/240/stats-wigle.png" width="240" alt="The WiGLE page of Stats on the 1.3inch HAT: 48,211 Wi-Fi networks, the ranks, this month against last month and the first three of the six numbers"> |

### The Node menu and the 6 GHz node modes

**Node**, the last item of the menu, lists **My nodes**, **Flash a node**, **Biscuit node** and **JCMK node**. Every node screen has its own layout on both HATs: the Node menu, **My nodes** with the state of each node, a node's screen, **Flash a node**, flashing with its progress bar, adding a wireless node, and both node modes. When flashing ends and the board is back as a node, **OK** adds it and **My nodes** opens with it. **K2** leaves it for later.

With a 6 GHz USB adapter, the Pi can be the 6 GHz node of a Biscuit, Biscuit Pro or Biscuit Ultra, or of justcallmekoko's ESP32 Dual Band Wardriver in Core mode.

- **Biscuit node:** set the Biscuit to Extended node mode. Choose **Node**, then **Biscuit node**, and press **OK**. Press **OK** again to start. In the Biscuit manager app, search for nodes and add this one. It shows up as a Pager node. Holding **K3** offers **Name** while the node is off. See [[Biscuit node|Biscuit-node]].
- **JCMK node:** set the Dual Band Wardriver to Core mode, with ESP-NOW encryption off. Choose **Node**, then **JCMK node**, and press **OK**. Press **OK** again to start. The first time, move to your core in the list and press **OK**. Holding **K3** offers **Stop node** while the cores are listed, and **New core** while the node is off. See [[JCMK node|JCMK-node]].

**OK** stops a running node mode. In JCMK node, **OK** stops it once a core is picked. **K2** goes back while the node keeps running. While a node mode runs, a wardrive and Recon wait, and only one node mode runs at a time. [[6 GHz node mode|6-GHz-node-mode]] explains both modes.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/128/node-menu.png" width="256" alt="The Node menu on the 1.44inch HAT: My nodes, Flash a node, Biscuit node and JCMK node"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/240/node-menu.png" width="240" alt="The Node menu on the 1.3inch HAT: My nodes, Flash a node, Biscuit node and JCMK node"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/128/nodes.png" width="256" alt="My nodes on the 1.44inch HAT: a new node and a node of your own, with a line under the list that says OK adds the new node"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/240/nodes.png" width="240" alt="My nodes on the 1.3inch HAT: a new node to add, and a node that scans"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/128/flashed.png" width="256" alt="Flashing done on the 1.44inch HAT: OK adds the node"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/240/flashed.png" width="240" alt="Flashing done on the 1.3inch HAT: OK adds the node"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/128/biscuit-node.png" width="256" alt="Biscuit Node on the 1.44inch HAT while it scans: 148 networks heard on 6 GHz, 131 sent and 17 waiting"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/240/biscuit-node.png" width="240" alt="Biscuit Node on the 1.3inch HAT while it scans: 148 networks heard on 6 GHz, 131 sent and 17 waiting"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/128/jcmk-node.png" width="256" alt="JCMK Node on the 1.44inch HAT while it scans: 96 networks heard on 6 GHz, 88 sent and 4 waiting"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/diy/240/jcmk-node.png" width="240" alt="JCMK Node on the 1.3inch HAT while it scans: 96 networks heard on 6 GHz, 88 sent and 4 waiting"> |

### Switching off

Stop the wardrive before you switch the Pi off, so that its log is saved and sent. If the power goes during a wardrive, Quartermaster finishes that log the next time it starts. To shut the Pi down, log in and type `sudo poweroff`.

## How the DIY version differs from the CardputerZero

| | CardputerZero version | DIY version |
| --- | --- | --- |
| Install | From the CardputerZero AppStore (share code **WARD**), or with one command | With a ready SD card image for your HAT, or with the Pi package on Raspberry Pi OS |
| Package | `quartermaster`, downloaded as `quartermaster.deb` | `quartermaster-pi`, downloaded as `quartermaster-pi_1.5.4_all.deb` |
| Updates | From the AppStore | From the newest Pi release: its package or its image |
| GPS | A USB GPS, the Cap LoRa-1262, a Grove GPS or gpsd | A USB GPS or gpsd |
| LoRa mesh and LoRaWAN | With the Cap LoRa-1262 | None |
| Sound | Built-in speaker | The HATs have no speaker. Alert tones play on the Pi's sound output, if it has one. |
| Battery | Built in | Only with a power supply that reports a battery to Linux. Then a running wardrive is saved at 5% and Quartermaster closes at 3%, as on the CardputerZero. |
| Starts | From the launcher | By itself when the Pi starts. After a manual install, only with the service switched on. |
| Files | In the `quartermaster` folder of your home folder | On a ready image, in `/var/lib/quartermaster/quartermaster`. After a manual install, in your home folder. |
| The **About** screen says | "for the CardputerZero" | "Raspberry Pi DIY" |

**The display setting.** The file `/etc/quartermaster/display` holds `st7735-128` for the 1.44inch HAT, which is the default, or `st7789-240` for the 1.3inch HAT. On a ready image, `quartermaster.txt` on the card's **bootfs** drive sets it at every start, so change it there.

**The service.** A ready image starts Quartermaster with `quartermaster@_quartermaster.service`. After a manual install, the service is `quartermaster@<your user>.service`. When Quartermaster stops because of an error, the service starts it again after a few seconds. After **Quit**, it stays closed until the Pi starts again.

## Troubleshooting on a Pi

**The screen stays blank.**

- The first start of a new card takes a few minutes, and the Pi may restart once. Wait for it.
- Switch the Pi off and check that the HAT sits fully on the 40-pin header, with pin 1 lined up.
- If you chose **Quit** on the menu, Quartermaster stays closed until the Pi starts again. Restart the Pi.
- After a manual install, check that you ran every command of steps 3 to 5 and restarted the Pi.
- If it is still blank, log in and read the app's log: `sudo journalctl -b -u quartermaster@_quartermaster.service` on a ready image, or `journalctl -b -u "quartermaster@$USER.service"` after a manual install. A line such as "Cannot open st7735-128 display or controls" says what went wrong.

**The picture is wrong.** When the text is not readable, the colors are wrong or an edge of the menu is missing, the display setting may not match your HAT. On a ready image, change the last line of `quartermaster.txt`, as **Wrong HAT?** under [Good to know](#good-to-know) shows. You can also log in, edit it with `sudo nano /boot/firmware/quartermaster.txt` and restart the Pi. After a manual install, write the right setting into `/etc/quartermaster/display` as step 4 shows, and restart the Pi.

**The Pi never shows up on the network.**

- Wait until the menu shows on the HAT.
- If `quartermaster.local` is not found, look for the Pi in your router's list of devices, and type `ssh pi@<address>`.
- A Zero W, Zero 2 W or 3B can only join a 2.4 GHz network. If your router has a separate 5 GHz name, the Pi needs the 2.4 GHz name.
- To join a network from the Pi, log in and type `sudo nmtui`. To log in without Wi-Fi, use an Ethernet cable on a 3B, 3B+ or 4B, or plug a screen and a keyboard into the Pi. Quartermaster may react to that keyboard too, so quit it first: press **K2** on the menu, move to **Quit** and press **OK**.

**Your computer refuses to connect after you flashed the card again.** The Pi made new SSH keys. Run `ssh-keygen -R quartermaster.local` on your computer once, then connect again.

**You forgot your new password.** Write the card again. Writing erases the card. First download your saved drives from the phone setup page under **Settings > Keys**. The page lists your 60 newest drives, and it needs only the PIN on the screen, not the password.

**No GPS fix.** Open **Hardware** and move to the GPS card.

- "No GPS found": plug the GPS into the Pi. On a Zero, use the port marked **USB**. The port marked **PWR IN** is only for power. Check that **Settings > GPS source** is on **Auto**.
- "Waiting for it to send a position": the GPS is plugged in but has sent no position yet. Wait a minute. If it never sends one, it may not send standard NMEA data.
- "No fix yet. It needs a view of the sky.": take it outside, with a clear view of the sky, and wait.

**Wi-Fi misses networks, channels or 6 GHz.** Set the Pi's own Wi-Fi country: log in and run `sudo raspi-config nonint do_wifi_country US`, with your own two-letter country code in place of `US`. **Settings > Country** in Quartermaster is a different setting. It sets the channels that nodes use and that Deep scan listens on, and it does not change the Pi's Wi-Fi country.

**Quartermaster closed.** Restart the Pi with `sudo reboot`, or on a ready image start it with `sudo systemctl start quartermaster@_quartermaster.service`.

**Power problems.** When the power supply is too weak, the Pi reports under-voltage. During a wardrive, the Hardware screen then shows "USB power ran short", with the reason "The Pi reports under-voltage". Use a stronger power supply, and a powered USB hub for the adapters.

**RaspyJack on the same card.** Only one app at a time can use the screen and the buttons. Stop RaspyJack's display service before you start Quartermaster. See [If you already use RaspyJack](#if-you-already-use-raspyjack).

**Messages that ask you to restart, update or reinstall.**

| Where a message says | What to do on a Pi |
| --- | --- |
| Restart the Pi once | Restart the Pi with `sudo reboot`. |
| Update Quartermaster | [Install the new Pi package](#install-the-new-pi-package), then restart the Pi. |
| Reinstall Quartermaster | Run the commands of step 3 of the [manual install](#install-on-a-card-you-already-use), but type the last one with `--reinstall`: `sha256sum --check SHA256SUMS && sudo apt install --reinstall ./quartermaster-pi_1.5.4_all.deb`. Then restart the Pi. |
| Radio helper not found. Reinstall the Pi package from GitHub. | Run `sudo systemctl enable --now quartermaster-radio.socket`. If the message stays, reinstall the Pi package as the line above shows. |

[[Troubleshooting]] has more.

## Check the build

Log in to the Pi and use these commands:

| What | On a ready image | After a manual install |
| --- | --- | --- |
| The version | `quartermaster --version` | `quartermaster --version` |
| The HAT the image was made for, and the day it was built | `cat /etc/quartermaster/image-release` | |
| The display setting, Wi-Fi adapters and GPS ports Quartermaster can see | `quartermaster --probe` | `quartermaster --probe` |
| The reason, when something goes wrong | `sudo cat ~/quartermaster/errors.log` | `cat ~/quartermaster/errors.log` |
| The app's own log | `sudo journalctl -b -u quartermaster@_quartermaster.service` | `journalctl -b -u "quartermaster@$USER.service"` |

`quartermaster --probe` shows the display setting, not the HAT on the Pi. To check the screen itself, look for readable text, the right colors, and all four edges of the menu. Both HATs use SPI0 CE0, so `/dev/spidev0.0` must exist.

A full check of a new build tries every joystick direction, the joystick press, **K1**, **K2** and **K3**, a GPS fix, a saved drive, and a restart back to the menu.

## Build the Pi package from source

The release tag holds the source of this version. On Raspberry Pi OS or Debian Trixie, install the build tools, check out the tag and build:

```sh
sudo apt install git python3 dpkg
git clone --branch pi-v1.5.4 --depth 1 https://github.com/valleytechsolutions/Quartermaster.git
cd Quartermaster
python3 tools/build_deb.py --target pi
sudo raspi-config nonint do_spi 0
sudo apt install ./build/quartermaster-pi_1.5.4_all.deb
```

The Pi package is written to `build/`. Then choose the display setting and the service as in steps 4 and 5 of [Install on a card you already use](#install-on-a-card-you-already-use), and restart the Pi.

## Waveshare rotation and HG HAT support

Version 1.5.4 adds **Settings > WAVESHARE DIY** with display rotation and optional HG board status.
The HG board profile is experimental and opt-in.
The rotation choices are 0, 90, 180 and 270 degrees; the HAT joystick follows the picture.
HG support targets the **Raspberry Pi Zero 2 W** with either supported Waveshare LCD HAT.

See [[Waveshare display rotation|Waveshare-display-rotation]] and [[HG HAT setup|HG-HAT]]. Physical
acceptance is still pending. These DIY changes do not apply to CardputerZero; its separate
[[PALPack]] profile uses a USB scanner and GPIO GPS.

## Remove the DIY version

```sh
sudo apt remove quartermaster-pi
```

Your logs and settings stay where they are.

[DIY guide in the repo](https://github.com/valleytechsolutions/Quartermaster/blob/main/docs/diy.md) · [[First drive and controls|First-drive-and-controls]] · [[Troubleshooting]]
