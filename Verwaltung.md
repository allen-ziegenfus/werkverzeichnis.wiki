# Verwaltung

Anleitung für alle, die Werke, Werkgruppen und Seiten pflegen. Die Verwaltung liegt unter `/verwaltung/` der jeweiligen Website.

## Anmelden

Unten auf der Website auf **Anmelden** klicken und mit einem Google-Konto anmelden. Hineinkommt nur, wer unter **Personen & Rollen** eingetragen ist. Danach erscheint unten auf jeder Seite der Website eine graue Leiste mit „Werk bearbeiten“ (auf einer Werkseite), dem Weg in die Verwaltung, dem Stand der Veröffentlichung und **Abmelden**.

## Rollen

| Rolle | darf |
|---|---|
| **Bearbeiter:in** | Werke ansehen und bearbeiten (Felder, Bilder, Ausblenden) |
| **Admin** | alles: dazu Werkgruppen, Seiten, Einstellungen, Personen & Rollen und Veröffentlichen |

Die eigene Rolle kann man nicht ändern, damit sich niemand versehentlich aussperrt.

## Grundsätze

- **Nichts geht sofort online.** Gespeichertes steht in der Verwaltung, auf der Website erst nach **Veröffentlichen** (oben rechts).
- **Alles steht im Verlauf** und lässt sich zurücknehmen; das Zurücknehmen ist selbst eine neue Änderung, der Verlauf bleibt vollständig.
- **Entwürfe:** Ungespeichertes hält der Browser fest. Wer die Seite schließt oder neu lädt, sieht beim nächsten Öffnen „Ungespeicherter Entwurf … Wiederherstellen“. Beim Verlassen mit ungespeicherten Änderungen fragt die Verwaltung nach.
- **Gleichzeitig bearbeiten:** Speichert jemand anderes dasselbe Werk, während man es offen hat, erscheint „Gerade von … gespeichert“ mit **Mit meinen Änderungen zusammenführen**. Haben beide dasselbe Feld geändert, wählt man je Feld „Meins nehmen“ oder „Gespeichertes behalten“.

## Werke

Oben die Werkgruppe wählen. Die Werke stehen als Tabelle mit Bild, Inv. Nr., Titel und Jahr; **Suchen** filtert nach Inv. Nr. oder Titel. Ein Klick auf die Zeile öffnet das Werk; das Menü **⋮** je Zeile führt zu Bearbeiten, zur Seite auf der Website und zum Verlauf.

**Neues Werk:** rechts **+ Neues Werk**, Inv. Nr. und Titel eintragen, **Anlegen**. Danach die weiteren Felder eintragen und speichern. Die Inv. Nr. ist zugleich die Adresse des Werks auf der Website (klein geschrieben) und lässt sich später nicht ändern; erlaubt sind Buchstaben, Ziffern, Punkt und einzelne Bindestriche. Findet die Suche ein Werk nicht, bietet die Liste an, es anzulegen.

**Bearbeiten:** Felder ändern, **Speichern** (oder **Verwerfen**). Die Felder: Titel, Art, Jahr, Maße, Material, Technik, Beschreibung, Zustand, Standort, Signatur, Auflage, Anzahl, Foto, Ausstellung, Literatur, Bibliographie. „Art“ ist der frühere Freitext „Werkgruppe“; die Website zeigt ihn nur, wenn er vom Namen der Werkgruppe abweicht. Eigene Felder folgen ([#255](https://github.com/allen-ziegenfus/werkverzeichnis/issues/255)).

**Bilder:** im Abschnitt **Bilder** unter dem Formular **Bilder hochladen…**. Jede Datei wird gleich am Werk gespeichert, ohne „Speichern“. Einzelheiten: [[Bildverarbeitung]].

**Ausblenden:** nimmt ein Werk mit der nächsten Veröffentlichung von der Website, ohne es zu löschen. Es bleibt mit Inv. Nr., Bildern und Verlauf in der Verwaltung und lässt sich wieder **Einblenden**. Gelöscht werden Werke nicht.

**Verlauf:** unter dem Werk, je Änderung wer, wann, welches Feld von was zu was; **zurücknehmen** je Eintrag oder Feld. Felder, die seitdem jemand anderes geändert hat, bleiben dabei, wie sie sind.

## Werkgruppen (Admin)

Titel, Kurztitel (für die Navigation) und Reihenfolge auf der Website. Jede Änderung steht im Verlauf. Das Titelbild einer Werkgruppe lässt sich in der Verwaltung noch nicht wählen.

## Seiten (Admin)

Die Textseiten der Website, etwa Einführung oder Impressum, mit Titel, Platz (Kopfzeile oder Fußzeile), Reihenfolge und Text. Der Text wird in Markdown geschrieben, mit Werkzeugleiste im Editor. Jedes Speichern und Löschen hält die ganze Fassung fest; frühere Fassungen und gelöschte Seiten lassen sich zurückholen.

## Einstellungen (Admin)

Name der Künstler:in, Titel der Website, Titel auf dem Handy (zwei Zeilen) und der Copyright-Vermerk (er wird auch in die Webversionen der Bilder geschrieben).

## Personen & Rollen (Admin)

Wer sich anmelden darf, mit E-Mail-Adresse des Google-Kontos und Rolle.

## Veröffentlichen (Admin)

Oben rechts zeigt die Verwaltung, wie viele Änderungen noch nicht online sind; aufgeklappt, welche, mit der Möglichkeit, einzelne vor dem Veröffentlichen zurückzusetzen. **Veröffentlichen** baut die Website neu und stellt sie online, das dauert einige Minuten. Drückt jemand während eines Laufs noch einmal, wartet die Anfrage und kommt im nächsten Lauf mit.

**Weiterarbeiten während eines Laufs** ist ohne Weiteres möglich. Ein Lauf liest alle Daten zu Beginn auf einmal, als einheitlichen Stand; online geht, was bis dahin gespeichert war. Was danach gespeichert wird, kommt mit der nächsten Veröffentlichung. Darum nach einer Reihe von Änderungen einfach noch einmal **Veröffentlichen** drücken, auch wenn noch ein Lauf läuft: Die Anfrage wartet und startet danach von selbst. Gab es seitdem nichts Neues, ist sie ohne neuen Lauf fertig („keine neuen Änderungen“).

**Wenn ein Lauf scheitert,** bleibt die bisherige Website unverändert online; halb gebaute Seiten gehen nie online. Die Verwaltung zeigt „Fehler“, ein neuer Versuch startet nicht von selbst. Dann einfach noch einmal **Veröffentlichen** drücken: Das ist ein ganz neuer Lauf, der alles bis zu seinem Beginn Gespeicherte mitnimmt. Wartete beim Scheitern schon eine weitere Anfrage, startet ihr Lauf von selbst. Einen gescheiterten Lauf nicht in der Google-Cloud-Konsole wiederholen: Davon weiß die Verwaltung nichts, der Stand bliebe auf „Fehler“, und ein gleichzeitiger Lauf aus der Verwaltung könnte von ihm überholt werden.

Der Reiter **Verlauf** listet alle Veröffentlichungen: wer, wann, mit welchem Ergebnis und was online gegangen ist. Eine Veröffentlichung lässt sich dort zurücknehmen; das setzt ihre Änderungen als neue Änderungen zurück, online mit der nächsten Veröffentlichung.
