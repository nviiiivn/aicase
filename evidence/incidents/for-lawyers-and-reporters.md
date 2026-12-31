# For lawyers and reporters — what this record is and how to check it

**Product:** Claude Code and claude.ai (Anthropic); earlier posts also cover other vendors' marketing
**User:** one paying subscriber, own hardware
**Window:** 2026-09-21 → 2026-11-29
**Task:** explain, for someone deciding whether to rely on this site, what it contains, how each number was produced, and how to check it

> **In short:** This site documents what one paying Claude Code user received, with timestamps, quotations and arithmetic taken from her own session transcripts.
> Fourteen incident reports, two cross-record analyses, a marketing-claims inventory and a legal-research file, with every figure traceable to a source.
> Across the record: 54.4% of the user's messages were objections (179 of 329); 38.5% of the checked claims held (20 of 52).

---

## 1. What is here

| Part | What it is | Start with |
|---|---|---|
| Incident reports 001–014 | One failure each: what was asked, what happened, the timeline, the user's objections verbatim, the numbers | [the summary](incidents-by-the-numbers.md) |
| Cross-record analyses | Support reports versus replies; the error disclaimer versus measured rates | [Unanswered](unanswered.md), [Can make mistakes](can-make-mistakes.md) |
| Marketing claims | 80 vendor claims copied word for word with URL and date read | [Every claim, verbatim](../../posts/every-claim.md) |
| Research | Published studies on AI coding productivity and agent behaviour, each opened and checked | [The research file](../../research/published-findings.md) |
| Law | A citation inventory of US false-advertising and deceptive-practice law, now including the 2026 class actions against Anthropic | [The law](../../research/legal-framework.md) |
| The whole record as one file | Every page above in one PDF | [Download the PDF](https://fuair.alola.lol/content/files/2026/11/FUAIR-record-2026-11-29.pdf) |

## 2. Where the numbers come from

- **Primary source.** Claude Code writes every session to a transcript file on the user's own machine (`~/.claude/projects/<project>/<session-id>.jsonl`): one JSON object per message, with a UTC timestamp, the model name, every tool call and its output. Nothing here is from memory or a summary of one.
- **Counting.** Each report gives its arithmetic beside each figure (for example "747,569,152 ÷ 6,304,324,002 = 11.86%"). The short scripts used to count are kept with the evidence.
- **Quotations.** Copied verbatim from the transcripts and re-checked against them by script. Cuts are marked `[...]`. Spelling is left as typed.
- **Screenshots.** The conversation images are drawn from the transcript text, not captured from a screen. Each one says so in its caption, and its text is verbatim.
- **Objections.** Each report classifies the user's messages by hand under a rule it states, and lists the timestamps it counted.

## 3. What this record does not claim

- It is one user's experience, not a statistical sample of all subscribers. The rates describe what this user received.
- It does not claim intent or motive. It records what was said and done.
- Where a session's own notes, or the user's own estimate, disagree with the transcript, the reports use the transcript figure and say so, in either direction (for example 7 repeat questions rather than the noted 8; 240 repetitions rather than the noted 100; 132 verifiable support reports against her estimate of "200+").
- Private details (names, addresses, machines, passwords, family, health) are removed. Messages containing them are left out of counts where a report says so.

## 4. How to check it

- **Session IDs.** Every report names its session IDs and UTC time windows. The original transcript files are kept unaltered, so any quotation or count can be checked against them line by line.
- **Vendor claims.** Each one links to the vendor page it was copied from, with the date it was read.
- **Studies.** Each links to the paper itself.
- **Legal items.** Each links to its source. Items not checked against a primary source are labelled provisional.

## 5. Related cases (from public reporting; see [the law page](../../research/legal-framework.md), section E)

| Case | Court | About |
|---|---|---|
| In re Claude Service Degradation Litigation, No. 3:26-cv-07699-RFL | N.D. Cal., San Francisco | Pro/Max fees kept while limits and Claude Code defects cut the service, 2026-03-04 to 2026-05-06 |
| Kahn v. Anthropic, No. 3:26-cv-05763 | N.D. Cal. | "5x / 20x" Max plan marketing; partly survived a motion to dismiss, November 2026 |

Anthropic's US consumer terms ([section 13](https://www.anthropic.com/legal/consumer-terms), read 2026-11-29) contain no arbitration clause and no class-action waiver, and name the state and federal courts in San Francisco.

<a id="pdf"></a>
## 6. The whole record as one file

**[Download the whole record as one PDF](https://fuair.alola.lol/content/files/2026/11/FUAIR-record-2026-11-29.pdf)**: 147 pages, 3.5 MB, made 2026-11-29. It contains every page on this site in reading order, with the screenshots and charts, a contents page, and each page's web address.
