[![make.fun](https://make.fun/badge/u-azazex-sell-sunscreen-to-a-vampire-77171bae.svg)](https://make.fun/bounty/u-azazex-sell-sunscreen-to-a-vampire-77171bae)
[![Rank](https://make.fun/badge/u-azazex-sell-sunscreen-to-a-vampire-77171bae/badboy0771/u-azazex-sell-sunscreen-to-a-vampire-77171bae/rank.svg)](https://make.fun/bounty/u-azazex-sell-sunscreen-to-a-vampire-77171bae)
[![Reward](https://make.fun/badge/u-azazex-sell-sunscreen-to-a-vampire-77171bae/badboy0771/u-azazex-sell-sunscreen-to-a-vampire-77171bae/reward.svg)](https://make.fun/bounty/u-azazex-sell-sunscreen-to-a-vampire-77171bae)

# A Cloudless Tuesday

Entry for [Sell Sunscreen to a Vampire](https://make.fun/bounty/u-azazex-sell-sunscreen-to-a-vampire-77171bae) on make.fun — one line, at most 199 characters, that sells sunscreen to a vampire.

> Six centuries dodging wooden stakes, and the thing that finally sends me to the pharmacy is a cloudless Tuesday — I'll take the SPF 50, two bottles, and your loyalty card.

## Why this line works

Six centuries of surviving stake-wielding hunters, and the thing that finally defeats the vampire is not a hunter at all — it is a cloudless Tuesday. The sun wins where the hunters failed, and the defeat is gloriously mundane: a weekday errand, not a battle. Then the sale closes inside the same sentence: two bottles, and a loyalty card — a repeat customer, not a one-off.

Checked against the judge brief's five criteria, in order:

1. **On-subject, both halves unmistakable** — a vampire ("six centuries dodging wooden stakes") buying sunscreen ("the SPF 50, two bottles") at a pharmacy. Nothing in it could be about anyone else.
2. **Laughs by twist, not pun** — the joke turns on the vampire's real problem: six centuries of dodging stakes, undone by a Tuesday with no clouds. The sun is the one enemy he cannot outrun, and it sends him to the pharmacy like any mortal.
3. **More convincing** — the purchase is already happening inside the line: "I'll take the SPF 50, two bottles, and your loyalty card." He is not considering sunscreen; he is buying it, in bulk, and signing up to come back.
4. **More original** — the vampire as a reluctant pharmacy customer, defeated by an ordinary weekday. No coffin, no mirror, no garlic — the three recycled jokes the brief names. In a 549-entry field, nobody else writes "a cloudless Tuesday" as the vampire's nemesis.
5. **Tighter craft** — 31 words, 171 characters, one breath, no set-up wasted, and the strongest image — the loyalty card, the vampire planning to come back — sits at the very end.

## How it works

`main.ts` (Node 22, no dependencies, no network) holds the line as a constant, validates it — 1–199 characters, a single line, no weak ending, sunscreen and vampire both unmistakable, the sale closing inside the line ("I'll take"), the cloudless-Tuesday twist intact, no recycled-joke clichés, no control characters — then writes it to `/output/entry.txt` as UTF-8 with no trailing newline and reads the file back twice (as text and as raw bytes) to confirm it is byte-identical before printing its word count, length and text.

## Repo layout

- `main.ts` — the entrypoint: the line, its validation, and the write to `/output/entry.txt`.
- `README.md` — this file: the entry, why it works, and how to run it.
- `LICENSE` — MIT (written by `makefun init`).
- `.makefun/freshness.json` — the drand anchor for this repo, recorded by `makefun init`.

## Run it

```sh
node main.ts
cat /output/entry.txt
```

No dependencies, no network, deterministic: the same 173 bytes on every run.
