# Sitzplan-Planer

Eine einzelne Webseite (`index.html`) zum Erstellen von Klassen-Sitzplänen. Sie braucht keinen Server und keine Installation: Datei im Browser öffnen, fertig.

Created by Patrick Grabner

## Funktionen

- **Raum bauen:** Anzahl der Reihen und maximale Breite (Sitze pro Reihe) festlegen. Jede Reihe besteht aus Einzel-, Doppel- und Dreiertischen, die sich verschieben, löschen und mit oder ohne Lücke (Gang) aufstellen lassen.
- **Schüler erfassen:** Name und Geschlecht, auch mehrere Schüler auf einmal einfügen.
- **Regeln pro Schüler:**
  - soll eher vorne oder eher hinten sitzen
  - soll nicht neben Jungen bzw. nicht neben Mädchen sitzen
  - soll nicht neben bestimmten Schülern sitzen
  - sitzt gern neben bestimmten Schülern (Wunsch, kein Muss)
- **Prüfung:** Regelverstöße werden live rot markiert und aufgelistet, offene Wünsche separat angezeigt.
- **Zufällig verteilen:** Erzeugt eine neue Sitzordnung, die alle Regeln berücksichtigt und Wünsche möglichst erfüllt. Einzelne Plätze lassen sich mit 🔒 fixieren und bleiben beim Neuverteilen erhalten.
- **Von Hand anpassen:** Zwei Plätze nacheinander anklicken (oder per Drag & Drop) tauscht sie. Schüler aus der Liste „Nicht platziert“ anklicken und dann den Platz anklicken.
- **Historie:** Mit „Plan anwenden“ wird gespeichert, wer neben wem gesessen ist. Beim Neuverteilen werden solche Paare möglichst vermieden. Sitzen sie trotzdem wieder nebeneinander, erscheint eine Warnung („saß schon in 2 früheren Plänen neben …“).
- **Drucken:** Der Plan wird im Querformat (A4) gedruckt. Zusätzlich lässt sich eine eigenständige Druckversion als HTML-Datei speichern.
- **Export / Import (JSON):** Raum, Schüler, Regeln, Wünsche, aktuelle Sitzordnung, fixierte Plätze und Historie lassen sich als JSON speichern und wieder laden.

## Benutzung

1. [Sitzplanplaner](https://softwaregrab.github.io/sitzplanplaner/) im Browser öffnen.
2. Tab **Raum**: Reihen, Breite und Tische einstellen.
3. Tab **Schüler**: Schüler anlegen und Regeln bzw. Wünsche eintragen.
4. Tab **Sitzplan**: „Zufällig neu verteilen“, bei Bedarf von Hand anpassen, dann drucken.
5. Wenn der Plan verwendet wird: **„Plan anwenden“**, damit die Nachbarschaften in der Historie landen.

## Hinweise

- „Vorne“ bedeutet die ersten N Reihen (Standard 2, im Tab Raum einstellbar), „hinten“ die letzten N Reihen.
- Als Nachbarn gelten Sitze nebeneinander in derselben Reihe am selben Tisch oder an Tischen ohne Lücke dazwischen. Sitze vor oder hinter einem Platz zählen nicht.
- Reihe 1 ist vorne an der Tafel.
- Die Daten werden automatisch im Browser (localStorage) zwischengespeichert. Für Sicherung oder Wechsel des Geräts den JSON-Export im Tab **Daten** verwenden.
- Wird das Ergebnis nicht perfekt, weil die Regeln zu streng sind, nimmt die Seite die beste gefundene Lösung und zeigt die verbleibenden Verstöße an.

## Datenschutz

Alle Daten bleiben im Browser. Es wird nichts an einen Server gesendet.

## Lizenz

Siehe [LICENSE](LICENSE).
