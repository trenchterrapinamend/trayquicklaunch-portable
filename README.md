# hotkey-overlay-helper

Small always-on-top overlay that prints the key chord you pressed, then fades after a second. Made for screen recordings and for people who keep forgetting what they bound.

## What it does

- Hooks the keyboard with a low-level hook, prints chords like `Ctrl+Shift+F5` in a corner box.
- Fullscreen-exclusive apps show nothing — that is a Windows limitation, not a bug.
- Settings live in `%APPDATA%\hotkey-overlay\config.ini`: corner, font size, fade delay.
- Tray icon toggles the overlay; `--silent` starts it hidden.

## Usage

1. Run `hotkey-overlay.exe`.
2. Press something. The chord appears bottom-right for 1.2 s.
3. Right-click the tray icon for corner and fade settings.

## Notes

- Single 890 KB binary, .NET 8 self-contained, x64.
- Tested on Windows 10 21H2 / 11 23H2.
- No driver, no service, no telemetry.
- Not code-signed: SmartScreen may ask once.

## License

MIT
