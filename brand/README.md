# Not Another Business System

<img src="png/app.png" width="100" alt="Not Another Business System">

**Schrägschnitt · Variante C** — Das N ist im Sechskant ausgespart. Der Hintergrund bleibt im Buchstaben sichtbar. Verwende die türkisfarbene Fassung auf einer ruhigen Fläche und halte die Proportionen unverändert.

| Einsatz | SVG | PNG |
| --- | --- | --- |
| Einzeilig auf hellem Grund | [SVG](svg/horizontal-light.svg) | [3033 × 300](png/horizontal-light.png) |
| Einzeilig auf dunklem Grund | [SVG](svg/horizontal-dark.svg) | [3033 × 300](png/horizontal-dark.png) |
| Zeichen auf hellem Grund | [SVG](svg/mark-light.svg) | [1024 px](png/mark-light.png) |
| Zeichen auf dunklem Grund | [SVG](svg/mark-dark.svg) | [1024 px](png/mark-dark.png) |
| Mit Schriftzug auf hellem Grund | [SVG](svg/lockup-light.svg) | [1464 × 300](png/lockup-light.png) |
| Mit Schriftzug auf dunklem Grund | [SVG](svg/lockup-dark.svg) | [1464 × 300](png/lockup-dark.png) |
| Einfarbig | [Schwarz](svg/mark-black.svg) · [Weiß](svg/mark-white.svg) | [Schwarz](png/mark-black.png) · [Weiß](png/mark-white.png) |
| App mit abgerundeten Ecken | [SVG](svg/app.svg) | [1024 px](png/app.png) |
| GitHub-Avatar mit vollflächigem Hintergrund | [SVG](svg/avatar.svg) | [1024 px](png/avatar.png) |

Die Endungen `light` und `dark` bezeichnen den Hintergrund. Die SVGs enthalten die Schrift als Pfade. Kein Font-Download nötig.

- Hell · Tiefblau `#182230` und Petrol `#11777E`
- Dunkel · Eisweiß `#F4F7F8` und Türkis `#62B5BA`

## Website und App

Die Dateien aus `web/` ins öffentliche Stammverzeichnis kopieren. Für den HTML-Kopf genügen diese Angaben.

```html
<link rel="icon" href="/favicon.ico" sizes="16x16 32x32 48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png" sizes="180x180">
```

[ICO](web/favicon.ico) · [SVG](web/favicon.svg) · PNG [16](web/favicon-16.png) / [32](web/favicon-32.png) / [48](web/favicon-48.png) · [Apple Touch](web/apple-touch-icon.png) · [192](web/icon-192.png) / [512](web/icon-512.png) für das Web-App-Manifest.

Für Releases die Dateien aus einem festen Commit übernehmen. Bei Änderungen zuerst die SVGs aktualisieren, anschließend die PNGs in den angegebenen Größen exportieren. Das Favicon nutzt die App-Kachel, die Touch- und Manifest-Symbole den Avatar.

## English

Use the light or dark version for the corresponding background. The N is transparent. Use the square avatar for GitHub, the rounded tile for the app and copy the web files into the public root. SVGs include outlined lettering. Pin the source revision when updating downstream applications.
