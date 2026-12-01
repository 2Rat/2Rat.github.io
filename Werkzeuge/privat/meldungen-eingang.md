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
- Was: v6.8 auf main (PR #8–#10 zusammengeführt: gleiche Regelgrundlage wie die AGFK-Werkzeuge, DTV und Schwerverkehr aus den Zählstellen der SVZ 2021). Offen als PR #11–#13: v6.9 Variantenvergleich verteilt Breiten nach Regelwerten, Zweirichtungsradweg einseitig 3,00 m; v6.10 Belastungsbereiche aus ERA 2010 Bild 7 abgelesen; v6.11 OSM-Auszug Saarland (Straßen ohne Internetabfrage, Umfeld mit Schulen, Kitas, Querungen).
- Status neu: v6.8 live im Repo; v6.9 bis v6.11 warten auf Zusammenführen (Reihenfolge #11, #12, #13); Plugin-Ordner auf dem PC aufgeräumt
- Frist: —
- AKUT: nein
