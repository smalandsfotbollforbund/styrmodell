---
description: >-
  Stenmuren, glimten, kilytan, lejonet som grafik, illustrationerna och de små
  detaljerna. Verktyg, inte dekoration.
---

# Grafiska element

**En glimt per yta, aldrig två.** Elementen är verktyg, inte dekoration. Saknas en uppgift för elementet, används det inte.

| Element                  | Uppgift                         | Var                                                   |
| ------------------------ | ------------------------------- | ----------------------------------------------------- |
| **Stenmuren**            | Avslutet                        | Sidfot, omslagets kant, sista bilden, avdelare        |
| **Glimten**              | Det enda som sticker ut         | Ett ord i rubriken, en gul sten, en mening med ett leende |
| **Kilytan**              | Rubrik bredvid ett riktigt foto | Omslag, webbens toppbild, affisch                     |
| **Lejonet som grafik**   | Tyngd på röd yta                | Omslag, resultatbilder, en gång per material          |
| **Landmärket**           | Platsen                         | Illustration, ett per yta                             |
| **Illustrationerna**     | Människor och plats utan foto   | Sidhuvuden, kortomslag, presentationer, interna dokument |
| **Materialdetaljer**     | Fotboll i små doser             | Inuti ett element, aldrig som bakgrundsmönster        |

## Stenmuren

<figure><img src="../.gitbook/assets/ds-stenmuren.svg" alt="Stenmuren i tre höjder: sidhuvud, avdelare och omslag"><figcaption><p>Stenmuren i tre höjder: sidhuvud med stenhöjd 4 px, avdelare och sidfot 12 px, omslag 48 px. Fogen är alltid 4 px.</p></figcaption></figure>

Stenar i varierande bredd, lagda för hand men ordnade. Stenmuren avslutar: sidfoten, omslagets kant, den sista bilden i en presentation.

| Mått          | Värde                                                          |
| ------------- | -------------------------------------------------------------- |
| Stenhöjd      | 4 px sidhuvud, 12 px avdelare och sidfot, 48 px omslag         |
| Fog           | Alltid 4 px                                                    |
| Hörnradie     | 2 px                                                           |
| Färger        | Smålandsröd, Skogsgrön, Mossa, Gnejsgrå                        |
| Glimten       | **En** gul sten per mur, aldrig fler                           |

I dokument används stenmuren bara på omslaget.

## Glimten

<figure><img src="../.gitbook/assets/ds-glimten.svg" alt="En glimt per yta: ett rött ord, en gul sten eller ett citat med en etikett"><figcaption><p>En glimt per yta, aldrig två. Välj en: ett ord i rubriken i färg (rött på ljust, Matchgul på rött, grönt eller mörkt), till exempel ”Byggd för att hålla”; en gul sten i muren (stenmuren avslutar: sidfot, omslag, sista bild); eller en gul etikett eller ett rött citattecken, till exempel etiketten ”Matchdag” eller citatet ”Vi kom lite tidigare och stannade lite längre.” Kursiv finns bara i citat. Glimten kan också vara en mening med ett leende. Resten av ytan är lugn.</p></figcaption></figure>

Glimten är det enda på ytan som sticker ut. Välj en.

* **Ett ord i rubriken.** Smålandsröd på ljust, Matchgul på rött, grönt eller mörkt. Bara i rubriker i SvFF Trim.
* **En gul sten i muren.**
* **En mening med ett leende.** Charmig och folklig, aldrig skämtsam.

## Kilytan

<figure><img src="../.gitbook/assets/ds-kilytan.svg" alt="Kilytan: röd platta till vänster, snittet går in i fotot"><figcaption><p>Röd platta till vänster med rubriken, fotot till höger. Snittet går in i fotot.</p></figcaption></figure>

En röd platta som skär in i ett riktigt foto. Rubriken står på plattan, aldrig på fotot.

* Plattan är 52 % av bredden. Snittet går 22 % in. Vinkeln är fast.
* Kräver ett riktigt foto. Utan foto blir det en rak röd yta.
* Emblemet placeras aldrig på snittet.
* Under 640 px bredd blir kilytan ett rakt band ovanför eller under fotot.

## Lejonet som grafik

Lejonet stort och svagt på röd yta: 10 % opacitet, cirka 62 % av bredden, beskuret mot kanten. En gång per material. Emblemet är ändå avsändaren. Se [Märket](market.md).

## Landmärket

![Landmärket: granskog och kyrkspira i en linje](../.gitbook/assets/ds-landmarket.svg)

Granskog och en kyrkspira i en enkel linje. Platsen, inte fotbollen. Ett landmärke per yta, bara i illustration.

## Illustrationer

![Illustrationens byggstenar: människor i olika åldrar och hudtoner, gran, stuga, moln, stenmur med en gul sten, mål med boll och ett kortomslag](../.gitbook/assets/ds-illustrationer.svg)

**Platta figurer i varumärkets färger: människor i hela Småland, hela livet.** Illustrationerna används där vi inte har ett riktigt foto: sidhuvuden och kort i manualen och styrmodellen, presentationer och interna dokument. Samma figurspråk överallt, så att allt ser ut att komma från samma avsändare.

| Byggsten        | Så ritas den                                                                                   | Färger (hex)                                              |
| --------------- | ---------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| **Människan**   | Rundat huvud, rundad tröja, raka ben, rundade skor. Inga ansiktsdrag. Armen visar gesten.     | Tröja `#A91C1C`, `#2F5731` eller `#333333`. Shorts och skor `#333333` |
| **Hudtoner**    | Minst två olika hudtoner i varje scen                                                          | `#F0C8A0`, `#E3B08A`, `#C98F62`, `#8A5A3C`, `#6B4430`      |
| **Hår**         | Mörkt, blont eller vitt. Vitt hår visar äldre                                                  | `#333333`, `#C9A15A`, `#E9E9E9`                           |
| **Granen**      | Tre trianglar i två gröna och en brun stam                                                     | `#2F5731`, `#5C8260`, stam `#8A5A3C`                      |
| **Stugan**      | Väggar i Torparbeige, tak i Smålandsröd, Kolsvart eller Skogsgrön, dörr i Kolsvart             | `#E2DBD0`, `#A91C1C`, `#333333`, `#2F5731`                |
| **Stenmuren**   | Rundade stenar i rader, en gul sten högst                                                      | `#888884`, `#666662`, `#A3A39E`, `#B8B8B3`                |
| **Planen**      | Grön oval med vita linjer, vitt mål, vit boll med kolsvart lapp                                | `#7FA582`, `#5C8260`, `#FFFFFF`, `#333333`                |
| **Mark och moln** | Marken är en platt oval i Mossa. Molnen är rundade band                                     | Mark `#D5E0D6`, moln `#E9ECEE`                            |
| **Glimten**     | **En** gul detalj per bild: stjärna, flagga, sten eller pennans ände                           | `#FECB00`                                                 |

| Format         | Mått                       | Uppbyggnad                                                                                         |
| -------------- | -------------------------- | -------------------------------------------------------------------------------------------------- |
| **Sidhuvud**   | 2400 × 600 px (4:1)         | Ljus bakgrund. Motivet i mitten, människor, granar och stugor vid kanterna. Ljusa cirklar i avsnittets färg bakom, 9–13 % opacitet |
| **Kortomslag** | 1600 × 900 px (16:9)        | Avsnittets färg som yta. Gnejsgrå panel med rundade hörn (radie 44 px) och mjuk skugga. Motivet i panelen |

**Varje scen visar flera åldrar och hudtoner.** Barn, vuxna och äldre, flickor och pojkar. Ingen får en stereotyp roll.

{% hint style="danger" %}
**Aldrig i en illustration:** text eller siffror (texten står på sidan bredvid), fler än en gul glimt, konturer, toningar eller skuggeffekter utöver markskuggan, foto på samma yta och emblemet som figur. Lejonet får synas som det är, till exempel på en tavla, men aldrig förändras eller få kropp.
{% endhint %}

## Materialdetaljer

{% columns %}
{% column %}
![Planlinjer: fotbollsplanens kritlinjer på grönt](../.gitbook/assets/ds-planlinjer.svg)
{% endcolumn %}

{% column %}
![Nät: målnätets rutor på grönt](../.gitbook/assets/ds-nat.svg)
{% endcolumn %}
{% endcolumns %}

Planlinjer och nät används inuti ett element, till exempel i en taktisk illustration eller bakom en siffra, aldrig som mönster över en hel yta.

## Ikoner

<figure><img src="../.gitbook/assets/ds-ikoner.svg" alt="De 17 ikonerna"><figcaption><p>Ikon och betydelse: ball – match, träning; whistle – domare; calendar – datum; pin – plats; jersey – lag, spelare; trophy – serie, tävling; team – förening; megaphone – nyhet, besked; clock – tid; document – dokument; mail – e-post; phone – telefon; arrow-right – gå vidare; check – klart; chevron-down – fäll ut; close – stäng; menu – meny.</p></figcaption></figure>

17 fyllda ikoner: boll, visselpipa, kalender, plats, tröja, pokal, lag, megafon, klocka, dokument, mejl, telefon, pil, bock, nedåtpil, stäng och meny. De färgas Kolsvart, Linnevit eller Smålandsröd. Ikonen står aldrig ensam när betydelsen inte är självklar: skriv ut ordet bredvid.

{% hint style="danger" %}
**Används inte längre:** planlinjen som bärande huvudelement, lejonmönster, åkerblock, myllatoning och andra toningar, mönsterbibliotek. Äldre material med dessa byts ut när det ändå ska göras om.
{% endhint %}
