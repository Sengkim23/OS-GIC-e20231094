# Lab 5 — Threads and Completion: Individual Report

- **Student name/ID:** LY SENGKIM / e20231094
- **Ubuntu username and environment:** gic-ly-sengkim / Ubuntu on i4gic-os
- **My values (`oslab values lab5`):** id_a = 2, id_b = 8, steps_a = 5, steps_b = 5
- **Files:** `two_workers.c`, `evidence/normal.txt`, `evidence/changed.txt`

## What I Did

| Step | My line or command | What it printed |
|---|---|---|
| The program before I added any join | Created workers using `pthread_create()` but did not wait for both workers to finish | Main could continue before workers completed |
| The join of worker A and the test of its return code | `if (pthread_join(ta, NULL) != 0)` | Waits for worker A and checks the return code |
| The join of worker B and the test of its return code | `if (pthread_join(tb, NULL) != 0)` | Waits for worker B and checks the return code |
| The report line, and where it is in the program | `printf("A result=%d B result=%d\n", a.result, b.result);` after both joins | `A result=10 B result=40` |
| The changed case (A 0 steps, B 1 step): my prediction and the result | Changed the jobs to `struct job a = {2, 0, 0}, b = {8, 1, 0};` | `A result=0 B result=8` |

## Explanation

It is safe for main to read `a.result` after the join because `pthread_join()` waits until worker A finishes its work. The 20 ms delay is not a lock because it only pauses a worker and does not prevent another thread from accessing shared data. If both workers updated one shared field, they could cause a race condition and a lost update. In `threads/trace.csv`, both workers read the initial value 0, then each adds 1 and writes 1. The final value becomes 1 instead of 2.

## What My Tests Do Not Prove

Even if the program prints the correct result three times, it does not prove that the program is free from race conditions. Thread scheduling can change, so another execution may produce a different result.

## Plus / Challenge

**Plus:** I removed only Worker B's join and ran the program three times.

- Run 1: B result = 40
- Run 2: B result = 40
- Run 3: B result = 40

Main printed 40 in all three runs because Worker B completed its work before main read `b.result`. However, without joining Worker B, this result is not guaranteed.

**Challenge:** The final shared value is 1, not 2. Both workers read 0. Worker A writes 1, and then Worker B writes 1 using its old value. Line 5 (`B,write`) overwrites Worker A's update. This is a lost update.

## AI Note (optional)

An AI tool suggested removing Worker B's join to test whether main could read the result before the worker finished. I checked this suggestion by compiling the copied program and running it three times. All three runs printed 40 for Worker B. This showed that passing tests do not prove that a program is free from race conditions.
