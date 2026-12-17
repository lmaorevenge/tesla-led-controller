# tesla-led-controller

A single-page Bluetooth controller for `LEDDMX-xx` LED controllers (the ones the "LED LAMP" app drives).
Spike / prototype: color, brightness, on/off, the controller's 210 built-in effects, and per-light or all-lights control.

## Use it (iPhone)

1. Install the **Bluefy** browser from the App Store (Safari and Chrome on iPhone have no Web Bluetooth).
2. Fully close the LED LAMP app. Each light accepts only one connection at a time.
3. Open the page URL in Bluefy, tap **+ Add a light**, pick a light. Repeat for the second one.
4. Tick which lights a command should go to (one, or both).

## Protocol

Service `ffe0`, characteristic `ffe1`, write-without-response, 9-byte frames:

| Command | Bytes |
|---|---|
| Power on / off | `7B 00 04 01\|00 00 00 FF 00 BF` |
| Color | `7B FF 07 RR GG BB 00 FF BF` |
| Brightness (pct) | `7B FF 01 (pct*32/100) pct 00 FF FF BF` |
| Effect 1-210 | `7B FF 03 idx FF FF FF FF BF` |

The power frames were verified by others on a `LEDDMX-03` unit, not yet on `LEDDMX-00`; the page has a
"Power command style" selector and a raw-bytes box for troubleshooting. Protocol notes come from
`heditrigui/wall-led` and `user154lt/LEDDMX-00`.
