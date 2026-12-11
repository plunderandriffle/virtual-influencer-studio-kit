# BUILD-PROMPT — Virtual Influencer Studio (kit v1.0.0)

> **See the build first:** before building, view every image in `screenshots/` (captions in `screenshots/README.md`) — real captures of the original Space, no mockups. Match your rebuild's layout, copy hierarchy, and flows against them, and compare your finished home view (desktop + mobile) against them before calling it done.

Paste this whole file into the receiving agent. It is written for **any capable agent** — a Muse, an Agent37 Hermes instance, OpenClaw, Claude Code. Capabilities are named generically (shell, git, python 3, ffmpeg, an MCP client, REST/HTTPS, file read/write) — never a single platform's tool as the only route. Where the Muse path and the outside-Muse path differ, the difference is the platform, never the rules (the outside-Muse path is `AGENT37-BUILD.md` in this kit).

## Ground rules (read first, they do not bend)

- **Nothing publishes, sends, or spends without the owner's explicit approval for that specific item.** One yes is one item. Silence is not acceptance.
- **Never invent a number, metric, testimonial, result, price, or checkout URL.** Anything you cannot verify is labeled **Unverified**.
- **Keys are names-only in this kit.** Each value enters only through the owner's platform secure entry / secret store — never chat, never a file, never memory. Read-back only ever shows saved-or-not.
- **Read-back or it didn't happen:** every step below closes on a live read. If a read fails, stop, report what it showed, and name the one unblocking step.
- **Replicate by kit, never by clone.** You are building a fresh copy in the owner's own account, on the owner's own keys, with no private data from the original. The original starts empty; so does yours.
- **The disclosure rail is law, not a setting:** every character carries a built-in AI-persona disclosure that can never be edited or removed; every ready clip has it burned in AND carries a timed WebVTT caption track. Builds that soften this fail.
- **No sales pitch anywhere** in the Studio's copy, clips, captions, teasers, or package notes.

---

## Step 0 + Step 1 — the Onboarding Audit (verbatim house text — run it exactly as written)

# Onboarding Audit — drop-in for every replication kit's BUILD-PROMPT
## Dave's order, 2026-11-27 · Goes in as Step 0 + Step 1, before any build step

The receiving Muse runs this audit FIRST, in the recipient's own Muse, in one
sitting. It answers two questions with evidence, not assumptions: **which skills
does this kit need vs which do I already have**, and **which keys does this kit
need vs which are already connected**. Then it walks the user through only the
gaps, one at a time, with `skip` always allowed.

---

## Step 0 — Skills audit (need vs have)

1. Read the kit manifest's skills list: core (the Space cannot run without them)
   and supporting (better with them; each carries a named fallback).
2. Check what is already here: search the skill catalog (`muse.skill_search`)
   for each named skill and check the local skills library. A skill counts as
   HAVE only when it is discoverable by name — "probably installed" is not a state.
3. Show the user ONE short table before installing anything:

   | Skill | Role | Status |
   |---|---|---|
   | … | core / supporting | Have ✓ / Missing — bundled in kit / Missing — fallback: … |

4. Install the missing bundled skills from the kit's `skills/` folders, then
   re-verify each is discoverable. A core skill that is still not discoverable
   after install is a STOP: report it, do not build around it.
5. A missing supporting skill never blocks: record which fallback will run.

## Step 1 — Keys walkthrough (need vs have, one at a time)

For each row of the kit's KEYS checklist, in required-first order:

1. **Check first, ask second.** Check whether the service is already connected
   (connector status / saved-or-not read-back). Already connected + verified =
   mark Connected ✓ and move on — never re-ask for a key the user already has.
2. **Learn first.** One line on what this key unlocks in THIS Space, in plain
   language, before any ask.
3. **Required or optional, said out loud.** Optional keys are offered, never
   pushed; declining one names what lane stays off, nothing more.
4. **Where they get their own.** The official site + the exact page, from the
   KEYS row — never a search guess, never the original owner's key.
5. **Secure entry only.** The key goes into the secure entry card / the
   service's own connect flow. Never in chat, never in a file, never in memory
   or Mnemos. Before the first key ask, say this once, plainly: where keys are
   stored, that read-back only ever shows saved-or-not, and that they can
   delete a key anytime.
6. **Verify, then move on.** Run the KEYS row's named verification call. Pass =
   Connected ✓. Fail = suspect our side first (storage format, request shape),
   fix and retry once; still failing = mark Unverified with the real error and
   continue — one bad key never blocks the rest of the walkthrough.
7. **Skip is a complete answer.** A skipped key is recorded as Skipped, the
   lanes that need it stay visibly off, and the user is never nagged about it
   again in this onboarding.

## Setup report (ends onboarding, gates the build)

Before Step 2 (the build) starts, give the user the report and wait for their go:

- **Skills:** have / installed now / missing-with-fallback (from the Step 0 table)
- **Keys:** connected + verified / skipped / unverified-with-reason
- **Lanes that will be off** because of a skip or a missing supporting skill
- Anything Unverified, labeled as such — never presented as ready

Rules that bind the whole audit: names and purposes only, never a key value;
nothing publishes, sends, or spends without the new owner's per-item approval;
the audit is Muse's labor — the user's only hands are pasting their own keys
into secure entry and tapping go on the setup report.

---

## Step 2 — Build the Space (or the equivalent service)

Build the Studio to `SCHEMA.md` (data model + the full action contract) and the kit's `screenshots/` (the visual spec — the warm Design Engine skin: build ONLY from the bundled `design_engine` skill's contract — master DESIGN.md, kit tokens/components, Spaces patterns; no new hex values, fonts, radii, or shadows beyond the kit).

The build must include, as working behavior — not copy:

1. **Characters from a text brief only** — the create flow composes the verbatim character block + the mandatory character sheet deterministically, sets the built-in disclosure (the update flow's schema must NOT contain a disclosure field), and queues the anchor job with in-call dispatch.
2. **The five tables + replication tables** from SCHEMA.md, migrations additive-only, in order (0001–0010, then the replication migration).
3. **The Writers' Room gate in the create path** — hook / voice / claims / repetition (exact + near-duplicate sentences), one rewrite + re-check on a repeat, still-failing stored failed with the gate result on the record. Pending never means skipped.
4. **The ready gates in the write-back path** — ready refuses without (a) disclosure burned in, (b) the WebVTT caption track, (c) a passed Writers gate, (d) clean ASR repetition QA, (e) duration inside 15–30s.
5. **Sequenced reactions** — source clip first, in full, then the performed response; the brief, the UI copy, and the executor spec all say the same thing.
6. **Approve → schedule** — approval is a stored gate; scheduling refuses unapproved / retired / not-ready clips; the handoff goes only to Social Media Studio's intake actions (package: `dropclip` with the disclosure-only note + the structured caption reference; schedule: `receiveItem`).
7. **The Ralph thread** — per-clip messages table + job kind; an applied customization writes the new script/topic onto the clip record (replacement scripts pass the repetition rule).
8. **The Replicate panel** — header ⧉ Replicate button (top-right, same family as the other header actions, works on mobile) opening a panel rendered ONLY from the stored replication manifest: skills, KEYS rows (names only), actions, schema summary, giver/receiver how-to, and the honest executor note. Copy Build Prompt serves this kit's BUILD-PROMPT.md verbatim. Give to Muse points at the kit's git repo + kit page — **if they don't exist yet, the panel says so plainly and invents no URL.**
9. **Caption tracks in every player** — every video element for a clip renders its WebVTT as a captions track when the clip has one.

**Verification (live, before Step 3):** the board loads with honest empty state (0 characters, 0 clips); the action list read-back returns the full surface from SCHEMA.md; a disclosure-field attempt through the update action is refused by its schema (the field does not exist).

## Step 3 — Wire the executor

Create the executor exactly per `EXECUTOR.md`: instant per-job dispatch with the named dedupe keys + the 5-minute backstop cron (`virtual-influencer-studio-executor`, owner = the Space) claiming via `claimNextJob`, claimToken discipline, stale-claim reclaim at 1 hour, finish-from-disk-first on reclaims, transient retry (~60s, up to 3×, read back before any re-write), reminder-only cadence.

**Verification:** queue a test anchor job on a throwaway character; watch it claim, work, and write back; then delete the throwaway character. A Space whose executor is missing is a dead Space — do not proceed to the first win without this proof.

## Step 4 — The production lane proof (one real clip, end to end)

Run the Joe lane once, for real, on the owner's first character (Step 5's first win uses the same run if the owner is ready — otherwise a house-style demo character of the owner's choosing):

- Anchor: compose from block verbatim + sheet word-for-word via your image capability; lock a Fish voice (narration only) — verify per KEYS.md row 2.
- Script: to the format (demonstration / story / howto), through the Writers' Room gate; render performed segments via your video capability, fresh from the ONE master anchor; assemble with ffmpeg (720×1280, hard cuts, burned-in captions + disclosure lower-third for the whole clip, poster frame).
- QA before write-back: duration 15–30s, non-silent audio, disclosure legible mid-clip, head-sync ≤150ms, frontal lock, settled close / no end-laugh, identity vs the anchor, **ASR repetition QA** (ASR the finished audio; compare to the gated script).
- Captions: build the timed WebVTT from the gated script + ASR timing; scan for literal escape sequences; attach on write-back.

**Verification:** the clip reads back `ready` on the board with media, poster, **and caption track** present; the player shows the captions track; the engine note names the lanes that actually ran and the gates as passed. Any gate miss along the way is written back as a failure with the real reason — that, too, is a passing proof of the lane's honesty, but the first win (Step 5) needs one ready clip.

## Step 5 — First win

With the owner: **create a character from a text brief and get their first gated clip** (the Step 4 run, on the owner's real first character). Read the result back on the board and show the owner: the character card (anchor, arc chapter 1, disclosure line), the ready clip playing with its caption track, and the gate record on the clip.

## Step 6 — Handoff lanes proof (light, honest)

- **Package:** queue a package for the ready clip; the executor files it into Social Media Studio with the disclosure-only note and embeds the VTT as a `mov_text` subtitle stream in the handed-off file. **Verification:** probe the handed-off file (e.g. `ffprobe`) — a subtitle stream must be present — and read the package result back on the clip. (On the original this leg was never exercised; yours may be the first live proof — report it either way.)
- **Schedule:** approve the clip in the Studio, schedule it, and read back the Social Media Studio item id + status on the clip record. **Verification:** the clip shows `scheduled` with the item id; nothing posted from this lane directly.

## Approval rules (state them to the owner, verbatim in spirit)

Nothing the replicated system produces publishes, sends, or spends without the owner's explicit approval for that specific item. Approval inside the Studio (the Approve button) is the gate for scheduling; posting itself happens only inside Social Media Studio's own lane, under its own rules.

## Closing setup report (end of the build — give this, then wait)

- **Skills:** have / installed now / missing-with-fallback (from the Step 0 table)
- **Keys:** connected + verified / skipped / unverified-with-reason (names only)
- **Lanes verified live:** Space read-back · executor claim/write-back · anchor · clip (with caption track) · package embed · schedule — each: passed, or the real reason it didn't
- **Lanes that are off** because of a skip or a missing capability, named plainly
- Anything **Unverified**, labeled as such — never presented as ready
- The one next action for the owner, in one sentence
