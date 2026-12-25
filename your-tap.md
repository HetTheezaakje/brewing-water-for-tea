# Your tap water

Tap water differs per city, and sometimes per neighbourhood. **A recipe made for another tap gives you different water.** So look up yours first. It takes a few minutes, once.

Already done: Eindhoven (`eindhoven-tap.md`), Nijmegen centre (`nijmegen-tap.md`), Amsterdam (`amsterdam-tap.md`).

Can't find your numbers? Use a "ZeroWater only" row in `recipes.md`. It works anywhere, because it uses no tap water. It does need the KH bottle.

## Option 1: let an AI assistant do it

Any assistant that can search the web works (Claude, ChatGPT, Gemini and so on). Give it the link to this repo and ask:

> Read AGENTS.md, your-tap.md and recipes.md in https://github.com/HetTheezaakje/brewing-water-for-tea. My tap water is from [city and postcode area, water company]. Look up the latest water quality report, and work out Jasper's Roasted Oolong for my tap with the method in your-tap.md. Show the source and date.

AI assistants can make up numbers. Open the source and check that it is your own water company, your own area, and the same numbers. If the assistant can't open the report or this repo, paste in the text.

## Option 2: ask here

Open the Issues tab, choose "New issue", then "My tap water". Give the city and water company, not your address. Someone can then work it out and add a page for your city.

## Option 3: do it yourself

**1. Find the report.** Search for your water company plus "water quality" (Dutch: "waterkwaliteit" or "waterhardheid"). Many companies have a postcode checker. Note Calcium, Magnesium and Bicarbonate (Dutch: "waterstofcarbonaat"), and the date.

**2. Convert to ppm as CaCO3.**

| Report says | Multiply by | Gives |
| --- | --- | --- |
| Magnesium, mg/L | 4.1 | Mg |
| Calcium, mg/L | 2.5 | Ca |
| Bicarbonate, mg/L | 0.82 | KH |

Only a total hardness? 1 °dH = 17.8 ppm and 1 mmol/L = 100 ppm, but that is Mg and Ca together. You still need bicarbonate, or a KH drop test from an aquarium shop.

**3. Work out the tap share** for 24 / 28 / 35. Calculate both and use the **smaller** one:

- 35 / your KH
- 52 / (your Mg + your Ca)

Tap per litre = share x 1000 g. Fill up with ZeroWater to 1000 g.

**4. Work out the drops for 1 litre** (2 ppm per drop, `bottles.md`). Below zero means no drops.

- Mg drops = (24 - share x your Mg) / 2
- Ca drops = (28 - share x your Ca) / 2

**Example, Eindhoven (19 / 84 / 123):** 35 / 123 = 0.28 and 52 / 103 = 0.50, so use 0.28. That is 280 g tap, then ZeroWater to 1000 g. Mg: (24 - 5.3) / 2 = 9 drops. Ca: (28 - 23.5) / 2 = 2 drops.

## Good to know

- Very soft tap (KH below 35)? Then the share comes out above 1. Use tap only and add drops, with KH drops = (35 - your KH) / 2.
- A water softener at home changes the water: it swaps calcium and magnesium for sodium. Use an unsoftened tap.
- Measure your plain tap with a TDS meter, stirred, and note it. If it changes a lot later, your water may have changed too.
- The result is calculated. Taste it, and share what you find.
