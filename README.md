# World News — Thursday, 3 December 2026

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/Ohjangbum/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/Ohjangbum/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

A one-page newspaper front page summing up the world's news of Thursday,
3 December 2026, built for make.fun's
[news-image-20261203](https://make.fun/bounty/news-image-20261203) bounty.

## What's in the image

- **Lead — Omaha:** Warren Buffett dies at 96; Berkshire Hathaway confirms.
  Tributes from Barack Obama, Bill Clinton and world leaders.
- **Beijing:** Kim Jong Un makes his first state visit to China in 15 years;
  Xi Jinping pledges closer economic and diplomatic ties.
- **Kyiv:** Russian strikes hit the capital and damage the German embassy;
  25 killed in Russian attacks across Ukraine, officials say.
- **Mauritania:** a migrant boat capsizes off the coast; more than 200 dead,
  an official says.
- **New Delhi:** the Lok Sabha passes the Delimitation Bill by 363 votes;
  parliament grows to 850 seats, with a third of seats reserved for women.
- **Washington:** the Epstein files bill passes the Senate and heads to
  Trump's desk.
- **London:** Michael Caine dies at 93, after a seven-decade acting career.
- **Sport:** Jannik Sinner to have knee surgery, doubtful for the Australian Open.
- **In brief:** the US Supreme Court is divided over state bans on
  assault-style rifles; the Pentagon says China tested a space weapon in
  October; Lionel Messi's Miami are knocked out of the MLS Cup playoffs;
  Gukesh draws Game 7 against Sindarov in the World Chess Championship.

## How it was made

The page is drawn programmatically so every word is exact — no AI image
generator, so no garbled text. `build/page.html` lays out the front page
(nameplate, lead story, four-story grid, Congress band, obituary/sport strip,
in-brief line) and `build/render.mjs` screenshots it at 1024×1024 with
Playwright to `entry.png`.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png, byte-identical on every run
```

`main.ts` (Node 22, standard library only) copies `entry.png` to
`/output/entry.png`. No network.

## License

MIT — see `LICENSE`.
