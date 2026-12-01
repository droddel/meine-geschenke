# Geschenkfinder

Statische Website zum Filtern von Geschenkideen mit Amazon-Affiliate-Links.

## Dateien
- `index.html`: die Seite (Design, Filter, Passt-Score)
- `produkte.csv`: deine Produkte (in Excel oder Google Tabellen pflegen)
- `impressum.html`, `datenschutz.html`: Vorlagen, vor dem Start ausfüllen

## Spalten in produkte.csv
`id; titel; link; bild; emoji; preis_ca; fuer_wen; anlass; alter; interessen; tipp; beschreibung`

- `link`: dein Affiliate-Link (SiteStripe, „Link erstellen“)
- `bild`: Bild-Link aus SiteStripe. Leer lassen, dann wird das Emoji gezeigt.
- `preis_ca`: ungefährer Preis in Euro, nur für den Budget-Filter. Er wird nicht angezeigt.
- Mehrere Werte in einer Zelle trennst du mit `|`, z. B. `Geburtstag|Weihnachten`.
- Erlaubte Werte stehen in `index.html` ganz oben unter `CFG`. Schreibweise muss übereinstimmen.
- `tipp`: `ja` für einen Top-Tipp.
- Leere Kategorie-Zellen zählen als „passt neutral“.

## Veröffentlichen mit GitHub Pages
Settings, Pages, „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
