# Geburtstagswunschliste

Statische Website mit meiner Geburtstagswunschliste: eine Übersicht und je
Artikel eine eigene Seite mit Bild, Beschreibung und Shop-Link.

Reines HTML und CSS – kein Build, kein JavaScript, keine externen Schriften
oder Bibliotheken. Läuft lokal per Doppelklick und auf GitHub Pages ohne
weitere Einstellungen. Die Produktbilder stammen von den Hersteller- bzw.
Shop-Seiten und liegen lokal unter `assets/img/`.

## Aufbau

```
index.html                     Übersicht aller Artikel
artikel/*.html                 eine Seite pro Artikel
assets/style.css               alles Styling (heller und dunkler Modus)
assets/img/*.jpg               Produktbilder
.nojekyll                      schaltet die Jekyll-Verarbeitung auf Pages ab
```

## Lokal ansehen

Einfach `index.html` im Browser öffnen. Oder, falls ein lokaler Server
gewünscht ist:

```bash
cd geburtstagswunschliste
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

## Auf GitHub Pages veröffentlichen

```bash
cd geburtstagswunschliste
git init
git add .
git commit -m "Geburtstagswunschliste"
git branch -M main
git remote add origin git@github.com:BENUTZERNAME/REPO.git
git push -u origin main
```

Danach im Repository unter **Settings → Pages** als Quelle
*Deploy from a branch*, Branch `main` und Ordner `/ (root)` wählen.
Die Seite ist dann unter `https://BENUTZERNAME.github.io/REPO/` erreichbar.

## Einen Artikel ergänzen

1. Bild nach `assets/img/` legen (am besten quadratisch, ca. 1000 px).
2. `artikel/`-Seite kopieren und Texte, Preise und Links anpassen.
3. Eintrag in `index.html` ergänzen (Karte mit Bild, Titel, Preis, Shop).
4. Gesamtsumme im Kopf von `index.html` aktualisieren.
