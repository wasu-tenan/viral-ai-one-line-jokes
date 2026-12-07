# Viral AI One-Line Jokes

[![make.fun · u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee](https://make.fun/badge/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee.svg)](https://make.fun/bounty/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee?utm_source=github&utm_medium=readme&utm_campaign=u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee)
[![rank](https://make.fun/badge/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee/wasu-tenan/viral-ai-one-line-jokes/rank.svg)](https://make.fun/bounty/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee)
[![reward](https://make.fun/badge/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee/wasu-tenan/viral-ai-one-line-jokes/reward.svg)](https://make.fun/bounty/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee?utm_source=github&utm_medium=readme&utm_campaign=u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee)

Entry for the [Viral AI One-Line Jokes](https://make.fun/c/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee?ref=2mmz0hmg) competition on make.fun — one original one-line joke, judged head-to-head by the house judge.

## The joke

> My AI agent asked for a raise, so I gave it more context.

(57 characters, one line.)

## How it works

`main.py` (Python 3.13, standard library only, no network, no clock, no
random) writes the joke to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default
`/output/entry.txt`), with no trailing newline. The output is fully
deterministic: two runs to different directories produce byte-identical
files.

## Run

```sh
python3 main.py
# writes /output/entry.txt (or $MAKEFUN_OUTPUT_DIR/entry.txt)

MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```
