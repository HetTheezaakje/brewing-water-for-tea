# Contributing

Everyone who brews tea with these waters can add recipes, measurements and tasting notes.

## Two ways to add something

- **Easy, no Git needed:** open the Issues tab, choose "New issue" and fill in the recipe, observation or tap water form. A maintainer copies it into the files.
- **Directly:** edit the file and open a pull request. Put one recipe or one session in each pull request.

Observations go in `observations.md`, recipes in `recipes.md`, tap water data in a file per city (`<city>-tap.md`), and TDS readings in `measurements.md`.

## Conventions

- Water is written as ppm as CaCO3, in the order **Mg / Ca / KH**, for example 24 / 28 / 35.
- Bottles are called **Mg**, **Ca** and **KH**. Drops mean 2 ppm per drop in 1 litre, as made in `bottles.md`. Used another strength? Say which.
- **Give grams as well as drops.** Droppers differ. Weigh 20 drops of each bottle, divide by 20, and use your own drop weight. ppm per drop in 1 L = drop weight in g x 28.5. Step by step: `bottles.md`, step 3.
- Give weights as cumulative scale readings: tare once, then "tap to 140 g, ZeroWater to 500 g".
- **Always name the tap: city, water company and pumping station if you know it.** A tap recipe only works for that tap.
- Stir before every TDS reading. Meters read each salt differently, so also give your plain tap reading.
- Dates as 25 Dec 2026.

## Recipe names

Name a recipe after its maker and the tea, like "Jasper's Roasted Oolong". Use a first name or nickname, and only your own.

## Status labels

Every recipe gets one:

| Label | Meaning |
| --- | --- |
| Calculated | Worked out on paper, not made |
| Made | Mixed and measured, not tasted |
| Tasted | Brewed and tasted; link or name the observation |

## Observations

- Write what you noticed in your own words, and keep guesses about the cause separate.
- Say if it was blind. Change one thing at a time when you compare.
- Write "unknown" for anything you did not note. Do not fill gaps with a guess.
- Different results are welcome. Add yours next to the existing one, never over it.
- For claims from research, link the study. Otherwise call it experience.

## Changing a recipe

Move the old version to "Earlier versions" in `recipes.md` with its date. For a personal variation, add a new recipe instead of changing the shared one.

## License

By contributing you agree that your contribution is shared under [CC BY 4.0](LICENSE).

## Privacy and safety

- This repo is public, including its history. Sign with your GitHub name or a nickname. Leave out addresses, workplaces and other people's names unless they agreed.
- Use food-grade salts. Never mix concentrates with each other, only into water. These waters are for kettles, not machines with a boiler.
