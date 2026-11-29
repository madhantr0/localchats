# Hello Chat · Emergency Offline PC-to-PC Wi-Fi Chat

An emergency, zero-internet PC-to-PC Wi-Fi chat room powered by an **ESP32-S3** and a browser-based **USB OTG Control Center**. Built for quick local messaging across laptops in labs, classrooms, or outages when standard internet or LAN networks are unavailable.

## How It Works
1. **Plug & Broadcast:** Powering the ESP32-S3 creates an instant local Wi-Fi hotspot (`Hello Chat`) with a captive portal—no router or internet required.
2. **PC-to-PC Chat:** Up to 15 laptops or devices connect to the Wi-Fi hotspot and chat immediately in their browser (`192.168.4.1`) with RAM-only ephemeral messages that vanish on unplug.
3. **Host OTG Control:** Connect the ESP32-S3 to a host laptop via USB OTG to moderate guests, send admin broadcasts, manage passwords, and monitor live board stats.

## Key Features
- **Zero-Internet / Offline Ready:** Runs completely off the ESP32-S3's onboard Wi-Fi AP and RAM.
- **Browser USB OTG Admin Console:** Control SSID, room banner, join password, emoji reactions, peer reporting, cooldowns, and approval/kick queues over Web Serial (`115200` baud).
- **Onboard RGB Status Control:** Switch between 10 color presets (`Rainbow`, `Fire`, `Emerald`, `Ocean`, `Sunset`, `Ice`, `Lava`, `Pastel`, `Neon`, `Forest`), custom colors, and brightness levels (default OFF).
- **One-Click Web Flasher:** Flash `hichat.ino.esp32s3.bin` directly onto an ESP32-S3 from Chrome or Edge via `esp-web-tools`.

## Repository Files
- `index.html` — 32-S3 Control Center (USB OTG Admin UI + Web Flasher)
- `manifest.json` — `esp-web-tools` manifest for ESP32-S3 flashing
- `hichat.ino.esp32s3.bin` — Precompiled ESP32-S3 firmware binary
