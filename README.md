# 🖥️ ESPHome PC Controller

Turn your Gaming PC into a fully integrated Home Assistant smart device! This ESPHome project allows you to remotely power on, force shutdown, reset, and read the real-time power state of your computer using an ESP8266 and some basic relays.

## ✨ Features
- **Power Button Control:** Remotely trigger the PC's power button (useful for turning on the PC before you enter the room).
- **Reset Button Control:** Hard-reset a frozen PC remotely.
- **Power State Detection:** Senses whether the PC is actually on or off (reading motherboard LED headers) so Home Assistant always knows the correct state.

## 🛠️ Hardware Required
- 1x ESP8266 (e.g., Wemos D1 Mini)
- 2x 3V or 5V Relay Modules (or optocouplers)
- Jumper wires

## 📥 Installation

1. Copy the contents of `pc_controller.yaml` into your ESPHome dashboard.
2. Update the `wifi` SSID and password.
3. Flash the code to your ESP8266.
4. Wire the relays parallel to your PC's front panel motherboard pins (Power SW and Reset SW).
5. Home Assistant will automatically discover the device!

## 🤝 Contributing
Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

## 📄 License
MIT
