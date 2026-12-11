# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Radwerk-Seite

Neue Website für Radwerk (lokaler Fahrradladen, weitere Filiale in Göttingen geplant). Entstanden im Kurs "KI in Unternehmen: Strategische Anwendung" der Business Trends Academy (Agentic Engineering). Übungsfirma: Personen, Zahlen und Kunden sind fiktiv (siehe [design.md](design.md)).

## Projektstand
- Noch kein Code. Es gibt nur Dokumente: [notizen.md](notizen.md) und [protokoll.md](protokoll.md) (Kundengespräch), [PRD.md](PRD.md), [tech-spec.md](tech-spec.md), [design.md](design.md).
- Bei Unklarheiten dort nachsehen, nicht raten.

## Wer sagt was
- [PRD.md](PRD.md): was und warum (Ziele, Zielgruppe, Akzeptanzkriterien)
- [tech-spec.md](tech-spec.md): Aufbau, Technik, Dateien, Regeln, offene Fragen
- [design.md](design.md): Farben, Schrift, Logo, Bausteine, Tonalität
- Quelle für alles andere: [notizen.md](notizen.md)

## Architektur (geplant, siehe tech-spec.md)
- Reines HTML, CSS und JavaScript, **eine** `index.html`, **kein Build-Schritt**, keine Frameworks oder npm. Es gibt keine Build-, Lint- oder Testbefehle; zum Ansehen die Datei im Browser öffnen.
- CSS im `<style>`-Block, JS im `<script>`-Block am Ende. Keine Inline-Styles, kein `onclick`, Ereignisse per `addEventListener`.
- Ansichten innerhalb der `index.html` per Hash-Routing: Startseite `#/`, B2B-Unterseite `#/b2b`, dazu Impressum und Datenschutz.
- Inhalte (Texte, Team, Öffnungszeiten) stehen im HTML, nicht im Skript.
- Der B2C-Shop bleibt beim externen Anbieter und wird nur verlinkt oder eingebunden.
- Bilder und Logo liegen in `bilder/`. Logo nur als `radwerk-mitte-wortmarke-icon.svg`, nie nachzeichnen oder umfärben.

## Inhaltliche Leitplanken
- Ziel: B2B-Neukunden gewinnen (Dienstradleasing, Wartung), Privatkunden halten, moderneres Design. Identität "das nette Radwerk", lokal orientiert.
- B2B-Unterseite mit ersten Infos, **keine genauen Preise** (auch keine "ab"-Preise oder Beispielrechnungen), gern in Stufen.
- Alle Funktionen der alten Seite müssen erhalten bleiben.
- Budget 6.000 €, Abschluss Ende Q1. Abnahme: Merle, in Abstimmung mit ihrem Vater.
- Erfolg: Zahl der B2B-Anfragen, -Kunden und -Bestellungen (Messung ab ca. 6 Monaten nach Launch). Anfragen müssen daher zählbar erfasst werden.
- Texte per Sie, sachlich und warm. Keine Superlative ohne Beleg, keine absoluten Zusagen wie "wartungsfrei". KI-generierte Bilder sichtbar kennzeichnen.

## Arbeitsweise
- Halte dich an [PRD.md](PRD.md), [tech-spec.md](tech-spec.md) und [design.md](design.md)
- Sprache: Deutsch für Texte und Kommentare
- Git: Branch `main`, kleine Commits mit kurzer deutscher Beschreibung
- Nicht committen: `.env`, `node_modules/`, `Thumbs.db`, `.DS_Store` (steht in [.gitignore](.gitignore))
- Offene Punkte aus [notizen.md](notizen.md) und der Offene-Fragen-Liste der tech-spec (z. B. Systemanbindungen, genaue Inhalte, Formularweg) vor der Umsetzung mit dem Kunden klären

## Bekannte Widersprüche
- [design.md](design.md) nennt Plus Jakarta Sans über Google Fonts, [tech-spec.md](tech-spec.md) schließt Google-Fonts-Einbindung aus Datenschutzgründen aus. Vor dem Bauen klären (Vorschlag: Schrift lokal einbinden).
