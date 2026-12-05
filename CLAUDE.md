# Merkzirkus

> **Stillgelegt (2026-12-05), nur noch Archiv.** Lebt in [zirkus](../zirkus) (Bereich Merken).
> Am Pixel per `pm uninstall -k` entfernt (App-Daten bleiben bis zur nächsten Installation erhalten).
> Nicht weiterentwickeln.

Offline-Android-App: Gedächtnistraining mit Merktechniken und schrägen
Merkaufgaben für Kinder und Erwachsene. Reine Web-App in einer Datei, die
per [apk-builder](../apk-builder) zur APK wird. Spiele, Stufenregeln und
Datenmodell stehen in [README.md](README.md), Versionen in
[CHANGELOG.md](CHANGELOG.md).

## Build & Test

Kein Bundler, kein Build-Step. Testserver `merkzirkus` aus der
Workspace-`.claude/launch.json` (Port 8200), dann
`http://localhost:8200/web/`. `?debug=1` führt den Selbsttest aus (Konsole
und Zeile auf der Startseite, auch per `mzTests()`). Er muss komplett `OK`
zeigen.

Alle Spiele im Browser durchspielen: `makeRound` in der Konsole so
umhüllen, dass die erzeugte Runde in einer globalen Variable landet, und
einen Roboter per Intervall die richtigen Kacheln, Antworten und Ziffern
tippen lassen (Kacheln per `pointerdown`, Auswahl und Ziffern per `click`).
Ein voller Durchlauf aller sieben Spiele dauert etwa 45 Sekunden.

APK bauen über den Wrapper (hier ohne native Brücke):

```powershell
cd "D:\claude code projects\merkzirkus"
.\build.ps1 -VersionName "1.1" -VersionCode 2 -Release   # signiert -> dist\merkzirkus-<v>.apk
```

## Konventionen

- Alles in `web/index.html`, kein Framework, kein Netzwerk. Bilder sind
  Emoji, es gibt keine Bilddateien.
- Ein Spiel ist ein Eintrag in `GAMES` (Name, Symbol, `kind` 't' Technik
  oder 'a' Aufgabe, Texte `k` für Kinder und `e` für Erwachsene, `run`).
  Umfang je Stufe steht in `N`, die Bestehensregel in `PASS`, die
  Runden-Erzeugung in `makeRound(g, l, rnd)`. Diese drei sind rein und im
  Selbsttest für alle zehn Stufen abgedeckt.
- Der Ablauf nutzt nur die Bausteine `memorize`, `autoSeq`, `orderRecall`,
  `choiceRecall`, `keypad`, `finishRound`. Neue Spiele möglichst daraus
  zusammensetzen.
- Kein Tippen von Wörtern: Abgefragt wird über Kacheln, Auswahl oder
  Ziffernfeld, damit es auch für Kinder am Handy geht. Einzige Ausnahme ist
  das Anlegen eigener Routen und Listen im Merkpalast.
- Der Merkpalast (`startPalast`, `VIEWS.palast`) ist kein Eintrag in `GAMES`
  und hat keine Stufen. Seine Regeln (`parseLines`, `palastParts`,
  `makePalastRound`, `PASS.palast`) sind rein und im Selbsttest. Alles, was
  der Spieler getippt hat, geht nur durch `esc()` ins HTML.
- Texte für Kinder kurz und in Du-Form, ohne Fachwörter.
- Neue Inhalte (`OBJ`, `NAMEN`, `FACES`) ohne Doppelte; der Selbsttest
  prüft das und ob die Vorräte für Stufe 10 reichen.
- Kein `confirm()`/`alert()`: eigene Dialoge über `openModal`.

## Aktueller Stand

v1.1 (code 2, 2026-11-16): Merkpalast zum Selberbauen (README). In einer
Cloud-Sitzung gebaut, deshalb **noch keine APK**: am Laptop
`.\build.ps1 -Release` laufen lassen (Standardwerte stehen auf 1.1 / 2).
Selbsttest 19/19; im Browser per Roboter durchgespielt (Route und Liste
anlegen, zwei Teile, richtig und falsch, Nur-abfragen, Zurück während der
Runde und bei offenem Dialog, Neuladen, Löschen). Am Gerät offen: ob der
Dialog mit dem Textfeld über der Bildschirmtastatur bedienbar bleibt.

v1.0 (code 1, 2026-11-15): sieben Spiele (vier Techniken, drei Aufgaben),
Spielerprofile mit Altersgruppe, zehn Stufen je Spiel, Sterne. Selbsttest
15/15; alle sieben Spiele liefen im Browser mit einem Roboter fehlerfrei
durch (Profil "Kind 6–9", Stufe 1). Signierte APK
`dist/merkzirkus-1.0.apk`.

**Am Gerät noch nichts getestet, und kein Mensch hat es gespielt.** Offen:
ob die Emoji auf dem Pixel alle dargestellt werden (einige sind neuere
Zeichen, z. B. 🪜 🫃 🛼), ob Stufen und Zeiten für Daniels Kinder und für
ihn passen, ob die Verrückt-Tipps helfen oder stören.

Daniels Vorgabe (2026-11-15): Schwerpunkt auf verrückten Merktechniken,
gern zusätzlich verrückte Aufgaben; für Erwachsene und Kinder, anpassbar
nach Alter und Schwierigkeit. Das frühere Listen-Thema "Gedächtnis-Dojo"
ist hier aufgegangen. Als Nächstes aus seiner Liste: Logik-Trainer mit
derselben Vorgabe; Profile und Stufenlogik lassen sich von hier übernehmen.
