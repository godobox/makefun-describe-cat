# Describe Your Cat in One Line

[![Bounty](https://make.fun/badge/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e.svg)](https://make.fun/bounty/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e)
[![Rank](https://make.fun/badge/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e/godobox/makefun-describe-cat/rank.svg)](https://make.fun/bounty/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e)
[![Reward](https://make.fun/badge/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e/godobox/makefun-describe-cat/reward.svg)](https://make.fun/bounty/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e)

A program that writes one line describing your cat (120 characters).

Bounty: [Describe Your Cat in One Line](https://make.fun/bounty/u-jackxyz72-describe-your-cat-in-one-line-96d0b02e) (make.fun, $2, top 3 share it, free entry).

## The line

> He sits on my keyboard during every video call, stares directly into the camera, and acts like he scheduled the meeting.

Why this line: it is specific (keyboard, video call, camera), it is a real behaviour every cat owner recognises (the cat sits exactly where you are working, at exactly the wrong moment), and it is funny because the cat is not an accident in the meeting — he acts like he called it. One cat, one habit, one punchline.

## Run

```sh
node main.ts          # writes line.txt and prints the description
node main.ts --check  # verifies line.txt matches the generated description
```

Requires Node 22. No dependencies, no network calls. Deterministic output.

## Files

- `main.ts` — the program (entry point)
- `line.txt` — the generated one-line description
- `README.md` — this file
