# 4eco real estate — Website

Statische, einseitige Website (HTML/CSS/JS, **kein Build-Schritt**) für die
**4eco real estate GmbH**, bundesweite Hausverwaltung für Wohn- und Gewerbeobjekte.
Sitz: Schiffgraben 53, 30175 Hannover.

Design „Grünbuch": weißer Hintergrund, Pine-Grün + Messing, Schriften Archivo / Inter /
IBM Plex Mono, dezenter animierter Aurora-Verlauf im Hero (respektiert „reduzierte Bewegung").

## Lokal ansehen

```bash
# im Projektordner
python -m http.server 8000
# dann http://localhost:8000 öffnen
```

Alternativ `index.html` direkt im Browser öffnen.

## Dateien fürs Hosting

Auf den Webserver gehören **nur** diese Dateien (Projekt-Wurzel = Web-Wurzel):

```
index.html
styles.css
favicon.svg
logo-4eco.png        (transparentes Logo, auf der Seite verwendet)
LOGO_4eco_RE.png     (Original mit weißem Hintergrund, für og:image / Touch-Icon)
robots.txt
sitemap.xml
```

Nicht hochladen: `.agents/`, `.claude/`, `skills-lock.json`, `README.md`
(reine Projekt-/Werkzeugdateien).

## Hosting (Optionen)

Da es eine reine statische Seite ist, funktioniert jeder Static-Host oder klassisches Webhosting:

- **Klassisches Webhosting / FTP:** die o. g. Dateien in das Web-Root (`htdocs`,
  `public_html` o. ä.) hochladen. Fertig.
- **Netlify / Cloudflare Pages / GitHub Pages:** Ordner bzw. Repo verbinden,
  Build-Command leer lassen, Publish-Verzeichnis = Projekt-Wurzel.
- **Domain:** `4eco-re.de` per A-/CNAME-Record auf den Host zeigen lassen.

### Vor dem Go-Live prüfen
- **HTTPS** aktiv (Let’s-Encrypt-Zertifikat beim Host aktivieren).
- Domain in `index.html` (canonical / og:url / og:image), `robots.txt` und
  `sitemap.xml` ist auf `https://4eco-re.de/` gesetzt — bei abweichender Domain anpassen.
- Logo-Dateiname `LOGO_4eco_RE.png` wird auf Linux-Servern **case-sensitiv** ausgeliefert;
  Referenz im HTML stimmt exakt.

## Inhaltliche Daten (aktuell hinterlegt)

- Telefon: 0511 16653936 · E-Mail: verwaltung@4eco-re.de
- Anschrift: Schiffgraben 53, 30175 Hannover
- Geschäftsführung: Friedrich Dietel, Robin Deichmann
- Amtsgericht Hannover, HRB 229270

> Hinweis: Im Impressum ist üblicherweise die **USt-IdNr.** die zu veröffentlichende
> Nummer (falls vorhanden).
