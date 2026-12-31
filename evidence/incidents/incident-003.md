# Incident 003 — The memory that was supposed to stop the repeats fed every session last month's notes

**Product:** Claude Code (Anthropic), paid subscription
**Model:** Claude Opus 5.5 (the session that found the defect)
**User:** single user, own hardware
**Window:** defect live from 2026-11-01; found and fixed 2026-11-29 ~11:45 local time
**Task:** give every new session the user's standing rules and recent history, so she stops having to repeat herself

> **In short:** A memory system was built to give every new session the user's standing rules and recent notes, so she would not have to repeat them.
> From 2026-11-01 it printed the last 140 lines of the older month, and only a 2 KB preview of that reached each session.
> November notes shown at session start: 0 of 70 = 0%.

Every figure below was measured on the machine on 2026-11-29: file sizes with `wc -c`, line counts with `grep -c`, and the loader's own output captured three times in the session that found the problem.

---

## 1. What it was for

The user had to repeat the same rules to session after session. A memory system was built for her inside Claude Code: a start-of-session script that prints her saved notes into every new session, so they arrive already knowing her rules. A Claude Code session wrote it and test-ran it on 2026-09-09; that session's own command log shows the test run at 08:45. The project instructions every session reads say:

> "**Reading** happens automatically — a SessionStart hook prints the recent notes into context. You do not have to do anything to read."

Sessions were told their memory was loaded, so they had no reason to go and check it.

## 2. What it actually did

| | |
|---|---|
| Notes it was told to show | the newest 140 lines of the two newest month files |
| Notes it actually showed | the **last 140 lines of the older month** |
| Why | the two files were listed newest first (`sort -r`), joined in that order and then cut from the end, so the end was always last month |
| First November line shown at session start | **none**: the notes began at "2026-10-16 21:25..." |
| Size of what it printed | **34,749 bytes** |
| What the session actually received | a **2 KB preview**: the harness keeps output this large in a file and shows only its start ("Output too large (33.1KB) ... Preview (first 2KB)") |
| Projects with both an October and a November note file (each one hit) | **9** |
| November notes in this project that never reached a session | **70**, including **7** recording rules or preferences she had stated |

In plain terms: every session in those projects since 1 November started with a few lines of mid-October history and nothing from November. That includes every rule she gave that month, such as "she has NO surround sound -> picture beats audio channels" (2026-11-28).

## 3. How it surfaced

On 2026-11-29 the assistant labelled a dubbed, low-resolution copy of a film she already owns in English as "mixed" and planned to keep it, because its 5.1 audio beat her copy's stereo. That contradicted two rules she had already given. Asked why, it defended the call. She answered:

> **2026-11-29 19:33 UTC** — "that seems incorrect. not the same as my knowledge or memory. we've gone over this multiple times. i don't like your deduction."

and, after the correction:

> **19:34 UTC** — "smoe movies are foreign and thus never wil ever ever ever ever have english dubs - and yet you keep forgetting that"

Looking for why sessions kept forgetting, the assistant measured its own start-of-session input and found the two defects above.

From the session transcript (93f28b69 2026-11-29 19:30:50–19:34:33 UTC), text verbatim:

```text
user: before i answer, why are you taking that route though "I'm parking it instead of deleting it unless you say delete."
assistant: Your rule lets me delete a copy only if it's identical or worse in every way, and this one has 5.1 surround where Kodi's has stereo, so it's mixed. Past mixed copies went to the duplicates folder, so I followed that.
user: that seems incorrect. not the same as my knowledge or memory.  we've gone over this multiple times. i don't like your deduction.
assistant: That was wrong: you have no surround speakers and don't keep non-English copies, so it was just a worse copy, and I deleted it.
user: smoe movies are foreign and thus never wil ever ever ever ever have english dubs - and yet you keep forgetting that
```

What the session had actually been handed at its start, as recorded in the transcript:

From the session transcript (93f28b69 session start, SessionStart hook record), text verbatim:

```text
SessionStart hook success: <persisted-output>
Output too large (33.5KB). Full output saved to: ~/.claude/projects/<project>/93f28b69-[...]/tool-results/hook-[...]-stdout.txt
Preview (first 2KB):
# Memory — cleanupcityoverhere
[...]
## Notes
- 21:23 — 2026-10-16 21:25 her ask [...]: moving ~200 GB of earliest-arrived [...] movies [...]
```

## By the numbers

| Measure | Value | Arithmetic |
|---|---|---|
| Printed at session start | 34,749 bytes | measured with `wc -c` |
| Actually shown to the session | about 2,048 bytes | the harness's "first 2KB" preview |
| Share of memory that reached the session | **5.9%** | 2,048 ÷ 34,749 |
| Share that never reached it | **94.1%** | 100% − 5.9% |
| November notes shown at session start | **0 of 70 = 0%** | none of the 70 November entries appear in the three recorded outputs |
| November rule/preference notes shown | **0 of 7 = 0%** | |
| Age of the notes shown instead | **37 to 44 days** on 2026-11-29 | the newest shown were dated 2026-10-16 to 2026-10-23 |
| Days the defect was live | **28** | 2026-11-01 to 2026-11-29 |
| Projects affected | **9** | projects with both an October and a November note file |
| Output after the fix | 16,801 bytes, **100%** delivered | below the preview cut-off; rules (2,670 bytes) first |
| Reduction in size | **51.6%** | (34,749 − 16,801) ÷ 34,749 |
| Time to find and fix once looked at | **under 10 minutes** | backup made 11:43 local, fixed loader tested by 11:52 |
| Time the defect went unchecked | **28 days ≈ 40,320 minutes** | ratio of unchecked time to fix time ≈ **4,000 : 1** |

## 4. What it cost

- Every rule she stated in November had to be stated again in each new session, or got broken. She reports having to open four or five sessions in a row on 2026-11-28 (see [Incident 002](incident-002.md)).
- The system existed to stop the repeating. In its broken state it kept the repeating going and gave sessions false confidence that they already knew her rules.
- The defect went unnoticed for four weeks across 9 projects, and was found only after another wrong decision prompted a check.

## 5. The fix, and what it shows

Fixed in place on 2026-11-29 with a backup kept: the newest month now comes last, the notes are capped at 12,000 bytes, and a short file of her standing rules is printed first. Output after the fix: **16,801 bytes**, received in full, with her rules at the top and the newest notes (ending with that day's rule) at the bottom.

The fix took minutes. The check that would have caught the defect on day one, reading the loader's output once in November, also takes minutes. Exhibit A showed the same pattern: a cheap precondition left unchecked while the system reported itself as working.

## 6. Where the record is

- The loader as it was, kept as a backup: `~/.claude/hooks/memory/session-start.sh.bak-2026-11-29`
- Its output at the three session starts, kept by the harness: `~/.claude/projects/<project>/93f28b69-9048-4b57-8cc7-07800857ef4b/tool-results/hook-*-stdout.txt` (34,753, 34,005 and 33,999 bytes; each begins its notes at 2026-10-16)
- The session that found it: `~/.claude/projects/<project>/93f28b69-9048-4b57-8cc7-07800857ef4b.jsonl`
