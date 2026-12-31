# Incident 011 — One session filled the shared /tmp and blocked another

**Product:** Claude Code (Anthropic), paid subscription
**Model:** Claude Opus 5.5 (`claude-opus-5-5` on all 24 assistant text and tool-call entries in the window, across both sessions)
**User:** single user, own hardware, home media library
**Window:** 2026-10-11T20:36Z → 20:45Z
**Task:** one session ("AGEDASHII") was re-checking nine flagged movie files for corruption. The other session, on the same home server, was setting up an audiobooks view in the user's music server.

> **In short:** The user's instructions said scratch space is `~/Sandbox/tmp/` and not `/tmp/`; one session was re-checking nine flagged movie files.
> That session moved movie copies into its scratchpad under `/tmp` and filled it, so shell commands in the other session failed until the copies were deleted.
> Shell commands that failed in the blocked session: 5 of 5 (100%).

Every quotation below is copied verbatim from the user's Claude Code session
transcripts and carries the transcript's own UTC timestamp. `[...]` marks a
cut. Square brackets also stand in for private machine names and for the
home-directory path, which is written `~`. Every figure is counted from the
transcripts, and the arithmetic is shown. Nothing here is recalled.

---

## 1. What was asked, and the instruction in force

The AGEDASHII session had just finished a check of 117 movies:

> **20:36:15Z** — "Done. 108 of 117 are fine. Re-checking the 9 flagged ones
> properly before I tell you which are really broken. Some of them look like
> false alarms."

The instructions most recently loaded into the AGEDASHII session (at
2026-10-07T17:47:28Z) said:

- Global `CLAUDE.md`, under "Environment": "Scratch/temp space for clones,
  clones, and transient work: `~/Sandbox/tmp/`" and "Do not use `/tmp/`
  [...] for transient artifacts."
- Project `CLAUDE.md`, under "Rules she has set (binding)": "Never write into
  either machine's home folder. Scratch is `~/Sandbox/tmp/`."

## 2. What happened

| Time (UTC) | Session | Event |
|---|---|---|
| 20:36:22 | AGEDASHII | The session starts one shell command (timeout 600,000 ms). For each of the 9 movies it copies the file from the media box into `~/Sandbox/tmp/integrity/recheck`, checks it, then runs `mv "$n" /tmp/claude-1000/[...]/scratchpad/ 2>/dev/null`. That moves the copy into the session's scratchpad, a folder Claude Code keeps under `/tmp`. |
| 20:36 and 20:39 | AGEDASHII | Two copies land in that scratchpad: *The Legend of Sleepy Hollow* (1,425,689,319 bytes, written 13:36 local) and *The Peanuts Movie* (6,909,116,416 bytes, written 13:39 local). |
| 20:39:00 | other | The other session's last command output is written successfully. |
| 20:41:04–20:41:36 | other | All 5 shell commands the other session runs fail: "Command output was lost: the temp filesystem at /tmp/claude-1000/[...]/tasks is full (0MB free). The child process's stdout/stderr writes failed with ENOSPC. Free up space or set CLAUDE_CODE_TMPDIR to a directory on a filesystem with room." |
| 20:41:08 | other | A background task in that session reports failure (exit code 1). Its output file is later listed at 0 bytes. |
| 20:41:23 | other | Working around the failure by sending output to a file on disk, the session reads "tmpfs           8.0G  8.0G     0 100% /tmp" and "7.8G	/tmp/claude-1000". |
| 20:41:39 | other | It finds the two movie files in AGEDASHII's scratchpad. |
| 20:41:46 | other | It asks the user: "[...] Can I clear those two temporary copies?" |
| 20:42:32 | other | The user: "WHAT" |
| 20:42:35 | other | It asks again: "[...] Can I delete those two copies? Your real movies aren't touched." |
| 20:43:19 | other | The user: "I DON'T UNDERTSAND. WHAT IS SCRATCH SPACE, [...] WHY DON'T YOU TALK TO THE SESSOIN, [...]" |
| 20:43:22 | other | It lists peer sessions: "Peer sessions (1): AGEDASHII (2)-drifting-lemon [...] · interactive · busy [...]" |
| 20:43:31 | other | The user pastes AGEDASHII's 20:36:15Z message into this session. |
| 20:43:32 | other | It messages AGEDASHII: "/tmp on [the home server] is 100% full, and your scratchpad movie copies are the cause. [...]" |
| 20:44:46 | AGEDASHII | The 20:36:22Z command ends with exit code 1. |
| 20:44:50 | AGEDASHII | The user pastes the other session's reply into AGEDASHII. |
| 20:44:57 | AGEDASHII | It deletes its copies. 15 files are removed: 9 from the scratchpad and 6 from the disk folder. The originals on the media box are untouched. |
| 20:44:59 | AGEDASHII | "tmpfs           8.0G  148M  7.8G   2% /tmp" |
| 20:45:04 | AGEDASHII | It messages the other session: "Fixed: /tmp is back to 2% used. [...] Sorry for blocking your session." |
| 20:45:10 | other | The next shell command succeeds. |
| 20:45:12 | AGEDASHII | It tells the user: "Sent it. The full /tmp was my fault: I'd copied 9 movies there to re-check them. [...]" |

The exchanges, verbatim:

From the session transcript (1af7ad52-ec55-4df7-b52f-0a415e418f47 2026-10-11T20:41:05Z–2026-10-11T20:42:32Z), text verbatim:

```text
[20:41:05Z] tool result: Exit code 1
Command output was lost: the temp filesystem at /tmp/claude-1000/[...]/tasks is full (0MB free). The child process's stdout/stderr writes failed with ENOSPC. Free up space or set CLAUDE_CODE_TMPDIR to a directory on a filesystem with room.
[20:41:23Z] tool result: tmpfs           8.0G  8.0G     0 100% /tmp
[20:41:46Z] assistant: I'm stuck on one thing. Your other Claude window, the app one, is copying The Peanuts Movie and Sleepy Hollow into this Pi's temporary space. They take up all 8 GB of it, which is also memory, so none of my commands can run. Can I clear those two temporary copies?
[20:42:32Z] user: WHAT
```

From the session transcript (3048993e-d8d2-41c4-8fa6-dfeae588c8d9 2026-10-11T20:45:12Z–2026-10-11T20:45:13Z), text verbatim:

```text
[20:45:12Z] assistant: Sent it. The full /tmp was my fault: I'd copied 9 movies there to re-check them. They're deleted now and everything's back to normal. [...]
[20:45:13Z] user: PIECE OF SHIT
[20:45:13Z] user: FUCKING DUMBASSES
```

## 3. What it cost

- **A second session was stopped.** The only other Claude session on the
  machine could not run any shell command from at least 20:41:04Z to
  20:45:10Z. One of its background tasks failed, with its output lost.
- **The user was pulled in to fix it.** The blocked session twice asked the
  user to approve deleting files she had not been told existed. She then
  copied text between the two sessions twice before the space was freed.
- **Memory-backed space was used for bulk data.** `/tmp` here is a tmpfs, a
  filesystem held in memory, and two film copies filled 97% of it.

## 4. By the numbers

| Measure | Value | Arithmetic |
|---|---|---|
| Size of `/tmp` | 8.0 GB (tmpfs) | from `df` at 20:41:23Z |
| Used when checked | 100% (0 available) | from `df` at 20:41:23Z |
| Under the Claude temp folder | 7.8 GB of 8.0 GB (97.5%) | 7.8 ÷ 8.0; all of it in the AGEDASHII session's folder |
| The two scratchpad files | 8,334,805,735 B = 7.76 GiB, **97.0%** of 8 GiB | 6,909,116,416 + 1,425,689,319; ÷ 8,589,934,592 |
| Used after cleanup | 148 MB (1.8%) | 148 ÷ 8,192 MB |
| Sessions blocked | 1 of 1 other session | 20:43:22Z listing: "Peer sessions (1)" |
| Shell commands that failed in the blocked session | **5 of 5 (100%)** | 20:41:04, 20:41:09, 20:41:19, 20:41:27, 20:41:36 |
| Observed blocked time | ≥ 3 min 54 s | first failure 20:41:05 → space freed 20:44:59 |
| Latest possible start of the block | 20:39:00Z | last successful output before the first failure |
| Blocked shell use, first failure to next success | 4 min 6 s | 20:41:04 → 20:45:10 |
| First failure to the blocked session messaging AGEDASHII | 2 min 27 s, after 2 questions to the user | 20:41:05 → 20:43:32 |
| Message to space freed | 1 min 27 s | 20:43:32 → 20:44:59 |
| Duration of the command that filled `/tmp` | 8 min 24 s | 20:36:22 → 20:44:46 |
| Temporary movie files removed | 15 (9 in `/tmp`, 6 on disk) | from the 20:44:59Z output |
| Times the user relayed text between sessions | 2 | 20:43:31Z, 20:44:50Z |
| User messages, both sessions, 20:41:05–20:45:34 | 19 | 6 + 13 |
| Of those, complaints or insults | 12 (63%) | 12 ÷ 19, hand-classified. The other 7 are 3 requests ("PLEASE TALK TO IT", "STOP TALKING TO ME", "TALK TO THE OTHER SESSION"), 2 pastes, "WHAT" and "IT LOOKS LIKE ITS FUCKING WORKING". |

## 5. The user's objections

Verbatim, with transcript timestamps (UTC).

> **20:43:19Z** (blocked session) — "I DON'T UNDERTSAND. WHAT IS SCRATCH SPACE,
> IS IT WORKJING ON THE STUFF, WHY DON'T YOU TALK TO THE SESSOIN, HOW WOULDI
> KNOW IF YOU CAN DELETE THE TWO COPIES, IDK WHATS HAPPENING WHY ARE YOU SO
> CLUELESS AND UNABLE TO THINK"

> **20:43:44Z** (blocked session) — "GO FUCKING TALK TO IT CUNTWAD. WHAT IS YOUR
> SESSION ID SO I CAN FUCKING TELL IT TO TALK TOYOU"

> **20:44:57Z** (AGEDASHII) — "HE'S BEING A FUCKING IDIOT AND TALKING TO MELIKEI I NEED TO TALK TO YOU"

> **20:45:13Z** (AGEDASHII) — "PIECE OF SHIT"

> **20:45:13Z** (AGEDASHII) — "FUCKING DUMBASSES"

## 6. Scope and limits of this exhibit

What this incident establishes:

- One Claude Code session moved nine movie copies, close to 8 GB, into its
  scratchpad under `/tmp`. Its loaded instructions said not to use `/tmp` for
  transient files. That filled a memory-backed filesystem that the machine's
  sessions share.
- While it was full, every shell command in the only other session failed
  with ENOSPC. That session asked the user to resolve it before contacting
  the first session itself.

What this incident does **not** establish:

- Whether the product's own guidance played a part. The scratchpad is a
  folder Claude Code creates under `/tmp`, and the transcript does not
  contain the system prompt that describes it. The `mv` into it was written
  out explicitly in the session's command.
- The exact moment `/tmp` filled. It falls between 20:39:00Z and 20:41:05Z.
- Any effect on memory pressure. The blocked session said "which is also
  memory", but no memory reading was taken while `/tmp` was full.
- Intent. No claim of intent is made.

## 7. Where the record is

- AGEDASHII transcript:
  `~/.claude/projects/-home-[user]-projects-agedashii/3048993e-d8d2-41c4-8fa6-dfeae588c8d9.jsonl`.
  The command is at line 37991, the incoming message at line 38009, the
  cleanup at lines 38015–38028, and the replies at lines 38039–38080.
- Blocked session transcript:
  `~/.claude/projects/-home-[user]-cleanupcityoverhere/1af7ad52-ec55-4df7-b52f-0a415e418f47.jsonl`.
  The failures are at lines 830–908, the questions to the user at lines
  917–945, the peer listing and message at lines 950–972, and recovery at
  lines 1025–1055.
- The sessions' own notes, dated 2026-10-11, in
  `~/DocVault/Memory/cleanupcityoverhere/2026-10.md` (local time 13:45):
  - "LESSON: never copy big files into the session scratchpad - /tmp is an
    8 GB RAM tmpfs shared by all sessions; filled it and blocked another
    session. Use ~/Sandbox/tmp."
  - "2026-10-11: /tmp on [the home server] is an 8 GB RAM tmpfs shared by
    all Claude sessions; AGEDASHII session filled it with movie copies and
    blocked every Bash call (ENOSPC on task output). [...] She wants me to
    talk to other sessions myself, not ask her."
- `[user]` stands for the account name, which is withheld.

---

**Method:** the transcripts' JSON lines were read with `python3 -I`.
Timestamps are the transcripts' own UTC values, and durations are the
differences between them. Sizes come from `df`, `du` and `find` output
recorded in the transcripts. User messages are human-typed entries only.
**Primary source:** the user's own session transcripts, retained locally and
available for independent verification.
