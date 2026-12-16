# Lab 08 notes

## In class

- POMM arrow direction and the signs that support it
- How I checked the station location match
- CAND's missing comparison date and how the map shows it

## Homework

### D. Fault trace

- What could appear if I plotted all fault rows as one line. There would be a mess, the graph would be unreadable and there would be a lot of zigzaks.
- Two stations near the fault, their signed offsets, and how their directions compare. MIDA and POMM, they are close to eachother but pointed in different directions.

### E. Date arguments

- One error I got from a date test and what caused it
$ python map_offsets.py --before 2004-09-29 --after 2004-09-27
usage: map_offsets.py [-h] [--show-saf] [--output-dir OUTPUT_DIR] [--before BEFORE] [--after AFTER]
map_offsets.py: error: --before must be earlier than --after.
(base) 
It appeared because the after dater is smaller than the before date.

### F. Compare the runs

| Run | Usable offsets | POMM East (mm) | POMM North (mm) | CAND status |
|---|---:|---:|---:|---|
| Standard | 13 | -37.706000 | 10.535000 | comparison unavailable |
| Later | 14 | -50.581000 | 23.194000 | ok |

- Change in POMM's signed offsets and what happened to the arrow length
The arrow was elongated, because delta east and delta north were bigger.
- Which CAND observations explain its status in each run
 We do not have the CAND data for 29.02.2004
- Extra period of motion included in the later comparison
offsets are bigger because the time difference is bigger.