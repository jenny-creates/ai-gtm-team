# Ditt AI GTM-team

> 🇬🇧 **In English:** A complete go-to-market team built in Claude, with 8 departments, 48 prompt resources and one shared context file, from research to revenue. The prompts are written in Swedish, but Claude can work in English if you ask it to.

**8 avdelningar. 48 resurser. 1 kontextfil.**
Ett komplett go-to-market-team byggt i Claude – från research till intäkter.

Det här repot är en färdig verktygslåda med promptar för hela GTM-arbetet. Du fyller i en kontextfil en gång, och sedan kan du köra vilken av de 48 resurserna som helst – alla bygger på samma underlag, så resultaten hänger ihop.

```
                    ┌──────────────────────┐
                    │    CLAUDE GTM HQ     │
                    └──────────────────────┘
  08  Mätning & tillväxt        ▢ ▢ ▢ ▢ ▢ ▢
  07  Sälj & konvertering       ▢ ▢ ▢ ▢ ▢ ▢
  06  Efterfrågan & pipeline    ▢ ▢ ▢ ▢ ▢ ▢
  05  Innehåll & distribution   ▢ ▢ ▢ ▢ ▢ ▢
  04  Erbjudande & prissättning ▢ ▢ ▢ ▢ ▢ ▢
  03  Positionering & budskap   ▢ ▢ ▢ ▢ ▢ ▢
  02  Marknad & ICP             ▢ ▢ ▢ ▢ ▢ ▢
  01  GTM-strategi & mål        ▢ ▢ ▢ ▢ ▢ ▢
  ─────────────────────────────────────────
  📄 GTM-KONTEXTFIL  ← fyll i en gång, börja här
```

## Så kommer du igång (3 steg)

1. **Fyll i kontextfilen** – öppna [`00-gtm-kontextfil.md`](00-gtm-kontextfil.md) och fyll i fälten om ditt bolag, din produkt och dina kunder. Det tar 20–30 minuter och är det viktigaste steget.
2. **Lägg kontextfilen i Claude** – ladda upp den i ett Claude-projekt (som projektkunskap) eller klistra in den i början av konversationen.
3. **Välj en resurs och kör prompten** – gå till rätt avdelning nedan, kopiera prompten och klistra in den i Claude. Byt ut det som står inom `[hakparenteser]`.

Tips: gå igenom avdelningarna i ordning första gången. Varje våning bygger på den under.

## De 8 avdelningarna

| # | Avdelning | Vad den svarar på | Resurser |
|---|---|---|---|
| 01 | [GTM-strategi & mål](avdelningar/01-gtm-strategi-och-mal.md) | Vart ska vi och hur mycket? | 6 |
| 02 | [Marknad & ICP](avdelningar/02-marknad-och-icp.md) | Vem säljer vi till? | 6 |
| 03 | [Positionering & budskap](avdelningar/03-positionering-och-budskap.md) | Varför ska de välja oss? | 6 |
| 04 | [Erbjudande & prissättning](avdelningar/04-erbjudande-och-prissattning.md) | Vad säljer vi och till vilket pris? | 6 |
| 05 | [Innehåll & distribution](avdelningar/05-innehall-och-distribution.md) | Hur når vi ut? | 6 |
| 06 | [Efterfrågan & pipeline](avdelningar/06-efterfragan-och-pipeline.md) | Hur skapar vi leads? | 6 |
| 07 | [Sälj & konvertering](avdelningar/07-salj-och-konvertering.md) | Hur blir leads kunder? | 6 |
| 08 | [Mätning & tillväxt](avdelningar/08-matning-och-tillvaxt.md) | Fungerar det, och vad gör vi härnäst? | 6 |

**8 avdelningar × 6 resurser = 48.** Varje resurs innehåller: när du ska använda den, en färdig prompt och vad du får ut.

## Arbetat exempel

Se [`exempel/arbetat-exempel.md`](exempel/arbetat-exempel.md) för ett påhittat bolag som går igenom alla åtta avdelningarna – med ifylld kontextfil och exempel på resultat från varje våning.

## Struktur

```
ai-gtm-team/
├── README.md                  ← du är här
├── 00-gtm-kontextfil.md       ← fyll i först
├── avdelningar/
│   ├── 01-gtm-strategi-och-mal.md
│   ├── 02-marknad-och-icp.md
│   ├── 03-positionering-och-budskap.md
│   ├── 04-erbjudande-och-prissattning.md
│   ├── 05-innehall-och-distribution.md
│   ├── 06-efterfragan-och-pipeline.md
│   ├── 07-salj-och-konvertering.md
│   └── 08-matning-och-tillvaxt.md
└── exempel/
    └── arbetat-exempel.md
```

## Bra att veta

- **Kontextfilen är en levande fil.** Uppdatera den när du lär dig något nytt (t.ex. efter kundintervjuer i avdelning 02 eller en retrospektiv i 08). Ju bättre kontext, desto bättre resultat.
- **Granska alltid resultatet.** Claude ger dig ett starkt första utkast – siffror, påståenden och priser ska alltid kontrolleras av en människa innan något publiceras.
- **Dela inte känslig data** (kunddata, personuppgifter, interna siffror) i publika sammanhang.

## Licens

MIT – använd, ändra och dela fritt.

## Gillar du det här?

Ge repot en ⭐ så hittar fler det, och följ mig här på GitHub för fler AI-skills och verktyg för marknadsteam.
