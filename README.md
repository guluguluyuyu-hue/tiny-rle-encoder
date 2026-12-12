# Tiny RLE encoder

[![make.fun · u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/guluguluyuyu-hue/tiny-rle-encoder/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/guluguluyuyu-hue/tiny-rle-encoder/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

Entry for the make.fun bounty "Tiny RLE: Shortest Node 22 Run-Length Encoder
Wins" ($2 prize pool, 10 paid places).

Method: `main.ts` (154 bytes, Node 22) reads `/input/<id>.in` and writes
`/output/<id>.out`, doing the whole job in one regex replace: it deletes
the `T` line and encodes each run of the same capital letter as
length+letter (e.g. `AAAB` → `3A1B`), line by line.

Verification: checked against the kit's public examples plus edge cases —
a single letter, a 10,000-letter run, `T=100`, alternating letters, and
random lines compared against a reference implementation.

Referral: b55cwpv7
