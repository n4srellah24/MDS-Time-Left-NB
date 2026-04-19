# MDS Time Left Custom

Modified version of original `MDS Time Left` add-on by Carlos Duarte.

Original source:
- https://github.com/cjdduarte/MDS_Time_Left

## Why this add-on exists

This version made for users who mainly want to see tomorrow's card count without depending on `Review Heatmap`.

For some users, `Review Heatmap` useful. For others, streak-focused feedback can become distraction or unhealthy pressure. This add-on aims to keep useful scheduling info only:
- current counts
- tomorrow's count
- cards-per-minute

It intentionally does **not** show estimated time left. That number tends to be inaccurate enough to mislead more than help.

## Before / After

| Original add-on | Modified version |
| --- | --- |
| ![Original MDS Time Left add-on UI](assets/image_1.png) | ![Modified MDS Time Left custom UI](assets/image_2.png) |

Left: original `MDS Time Left` behavior. Right: this modified version focused on current counts, tomorrow's count, and cards-per-minute.

## What each stat means

- `New`: number of new cards.
- `Learn`: number of cards currently in learning.
- `Due`: number of due review cards.
- `Reviews`: `Learn + Due`.
- `Total`: `New + Learn + Due`.
- `Tomorrow`: cards scheduled for tomorrow only.

## Credit

- Original add-on: Carlos Duarte
- Based on earlier work by Dmitry Mikheev and calumks
- License: GNU AGPL v3 or later
