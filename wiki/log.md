# Wiki Log

Append-only. One entry per Ingest / Query / Lint operation (see `AGENTS.md`).
Never edit or reorder past entries — only append new ones at the bottom.

## 2026-09-12 — Schema
Added `index.md` and `log.md` and adopted the Ingest/Query/Lint operations
described in `AGENTS.md`. Backfilled `index.md` with the two existing
entries (`naia-stillwater`, `tavian-runewick`); no content changes made to
either entry. Noted but did not act on: `Character/Jaecron/` has no
corresponding `wiki/characters/` entry yet.

## 2026-09-12 — Lint
Checked `naia-stillwater.md` and `tavian-runewick.md` against their source
files and against each other. Findings:
- **Stale/wrong dates.** Both entries carried "Last updated" dates
  (2023-10-01/02) that predate the actual repo history (both were written
  2026-08-30) — looked like a leftover placeholder rather than a real
  update time. Corrected both to today.
- **Missing cross-links (fixed).** Related sections linked to `[[Coen
  Ashgrove]]`, `[[Master Ithren]]`, `[[Sera Voss]]`, `[[Elira Runewick]]`,
  `[[Professor Mirabel Runewick]]`, `[[Professor Corvin Drell]]` — none of
  these pages existed, and the link text didn't match the lowercase-hyphen
  slug convention anyway, so they wouldn't have resolved even once created.
  Created stub entries for all six from the same source files the citing
  PC entry already draws from (`Naia_Stillwater.md`,
  `My backstory hurts - Graham.md`, `Tavian_Runewick.md`), and rewrote the
  links in both PC entries as `[[slug|Display Name]]`.
- **Flagged, not created:** `Rune Thing™` (mentioned in
  `tavian-runewick.md`) — source material explicitly leaves it undefined
  ("make it whatever fits the campaign"), so a page would have to invent
  details. Left as plain text with a note instead of a page.
- **Flagged, not created:** Professor Aldren Runewick (Tav's father,
  `Tavian_Runewick.md`) — mentioned by name several times but always
  jointly with Mirabel, with no individually-distinct characterization in
  source. Didn't create a thin page; revisit if a session note gives him
  more material, or create a minimal stub if a human wants one anyway.
- No contradictions or orphan pages found among the entries that existed
  before this pass.

## 2026-09-12 — Ingest
Source: `Character/Jaecron/Jaecron Daughtry.md` (new — no prior wiki entry
existed). Created `jaecron-daughtry.md` (PC) plus five NPC entries the
backstory introduces: `mae-vanderbuilt`, `alister-vanderbuilt`,
`grandpa-daughtry`, `mama-daughtry`, `pa-daughtry`. `mae-vanderbuilt.md`
and `pa-daughtry.md` are thin — source gives little beyond relationship
and one or two traits; flagging for expansion if more source material
appears (session notes, follow-up backstory docs). Updated `index.md`
with all six new entries under Characters (split into Player characters /
NPCs for readability, per no objection in `AGENTS.md` to sub-grouping
within a category).

## 2026-09-12 — Schema
Added `wiki/families.md` to the schema (per `AGENTS.md`) to make blood
family/household/affiliation lineage visible without opening every entry
— the flat `index.md` wasn't the right place for that. Backfilled it from
all 13 existing character entries: Runewick family, Daughtry family,
Vanderbuilt family, Cistern Monastery (affiliation, not blood), and an
"Unaffiliated" bucket for Corvin Drell (no stated family in source).
Carried forward the two open items already noted above: Aldren Runewick
has no page yet (listed in the Runewick group as a name only), and
Rune Thing™ is still deliberately unpaged. `index.md` now points to
`families.md` for relationship structure instead of duplicating it.

## 2026-10-15 — Ingest
Source: `Character/Rowan Mercer/Rowan Mercer.md` (new — no prior wiki
entry existed; confirmed via `git log -- Character/` that this was the
only new/changed source file since the last ingest, and that
`Campaigns/` and `DM/` are still empty, no session notes yet). Created
`rowan-mercer.md` (PC) plus three NPC entries and one new place: `mara-mercer`,
`garrick-vale`, `calder-holt`, and the wiki's first Places entry,
`bellweather.md` (Rowan's hometown). `garrick-vale.md` and `calder-holt.md`
are thin — source gives little beyond relationship and one or two traits;
flagging for expansion if more source material appears. Added the Mercer
family group to `families.md` (Mara, Rowan, and Edric Mercer as a name-only
member — same treatment as Aldren Runewick: mentioned only jointly with his
spouse, no individual characterization in source, so no page yet). Added
Garrick Vale and Calder Holt to the "Unaffiliated" bucket in `families.md`
(mentors/friends, no stated blood/household tie). Updated `index.md` with
all five new entries (Rowan Mercer under Player characters; Mara Mercer,
Garrick Vale, Calder Holt under NPCs; Bellweather under the now-populated
Places section).

## 2026-10-15 — Schema (minor)
Added an optional "## Art Reference" section (after Related) to
`naia-stillwater.md`, `tavian-runewick.md`, and `jaecron-daughtry.md`,
storing the Stable Diffusion prompts generated for each in this session so
they stay tied to the character they depict instead of living only in
chat history. These are clearly marked as generated/not campaign source
material, separate from each entry's `Source(s)` field. Flagged within
each: Naia's hair/eyes/height, Tavian's hair/eye/skin color, and
Jaecron's race/class entirely are unspecified in source — prompts were
written race/detail-neutral rather than inventing canon. Revisit and
tighten once any of these get settled at the table.

Added the same section to `rowan-mercer.md` as well — his source material
is unusually specific about physical appearance (build, brown hair,
stubble, exact gear), so that prompt could be written concrete rather
than left open like the others.

## 2026-10-15 — Query
Asked how Naia's Monk's Focus mechanic (Flurry of Blows, Patient/Focused
Patient Defense, Step of the Wind) could be played thematically in
combat. Answered from her character sheet mechanics plus her established
personality/backstory — connected the "Focus Point spent vs. not spent"
split to her core unresolved tension (trained discipline vs. the raw,
untrained thing that actually saved Coen during the flood, per Ithren's
"that wasn't your training, that was you" line). That connection wasn't
written down anywhere before, so filed it back into `naia-stillwater.md`
as a new "Combat flavor note" in Details, with concrete physical tells
(skin ripples, breathing rhythm) for narrating a Focus spend at the
table.

## 2026-10-16 — Ingest
Source: `Campaigns/the_remembered_and_forgotten/sessions/Session 1.md`
(the campaign's first session notes — `Campaigns/` and `DM/` were empty
as of the last check; this is the first real session-notes ingest).
File mixes the user's own quick handwritten notes, a Fathom-generated
structured recap (Key Takeaways/Topics/Next Steps), and a full raw
transcript; relied primarily on the handwritten notes + structured recap,
spot-checked specific names/events (Laurel, Deuce, Clayton, the kids'
names, the Bellweather/Daughtry sigil moment, the frying pan) against the
raw transcript via grep rather than reading all ~5,700 lines.

**New place:** `oakhaven.md` — where the party converged; covers the
Hearth and Hollow inn, the mayor's office, and the trail behind the
chapel.

**New NPCs:** `grey-pilgrim.md` (the mysterious figure who drew all four
PCs to Oakhaven — major cross-party thread), `mara-thorne.md` (innkeeper;
explicitly disambiguated from the unrelated [[mara-mercer|Mara Mercer]]),
`brennick.md`, `clayton.md`, `laurel.md`, `major-deuce.md`.

**New quests:** `the-missing-children.md` (Active — 400 gp reward, trail
found behind the chapel via a partial eclipse, dire wolf ambush survived,
children still not found) and `the-crooked-painting.md` (On Hold —
unresolved inn mystery).

**Updated all four PC entries** (`naia-stillwater.md`,
`tavian-runewick.md`, `jaecron-daughtry.md`, `rowan-mercer.md`) and
`bellweather.md` with Session 1 events, each with a "Session 1 —
Oakhaven" note and expanded Related links. Added the new Oakhaven NPCs to
`families.md`'s Unaffiliated bucket and all new entries to `index.md`.

**Flagged discrepancies (not resolved, needs a human):**
- Naia's in-play HP this session is tracked as 22 (16 after the dire
  wolf hit her), but her character sheet on file lists Max HP 17 at
  level 2 — sheet may be stale.
- The missing children's third name is inconsistent: "Beck" in the
  Fathom structured summary vs. "Zeck"/"Zach" at different points in the
  handwritten notes and live transcript (DM was audibly improvising names
  live). Went with "Beck" as primary, noted the variants.
- The assistant mayor's name: handwritten notes say "Moral," the
  transcript consistently says "Laurel" — used Laurel as primary.
- Tav's mentor's name: handwritten notes say "Edric Bane," but this is
  almost certainly `Edric Veyne`, his already-established mentor from his
  own backstory file — treated as the same person rather than a new one.
- Brennick's surname: handwritten notes give "Brannack Holt," which
  would share a surname with [[calder-holt|Calder Holt]] (Rowan's friend
  from Bellweather) — flagged as an unconfirmed coincidence, not asserted
  as a connection.
- New unresolved plot threads surfaced and flagged rather than resolved:
  Jaecron playing Mae's secret song with no explanation (noted on
  `clayton.md` and `jaecron-daughtry.md`), and the Daughtry Arms sigil
  having passed through Bellweather at some point (noted on
  `jaecron-daughtry.md`, `rowan-mercer.md`, and `bellweather.md`).

## 2026-10-16 — Lint (resolving flags from the Session 1 ingest)
Player/DM resolved four of the discrepancies flagged above:
- Naia's HP mismatch (22/16 in play vs. 17 on her sheet) — confirmed not
  worth tracking down; softened the note in `naia-stillwater.md` rather
  than deleting the fact outright.
- The third missing child's name is **Zeck** (not "Beck") — corrected in
  `the-missing-children.md` and `index.md`.
- The assistant mayor's name is confirmed **Laurel** — removed the
  "Moral"/mishearing hedge from `laurel.md`.
- Tav's mentor is confirmed **Edric Veyne** (the session note's "Edric
  Bane" was a mishearing of the same person) — removed the hedging
  language in `tavian-runewick.md` and `grey-pilgrim.md`.

## 2026-10-16 — Schema
Added a fourth top-level entry category, `wiki/sessions/<name>.md`, per
`AGENTS.md` (now updated with its own lighter template: Summary + Key
events + Related, no full Details section) — the existing character/
place/quest entries capture everything a session touches, but there was
no single terse page to review what *happened* in a given session without
rereading the full note/transcript under `Campaigns/`. Also fixed stale
repo-layout notes in `CLAUDE.md` (it still said no `campaign/` folder and
no `wiki/places`/`wiki/quests` existed; both have existed since the
Session 1 ingest above) and added a working note there to create/update a
session's recap whenever a new session note lands.

Backfilled `wiki/sessions/session-01.md` from the existing Session 1
ingest (no new source reading — drew from the entries and summary already
on file: `oakhaven.md`, `grey-pilgrim.md`, `the-missing-children.md`,
`the-crooked-painting.md`, `brennick.md`, `mara-thorne.md`, `laurel.md`,
`major-deuce.md`, and the four PC entries). Added a new "## Sessions"
section to `index.md`.

## 2026-11-01 — Ingest
Source: `Campaigns/the_remembered_and_forgotten/sessions/Session 2.md`
(new, untracked; the only new or changed source since the Session 1 ingest).
Unlike Session 1, this file is **only** a raw Fathom transcript (~8,000
lines, 155 min) with no handwritten notes or structured recap. Read the
full transcript in condensed form. Fathom's speaker labels are unreliable
here (the DM's lines are often credited to players and vice versa), so
events were attributed from context: DM = Logan, Naia = Graham,
Tav = chewtoydaddy25, Rowan = Brother Smiley (Cameron), Jaecron = Jaecron.

**New session recap:** `sessions/session-02.md`.

**New place:** `places/the-watchtower.md`, covering exterior, interior, journal, and the basement basin portal.

**New NPCs:** `seamus.md`, `linus.md` (river camp), `varus.md`,
`sarah.md`, `dunkirk.md` (treasure-hunting trio at the tower). Added all
to `index.md` and to the Unaffiliated bucket in `families.md`.

**Updated:** all four PC entries (new "Session 2 — The Watchtower"
sections, Related links), `the-missing-children.md` (still **Active**;
trail followed to the watchtower, party went through the basin; index
line updated), `oakhaven.md` (surroundings: river, watchtower, concert
timing), `sera-voss.md` (possible-sighting note). `the-crooked-painting.md`
was only mentioned in passing (party plans to recheck it after finding the
kids), so it's unchanged.

**Flagged, needs a human:**
- **Treasure-hunter names are uncertain.** The transcript renders the
  leader as "Bear"/"Varus"/"Varys"/"Vera" and the woman as
  "Sarah"/"Serra"/"Sarus"/"Sarasaris". Used Varus and "Sarah"
  provisionally. The big man is "Dunkirk", with one "Gron" (probably a
  mishearing).
- **Is "Sarah" actually Sera Voss?** Naia felt an unexplained familiarity
  toward her, and the name is close. Noted as a possibility only, on both
  pages. Not asserted and not added to the Cistern Monastery group.
- **Session 1 → 2 link:** identified Sarah and Dunkirk as the pair who
  bullied a wagon driver about the watchtower in Session 1. The DM said so
  in Session 2 ("the people… yelling at that one guy"), and Session 1's
  transcript confirms the scene. That scene hadn't been captured in the
  wiki before; it's now on `the-watchtower.md`, `sarah.md`, and
  `dunkirk.md`.
- **Possible affiliation, not asserted:** Seamus and Linus dress like the
  trio (dark green cloaks, patched leather). They're also waiting on an
  unnamed hermit "buddy" who'd be "thrilled" about their map. No group
  created.
- **Rune Thing™** now has in-play behavior (pulses near matching
  symbols; opened the watchtower basement) but still no defined nature.
  Kept it unpaged and updated the note in `tavian-runewick.md`.
- **Jaecron's gold:** the player says the sheet carries about 500 gp and
  450 pp from a character takeover, probably more than intended. Noted on
  his entry for the DM to settle.
- **Minor loot left vague:** 17 gp each was awarded at the end. Of the two
  potions of healing, one went to Tav, and the transcript doesn't clearly
  say who holds the other. Who rang the tower bell with a crossbow and who
  touched the basin second are also unclear.

## 2026-12-12 — Ingest
Source: `Campaigns/the_remembered_and_forgotten/sessions/Session 3.md`
(new, untracked; the only new/changed source since the Session 2 ingest —
confirmed via `git status`/`git log` that only this file plus unrelated
`.obsidian/` config changes were outstanding). Like Session 2, this file is
a raw Fathom transcript (~6,000 lines, ~118 min) with no handwritten notes,
though it opens with the players replaying the Fathom-generated summary of
*Session 2* aloud before play starts — used that as a scene-setting recap,
not as new Session 3 content. Read the full transcript in condensed form.

**New NPC:** `jeff.md` — a knight who stopped at the Mercer family inn in
Bellweather years ago, was presumed dead when the watchtower collapsed on
him, and turned up alive (briefly) on the watchtower's bell floor before
dying again when something in the walls tore his shadow loose. Added to
`families.md`'s Unaffiliated bucket and to `index.md`.

**New session recap:** `sessions/session-03.md`.

**Updated:** all four PC entries (new "Session 3 — The Anchor" sections:
visions, the anchor golem fight, the names wall, the children, Jeff's
death); `the-watchtower.md` (major expansion — the anchor chamber, the
golem, the shroud/shard, the restored main floor, the names wall, the bell
floor, the escape); `the-missing-children.md` (children found and
recovered through the portal; status stays **Active** — not yet out of the
tower or back to Oakhaven); `mae-vanderbuilt.md` (her name uncrossed on the
names wall — ties back to the still-unresolved Session 1 flag about
Jaecron knowing her private song); `bellweather.md` (Jeff's connection to
the family inn).

**Flagged, needs a human:**
- **Children's names, inconsistent again.** The previously-confirmed names
  (Mira, Colin, Zeck, Frank) don't cleanly match what's said when they're
  actually found this session — Jaecron says "Mira, Talyn, Beth, Frank" /
  "Mira, Tallinn, Beth, Frank," the DM separately says "Mira, Colin,
  Frank, and—". Kept the confirmed names as primary in
  `the-missing-children.md` rather than overwrite them from a less
  careful live read; needs a human to confirm which names the table
  actually intends going forward.
- **Mae Vanderbuilt's uncrossed name.** Strong implication she isn't
  (straightforwardly) dead, or that the names wall reflects something
  other than death — timeline manipulation was explicitly discussed at
  the table. Not asserted as fact anywhere; flagged on both
  `mae-vanderbuilt.md` and `the-watchtower.md`.
- **The shadow-thing in the walls.** Killed Jeff by severing his shadow,
  chased the party back to the basin. No name, no clear nature — left
  unpaged (same treatment as Rune Thing™ previously) and only described
  in `the-watchtower.md`'s Details. Revisit if it reappears or gets named.
- **The anchor golem/"anchor" itself.** What the anchor is actually
  anchoring, and why personal-past mementos satisfy it, is still unclear.
  No separate page created (treated like the Session 1 dire wolves — a
  dungeon encounter, not a persisting character), but flagged as an open
  thread on `the-watchtower.md`.
- **The stairs collapsing behind the party** on the way out may mean the
  basin route is now closed. Not resolved in session; flagged on
  `the-watchtower.md`.
- **The new shard** Tav mounted on a staff has no established nature or
  mechanics yet — flagged on `tavian-runewick.md`.
