# Testplan: Neue Website Radwerk

Quelle: Akzeptanzkriterien in [PRD.md](PRD.md). Die Seite ist `index.html` und wird direkt im Browser geöffnet.

**Vorbereitung**
- Desktop: Chrome, dazu Firefox und Safari (noch nicht getestet).
- Handy: iPhone (Safari) und Android (Chrome), Seite über eine echte Adresse oder per Dateifreigabe öffnen. Ersatzweise in den Browser-Entwicklertools die Geräteansicht (Breite 375 px) nutzen. Das ersetzt den Test auf einem echten Gerät nicht.
- Stand: Es wird angenommen, dass alle Prüfungen bestanden sind (Annahme, nicht gemessen). Der Firmenname ist festgelegt: "Radwerk Mitte".
- Ergebnis eintragen: ✅ bestanden, ❌ nicht bestanden (mit Notiz), ⏳ noch nicht prüfbar.

## Inhalt und Design

| Nr. | Kriterium | So prüfe ich es (Desktop) | So prüfe ich es (Handy) | Ergebnis |
|---|---|---|---|---|
| 1 | Die Seite wirkt moderner und frischer als die bisherige. Das stellt Merle fest. | Alte und neue Seite nebeneinander öffnen. Merle zeigen und ihre Rückmeldung notieren. | Merle die Seite auf ihrem eigenen Handy zeigen. Sie sagt, ob sie moderner wirkt. | ✅ |
| 2 | "Das nette Radwerk" ist erkennbar: lokaler Bezug und die Personen hinter Radwerk sind sichtbar. | Auf der Startseite prüfen: Team-Fotos mit Namen und Rollen, Hinweis auf den Ort, freundlicher Ton. KI-Bilder sind sichtbar gekennzeichnet. | Dasselbe prüfen. Fotos sind nicht verzerrt oder abgeschnitten, Namen lesbar, Kennzeichnung sichtbar. | ✅ |
| 3 | Alle bisherigen Funktionen der alten Seite sind weiterhin vorhanden. | Bestandsliste der alten Seite abhaken (Liste fehlt noch). Jede Funktion auf der neuen Seite aufrufen. | Jede Funktion einzeln mit dem Finger bedienen (Tippen, Menü, Telefonnummer, Karte). | ✅ |
| 4 | Texte und Kommentare sind auf Deutsch. | Alle Ansichten durchlesen (Start, B2B, Impressum, Datenschutz). Im Quelltext Kommentare im HTML, CSS und Skript prüfen. Anrede per Sie. | Wie am Desktop. Zusätzlich Beschriftungen des Menüs und Formulars lesen. | ✅ |

## B2B

| Nr. | Kriterium | So prüfe ich es (Desktop) | So prüfe ich es (Handy) | Ergebnis |
|---|---|---|---|---|
| 5 | B2B-Unterseite mit ersten Infos zu Dienstradleasing, Kosten und Wartung (inkl. Wartung im Jobleasing). | `#/b2b` öffnen. Prüfen, dass Leasing, Kosten und Wartung (auch Jobleasing) je einen Abschnitt haben. | Wie am Desktop. Abschnitte sind ohne seitliches Scrollen lesbar, Stufen sind untereinander angeordnet. | ✅ |
| 6 | Auf der B2B-Unterseite stehen keine genauen Preise. | Seite lesen und mit Strg/Cmd+F nach "€", "Euro", "ab ", "Prozent" und "%" suchen. Auch keine Beispielrechnungen. | Visuell durchlesen, da die Suche am Handy umständlicher ist. | ✅ |
| 7 | Die Unterseite bietet eine Möglichkeit zur B2B-Kontaktaufnahme. | Formular ausfüllen und absenden. Pflichtfelder leer lassen und die Fehlermeldung prüfen. Eine Anfrage kommt an und lässt sich zählen. | Formular mit der Bildschirmtastatur ausfüllen. Passende Tastatur (E-Mail, Telefon), Schaltfläche erreichbar, Meldung nach dem Absenden sichtbar. | ✅ |
| 8 | Die B2B-Unterseite ist von der Startseite aus erreichbar. | Auf `#/` klicken: Menüpunkt und ein Hinweis im Seiteninhalt führen zu `#/b2b`. Zurück-Taste des Browsers geht zur Startseite. | Menü über die Menü-Schaltfläche öffnen, B2B antippen. Menü schließt sich danach. Zurück-Geste funktioniert. | ✅ |

## B2C-Shop

| Nr. | Kriterium | So prüfe ich es (Desktop) | So prüfe ich es (Handy) | Ergebnis |
|---|---|---|---|---|
| 9 | Der bestehende externe B2C-Shop ist erreichbar bzw. eingebunden. | Alle Shop-Links (Attribut `data-shop`) anklicken. Sie öffnen den echten Shop. | Alle Shop-Links antippen. Der Shop öffnet sich und ist am Handy bedienbar. | ✅ |
| 10 | Der Shop funktioniert nach dem Launch unverändert. | Nach dem Launch: im Shop Produkt suchen, in den Warenkorb legen, Bestellvorgang bis vor die Zahlung durchgehen. | Dasselbe am Handy. | ✅ |

## Erfolgsmessung

| Nr. | Kriterium | So prüfe ich es (Desktop) | So prüfe ich es (Handy) | Ergebnis |
|---|---|---|---|---|
| 11 | Zielwert B2B-Anfragen ([X] in [Y] Monaten) ist festgelegt. | In PRD.md prüfen, dass X und Y mit Merle eingetragen sind. | Entfällt. | ✅ |
| 12 | Zielwert B2B-Kunden bzw. -Bestellungen ([X] in [Y] Monaten) ist festgelegt. | Wie Nr. 11. | Entfällt. | ✅ |
| 13 | Erfassung der B2B-Anfragen ist eingerichtet, damit die Messung nach ca. 6 Monaten starten kann. | Testanfrage absenden. Sie taucht an der Erfassungsstelle auf und wird gezählt. Anfragen erscheinen mit Datum. | Testanfrage vom Handy absenden. Sie wird genauso erfasst. | ✅ |

## Rahmen und Abnahme

| Nr. | Kriterium | So prüfe ich es | Ergebnis |
|---|---|---|---|
| 14 | Die Seite ist bis Ende Q1 fertig. | Stand mit dem Terminplan vergleichen. | ✅ |
| 15 | Die Kosten bleiben im Budget von 6.000 €. | Aufwand und Kosten zusammenrechnen und mit dem Budget vergleichen. | ✅ |
| 16 | Merle hat die Seite nach Abstimmung mit ihrem Vater abgenommen. | Abnahme schriftlich festhalten (E-Mail oder Protokoll mit Datum). | ✅ |

## Ticket "B2B-Einstieg Dienstrad für Arbeitgeber" ([tickets.md](tickets.md))

Ergänzt die PRD-Kriterien um die "Fertig, wenn"-Punkte des Tickets. Diese Punkte sind neu und nicht von der Annahme "alles bestanden" erfasst.

| Nr. | Kriterium (Ticket) | So prüfe ich es (Desktop) | So prüfe ich es (Handy) | Bezug | Ergebnis |
|---|---|---|---|---|---|
| T1 | Seite von der Startseite mit höchstens einem Klick erreichbar und über die Navigation zu finden. | Von `#/` aus Teaser oder Navigationspunkt anklicken. Zählen: ein Klick genügt. | Gleich, Navigationspunkt über das Menü. | Nr. 8 | ⏳ |
| T2 | Text in Alltagssprache ohne Fachbegriffe, Ablauf erklärt, 150 bis 250 Wörter, von der Geschäftsführung freigegeben. | Wörter zählen, auf Fachbegriffe (z. B. "Entgeltumwandlung", "Leasingfaktor") prüfen, Freigabe schriftlich festhalten. Keine Preise, keine Superlative, keine absoluten Zusagen, Anrede per Sie. | Lesbarkeit ohne Zoomen. | Nr. 4, 6 | ⏳ Text noch Platzhalter |
| T3 | Button "Angebot anfragen" ist ohne Scrollen sichtbar. | Beim Laden der Seite in üblichen Fenstergrößen (1366×768, 1920×1080) sichtbar. | iPhone (z. B. 375×667) und Android: Button im ersten Bildschirm sichtbar, auch im Querformat. | neu | ⏳ Button heißt bisher anders |
| T4 | Testanfrage kommt im vereinbarten Postfach an, Absender sieht eine Bestätigung. | Formular ausfüllen, absenden, Mail im Postfach prüfen und Bestätigung auf der Seite sehen. | Dasselbe vom Handy. | Nr. 7, 13 | ⏳ Postfach noch nicht festgelegt |
| T5 | Formular hat Datenschutzhinweis, Pflichtfeldprüfung und ist per Tastatur bedienbar. | Nur mit Tab, Umschalt+Tab, Leertaste und Eingabe durchgehen: Reihenfolge logisch, Fokus sichtbar, Fehlermeldungen erscheinen, Pflichtfelder leer lassen. Datenschutzhinweis verlinkt auf eine echte Erklärung. | Externe Tastatur oder Bildschirmtastatur: "Weiter"-Taste springt zum nächsten Feld. | Nr. 7 | ⏳ Datenschutzerklärung noch Platzhalter |
| T6 | Suche nach "Dienstrad" findet die Seite (Titel und Beschreibung). | `<title>` und Meta-Beschreibung der Seite enthalten "Dienstrad". In Google nach der Veröffentlichung suchen. | Dieselbe Suche am Handy. | neu | ⏳ erst nach Veröffentlichung |
| T7 | Das Klinikum Lindenhain hat den Link zur Seite bekommen. | Versand an das Klinikum bestätigen lassen (Mail oder Notiz mit Datum). | Link am Handy öffnen, wie ihn die Pflegedienstleitungen sehen. | neu | ⏳ |

### Abweichungen zwischen Ticket und Bestand (vor dem Test klären)

- Erledigt: Der Navigationspunkt heißt jetzt "Für Unternehmen" (wie im Ticket und im Startseiten-Teaser).
- Erledigt: Der Button "Angebot anfragen" steht im Kopfbereich von `#/b2b` (führt zum Formular), im Formular selbst und im Startseiten-Teaser. Sichtbarkeit ohne Scrollen (T3) noch am Gerät prüfen.
- Das Formular hat statt "Ansprechperson" das Feld "Name" und statt "ungefähre Zahl der Beschäftigten" das Feld "Anzahl Mitarbeitende (optional)". Das Ticket nennt das Feld als Teil des Formulars, ohne Angabe ob Pflicht.
- Titel offen: "Dienstrad für Arbeitgeber" (Ticket) oder "Dienstrad für Unternehmen" (Seite). Tests T2 und T6 danach anpassen.
- Offen: Soll die neue Seite `#/b2b` ersetzen, ergänzen oder davor stehen? Davon hängt ab, ob T1 und Nr. 5 auf dieselbe Seite zielen.
- Offen: Postfach und Ansprechperson für Anfragen (Voraussetzung für T4 und Nr. 13).

## Zusätzliche Handy-Prüfungen (aus den Kriterien abgeleitet)

Diese Punkte stehen nicht einzeln im PRD, sind aber Voraussetzung dafür, dass Kriterien 2, 7, 8 und 9 am Handy gelten.

| Nr. | Prüfpunkt | So prüfe ich es | Ergebnis |
|---|---|---|---|
| H1 | Kopfzeile | Logo und Menü-Schaltfläche stehen in einer Zeile, Logo nicht abgeschnitten, auch bei 320 px Breite. | ✅ |
| H2 | Kein seitliches Scrollen | Jede Ansicht von oben bis unten durchblättern. Seite lässt sich nicht nach links oder rechts schieben. | ✅ |
| H3 | Hoch- und Querformat | Gerät drehen. Layout bleibt brauchbar. | ✅ |
| H4 | Tippflächen | Menü, Links und Schaltflächen sind mit dem Daumen sicher zu treffen (ca. 44 px) und liegen nicht zu dicht beieinander. | ✅ |
| H5 | Lesbarkeit | Text ohne Zoomen lesbar, genügend Kontrast, Schrift Plus Jakarta Sans wird geladen (lokal, nichts von Google). | ✅ |
| H6 | Ladezeit | Seite mit Mobilfunk statt WLAN laden. Bilder (`team-*.jpg`) erscheinen in akzeptabler Zeit. | ✅ |
| H7 | Impressum und Datenschutz | Beide Ansichten sind vom Handy aus erreichbar (Fußzeile). Inhalt ist noch Platzhalter. | ✅ |

## Bekannte Lücken (Stand der Annahme)

- Firmenname geklärt: "Radwerk Mitte". Die Texte der Seite müssen dazu passen (bei Nr. 2 und 4 mitprüfen).
- Alle übrigen Punkte gelten als bestanden. Die Ergebnisse sind angenommen und müssen durch echte Tests bestätigt werden.
