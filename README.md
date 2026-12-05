# Tapo P110 (India) → ESPHome

Flash ESPHome onto the TP-Link Tapo P110 (India, hardware IN/1.0) for fully local control in Home Assistant, with no TP-Link cloud. Relay, button, both LEDs and BL0937 energy monitoring all work.

The Indian P110 v1.0 uses an **ESP32-C2 with 2 MB flash**. Some newer revisions are reported to use a Realtek RTL8710 instead. **Open the plug and check the chip before you start.** If it's Realtek, this guide does not apply; use LibreTiny (ESPHome `rtl87xx`) or OpenBeken.

> ⚠️ **Safety:** do all of this with the plug **off mains**. The board has tiny 0402 SMD parts that are easy to bridge or knock off. If you're not comfortable with fine soldering, use a pogo-pin clip or skip this.

## Tools

- USB-UART adapter (CP2102 / CH340 / FT232), jumper set to **3.3V**
- Spudger or thin plastic pry tool
- Fine-tip soldering iron, flux, 30 AWG wire (or a 3D-printed pogo-pin clip)
- Jumper wire for GPIO9 → GND (boot mode)
- Multimeter
- Optional: separate 3.3V supply (AMS1117) if the adapter browns out
- `esptool` (`pip install esptool`) and the ESPHome dashboard

## Opening the plug

1. Unplug it from the wall.
2. Press firmly on all the corners to loosen the clips.
3. Push a spudger into the seam and lever it upward. Go gently.
4. Read the chip marking: ESP32-C2 → carry on.
5. Find the 3V3, GND, TX, RX and GPIO9 pads. Trace them with a multimeter if they aren't labelled.

## Wiring

| USB-UART | Plug pad | Note |
|---|---|---|
| 3V3 | 3V3 | **3.3V only**; 5V damages the ESP32-C2 |
| GND | GND | Common ground |
| TX | RX | Crossed over |
| RX | TX | Crossed over |
| — | GPIO9 → GND | Hold low while powering up = download mode. Remove after flashing. |

```
 USB-UART (3.3V)              Tapo P110 board (ESP32-C2)
 ┌────────────┐               ┌──────────────────────┐
 │        3V3 ├───────────────┤ 3V3                  │
 │        GND ├───────────────┤ GND                  │
 │         TX ├───────────────┤ RX                   │
 │         RX ├───────────────┤ TX                   │
 └────────────┘               │ GPIO9 ──┐            │
                              └─────────┼────────────┘
                                        ⏚  (GND only at power-up)
```

## Back up and flash

Replace `COM5` with your port (`/dev/ttyUSB0` on Linux, `/dev/cu.usbserial-*` on macOS).

```bash
pip install esptool

# 1. Confirm the chip (expect ESP32-C2, 2MB)
esptool.py --chip esp32c2 -p COM5 flash_id

# 2. Back up the stock firmware (your only way back to Tapo firmware)
esptool.py --chip esp32c2 -p COM5 read_flash 0 0x200000 tapo_p110_stock.bin

# 3. Flash ESPHome (ESPHome dashboard: Install → Manual download → Factory format)
esptool.py --chip esp32c2 -p COM5 write_flash 0x0 tapo-p110.factory.bin

# Restore stock later if needed
esptool.py --chip esp32c2 -p COM5 write_flash 0x0 tapo_p110_stock.bin
```

If esptool can't connect, power-cycle into download mode (GPIO9 held low) before each command.

## Config

See [`tapo-p110.yaml`](tapo-p110.yaml). Copy `secrets.yaml.example` to `secrets.yaml` and fill it in.

| Function | GPIO |
|---|---|
| Relay | GPIO5 |
| Button | GPIO2 (pull-up, inverted) |
| Green LED (status) | GPIO6 |
| Red LED (follows relay) | GPIO7 |
| BL0937 SEL | GPIO4 (inverted) |
| BL0937 CF | GPIO1 |
| BL0937 CF1 | GPIO0 |

## First boot and calibration

1. Remove the GPIO9 jumper and power-cycle it from the adapter, still off mains.
2. It joins your Wi-Fi, or opens the `tapo_plug` hotspot if it can't.
3. Adopt it in Home Assistant (Settings → Devices → ESPHome).
4. Test the relay and button, then remove the wires, close the case and plug it into mains.
5. **Voltage:** multiply `bl0937_voltage_divider` by (meter reading ÷ ESPHome reading).
6. **Current:** with a known resistive load, multiply `bl0937_current_resistor` by (ESPHome reading ÷ meter reading).
7. Later updates go over Wi-Fi (OTA).

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Failed to connect` | Not in download mode, or TX/RX swapped | Hold GPIO9 to GND at power-up; swap TX and RX |
| Resets or brownout while flashing | Weak 3.3V from the adapter | Use a separate 3.3V supply with grounds joined |
| No ESP detected | Newer Realtek board | Use LibreTiny or OpenBeken |
| No Wi-Fi after boot | Wrong secrets | Join the `tapo_plug` hotspot and use the captive portal |
| Power readings off | Uncalibrated BL0937 | Adjust divider and resistor values |

## Credits

Pinout, chip detection and the base config come from **Tech Fr3ak** and the Tapo P110 thread on the Home Automation India Discord. Teardown video: https://youtube.com/watch?v=JUC7CJvHgPI

## Disclaimer

Opening and modifying a mains device voids its warranty and carries risk of fire and electric shock. You do this at your own risk.
