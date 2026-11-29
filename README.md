# sleep-report

Report macOS sleep and wake activity (dark wakes, wake causes, sleep blockers,
and per-process CPU and network).

```
sleep-report                 # list recent sleep sessions and pick one
sleep-report --nights 3      # last three overnight sessions
sleep-report --last 45m      # any window: --last, or --since/--until
sleep-report --sources       # what data it reads, and its limits
```

Python 3, standard library only, no root needed. Data comes from `pmset`, the
unified log, and the powerlog database, so history goes back about a week.
