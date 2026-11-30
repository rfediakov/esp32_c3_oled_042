# Field Hub Push Buttons

The Field Hub supports three external momentary push buttons. The board
already has `GPIO 5` and `GPIO 6` in use by its OLED, so use the exposed
`GPIO 0`, `GPIO 1`, and `GPIO 3` pads instead.

![ESP32-C3 board with the GPIO pad labels visible](../wifi_scanner/1d177fc7-02ac-4eec-9aa6-0750e535e4a7.jpeg)

## Button assignments

| Button | Connect one side to | Connect the other side to | Action |
|---|---:|---|---|
| Mode | `GPIO 0` | `GND` | Cycle Auto → Wi-Fi → BLE → Assistant → Auto |
| Wi-Fi scan | `GPIO 1` | `GND` | Start a Wi-Fi scan |
| BLE scan | `GPIO 3` | `GND` | Start a Bluetooth LE scan |

The button action happens once per press. The display mode is saved and
restored after a restart. A scan button is ignored while the other radio scan
is running.

## Wiring

1. Disconnect USB power before soldering or wiring.
2. Use three **normally-open momentary** push buttons. For a common 4-pin
   tactile switch, use one pin from each internally-connected side; check with
   a continuity meter if unsure.
3. Connect each button between its assigned GPIO pad and any board pad marked
   `GND`. All three buttons may share the same ground connection:

   ```text
   GPIO 0 ──[ Mode button ]────┐
   GPIO 1 ──[ Wi-Fi button ]───┼── GND
   GPIO 3 ──[ BLE button ]─────┘
   ```

4. No external pull-up resistors are needed. Firmware enables the ESP32's
   internal pull-ups; pressing a button connects its GPIO to ground.
5. Double-check that the wires go to the board pads labeled `0`, `1`, `3`,
   and `GND` before reconnecting USB. Board orientation can vary, so follow the
   silkscreen rather than the photo's left/right direction.

Do **not** connect a button GPIO to `3V3` or `5V`; the inputs are active-low.
Do not use GPIO 5/6 (OLED), GPIO 2/8/9 (boot-strapping pins), or the pads
marked `RST` or `BOOT` for these controls.

## Using the buttons

- Press **Mode** repeatedly to select the OLED view. Auto mode rotates among
  the Wi-Fi scanner, BLE scanner, and assistant animation.
- Press **Wi-Fi scan** to request a fresh network scan.
- Press **BLE scan** to request a fresh BLE advertisement scan.

The web dashboard remains available over the open access point. Anyone nearby
can join it and control the device.
