# ESP Home Workspace

This folder is initialized for your NodeMCU/ESP8266 board work.

Suggested next step:
1) Add your ESPHome YAML (example included below).
2) Install ESPHome: `pip install esphome`
3) Flash over USB: `esphome run temperature-display.yaml`

## Typical serial monitor
- Device: `/dev/cu.usbserial-0001` (macOS)

## Notes
- Current board logs indicate an ESPHome-based DHT + OLED setup.
- Keep your pin assignments in sync with your existing wiring.
