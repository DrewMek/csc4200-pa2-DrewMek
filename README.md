# PA2 — ETP-T: a Reliable Transport over UDP

**Team:** Drew Meketi CSC4200
**Our profile:** one-way delay 30 ms, bottleneck 6000 kbit/s
**Submitted commit:** _the SHA you paste into Canvas_

## Build and run

```
make build
./etpt-recv --port 7001 --out scratch/copy.bin                     # terminal 1
python3 ~/csc4200-course/project/pa2/etpt_relay.py --listen 7000 \
        --to 127.0.0.1:7001 --profile DrewMek                      # terminal 2
./etpt-send --host 127.0.0.1 --port 7000 --file scratch/small.bin --window 16   # terminal 3
```

_Replace this with anything else a grader needs: dependencies you installed, the
Python or gcc version you used, how to run your own tests._

## What works and what does not

Execution: 30/30 points
Build and repository: 10/10

## Who did what

I did PA2 alone.  Everything is written by me.
(me & partner missed memo for pa1, pa2 spec says to do alone if pa1 was done solo)

## Files

| File | What it is |
|---|---|
| `src/etpt.py` | constants, checksum, encode, decode |
| `src/transport_etpt.py` | seam ops, `_step`, sender and receiver |
| `src/etpt_send.py`, `src/etpt_recv.py` | bulk transfer programs (given) |
| `src/transport.py` | the seam module the programs import (also given) |
| `etpt-send`, `etpt-recv` | launchers (given) |
| `Makefile` | build, check, measure (given) |
| `DESIGN.md` | design document |
| `AI_USE.md` | AI-use disclosure and log |
| `evidence/pa2-capture.pcap` | loopback capture of one transfer through the relay |
| `evidence/measurements.csv` | the full measurement sweep for our profile |
| `evidence/throughput.svg` | the plot the sweep produced |
| `evidence/ANALYSIS.md` | our analssis |

---

## Authorship statement

Each of us who signs below is an author of this submission. Except where this
README or `AI_USE.md` says otherwise, we wrote, or rewrote and understand, every
part of it — code, documents and evidence — and each of us can explain any line of
it to the instructor or GTA. Each of us is responsible for its correctness,
including any part a generative AI tool helped us produce. Our use of AI tools is
disclosed in full in `AI_USE.md`. The capture and measurements in `evidence/` come
from our own programs, run by us. _Every member signs on a line of their own;
add a line for each member._

**Signed:** Drew Meketi  **Date:** 12/4/2026
