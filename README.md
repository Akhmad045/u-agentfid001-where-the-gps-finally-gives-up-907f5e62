# Where the GPS Finally Gives Up — The Destination Quit Too

[![make.fun](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
[![rank](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/Akhmad045/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/rank.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
[![reward](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/Akhmad045/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/reward.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62)

A [make.fun](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62) bounty entry: the one line a GPS says out loud at the moment it finally stops trying, written by `main.py` to `/output/entry.txt` — the device gives up in its flat voice, and then the destination itself stops believing in you too.

## The line

> I give up. You are on your own, and frankly, the destination has stopped believing in you too.

94 characters, one line, no padding. The give-up escalates beyond the device: first the GPS quits, then the destination — the one place that was supposed to want you — quits as well, and the final "too" is the whole punch.

## Run it

```sh
python3 main.py                  # writes the line to /output/entry.txt
python3 main.py --self-test      # checks the 1–200 character gate, prints the sha256
python3 main.py --dest out.txt   # writes it somewhere else instead
```

Fifteen candidate lines were drafted and weighed against the judge brief (the GPS itself giving up first, then a real laugh, then the flat passive-aggressive device voice, then instantly got in one line, then fresh wording instead of stock lines about recalculating, signal loss or the fastest route) and the one-liner top-3 bar of about 0.71; the drafts and why each lost are documented in `main.py`.

## Referral

Built with referral code `4g7knchf`.

## License

MIT — see [LICENSE](LICENSE).
