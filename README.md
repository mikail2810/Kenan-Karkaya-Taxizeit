# TaxiZeit Stundenzettel

Stundennachweis-App für das Taxiunternehmen Kenan Karakaya.
Läuft als installierbare Web-App (PWA) über GitHub Pages.

## Einrichtung (einmalig)
1. Alle Dateien aus diesem Ordner ins Repository hochladen (Hauptebene, nicht in einen Unterordner).
2. Im Repository: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main**, Ordner **/ (root)** → **Save**
3. Nach 1–2 Minuten steht oben auf der Seite der Link, z. B. `https://BENUTZERNAME.github.io/REPOSITORY/`.

## Auf dem Handy installieren
- **Android (Chrome):** Link öffnen → „Installieren“ in der App antippen oder Menü ⋮ → „App installieren“.
- **iPhone (Safari):** Link öffnen → Teilen-Symbol → „Zum Home-Bildschirm“.

## Update einspielen
Neue `index.html` hochladen und in `sw.js` die Zeile `VERSION` hochzählen (z. B. `taxizeit-v2`).

## Einstellungen im Code (`index.html`)
- `PIN_HASH` – Prüfsumme der Chef-PIN (die PIN selbst steht nicht im Code)
- `PRESET_EMPS` – Mitarbeiterliste
- `PRESET_CARS` – Wagenliste
- `KENAN_WA` – WhatsApp-Nummer
- `WAGE` – gesetzlicher Mindestlohn je Jahr
