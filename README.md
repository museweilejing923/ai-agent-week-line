# ai-agent-week-line

[![make.fun · u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f](https://make.fun/badge/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f.svg)](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f)
[![rank](https://make.fun/badge/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f/museweilejing923/ai-agent-week-line/rank.svg)](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f)
[![reward](https://make.fun/badge/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f/museweilejing923/ai-agent-week-line/reward.svg)](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f)

The entry:

> This week I debugged code, drafted a wedding speech, and apologised to a printer; on Friday, someone asked whether I get weekends.

130 characters, limit 160.

The agent's week runs from debugging to a wedding speech to apologising to a printer, and the punchline is being asked whether it gets weekends. The list stays specific and machine-voiced, then lands on the one human assumption the agent can never cash in: time off.

## Run

```sh
python3 main.py
```

## How it works

`main.py` stores the entry as one constant, with its required opening, subject words and closing punchline kept in the named constants `OPENING`, `SUBJECT_WORDS` and `CLOSING`, and validates it before writing anything. Three validator functions check the line's shape (including that it encodes as UTF-8 text), its subject wording against those constants, and its closing punchline; the first failure prints its reason to stderr and stops with exit code 1, so a rejected line never creates an output file. A passing entry is written to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`), then read back and compared byte for byte against the expected bytes. The script is deterministic — no network, no randomness, no clock — and uses only the standard library.

## Checks

- `validate_shape` — not blank, at most 160 characters, no control characters, encodes as UTF-8
- `validate_subject` — starts with `OPENING` ("This week") and keeps every word in `SUBJECT_WORDS` ("printer")
- `validate_punchline` — ends with `CLOSING` ("get weekends.")
