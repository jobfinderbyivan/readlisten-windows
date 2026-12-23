# ReadListen for Windows

ReadListen for Windows reads your books aloud on your PC, and is the free
companion to the ReadListen phone apps.

- **Read tab:** add EPUB, PDF and text files (Open, or drag them onto the
  window) and listen with 40 Kokoro voices and 25 newer Phonon voices, each
  word highlighted as it is read.
- **Phones tab:** pair your phone and your PC prepares its audio, faster and
  easier on the phone's battery, and keeps your place in each book in sync.
- Dark or Light, from the top right of the window.

Everything stays on your phone and your own computer. The app sends nothing to
any outside service.

This repository only hosts the Windows installer. It contains no source code.

## Install

You need a 64-bit (x64) PC with Windows 11, or Windows 10 version 1809 or
newer. The voices are built in, so the download is large.

1. Open the
   [latest release](https://github.com/jobfinderbyivan/readlisten-windows/releases/latest)
   and download the file ending in `setup.exe`.
2. Open it. The installer is not code-signed yet, so Windows SmartScreen may say
   it does not recognise the app: choose **More info**, then **Run anyway**.
3. If Windows Firewall asks, choose **Allow**, so your phone can connect.
4. On your phone, open ReadListen and connect to your computer. Type the short
   code shown in the ReadListen window.

The `.sha256` file beside each download is its checksum, if you want to check
it.

Phones connect over Wi-Fi or the internet. The Bluetooth connection is only in
the Mac app for now.

This is an early first version for Windows, so please report problems to
wind@windthorndevelopment.com.

## License

All rights reserved. See [LICENSE](LICENSE). ReadListen for Windows includes
open-source components under their own licences; their notices are inside the
app.
