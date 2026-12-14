# Rotate a Waveshare DIY display

**Development builds only:** [combined draft PR #25](https://github.com/valleytechsolutions/Quartermaster/pull/25)
and [DIY-only review PR #26](https://github.com/valleytechsolutions/Quartermaster/pull/26).
This setting is not in the published 1.5.3 images. Physical display acceptance remains pending.

It applies to the **Waveshare 1.44inch LCD HAT (128x128)** and **1.3inch LCD HAT (240x240)**.
It does not appear on CardputerZero or R36MAX and does not change their display or keyboard.
The optional [[HG HAT|HG-HAT]] profile is specifically for a Raspberry Pi Zero 2 W.

1. Open **Settings** and scroll to **WAVESHARE DIY**.
2. Open **Display rotation**.
3. Choose **0, 90, 180 or 270 degrees**, clockwise relative to the normal view.
4. Turn the handheld to suit the antennas. The picture updates immediately and the choice is saved.

The HAT joystick follows the rotated picture, including held directions. K1, K2, K3 and the
joystick press keep their normal actions. USB keyboard arrows continue to mean screen up/down/
left/right. No stretching or cropping is added to the native square layout.

The same rotation works when Quartermaster uses RaspyJack's inherited Waveshare display
connection. It affects Quartermaster only; it does not change the parent menu's orientation.

Choose **0 degrees** to restore the normal orientation. If you cannot use the menu, stop
Quartermaster and change only `hat_rotation` to `0` in its existing settings file. On ready DIY
images that file is `/var/lib/quartermaster/.config/quartermaster/config.json`. Preserve the rest
of the file. A manual installation uses the application account's `~/.config/quartermaster`.

Before promoting a build to stable, check all four orientations on both physical displays,
held joystick directions, a USB keyboard, the startup animation and persistence after restart.

[[DIY installation|DIY-Raspberry-Pi]] · [[HG HAT|HG-HAT]] · [[Settings and alerts|Settings-and-alerts]]
