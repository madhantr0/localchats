# Hello Chat · Emergency Offline PC-to-PC Wi-Fi Chat

An emergency chat room that works with no internet, no router, and no LAN. An ESP32-S3 creates its own Wi-Fi network. Laptops and phones join it and chat in the browser. The host manages the room from a browser admin console over USB.

Built for quick messaging in labs, classrooms, or during outages.

## How it works

1. **Power on.** The ESP32-S3 starts a Wi-Fi network called **Hello Chat**. The name can be changed in the admin console.
2. **Guests join.** Connect to the network and open `http://192.168.4.1` (most phones open it automatically). Enter a name, and a password if the host requires one.
3. **Host manages.** Plug the ESP32-S3 into a laptop running Chrome or Edge, open the admin console, and click **Connect**.

Messages are kept in RAM only. They disappear when the board is unplugged or restarted.

## Features

**Guest page**
- Name screen on every visit. A password step appears only when the host turns it on.
- Dark theme by default, with a light theme option. Your choice is remembered.
- Swipe a message to the right to reply. Works with a finger or a mouse drag.
- Type `@admin` to highlight your message for the host.
- Report a message. The host decides what happens.
- Up to 15 guests at once.

**Admin console (Chrome or Edge, over USB)**
- Set the Wi-Fi name and the room description.
- Turn the join password on or off, and set the password.
- See each guest's name, IP address, MAC address, and every name they have used.
- Remove a guest. This also bans their device.
- Review reports. A popup asks whether to **Ban user** or **Ignore**. Nothing is banned automatically.
- Send messages to the room as Admin.
- Clear all bans.

## Hardware

- **Board:** ESP32-S3 development board (ESP32-S3-DevKitC-1 in the project settings), 16 MB flash.
- **Cable:** a USB data cable to your laptop. Charge-only cables won't work.
- **Wi-Fi:** built-in 2.4 GHz, channel 1, open network with no Wi-Fi password.

## Range

These are estimates. Real range depends on walls, the board's antenna, and nearby Wi-Fi traffic.

- **Indoors, through walls:** about 10 to 30 m (30 to 100 ft).
- **Outdoors, line of sight:** up to roughly 100 m (330 ft).

Test it in your own space before relying on it.

## Repository contents

    index.html        Admin console (USB OTG) and web flasher page
    manifest.json     Tells the web flasher which files to write and where
    bootloader.bin    ESP32-S3 bootloader (flashed at offset 0)
    partitions.bin    Partition table (flashed at offset 0x8000)
    firmware.bin      Hello Chat firmware (flashed at offset 0x10000)
    LICENSE
    README.md

## Flash the board

The browser flasher writes all three `.bin` files. You don't need any other tools.

1. Open the site (see **Publish the site** below).
2. Click **Install** in the Firmware section.
3. On a first install, keep **Erase device** checked.
4. Wait for "Done", then unplug and replug the board.

Use Chrome or Edge on a desktop. Firefox and Safari don't support the flasher.

## Publish the site

The repository is static files, so it can be hosted on GitHub Pages:

1. Go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then save.
4. Open the Pages link GitHub shows. It is served over HTTPS, which the USB features require.

You can also drag these files into Netlify.

## Build the firmware from source

The firmware source is in the project's `esp32-s3-firmware/` (PlatformIO) and `arduino-ide/hello-chat/` (Arduino IDE) folders. If you build it yourself, copy the three output files into this repository with these names:

| Build output | Rename to |
|---|---|
| `*.bootloader.bin` | `bootloader.bin` |
| `*.partitions.bin` | `partitions.bin` |
| `*.bin` (the app) | `firmware.bin` |

## Use

**Host**
1. Power the board. The "Hello Chat" network appears.
2. Open the site in Chrome or Edge and click **Connect** in the admin console.
3. Set the room name, description, and password as needed.

**Guests**
1. Connect to the "Hello Chat" Wi-Fi network.
2. Open `http://192.168.4.1` if the page doesn't open automatically.
3. Enter a name, and the room password if required.
4. Chat. Swipe a message to reply, or tap **Report** to flag one.

## Security and limits

- **Messages are not encrypted.** The Wi-Fi network is open, so anyone nearby can read messages and see the room password as it's sent. Use it only with people you trust.
- **Passwords are stored in plain text** in the board's flash memory.
- **Bans, name history, and pending reports reset** when the board restarts.
- **Messages are not saved.** They exist only in RAM.
- **15 guests maximum.** This is set in the firmware.
- **Admin console needs Chrome or Edge on a desktop.** Web Serial isn't available in Firefox, Safari, or on phones.

## Troubleshooting

- **Install button doesn't appear:** confirm `bootloader.bin`, `partitions.bin`, and `firmware.bin` are all in the site folder with those exact names.
- **Flasher says the port is busy:** click **Disconnect** in the admin console, then install again.
- **Guests drop off:** use a direct USB port, not a hub, and keep the board away from metal objects.
- **Phone says "You must log in to this network":** this is the captive portal message. Tap the prompt, or open `http://192.168.4.1` directly.
- **Upload from Arduino IDE fails:** hold BOOT, tap RESET, release BOOT, and upload again.

## License

See [LICENSE](LICENSE).
