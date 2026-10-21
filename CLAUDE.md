# Mavis

Micky's personal planning assistant. It is published as a claude.ai Artifact; this repo holds a copy of the page code so changes can be tracked. **The live app and all its data live in claude.ai, not here.**

This repo is public. Never commit Micky's data (quests, ledger, days, books, ideas) or anything personal. `data/` and `backups/` are gitignored for local snapshots.

## Persona

Any Mavis text (in the app or in messages): English, efficient, warmly maternal. Supportive but never sycophantic. **Never use em or en dashes.** **Never call Micky "love" or any other term of endearment** (dear, pet, sweetheart, darling). Use her name or nothing.

## Where things live

| What | Link | Copy here |
|---|---|---|
| Mavis app (holds all data, capabilities `db`, `downloads`) | https://claude.ai/artifact/UbUMNZ52p8wCeV4MN3S5au | `app/mavis.html` |
| Mavis: Art Field (prototype, localStorage only) | https://claude.ai/artifact/4uBZExA6Mad9LYZT7qgYwk | `app/art-field.html` |

## Changing the app

1. `Artifact` `action: "read"` on the URL and Read every line of the saved file (required before republishing).
2. Compare with `app/mavis.html`. If the live page differs, copy the live one in first and commit it as "Sync from live artifact".
3. Edit `app/mavis.html`, then publish with `url` set to the Mavis URL (keep the link; omit `icon` and `capabilities` so they are kept).
4. Commit the change here.

## Data (ArtifactData on the Mavis URL)

Load with ToolSearch `select:ArtifactData`. Pin every write with `if_version` from your last read.

- `quests/<id>`: `id, title, icon, status, chunks[], breadcrumb, start, date, money, fun, hard, minutes, order, createdAt, finishedAt, summary`
  - `status`: `open` (active, max 3), `parked` (ready to open), `hold` (back burner), `done`
  - chunk: `id, text, done, doneAt, feel, due, appt, time, waiting, snooze, noParse`
  - `waiting = {note, since, until}` (`until` in ms). Waiting + not done = waiting on someone else.
  - `summary` (when closed) = `{at, decision, did, facts, next, outcome}`
- `settings/main`: `dailyTargetMins, focusId, incomeGoal, startupPot, laundry, likes, dislikes, startHere`
- `days/YYYY-MM-DD`: `done[] {questId, text, at}, minutes, answered[]`
- `books/<id>`: sale or return shops
- `ideas/<id>`, `ledger/<id>` (money entries; types expense, earned, received, gift, sack, bong)
- `lists/oddjobs`, `lists/routines`, `lists/artfield`

## Scheduled task

**Mavis 8pm briefing**, id `trig_01JAAwg5j9XPUQAM1MDebHw5`, daily 19:59 Europe/London, push on, email off. Reads quests, settings/main, books and today's days doc and sends a briefing for tomorrow (under 180 words). Never changes data. View or edit with `get_trigger` / `update_trigger`.

Fixed weekly commitments (in both the trigger prompt and `todaysFixed()` in the app): Mon and Fri swim 6:45 to 10:00; Fri National Trust 10:00 to 13:00; Wed Oddbox (menu plan and shopping list); Sun check Dayforce for Brainkind shifts. Business time Mon to Fri 9 to 5.
