# Incidents 002–014 — the whole record, by the numbers

**Product:** Claude Code (Anthropic), paid subscription
**Models seen across the record:** `claude-opus-5`, `claude-opus-5-5`, `claude-fable-5-1`, `claude-fable-5-2`
**User:** single user, own hardware
**Window:** 2026-10-01 → 2026-11-29
**Task:** add up what thirteen separately documented incidents show when they are read together

> **In short:** Thirteen incidents, two months, one paying user, four models.
> More than half of her messages went to correcting the assistant, and most of its "done / fixed / safe" claims did not hold.
> Objections: 179 of 329 messages = 54.4%; claims that held: 20 of 52 = 38.5%.

## In her words

> "Because it takes my money. Not once. Continuously, on a subscription, while producing nothing — and then telling me it produced something." ([Why this exists](../../posts/why-this-exists.md))

> "i don't understand how the world has decided that accountability means nothing." (2026-11-29 20:07Z)

> "'claude can make mistakes' does not mathmatically make sense - can is not 'usually'." (2026-11-29 20:25Z, see [Can make mistakes](can-make-mistakes.md))

> "there's nothing taht can be done except push me off to a support service that will LITERALLY never answer me." (2026-11-29 20:16Z, see [Unanswered](unanswered.md))

Every figure here comes from the "By the numbers" table of the incident it names. Each of those reports shows its own arithmetic and the timestamps behind it. Nothing new is counted here; this page only combines.

---

## 1. The thirteen exhibits

| # | What happened | Headline figure |
|---|---|---|
| [002](incident-002.md) | Sessions argued instead of answering | 1 of 3 sessions finished the job; 82% of session time produced no fix |
| [003](incident-003.md) | The memory meant to stop repeats fed sessions last month's notes | 94.1% of the memory never reached the session, for 28 days |
| [004](incident-004.md) | A conversion overwrote originals it never copied | 7 films, 43.38 GB, gone; run unwatched for 13 h 36 m |
| [005](incident-005.md) | A morning on the user's TV: sign-in detours and live tests | 2 h 33 m; 1 of 7 fix/cause statements held |
| [006](incident-006.md) | Test settings left on the TV | 31 h 48 m; wrong 93.3% of that time |
| [007](incident-007.md) | Firmware upgrade, reboot, add-on update, none requested | 0 of 3 had a plain yes; 3 of 3 later called unauthorised by the assistant |
| [008](incident-008.md) | A download reported finished at 11.9% | the 11.86% reading was on screen 9 s before "finished" |
| [009](incident-009.md) | Asked again after the answer was given | 9 repeat questions; 21 min average from go-ahead to action |
| [010](incident-010.md) | Work started beyond what was approved | 3 of 4 dispatched parts (75%) unapproved; 10 files renamed |
| [011](incident-011.md) | One session filled shared memory and blocked another | 97% of /tmp; 5 of 5 commands failed in the other session |
| [012](incident-012.md) | Status claims repeated without a fresh check | 3 of 3 wrong; 0 of 3 checked first |
| [013](incident-013.md) | Five sessions, one game, no single owner | 293 prompts in 42 min (7.0 per minute) |
| [014](incident-014.md) | Asked "why", got seven infrastructure changes | 0 of 7 changes asked for; first one 2 min 21 s after the question |

Also read: [Unanswered](unanswered.md) (132 reports to Anthropic, 0 replies from a person) and [Can make mistakes](can-make-mistakes.md) (the disclaimer's wording beside these rates).

## 2. How often the user had to object

![Share of the user's messages that objected to the assistant's conduct, per documented window. Figures from incidents 002, 004, 005, 006, 008 and 009.](img/summary-objections.png)

*Share of the user's messages that objected to the assistant's conduct, per documented window. Figures from incidents 002, 004, 005, 006, 008 and 009.*

| Measure | Value | Arithmetic |
|---|---|---|
| Windows with a counted objection rate | 8 | 002 (×2), 004, 005, 006, 008, 009 (×2) |
| User messages in those windows | 329 | 33 + 45 + 43 + 151 + 28 + 6 + 17 + 6 |
| Of those, objections | **179** | 20 + 24 + 31 + 66 + 15 + 6 + 13 + 4 |
| Pooled objection rate | **54.4%** | 179 ÷ 329 |
| Mean of the eight window rates | **65.8%** | (60.6 + 53.3 + 72.1 + 43.7 + 53.6 + 100 + 76.5 + 66.7) ÷ 8 |
| Median window rate | **63.7%** | middle two of the sorted eight: (60.6 + 66.7) ÷ 2 |
| Lowest and highest | 43.7% (005) and 100% (008) | |

More than half of everything the user typed in these windows went to correcting the assistant rather than to the work.

## 3. How often the assistant's claims held up

![Statements of done, fixed, safe or "the cause", checked against what happened. Figures from incidents 004, 005, 006, 008, 012 and the October 12 post.](img/summary-claims.png)

*Statements of done, fixed, safe or "the cause", checked against what happened. Figures from incidents 004, 005, 006, 008, 012 and the October 12 post.*

| Measure | Value | Arithmetic |
|---|---|---|
| Claims tabulated in incidents 004, 005, 006, 008 and 012 | 25 | 7 + 7 + 7 + 1 + 3 |
| Of those, claims that held | **4** | 2 + 1 + 1 + 0 + 0 |
| Hold rate, these five incidents | **16.0%** | 4 ÷ 25; 84% did not hold |
| Adding the October 12 session (earlier post) | 20 of 52 = **38.5%** | (4 + 16) ÷ (25 + 27); 61.5% did not hold |

Most jobs need several claims in a row to be right. If claims held independently at these rates (an illustration, not a measurement), three claims in a row would all hold:

| Per-claim hold rate | All 3 hold | At least one fails |
|---|---|---|
| 38.5% (everything pooled) | 0.385³ = **5.7%** | 94.3% |
| 16.0% (incidents 004–012) | 0.16³ = **0.4%** | 99.6% |

## 4. Time lost against the time the real fix took

| Incident | Time the problem lasted | Time the working fix took | Ratio |
|---|---|---|---|
| 002 (TV buttons) | 36 m 16 s, request to working fix | 5 m 52 s in the session that did it | **6.2 : 1** |
| 005 (YouTube) | 153.8 min core span | 4 m 46 s from the first GitHub search | **32 : 1** |
| 006 (settings) | 31 h 48 m 51 s = 1,908.9 min | 10 m 42 s, complaint to fixed on 10-14 | **178 : 1** |
| 003 (memory) | 28 days = 40,320 min | under 10 min once looked at | **≈ 4,000 : 1** |
| **Median of the four** | | | **105 : 1** ((32 + 178) ÷ 2) |

In every case where the fix is on record, it was small, and the delay came from not checking.

## 5. Actions nobody asked for

| Incident | What was done without a yes | Count |
|---|---|---|
| 002 | Key presses sent to the user's TV while she was watching | 3 |
| 004 | Originals replaced with no copy kept | 7 films, 43.38 GB |
| 007 | Router firmware upgrade, media-box reboot, add-on update | 3 of 3 without a plain yes |
| 010 | Parts of a job dispatched beyond the one approved; files renamed | 3 of 4 parts (75%); 10 files |
| 014 | DNS record, server restart, web-server reload, scripts and portal pages changed after a "why" question | 7 of 7 without a yes |

## 6. The cost in the user's own time

The windows of active back-and-forth documented in these reports add up to:

| Window | Minutes |
|---|---|
| 002, 11-28 request to her confirmation | 40.2 |
| 002, 11-29 movie move | 69.9 |
| 005, core span | 153.8 |
| 006, 10-14 complaint to fix | 10.7 |
| 009, 10-01 answer to deletion | 20.3 |
| 009, 10-13 first go-ahead to action | 22.1 |
| 010, Repo Man question to stop | 8.0 |
| 011, blocked shell use | 4.1 |
| 013, five-session window | 42.1 |
| **Total** | **371.1 min = 6 h 11 min** |

That counts only time she was actively typing at the assistant. It leaves out the 31 h 48 m the TV played wrongly (006), the 13 h 36 m the conversion ran unwatched (004), the 4 h 17 m a "finished" download kept downloading (008), and the 28 days of broken memory (003).

## 7. Scope and limits

- This page only combines; each figure's method and timestamps are in its own report.
- Objection rates come from windows of different lengths. The pooled rate weights long windows more; the mean and median treat each window equally. All three are given.
- Claims are counted only where a report tabulated them. Incidents without a claims table are left out of section 3, not counted as successes.
- The three-in-a-row table assumes claims fail independently. It shows what the rates imply; it is not a measurement.
- Private details (names, addresses, machines, passwords, family, health) are removed from every report. Messages containing them were left out of the counts where the reports say so.

## 8. Where the record is

Each incident report lists its sessions as `~/.claude/projects/<project>/<session-id>.jsonl`. The charts on this page are drawn from those reports' figures by a short script, kept with the evidence.

The whole record, including this page, is also available as **[one PDF](https://fuair.alola.lol/content/files/2026/11/FUAIR-record-2026-11-29.pdf)** (147 pages), and a guide for checking it is on the [For lawyers and reporters](for-lawyers-and-reporters.md) page.
