# Quartermaster 1.5.12

[CardputerZero release](https://github.com/valleytechsolutions/Quartermaster/releases/tag/v1.5.12) · [Waveshare DIY release](https://github.com/valleytechsolutions/Quartermaster/releases/tag/pi-v1.5.12)

Use the CardputerZero package for the CardputerZero and the separate Raspberry Pi package or HAT-specific image for DIY. The stock CardputerZero listing remains **WARD**. Store catalogs and regional mirrors may refresh at different times; check the app's About version and the package checksum. DIY images remain prereleases pending their physical acceptance checks.

## What changed

- **Coordinated channel assignments.** Auto, Popular + full sweeps and Full + popular (2 USB) now divide permitted Wi-Fi frequencies between eligible USB radios and verified supported nodes. Assignments respect hardware capabilities, regulatory limits and each radio's selected bands. Stock hardware retains ordinary scanning. Internal Wi-Fi keeps its internet role; GPS and Bluetooth retain their existing connections and settings. Monitor and Direct scans remain separate paths, and Monitor stays Off by default.
- **Coverage through receiver changes.** Fresh completion evidence qualifies each assignment. Supported radio arrivals, removals and recoveries rebuild the plan with bounded retries. Healthy radios retain coverage until replacement work is confirmed, so brief handoff overlap is intentional. Missing bands, independent receivers, uncertain cleanup and exhausted retries remain visible instead of appearing as confirmed sharing. Only recognized C5 nodes receive 5 GHz work; no supported ESP32 node receives 6 GHz.
- **Radio tuning without competing owners.** Shared USB scans apply and restore tuning through the same exclusive helper lease. Stop, app exit and recovery preserve restoration records. Older helpers report unavailable tuning instead of starting a competing session. Fresh eligible cached observations remain available during narrower requested visits, without counting them as evidence for unrequested channels.
- **Saved uploads from one request.** Upload all saved keeps a bounded batch across accepted service jobs, retries and app restarts. WDGWars processing no longer prevents later eligible files from being submitted. Upload this log limits the request to that file. Confirmed receipts and multipart progress are retained, changed files require review, and active recordings and local records without GPS remain excluded. Server rejection and exhausted retries are reported.
- **Scout recovery and identity.** Previously verified Scout sessions can reconnect after supported interruptions during recording, within a two-attempt activity budget. Stop, intentional disconnects and ownership changes prevent reopening. Ambiguous transport state retains its required quiet wait. Verified Companion identities survive recording boundaries, assignments respect verified firmware channel limits, and a completed shutdown is distinguished from a transport failure. Saved offline nodes are labeled as saved records without guessing their hardware type or merging distinct identities.
- **Experimental Companion work remains separate.** The CardputerZero-only Pingequa Companion protocol, observation timing and reversible GPIO migration source are included for development. The distributed Python transport does not include the timing-qualified native runtime, so the package does not establish equivalent Companion GPIO acceptance. Existing FLOW2 setups are not migrated, Scout is not flashed, and boot files and approval markers are not changed on installation. Companion migration, native wireless coordination, remote hub traffic and long-duration operation retain their documented acceptance requirements.
- **Hardware evidence.** A stationary CardputerZero test with two ALFA MT7921U adapters and an LC29H GPS confirmed distinct settled frequency sets across both USB radios and the internal radio, covering all 98 enabled frequencies in that setup with no missing or duplicate assignments. Both USB radios completed scans, GPS recorded no losses, and Stop + save completed. This is a short functional check, not a performance comparison or a guarantee of USB, GPS or RF reliability on other hardware.

## Use the new behavior

1. Keep your existing band preferences. Channel sharing is now common to **Auto**, **Popular + full sweeps**, and **Full + popular (2 USB)**.
2. Leave Monitor and Direct scans Off to use this coordinator. Radio tuning can retain its existing setting.
3. Connect your supported receivers normally, start Wardrive or Recon, and inspect **Hardware > Channel priority** for confirmed assignment status.
4. Use **Upload all saved** once for an authorized batch of eligible saved files. Processing and retries continue within their documented bounds; rejection or exhausted retries still need attention.

See [channel priority](Channel-priority), [uploads](Uploads), [Scout GPIO recovery](Scout-GPIO-Flow) and [Companion limitations](Scout-Companion) for details. A shared assignment is not simultaneous reception on every channel and does not guarantee more networks or faster physical scanning. Bluetooth, GPS, ADS-B and LoRa keep their separate recording roles.

## Upgrade boundaries

Saved settings, logs and credentials are retained. Monitor remains Off by default. Installing this application does not flash a node, migrate a working FLOW2 Scout, modify its boot configuration or install the private native Companion runtime. Matching candidate hub and leaf firmware is required for native wireless coordination; older firmware remains independent.

The current translation packs remain subject to fluent-speaker review. Native HackRF reception, the Companion migration and the DIY images retain their separate hardware acceptance requirements. Rendered screenshots use sample data and are not physical-test captures.
