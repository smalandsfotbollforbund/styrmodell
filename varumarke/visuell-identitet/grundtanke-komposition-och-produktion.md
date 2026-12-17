---
description: >-
  Varför identiteten ser ut som den gör, och hur en yta byggs: rastret,
  avstampet, mått, tillgänglighet och produktion.
---

# Grundtanke, komposition och produktion

**Byggd för att hålla. Den visuella identiteten byggs som smålänningen bygger en stenmur: av det som finns på platsen, för hand, utan dekoration. Och den står i hundra år.**

Varje visuellt val härleds ur Småland först, fotbollen sedan. Färgerna kommer ur landskapet: rött ur stugorna och hjärtat, grönt ur skogen, beige ur torpet, vitt ur linnet, gult ur säden och det heraldiska fältet. Elementen kommer ur smålänningens hantverk: stenmuren, kritlinjen på gräset, lejonet ur landskapsvapnet.

Sparsamheten är inte en ton utan en designprincip: färre varianter, färre färger per yta, inget som inte har en uppgift. Karaktären uppstår genom komposition och rytm, aldrig genom effekter eller nya typsnitt. **En glimt per yta, aldrig två.**

<figure><img src="../.gitbook/assets/stenmurslinje.svg" alt="Avdelare: en rad stenar ur stenmuren"><figcaption></figcaption></figure>

{% hint style="info" icon="flask-vial" %}
**Bondetestet före varje produktion**

1. Gör vi mer än nödvändigt?
2. Är det vi gör gjort ordentligt?
3. Skulle vilken lagledare som helst i Småland förstå det?
{% endhint %}

## Avstampet: finns det ett riktigt foto?

Varje yta börjar med samma fråga. Svaret avgör kompositionen.

<figure><img src="../.gitbook/assets/ds-avstamp.svg" alt="Avstampet: med riktigt foto blir det foto och rubrik eller kilytan, utan foto blir det en rak färgyta"><figcaption><p>Finns det ett riktigt foto? Ja: fotot först, rubriken under eller på en röd platta. Kilytan: plattan 52 % bred, snittet 22 % in, fast vinkel; under 640 px blir snittet ett rakt band. Eller Hero: fotot helt, rubriken i kortet under. Nej: rak färgyta med rubrik i SvFF Trim (exempel: Hela Småland, hela livet), Smålandsröd med lejonet stort och svagt (10 %) eller Kolsvart. Inget tredje alternativ. Saknas rätt foto är svaret ingen bild.</p></figcaption></figure>

| Svar    | Gör så här                                                                                                                                                                 |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ja**  | Fotot först och rubriken under (Hero), eller rubriken på en röd [kilyta](grafiska-element.md#kilytan) bredvid fotot. Ingen text på själva fotot.                           |
| **Nej** | Rak färgyta: Smålandsröd med lejonet stort och svagt, eller Kolsvart. Inget tredje alternativ. Hellre ingen bild än fel bild.                                              |

## Rastret

<figure><img src="../.gitbook/assets/ds-raster.svg" alt="Rastret: sex kolumner med indelningarna hel, två tredjedelar, halva och tredjedel"><figcaption><p>Indelningar: hel, två tredjedelar + tredjedel, halva + halva, tredjedelar. 6 kolumner digitalt och i tryck, container 1 180 px, spalthål 24 px, marginal 24 px på mobil och 64 px på skärm.</p></figcaption></figure>

<table data-view="cards"><thead><tr><th></th><th></th></tr></thead><tbody><tr><td><h4><strong>Sex kolumner</strong></h4></td><td>Samma raster på skärm och i tryck. Indelningar: hel, två tredjedelar, halva, tredjedel.</td></tr><tr><td><h4><strong>Rubriker</strong></h4></td><td>Stora och versala i <a href="typografi.md">SvFF Trim</a>. Generös luft runt, trångt inom.</td></tr><tr><td><h4><strong>Mobilen först</strong></h4></td><td>All digital produktion ska fungera i mobil först. Under 640 px blir kilytan ett rakt band.</td></tr><tr><td><h4><strong>En uppgift per yta</strong></h4></td><td>Om det känns trångt, ta bort något.</td></tr><tr><td><h4><strong>Emblemet är avsändaren</strong></h4></td><td>På varje omslag, bild och dokument, <a href="market.md">nere till höger eller uppe till vänster</a>. Aldrig mitt i, aldrig i mobilens gränssnittszoner.</td></tr></tbody></table>

## Mått

| Vad              | Skärm                                                    | Tryck (A4)                                          |
| ---------------- | -------------------------------------------------------- | --------------------------------------------------- |
| Kolumner         | 6                                                        | 6                                                   |
| Bredd            | Behållare högst 1180 px                                  | 210 mm                                              |
| Mellanrum        | 24 px                                                    | 5 mm                                                |
| Marginal         | 24 px mobil, 64 px dator                                 | 24 mm topp, 22 mm botten, 25 mm sidor               |
| Avståndsskala    | 4, 8, 12, 16, 24, 32, 48, 64, 96 px                      | —                                                   |
| Hörnradie        | 2–6 px (knapp 4, kort 6). Foto alltid 0.                 | Inga rundade hörn på foto                           |
| Skuggor          | Knappt synliga, bara på kort som ligger ovanpå.          | Inga                                                |
| Rörelse          | 80, 140, 220, 320 ms. Respektera reducerad rörelse.      | —                                                   |

## Tillgänglighet

* **Kontrast.** Minst 4,5:1 för text, 3:1 för ramar och ikoner. Varje färgkombination i [Färg](farg.md) är kontrollerad.
* **Träffyta.** Minst 44 × 44 px för allt man trycker på.
* **Fokusring.** 2 px med 2 px avstånd, alltid synlig vid tangentbord.
* **Färg bär aldrig ensam.** Fel visas med text och ikon, inte bara med rött.
* **Granska** i 375, 768, 1024 och 1440 px bredd, i både Dagsljus och Kvällsmatch.

## Produktion

| Leverans                     | Krav                                                                         |
| ---------------------------- | ---------------------------------------------------------------------------- |
| Tryck                        | CMYK, 3 mm utfall, 300 dpi. Bilder minst 3000 px på längsta sidan.           |
| Webb, stor bild              | Minst 1600 px bred.                                                          |
| Färgkonvertering             | Använd CMYK- och Pantone-värdena i [Färg](farg.md). Konvertera aldrig HEX till CMYK i layoutprogrammet. |
| Typsnitt                     | SvFF Trim och Stag Sans. Saknas de: beställ dem, ersätt dem inte.            |
| Format                       | Se [Tillämpningar](../tillampningar/README.md) för alla mått och mallar.            |

## Tumregler

{% columns %}
{% column %}
{% hint style="success" %}
## **Gör alltid**

Mycket vitt. Smålandsröd som huvudsignal. Låt grönt berätta, inte dominera. En glimt per yta. Stora rubriker i SvFF Trim, få ord. Tydligt raster. Emblemet som avsändare. Riktiga människor, riktiga föreningar. Stenmuren som avslut. Frizon runt emblemet.
{% endhint %}
{% endcolumn %}

{% column %}
{% hint style="danger" icon="square-xmark" %}
## **Gör aldrig**

Nya logotyper eller varianter. Ett tredje typsnitt. Skuggor, glöd, toningar eller effekter. Rött och grönt 50/50. Matchgul som bakgrund. Text på foto. Stockfoton eller AI-genererade människor. Två glimtar på samma yta. Distriktets röda och gröna element på förbundsstyrda ytor.
{% endhint %}
{% endcolumn %}
{% endcolumns %}
