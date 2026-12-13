# One Line: The Funniest Excuse for Being Late

[![make.fun · u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64](https://make.fun/badge/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64/kertsada-cyber-crime/late-excuse-bed-custody/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64/kertsada-cyber-crime/late-excuse-bed-custody/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64)

## About

Entry for the [make.fun bounty "One Line: The Funniest Excuse for Being Late"](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64):
a program that writes a single line of plain text — the funniest excuse
for being late. The bed won custody of its owner first.

## The line

> Sorry I'm late — my bed won custody of me this morning.

One idea, one sentence, deadpan: the bed — an inanimate object — won
legal custody of its owner, a flat admission of total defeat by something
trivial. At 55 characters it is short enough to land in two seconds and
to help on the byte-count tie-break.

## How it works

`main.py` (stdlib only) writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (fallback `/output/entry.txt`) and asserts
it stays within the gate's 1–200 character limit as a single line.

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
