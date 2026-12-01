# Zephyr Training Environment

Welcome to the Zephyr RTOS training! This repository includes a ready-to-use
development environment based on Zephyr **4.4.0**, which you can set up in one of
three ways:

---

## Manual Zephyr Setup

Follow the following guide:
- [Getting Started Guide](https://docs.zephyrproject.org/4.4.0/develop/getting_started/index.html#).

Make sure to select appropriate OS and to perform all steps till
[Build the Blinky Sample](https://docs.zephyrproject.org/4.4.0/develop/getting_started/index.html#build-the-blinky-sample).


---

# L6 Homework: Runtime Investigation

## Response time guarantee

Each control event is stamped when the timer ISR queues it (`event_ready`, trace
event emitted in `event_timer_expiry`). The control thread must **start** processing
it within **10 ms** of that stamp (`DEADLINE_MS 10`). Start latency is measured
in `control_fn` as `k_uptime_get_32() - event.ready_ms` right after
`k_msgq_get()` returns, and emitted as the `Control_done` trace event
(`arg0` = sequence, `arg1` = latency in ms). Any latency above 10 ms increments
`deadline_misses` and logs a rate-limited warning.

## Results

| Build | Priorities (control / maintenance) | Events | Deadline misses | Max latency |
|---|---|---|---|---|
| Original | 7 / 4 | 33 | **33** | 40 ms |
| Fixed | 4 / 7 | 26 | **0** | 0 ms |

Raw data: `results/latency_summary.txt`. CTF captures: `data/before/` and
`data/after/` (decode with `babeltrace2 data/before`). Relevant scheduler events
for sequence 1: `results/before_excerpt.txt` and `results/after_excerpt.txt`.

## Root cause

Every timer expiry makes **both** threads ready at the same instant: `control`
(message queue) and `maintenance` (semaphore). In Zephyr a **lower number means
higher priority**. In the original build maintenance had priority 4 and control
priority 7, so when the ISR returned the scheduler picked `maintenance`, which
runs `k_busy_wait(45000)` without ever blocking or yielding.

In `results/before_excerpt.txt` (seq 1):1`event_ready` at 00.760 → `control` becomes
ready but `thread_switched_in` is **maintenance** → `busy_wait_enter 45000 us` →
`busy_wait_exit` at 00.805 → only then `thread_switched_in` **control** and
`Control_done` with latency 40 ms (45 ms of work seen on a 10 ms tick). Control was
ready the whole time but could not run because a higher-priority thread was
occupying the CPU.

## Kernel shell inspection

Captured with `kernel thread list` on the original build (control 7 / maintenance 4),
with the shell thread temporarily raised to priority 2 so it can preempt the busy
`maintenance` thread. Raw output: `results/shell_before.txt`.

| Thread | Priority | State | Meaning |
|---|---|---|---|
| `shell_uart` | 2 | running (`*`) | Highest priority, so it preempts everything to print this snapshot. |
| `maintenance` | 4 | `queued` (ready) | Woke on the semaphore and is spinning in `k_busy_wait(45000)`. It never blocks, so it keeps the CPU against anything below priority 4. |
| `control` | 7 | `queued` (ready) | Its event is already in the message queue, so it is **not** `pending`. It is ready but never gets the CPU, because 4 beats 7 (lower number = higher priority). |
| `logging` | 14 | `pending` | Idle, waiting for log messages. |
| `idle` | 15 | (empty) | Lowest priority, not scheduled while others are ready. |

`control` being `queued` instead of `pending` is the evidence: the data has arrived and
the thread is runnable, so the 40 ms latency is CPU time held by a higher-priority
thread, not a missing event. With the fix (control 4 / maintenance 7), `control`
preempts `maintenance` and does not stay `queued` behind it.

## Kernel thread list
❯ Scheduler: 0 since last call
  Threads:
   0x8065600 maintenance
          options: 0x0, priority: 4 timeout: 0
          state: queued, entry: 0x80497a2
          stack size 2048, unused 2024, usage 24 / 2048 (1 %)

   0x80656c0 control
          options: 0x0, priority: 7 timeout: 0
          state: queued, entry: 0x80497c8
          stack size 2048, unused 2024, usage 24 / 2048 (1 %)

  *0x8066060 shell_uart
          options: 0x0, priority: 2 timeout: 0
          state: queued, entry: 0x805292a
          stack size 2048, unused 2024, usage 24 / 2048 (1 %)

   0x8065780 logging
          options: 0x0, priority: 14 timeout: 0
          state: pending, entry: 0x804c865
          stack size 768, unused 744, usage 24 / 768 (3 %)

   0x8066960 idle
          options: 0x1, priority: 15 timeout: 0
          state: , entry: 0x80565b3
          stack size 256, unused 232, usage 24 / 256 (9 %)

## Solution

With `CONTROL_PRIORITY 4` and `MAINTENANCE_PRIORITY 7`, control outranks
maintenance. When both become ready the scheduler runs control first, and if
maintenance is already running it is **preempted** the moment control becomes
ready. In `results/after_excerpt.txt` the first `thread_switched_in` after
`event_ready` is `control`, `Control_done` reports latency 0 ms, and maintenance
only runs afterwards on the remaining CPU time. Maintenance still completes its
work (it has no short deadline); it is just no longer able to delay control.


## Outputs - Before
*** Booting Zephyr OS build v4.5.0-5218-ge53873cbd0ef ***
[00:00:00.000,000] <inf> homework: === L6 Homework: Runtime Investigation ===
[00:00:00.000,000] <inf> homework: Control work must start within 10 ms
[00:00:00.000,000] <inf> homework: Inspect, measure, trace, explain, and correct the delay
[00:00:00.555,000] <wrn> homework: [CONTROL] deadline_miss count=1 seq=0 latency=40ms
[00:00:00.555,000] <inf> homework: [CONTROL] processed seq=0
[00:00:00.805,000] <inf> homework: [CONTROL] processed seq=1
[00:00:01.055,000] <inf> homework: [CONTROL] processed seq=2
[00:00:01.305,000] <inf> homework: [CONTROL] processed seq=3
[00:00:01.555,000] <wrn> homework: Skipped 3 messages
[00:00:01.555,000] <wrn> homework: [CONTROL] deadline_miss count=5 seq=4 latency=40ms
[00:00:01.555,000] <inf> homework: [CONTROL] processed seq=4
[00:00:01.805,000] <inf> homework: [CONTROL] processed seq=5
[00:00:02.055,000] <inf> homework: [CONTROL] processed seq=6
[00:00:02.305,000] <inf> homework: [CONTROL] processed seq=7
[00:00:02.555,000] <wrn> homework: Skipped 3 messages
[00:00:02.555,000] <wrn> homework: [CONTROL] deadline_miss count=9 seq=8 latency=40ms
[00:00:02.555,000] <inf> homework: [CONTROL] processed seq=8
[00:00:02.805,000] <inf> homework: [CONTROL] processed seq=9
[00:00:03.055,000] <inf> homework: [CONTROL] processed seq=10
[00:00:03.305,000] <inf> homework: [CONTROL] processed seq=11
[00:00:03.555,000] <wrn> homework: Skipped 3 messages
[00:00:03.555,000] <wrn> homework: [CONTROL] deadline_miss count=13 seq=12 latency=40ms
[00:00:03.555,000] <inf> homework: [CONTROL] processed seq=12
[00:00:03.805,000] <inf> homework: [CONTROL] processed seq=13
[00:00:04.055,000] <inf> homework: [CONTROL] processed seq=14

## Outputs - After
*** Booting Zephyr OS build v4.5.0-5218-ge53873cbd0ef ***
[00:00:00.000,000] <inf> homework: === L6 Homework: Runtime Investigation ===
[00:00:00.000,000] <inf> homework: Control work must start within 10 ms
[00:00:00.000,000] <inf> homework: Inspect, measure, trace, explain, and correct the delay
[00:00:00.510,000] <inf> homework: [CONTROL] event_done seq=0 latency=0ms
[00:00:00.510,000] <inf> homework: [CONTROL] processed seq=0
[00:00:00.760,000] <inf> homework: [CONTROL] event_done seq=1 latency=0ms
[00:00:00.760,000] <inf> homework: [CONTROL] processed seq=1
[00:00:01.010,000] <inf> homework: [CONTROL] event_done seq=2 latency=0ms
[00:00:01.010,000] <inf> homework: [CONTROL] processed seq=2
[00:00:01.260,000] <inf> homework: [CONTROL] event_done seq=3 latency=0ms
[00:00:01.260,000] <inf> homework: [CONTROL] processed seq=3
[00:00:01.510,000] <inf> homework: [CONTROL] event_done seq=4 latency=0ms
[00:00:01.510,000] <inf> homework: [CONTROL] processed seq=4
[00:00:01.760,000] <inf> homework: [CONTROL] event_done seq=5 latency=0ms
[00:00:01.760,000] <inf> homework: [CONTROL] processed seq=5
[00:00:02.010,000] <inf> homework: [CONTROL] event_done seq=6 latency=0ms
[00:00:02.010,000] <inf> homework: [CONTROL] processed seq=6
[00:00:02.260,000] <inf> homework: [CONTROL] event_done seq=7 latency=0ms
[00:00:02.260,000] <inf> homework: [CONTROL] processed seq=7
[00:00:02.510,000] <inf> homework: [CONTROL] event_done seq=8 latency=0ms
[00:00:02.510,000] <inf> homework: [CONTROL] processed seq=8
[00:00:02.760,000] <inf> homework: [CONTROL] event_done seq=9 latency=0ms
[00:00:02.760,000] <inf> homework: [CONTROL] processed seq=9
[00:00:03.010,000] <inf> homework: [CONTROL] event_done seq=10 latency=0ms
[00:00:03.010,000] <inf> homework: [CONTROL] processed seq=10
[00:00:03.260,000] <inf> homework: [CONTROL] event_done seq=11 latency=0ms
[00:00:03.260,000] <inf> homework: [CONTROL] processed seq=11
[00:00:03.510,000] <inf> homework: [CONTROL] event_done seq=12 latency=0ms
[00:00:03.510,000] <inf> homework: [CONTROL] processed seq=12
[00:00:03.760,000] <inf> homework: [CONTROL] event_done seq=13 latency=0ms
[00:00:03.760,000] <inf> homework: [CONTROL] processed seq=13
[00:00:04.010,000] <inf> homework: [CONTROL] event_done seq=14 latency=0ms
[00:00:04.010,000] <inf> homework: [CONTROL] processed seq=14
