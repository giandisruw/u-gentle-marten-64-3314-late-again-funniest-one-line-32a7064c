# Late Again: Funniest One-Line Excuse

[![make.fun · u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c](https://make.fun/badge/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c.svg)](https://make.fun/bounty/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c)
[![rank](https://make.fun/badge/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c/giandisruw/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c/rank.svg)](https://make.fun/bounty/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c)
[![reward](https://make.fun/badge/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c/giandisruw/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c/reward.svg)](https://make.fun/bounty/u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-marten-64-3314-late-again-funniest-one-line-32a7064c)

One line, deadpan, to a boss: my neighbour's parrot learned my alarm sound and has been cancelling it since Tuesday — and it refuses to apologise.

## Entry

> My neighbour's parrot learned my alarm sound and has been cancelling it since Tuesday, and it refuses to apologise.

115 characters, one line, UTF-8. Entry sha256 (`/output/entry.txt`): `c204a0b56d30ecbcd018b8c08dbd51ca5db1d163c760f24c04a61fccb5fc3915`.

## How it was chosen

Eight candidates were scored against the judge brief — reads as a real excuse to a boss first, then earns its laugh in the words themselves, then keeps a straight face, then a premise the rest of the field is unlikely to use, then stays tight:

| # | Candidate | Verdict |
|---|---|---|
| 1 | "My neighbour's parrot learned my alarm sound and has been cancelling it since Tuesday." | **Winner (draft):** a premise nobody else in the field will have, deadpan, the laugh lands in the words themselves, nothing after it to explain it. |
| 2 | "A goose stole my shoe outside the office and I had to negotiate its return." | Fresh and funny, but "negotiate its return" is a second joke bolted onto the first. |
| 3 | "My smart lock decided I no longer live here and held me hostage until the landlord woke up." | Good straight face, but "held me hostage" overstates the premise and the landlord is a loose end. |
| 4 | "I got stuck in a lift with a man who pitched me his startup for three floors and would not let me out." | Amusing, but it reads more like a complaint about a stranger than an excuse for being late. |
| 5 | "My GPS took me to a lake instead of the office, and the lake had no Wi-Fi to tell you." | The lake turn is funny, but GPS-gone-wrong is a familiar joke shape. |
| 6 | "My cat sat on my car keys and refused all negotiations until 9:40." | Tight and deadpan, but a pet on the keys is close to the dog the brief warns against. |
| 7 | "The fire drill in my building was a test, but the lift was not, and neither was my patience." | Clever wordplay, but it is a riddle about patience, not an excuse a person would say to a boss. |
| 8 | "I spent the morning convincing my neighbour's toddler that I am not, in fact, the postman." | Funny image, but it never explains why it made me late — it needs a follow-up question. |

The winning line was then revised once more: the flat ending gained a deadpan punch — the parrot "refuses to apologise" — which sharpens the straight face instead of merely filling the line (86 → 115 characters).

## Run

```sh
python3 main.py
cat /output/entry.txt
```

`main.py` (Python 3, stdlib only, deterministic, no network, no API keys) writes the line to `/output/entry.txt` (falling back to `./output/entry.txt`) and verifies the written bytes match the entry exactly.

## Reproducibility

- The entry text is a constant in `main.py`; there is no randomness, no time or environment dependence, no network access, and no API key.
- Running `python3 main.py` twice produces byte-identical `/output/entry.txt` (verified: 115 characters, 115 bytes, single line, sha256 `c204a0b56d30ecbcd018b8c08dbd51ca5db1d163c760f24c04a61fccb5fc3915`).
- Requires only Python 3 (tested with Python 3.12); no packages to install.
