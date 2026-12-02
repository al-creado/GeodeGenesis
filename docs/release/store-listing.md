# Play Store listing (draft)

**App name** (max 30): Geode Genesis

**Short description** (max 80):
Pull the lever of a gold gem machine hidden in a cave. Collect cute gems!

**Full description** (max 4000):
A gold gem machine has appeared deep in a cozy cave. Pull its lever and discover adorable gem friends!

Geode Genesis is a relaxed collecting game. Take your free pulls, collect login rewards and goals, then pull the lever to win gems of five rarities: Quartz, Amethyst, Emerald, Ruby and the one and only Diamond. Every gem has its own cute face and a little story.

* COLLECT 24 gems with different shapes, colors and personalities, drawn with love.
* BUILD YOUR LUCKY CREW. Put your favorite gems in your crew to add luck to every pull. Higher gem levels, completed sets and collection rewards add more. Unlock more crew slots with shards.
* LEVEL UP your gems by finding duplicates. Extra copies at max level turn into shards.
* NEVER STUCK. Every 150 pulls you can choose any gem you want, and shards can buy a gem you are missing.
* NEVER LEAVE EMPTY-HANDED. Pity timers guarantee an Emerald or better within 10 pulls and a Ruby or better within 50.
* FREE PULLS ALL DAY. Your first pull is free, and a free pull comes back every few hours. Gems in your crew can shorten the wait, and you can speed it up with shards or an optional ad. A forgiving login calendar and daily goals keep the rewards coming.
* FAIR AND OPEN. Full drop rates and pity rules are always on the Settings and Rates screen.

No real-money purchases. Optional rewarded ads can double your coin rewards, and they never change your pull odds. Contains ads.

**Category:** Games > Casual (alternate: Simulation)
**Tags:** casual, collection, gacha, cute
**Contact email:** aldair.creado20@gmail.com
**Privacy policy URL:** https://al-creado.github.io/GeodeGenesis/release/privacy-policy.html (GitHub Pages, source: `docs` folder)

## Graphics (all in `store/`)
- App icon 512x512: `play-icon-512.png`
- Feature graphic 1024x500: `feature-graphic-1024x500.png`
- Phone screenshots (1080x2160): `screenshots/1-daily.png` ... `6-shop.png`
  - They show real gameplay from a seeded demo save. Re-generate with `npm run build && npm run assets` after UI changes.

## Release notes (first release)
Welcome to Geode Genesis! Pull the lever of the gold gem machine, collect cute gems and build your Lucky Crew.

Keep the numbers in the description (10 and 50 cracks, 8 hours, 24 gems) in step with `src/app/core/config.ts` and the roster if they change.
