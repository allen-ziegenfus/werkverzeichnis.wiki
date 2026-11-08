# Bildverarbeitung

Wie Bilder, PDFs und Videos vom Hochladen auf die Website kommen. Code: [`gcf/upload.js`](https://github.com/allen-ziegenfus/werkverzeichnis/blob/main/gcf/upload.js), [`gcf/process.js`](https://github.com/allen-ziegenfus/werkverzeichnis/blob/main/gcf/process.js), [`src/werkverzeichnis/build_data.ts`](https://github.com/allen-ziegenfus/werkverzeichnis/blob/main/src/werkverzeichnis/build_data.ts).

## Hochladen

In der Verwaltung: Werk öffnen, im Abschnitt **Bilder** auf „Bilder hochladen…“ klicken, eine oder mehrere Dateien wählen. Jede Datei hängt sofort am Werk, mit Eintrag im Verlauf; „Speichern“ ist dafür nicht nötig. Auf der Website erscheint sie nach dem nächsten **Veröffentlichen**.

- **Formate:** JPEG, PNG, WebP, GIF, TIFF, PDF. Videos (mp4, webm) zeigt die Website schon; Hochladen in der Verwaltung folgt ([#265](https://github.com/allen-ziegenfus/werkverzeichnis/issues/265)).
- **Größe:** bis 50 MB je Datei.
- **Ablauf:** Die Verwaltung fragt eine Upload-Adresse an; eine Funktion prüft Typ und Größe und gibt eine signierte Adresse zurück, die 15 Minuten gilt und genau eine neue Datei dieser Größe anlegen darf. Der Browser lädt die Datei direkt dorthin. Vorhandene Dateien kann ein Upload weder überschreiben noch löschen.

## Das Original

Das Original bleibt **unverändert** in Google Cloud Storage (Region Frankfurt, `europe-west3`), in voller Auflösung und im hochgeladenen Format, unter `artists/<künstler:in>/works/<werk>/<datei>`. Es wird nie überschrieben; alles andere wird daraus erzeugt und lässt sich jederzeit neu erzeugen.

## Die Webversionen

Sobald ein Original im Bucket liegt, erzeugt die Funktion `bilder` daraus die Versionen für die Website und legt sie in Cloudflare R2 ab. Die Website liefert sie unter `/bilder/<künstler:in>/…` aus, schon vor dem Veröffentlichen (die Vorschau in der Verwaltung nutzt das).

| | |
|---|---|
| **Formate** | AVIF (Qualität 50) und WebP (Qualität 80). Der Browser nimmt AVIF, wenn er es kann, sonst WebP. |
| **Breiten** | 400, 800, 1200 und 2000 px. Kleinere Originale werden nicht hochgerechnet; sie bekommen nur die Breiten, die sie erreichen, und ihre eigene. Die Seite lädt je nach Bildschirm die passende. |
| **Farbraum** | sRGB |
| **Ausrichtung** | Die Drehung aus der Kamera (EXIF) wird angewendet; Breite und Höhe sind wie angezeigt. |
| **Metadaten** | Kamera, GPS und Bearbeitungsverlauf fallen weg. Hinein kommt nur der Copyright-Vermerk aus den Einstellungen. |
| **Animiert** | Animierte GIF/WebP bleiben animiert, nur als WebP. |
| **TIFF** | wird genauso umgewandelt (Browser zeigen TIFF nicht an). |
| **PDF** | Die erste Seite wird mit 2000 px an der langen Seite auf weißem Grund gerendert und dann wie ein Bild behandelt; die Seitenzahl wird vermerkt. |
| **Video** | mp4/webm werden unverändert übernommen. In Listen steht noch ein Platzhalter statt eines Standbilds. |
| **Platzhalter** | Eine winzige unscharfe Vorschau (16 px), die die Seite zeigt, bis das Bild geladen ist. |

Die Webversionen heißen nach dem **Fingerabdruck (MD5) des Originals**, etwa `<md5>-800.webp`. Dieselbe Datei wird darum nur einmal verarbeitet, auch wenn sie an zwei Werken hängt, und eine einmal ausgelieferte Version ändert sich nie (Browser dürfen sie dauerhaft zwischenspeichern). Was erzeugt wurde, steht in Firestore unter `artists/<künstler:in>/medien/<md5>`; welcher Pfad zu welchem Fingerabdruck gehört, unter `pfade/`.

Eine Datei, die sich nicht lesen lässt, wird als „nicht lesbar“ vermerkt; die Vorschau in der Verwaltung zeigt das an. Die Funktion versucht es dann nicht erneut. Fehler beim Ablegen in R2 dagegen wiederholt sie.

## Auf der Website

Beim Veröffentlichen liest der Build die Werke und ihre Bildpfade, findet über den Fingerabdruck die Webversionen und schreibt `srcset` für AVIF und WebP in die Seiten. Das erste Bild eines Werks ist sein Vorschaubild in Listen und in der Suche.

## Neu erzeugen

Ändert sich, was die Funktion erzeugt (andere Breiten, Formate, Qualität), lassen sich die Webversionen aller Originale mit `gcf/backfill.js` neu erzeugen (nur durch die Eigentümer:in; Anleitung im Kopf der Datei). Einmalige Nachträge an den Daten laufen als Datenmigration im Deploy (`gcf/migrationen/`).
