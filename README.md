# Merkzirkus

Offline-Android-App: Gedächtnistraining für Kinder und Erwachsene. Im
Mittelpunkt stehen die Merktechniken der Gedächtnissportler (verrückte
Bilder und Geschichten, feste Orte), dazu drei schräge Merkaufgaben.
Mehrere Spieler, Alter und Schwierigkeit passen sich an.

APK: [dist/merkzirkus-1.0.apk](dist/merkzirkus-1.0.apk) (v1.0; die APK für v1.1 mit dem Merkpalast ist noch nicht gebaut)

## Spiele

| Spiel | Art | Ablauf | Umfang (Stufe 1 → 10) | Geschafft, wenn |
|---|---|---|---|---|
| Geschichten-Kette | Technik | Wörter einzeln ansehen, mit dem vorigen zu einem verrückten Bild verbinden; danach Kacheln in der Reihenfolge antippen (ab Stufe 5 mit zwei falschen dazwischen) | 4 → 13 Wörter | höchstens 1 Fehlgriff (ab 12 Wörtern 2) |
| Zahlen-Bilder | Technik | Stufe 1–2: zu jeder Ziffer das Bild wählen. Ab Stufe 3: Zahl mit ihren Bildern ansehen, dann eintippen | Quiz, dann 4 → 11 Ziffern | Quiz 9 von 10, Zahl exakt |
| Körper-Route | Technik | Dinge an Körperstellen ablegen (Füße bis Haare); danach je Stelle das Ding aus vier wählen, ab Stufe 5 in gemischter Reihenfolge | 3 → 10 Stationen | alle, ab 6 Stationen ein Fehler erlaubt |
| Namen & Gesichter | Technik | Gesicht, Name und Merkbild ansehen; danach zu jedem Gesicht den Namen aus vier wählen | 3 → 9 Personen | alle, ab 6 Personen ein Fehler erlaubt |
| Rückwärts-Kette | Aufgabe | Dinge blitzen nacheinander auf, rückwärts antippen | 3 → 12 Dinge | fehlerfrei |
| Was ist anders? | Aufgabe | Bildfeld ansehen, nach einer Pause ist ein Feld getauscht; dreimal pro Runde | 4 → 16 Felder | 2 von 3 |
| Leuchtweg | Aufgabe | Felder leuchten nacheinander auf, Weg nachtippen | 3 → 12 Felder auf 3×3 bis 5×5 | fehlerfrei |

Bei den Techniken lernt man in eigenem Tempo (Weiter-Knopf); zu jedem Bild
gibt es einen Verrückt-Tipp ("Lass es explodieren!"). Bei den Aufgaben läuft
die Darbietung von selbst.

## Merkpalast zum Selberbauen

Die Loci-Methode mit eigenen Orten und eigenen Inhalten (Startseite →
*Dein Merkpalast*):

- **Route:** Name plus 3 bis 30 Orte, einer je Zeile, in Gehreihenfolge. Für
  den Einstieg gibt es die Vorlage „Wohnung" (zehn Orte, änderbar).
- **Liste:** Name plus 3 bis 30 Einträge, einer je Zeile. Beliebiger Text,
  auch „dog = Hund". Leere und doppelte Zeilen fallen weg, Zeilen werden auf
  40 Zeichen gekürzt.
- **Üben:** Route und Liste wählen. *Einprägen und abfragen* zeigt Ort für
  Ort mit Verrückt-Tipp, danach wird je Ort der Eintrag aus vier gewählt (ab
  fünf Orten gemischt; die falschen Antworten stammen aus derselben Liste).
  *Nur abfragen* erscheint, sobald diese Liste zuletzt an dieser Route lag,
  und ist für den Test am nächsten Tag gedacht.
- **Lange Listen:** Hat die Liste mehr Einträge als die Route Orte, wird sie
  in Teile von Routenlänge zerlegt (1–10, 11–20, …).
- **Wertung:** keine Stufen. Geschafft nach derselben Regel wie die
  Körper-Route (alle, ab 6 Orten ein Fehler erlaubt); dafür gibt es Sterne
  in Höhe der halben Länge, aufgerundet.

Eine Route merkt sich nur ihre letzte Belegung (`last`), so wie der Kopf
auch: Wer Teil 2 an dieselbe Route legt, überschreibt Teil 1.

Tippen ist nur beim Anlegen nötig; abgefragt wird wie überall per Auswahl.

## Alter und Schwierigkeit

- **Spieler:** beliebig viele Profile mit Name und Altersgruppe.
- **Altersgruppe** (Kind 6–9, Kind 10–13, ab 14 und Erwachsene) bestimmt die
  Einstiegsstufe (1, 2, 3), den Zeitfaktor für alles, was von selbst abläuft
  (1,4 / 1,15 / 1), und ob die Erklärungen in der Kinder- oder
  Erwachsenenfassung erscheinen.
- **Stufe** je Spiel und Spieler, 1 bis 10: geschafft → eine höher, nicht
  geschafft → eine tiefer. Sterne in Höhe der Stufe für jede geschaffte
  Runde.

## Einordnung

Die Merktechniken (Geschichten-, Zahl-Form-, Loci-Methode, Namen als Bilder)
sind gut belegt, wenn man sie anwendet. Die drei Aufgaben ohne Technik
verbessern vor allem die Leistung in diesen Aufgaben; ein allgemein
stärkeres Gedächtnis verspricht die App nicht und sagt das auch.

## Datenmodell (localStorage)

`merkzirkus.data.v1`: `{schema, cur, profiles: [{id, name, age: 'k1'|'k2'|'e',
levels: {spiel: stufe}, stats: {spiel: {n, ok, best}}, stars,
palaces: [{id, name, stations: [text], last: {list, part, ts, right, n}}],
lists: [{id, name, items: [text]}]}]}`

`palaces` und `lists` gibt es seit v1.1; sie fehlen in älteren Ständen und
werden beim ersten Öffnen des Merkpalasts angelegt (rein additiv, deshalb
weiter `v1`). `stats.palast` zählt die Merkpalast-Runden.

Es gibt keine Brücke zu Android und kein Backup: Der Spielstand liegt nur
auf dem Gerät.
