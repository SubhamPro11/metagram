<div align="center">
<img src="./Telegram/Resources/art/metagram-icon.svg" width="150" align="center" alt="Metagram">

# [Metagram](https://github.com/SubhamPro11/metagram)

[![GitHub Releases](https://img.shields.io/github/v/release/SubhamPro11/metagram?logo=github)](https://github.com/SubhamPro11/metagram/releases)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

[**Telegram Desktop**](https://github.com/telegramdesktop/tdesktop) fork with Material Design styling and custom improvements, based on the [Telegram API][telegram_api] and the [MTProto][telegram_proto] secure protocol.

The source code is published under GPLv3 with OpenSSL exception; the license is available [here][license].
</div>

## Features

- Included **Google Day** and **Google Dark** Material Design themes (`Telegram/Resources/Google Day.tdesktop-theme`, `Telegram/Resources/Google Dark.tdesktop-theme`)
- Material-style UI icons (`Telegram/Resources/icons/`) and custom Metagram app icon (`Telegram/Resources/art/metagram-icon.svg`)
- Removed message bubble tails and updated bubble corner radius (`20px`)
- Removed large emoji outline
- Reduced uppercase text in the peer QR dialog and round video recorder
- Improved chat export with date-range limits
- Automatic loading of custom `.ttf`, `.ttc`, and `.otf` fonts from `Telegram/Resources/fonts/` at startup

## Third-party

* **Qt 6** ([LGPL](http://doc.qt.io/qt-6/lgpl.html)) and **Qt 5.15** ([LGPL](http://doc.qt.io/qt-5/lgpl.html)) slightly patched
* **OpenSSL 1.1.1 and 1.0.1** ([OpenSSL License](https://www.openssl.org/source/license.html))
* **WebRTC** ([New BSD License](https://github.com/desktop-app/tg_owt/blob/master/LICENSE))
* **zlib** ([zlib License](http://www.zlib.net/zlib_license.html))
* **LZMA SDK 9.20** ([public domain](http://www.7-zip.net/sdk.html))
* **liblzma** ([public domain](http://www.tukaani.org/xz/))
* **Google Breakpad** ([License](https://chromium.googlesource.com/breakpad/breakpad/+/master/LICENSE))
* **Google Crashpad** ([Apache License 2.0](https://chromium.googlesource.com/crashpad/crashpad/+/master/LICENSE))
* **GYP** ([BSD License](https://github.com/bnoordhuis/gyp/blob/master/LICENSE))
* **Ninja** ([Apache License 2.0](https://github.com/ninja-build/ninja/blob/master/COPYING))
* **OpenAL Soft** ([LGPL](https://github.com/kcat/openal-soft/blob/master/COPYING))
* **Opus codec** ([BSD License](http://www.opus-codec.org/license/))
* **FFmpeg** ([LGPL](https://www.ffmpeg.org/legal.html))
* **Guideline Support Library** ([MIT License](https://github.com/Microsoft/GSL/blob/master/LICENSE))
* **Range-v3** ([Boost License](https://github.com/ericniebler/range-v3/blob/master/LICENSE.txt))
* **Emoji alpha codes** ([MIT License](https://github.com/emojione/emojione/blob/master/extras/alpha-codes/LICENSE.md))
* **Catch test framework** ([Boost License](https://github.com/philsquared/Catch/blob/master/LICENSE.txt))
* **xxHash** ([BSD License](https://github.com/Cyan4973/xxHash/blob/dev/LICENSE))
* **QR Code generator** ([MIT License](https://github.com/nayuki/QR-Code-generator#license))
* **CMake** ([New BSD License](https://github.com/Kitware/CMake/blob/master/Copying.txt))
* **Hunspell** ([LGPL](https://github.com/hunspell/hunspell/blob/master/COPYING.LESSER))
* **Ada** ([Apache License 2.0](https://github.com/ada-url/ada/blob/main/LICENSE-APACHE))

## Build instructions

Clone with submodules:

```bash
git clone --recursive https://github.com/SubhamPro11/metagram.git
```

Provide your own Telegram API credentials (`-DTDESKTOP_API_ID=... -DTDESKTOP_API_HASH=...`, or `-DTDESKTOP_API_TEST=ON` for local testing), then follow the platform guide:

* [Windows 64-bit][win64]
* [macOS][mac]
* [GNU/Linux using Docker][linux]

## Fonts

Place custom `.ttf`, `.ttc`, or `.otf` font files (such as Google Sans or Vazirmatn) in `Telegram/Resources/fonts/` to have Metagram load them automatically at startup, then select your preferred font in Chat Settings. See [Telegram/Resources/fonts/README.md](Telegram/Resources/fonts/README.md) for details.

[//]: # (LINKS)
[telegram_api]: https://core.telegram.org
[telegram_proto]: https://core.telegram.org/mtproto
[license]: LICENSE
[win64]: docs/building-win.md
[mac]: docs/building-mac.md
[linux]: docs/building-linux.md
