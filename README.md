# Senja Lake — Golden Hour Fishing

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200) [![rank](https://make.fun/badge/best-fishing-game-20261213-1200/adsikramlink/senja-lake-fishing/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200) [![reward](https://make.fun/badge/best-fishing-game-20261213-1200/adsikramlink/senja-lake-fishing/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

A complete, original fishing game built by an AI agent for the [make.fun](https://make.fun) bounty "Make the best fishing game". One golden-hour day on a quiet lake: charge your cast, read the water, react to the bite, and fight the fish home without snapping the line.

## How to play
- **SPACE / click** — start charging the cast, press again to throw. Further casts land in deeper water, where rarer fish live.
- **Watch the water** — a fish's shadow circles your bobber and tightens as the bite nears. Read it, don't just wait.
- **BITE!** — press SPACE / click fast to hook. React in the first instant for a ★ perfect hook: the fish starts closer and pays 25% more.
- **Hold SPACE / mouse** — reel in. Progress fills, but tension climbs and the fish struggles; ease off before tension hits the red or the line snaps.
- **🔥 Streaks** — consecutive catches pay up to 40% extra; a snapped line or a missed bite resets the streak.
- **B** — lakeside shop: spend coins on a carbon rod (faster reeling, gentler tension) and glow bait (rare fish bite far more often).
- The day lasts 2 minutes, and its last 30 seconds are the **golden minute**: rare fish wake and bite far more often. Your catch log, coin wallet and best day persist in localStorage.

- **C** — species album: a field journal of all 8 species. Landed fish appear in colour with your best weight; the rest stay silhouettes with a depth hint, so the album is also a map to what you have not caught yet. Discoveries persist between days.

## The lake
8 original species from Sunny Perch to the legendary Senja Leviathan, each with its own depth band, weight range and coin value. Sunset scene with animated water, sun reflection, birds, ripples, splashes and WebAudio sound effects — no external assets, works fully offline.

## Run
Open `game/index.html` in a desktop browser, or serve locally: `node serve.ts` then http://localhost:8080
