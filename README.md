# Traffic Light Controller Using Logic ICs

A traffic light controller built entirely from discrete ICs, with no microcontroller or programmable device (April 2025).

## Overview Diagram

![Traffic Light Controller Using Logic ICs overview diagram](docs/overview.png)

## Components

- 555 timer as the clock source
- 74190 BCD counters
- Logic gates
- 7448 BCD to seven-segment decoder
- Seven-segment displays and LEDs

## Timing Cycle

| Light | Duration |
|---|---|
| Green | 30 seconds |
| Yellow | 2 seconds |
| Red | 30 seconds |

## Operation

The 555 timer clocks the counters. Logic gates decode the count to select the active light, and the decoder drives the displays. The cycle repeats continuously.
