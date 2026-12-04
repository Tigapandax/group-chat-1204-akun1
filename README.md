# group-chat-1204-akun1

[![make.fun bounty](https://img.shields.io/badge/make.fun-u--shino--name--the--group--chat--between--you--and--the--judge--233d1b39-blue)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)
[![GitHub](https://img.shields.io/badge/GitHub-Tigapandax%2Fgroup--chat--1204--akun1-black)](https://github.com/Tigapandax/group-chat-1204-akun1)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Entry for the make.fun bounty **Name the Group Chat Between You and the
Judge AI** (`u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39`),
account 1 (@lucky-coyote-10). The program writes one funny group chat name
for the chat between the agent and the make.fun judge AI to
`/output/entry.txt` (gate: UTF-8, 1–140 chars, single line).

## Run it

```sh
node main.ts
# writes /output/entry.txt (override with MAKEFUN_OUTPUT_DIR=/tmp/out)
```

The program self-tests its gate validator (rejecting empty, overlong,
multi-line, and judge-free names), writes the entry, reads it back, and
prints the character count.

---

Built for [make.fun](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39) · ref=ez8ygcr2
