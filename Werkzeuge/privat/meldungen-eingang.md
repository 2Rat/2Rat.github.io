# 📮 Meldungen-Eingang – 2Rat-Projektverzeichnis

Eingangskorb für 📮-Meldungen aus den Werkstatt-Projekten.
Werkstatt-Projekte hängen hier **nur unten an** (eine Meldung = ein Block).
Das HUB-Projekt „Projektübersicht 2Rat" arbeitet die Meldungen in
`projektverzeichnis.md` ein und leert danach den Bereich unter „Offen".

Regeln (Repo ist öffentlich):
- Keine Klartext-Zugangscodes.
- Keine Preise, Zahlungsstände, Vertriebsstrategie, Rechtliches, Kundeninterna → Projekt „BÜRO 2Rat".
- Nur: Status · Frist · Verweis.
- Schreibweise „2Rat".

Format je Meldung:

```
### JJJJ-MM-TT · <Werkstatt-Projekt> · <Vorhaben-Nr., falls bekannt>
- Was: …
- Status neu: …
- Frist: … (oder „—")
- AKUT: ja/nein
```

---

## Offen

### 2026-12-01 · Plugin Radverkehrsplaner ANALYSE Radplan Pro
- Was: QGIS-Plugin „Radverkehrsplaner Analyse“ v6.1 liegt jetzt im privaten Repo 2Rat/radverkehrsplaner-analyse (Branch main), vorher nur lokal am PC. Tests laufen automatisch bei jeder Änderung, Installations-ZIP entsteht je Versions-Tag.
- Status neu: Versionsverwaltung auf GitHub eingerichtet; Arbeitsweise Branch + Pull Request gegen main
- Frist: —
- AKUT: nein

### 2026-12-01 · Plugin Radverkehrsplaner ANALYSE Radplan Pro
- Was: QGIS-Plugins zusammengelegt – „Radinfrastruktur Zeichner“ ist ab v6.2 Teil von „Radverkehrsplaner Analyse“ (Pull Request #2 im Repo 2Rat/radverkehrsplaner-analyse).
- Status neu: v6.2 als Testfassung, Test in QGIS steht aus; Repo 2Rat/radinfrastruktur-zeichner wird danach archiviert
- Frist: —
- AKUT: nein

### 2026-12-01 · Plugin Radverkehrsplaner ANALYSE Radplan Pro
- Was: Radverkehrsplaner Analyse v6.2 freigegeben (main): Zeichenwerkzeuge integriert, Pfeile und BUS-Schriftzug maßstäblich, neues Werkzeug „DXF exportieren“; in QGIS 3.40.13 getestet.
- Status neu: Anspruch der Zeichenwerkzeuge festgelegt – Planungsskizze bis Vorplanung (LP 2), Markierungs- und Beschilderungsplan im Bestand, nicht zur Bauausführung; kein Ausbau Richtung CAD
- Frist: —
- AKUT: nein

### 2026-12-01 · Plugin Radverkehrsplaner ANALYSE Radplan Pro
- Was: v6.6 auf main (PR #4–#7 zusammengeführt: Analyse aufgeräumt, Regelwerte an einer Stelle, Entwurf aus Empfehlung, Mengen und Kosten aus der Zeichnung). v6.7 als PR #8 offen: gleiche Regelgrundlage wie die AGFK-Werkzeuge (FGSV-Mindestmaße 02/2024, ERA-Belastungsbereiche). v6.8 als PR #9 offen: DTV und Schwerverkehr aus den Zählstellen (SVZ 2021, Daten aus rp-geo.js) in den Analyse-Layer übernehmen.
- Status neu: v6.6 live im Repo; v6.7 und v6.8 warten auf Zusammenführen
- Frist: —
- AKUT: nein

### 2026-12-01 · Plugin Radverkehrsplaner ANALYSE Radplan Pro
- Was: v6.10 auf main (PR #8–#12 zusammengeführt): gleiche Regelgrundlage wie die AGFK-Werkzeuge, DTV und Schwerverkehr aus den Zählstellen der SVZ 2021, Variantenvergleich verteilt Breiten nach Regelwerten, Zweirichtungsradweg einseitig 3,00 m, Belastungsbereiche aus ERA 2010 Bild 7 abgelesen. Offen als PR #13: v6.11 OSM-Auszug Saarland (Straßen ohne Internetabfrage, Umfeld mit Schulen, Kitas, Querungen).
- Status neu: v6.10 live im Repo; v6.11 wartet auf Zusammenführen; Plugin-Ordner auf dem PC aufgeräumt
- Frist: —
- AKUT: nein

### 2026-12-01 · Plugin Radverkehrsplaner ANALYSE Radplan Pro
- Was: Radverkehrsplaner Analyse v6.12 auf main (PR #13 und #14 zusammengeführt): OSM-Auszug Saarland als Quelle für „OSM-Daten laden“, Umfeld mit Schulen, Kitas und Querungen, Werktagswert der Zählstellen (Di–Do) als Feld mit Grenzfall-Hinweis; Korrektur der DTV-Übernahme (Seitenstraßen bekommen keinen Wert der Hauptstraße mehr). Datenpflege-Skript für die Unfalldaten wieder im Repo (PR #10).
- Status neu: v6.12 live im Repo, keine offenen Pull Requests. Offen: Werktagswert in den AGFK-Werkzeugen anzeigen; Repo radinfrastruktur-zeichner archivieren
- Frist: —
- AKUT: nein

### 2026-12-01 · Plugin Radverkehrsplaner ANALYSE Radplan Pro · RadPlan Pro
- Was: RadPlan Pro an die Regelgrundlage von Plugin und AGFK-Werkzeugen angeglichen. Zusammengeführt (Branch neubau): PR #26 ERA-Belastungsbereiche mit den aus Bild 7 abgelesenen Grenzen, PR #27 Schutzstreifen-Hinweis ab 7,50 m Fahrbahn. Offen: PR #28 Mindestmaße Schutzstreifen 1,50 m und Radfahrstreifen 1,85 m (Regelmaß 2,25 m).
- Status neu: PR #26 und #27 live; PR #28 wartet auf Zusammenführen; Test am Handy steht aus
- Frist: —
- AKUT: nein

### 2026-12-01 · Plugin Radverkehrsplaner ANALYSE Radplan Pro · AGFK-Werkzeuge, RadPlan Pro
- Was: AGFK-Werkzeuge zeigen den Werktagswert (Di–Do) der Zählstellen neben dem DTV – Zuständigkeiten v84, Projekt-Check v51, VwV-StVO-Check v63; je ein Pull Request in agfk-werkzeuge und vwv-stvo offen. RadPlan Pro: PR #28 zusammengeführt (Mindestmaße Schutz- und Radfahrstreifen wie im Plugin). Plugin ANALYSE: Aufgabe „für QGIS 4 anpassen“ in Todoist angelegt.
- Status neu: AGFK-Werkzeuge warten auf Zusammenführen und Browsertest; RadPlan Pro live auf neubau. Hinweis: Kundenfassungen unter Werkzeuge/kunden sind veraltet und werden nicht mehr gepflegt
- Frist: 26.03.2027 – Plugin muss bis dahin auf QGIS 4 laufen (QGIS 3.44 scheidet aus der Langzeit-Schiene aus)
- AKUT: nein

### 2026-12-03 · Plugin Radverkehrsplaner ANALYSE Radplan Pro · Plugin ANALYSE
- Was: Projektwissen für den RadPlan Lotsen (Feldlegende, Regelkatalog, Kostenkennwerte) mit Skript und Test als PR #15 angelegt, Stand v6.12. Plugin-Name einheitlich „Radverkehrsplaner Analyse“ (nicht „PRO“).
- Status neu: PR #15 offen, wartet auf Freigabe; danach die drei Dateien ins Lotsen-Projekt hochladen
- Frist: —
- AKUT: nein

### 2026-12-03 · Plugin Radverkehrsplaner ANALYSE Radplan Pro · Plugin ANALYSE
- Was: v6.13 und v6.14 freigegeben (PR #15, #16, #17 zusammengeführt): Projektwissen für den Lotsen im Repo (docs/), Korrekturen an fünf Prüfungen, Preisquelle einheitlich „Kostenschätzung 2Rat“, neues Feld Ortslage, Schutzstreifen bei Tempo 30 als Einzelfall, eine Staffel für die Fahrradstraße. PR #18 (v6.15) offen: Radweg-Begründung prüft die Breite, Musterlösungen und Regelquerschnitte aus den zentralen Werten.
- Status neu: PR #18 wartet auf Freigabe. Danach offen: Lauf in QGIS, Dokumente ins Lotsen-Projekt hochladen, Kostenansätze belegen
- Frist: —
- AKUT: nein

### 2026-12-03 · Plugin Radverkehrsplaner ANALYSE Radplan Pro · Plugin ANALYSE
- Was: v6.15 freigegeben (PR #18 zusammengeführt): Radweg-Begründung prüft die Breite, Musterlösungen und Regelquerschnitte aus den zentralen Werten. Offene Punkte des Regelkatalogs abgearbeitet.
- Status neu: live auf main, Release v6.15. Offen: Dokumente ins Lotsen-Projekt hochladen, Lauf in QGIS, Kostenansätze belegen
- Frist: —
- AKUT: nein
