# Psychoaktive Massage

Statische Astro-Website für Sabine Wolter-Fricke.

## Inhalte pflegen

Die Startseite bezieht Texte, Angebote, häufige Fragen und Kontaktdaten aus
`src/data/homepage.json`. Die Datei ist in Pages CMS als **Startseite** mit
beschrifteten Eingabefeldern angelegt (`.pages.yml`). Nach dem Verbinden des
GitHub-Repositories und dem Einladen von Sabine kann sie diese Felder im
Browser bearbeiten. Eine Anleitung für sie liegt in
[`INHALTE-BEARBEITEN.md`](INHALTE-BEARBEITEN.md).

## Veröffentlichung

GitHub Actions baut und veröffentlicht Änderungen am Branch `master` über
GitHub Pages. Die Projektseiten-Adresse lautet:

<https://jofricke.github.io/psychoaktive-massage/>

In den Repository-Einstellungen unter **Settings → Pages** muss als Quelle
**GitHub Actions** ausgewählt sein.

## Lokal entwickeln

```sh
npm install
npm run dev
```

Für einen Produktionsbuild:

```sh
npm run build
```
