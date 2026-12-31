# Unanswered — 132 reports, 0 replies from a person

**Product:** Claude Code and claude.ai (Anthropic), paid subscription
**User:** single user
**Window:** 2026-04-23 → 2026-11-29
**Task:** count every report this user sent Anthropic that can be counted, and every answer that came back

> **In short:** The user reported problems to Anthropic through every channel it offers: the in-app /bug command, email to support, safety and security, and the public issue tracker.
> Two automated replies came back, both pointing her somewhere else. No person ever answered.
> Human replies: 0 of 132 = 0%.

Counted on 2026-11-29 from the user's own Claude Code prompt history, her mailbox (searched for anything sent to or received from Anthropic), and the public issue tracker. Only counts and dates are published here; the messages themselves stay private.

---

## 1. What was sent

| Channel | Reports | Dates | How counted |
|---|---|---|---|
| `/bug` and `/feedback` typed in Claude Code, this machine | **127** | 2026-10-01 → 2026-11-29 (100 in October, 27 in November) | entries starting `/bug` or `/feedback` in `~/.claude/history.jsonl` |
| Email to support@anthropic.com | 2 (a report and its addendum) | 2026-10-12 | sent mail |
| Email to usersafety@anthropic.com | 1 (three reports in one message) | 2026-10-14 | sent mail |
| Email to security@anthropic.com | 1 | 2026-04-23 | sent mail |
| Issue in the public Claude Code issue tracker | 1 | 2026-10-11 | GitHub, issues opened by the user |
| **Total** | **132** | | 127 + 2 + 1 + 1 + 1 |

## 2. What came back

| Channel | Reply | Arrived | What it said |
|---|---|---|---|
| security@ | automated (`noreply`) | **13 s** after sending | pointed to a bug-bounty site and other channels |
| usersafety@ | automated (help-desk system) | **42 s** after sending | pointed to a "Safeguards Center" and to support for "support-related questions" |
| support@ | **nothing** | — | no reply of any kind in 48 days |
| `/bug` × 127 | **nothing** | — | the command returns "Feedback / bug report submitted" and gives no ticket number or other way to follow up |
| Issue tracker | **no comment** | — | labelled 6 times by automation, one label being "stale"; still open |

## 3. By the numbers

| Measure | Value | Arithmetic |
|---|---|---|
| Reports counted | 132 | section 1 |
| Replies from a person | **0** | |
| Human reply rate | **0 of 132 = 0%** | |
| Automated replies | 2 of 132 = **1.5%** | both redirects to other channels |
| Reports with no response of any kind | 130 of 132 = **98.5%** | |
| Longest wait so far, email | **220 days** | 2026-04-23 → 2026-11-29 |
| Wait so far, support@ | **48 days** | 2026-10-12 → 2026-11-29 |
| Wait so far, usersafety@ | 46 days | 2026-10-14 → 2026-11-29 |
| Wait so far, issue tracker | 49 days | 2026-10-11 → 2026-11-29 |
| Average `/bug` reports per day | **2.1** | 127 ÷ 60 days (2026-10-01 → 2026-11-29) |
| Machine-applied labels on the issue vs replies | 6 : 0 | |

## 4. In her words

> "there's nothing taht can be done except push me off to a support service that will LITERALLY never answer me. i've done probavbly over 200+ bug reports and emails, i never hear back, its just another 'kick the can down the road'" (2026-11-29 20:16Z)

Her estimate of "200+" covers more than this page can count (other machines, other accounts, the chat app's own feedback buttons). This page counts only what could be verified: **132**.

## 5. Scope and limits

- `/bug` reports are counted from this machine's prompt history only, which starts on 2026-10-01. Reports from other machines, and from before that date, aren't included.
- The mailbox searched is the one the user sends from. Replies sent to her account's own address, if there were any, would be in a mailbox not searched here; she reports none.
- A `/bug` report may have reached a person who never replied. This page counts replies, not reading.

## 6. Where the record is

- Prompt history: `~/.claude/history.jsonl` (entries `/bug`, `/feedback`)
- Mail: the user's sent folder and inbox, searched for Anthropic addresses on 2026-11-29
- Issue tracker: the public Claude Code repository, issues opened by the user
