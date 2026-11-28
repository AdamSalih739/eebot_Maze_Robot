# COE538 eebot Maze Guidance Robot

Assembly program for the eebot mobile robot (HCS12 / 9S12C32) that follows a line through a maze, learns the correct branch at each junction by trial and error, and retraces its path back to the start.

**Course:** COE538 Microprocessor Systems, Toronto Metropolitan University
**Author:** Adam Salih

## Overview

The robot starts at the maze entrance facing East and tracks the guide line through the S-turns. At each junction it chooses a branch. If the branch ends in a dead end, the front bumper triggers, and the robot backs up, turns 180°, returns to the junction and takes the other branch. When the operator taps the rear bumper at the forward destination, the robot reverses and retraces the maze using the decisions it learned, without hitting any dead ends.

## Features

- Bang-bang line following using the E-F differential sensor pair
- Junction detection from sensors B, C and D, debounced over two scans
- Dead-end recovery (front bumper, back up, 180° turn, re-decide at the junction)
- Heading tracking (N/E/S/W) and a per-junction decision table
- Random choice between branches during exploration (no presolving)
- Reverse retrace triggered by the rear bumper
- LCD instrumentation: battery voltage, E-F reading, state, heading, junction number, mode

## Hardware

- eebot robot with six-sensor guider (A, B, C, D, E-F)
- HCS12 (9S12C32) board with 2x16 LCD
- Front and rear bumper switches
- Red/black line on a contrasting floor

| Function | Pin |
|---|---|
| Port motor direction | PORTA bit 0 (0 = forward) |
| Starboard motor direction | PORTA bit 1 (0 = forward) |
| Guider sensor select | PORTA bits 2-4 |
| Guider LED enable | PORTA bit 5 |
| Motor enables | PTT bits 4 and 5 |
| Front bumper | PORTAD0 bit 2 (active low) |
| Rear bumper | PORTAD0 bit 3 (active low) |

## Software structure

The program is a state machine called from a short main loop:

| State | Purpose |
|---|---|
| `START` / `ALL_STP` | Wait for the operator to press and release the front bumper |
| `FOLLOW` | Follow the line and watch for junctions, bumpers and line loss |
| `ADVANCE` | Drive forward to centre the wheels over the junction while logging the available arms |
| `TURN` | Pivot 90° or 180° until sensor C finds the line |
| `BACKUP` | Back away from a dead-end block, then U-turn |
| `DEST_WT` | Line ended; wait for the rear bumper tap |

### Learning algorithm

- Headings are coded N=0, E=1, S=2, W=3, so a right turn adds 1, a left turn adds 3, and the result is taken modulo 4.
- `HDG_LIST[k]` stores the heading chosen at junction *k* (entry 0 is the starting heading, East).
- At a new junction the robot picks randomly among the available arms. After a dead end it returns to the same junction, ignores the arm leading back toward the start, and overwrites the table entry with the other branch.
- In reverse mode, the exit direction at junction *k* is the opposite of `HDG_LIST[k-1]`, so the table is replayed backwards.

## Build and run

1. Open CodeWarrior and create an absolute-assembly HCS12 (9S12C32) project.
2. Add `src/guidance.asm`.
3. Build, load onto the board, reset and run.
4. Place the robot at the start and press and then release the front bumper.
5. At the forward destination, tap the rear bumper to start the return trip.

## Calibration (per robot)

Every eebot's sensors read slightly differently. Edit the equates at the top of `guidance.asm`:

- `THRESH_A` to `THRESH_D`: midpoint between your light and dark readings for each sensor
- `LINE_HI` / `LINE_LO`: dead-band around your measured E-F centre value
- `ADV_TICKS`, `BACK_TICKS`, `TURN90_MIN`, `TURN180_MIN`: timing for your robot's speed (1 tick is about 43 ms)
- `PORT_EN` / `STBD_EN`: confirm which PTT bit drives which motor

## Repository layout

```
.
├── README.md
├── .gitignore
├── src/
│   └── guidance.asm
└── docs/
    └── lab-report.docx
```

## Status

- [ ] Sensor calibration
- [ ] Line following and S-turns
- [ ] Junction detection
- [ ] Dead-end recovery
- [ ] Reverse retrace

_Tick each item only after it has been demonstrated on the robot._
