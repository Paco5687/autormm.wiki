# Scripts & Scheduling

Store reusable scripts on the hub and run them on any host **on demand** or on a
**cron schedule**. Every run is recorded with its output and exit code.

> Requires the hub's history database (on by default; set with `--db`).

## From the dashboard (📜 Scripts)

1. Click **📜 Scripts** in the top bar.
2. **New script** → give it a name, pick a shell (`sh`, `bash`, `powershell`,
   `cmd`, or default), and paste the script body. **Save**.
3. **Run** it: pick a host from the dropdown and click **Run** — the output
   appears inline.
4. **Schedule** it: enter a cron expression and click **Schedule on host**.
5. Browse **Schedules** and **Recent runs** at the bottom of the panel.

## From the CLI

```bash
# create a script (body from stdin or a file)
echo 'apt list --upgradable' | autormm-client script add --name upgrades --shell bash

autormm-client script run upgrades <host>            # run now, prints output
autormm-client script schedule upgrades <host> '0 6 * * *'   # daily at 06:00
autormm-client script runs --host <host>             # run history
autormm-client script list          # all scripts
autormm-client script schedules     # all schedules
autormm-client script rm <script>   # delete a script
autormm-client script unschedule <id>
```

## Cron format

Standard 5-field cron (`minute hour day-of-month month day-of-week`), evaluated
with **one-minute granularity**:

| Expression | Runs |
|------------|------|
| `* * * * *` | every minute |
| `*/15 * * * *` | every 15 minutes |
| `0 6 * * *` | every day at 06:00 |
| `0 3 * * 0` | Sundays at 03:00 |

## Security & auditing

Scripts run as the agent's user, gated by the admin token. Each execution —
manual or scheduled — is logged on the hub as an `AUDIT script` line with the
script name, host, source, and exit code. Disable execution on a host with
`--allow-exec=false`.

## Running one script across many hosts

The host picker beside **Run** offers group selectors — all online hosts, every
host of one OS, everything carrying a tag — as well as individual machines. The
hub expands the selector when the run starts, so a host enrolled after the
script was written is included without editing anything.

Each targeted host gets **its own run record**, and the output pane reports them
per host with failures first and a `succeeded/total` count at the top. Schedules
accept the same selectors, which is how "patch every Linux box at 3am" is one
entry rather than one per machine.

## The script library

**Library** in the Scripts dialog offers ready-made scripts for the jobs an RMM
is mostly used for: what is eating the disk, what failed to start, is anything
waiting on a reboot, what crashed in the last day. Entries for platforms present
in your fleet are listed first.

Picking one **fills the editor and nothing else** — it is not saved and not run.
Read it, edit it, then save it and choose a target like any other script. The
few entries that change something rather than only reporting are marked
"changes the host".

## Reading the run history

**Recent runs** names the host rather than its agent id, and a run against a
selector says so ("tagged \"server\"") rather than showing the one machine that
happened to be first. Exit status shows as `ok` or `exit N` in green or red, so
a failed run is visible without reading the column.
