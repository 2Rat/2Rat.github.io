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


### 2026-12-23 · Werkzeuge / Tool-Portal (AGFK) · Adress-Schutz
- Was: AGFK-Werkzeuge laufen nur noch unter den freigegebenen Adressen (Adress-Schutz in allen sieben Seiten); Fußzeile mit Hinweis „Kopieren, Weitergabe und Nachbau nicht gestattet“. Projekt-Check v65, Zuständigkeiten v95, Fördermittel-Finder v30, Vergabe-Assistent v23, VwV-StVO v78 (Quell-Repo vwv-stvo mitgezogen).
- Status neu: live seit 23.12.2026 (erst Testadresse, dann main)
- Offen: Workshop-Zugang zum Jahresende deaktivieren statt löschen; Adresse bleibt auf der Liste
- Frist: —
- AKUT: nein

### 2026-12-25 · Werkzeuge / Tool-Portal (AGFK) · Planungsdaten am Standort
- Was: Projekt-Check v67-test und Zuständigkeiten v97-test zeigen am Kartenpunkt vier neue Zeilen – Fahrbahnbreite (ATKIS), Straßenraum (Liegenschaftskataster), Gelände mit Längsneigung (DGM1), Schutzgebiete; live vom Geoportal Saarland, neues Modul rp-amt.js. Hinweistext zur Fahrbahnbreite neu gefasst (VwV-StVO v79, Quell-Repo vwv-stvo Zweig hinweis-breite). Lärmkartierung nicht eingebaut (Dienst zu langsam).
- Status neu: nur Testzweig (test-musterloesungen, Testadresse), main unverändert
- Offen: Durchsicht durch Armin; beim Push auf main den Zweig hinweis-breite mitnehmen
- Frist: —
- AKUT: nein
