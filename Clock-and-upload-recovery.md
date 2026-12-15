# Clock and upload recovery

Quartermaster 1.5.5 makes clock problems visible and offers a user-controlled repair on CardputerZero. Saved logs and keys are retained.

## WiGLE clock error

On CardputerZero, open **Settings > System clock** under **Uploads**. You can also press **I** in **Logs**, **Sites** or **Keys**. Both times are shown in UTC so a time zone difference does not trigger a warning. An amber **TIME!** in the status bar means the device clock and a GPS fix no older than five seconds disagree by more than two minutes. Check both against a trusted clock. Quartermaster never sets the device clock from GPS.

If **Network time (NTP)** is **Off**, stop recording and connect to the internet. Press **OK**, select **Enable** and confirm. This asks the OS to keep network time on. The default choice is **Cancel**. Press **R** to check again. Wait for **Synchronized** to say **Yes** and verify the date before retrying. If the OS denies the request, use the launcher or PuTTY steps below. A clock correction does not rewrite saved logs.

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


The **System clock** screen is CardputerZero-only. DIY users can check and repair network time through Raspberry Pi OS using the terminal instructions above. See [[Logs and uploads|Logs-and-uploads]] for other upload messages, account setup and retry controls.
