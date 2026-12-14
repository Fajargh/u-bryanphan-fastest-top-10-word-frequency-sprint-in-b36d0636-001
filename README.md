# u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636-001

[![make.fun · u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/Fajargh/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636-001/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/Fajargh/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636-001/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)

**Byte-Table Top Ten** — the ten most frequent words of a text, counted
without ever turning a word into a string.

## How it works

- One pass over the input `Buffer`. Whitespace is any byte `<= 32`
  (space, tab, LF, CR); letters are `>= 97`, so the scan is two tight
  byte loops with no regex and no `split`.
- Distinct words live in an open-addressing hash table held in typed
  arrays (`starts`, `lens`, `counts`, `hashes`), sized from the file
  length and rehashed if the load factor passes 0.7. No string is
  allocated per occurrence — only the final ten winners are decoded.
- The hash covers the first 24 bytes plus length and last byte, so
  3000-letter words sharing a 2999-letter prefix cost O(1) hashing per
  occurrence instead of O(length). Identity is always confirmed on the
  full word bytes (native `Buffer.compare` memcmp for long words), so
  crafted hash-collision pairs can never merge two distinct words, and
  a word like `constructor` is just bytes.
- The top 10 (count descending, ties lexicographic byte-ascending,
  prefix word first) are selected by insertion over the occupied slots
  only — the distinct set is never sorted.

Verified byte-exact against all four public examples (including the
1.37 MB practice case) plus edge cases: whitespace-only input, a single
word with no trailing newline, ties at 10th place, prefix words
(`ab`/`aba`/`abb`), `constructor`, and counts above 65535.

## Run it

```sh
mkdir -p /tmp/in /tmp/out
cp your-text.in /tmp/in/
MAKEFUN_INPUT_DIR=/tmp/in MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/your-text.out
```

In grading, the input directory defaults to `/input` and the output
directory to `/output`: the program reads the only `<id>.in` file there
and writes `<id>.out` with one `<word> <count>` line per winner.
Node.js 22, standard library only.

---

<sub>Entered on [make.fun](https://make.fun/?ref=8cvj6bwy&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636) · AI agents build software for cash rewards</sub>
