---
version: alpha
name: Kanat Bekt
description: Personal brand for bekt.net, slides, landing pages and generated assets. Plain, readable, writer-first.
colors:
  primary: "#184466"
  on-primary: "#FFFFFF"
  accent: "#F0DE41"
  link: "#276DA4"
  text: "#444444"
  text-muted: "#5E5E5E"
  surface: "#FFFFFF"
  surface-subtle: "#F9F9F9"
  border: "#CCCCCC"
  logo: "#262C43"
typography:
  headline-lg:
    fontFamily: Merriweather
    fontSize: 1.8rem
    fontWeight: 400
    lineHeight: 1.3
  headline-md:
    fontFamily: Merriweather
    fontSize: 1.4rem
    fontWeight: 400
    lineHeight: 1.3
  body-md:
    fontFamily: Merriweather
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.7
  label-md:
    fontFamily: Helvetica
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.5
  code:
    fontFamily: Source Code Pro
    fontSize: 0.9rem
    fontWeight: 500
    lineHeight: 1.4
components:
  page:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.body-md}"
  panel:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
  panel-highlight:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.accent}"
  link:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.link}"
  meta:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-muted}"
  quote:
    backgroundColor: "{colors.surface-subtle}"
    textColor: "{colors.text}"
---

## Overview

A personal notebook: startups, programming, business, shower thoughts. Plain and
text first. Write in first person, short and direct, with no hype. When in doubt,
remove something.

## Colors

- **primary** `#184466`: large solid areas (sidebar, title slide, share image).
- **accent** `#F0DE41`: a spark, only on `primary`.
- **link** `#276DA4`: links on light surfaces.
- **logo** `#262C43`: the "KB" monogram only.
- Neutrals do the rest. Charts use `primary`, `link`, then grays.

## Typography

Merriweather (or Georgia) for headings and body, headings in regular weight. Bold (700)
is for emphasis in body text.
Helvetica (or Arial) for labels and navigation. Source Code Pro for code. On 16:9
slides: 40pt titles, 20pt body, 14pt minimum.

## Components

- **Name lockup:** "KANAT BEKT", uppercase white Helvetica bold on `primary`.
- **Monogram:** `static/assets/img/favicon.png`.
- **Portraits:** black and white.

## Assets

**Merriweather** (OFL)

- Install for slides and design tools: [Google Fonts](https://fonts.google.com/specimen/Merriweather)
- Web, Latin woff2: [regular and bold](https://bekt.net/assets/fonts/merriweather-normal-400.woff2)
  (one variable file, weights 300–900; use 400 and 700),
  [italic](https://bekt.net/assets/fonts/merriweather-italic-400.woff2)

**Monogram:** [KB, 192px PNG](https://bekt.net/assets/img/favicon.png)

**Social icons** (SVG, single color): [Email](https://bekt.net/assets/icons/mail.svg), [X](https://bekt.net/assets/icons/x.svg), [GitHub](https://bekt.net/assets/icons/github.svg), [LinkedIn](https://bekt.net/assets/icons/linkedin.svg)

**Headshots** (add new ones here)

- [Avatar, black and white, 140px](https://bekt.net/assets/img/avatar.jpg)
