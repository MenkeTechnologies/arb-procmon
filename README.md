# procmon

A live `arb` TUI dashboard of the top processes by CPU usage.

## What it shows

A two-column table (`CPU%`, `COMMAND`) of the busiest processes, sorted by CPU
percentage descending, capped at the top 20 rows.

## How it works

The package is self-sourcing — nothing needs to be piped in. It re-runs

```
ps -A -o pcpu=,comm=
```

every 2 seconds and feeds each run's output into the stream. The `pcpu=` and
`comm=` field specifiers (with the trailing `=`) suppress the column header on
both macOS and Linux, so every emitted line is a data row of the form
`  <cpu%>  <command>`.

The query pipeline drops any blank lines, sorts numerically in reverse on the
leading CPU column, and keeps the first 20 rows:

```
source .procs { in; nonempty; sort -n -r; take 20 }
```

## Run it

```sh
arb procmon.arb          # terminal (ratatui) dashboard
arb -t web procmon.arb   # served browser dashboard
```

## Portability

Uses only `ps -A -o pcpu=,comm=`, which is supported on macOS and Linux, so the
dashboard works unchanged on both.
