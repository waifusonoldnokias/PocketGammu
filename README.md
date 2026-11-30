<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-white.svg">
    <img src="docs/logo-black.svg" alt="PocketGammu" width="420">
  </picture>
</p>

<p align="center">
  <img src="docs/screenshots/home.png" alt="Home screen with a Nokia 3510i connected" width="150">
  <img src="docs/screenshots/logo.png" alt="Logo editor with a 96×65 startup logo" width="150">
  <img src="docs/screenshots/ringtone.png" alt="Ringtone editor in Piano Roll mode" width="150">
  <img src="docs/screenshots/files.png" alt="File manager" width="150">
</p>

<p align="center"><b>A portable utility based on "Gammu" (Gammu All Mobile Management Utilities)<br>for tinkering with old Nokia phones on the go!</b></p>

PocketGammu is an experimental / proof-of-concept Android app. Plug an old Nokia into your Android phone through a USB-to-serial converter and a Nokia serial cable or an infrared dongle,
or connect a Bluetooth Nokia without any cable, then make logos, ringtones and picture messages and send them to it, or manage
the files on it.

## Features

### Connecting

- Cables: FBUS (DAU-9P and TTL), DKU-5 / CA-42, PL2303-based CA-42 clones, DLR-3P, and
  Nokia USB (DKU-2, CA-53 or the phone's own USB port)
- USB serial chips: PL2303, FTDI, CH340, CP210x and USB CDC
- Infrared through a SigmaTel STIr4200 IrDA dongle, as full IrDA (6210, 6310i, 6510,
  8210, 8310, Series 40) or raw infrared FBUS (6110, 6130, 6150, 6190), with a selectable
  baud rate (9,600 to 115,200 bps)
- Bluetooth (experimental) for the 6310, 6310i, 8910 and 8910i: pick a paired phone, or find and
  pair new ones in the app. **bluephonet** works like a cable; **blueat** is a fallback that
  reads the phone's info. The RFCOMM channel is found automatically or can be set by hand
- Detects the phone model by itself, or lets you pick the phone family
- Shows model, firmware, network and IMEI
- Detailed connection log you can copy or share

<p align="center">
  <img src="docs/screenshots/bluetooth.png" alt="Bluetooth connection type on the Home screen" width="200">
</p>

### Logo editor

- Operator logos (72×14 and 78×21), caller group logos, startup logos (84×48 and 96×65)
  and 72×28 picture messages with up to 120 characters of text
- Pencil, eraser, fill (solid or checkered), move, shapes, 1–3 px brushes, layers, grid, zoom,
  undo and redo
- Text with built-in fonts or your own .ttf / .otf, with outline, width, letter spacing
  and inverted options
- Image import with 8 handles to scale, stretch and rotate (with a Keep ratio lock), pinch and
  twist, and 13 dithering modes
- Save any logo as a BMP file
- Send to the phone by cable, infrared or Bluetooth, or as a Smart Messaging SMS from your
  Android phone

<p align="center">
  <img src="docs/screenshots/import.png" alt="Image import with 8 handles and a rotate knob" width="200">
</p>

### Ringtone editor

- **Piano Roll:** tap to add notes, drag to move them, drag a note's end to change its length,
  pinch to zoom, and snap to a 1/32 to 1/4 grid
- Select several notes (hold, drag a box, or select all), then move, resize, transpose, cut,
  copy, paste or delete them together
- Play head on the bar ruler, with jump to start / end
- **Simple** mode: the classic note track and on-screen keyboard
- Soft sine-wave preview with an optional metronome
- Transpose by semitones or octaves, and an option to limit a tune to 128 notes
- Import RTTTL text, MIDI and NRT files; export RTTTL
- Send by cable, infrared, Bluetooth or SMS, as a ringtone preview or into a tone slot on older
  phones like the 7110 and 8850

<p align="center">
  <img src="docs/screenshots/piano-roll.png" alt="Piano roll with several notes selected" width="200">
</p>

### File manager (Series 40)

- Browse, download, upload and delete files, and create folders
- Select several files at once
- Preview pictures, sounds, videos and MIDI files before saving them
- Gallery shortcut on Series 40 2nd Edition phones

### Look and feel

- Material 3 Expressive design with light and dark modes
- Material You adaptive color scheme + other cool built-in themes!
- An animated Success! / Failed! screen after every send, with a plain reason when it fails
- Interface size that fits zoomed-in and narrow screens by itself, or can be set from 70 to 130 %
- Tablet and landscape layouts with a side navigation rail and a two-column Home screen

<p align="center">
  <img src="docs/screenshots/send-success.png" alt="Success screen after sending a logo" width="160">
  <img src="docs/screenshots/tablet.png" alt="Piano roll on a tablet in landscape" width="555">
</p>

## Tested phones

Nokia 6150 (ir FBUS), 7110 (irDA), 6310i (irDA), 6510 (irDA), 3510i (serial), 3200 (irDA), and 6100 (irDA). Other phones in the same families should work but haven't been tried yet. Reports are welcome in Issues.

## Limitations

- **Limited dongle support.** The only infrared dongle that works for now are SigmaTel STIr4200-based dongles.
- **Bluetooth is experimental.** Some commands may make the phone reboot. If the app won't
  send a ringtone to a 6310 / 6310i over Bluetooth, send it by SMS, cable or infrared instead.
- **Nokia DCT-3, DCT-4 and Series 40 only.** Apart from the basic Bluetooth "blueat" mode there
  are no AT-command or M-Bus connections, so other brands and AT-only phones won't work.
- **No contacts, messages, calendar or backups.** The app focuses on logos, ringtones,
  picture messages and files.
- **Picture messages by cable** only work on the older N6110 family (3310, 3330, 3410,
  6150, 8210) and haven't been tested on a real phone yet. Send them by SMS to other phones.
- **SMS sending** needs a SIM in your Android phone, costs normal text rates, and a large
  logo or picture message can take several texts.
- Needs Android 8.0 or newer, with USB OTG support for cables and dongles.
- It's experimental: writing to an old phone is at your own risk.

## Download

Get the APK from [Releases](../../releases) and install it on your phone (allow installs from
unknown sources when asked). PocketGammu isn't on the Play Store.

## Source code

The full source code for each version is attached to its release as a .zip. Open it in
Android Studio, or build it with `./gradlew :app:assembleRelease`. DEVELOPMENT.md inside
the zip covers the module layout, tests and conventions.

## Credits and license

Conceptualized by Noki-min ([@waifusonoldnokias](https://github.com/waifusonoldnokias)) with
major assistance from Claude Opus.

The phone engine is a Java port of [Gammu](https://github.com/gammu/gammu) carried over from
the developer's earlier GammuDroid project. USB serial support uses
[usb-serial-for-android](https://github.com/mik3y/usb-serial-for-android).

PocketGammu is free software under the GNU General Public License version 2, the same as
Gammu. See [LICENSE](LICENSE).
