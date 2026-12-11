# Smarthammer Records

Website des Musiklabels **Smarthammer Records** – dem offiziellen Zuhause für neue Releases, virtuelle Künstler und Einblicke hinter die Kulissen der Musikproduktion.

🎬 **YouTube:** [@SmarthammerRecords](https://www.youtube.com/@SmarthammerRecords)

## Inhalt

Die Startseite stellt das Label modern dar:

- **Hero** mit Slogan, animiertem Equalizer und Laufband
- **Après-Ski Hits 2026/27** mit Songs von Freddi Smart
- **Releases** mit den neuesten Videos
- **Artists:** Freddi Smart, DJ Fred von Malle, NEVARA, FS Maverick und Frédéric Malin & sein Salonorchester (alle virtuell)
- **Videos** mit eingebettetem YouTube-Player
- **Label** und **Kontakt**

## Projektstruktur

```
├── index.html      # Startseite
├── impressum.html  # Impressum
├── datenschutz.html # Datenschutzerklärung
├── assets/logo-mark.svg # Logo (Entwurf)
├── style.css       # Design (dunkles Theme, responsive)
└── README.md
```

Es gibt keinen Build-Schritt und keine Abhängigkeiten. Die Seite besteht aus reinem HTML und CSS.

## Lokal ansehen

Öffne `index.html` im Browser oder starte einen lokalen Server:

```bash
python3 -m http.server 8000
```

Danach ist die Seite unter <http://localhost:8000> erreichbar.

## Online stellen mit GitHub Pages

1. Im Repository **Settings → Pages** öffnen.
2. Unter **Build and deployment** als Quelle **Deploy from a branch** wählen.
3. Branch `main` und Ordner `/ (root)` auswählen und speichern.

Nach kurzer Zeit ist die Seite unter `https://smarthammerrecords.github.io/Playground/` erreichbar.

## Inhalte anpassen

| Was | Wo |
| --- | --- |
| Releases, Artists, Texte | `index.html` |
| Farben (`--accent`, `--accent-2`) und Schriften | `:root` am Anfang von `style.css` |
| Kontakt-E-Mail und Social-Links | `index.html`, Bereiche *Kontakt* und *Footer* |
| Video im Player | `index.html`, `iframe` im Bereich *Videos* (Video-ID in der `src`-URL) |

## Noch offen

- [x] Kontakt-E-Mail und Impressum eingetragen
- [ ] Links zu Instagram, TikTok und Spotify ergänzen
- [x] Logo (Entwurf als SVG)
- [x] Artist- und Release-Bilder lokal gespeichert (`assets/`)

## Lizenz

© 2026 Smarthammer Records. Alle Rechte vorbehalten.
