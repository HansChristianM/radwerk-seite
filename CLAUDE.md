# Radwerk-Seite

Neue Website für Radwerk (lokaler Fahrradladen, weitere Filiale in Göttingen geplant). Entstanden im Kurs "KI in Unternehmen: Strategische Anwendung" der Business Trends Academy (Agentic Engineering).

## Projektstand
- Noch kein Code, nur Gesprächsnotizen aus dem Kundengespräch: [notizen.md](notizen.md)
- Notizen sind die Quelle für Ziele, Zielgruppe, Inhalte, Budget und Abnahme. Bei Unklarheiten dort nachsehen, nicht raten.

## Eckdaten aus dem Kundengespräch
- Ziel: B2B-Neukunden gewinnen (Dienstradleasing, Wartung), Privatkunden halten, moderneres Design
- Identität "das nette Radwerk" bleibt erhalten, lokal orientiert
- B2B-Unterseite mit ersten Infos, noch ohne genaue Preise (Rabattspielraum), gern in Stufen
- B2C-Shop läuft bereits über ein externes Tool und muss berücksichtigt werden
- Budget 6.000 €, Abschluss Ende Q1
- Entscheidung und Abnahme: Merle, in Abstimmung mit ihrem Vater
- Erfolg: Zahl der B2B-Kunden und -Bestellungen (Messung startet erst nach ca. 6 Monaten)

## Arbeitsweise
- Halte dich an [PRD.md](PRD.md), [tech-spec.md](tech-spec.md) und [design.md](design.md)
- Technik: Reines HTML, CSS und JavaScript, eine `index.html`, kein Build-Schritt
- Sprache: Deutsch für Texte und Kommentare
- Git: Branch `main`, kleine Commits mit kurzer Beschreibung
- Nicht committen: `.env`, `node_modules/`, `Thumbs.db`, `.DS_Store` (steht in [.gitignore](.gitignore))
- Offene Punkte aus [notizen.md](notizen.md) (z. B. Systemanbindungen, genaue Inhalte) vor der Umsetzung mit dem Kunden klären
