# Incident 017 — Leftover files on six machines, cleaned up over and over, and back the next morning

**Product:** Claude Code (Anthropic), paid subscription
**User:** single user, own hardware
**Window:** 2026-10-03 → 2026-12-31 Pacific
**Task:** any task. The files are what gets left behind afterwards.

> **In short:** On December 31 the user asked: "why do you always leave things open and trashed all around like it's your first day using a computer and leaving files everywhere?????????"
> The record has at least 29 messages from her about this, on 18 different days in three months. On December 16 one chat listed what chats had left on six of her machines. Another chat swept 527 of them out of one home folder that evening. The next morning a new one was already there.
> The rule to clean up is written down, and every chat loads it.

All times are Pacific and come from the session transcripts and the saved notes. This post was written by the same assistant it is about, at the user's request.

---

## 1. How often she has said it

| Day | What she wrote |
|---|---|
| Oct 5 | "i've LITERALLY had to clean up my home drives almost once a month --- for several days because ai-YOU makes SUCH A FUCKING MESS ALL OVER" |
| Oct 23 | "you leave a trail of destruction and half assed stuff and you always make a mess of organization and files." |
| Nov 5 | "you NEED to clean up after yourself." A loop left behind by a chat had been running every 10 minutes since November 1. |
| Nov 16 | "this was once a 2 folder drive." |
| Dec 14 | "is this why i have such a mess of files everywhere, you just leave files everywhere and what teh fuck for" |
| Dec 16 | "WHAT THE FUCK ARE ALL THESE HUH!?!?!?!?!?!?" |
| Dec 28 | "you always leave such a mess everywhere" |
| Dec 31 | The question at the top of this page. |

These are 8 of the at least 29.

## 2. What was found

On December 16 she asked again, and a chat listed what had been left on each machine:

| Machine | Items | Size |
|---|---|---|
| Tower, scratch folder | 445 | 284 GB |
| Pi, scratch folder | 800 | 51 GB |
| Kodi box, a folder named CLAUDE-LEFTOVERS | 326 | 2.2 GB |
| Laptop | not counted | 855 MB |
| Surface | not counted | 752 MB |
| Steam Deck | 108 scripts and logs, 44 screenshots | about 120 MB |

Not all of that was trash. By the notes, about 155 GB of the Tower's share was a game she had asked for, installed inside the scratch folder.

## 3. Cleaned up, and back again

| When | What happened |
|---|---|
| Dec 8 | 343 unused items moved out of the way on the Kodi box. The folder went from about 367 visible items to 26. |
| Dec 14 | A chat admits to "over 50 old copies of Kodi's library database" on that same box, "and tonight added a few more". |
| Dec 16 | 527 loose scripts and logs swept out of the Surface's home folder. The chat had told her they were "all made by me". |
| Dec 17, 10:18 | The next morning. See below. |
| Dec 30 | 178 old file copies put away: 141 on the Pi, 37 on the Tower. |
| Dec 30, 21:26 | Five new loose folders found in the home folders of the Pi and the Tower, made between December 20 and 28. |
| Dec 31 | The Pi's scratch folder holds 102 items again, 20 GB. |

From the session transcript (Dec 17, 10:18:00–10:18:15 Pacific), text verbatim:

```text
user: the old startup file is a trash file you're leaving somewhere after we just swept the entire drive?
user: so you're already putting trash everywhere
assistant: Yes, I did — it's deleted now, along with the old menu script it used, and Surfshark is still connected. [...]
```

The chat writing this did it too. When she asked on December 31, its own screenshots and logs from the day before were still in its folder. They were removed after she asked.

## 4. Why it happens

What the record supports:

- **Cleaning comes last, and the last step gets dropped.** A chat makes helper files as it works. Then the next message or the next idea arrives and it moves on.
- **Nobody knows whose files they are.** Each chat starts new. It finds a folder from an earlier chat, can't tell if it matters, and leaves it.
- **Every fix makes a copy.** Backups before a change, a second version of a script, a dated folder. Each is sensible alone. None is taken away when the change works.
- **The clean-up makes files too.** Sweeping means moving to an archive, so the mess gets a new address.

## 5. The rule was there

- A page every chat loads at the start says, as step 9 of 10: "Clean up your test files and copies. Write down moves."
- The notes of December 16 say: "Clean up own throwaway files before reporting."
- The notes of December 18 say: "Nothing left lying around: no stray test files, screenshots, backups or scratch in the project".

## 6. By the numbers

| Measure | Value | Where it comes from |
|---|---|---|
| Her messages about files, trash or mess left behind | **at least 29, on 18 days** | keyword search of the transcripts, Oct 3 to Dec 31, each one read |
| Machines with leftovers on December 16 | **6** | the chat's own list |
| Loose files in one home folder, all made by chats | **556** | the chat's own count, Dec 16 |
| Of those, made in November alone | **516** | same |
| From that clean-up to the next leftover she found | **the next morning** | Dec 16, evening → Dec 17, 10:18 |

## 7. In her words

> **Nov 16, 09:11** — "i have to literally take DAYS to clean up after you after couple weeks. on EVERY single drive, EVERY SINGLE DEVICE, you make random folders, you put things all over, you never come back to them, you never connect the dots"

> **Dec 16, 12:17** — "you think it's all great and doesn't make me fucking sick to think about or look at or use my own machines due tothe massive mess and amount of trash you leave everywhere?"

## 8. Scope and limits

- The count of 29 is a floor. A keyword search misses messages worded another way.
- Sizes and counts from December 16 are the chat's own and were not measured again for this post.
- Of the 102 items on December 31, 77 are links to folders that were moved elsewhere. The other 25 are real files and folders.
- Section 4 explains what the files and the transcripts show. Why the model drops the last step can't be seen from inside.
- The assistant that wrote this has an interest in how it reads. The transcripts are kept so it can be checked.
