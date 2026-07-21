# Lerncoach-App auf Mac und iPhone installieren

Die App ist eine sogenannte Progressive Web App (PWA). Sie braucht einmalig eine kostenlose Web-Adresse über GitHub Pages — danach installierst Du sie wie eine normale App auf Mac und iPhone. Dein Lernstand wird automatisch auf jedem Gerät gespeichert, die App funktioniert auch offline.

Der ganze Vorgang dauert etwa 10 Minuten und ist kostenlos.

## Schritt 1: GitHub-Account anlegen (falls noch nicht vorhanden)

1. Im Browser https://github.com/signup öffnen.
2. Mit E-Mail-Adresse und Passwort registrieren (kostenlos, "Free"-Plan reicht).

## Schritt 2: Neues Repository erstellen

1. Oben rechts auf das **+** klicken → **New repository**.
2. Repository name: `lerncoach`
3. **Public** auswählen (nötig für kostenloses GitHub Pages).
4. Auf **Create repository** klicken.

Hinweis: "Public" heißt, die Dateien der App sind öffentlich einsehbar. Die App selbst enthält keine persönlichen Daten — Dein Lernstand wird nur lokal auf Deinen Geräten gespeichert und landet nie auf GitHub. Trotzdem gilt wie immer: keine Falldaten in die App-Dateien schreiben.

## Schritt 3: App-Dateien hochladen

1. Auf der neuen Repository-Seite auf **uploading an existing file** klicken (blauer Link im Text).
2. Alle Dateien aus dem entpackten Ordner `lerncoach-pwa` in das Browserfenster ziehen:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`
   - (`ANLEITUNG.md` muss nicht mit hochgeladen werden)
3. Unten auf **Commit changes** klicken.

## Schritt 4: GitHub Pages aktivieren

1. Im Repository oben auf **Settings** klicken.
2. Links im Menü **Pages** wählen.
3. Bei "Branch": **main** auswählen, Ordner **/(root)**, dann **Save**.
4. Nach 1–2 Minuten erscheint oben die Adresse, etwa:
   `https://DEIN-BENUTZERNAME.github.io/lerncoach/`
5. Adresse öffnen und prüfen, dass die App lädt.

## Schritt 5a: Auf dem iPhone installieren

1. Die Adresse in **Safari** auf dem iPhone öffnen.
2. Teilen-Symbol (Quadrat mit Pfeil) antippen.
3. **Zum Home-Bildschirm** wählen → **Hinzufügen**.

Die App liegt jetzt mit eigenem Icon auf dem Home-Bildschirm, startet im Vollbild und funktioniert auch ohne Internet.

## Schritt 5b: Auf dem Mac installieren

1. Die Adresse in **Safari** auf dem Mac öffnen.
2. Menü **Ablage → Zum Dock hinzufügen** (macOS Sonoma oder neuer).
   - Alternativ in Chrome: Installations-Symbol rechts in der Adressleiste.

## Lernstand zwischen Geräten übertragen

Jedes Gerät speichert seinen eigenen Stand. Zum Übertragen:

1. Auf Gerät A: **Sichern / Laden** → JSON kopieren (z. B. per AirDrop, Notizen oder Mail an Dich selbst schicken).
2. Auf Gerät B: **Sichern / Laden** → Text einfügen → **Aus Textfeld wiederherstellen**.

In den Obsidian-Vault kommt der Stand wie gewohnt über **Export** (Markdown).

## Spätere Updates der App

Wenn ich Dir eine neue Version der `index.html` baue: einfach im Repository die Datei anklicken → Stift-Symbol (Edit) → Inhalt ersetzen → Commit. Nach 1–2 Minuten ist die neue Version online; die App holt sie sich beim nächsten Öffnen automatisch.
