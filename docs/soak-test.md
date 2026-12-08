# Multi-day scheduling soak test

A 15-day live test of the controller's scheduling with the water supply off,
run in November and December 2026. It checked that the controller starts runs
on the right days, holds a complex schedule, and recovers from power loss
during and between runs. This page records the method and the findings. Site
details (addresses, call schedules, notification topics) are kept out of the
repo on purpose.

## Method

- **Independent oracle.** A script on a separate host read the controller's
  status, schedules, config and logs at 06:55, computed from the schedule
  what should have run that day (weekday names, `EO`/`OD` parity, `NONE`), and
  posted a verdict at 07:00. A second, read-only review by a headless Claude
  session gave an independent opinion at 07:10.
- **One trigger per day.** The controller fires once per local date and has no
  reset or clock-set API, so each day tested one scenario. Settings changes
  between days were made by timed API calls.
- **Power cuts.** The network switch that powers the controller over PoE was
  plugged into a smart plug running ESPHome with timed-cut buttons. A guard
  script checked the date, that the controller was in the state the cut needed,
  and that nobody was on call before pressing a button. All cuts finished
  before 04:00.
- **Quiet hours.** Notifications between midnight and 07:00 were held until
  the morning report.

## Scenarios

| Day | Scenario |
|---|---|
| 1-5 | Baseline: weekday rules, even/odd days, a zone duration change, start-time changes |
| 6, 15 | Cut before the start time, power back inside the 60 minute window: run starts late |
| 7 | Scheduler disabled: nothing starts, the log says why |
| 8 | 3 minute cut during a zone: run resumes on time with the remaining zone time |
| 9 | Log server stopped 04:00-06:30: the 05:00 run still happens |
| 10 | 70 minute cut during a zone: run skipped, nothing starts after the reboot |
| 11 | Active schedule with nothing to run: day used up, no bus frames |
| 12 | Manual 10 minute run started three minutes before the scheduled run: scheduled zones queue behind it |
| 13 | Start time moved to 20:00, then to 13:50 after the day: window passes, no scheduled zone starts |
| 14 | Baseline after a window miss |

## Findings

- The controller did what the plan expected on every scenario. Over 16 days
  there were no dropped bus frames, no lost log lines and no failed boots, and
  the free-heap minimum stayed flat at about 8.6 MB.
- After power returns the clock is valid in about 38 seconds, and a run waiting
  for the start window begins within seconds of that.
- After a skipped recovery the zone that was running when power failed kept
  the status `running`. It now reads `interrupted` like the zones behind it.
- `recovery.result` and `late_seconds` describe the last boot and persist until
  the next one. `late_seconds` is left out when it is 0.
- A manual run in progress at the start time does not block the scheduled run.
  Its zones queue behind the manual run.
- Only the local router's time service answered the reachability probe; two
  internet time servers did not, though the clock stayed synchronised.

## Test-rig lessons

- An ESPHome device that loses WiFi for a long time can reboot itself on its
  connection watchdog, which ended a planned 16 minute cut after about 7
  minutes. Setting `reboot_timeout: 0s` on `wifi` and `api` fixed it. Test long
  cuts with the real duration before relying on them.
- Plug buttons need a POST with an empty body.
- Verdict scripts written against test fixtures missed four real-data
  mismatches (log time format, an omitted zero field, a field that persists
  across days, and a misleading skip-day summary). Check an oracle against real
  snapshots before the first scenario that uses each field.

## Not covered

Real water and valve behaviour, daylight saving transitions, cuts during other
zones, Hunter bus failures, and a controller crash with a valve open.
