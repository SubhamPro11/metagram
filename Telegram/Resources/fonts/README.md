# Materialgram Fonts

This directory contains the bundled font files for the Materialgram re-skin of tdesktop.

## Required Font Files

Place the following font files in this directory:

| File | Purpose |
|------|---------|
| `GoogleSans-Regular.ttf` | Default UI font (Google Sans) |
| `GoogleSans-Bold.ttf` | Bold UI text |
| `GoogleSans-Medium.ttf` | Medium weight UI text |
| `Vazirmatn-Regular.ttf` | Arabic script fallback font |
| `Vazirmatn-Bold.ttf` | Arabic script bold fallback |

## How Fonts Are Loaded

In `Telegram/SourceFiles/core/application.cpp`, the `Application::run()` method scans this directory (and fallback paths relative to the application executable) for `.ttf`, `.ttc`, and `.otf` files and registers them with `QFontDatabase::addApplicationFont()` before calling `style::SetCustomFont()`.

## Default Font

The default font family is set to `"Google Sans"` in `Telegram/SourceFiles/core/core_settings.h` (member `_customFontFamily`). When the Google Sans font files are present in this directory, they will be registered and used automatically. If the font files are missing, the system default font will be used instead.

## Where to Get the Fonts

- **Google Sans**: Google's proprietary font used in Material Design. Available from Google Fonts or as part of Material Design resources.
- **Vazirmatn**: Open-source Arabic font by Rastikerdar. Available at: https://github.com/rastikerdar/vazirmatn (SIL Open Font License 1.1)

## Notes

- Font files are not included in this repository due to licensing restrictions.
- Place the font files here before building for the Material Design typography to take effect.
- The fonts directory is scanned at application startup, so no rebuild is needed when adding font files after a build (just restart the app).
