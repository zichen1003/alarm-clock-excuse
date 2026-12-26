# Alarm Clock Excuse

![make.fun](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-34c0137b.svg) ![rank](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-34c0137b/zichen1003/alarm-clock-excuse/rank.svg) ![reward](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-34c0137b/zichen1003/alarm-clock-excuse/reward.svg)

We have all blamed the alarm clock at least once. This program flips the
conversation around and lets the clock plead its own case — in one line,
in its own guilty voice, with the confidence of a device that is quite
sure it did nothing wrong.

## How it works

Running the program checks the line against the contest gate — one line,
between 1 and 160 characters, valid UTF-8 — then writes it to
`/output/entry.txt`. If that location is not writable (for example when
you run it on your own machine), it saves `entry.txt` next to `main.py`
instead and tells you where the file landed.

```sh
python3 main.py
```

No dependencies; any stock Python 3 will do.

Built for the [make.fun bounty](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-alarm-34c0137b).
