Start with the built-in Wi-Fi and Bluetooth radios and a GPS. One short recording is enough to check the hardware, confirm a GPS fix, and make sure you can find the log later.

## Record a drive

1. Plug in the GPS. For a USB receiver, give it a clear view of the sky. Open **Hardware** and look for the selected GPS source, satellites or fix, and detected Wi-Fi adapters.
2. Return to the menu and choose **Wardrive**. On a CardputerZero, **W** jumps there. The dashboard waits for a usable GPS fix and clock before it opens a log. At the first qualifying fix, the timer and counts start.
3. Check the Wi-Fi and Bluetooth counts. Supported USB radios can join or leave during a drive. Location logging pauses if the fix is lost and resumes when it returns.
4. Press **OK** on the wardrive dashboard. Choose **Stop + save** and confirm. Review the session summary, then open **Logs** and choose the new file. A drive stopped before its first usable fix has no observations to save.
5. To send the file, add credentials for the service you use under **Keys**. You can also leave the file on the device and copy it later. [[Logs and uploads|Logs-and-uploads]]

## Controls

| Action | CardputerZero | Waveshare HAT |
| --- | --- | --- |
| Move through a list or choice | Arrows, or **F / X / Z / C** for up / down / left / right outside text fields | Move the joystick |
| Open or confirm | **OK** or **Enter** | Press the stick or **K1** |
| Go back | **Esc** | **K2** |
| See actions for this screen | Shortcuts along the bottom of each screen | **K3** |
| Enter a key, name, or other text | Type. Use **Sym** for printed symbols or **Tab** for the symbol list | **K3** in a text field opens the on-screen keyboard. A USB keyboard also works. |
| Read a wider detail screen | Open its detail view | **K3 → Pan details**, then move the stick. **K2** returns to navigation. |

On the CardputerZero menu, **W** opens Wardrive, **R** Recon, **L** Logs, **U** Uploads, **H** Hardware, **S** Settings, **K** Keys and **A** About. On the wardrive dashboard, **Tab** changes the live list between Wi-Fi, Bluetooth or both. That choice only changes what the dashboard displays.

On the HAT, use **K3** to discover actions that would normally use a dedicated keyboard shortcut. Use the phone setup page for long upload keys. [[Settings and alerts|Settings-and-alerts]] · [Project controls reference](https://github.com/valleytechsolutions/Quartermaster#controls)
