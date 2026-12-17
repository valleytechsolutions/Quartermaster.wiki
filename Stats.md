**Stats** shows your own numbers and ranks on WiGLE, WDGWars and Wardrift, right on the handheld. The first page has all three sites. Then each site has a full page of its own. WiGLE and WDGWars are read with the upload keys you already have. Wardrift asks you to sign in once with your Wardrift account.

This page is for Quartermaster 1.5.7, on the CardputerZero and on a DIY Raspberry Pi. It is written for the CardputerZero first. The part **On a DIY Pi** near the end covers the Raspberry Pi.

> **Which version do you have?** The **About** screen shows it. About is the last line of **Settings**. Stats is new in 1.4.17. Older versions have no Stats. Their menu has a **Keys** tile instead. See [[CardputerZero installation|CardputerZero-installation]] or [[DIY Raspberry Pi|DIY-Raspberry-Pi]] to update.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/stats.png" width="320" alt="The first Stats page: WiGLE with 48,211 Wi-Fi networks, WDGWars with 39,174 found and Wardrift with 41,077 networks, each with how much it grew this week">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/stats-wigle.png" width="320" alt="The WiGLE page: 48,211 Wi-Fi networks, world rank 1,520 and month rank 88, this month against last month, and six more numbers">
</p>

## Where to find it

Press **T** on the menu. **Stats** is the tile between **Settings** and **Node**. The line under the tile says how many of the three sites are linked, such as **2 of 3 linked**.

Stats took the place of **Keys** on the menu. **Keys** is now in **Settings**, the line above **About**. From the menu, press **S**, then move up twice with **F**. The list goes round to its end, so the second step lands on **Keys**. Press **OK**. The line shows how many of the 3 sites have a key, such as **2 of 3 set**.

**K** no longer does anything on the menu. It still opens **Keys** from the summary of a wardrive and from the **Uploads** screen. Before 1.4.17, Keys was a tile on the menu, with the key **K**.

| The menu | The end of Settings |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/home.png" width="300" alt="The CardputerZero menu: eight tiles, with Stats, key T, between Settings and Node, and 3 of 3 linked under it"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/settings-keys.png" width="300" alt="The end of Settings: Check for updates, then Keys with 2 of 3 set, then About"> |

On a DIY Pi, **Stats** is in the menu list, between **Settings** and **Node**, where **Keys** was. See [On a DIY Pi](#on-a-diy-pi).

## The four pages

Stats has four pages: **ALL**, **WiGLE**, **WDGWars** and **Wardrift**. The first has all three sites, each with its main number. After it, each site has a full page of its own. The tabs at the top show which page you are on.

| Key | What it does |
| --- | --- |
| **Z** and **C**, or the left and right arrows | The page before and the next page: ALL, WiGLE, WDGWars, Wardrift, and round again. |
| **F** and **X**, or the up and down arrows | On the first page: choose a site. |
| **OK** | On the first page: open the page of the chosen site. On the page of a site that is not linked yet: add its key, or sign in to Wardrift. When a site did not accept your key: open **Keys**. |
| **R** | **Refresh**: ask the sites again. On the first page it asks all of them. On the page of a site it asks only that one. See [How often the sites are asked](#how-often-the-sites-are-asked). |
| **D** | On the Wardrift page: sign out. After Wardrift ended the sign-in, **D** erases what is left of it. |
| **Esc** | Back to the menu. |

Every page shows its keys along the bottom.

## Link your sites

Stats reads your numbers from each site with your own account. A site is **linked** once Quartermaster can ask it: WiGLE and WDGWars when their key is saved, Wardrift when you are signed in.

- **WiGLE and WDGWars** answer with the keys you already use for uploads. If they are saved under **Settings > Keys**, there is nothing more to do. If not, open the page of the site and press **OK**. **Keys** opens on the right line. For WiGLE, you need both the API name and the API token. [[Logs and uploads|Logs-and-uploads]] says where to find each key.
- **Wardrift** is different. Its upload key can send logs, but it cannot read stats. So the Wardrift page asks you to sign in with your Wardrift account, once.

Signing in changes nothing about uploads. Your logs still go to Wardrift with the upload key from **Settings > Keys**.

## Sign in to Wardrift

1. Press **T** on the menu, then **Z** once. That is the Wardrift page.
2. Press **OK**. Type the name you sign in with at wardrift.net and press **OK**. The bar at the bottom says **OK Next**.
3. Type your password and press **OK**. The bar now says **OK Sign in**. The password shows as dots. The character you typed last shows for a moment, as on a phone, so you can catch a slip on the small keys.
4. The screen says "Signed in to Wardrift as", then your name. The page fills with your numbers.

In both text boxes, **Sym** and a key type the symbol printed on that key, and **Tab** opens a list of every symbol.

If Wardrift does not accept the name and password, press **OK** again. Your name is still in its box, so you only type the password again.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/stats-sign-in.png" width="320" alt="The Wardrift page before you sign in: it says that the upload key cannot read stats, with the button Press OK to sign in">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/stats-wardrift.png" width="320" alt="The Wardrift page: 41,077 networks, level 17 Ranger of the Technocracy, 640 exp to go to level 18, and six more numbers">
</p>

## Sign out of Wardrift

- **D** on the Wardrift page signs out. Quartermaster asks first. Then the sign-in and the saved Wardrift numbers are erased from the Cardputer.
- When Wardrift ends the sign-in, the page says "Wardrift ended the sign-in. Sign in again.", and the first page says "Sign in again". Press **OK** on the Wardrift page and sign in again. Your name is already filled in.
- If you do not want to sign in again, press **D**. The bar says **D Erase**. Quartermaster asks first, then erases your Wardrift name and the saved Wardrift numbers from the Cardputer.
- When storage is full or broken, a sign-out cannot be written down. The screen then says "Storage problem. Wardrift is back after a restart". Free some space and sign out again.

## What is kept on the device

Your Wardrift password goes to wardrift.net over a secure connection, and nowhere else. It is never saved, not on the Cardputer and not in a log. Quartermaster keeps only the sign-in that Wardrift gives back.

| File | What is in it |
| --- | --- |
| `~/.config/quartermaster/stats.json` | What Stats read last from each site, one number a day for the growth, and your Wardrift sign-in. Never your password. Only your user can read it. |
| `~/.config/quartermaster/logos` | The WiGLE and WDGWars logos that Stats read from the two sites. |

- Stats needs no new key. WiGLE and WDGWars are read with your upload keys, which stay in `~/.config/quartermaster/accounts.json`.
- The sites are asked only while Stats is open. The menu, a wardrive and Recon ask nothing.
- **D** on the Wardrift page erases the sign-in and the saved Wardrift numbers. See [Sign out of Wardrift](#sign-out-of-wardrift).
- Removing the app keeps `stats.json`, as it keeps your settings and keys.
- `stats.json` holds your Wardrift sign-in. Keep it to yourself, and never attach it to a problem report.

On a ready SD card image of the DIY version, these files are in another folder. See [On a DIY Pi](#on-a-diy-pi).

## The first page

Each site has a row with its logo, its name, who you are there and its main number:

| Site | Main number |
| --- | --- |
| WiGLE | **Wi-Fi networks**: the Wi-Fi networks you discovered with a GPS position. |
| WDGWars | **Total found**: your total on WDGWars. |
| Wardrift | **Networks**: the Wi-Fi access points you discovered. |

Beside the name, a green **▲** shows how much the main number grew this week, such as "▲ 2,607 this week". Quartermaster works this out itself:

- It keeps one number a day for each site, on the days you open Stats. So the growth shows from the second day on.
- Until there is a week of numbers, the growth says how many days it covers, such as "in 3 days".
- When you have not opened Stats for more than a week, the growth is the growth since then, with its own time, such as "▲ 2,211 in 21 days".
- Numbers that are themselves more than a week old show no growth, because it would not be the growth of now.
- On the first page, a long growth line is cut to the number alone, such as "▲ 123,456".

Choose a site with **F** and **X**, and press **OK** to open its page.

A site that has no numbers to show has a mark instead, such as **NO KEY**, and a few words under its name, such as "No key yet" or "Not signed in yet". When the numbers on the first page are saved ones, the words under the number say so, such as "Wi-Fi networks · saved". See [The marks](#the-marks).

## The page of a site

On the left are the logo, the name of the site and who you are there. Under them are the main number, how it grew, your ranks or groups, and one bar. On the right are six more numbers.

The top right corner shows how old the numbers are, such as "just now" or "3 h ago", and a mark such as **LIVE**. When the numbers are saved ones, their age is followed by the reason, such as "3 h ago · no internet", as long as there is room for it. When the main number has not grown this week, the page says when it last did, such as "Last new find 3 days ago".

**WiGLE**

- **World** and **Month** are your ranks. "▲12" beside a rank means you moved up 12 places since the rank before. "▼" means you moved down.
- The bar **Month vs last** holds WiGLE's count for you this month against last month, such as "14 / 22".
- **Bluetooth** and **Cell towers** are the Bluetooth devices and cell towers you discovered.
- **This month** and **Last month** are the two numbers of the bar.
- **Sightings** is every Wi-Fi sighting WiGLE has from you. It is a large number, so it is written short, such as "402.1K".
- **All Wi-Fi** is every Wi-Fi network you discovered, with or without a GPS position.

**WDGWars**

- Under the main number are your gang, and your level or the number of your badges. The level shows when the site gives one.
- The bar **New APs today** shows how many new Wi-Fi access points WDGWars counted for you today, out of its limit for one day, such as "812 / 5,000". From 80% of the limit, the bar turns amber.
- **Wi-Fi**, **Bluetooth**, **Aircraft** and **Mesh nodes** are what you found of each kind.
- **Badges** and **Rank** are your badges and your place.

**Wardrift**

- Under the name are your character and your username.
- Under the main number are your level with your class, and your faction.
- The bar is named after your next level, such as **To level 18**. It shows how much experience you still need, such as "640 exp to go".
- **Routes**, **Threats** and **Streak** are the routes you logged, the threats you flagged and how many days in a row you were out.
- **Level**, **Coin** and **To next level** are your level, your coin and the experience you still need.

A number that a site did not give shows as a dash. A number that is too long for its place is written short, such as "1.2M". One badge is "1 badge".

![The WDGWars page: 39,174 found, the gang and 3 badges, 812 of 5,000 new access points today, and six more numbers](https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/stats-wdgwars.png)

## How often the sites are asked

The sites are asked only while Stats is open. The menu, a wardrive and Recon ask nothing. A question that is on its way when you leave Stats still gets its answer, and the answer is kept for the next time.

- When you open Stats for the first time after a start, each linked site is asked, unless its numbers are less than 10 minutes old.
- While Stats stays open, WiGLE is asked again every 3 hours, and WDGWars and Wardrift every 30 minutes. WiGLE allows each account only a few questions a day, so it is asked less often.
- **R** asks at once, but each site at most once a minute. Sooner than that, the screen says "Just asked. Try again in a minute".
- After a try without internet, nothing was sent. So **R** can ask again after 5 seconds.
- When a site says it is busy, Quartermaster leaves it alone for 5 to 15 minutes, and **R** says how long to wait, such as "Try again in 14 min". After that time, the site is asked again by itself. A page with nothing saved yet says so: "It is asked again in 15 min."
- While a sign-in to Wardrift is on its way, **R** says "Already signing in".
- After you change a key, the site is asked with the new key by itself, at most a minute after it was last asked. Until then, its page says "Waiting to ask", or "Waiting" on a Pi.
- Without internet, a site is asked again after a minute.

## Without internet

Stats needs the internet, as uploads do. To get the Cardputer online, join Wi-Fi in the CardputerZero settings. Without the internet:

- The pages show the numbers they read last, with how old they are. The mark says **SAVED**, and the reason follows the age, such as "3 h ago · no internet".
- A site with nothing saved yet shows **NO ANSWER**, and its page says "No internet connection".
- While Stats is open, each site is asked again after a minute. Once you are online, you can also press **R**.

## The marks

The page of a site shows a mark in its top right corner. On the first page, a site without numbers shows its mark at the right of its row.

| Mark | What it means | What to do |
| --- | --- | --- |
| **LIVE** | The numbers came from the site the last time it was asked. | Nothing. |
| **READING** | The site is being asked now. | Wait a few seconds. |
| **SAVED** | The site could not be asked, so the page shows the numbers it gave last. Beside their age it says why: no internet, no answer or site error. | Check that the Cardputer is online, then press **R**. |
| **NO ANSWER** | The site gave no numbers, and none are saved yet. The page says what went wrong. | Check that the Cardputer is online, then press **R**. |
| **NO KEY** | There is no key for this site yet. | Open the page of the site, press **OK** and add the key. |
| **KEY REFUSED** | The site did not accept the key. | Press **OK** on the page of the site to open **Keys**, and check the key. For WiGLE, check both the API name and the API token. |
| **SIGN IN** | You are not signed in to Wardrift, or Wardrift ended the sign-in. | Press **OK** on the Wardrift page. |
| **SIGNING IN** | The sign-in is on its way to Wardrift. | Wait a few seconds. |

## The logos

The Wardrift logo comes with Quartermaster. The WiGLE logo is read from wigle.net and the WDGWars logo from wdgwars.pl, each the first time that site sends your stats. They are then kept on the Cardputer. Until then, a badge with the first two letters of the site stands in, such as **WI** for WiGLE and **WD** for WDGWars, as in the pictures on this page.

- There is nothing to set up.
- A site you have no key for is never asked, so it keeps its badge. So does a site that is busy or does not accept your key.
- Logos are read only while Stats is open, and only over a secure connection.
- When reading a logo did not work, it is tried again after an hour.
- A logo is read again after two weeks, so a site that changes its logo shows the new one.
- Each logo sits on a white square. A picture that would not show on it, such as an empty one or a white logo on a see-through background, is left out. So is one that is far too large. The lettered badge stays instead.

The Wardrift logo on the Stats pages belongs to [Wardrift](https://wardrift.net). The WiGLE and WDGWars logos, which the Stats pages read from the two sites, belong to [WiGLE](https://wigle.net) and [WDGWars](https://wdgwars.pl). See [[Credits]].

## On a DIY Pi

**Stats** is in the menu list, between **Settings** and **Node**, where **Keys** was. The line under the list says how many sites are linked. The four pages have their own layout on both HATs.

- **The pages.** Move the joystick left and right to go through the four pages. The dots beside the title show which page you are on.
- **The first page.** Move the joystick up and down to choose a site, and press **OK** to open its page. The 1.3inch HAT also has room for how much each site grew this week.
- **The page of a site.** The numbers are a list. Move the joystick up and down to scroll through it. The gold line at the right edge shows where you are in the list. When the numbers are saved ones, the list starts with the reason and with how old they are.
- Holding **K3** offers **Refresh**, which is **R** on the CardputerZero. On the Wardrift page it also offers **Sign out**, which is **D**, or **Erase** after Wardrift ended the sign-in. **Pan details** shows the CardputerZero page at its real size. The bottom line of a page names **K3** whenever it has something to offer there.
- **K2** goes back to the menu.

**Link a site on a Pi.** On the page of a site without a key, **OK** opens **Keys** on the right line. On the Wardrift page, **OK** opens the box for your username, then the box for your password. Hold **K3** for the keyboard on the screen, or type on a USB keyboard. On the keyboard, **✓** does what **OK** does. After a wrong password, your username is still in its box, so you only type the password again.

**Keys** itself is in **Settings**: open **Settings**, move the joystick up twice and press **OK**. Before 1.4.17, Keys was an item of the menu.

**The marks** are small words on a Pi: live, reading, saved, no answer, no key, refused, sign in and signing in. On its first page, the 1.44inch HAT has no room for the two longest, no answer and signing in. There the line under the name of the site says it. The page of a site always shows the mark.

**A network.** Stats needs the Pi to be online, as uploads do. To join a network, log in to the Pi and run `sudo nmtui`. See [[DIY Raspberry Pi|DIY-Raspberry-Pi]] for how to log in. Without a network, the pages show the numbers they read last.

**Where the files are.** On a ready SD card image, what Stats read last, your Wardrift sign-in and the logos are in `/var/lib/quartermaster/.config/quartermaster`, with your settings and upload keys. Like your settings and keys, the Stats file can only be read with `sudo`. After a manual install, they are in your home folder, as on the CardputerZero.

| Waveshare 1.44inch LCD HAT | Waveshare 1.3inch LCD HAT |
| --- | --- |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/128/stats.png" width="256" alt="Stats on the 1.44inch HAT, the first page: WiGLE with 48,211 Wi-Fi, WDGWars with 39,174 found and Wardrift with 41,077 networks"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/240/stats.png" width="240" alt="Stats on the 1.3inch HAT, the first page: the three sites with their main numbers and how much each grew this week"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/128/stats-wigle.png" width="256" alt="The WiGLE page on the 1.44inch HAT: 48,211 Wi-Fi networks, then the world rank, the month rank and this month against last month"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/240/stats-wigle.png" width="240" alt="The WiGLE page on the 1.3inch HAT: 48,211 Wi-Fi networks, the ranks, this month against last month and the first three of the six numbers"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/128/stats-wdgwars.png" width="256" alt="The WDGWars page on the 1.44inch HAT: 39,174 found, then the gang and the new access points of today"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/240/stats-wdgwars.png" width="240" alt="The WDGWars page on the 1.3inch HAT: 39,174 found, the gang, the new access points of today and the first four of the six numbers"> |
| <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/128/stats-wardrift.png" width="256" alt="The Wardrift page on the 1.44inch HAT: 41,077 networks, then the class, the faction and 640 exp to go to level 18"> | <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/v1.5.7/docs/screens/diy/240/stats-wardrift.png" width="240" alt="The Wardrift page on the 1.3inch HAT: 41,077 networks, the class, the faction, the next level and the first three of the six numbers"> |

## Troubleshooting

Stats says in a short message what went wrong, or what to wait for. Here is what each message means.

| Message | What it means |
| --- | --- |
| No internet connection | The Cardputer is offline. Join Wi-Fi in the CardputerZero settings, then press **R**. The page keeps the numbers it read last. |
| No answer in time | The site was too slow. Quartermaster asks again after a minute. |
| The clock is not set yet | The Cardputer's clock is not set yet. Quartermaster asks again after a minute. |
| Secure connection failed | The secure connection to the site could not be made. Check the date and time of the Cardputer, and the Wi-Fi you are on. An upload can say the same, as "Secure connection failed. Will try again". |
| Connection problem: the site closed the connection | The site, or the network on the way, ended the connection. Quartermaster asks again after a minute. "Connection problem: the answer could not be read" means the same for an answer that came only in part or made no sense. |
| WiGLE did not accept the name and token | Check your WiGLE API name and token under **Settings > Keys**. |
| WDGWars did not accept the key | Check your WDGWars API key under **Settings > Keys**. WiGLE can say the same: check its API name and token. |
| WiGLE asks to wait a while | WiGLE allows each account only a few questions a day. Quartermaster asks again in 15 minutes. WDGWars and Wardrift can say the same. |
| WiGLE is busy (503) | The site has a problem of its own. Quartermaster asks again in 5 minutes. WDGWars and Wardrift can say the same. |
| WiGLE answered 404 | The site answered with an error of its own, here number 404. Quartermaster asks again later. WDGWars and Wardrift can say the same. |
| WiGLE sent an answer this version cannot read | The site changed what it sends. Look for a newer version with **Settings > Check for updates**. WDGWars and Wardrift can say the same. |
| Wardrift did not accept that username and password | Check both, then press **OK** on the Wardrift page and sign in again. |
| Wardrift ended the sign-in. Sign in again | Press **OK** on the Wardrift page and sign in again. |
| Wardrift turned the question away | Wardrift did not answer the question this time. Quartermaster asks again in 5 minutes. |
| Wardrift turned the sign-in away. Try again later | Wardrift did not take the sign-in this time. It is not about your name or password. Wait a few minutes, then press **OK** on the Wardrift page again. |
| Just asked. Try again in a minute | **R** asks each site at most once a minute. After a site asked to wait, **R** says how long is left, such as "Try again in 14 min" or, at the end, "Try again in a minute". After a try without internet, **R** can ask again after 5 seconds, and until then it says "Just asked. Try again in a moment". |
| It is asked again in 15 min. | The site asked to be left alone for a while, and nothing is saved from it yet. Leave Stats open, or come back later. |
| Waiting to ask | You changed a key less than a minute after the site was last asked. Leave Stats open. The site is asked with the new key by itself within a minute. |
| Already reading | The site is being asked now. Wait a few seconds. |
| Already signing in | A sign-in to Wardrift is on its way. Wait a few seconds. |
| Sign in to Wardrift first | **R** on the Wardrift page has nothing to ask yet. Press **OK** there and sign in. |
| Add a key under Settings > Keys first | No site is linked yet. On the page of WiGLE or WDGWars, it means that site has no key yet. See [Link your sites](#link-your-sites). |
| Storage problem. Wardrift is back after a restart | A sign-out or an erase could not be written to storage, which is full or broken. Free some space, then press **D** on the Wardrift page again. |

**A logo stays a lettered badge.** This is not a fault. The WiGLE and WDGWars logos are read the first time that site sends your stats, and tried again after an hour when that did not work. A site you have no key for keeps its badge, and so does a site that is busy or does not accept your key. See [The logos](#the-logos).

**There is no Stats tile, and the menu has a Keys tile.** You have a version older than 1.4.17. Check **Settings > About**, then update. See [[CardputerZero installation|CardputerZero-installation]] or [[DIY Raspberry Pi|DIY-Raspberry-Pi]].

**K does nothing on the menu.** From 1.4.17, **Keys** is in **Settings**, the line above **About**. Press **S** and move up twice. See [Where to find it](#where-to-find-it).

**On a DIY Pi,** the messages are the same. To ask a site again, hold **K3** and choose **Refresh**. To join a network, log in to the Pi and run `sudo nmtui`.

If you report a problem, attach `~/quartermaster/errors.log`, and never `stats.json` or `accounts.json`. [Quartermaster issues](https://github.com/valleytechsolutions/Quartermaster/issues)

## More detail

The project's own pages: [Stats](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.7/docs/guide/stats.md) · [Uploads](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.7/docs/guide/uploads.md) · [Stats messages](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.7/docs/guide/troubleshooting.md#stats-messages)

See also [[Logs and uploads|Logs-and-uploads]] · [[Settings and alerts|Settings-and-alerts]] · [[Troubleshooting]]
