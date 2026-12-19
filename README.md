# One Radio — Public Release Assets

Acest repository public găzduiește:
- `version.json` și `one-radio-release.apk` pentru actualizarea automată (auto-update) a aplicației **One Radio** (`ro.one.radio.app`)
- logo-urile HD ale stațiilor radio (`.webp` / `.svg`) și fișierul `manifest.json`, sincronizate automat și silențios pentru țările favorite

## Structură

- `version.json` — descriptorul celei mai noi versiuni a aplicației (`versionCode`, `versionName`, `apkUrl`, `releaseNotes`, `forceUpdate`)
- `one-radio-release.apk` — APK-ul ultimei versiuni publicate
- `manifest.json` — indexul stațiilor (`byUuid` și `byName`) și metadatele pe țări
- `logos/<CC>/` — logo-uri HD normalizate pe cod de țară ISO-2 (ex. `RO`, `IT`, `DE`, `ES`, `GR`, `CA`, `US`)

## Publicarea unei versiuni noi (auto-update)

1. Crește `versionCode` și `versionName` în `app/build.gradle.kts` și compilează APK-ul.
2. Copiază APK-ul rezultat ca `one-radio-release.apk` în acest folder.
3. Actualizează `version.json` cu noul `versionCode`, `versionName` și `releaseNotes`.
4. Fă commit și push pe `main`.

## URL-uri folosite de aplicație

- **Update descriptor (Raw GitHub)**: `https://raw.githubusercontent.com/omv/ro.one.radio.app-release/main/version.json`
- **Update descriptor (jsDelivr CDN)**: `https://cdn.jsdelivr.net/gh/omv/ro.one.radio.app-release@main/version.json`
- **Manifest logo-uri (Raw GitHub)**: `https://raw.githubusercontent.com/omv/ro.one.radio.app-release/main/manifest.json`
- **Manifest logo-uri (jsDelivr CDN)**: `https://cdn.jsdelivr.net/gh/omv/ro.one.radio.app-release@main/manifest.json`
- **Logo-uri (jsDelivr CDN)**: `https://cdn.jsdelivr.net/gh/omv/ro.one.radio.app-release@main/logos/<CC>/<slug>.webp`
- **Logo-uri (Raw GitHub)**: `https://raw.githubusercontent.com/omv/ro.one.radio.app-release/main/logos/<CC>/<slug>.webp`
