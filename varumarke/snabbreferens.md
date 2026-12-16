---
icon: table-cells
description: >-
  Designsystemet på en sida: färger, teman, typroller, mått, märke, element och
  komponenter. Länkarna leder till fördjupning.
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

**Alla värden och grundregler på en sida. Bygg med rollerna, inte med hexkoderna.** Använd sidan som checklista.

***

## Färg

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-cover data-type="image">Cover image</th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Linnevit</strong></td><td>60 %</td><td><a href=".gitbook/assets/farg-linnevit.svg">farg-linnevit.svg</a></td><td><a href="visuell-identitet/farg.md">farg.md</a></td></tr><tr><td><strong>Torparbeige</strong></td><td>15 %</td><td><a href=".gitbook/assets/farg-torparbeige.svg">farg-torparbeige.svg</a></td><td><a href="visuell-identitet/farg.md">farg.md</a></td></tr><tr><td><strong>Smålandsröd</strong></td><td>15 %</td><td><a href=".gitbook/assets/farg-smalandsrod.svg">farg-smalandsrod.svg</a></td><td><a href="visuell-identitet/farg.md">farg.md</a></td></tr><tr><td><strong>Kolsvart</strong></td><td>7 %</td><td><a href=".gitbook/assets/farg-kolsvart.svg">farg-kolsvart.svg</a></td><td><a href="visuell-identitet/farg.md">farg.md</a></td></tr><tr><td><strong>Skogsgrön</strong></td><td>Sparsamt</td><td><a href=".gitbook/assets/farg-skogsgron.svg">farg-skogsgron.svg</a></td><td><a href="visuell-identitet/farg.md">farg.md</a></td></tr><tr><td><strong>Matchgul</strong></td><td>Högst 3 %</td><td><a href=".gitbook/assets/farg-matchgul.svg">farg-matchgul.svg</a></td><td><a href="visuell-identitet/farg.md">farg.md</a></td></tr></tbody></table>

| Namn                 | HEX       | RGB          | CMYK              | Pantone        | Andel / uppgift                     |
| -------------------- | --------- | ------------ | ----------------- | -------------- | ----------------------------------- |
| **Linnevit**         | `#FFFFFF` | 255 255 255  | C0 M0 Y0 K0       | —              | 60 % · botten                       |
| **Torparbeige**      | `#E2DBD0` | 226 219 208  | C0 M3 Y8 K11      | —              | 15 % · varm yta                     |
| **Smålandsröd**      | `#A91C1C` | 169 28 28    | C22 M100 Y100 K16 | 187 C/U        | 15 % · handling, ett ord            |
| **Kolsvart**         | `#333333` | 51 51 51     | C0 M0 Y0 K85      | Black 7        | 7 % · text                          |
| **Skogsgrön**        | `#2F5731` | 47 87 49     | C79 M42 Y82 K42   | 5535           | Sparsamt · berättelse               |
| **Matchgul**         | `#FECB00` | 254 203 0    | C0 M14 Y100 K0    | 116 C (U att bekräfta) | Högst 3 % · glimten         |
| Gnejsgrå             | `#E9ECEE` | 233 236 238  | C6 M3 Y3 K0       | Cool Gray 1    | Linjer, stenar                      |
| Stenmursgrå          | `#888884` | 136 136 132  | C0 M0 Y5 K55      | Cool Gray 8    | Linjer, stenar, inte text           |
| Stenmursgrå djup     | `#666662` | 102 102 98   | —                 | —              | Dämpad text                         |
| Kritlinje            | `#F2F2F2` | 242 242 242  | C0 M0 Y0 K5       | —              | Hårlinjer                           |
| Mossa                | `#D5E0D6` | 213 224 214  | —                 | —              | Bara illustration                   |
| Varningsröd          | `#8C1428` | 140 20 40    | C25 M100 Y65 K25  | 202            | Bara fel i gränssnitt               |
| Smålandsröd djup     | `#7A1414` | 122 20 20    | —                 | —              | Hovring                             |
| Skogsgrön djup       | `#1F3A22` | 31 58 34     | —                 | —              | Bakgrund Kvällsmatch                |
| Sverige-blå          | `#005293` | 0 82 147     | C100 M54 Y4 K19   | 301            | Bara förbundsgemensamt              |

{% hint style="danger" %}
**Aldrig:** Matchgul som bakgrund på block eller under brödtext. Rött bakom löptext. Rött och grönt 50/50. Toningar och pastell, utom toner i diagram. Kontrast under 4,5:1 för text. HEX konverterat till CMYK i layoutprogrammet.
{% endhint %}

**Diagram:** seriefärger i fast ordning Smålandsröd, Skogsgrön, Kolsvart, Stenmursgrå, Torparbeige. Toner 75, 50 och 25 %. Matchgul markerar ett enda värde. [Diagram och tabeller →](visuell-identitet/farg.md#diagram-och-tabeller)

### Teman

| Roll                       | Dagsljus (standard) | Kvällsmatch (mörkt) |
| -------------------------- | ------------------- | ------------------- |
| `color-bg-default`         | `#FFFFFF`           | `#1F3A22`           |
| `color-bg-raised`          | `#E9ECEE`           | `#2F5731`           |
| `color-bg-muted`           | `#E2DBD0`           | `#2F5731`           |
| `color-bg-inverse`         | `#333333`           | `#FFFFFF`           |
| `color-text-default`       | `#333333`           | `#FFFFFF`           |
| `color-text-muted`         | `#666662`           | `#E9ECEE`           |
| `color-text-link`          | `#A91C1C`           | `#FECB00`           |
| `color-action-primary-bg`  | `#A91C1C`           | `#FECB00`           |
| `color-action-primary-hover` | `#7A1414`         | `#FFFFFF`           |
| `color-action-primary-text`| `#FFFFFF`           | `#333333`           |
| `color-accent-primary`     | `#A91C1C`           | `#FECB00`           |
| `color-border-default`     | `#F2F2F2`           | `#2F5731`           |
| `color-border-strong`      | `#888884`           | `#E9ECEE`           |
| `color-focus-ring`         | `#A91C1C`           | `#FECB00`           |
| `color-feedback-error`     | `#8C1428`           | `#FECB00`           |

[Fullständig färgbeskrivning →](visuell-identitet/farg.md)

***

## Typografi

| Roll          | Typsnitt            | Storlek       |
| ------------- | ------------------- | ------------- |
| Omslag        | SvFF Trim           | 5,5 rem       |
| Rubrik 1      | SvFF Trim           | 3,75 rem      |
| Rubrik 2      | SvFF Trim           | 2,5 rem       |
| Underrubrik   | Stag Sans Semibold  | 1,25 rem      |
| Rubrik 4      | Stag Sans Semibold  | 1,0625 rem    |
| Ingress       | Stag Sans Regular   | 1,19 rem      |
| Brödtext      | Stag Sans Regular   | 1 rem · radavstånd 1,55 · 11 pt i tryck |
| Liten text    | Stag Sans Regular   | 0,875 rem     |
| Bildtext      | Stag Sans Regular   | 0,8125 rem    |
| Etikett       | Stag Sans Semibold  | 0,8125 rem    |
| Knapp         | Stag Sans Semibold  | 1 rem         |
| Siffra        | SvFF Trim           | 3,5 rem       |
| Citat         | Stag Sans Kursiv    | 1,25 rem      |

{% hint style="warning" %}
**Låst system.** SvFF Trim alltid versalt, få ord, ett ord i färg. Stag Sans aldrig spärrade versaler. Kursiv bara i citat. Ingen tredje familj, ingen ersättning.
{% endhint %}

[Fullständig typografibeskrivning →](visuell-identitet/typografi.md)

***

## Mått

| Token        | Värden                                         |
| ------------ | ---------------------------------------------- |
| Raster       | 6 kolumner · behållare 1180 px · mellanrum 24 px · marginal 24/64 px |
| Avstånd      | 4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96 px    |
| Hörnradie    | 0 · 2 · 4 (knapp) · 6 (kort) · 8 · 12 · rund. Foto 0. |
| Rörelse      | 80 · 140 · 220 · 320 ms                        |
| Fokusring    | 2 px, 2 px avstånd                             |
| Träffyta     | Minst 44 × 44 px                               |
| Tryck A4     | 24/22/25 mm marginal · 6 kolumner · 5 mm mellanrum · 3 mm utfall · 300 dpi |

***

## Märket

| Du skapar...                                              | Använd                                                 |
| --------------------------------------------------------- | ------------------------------------------------------ |
| Omslag, dokument, presentation, bild i sociala medier     | **Emblemet** (`emblem-primar.svg`), nere till höger eller uppe till vänster |
| Röd omslagsyta, resultatbild                              | Emblemet + **lejonet** stort och svagt (10 %)          |
| Favicon, app-ikon, liten profilbild                       | **Lejonet** ensamt (`lejon-rod.svg`)                   |
| Gravyr, brodyr, prägling                                  | Emblemet eller **lejonet enfärgat**                    |
| Material för en verksamhet                                | **Verksamhetsmärket**: emblemet, hårlinje, namnet i Stag Sans Semibold |
| Vepa, sista bild, sidfot med tagline                      | **Emblemet med taglinen** låst                         |

Storlek på omslag, affisch och social bild: 12 % av längsta sidan. Minsta storlek: emblemet 48 px / 18 mm, lejonet 32 px. Friyta: lejonets bredd. Centrerat bara utan text: tält, flagga, podium. Emblemet negativt används inte (filen är trasig).

[Fullständig märkesbeskrivning →](visuell-identitet/market.md)

***

## Grafiska element

| Element              | Regel                                                                  |
| -------------------- | ---------------------------------------------------------------------- |
| **Stenmuren**        | Avslutet. Stenhöjd 4 / 12 / 48 px, fog 4 px, radie 2 px, en gul sten. |
| **Glimten**          | En per yta: ett rött ord, en gul sten eller en mening med ett leende. |
| **Kilytan**          | Röd platta 52 %, snitt 22 % in, kräver riktigt foto, rakt band under 640 px. |
| **Lejonet som grafik** | 10 % opacitet, cirka 62 % bredd, en gång per material.               |
| **Landmärket**       | Granskog och kyrkspira, ett per yta, bara illustration.                |
| **Planlinjer, nät**  | Inuti ett element, aldrig som mönster.                                 |

Används inte: planlinjen som huvudelement, lejonmönster, åkerblock, myllatoning.

[Fullständig elementbeskrivning →](visuell-identitet/grafiska-element.md)

***

## Komponenter

| Komponent      | Regel                                                                                   |
| -------------- | --------------------------------------------------------------------------------------- |
| **Knapp**      | Primär (en per vy), sekundär, tyst, på mörk yta. Verb och sak, högst tre ord. Radie 4 px. |
| **Kort**       | Radie 6 px, knappt synlig skugga. Foto utan radie.                                      |
| **Citat**      | Rött citattecken, kursiv, högst 40 ord, namn och ort under.                             |
| **Siffra**     | SvFF Trim, högst tre per yta, förklaring och årtal under.                               |
| **Etikett**    | Torparbeige som standard, Matchgul som glimt.                                            |
| **Sektion**    | Ljus, dämpad (Torparbeige), accent (röd med lejonet), skog (Skogsgrön), mörk.            |
| **Tabell**     | Hårlinjer i Kritlinje, datum 2026-10-05.                                                |
| **Matchkort**  | "Lör 5 okt · 18.30", lagen, resultat "2–1".                                             |
| **Tidslinje**  | Stenar som markörer, datum i SvFF Trim.                                                 |
| **Ikon**       | 17 fyllda ikoner i Kolsvart, Linnevit eller Smålandsröd.                                |

***

## Röst på en rad per regel

| Regel          | Kort                                                                   |
| -------------- | ---------------------------------------------------------------------- |
| Grundton       | Som en bra ledare vid sidlinjen: kort, varmt och rakt.                 |
| Kärnord        | Jordnära · Trygg och tydlig · Charmig och folklig · Framåtriktad · Samarbetsinriktad |
| Tilltal        | Du till läsaren, vi om distriktet.                                     |
| Besked         | Skälet först, beskedet sedan, alternativet sist.                       |
| Meningar       | 12–18 ord, aldrig över 30. Rubrik högst sex ord.                       |
| Aldrig         | Superlativer, utropstecken, emoji, hashtags, SmFF.                     |
| Format         | 18.30 · 5 oktober 2026 · 25 % · 1 250 kronor · F13 · 2–1               |
| Idé · vision · tagline | Byggd för att hålla · För alla, överallt · Hela Småland, hela livet |

[Så låter vi →](rost/sa-later-vi.md) · [Ordbruk →](rost/ordbruk.md)

***

## Checklista inför publicering

{% hint style="success" %}
**Klar när:**

* [ ] Avstampet gjort: riktigt foto, eller rak färgyta
* [ ] Emblemet som avsändare, rätt hörn, 12 % på omslag, friyta hållen
* [ ] En glimt, inte två
* [ ] Färgandelarna hållna, Matchgul inte som bakgrund
* [ ] SvFF Trim bara i rubrik och siffror, Stag Sans för resten
* [ ] Bild: riktiga människor, samtycke inhämtat, ingen text på fotot
* [ ] Text: det viktigaste först, du och vi, inga ord från [skriv aldrig-kolumnen](rost/ordbruk.md)
* [ ] Tid, datum och siffror i rätt format
* [ ] Bondetestet klarat
{% endhint %}

[Fullständig rätt & fel-sida →](ratt-and-fel.md)
