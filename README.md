# One Radio — Public Release Assets

Acest repository public găzduiește logo-urile HD ale stațiilor radio (`.webp` / `.svg`) și fișierul `manifest.json`, folosite automat și silențios de aplicația **One Radio** (`ro.one.radio.app`) pentru țările adăugate la favorite de utilizator.

## Structură

- `manifest.json` — indexul stațiilor (`byUuid` și `byName`) și metadatele pe țări
- `logos/<CC>/` — logo-uri HD normalizate pe cod de țară ISO-2 (ex. `RO`, `IT`, `DE`, `ES`, `GR`, `CA`, `US`)

## URL-uri folosite de aplicație

- **Manifest (Raw GitHub)**: `https://raw.githubusercontent.com/omv/ro.one.radio.app-release/main/manifest.json`
- **Manifest (jsDelivr CDN)**: `https://cdn.jsdelivr.net/gh/omv/ro.one.radio.app-release@main/manifest.json`
- **Logo-uri (jsDelivr CDN)**: `https://cdn.jsdelivr.net/gh/omv/ro.one.radio.app-release@main/logos/<CC>/<slug>.webp`
- **Logo-uri (Raw GitHub)**: `https://raw.githubusercontent.com/omv/ro.one.radio.app-release/main/logos/<CC>/<slug>.webp`
