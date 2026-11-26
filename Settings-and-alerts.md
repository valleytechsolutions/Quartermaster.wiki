Open **Settings** to change a drive. Start with the defaults, then adjust the setting that matches what you want to record.

| Group | What it changes |
| --- | --- |
| Scanning | Select onboard, USB, or all Wi-Fi adapters. Set the bands to keep, minimum signal, and pause between sweeps. Enable Bluetooth and choose whether to retain random BLE addresses. |
| Nodes and country | Add, rename, update, or remove external ESP32-C5 nodes. Set the country so the node channel plan and Cardputer LoRa cap use the appropriate local profiles. |
| GPS | Select automatic GPS discovery, `gpsd`, or a specific receiver. A stricter accuracy threshold can delay the start of logging. CardputerZero also exposes Cap/Grove receiver options. |
| Logging | **Closest + furthest** retains the strongest and weakest observations; signal is a proxy for distance. **Full track** logs additional observations using configured signal, movement, and time thresholds. Use **Ignored networks** to leave specified names or addresses out of logs. |
| Uploads | Choose automatic sending or **Only when asked**. Enter credentials separately under **Keys**. |
| Screen | Pick which radios appear in the live list, whether a drive starts at launch, and whether the boot animation plays. |
| Drive alerts and Recon | Select device categories, the required strength of evidence, and banner or tone preferences. These options control notifications. |

## Drive Alerts and Recon

Drive Alerts display selected findings from observations a wardrive already received. An alert can be a weak hint, medium evidence, or a stronger signature. Similar products share radio components and names. Open the details to see why the app classified an observation before drawing a conclusion.

Recon runs as a separate session. It can help you inventory your own wireless devices, review possible trackers and notice anomalous network behavior. Stop a wardrive before entering Recon. Recon and Drive Alerts save findings locally in separate files.

**Deep scan** is an optional passive monitoring mode, off by default. A compatible external USB adapter can listen to Wi-Fi management frames to add context such as bursts of disconnect messages or conflicting network advertisements. Ordinary Wi-Fi and Bluetooth logging works with the default scan settings.

For the full settings table, default values, and version-specific choices, see the maintained reference. [Settings reference](https://github.com/valleytechsolutions/Quartermaster#settings) · [[Files and exports|Logs-and-uploads]]
