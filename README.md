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

## Example

A night when a USB receiver kept a closed laptop awake:

```
% sleep-report
Sessions since Sun 03/08 00:27:
   #  start           end              duration  asleep  wakes  note
   1  Sat 03/14 11:42 Sat 03/14 22:41    10h58m     99%     46
   2  Sat 03/14 00:41 Sat 03/14 08:50     8h08m    100%     25
   3  Fri 03/13 19:39 Fri 03/13 22:39     3h00m     95%     13
   4  Fri 03/13 10:36 Fri 03/13 14:45     4h09m     99%     12
   5  Fri 03/13 02:33 Fri 03/13 09:10     6h37m      0%      0  ⚠ lid closed, never slept, display cycled 2,328×
   6  Thu 03/12 19:43 Thu 03/12 23:01     3h18m      4%     36  ⚠ 4 long dark wakes
   7  Thu 03/12 00:19 Thu 03/12 11:26    11h06m     99%     42
   8  Wed 03/11 01:42 Wed 03/11 10:04     8h21m     99%     28
Report on which? [1]  (e.g. 2 · 1-3 · 2,4 · all) 5

Session  Fri 03/13 02:33:16 → Fri 03/13 09:10:58  (6h37m)
Began    lid closed — did not sleep
Ended    lid opened

⚠  LID CLOSED BUT NEVER SLEPT
   Display cycled off→on 2,328×, every ~10s.
   Each time: HID input from "USB Receiver" (2,328×) → counted as user activity
   → WindowServer held a sleep block (DMGrace) that also stops lid-close sleep → repeat.

Time     asleep 10s (0%) · dark wakes 0s (0%) · awake, lid closed 6h37m (100%)
Battery  80% → 80%, on AC, then battery from 09:10 (under 1h on battery: drain not measured)

Timeline 02    03    04    05    06    07    08    09
         ████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓█████
         · asleep  ▃ up briefly  ▅ up most of the cell  ▓ awake, lid closed  █ in use

Wakes    none

Kept awake by (sleep blockers while awake with the lid closed)
  process       kind               what                                     starts
  firefox       keeps display on   video-playing                             3,011
  WindowServer  user activity      HID input from "USB Receiver"             2,328
  WindowServer  blocks ALL sleep   WindowServer.DMGrace                      2,328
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

Settings (pmset -g custom)
                        AC       Battery
  sleep                 1        1          system idle sleep, minutes (0 = never)
  displaysleep          10       3          display sleep, minutes
  disksleep             10       10         disk sleep, minutes
  powernap              on       on       ← dark wakes may run background work + network
  womp                  off      off        wake for network access
  tcpkeepalive          off      off        keep network connections alive while asleep
  networkoversleep      off      off        network stays up during sleep
  ttyskeepawake         on       on       ← open terminal/SSH sessions block idle sleep
  standby               on       on         allow standby (deeper sleep) after a delay
  hibernatemode         3        3          3 = RAM stays powered + safety image on disk
  powermode             0        1          energy mode (0 auto/1 low/2 high)
  Bluetooth wake        ?        ?          not readable without root; Bluetooth-caused wakes in span: 0
```
