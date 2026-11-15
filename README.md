# Merkzirkus

Offline-Android-App: Gedächtnistraining für Kinder und Erwachsene. Im
Mittelpunkt stehen die Merktechniken der Gedächtnissportler (verrückte
Bilder und Geschichten, feste Orte), dazu drei schräge Merkaufgaben.
Mehrere Spieler, Alter und Schwierigkeit passen sich an.

APK: [dist/merkzirkus-1.0.apk](dist/merkzirkus-1.0.apk)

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
levels: {spiel: stufe}, stats: {spiel: {n, ok, best}}, stars}]}`

Es gibt keine Brücke zu Android und kein Backup: Der Spielstand liegt nur
auf dem Gerät.
