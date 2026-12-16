---
icon: table-cells
description: >-
  Alla design-tokens, typsnitt, märkesval och grundregler på en sida. Länkarna
  leder till fördjupning.
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: false
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Design System Snabbreferens

Alla design-tokens och grundregler samlade. Använd sidan som checklista och beslutsguide – klicka länkarna för fördjupning.

***

## Färg

![Primärpaletten: Smålandsröd, Skogsgrön, Torparbeige, Linnevit och Kolsvart](https://1772278110-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAQUIlpkQmEm8Zp9mMG5A%2Fuploads%2Fgit-blob-1cdc566012eeac53f94ddb34516170a27e2cad9e%2Fcolor-palette-primary.svg?alt=media)

### Primärpaletten

| Namn             | HEX       | RGB               | CMYK             | Roll                      |
| ---------------- | --------- | ----------------- | ---------------- | ------------------------- |
| **Smålandsröd**  | `#A91C1C` | R169 G28 B28      | C0 M83 Y83 K34   | Primär – kraft, kamp      |
| **Skogsgrön**    | `#2F5731` | R47 G87 B49       | C46 M0 Y44 K66   | Stöd – natur, trygghet    |
| **Torparbeige**  | `#E2DBD0` | R226 G219 B208    | C0 M3 Y8 K11     | Bakgrund – värme          |
| **Linnevit**     | `#FFFFFF`  | R255 G255 B255    | C0 M0 Y0 K0      | Luft – enkelhet           |
| **Kolsvart**     | `#333333` | R51 G51 B51       | C0 M0 Y0 K80     | Text – kontrast           |

### Accentpaletten

| Namn             | HEX       | RGB               | CMYK             | Roll                        |
| ---------------- | --------- | ----------------- | ---------------- | --------------------------- |
| **Matchgul**     | `#FECB00` | R254 G203 B0      | C0 M20 Y100 K0   | Accent – siffror, etiketter |
| **Ängsgrön**     | `#99C1A2` | R153 G193 B162    | C21 M0 Y16 K24   | Stöd – ungdomlighet, insikt |
| **Stenmursgrå**  | `#888884` | R136 G136 B132    | C0 M0 Y3 K47     | Neutral – bildtexter        |
| **Kritlinje**    | `#F2F2F2` | R242 G242 B242    | C0 M0 Y0 K5      | Block – planlinjer, raster  |

### Kopplingsfärger (SvFF-kontext)

| Namn             | HEX       |
| ---------------- | --------- |
| **Sverige-blå**  | `#005293` |
| **Sverige-gul**  | Se Matchgul |

### Sparsamhetsregeln 50/25/15/7/3

![Proportionsstapel: 50% neutral, 25% röd, 15% grön, 7% svart, 3% gul](https://1772278110-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAQUIlpkQmEm8Zp9mMG5A%2Fuploads%2FoTw0BEI14c6ishDhrUB8%2Ffargproportioner.svg?alt=media\&token=5b2f8d9a-2e9e-4b02-a021-f44deb4b7292)

**50 % Linnevit/Torparbeige · 25 % Smålandsröd · 15 % Skogsgrön · 7 % Kolsvart · 3 % Matchgul**

{% hint style="danger" %}
**Aldrig:** Rött och grönt 50/50. Röd och gul utan grönt/svart mellanlägg. Pastellvarianter. Transparens över 15 %. Kontrast under 4,5:1 (WCAG AA).
{% endhint %}

[Fullständig färgbeskrivning →](visuell-identitet/farg.md)

***

## Typografi

| Roll                      | Typsnitt               | Användning                                                              |
| ------------------------- | ---------------------- | ----------------------------------------------------------------------- |
| **Display / Hero**        | SvFF Trim              | Rubrikblock. Versaler. Stort, kraftfullt, tajt radavstånd.              |
| **Rubrik i löptext**      | Stag Sans Semibold     | Redaktionella rubriker och underrubriker.                               |
| **Etikett**               | Stag Sans Semibold     | Versaler med spärrning. Kategorier, datum, avsändare.                   |
| **Brödtext**              | Stag Sans Book         | Kort, rak, läsbar.                                                      |
| **Citat och namn**        | Stag Sans Book Italic  | Citat och namnlyftar.                                                   |
| **Kontorsmiljö**          | Calibri Bold/Regular   | När Trim och Stag Sans saknas (Office, mejl).                           |

{% hint style="warning" %}
**Låst system.** SvFF Trim aldrig i faktarutor. Max tre skärningar per dokument. Typsnittsfiler via kansliet – sprids ej.
{% endhint %}

[Fullständig typografibeskrivning →](visuell-identitet/typografi.md)

***

## Märket – snabbval

| Du skapar...                                | Använd                             |
| ------------------------------------------- | ---------------------------------- |
| Digitalt inlägg, webb, app                  | **Lejonet** (lejon-rod.svg)        |
| Tryckt material, broschyr, affisch          | **Emblemet** (emblem-primar.svg)   |
| Brodyr, gravyr, liten yta                   | **Profillejonet**                  |
| Samprofilering med SvFF                     | Emblem + SvFF-logotyp sida vid sida |
| Samprofilering med förening                 | Emblem + föreningsemblem            |

{% hint style="danger" %}
**Aldrig:** Separera lejonet från armborstet i emblemet. Lägga skuggor, glow eller effekter. Skapa nya varianter. Ändra proportioner. Placera i förbjudna bakgrunder.
{% endhint %}

[Fullständig märkesbeskrivning →](visuell-identitet/market.md)

***

## Grafiska element

| Element              | Användning                                                       | Max per yta |
| -------------------- | ---------------------------------------------------------------- | ----------- |
| **Stenmurslinjen**   | Avdelare, sidhuvud, rytmisk markör                               | 1           |
| **Planlinjen**       | Osynligt raster, bakgrund, taktisk illustration                  | 1           |
| **Lejonmönstret**    | Omslag, eventväggar, diplom, sociala mallar – låg opacitet       | 1           |
| **Åkerblocket**      | Kampanjer, jubileum, matchdag – enkel geometri, inga diagonaler  | 1           |
| **Myllatoningen**    | Rörelse och djup – aldrig mer än ¼ av ytan, aldrig centralt      | 1           |

**Max ett bärande element per yta.**

[Fullständig elementbeskrivning →](visuell-identitet/grafiska-element.md)

***

## Komposition

{% columns %}
{% column %}
**Raster**

12 kolumner digitalt. 6 kolumner i tryck. Planlinjen som osynlig struktur.
{% endcolumn %}

{% column %}
**Rubriker**

SvFF Trim – stora, versala, tajta rubrikblock. Generös luft runt, trångt inom.
{% endcolumn %}

{% column %}
**Mobilskärm först**

All digital produktion primärt för mobil. En uppgift per yta.
{% endcolumn %}
{% endcolumns %}

[Fullständig kompositionsbeskrivning →](visuell-identitet/grundtanke-komposition-och-produktion.md)

***

## Bondetestet – tre frågor inför publicering

{% hint style="info" icon="flask-vial" %}
1. **Gör vi mer än nödvändigt?** Ta bort allt som inte har en uppgift.
2. **Är det gjort ordentligt?** Rätt färg, rätt typsnitt, rätt märke, rätt bild.
3. **Förstår en lagledare det?** Skriv för tränaren med ont om tid och mobilen i handen.
{% endhint %}

***

## Checklista inför publicering

{% hint style="success" %}
**Klar när:**

* [ ] Rätt märke enligt beslutstabellen ovan
* [ ] Sparsamhetsregeln 50/25/15/7/3 hållen
* [ ] SvFF Trim aldrig i faktaruta eller ram
* [ ] Frizon respekterad runt emblemet
* [ ] Bild: äkta, dokumentär, samtycke inhämtat
* [ ] Bildformat: 16:9, 1696×954 px (webb) / 300 dpi (tryck)
* [ ] Text: det viktigaste först, aktiva verb, du-tilltal
* [ ] Inga ord från [förbjudna kolumnen](rost/ordbruk.md)
* [ ] Bondetestet klarat
{% endhint %}

[Fullständig rätt & fel-sida →](ratt-and-fel.md)
