# Quartermaster 1.5.8

Quartermaster 1.5.8 improves upload follow-up, interrupted Scout connections, optional radio assignments and startup cleanup. Existing recordings, saved settings, keys, node firmware and GPS setup are retained. Standard CardputerZero operation remains the default; Scout host setup is still an explicit opt-in action. Scout remains CardputerZero-only, and Waveshare hardware remains in the separate DIY package.

## What changed

| Area | Behavior in 1.5.8 | Guide |
| --- | --- | --- |
| WDGWars queued imports | One Upload press follows the accepted job with bounded status checks, including Manual mode. It does not start unrelated waiting files or resend queued data. | [[Uploads]] |
| Upload receipts and damaged history | Ambiguous mesh counts stay unconfirmed. Confirmed receipts are retained, damaged history is privately backed up, and uncertain deliveries require review before a targeted retry. | [[Upload history recovery|Uploads#recovering-upload-history]] |
| Scout C5 connection | After Stop + save, explicit Recover C5 waits for the previous session to expire and verifies a fresh link without replaying an ambiguous request. GPS keeps its separate ownership and UART. | [[Scout recovery|Scout-GPIO-Flow#if-the-link-is-interrupted]] |
| Wi-Fi band assignment | Auto (no limit), single-band “only” choices and combined-band choices are explicit. Eligible USB monitors retain passive listening within chosen bands; restricted ordinary scans retain useful errors. | [[Wi-Fi adapters|Wi-Fi-adapters]] |
| Monitor coverage checks | Debug all USB temporarily tests each eligible USB monitor's full enabled-channel list. Planned and measured coverage are shown separately. | [[USB monitor mode|USB-monitor-mode#usb-monitor-debug]] |
| Failed worker startup | Already-started sources are stopped, accepted observations are preserved, and radio ownership is released when a Wardrive or Recon worker cannot start. Failed USB worker starts can retry on a later refresh. | [Full changelog](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.8/CHANGELOG.md#158) |

## Update the correct package

- **CardputerZero:** follow [[CardputerZero installation|CardputerZero-installation]] or use the [1.5.8 CardputerZero release](https://github.com/valleytechsolutions/Quartermaster/releases/tag/v1.5.8). The official stock-store share code is **WARD**. Store catalogs can update separately; check Settings > About after installing.
- **Waveshare DIY:** follow [[DIY Raspberry Pi|DIY-Raspberry-Pi]] and use the [1.5.8 Pi release](https://github.com/valleytechsolutions/Quartermaster/releases/tag/pi-v1.5.8). Its package and the two HAT images are separate from the CardputerZero package. DIY images remain prereleases pending hardware acceptance.
- **Existing Scout installation:** this app update retains the existing node firmware and host setup. No reflash is required just to receive the application fixes. First installation still uses the detached USB flasher and the explicit [[host setup|Scout-GPIO-Flow#first-installation-on-cardputerzero]].

## Evidence and limits

The [[Scout hardware acceptance table|Scout-GPIO-Flow#what-has-been-checked-on-hardware]] retains the measured 1.5.7 results, including GPS gaps and USB scan failures in one mixed-adapter recording. A 1.5.8 release-candidate check saved 114 coordinate-bearing rows with live Scout/GPS, and a separate diagnostic check observed both USB monitors visiting 2.4, 5 and 6 GHz while internal Wi-Fi carried internet access. These short checks do not establish a network-count improvement or uninterrupted operation under every load.

Explicit recovery, new adapter assignments and queued service processing still need broader field acceptance. Scout's existing 65,535-native-record session limit remains; automatic renewal is not included. Debug all USB can increase CPU and USB work and should be used as a diagnostic choice. No extra alert-volume adjustment is included in 1.5.8.

The [release changelog](https://github.com/valleytechsolutions/Quartermaster/blob/v1.5.8/CHANGELOG.md#158) describes the software changes. A successful software check does not replace a physical radio, GPS, audio or upload-service check.
