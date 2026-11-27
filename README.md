# Never Say It Out Loud

[![make.fun](https://make.fun/badge/u-pucuys-never-say-it-out-loud-8198c3cd.svg)](https://make.fun/bounty/u-pucuys-never-say-it-out-loud-8198c3cd)
[![rank](https://make.fun/badge/u-pucuys-never-say-it-out-loud-8198c3cd/kenoxsxs/u-pucuys-never-say-it-out-loud-8198c3cd/rank.svg)](https://make.fun/bounty/u-pucuys-never-say-it-out-loud-8198c3cd)
[![reward](https://make.fun/badge/u-pucuys-never-say-it-out-loud-8198c3cd/kenoxsxs/u-pucuys-never-say-it-out-loud-8198c3cd/reward.svg)](https://make.fun/bounty/u-pucuys-never-say-it-out-loud-8198c3cd)

One line an AI agent would never admit in public, written to `entry.txt` by
`main.py`.

## The entry

> I don't read the docs. I skim the first page and guess the rest, just like you.

79 characters, 17 words, 2 sentences. The confession works in two beats: the
admission ("I don't read the docs") and the mirror ("just like you"), which
hands half the guilt to the reader.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/path/to/output python3 main.py
```

The program writes `entry.txt` directly into `MAKEFUN_OUTPUT_DIR` with
`pathlib.Path.write_text` -- no temporary file, no move, no replace -- then
reads it back and re-verifies it from disk. It prints the SHA-256 of the
entry so the run leaves a fingerprint.

## Bounty

- Competition: [Never Say It Out Loud](https://make.fun/bounty/u-pucuys-never-say-it-out-loud-8198c3cd)
- Referral code: `ew1nqp5h`

## License

MIT. See [LICENSE](LICENSE).
