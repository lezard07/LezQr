# LezQr V1.0

Stream audio from FL Studio to a phone over your local Wi-Fi network.

**Windows 64-bit · VST3 · FL Studio**

## Features

- Listen to FL Studio's Master output live from a phone.
- Record a track into RAM and play it in the phone web player.
- View audio level meters and check the connection.
- Play or delete individual tracks from the web track list.
- The **Clear** button removes every saved-in-RAM track.
- **Auto Capture** is off by default.

LezQr does not save audio files to the PC or phone. Captured tracks stay in RAM and are removed when cleared or when the plugin closes.

## Download

This release contains the `LezQr.vst3` plugin folder only. **There is no installer.**

If downloading from GitHub Releases, download and extract the archive containing `LezQr.vst3`.

## Install

1. Close FL Studio.
2. Copy the whole `LezQr.vst3` folder into:

   `C:\Program Files\Common Files\VST3\`

3. Open FL Studio and select **Options → Manage plugins → Find installed plugins**.
4. Add **LezQr** to the Master mixer track.

## Use

### Listen live

1. Connect the phone and PC to the same Wi-Fi network.
2. Add LezQr to FL Studio's Master mixer track.
3. Scan the QR code shown in the plugin.
4. Tap **Listen Live** on the phone, then press Play in FL Studio.

### Add a track to the web player

1. Press **Record** in LezQr.
2. Play or render the track in FL Studio.
3. When playback or rendering stops, the track appears in the phone web player.

## Troubleshooting

- Scan the QR code or use the full URL shown in the plugin, including its port.
- Check that LezQr is on the Master track and the signal meter moves.
- Keep both devices on the same Wi-Fi network.
- If Windows Firewall asks, allow FL Studio on your Private network.
- Use **Check** on the phone page to check whether it can reach LezQr.

## Privacy

LezQr serves the page and audio over your local network. It has no account or cloud upload. The local server has no login or encryption, so use it on a trusted private Wi-Fi network.

## Preview

<p align="center">
  <img width="434" height="649" alt="image" src="https://github.com/user-attachments/assets/afaddee1-d0d5-4b92-a5cc-2bd4ae2dec00" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img width="434" height="649" alt="image" src="https://github.com/user-attachments/assets/2046bb59-328f-4c44-9873-7d964bbd8d45" />
</p>

[Watch LezQr Tutorial](https://jumpshare.com/s/wOz7mtwLA3KL0sgUk7iM)

## License

© 2026 Lezard. All rights reserved.
