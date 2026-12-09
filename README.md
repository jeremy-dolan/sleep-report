# sleep-report

Report macOS sleep and wake activity (dark wakes, wake causes, sleep blockers,
and per-process CPU and network).

```
sleep-report                 # menu: sessions, blockers right now, or settings
sleep-report --nights 3      # last three overnight sessions
sleep-report --last 45m      # any window: --last, or --since/--until
sleep-report --sources       # what data it reads, and its limits
sleep-report --blockers      # what is blocking sleep right now
sleep-report --settings      # power settings and what each one does
```

Python 3, standard library only, no root needed. Data comes from `pmset`, the
unified log, and the powerlog database, so history goes back about a week.

## Example

A night when a USB receiver kept a closed laptop awake:

```
% sleep-report
sleep-report
  Enter  report on recent sleep sessions
  b      sleep blockers right now
  s      power settings
  q      quit
Choice [Enter]:

Sessions since Sun 03/08 00:27:
   #  start           end              duration  asleep  wakes  note
   1  Sat 03/14 11:42 Sat 03/14 22:41    10h58m     99%     46
   2  Sat 03/14 00:41 Sat 03/14 08:50     8h08m    100%     25
   3  Fri 03/13 19:39 Fri 03/13 22:39     3h00m     71%     13  ⚠ awake 47m lid closed
   4  Fri 03/13 10:36 Fri 03/13 14:45     4h09m     99%     12
   5  Fri 03/13 02:33 Fri 03/13 09:10     6h37m      0%      0  ⚠ lid closed, never slept, display cycled 2,328×
   6  Thu 03/12 19:43 Thu 03/12 23:01     3h18m      4%     36  ⚠ 4 long dark wakes
   7  Thu 03/12 00:19 Thu 03/12 11:26    11h06m     99%     42
   8  Wed 03/11 01:42 Wed 03/11 10:04     8h21m     99%     28  ⚠ battery drain 3.1%/h
Report on which? [1]  (e.g. 2 · 1-3 · 2,4 · all) 5

Session  Fri 03/13 02:33:16 → Fri 03/13 09:10:58  (6h37m)
Began    lid closed — did not sleep
Ended    lid opened

⚠  LID CLOSED BUT NEVER SLEPT
   Display cycled off→on 2,328×, every ~10s.
   Each time: HID input from "USB Receiver" (2,328×) → counted as user activity
   → WindowServer held a sleep block (DMGrace) that also stops lid-close sleep → repeat.

Time     asleep 10s (0%) · dark wakes 0s (0%) · awake, lid closed 6h37m (100%)
Battery  on AC at 80%, then battery from 07:02: 80% → 68% over 2h08m · 5.6%/h

Timeline 02    03    04    05    06    07    08    09
         ████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓█████
         · asleep  ▃ up briefly  ▅ up most of the cell  ▓ awake, lid closed  █ in use

Wakes    none

Kept awake by (sleep blockers while awake with the lid closed)
  process       kind               what                                     starts
  WindowServer  user activity      HID input from "USB Receiver"             2,328
  WindowServer  blocks ALL sleep   WindowServer.DMGrace                      2,328
  firefox       keeps display on   video-playing                             1,204
  also held (started earlier):
    AddressBookSourceSync: Address Book Source Sync
    Claude: Electron
    apsd: apsd-keepalive-push.apple.com-NonCellular
    coreaudiod: audio stream
    coreaudiod: audio → USB-C Dock Audio
    coreaudiod: audio → USB Speakers
    … 7 more

CPU (minutes; powerlog covers 100% of this span)
  process                          total   asleep*
  Firefox                          177.1        0%
  WindowServer                      93.4        0%
  kernel_task                       43.6        0%
  AmbientDisplayAgent               36.5        0%
  UTM                               32.9        0%
  airportd                          28.2        0%
  notificationcenterui.agent        25.9        0%
  iTerm2                            17.4        0%

Network (Wi-Fi + wired)
  process                               in       out   asleep*
  Firefox                         118.9 MB  410.6 MB        0%
  Claude                           28.8 MB  109.1 MB        0%
  FeatureAccessAgent               52.8 MB   72.0 MB        0%
  datausage.dns.multicast          18.3 MB    4.2 MB        0%
  netbiosd                          7.8 MB    3.8 MB        0%
  Dropbox                           3.2 MB    7.5 MB        0%
  rapportd                          202 KB    3.3 MB        0%
  usbmuxd                           1.6 MB    1.7 MB        0%
  * share used while asleep (sleep + dark wakes); approximate, since
    powerlog buckets are ~30 min while the Mac sleeps

Sleep depth  n/a (no wakes from sleep in this span)

Scheduled wakes
  fired in span:  none
  upcoming:       Sun 03/15 06:36  wake — calaccessd.travelEngine.periodicRefreshTimer
                  Sun 03/15 11:42  wake — acmd.alarm

Settings powernap on · ttyskeepawake on  (see sleep-report --settings)
```

## Sleep blockers right now

`--blockers` (or `b` in the menu) shows what is blocking sleep at this moment,
how long each blocker has been held, and when it lets go. It leaves out
blockers that exist only because someone is using the Mac, and says so at the
bottom.

```
% sleep-report --blockers
Sleep blockers right now (pmset -g assertions)

  process        kind               what                                     held  releases
  caffeinate     blocks ALL sleep   caffeinate command-line tool               0s  in 8s
  caffeinate     blocks idle sleep  caffeinate command-line tool            2m29s  in 2m31s

⚠ caffeinate can keep the Mac awake even with the lid closed.
  Closing the lid overrides the others.

Not shown: the display being on and recent input from "Apple Internal Keyboard / Trackpad".
These block sleep only while someone is using the Mac.
```

## Settings

The report names only settings that can wake the Mac or keep it awake.
`--settings` (or `s` in the menu) lists all of them, with what each one does
and how it shows up in a report. These are the current values: macOS keeps no
history, so a report on an older session shows today's settings.

```
% sleep-report --settings
Power settings (pmset -g custom)

These are the settings as they are now. macOS keeps no history of them, so a report on an
earlier session can't tell whether they were different then. ← marks settings that can wake
the Mac or keep it awake; reports list those on their Settings line.

                        AC (now) Battery
  …
  powernap              on       on       ← Power Nap: background work during sleep
      While asleep, the Mac wakes briefly without turning on the display (a dark wake) to
      fetch mail and calendar updates and sync iCloud, and when plugged in, to run Time
      Machine backups. In reports these are dark wakes with background work and network
      traffic while asleep. Turning it off cuts that activity but not every dark wake: macOS
      still wakes for some maintenance and scheduled events.
  …
```
