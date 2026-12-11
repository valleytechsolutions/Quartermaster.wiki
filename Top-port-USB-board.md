A USB-EXPANSION board puts one more USB socket on the top port of the CardputerZero. This page shows how to fit it, how to switch it on in Quartermaster, and what works on it.

This page is for Quartermaster 1.5.2 on the CardputerZero. A DIY Raspberry Pi has no top port and does not need the board.

<p align="center">
  <img src="https://raw.githubusercontent.com/valleytechsolutions/Quartermaster/main/docs/screens/top-usb-board.jpg" width="480" alt="A USB-EXPANSION board on the top port of a CardputerZero, with a USB Wi-Fi adapter in its socket">
</p>

## What the board is

The CardputerZero has a USB hub inside with four ports. Three are in use. The two data pins of the fourth port, **D+** and **D-**, are on the top port, next to **5V** and **GND**. The board connects those four pins to a USB socket.

| Pin of the top port | What the board uses it for |
| --- | --- |
| 5V | Power for the device in the socket |
| GND | Ground |
| D- | USB data |
| D+ | USB data |

## Fit the board and switch it on

The pins are GPIO pins until Quartermaster switches them to USB. Until then, a device in the socket shows nothing.

1. Push the board onto the top port. Its **5V**, **GND**, **D-** and **D+** labels sit over the pins with the same names.
2. Open **Settings**, go to **GPS**, and set **Top port USB** to **On**.
3. Plug your device into the socket of the board.

Quartermaster now switches the pins to USB each time it starts, and keeps the 5 V of the top port on. You set this once.

## What works on the board

| Device | On the board |
| --- | --- |
| USB Wi-Fi adapters, for example an ALFA tri-band adapter (MT7921U) | Yes. Full USB 2.0 speed, 2.4, 5 and 6 GHz. |
| A USB hub with more devices on it | Yes. Use a powered hub for more than one big adapter. |
| ESP32 nodes, RTL-SDR sticks, USB LoRa sticks | Yes, like on any USB port. |
| A slow (12 Mbit/s) USB serial device, for example a USB GPS with a CP2104 chip | No. Plug it into a regular USB port. |

A device on the board shows up on the **Hardware** screen (**H**) like a device on any other USB port, and a wardrive uses it in the same way.

**About slow USB serial devices.** A USB GPS with a CP2104 chip was found on the board but could not be opened there. It also left the USB hub of the CardputerZero stuck: nothing that was plugged in after that was found, on any port, until a restart. The same GPS works on a regular USB port. If devices stop showing up after you tried one on the board, take it off the board and restart the CardputerZero.

## The board and a Cap LoRa-1262

The Cap LoRa-1262 uses the same two pins, so only one of the two can be on the top port at a time. You do not have to change the setting when you swap them.

- With **Top port USB** **On**, Quartermaster first looks for a cap each time it starts. It makes the pins a USB port only when no cap answers.
- With a cap fitted, the pins stay as the cap needs them. The LoRa radio and the GPS of the cap work as always.
- If you turn **Top port USB** **On** while a cap is fitted, Quartermaster says "A LoRa cap is fitted. It uses these pins."

## Power

The socket is a port of the CardputerZero's own hub, so a device on it shares the power of the CardputerZero with the other USB devices. One adapter is fine. For more than one big adapter, use a powered USB hub. Power guard watches a device on the board like any other.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| Nothing in the socket is found | Check that **Settings > GPS > Top port USB** is **On**, and that no Cap LoRa-1262 is fitted. Then look at **Hardware** (**H**). |
| There is no **Top port USB** setting | You have a version older than 1.5.2. Check **Settings > About** and update. |
| A device on the board was found, then nothing new is found on any port | The hub is stuck. Take the device off the board and restart the CardputerZero. Put slow USB serial devices, such as a USB GPS, on a regular USB port. |
| "A LoRa cap is fitted. It uses these pins." | Take the cap off to use the board. Both use the same pins. |

To check from a terminal, run `lsusb -t`. A device on the board is on **Port 004** of the hub, and a fast device has **480M** at the end of its line.

More about USB power is in the guide: [Power and USB hubs](https://github.com/valleytechsolutions/Quartermaster/blob/main/docs/guide/power.md#a-usb-port-on-the-top-port).
