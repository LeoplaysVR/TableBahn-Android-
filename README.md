# Tablebahn für Android

GitHub baut aus diesem Projekt automatisch eine installierbare APK.
Das Spiel selbst liegt in `app/src/main/assets/index.html`. Es ist dieselbe Datei wie in der Windows-EXE, nur mit Handy-Layout.

## Einmalig einrichten

1. Auf github.com ein neues Repository anlegen, zum Beispiel `Tablebahn-Android`. Am besten **Private** wählen.
2. Im leeren Repository auf **„uploading an existing file“** klicken.
3. Den **Inhalt** des Ordners `tablebahn-android` hineinziehen. Wichtig: Der Ordner `.github` muss dabei sein, darin steckt der Bauplan.
4. Unten auf **„Commit changes“** klicken.
5. Im Reiter **Actions** startet jetzt „Android-APK bauen“. Nach etwa 3 bis 5 Minuten zeigt ein grüner Haken, dass es geklappt hat.

## Auf dem Handy installieren

1. Das Repository auf dem Handy öffnen, rechts bzw. unten unter **Releases** die neueste Version antippen.
2. `Tablebahn-7.0-BuildX.apk` herunterladen und öffnen.
3. Android fragt, ob der Browser Apps installieren darf: erlauben.
4. Warnt Play Protect vor einer unbekannten App: „Weitere Details“ → **„Trotzdem installieren“**.

## Updates

Neue Dateien genauso hochladen (alte überschreiben). GitHub baut eine neue APK.
Diese einfach über die alte App installieren. Die Spielstände bleiben erhalten.

## Online spielen

In der App einmal **„Online spielen“** antippen und die Adresse deines Servers eintragen (die `…workers.dev`-Adresse).
„Einladung teilen“ öffnet das Teilen-Menü, zum Beispiel für WhatsApp.

## Wichtig

`app/tablebahn.keystore` ist der Signierschlüssel der App. Nicht löschen und nicht austauschen.
Sonst lässt sich eine neue Version nicht mehr über die alte installieren, und man müsste die App samt Spielständen erst deinstallieren.
