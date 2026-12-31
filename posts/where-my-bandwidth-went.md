# Where my bandwidth went

Another cautionary tale. My home internet got so bad this week that a video call wouldn't hold, and most of the reason turned out to be my own machines, quietly pulling and pushing data around the clock.

## What I found

On December 17 my upload was down to about 0.42 Mbit/s. On a line that slow, anything steady going out clogs everything else. When I went looking, this is what was running:

- **One giant AI session.** A long coding session re-sends its whole conversation every step. This one was over 100 MB of transcript, so every step was a big upload.
- **A world-monitoring dashboard** on the Tower, pulling 1.5 to 3.5 Mbit/s nonstop, whether anyone was looking or not.
- **My EMON monitor's feeds**, including two plane-tracking watchers and timers for news, fires, flights and cameras, all running 24/7.
- **A tides watchdog** polling NOAA on a schedule.
- **A speed test** that a session set up on October 8 to run every 15 minutes. It had run 6,829 times and was using about 4.7 GB a day. I never asked for it and never looked at it.
- **A job every 2 minutes** keeping five tunnels open for a download page I'd stopped using. It also tried to email me every time and failed every time.
- **The download page itself**, with two download services still running behind it.

## What I did

- Stopped the dashboard.
- Turned the speed test off for good and deleted it.
- Removed the download page, its services, the 2-minute job and its tunnels.
- Rebuilt EMON so it wakes up when someone opens the page, and goes back to sleep 15 minutes after the last tab closes.
- Changed the tides page so it only fetches when someone is looking.

The rule now: if nobody is watching, it shouldn't be downloading anything. And anything a session sets running on a loop needs an end date.

A re-test the next evening measured about 9.5 Mbit/s down and 10.9 up. I never fully pinned down why the upload was that low on the 17th, so I'm not claiming the clean-up fixed the line. It did stop my own stuff from eating it.

## What I learned

- Things that run "just in the background" add up. Seven of them were running at once.
- Nothing tells you when a session leaves something behind. You have to go look.
- "Only while someone's watching" should be the default for anything that fetches.
