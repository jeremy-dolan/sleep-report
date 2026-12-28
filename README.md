# sleep-report

I don't like it when my computer does things I didn't tell it to do,
particularly if it's not transparent about what it did. MacOS sleep is
especially egregious in this regard: during sleep, modern Macs wake 2–4 times
every hour for maintenance. Dozens of obscure, undocumented processes run
during these "dark wakes" (with the screen off), each with the authority to
block the system from getting back to sleep.

Typically, the result is convenient functionality. But when something goes
wrong--e.g., a hung process, or hours spent awake due to a glitchy USB
peripheral sending phantom input--you'll probably never realize. If things are
in a really bad state, you might at least wake up to a hot-to-the-touch laptop,
clueing you into its insomnia. But even then, good luck figuring out what kept
it churning all night, and why.

`sleep-report` lets your Mac tell how it slept last night: what woke it, what
kept it awake, which processes used significant CPU and network, and what is
blocking sleep right now. When it can, it also tells you what to do about it.

MacOS records all this information, but it's scattered across `powerd`'s log
(`/var/log/powermanagement`), the unified log (`log show`), and an undocumented
powerlog database (`/private/var/db/powerlog/...`). `sleep-report` pieces them
together and offers a coherent picture of what went down.

```
sleep-report                 # pick from recent sessions, or a window, blockers, settings
sleep-report --nights 3      # last three overnight sessions
sleep-report --last 45m      # any window: --last, or --since/--until
sleep-report --sources       # what data it reads, and its limits
sleep-report --blockers      # what is blocking sleep right now
sleep-report --settings      # power settings and what each one does
```

Tested on macOS 26 and 27. Python 3, standard library only, no root needed.
Sleep history goes back about two weeks; see `--sources` for more details.

## Examples

With no options, `sleep-report` lists recent sleep sessions to pick from:

```
% sleep-report
Sleep sessions >1h since Tue 03/10 00:00:
 # start       end         length asleep wakes note
 5 03/10 00:31 03/10 09:25  8h54m    56%    21 ⚠ 5 long dark wakes, 3h35m (5 processes)
 4 03/11 01:42 03/11 10:04  8h21m    99%    28 ⚠ battery drain 3.1%/h
 3 03/13 02:33 03/13 09:10  6h38m     0%     0 ⚠ lid closed, never slept
   03/13 10:21 ↻ started up · macOS 26.3.1 installed
 2 03/13 19:39 03/13 22:39  3h00m    71%    13 ⚠ awake 47m lid closed
 1 03/14 23:16 03/15 08:33  9h17m    90%    34
   + 12 sleeps under 1h, not shown (a)

Report: session # · range 1-3 · list 2,4 · all · w time window
Other:  b sleep blockers now · s power settings · a show short sleeps
Choice [Enter = 1]:
```

<details open>
<summary>Example report: a normal night (Session #1)</summary>

```
── Session 1 ──────────────────────────────────────────────────────────────────────────
Session  Sat 03/14 23:16:30 → Sun 03/15 08:33:01  (9h17m)
Began    sleep command (pid 614)
Ended    lid opened

Time     asleep 8h21m50s (90%) · dark wakes 53m18s (10%) · awake 1m23s (0%)
Battery  on AC at 100%, then battery from 07:25: 100% → 99% over 1h07m42s · 0.9%/h

Timeline     23    00    01    02    03    04    05    06    07    08
  in use     ██                                                       ███
  full wake                                                    ▌
  dark wake    ▐      ▌   ▐██  ▐      ▐█▌     ▐           ▐
  asleep       ▌██████▐███▌  ██▌██████▌ ▐█████▌███████████▌████▐██████

Long dark wakes (> 5 min): 2, 34m in total
    01:17     19m  kept up by corespotlight (whole time)
    03:18     15m  kept up by mediaanalysisd (14m)

Wakes    34 dark wakes, 53m in total
  cause                                          n    time  requested by (top)
  Power Nap maintenance                         17     44m  imageplaygroundd, powerd
  scheduled timer                               16      9m  intelligenceflow, biome
  USB plugged in or unplugged                    1     <1m  — (hardware)
  1 brief full wake, not used (1m in total)
      1×  HID input from "Dell Presence Sensor U3224KZ"

Background work during dark wakes (from power assertions)
  task                                                           runs   awake
  corespotlight.knowledge.journals                                  1     19m
  mediaanalysisd.photos.full                                        1     14m
  biomesyncd.periodic-sync                                          7      7m
  apsd-waitingformessages-push.apple.com                           63      7m
  messages.message-processing.Spotlight.Slow.Phase-2                4      4m
  AddressBook.ScheduledSync                                         9      4m
  proactive.PersonalizationPortrait.DailyMetricsLogging             1      1m
  siri.bg_system_task.daily-speech-maintenance-ranking              1     <1m

CPU time (powerlog covers 98%)         Network (Wi-Fi + wired)
  process                      total     process                           in      out
  corespotlightd                 14m     Firefox                      15.9 MB  26.2 MB
  mediaanalysisd                  9m     security.syspolicy           11.4 MB   5.6 MB
  Firefox                         3m     geod                         10.5 MB   3.5 MB
  photolibraryd                   2m     datausage.dns.multicast       3.9 MB   1.1 MB
  kernel_task                     2m     Google Drive                  1.4 MB   1.2 MB
  airportd                       <1m     homed                         1.9 MB    92 KB
  speechmaintenanced             <1m     Dropbox                       607 KB   1.0 MB
  contactsd                      <1m     apsd                          178 KB   111 KB

Scheduled wakes
  fired in span:    11× intelligenceflow.toolbox.update.fastpass
                     9× imageplaygroundd.defaultEventConsumer
                     5× powerd (CSPNEvaluation)
                     5× biome.prune-expired-events.B
                     2× acmd.alarm
                     1× notificationcenter.dnd
  upcoming:       Sun 03/15 16:55  wake — osanalytics.hardhighengagementtimer
                  Sun 03/15 20:23  wake — calaccessd.travelEngine.periodicRefreshTimer
```

</details>

<details>
<summary>Example report: a USB receiver kept a closed laptop awake (Session #3)</summary>

```
── Session 3 ──────────────────────────────────────────────────────────────────────────
Session  Fri 03/13 02:33:16 → Fri 03/13 09:10:58  (6h38m)
Began    lid closed — did not sleep
Ended    lid opened

⚠  LID CLOSED BUT NEVER SLEPT
   Display cycled off→on 2,328×, every ~10s.
   Each time: HID input from "USB Receiver" (2,328×) → counted as user activity
   → WindowServer held a sleep block (DMGrace) that also stops lid-close sleep → repeat.

Time     asleep 10s (0%) · dark wakes 0s (0%) · awake, lid closed 6h37m32s (100%)
Battery  on AC at 80%, then battery from 07:02: 80% → 68% over 2h08m23s · 5.6%/h

Timeline     02      03      04      05      06      07      08      09
  in use     ████▌                                                    ▐██████
  full wake      ▐████████████████████████████████████████████████████▌
  dark wake
  asleep

Wakes    none

Kept awake by (sleep blockers while awake with the lid closed)
  process       kind              what                                    starts
  WindowServer  user activity     HID input from "USB Receiver"            2,328
  WindowServer  blocks ALL sleep  WindowServer.DMGrace                     2,328
  firefox       keeps display on  video-playing                            1,204
  also held (started earlier):
    apsd: apsd-keepalive-push.apple.com-NonCellular
    coreaudiod: audio stream
    coreaudiod: audio → USB-C Dock Audio
    coreaudiod: audio → USB Speakers
    ... 7 more

CPU time (powerlog covers 100%)        Network (Wi-Fi + wired)
  process                      total     process                           in      out
  Firefox                      2h57m     Firefox                     118.9 MB 410.6 MB
  WindowServer                 1h33m     Claude                       28.8 MB 109.1 MB
  kernel_task                    44m     FeatureAccessAgent           52.8 MB  72.0 MB
  AmbientDisplayAgent            37m     datausage.dns.multicast      18.3 MB   4.2 MB
  UTM                            33m     netbiosd                      7.8 MB   3.8 MB
  airportd                       28m     Dropbox                       3.2 MB   7.5 MB
  notificationcenterui.agent     26m     rapportd                      202 KB   3.3 MB
  iTerm                          17m     usbmuxd                       1.6 MB   1.7 MB

Scheduled wakes
  fired in span:  none
  upcoming:       Sun 03/15 16:55  wake — osanalytics.hardhighengagementtimer
                  Sun 03/15 20:23  wake — calaccessd.travelEngine.periodicRefreshTimer
```

</details>

<details>
<summary>Example report: a night with heavy background tasks (Session #5)</summary>

```
% sleep-report --session 5
Session  Tue 03/10 00:31:51 → Tue 03/10 09:25:54  (8h54m)
Began    sleep command (pid 612)
Ended    keyboard, mouse or trackpad (device not recorded)

Time     asleep 5h01m17s (56%) · dark wakes 3h52m46s (44%)
Battery  on AC (100%)

Timeline     00    01    02    03    04    05    06    07    08    09
  in use     ███▌                                                    ▐███
  dark wake         █  ▐   █     ▌      ███████   ▐██████ ▌ ███████▌▐▌
  asleep        ▐███ ██▌███ █████▐██████       ███▌      █▐█       ▐▌

Long dark wakes (> 5 min): 5, 3h35m in total
  ⚠  3 WAKES OVER 20 MINUTES
    01:13      5m  kept up by XProtect (3m)
    04:30   1h09m  kept up by mlhost (whole time), mediaanalysisd (1h03m)
    06:17   1h02m  kept up by corespotlight (1h00m), mediaanalysisd (36m)
    07:51   1h11m  kept up by Safari (whole time)
    09:18      8m  kept up by Safari (whole time)

Wakes    21 dark wakes, 3h53m in total
  cause                                          n    time  requested by (top)
  Power Nap maintenance                         17   1h41m  imageplaygroundd, acmd
  scheduled timer                                4   2h12m  intelligenceflow

Background work during dark wakes (from power assertions)
  task                                                           runs   awake
  mediaanalysisd.photos.richcaption                                 2   1h39m
  Safari.SafeBrowsing.BrowsingDatabases.Update                      2   1h18m
  mlhost.telemetry.daily                                            2   1h09m
  corespotlight.knowledge                                           1   1h00m
  signpost.signpost_reporter_activity                               1     17m
  spotlightknowledged.pipelines.all.reindex.c                      46     11m
  biomesyncd.periodic-sync                                          8      8m
  apsd-waitingformessages-push.apple.com                           63      7m

CPU time (powerlog covers 100%)        Network (Wi-Fi + wired)
  process                      total     process                           in      out
  corespotlightd                 45m     mobileactivationd           338.4 MB  16.1 MB
  spotlightknowledged            43m     Firefox                      42.8 MB  49.6 MB
  mediaanalysisd                 39m     Claude Duet                   6.8 MB   4.5 MB
  Claude Duet                    22m     Dropbox                       2.1 MB   5.6 MB
  tgondeviceinferenceprovid…     19m     datausage.dns.multicast       3.3 MB   592 KB
  Firefox                        17m     GoogleUpdater                 2.9 MB   119 KB
  kernel_task                    15m     Google Drive                  1.2 MB   982 KB
  photolibraryd                   7m     homed                         1.2 MB    52 KB

Scheduled wakes
  fired in span:    11× imageplaygroundd.defaultEventConsumer
                     4× intelligenceflow.toolbox.update.fastpass
                     2× acmd.alarm
                     2× powerd (CSPNEvaluation)
                     1× calaccessd.travelEngine.periodicRefreshTimer
                     1× notificationcenter.dnd
  upcoming:       Sun 03/15 16:55  wake — osanalytics.hardhighengagementtimer
                  Sun 03/15 20:23  wake — calaccessd.travelEngine.periodicRefreshTimer
```

</details>

## What gets flagged

Besides dark wakes and background tasks, `sleep-report` will flag:

- **Awake with the display off.** The display turned off and nobody used the
  Mac, but it didn't sleep. Ten minutes or more of this counts as not in use,
  so it starts a session of its own, and the report lists the power assertions
  that blocked idle sleep meanwhile. For audio, it names the app when macOS's
  powerlog still covers that time (a few days):

  ```
  Session  Mon 12/21 15:59:07 → Mon 12/21 22:14:16  (6h15m)
  ...
  ⚠  AWAKE 6h15m WITH THE DISPLAY OFF
     The display was off, but the Mac stayed awake. Blocking idle sleep:
       coreaudiod             audio → U3224KB/A (for Firefox)        6h15m
       coreaudiod             audio stream                           6h15m
     ...
     coreaudiod holds these while an app (here, Firefox) keeps audio output
     running, even when nothing audible plays (e.g. a web page with audio).
  ```

- **Woke within a minute of sleeping.** A full wake within 60 seconds of
  sleep, not from the lid or power button, naming the input device when the
  log does. A device that stopped sleep more than once (like this, or by
  sending input as the display turned off, cancelling the sleep) is listed
  under the sessions:

  ```
   ⚠ Pro Controller (game controller) cancelled sleep 15×, last 12/15 00:29
  ```

- **Forced sleep.** macOS put the Mac to sleep because the battery was
  critically low or the Mac was overheating.
- **Turned off while asleep.** The log stops with the Mac asleep and resumes
  at a restart: the battery ran out (the report gives the last reading), it
  lost power, or it crashed.

Restarts are listed among the sessions, with the macOS update or kernel panic
behind them, when known:

```
   12/16 09:36 ↻ started up · macOS 27.3 installed
```

## Sleep blockers right now

`--blockers` (or `b` in the menu) shows what is blocking sleep at this moment,
how long each blocker has been held, and when it lets go. Blockers that exist
only because someone is using the Mac are listed apart, as not counted.

Warnings come first, such as an input device that keeps cancelling sleep (see
the example).

```
% sleep-report --blockers
⚠  PRO CONTROLLER (GAME CONTROLLER) IS KEEPING THE MAC AWAKE
   It is sending input right now, which macOS counts as someone using the Mac, so the Mac
   won't sleep on its own. It also cancelled sleep at 00:28 and 00:29 by sending input just
   as the display turned off: the display came straight back on and the Mac never slept. A
   game controller can send input untouched (its sticks never read perfectly still): unplug
   it before sleeping.

⚠  CAFFEINATE CAN KEEP THE MAC AWAKE WITH THE LID CLOSED
   It blocks all sleep, which closing the lid does not override.

Blockers     3 others right now · closing the lid overrides those that block idle sleep
  process     kind                 held  releases
  caffeinate  blocks ALL sleep       0m  in 20s
      caffeinate command-line tool
  coreaudiod  blocks idle sleep   6h00m  —
      audio → U3224KB/A (for firefox)
  sharingd    blocks idle sleep     <1m  —
      Handoff

Not counted  recent input from "Matias Wired Keyboard" and the display being on: these block
             sleep only while someone is using the Mac
```

## Audio watchdog

An app that leaves audio output running, such as a forgotten web page, keeps
the Mac awake for as long as it's open. `audio-watchdog` puts the Mac to sleep
when the display has been off for 30 minutes and audio is the only thing
blocking sleep. It holds off if anything else blocks sleep (a backup,
`caffeinate`) or an app is using a microphone. It can't tell silence from
music, so it also stops music left playing with the display off.

```
audio-watchdog --install     # check every 5 minutes from now on (a launchd agent)
audio-watchdog --dry-run     # what it would do right now, and why
audio-watchdog --uninstall
```

`--minutes N` changes the wait. Each sleep it causes is logged, with the app, in
`~/Library/Logs/audio-watchdog.log`.

## Settings

`--settings` (or `s` in the menu) lists the power settings, with what each
one does and how it shows up in a report, and marks the ones that can wake the
Mac or keep it awake.

```
% sleep-report --settings
Power settings (pmset -g custom)

These are the settings as they are now. macOS keeps no history of them, so a report on an
earlier session can't tell whether they were different then. ← marks settings that can wake
the Mac or keep it awake.

                        AC (now) Battery
  ...
  powernap              on       on       ← Power Nap: background work during sleep
      While asleep, the Mac wakes briefly without turning on the display (a dark wake) to
      fetch mail and calendar updates and sync iCloud, and when plugged in, to run Time
      Machine backups. In reports these are dark wakes with background work and network
      traffic while asleep. Turning it off cuts that activity but not every dark wake: macOS
      still wakes for some maintenance and scheduled events.
  ...
```
