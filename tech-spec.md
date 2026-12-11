# Tech-Spec: Neue Website Radwerk

Quelle: [PRD.md](PRD.md), [protokoll.md](protokoll.md), [notizen.md](notizen.md)

## Leitentscheidungen

- Reines HTML, CSS und JavaScript, **eine** `index.html`, **kein Build-Schritt**, keine Frameworks, kein npm.
- Die Seite läuft per Doppelklick lokal und auf jedem statischen Hosting (Hoster noch offen, siehe Offene Fragen).
- Die B2B-"Unterseite" ist eine Ansicht innerhalb der `index.html` (Hash-Routing, `#/b2b`). So bleibt es bei einer HTML-Datei und die Unterseite ist trotzdem direkt verlinkbar.
- Der B2C-Shop bleibt beim externen Anbieter und wird nur verlinkt (oder eingebunden, siehe Offene Fragen). Wir bauen keinen eigenen Shop.
- Texte und Kommentare auf Deutsch.

## Aufbau

### Ansichten

| Ansicht | Hash | Inhalt |
|---|---|---|
| Startseite | `#/` (Standard) | Hero, Radwerk als "das nette Radwerk", Leistungen, Team, Standort(e), Shop-Link, B2B-Teaser |
| B2B | `#/b2b` | Dienstradleasing, Kosten (ohne genaue Preise), Wartung inkl. Jobleasing, Kontaktformular |

Beide Ansichten sind `<section>`-Blöcke in der `index.html`. Das Skript zeigt je nach Hash genau einen an und setzt Titel und Fokus neu. Unbekannte Hashes führen zur Startseite.

### Startseite (von oben nach unten)

1. Kopfzeile mit Logo, Navigation (Start, Leistungen, Team, Standort, B2B, Shop, Kontakt)
2. Hero: lokaler Bezug, zwei Aktionen ("Zum Shop", "Für Unternehmen")
3. Leistungen (bisherige Funktionen der alten Seite, Liste siehe Offene Fragen)
4. Team: die Personen hinter Radwerk (Foto, Name, Rolle)
5. B2B-Teaser mit Link auf `#/b2b`
6. Standort, Öffnungszeiten, Kontakt (Göttingen später ergänzbar, Daten getrennt halten)
7. Fußzeile mit Impressum, Datenschutz

### B2B-Ansicht

1. Einleitung mit lokaler Verbundenheit (B2B-Kundschaft kennt Radwerk nicht persönlich)
2. Dienstradleasing: Ablauf in wenigen Schritten
3. Kosten: Erklärung der Kostenbausteine, **keine genauen Preise** (Rabattspielraum), Hinweis "Angebot auf Anfrage"
4. Wartung, inkl. Wartung im Jobleasing
5. Ausbaustufen: Inhalte als einzelne Blöcke, die später ergänzt werden können
6. Kontaktformular für B2B-Anfragen

## Technik

- HTML5, semantisch (`header`, `nav`, `main`, `section`, `footer`), `lang="de"`.
- CSS in einem `<style>`-Block im Kopf, Variablen (`--farbe-*`, `--abstand-*`) für Farben, Schrift, Abstände. Mobile-first, Breakpoints per `min-width`.
- JavaScript in einem `<script>`-Block am Ende, ohne Module und Bibliotheken.
- Schrift: Plus Jakarta Sans (SIL Open Font License), lokal eingebunden aus `schriften/`, keine Google-Fonts-Einbindung (Datenschutz). Fallback: `system-ui`.
- Bilder: im Ordner `bilder/`, `loading="lazy"`, `alt`-Texte auf Deutsch, Breite/Höhe gesetzt gegen Layout-Sprünge.

### Skript-Aufgaben (klein halten)

1. **Routing:** `hashchange` und Start: passende Ansicht zeigen, `document.title` setzen, Fokus auf Hauptüberschrift, nach oben scrollen.
2. **Mobiles Menü:** Auf-/Zuklappen mit `aria-expanded`.
3. **B2B-Formular:** Validierung, Statusmeldung, Absenden (Weg offen, siehe Offene Fragen).
4. **Erfassung der Anfragen:** Jede B2B-Anfrage muss zählbar sein (Akzeptanzkriterium Erfolgsmessung). Umsetzung abhängig vom Formularweg.

### Kontaktformular (B2B)

Pflichtfelder: Name, Firma, E-Mail, Nachricht. Optional: Telefon, Anzahl Mitarbeitende, Interesse (Leasing, Wartung, beides). Ein Kontrollkästchen zur Datenschutzeinwilligung. Ein verstecktes Feld (Honeypot) gegen Spam. Fehlertexte stehen direkt am Feld, Meldungen auf Deutsch.

## Dateien

```
radwerk-seite/
├── index.html          # gesamte Seite: Markup, CSS, JS
├── bilder/             # Fotos Team, Laden, Räder (optimiert, WebP/JPG)
├── schriften/          # Plus Jakarta Sans (WOFF2) und OFL-Lizenz
├── favicon.svg
├── PRD.md
├── tech-spec.md
├── protokoll.md
├── notizen.md
├── CLAUDE.md
└── .gitignore
```

Impressum und Datenschutz liegen zunächst als Abschnitte in der `index.html` (Ansichten `#/impressum`, `#/datenschutz`). Weitere Dateien nur, wenn nötig (z. B. `robots.txt`, `sitemap.xml` je nach Hoster).

## Regeln

### Code
- Eine HTML-Datei, kein Build, keine Abhängigkeiten. Neue Bibliotheken nur nach Rücksprache.
- Sprechende, deutsche Kommentare; Klassen- und Funktionsnamen auf Englisch oder Deutsch, aber einheitlich (Vorschlag: Klassen und Funktionen englisch, Texte und Kommentare deutsch).
- Keine Inline-Styles, kein `onclick`-Attribut: Stile im `<style>`, Ereignisse per `addEventListener`.
- Inhalte (Texte, Team, Öffnungszeiten) stehen im HTML, nicht im Skript, damit sie ohne JS-Kenntnisse pflegbar sind.
- Externe Links zum Shop mit `rel="noopener"`.

### Inhalt
- Auf der B2B-Ansicht **keine genauen Preise**. Auch nicht als Beispielrechnung oder "ab"-Preis.
- Ton: "das nette Radwerk", persönlich, lokal. Personen sichtbar.
- Alle Funktionen der alten Seite bleiben erhalten (Abgleich vor Abnahme).

### Qualität
- Barrierefreiheit: Kontrast mind. WCAG AA, Tastaturbedienung, sichtbarer Fokus, Alternativtexte, Formularfelder mit `label`.
- Responsiv von 320 px bis Desktop, getestet in aktuellem Chrome, Firefox, Safari (iOS und macOS).
- Performance: Bilder komprimiert, Gesamtgröße der Startseite möglichst unter 1 MB ohne Fremdressourcen.
- Datenschutz: Keine Tracker oder Fremdeinbindungen ohne Einwilligung und Klärung (siehe Offene Fragen). Impressum und Datenschutzerklärung sind Pflicht vor Launch.
- SEO-Grundlagen: `title`, `meta description`, Open-Graph-Tags, lokale Struktur (Schema.org `LocalBusiness`).

### Arbeitsweise
- Git: Branch `main`, kleine Commits mit kurzer deutscher Beschreibung.
- Nicht committen: `.env`, `node_modules/`, `Thumbs.db`, `.DS_Store`.
- Keine Umsetzung von Inhalten, die in [PRD.md](PRD.md) als offen markiert sind, ohne Klärung mit dem Kunden.
- Abnahme durch Merle (nach Abstimmung mit ihrem Vater); Abgleich mit den Akzeptanzkriterien der PRD.

## Umsetzung in Schritten

1. Gerüst: `index.html` mit Routing, Navigation, leeren Ansichten
2. Design: Farben, Schrift, Layout (Entwurf zur Freigabe durch Merle)
3. Startseite mit Platzhalter-Inhalten
4. B2B-Ansicht mit Formular
5. Shop-Anbindung
6. Inhalte, Bilder, Rechtstexte einpflegen
7. Tests (Geräte, Barrierefreiheit, Formular) und Abnahme
8. Launch und Einrichtung der Anfragen-Erfassung

## Offene Fragen

### Hosting und Betrieb
1. Wo wird die Seite gehostet, und wer verwaltet Domain und Hoster? Läuft die alte Seite schon dort, und wie wird umgezogen (URLs, Weiterleitungen)?
2. Wer pflegt die Seite nach dem Launch? Reicht Pflege im HTML, oder braucht Radwerk ein Redaktionssystem? (Reines HTML ohne CMS setzt jemanden mit Grundkenntnissen voraus.)

### Shop und Systeme
3. Welches externe Tool betreibt den B2C-Shop, unter welcher Adresse? Reicht ein Link, oder soll er per `iframe` oder Widget eingebunden werden (hängt davon ab, ob der Anbieter das erlaubt)?
4. Soll das Design des Shops angepasst werden, oder bleibt er unverändert (PRD: "funktioniert unverändert")?
5. Ist eine Anbindung an CRM oder Bestellsystem für B2B gewünscht? Welches System ist das? Ohne Server ist nur Weiterleitung per E-Mail oder externer Formulardienst möglich.

### B2B-Formular und Erfolgsmessung
6. Wohin gehen die Anfragen, und auf welchem Weg: `mailto:`, externer Formulardienst (z. B. Formspree, Getform) oder Formular des Hosters? Alle drei brauchen Klärung zu Kosten und Datenschutz (Auftragsverarbeitung).
7. Wie werden Anfragen gezählt, damit nach ca. 6 Monaten gemessen werden kann? Reicht eine Auswertung des Postfachs oder des Formulardienstes, oder soll ein datenschutzfreundliches Zählwerkzeug (z. B. Plausible, Matomo) laufen?
8. Zielwerte [X] und [Y] für B2B-Anfragen und B2B-Kunden bzw. -Bestellungen (Platzhalter in der PRD).

### Inhalte
9. Welche Funktionen und Seiten hat die alte Seite genau? Ohne Bestandsliste lässt sich "nichts geht verloren" nicht prüfen. Kann jemand die alte Seite zeigen?
10. Welche Inhalte gehören auf die B2B-Ansicht (Leasingmodelle, Partner, Ablauf, Wartungspakete, Jobleasing)? In welchen Stufen soll sie wachsen, und was kommt in Stufe 1?
11. Welche Texte, Fotos und Logos liefert Radwerk, welche erstellen wir? Dilan und Svenja nutzen KI für B2B bzw. Bilder: Sind KI-Bilder auf der Seite erwünscht und zu kennzeichnen?
12. Welche Personen sollen im Team gezeigt werden, und liegen Einwilligungen für Fotos vor?
13. Gibt es ein bestehendes Corporate Design (Farben, Schrift, Logo), oder wird das neu entwickelt?
14. Sollen Göttingen und weitere Filialen schon in Stufe 1 auftauchen, oder nur vorbereitet sein?

### Recht
15. Liegen Impressum und Datenschutzerklärung vor? Wer erstellt sie? Werden Fremdressourcen (Karte, Schrift, Video, Shop-Einbindung) genutzt, die eine Einwilligung (Cookie-Hinweis) erfordern?

### Projekt
16. Umfang der ersten Ausbaustufe und Jahr des Abschlusses ("Ende Q1", welches Jahr?) sind lt. Notizen unklar. Passt der Umfang zum Budget von 6.000 €?
17. Wie läuft die Abnahme konkret (Termine, Testversion unter welcher Adresse), und wer gibt vorher Entwürfe frei?
18. Ist die Einschränkung "alles in einer `index.html`" mit wachsendem Inhalt (weitere B2B-Stufen, Filialen) langfristig gewollt? Bei deutlich mehr Seiten wäre eine Aufteilung in mehrere Dateien sinnvoll, weiterhin ohne Build-Schritt.
