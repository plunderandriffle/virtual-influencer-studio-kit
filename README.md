# Virtual Influencer Studio — Replication Kit

> **See the build first:** before building, view every image in `screenshots/` (captions in `screenshots/README.md`) — real captures of the original Space, no mockups. Match your rebuild's layout, copy hierarchy, and flows against them, and compare your finished home view (desktop + mobile) against them before calling it done.

**Version:** 1.0.0 · **Space slug:** `virtual-influencer-studio` · **Distribution lane:** Lane 1 — the unchanged house Space sells only on the house shelf via the seller's affiliate link; a genuine rebuild is the seller's own product on their own storefront.
**Sale state:** this kit is **not listed anywhere yet**. Its git repo and kit page have **not been created** — creating them is a separate, later approval (pipeline stages S2/S3). Nothing in this folder publishes or sells itself.

A kit to rebuild **Virtual Influencer Studio** in another account — on the new owner's own keys, with **no private data from the original**. The original board's two characters (Ada and Earl) are the house's own public demo characters; they are described in this kit as **house demo seed** so a rebuild can be matched against the original. No other owner data — no member rows, no history beyond those two public demo characters — travels in this kit.

## What it rebuilds

A studio where the owner gets a virtual influencer **they own**: a persistent AI character — a **business spokesperson**, a **personal creator**, or a **character influencer** — who stars in short clips (15–30 seconds, 9:16 vertical) on a cadence the owner sets.

- **Characters are created from a text brief only** (name, type, channel/business, what they share, niche, persona, cadence). The Space composes the verbatim **character block** and the mandatory **character sheet**; an executor generates the ONE master anchor portrait and locks a Fish voice reference (narration only).
- **Production lane — performed, never dubbed.** Every clip is performed **on camera, in full color, on Joe's locked Sitdown base**: native voice generated with the performance, frontal lock, already speaking on frame one, hard cuts only, head-sync gate ≤150ms, settled close with no end-laugh, generated fresh from the ONE master anchor only — never chained from a previous clip's frames. A take that misses a gate **fails honestly**; there is no mosaic/stills fallback, ever.
- **Writers' Room gate before every render.** Every clip and reaction script passes a gate (hook, voice, claims, repetition check) before anything renders; a repeat triggers one rewrite + re-check, and a still-failing script is stored failed with the gate result on the record — never rendered.
- **Disclosure is law, not a setting.** Every character carries a built-in AI-persona disclosure line that **can never be edited or removed**. It is burned into every clip for the whole clip, stored on the clip record, shown under the player, **and** a timed WebVTT **caption track is required** before a clip can be marked ready (WCAG 1.2.2 — migration 0010; the ready gate refuses without one). Package notes carry **only** the disclosure line, so it rides in the post copy too.
- **Formats:** demonstration, story, and **howto** (a How-To series episode: hook → 3–5 clear steps taught on camera → teach-back). **Styles:** personal video or whiteboard (Sitdown-style teach-back).
- **Sequenced reactions:** send any clip link — the sent clip plays **FIRST, in full**, and only then does the influencer respond on camera in the same full frame. Never split-screen, never character-first. (For the house demo character Ada, both parts live inside her beveled-phone frame.)
- **Story arc:** every character carries a persistent arc (premise, chapter, last, next) — their life and journey, not a build log — fed into every clip and reaction; the chapter advances only when a clip actually finishes.
- **Ralph customize thread:** every clip carries a thread where the owner talks to Ralph to change the script, angle, steps, style, or captions — before or after generation; an applied change is stored on the clip record, not just talked about.
- **Approve → schedule:** a ready clip can be **approved in the Studio (approval is the gate)**, then scheduled to post in one click. The executor hands the video to **Social Media Studio** through its `receiveItem` intake; that Studio's packaging/posting lane posts it, and the item id + status write back onto the clip. This Space never posts directly.
- **No sales pitch anywhere:** no storefront, price, or product pitch in any clip, caption, teaser, arc line, or package copy (house rule, 2026-12-07).
- **Cadence is a reminder only.** The executor reports characters whose next clip is due; it **never** auto-fires a clip. The owner queues every clip themselves.

**First win:** create a character from a text brief and get their first gated clip — anchor generated, script through the Writers' Room gate, one performed 15–30s clip rendered fresh from the master anchor, disclosure burned in, caption track attached, all read back on the board.

## Files in this kit — build order

Read and use them in this order:

1. `README.md` — this file: what it rebuilds, the capability split, the on-ramp.
2. `ONBOARDING-AUDIT.md` — Step 0 + Step 1 of every build: skills need-vs-have, then the keys walkthrough. Runs before any build step. (Canonical house text, verbatim.)
3. `KEYS.md` — the keys checklist: names, purposes, required/optional, where to get your own, verification call per key. **No key values anywhere in this kit.**
4. `SCHEMA.md` — the data model (structure only) and the full published-action contract (25 actions at kit v1.0.0: the Studio's 21 + the 4 replication actions added with this kit).
5. `EXECUTOR.md` — the executor / queue + write-back definitions, the production lane, and the hard rules. **A kit without its executor is a dead Space.**
6. `BUILD-PROMPT.md` — the paste-ready build prompt for a Muse-class builder (any capable agent; capabilities named generically). Opens with the Onboarding Audit.
7. `AGENT37-BUILD.md` — the non-Muse build path: what an Agent37 / OpenClaw / Claude Code builder builds instead of a Muse Space, with verifications that run outside Muse.
8. `skills/` — the two core skill folders (each `SKILL.md` + `skill.yaml`), copied from their real house locations at assembly time.
9. `screenshots/` — real captures of the current build — see `screenshots/README.md`.
10. `MANIFEST.json` — sha256 + byte size per content file, generated from disk and re-verified against disk. When this kit is later published to its repo (separate approval), fetch it at a pinned commit, never a floating branch.
11. `VERSION` — 1.0.0.

## Capability table — plain Muse vs Super Muse (connected)

Filled from the live audit of the Space (21 published actions read back 2026-12-08, +4 replication actions added by this kit's wiring). Hosted actions, credit spends, and record saves are Super Muse only; local drafting and planning steps are the plain lane. **Nothing hosted is promised in the plain lane.**

| Capability | Works with plain Muse (unconnected) | Requires Super Muse (connected) |
|---|---|---|
| Plan a character (draft the text brief: type, channel, niche, persona, cadence) | ✓ — local drafting | |
| Draft and Writers'-gate a clip script locally (hook / voice / claims / repetition) | ✓ — local drafting discipline from this kit's EXECUTOR.md; nothing is stored and nothing renders from here | |
| Run the bundled local skills (`design_engine` UI contract, `fish_audio_pace` narration-pace checks) | ✓ — local skills in your own agent | |
| The Space itself: the studio board, characters, clips, jobs, Ralph threads | | ✓ — hosted Space; appears from your Spaces list, driven by entitlement |
| All hosted actions (create/update/delete character, generate clip, queue reaction, approve, schedule, package, executor write-backs) | | ✓ — hosted actions through the gateway, billed per the gateway's credit rules |
| Anchor + clip rendering | Neither lane renders inside the Space: the Space queues jobs; the owner's own agent executes them under the owner's own connections (media generation + Fish, see KEYS.md) and writes results back. Hosted record saves are the connected column; the rendering labor itself is the owner's agent on the owner's keys. | |
| Hand a clip to Social Media Studio (package or schedule-to-post) | | ✓ — the receiving Studio is a hosted Space on the same record; schedule-to-post additionally requires the clip to be **approved** first |
| Replication (this kit's panel: manifest, Copy Build Prompt, Give to Muse) | | ✓ — the panel lives in the hosted Space; the kit it hands over is then readable by any agent |

## The on-ramp (after the first win — never before)

The scoped lane above delivers a first win on its own: draft a character brief and a gated script locally. **Only after that first win**, if you want the hosted side — the Space, its board, hosted actions, credits, and your member record — the graduation is:

1. Get your **bridge code** (from your inviter's prompt, or the bridge-code page on the Plunder & Riffle site).
2. **Connect** your agent to the Plunder & Riffle bridge with that code.
3. **Save your keys via secure entry** (your own platform's secure entry / secret store — never chat, never a file).

One offer, at the graduation moment. It is never a gate on the scoped lane, and silence is not acceptance.

**Standing rule — onboarding:** onboarding is done by the agent if possible, for everything, including any sign-up a service requires (e.g. Fish Audio). Sign-ups use the member's own **Muse Mail (@muse.ai)** address — created first if needed — never a personal email when Muse Mail can be used. The human's only hands are approvals and secure-entry taps.

## Core skills (bundled in `skills/`)

| Skill | Role in this Space |
|---|---|
| `design_engine` | The UI contract: the Space's warm skin is built ONLY from the P&R master Design Engine contract (DESIGN.md + kit tokens/components/patterns) — cited in the Space's DATA-PLAN and in the executor runbook's provenance section. |
| `fish_audio_pace` | Fish narration pace: when the locked Fish voiceRef voices a non-on-camera narration beat, pace is set and verified from decoded audio per this skill (executor runbook, production lane). Fish is narration-only — never dubbed over a performance. |

## Supporting skills (not bundled — use if present; fallback each)

| Skill | Used for | Fallback if missing |
|---|---|---|
| `replicate_space` | Re-replicating this Space / maintaining this kit | Follow `BUILD-PROMPT.md` and this README directly; the kit is self-describing. |
| `space_build_brief` | Writing the build brief if the Space is rebuilt from scratch rather than from BUILD-PROMPT | `BUILD-PROMPT.md` is the brief — build from it as written. |
| `taste_finish_gate` | The UI finish-gate evidence pass (5 widths, contrast) when the rebuild's UI is checked | Run axe-core (WCAG A/AA) on the rendered page + the WCAG checklist manually; file the results. |
| `transcribe_recordings` | ASR transcription if the executor's Fish ASR lane is unavailable for the repetition QA | Use the Fish ASR verification in KEYS.md row 2 — the lane's standard method. |

Every skill named above was verified to exist in the house skills catalog at assembly time (2026-12-08). Core skills are copied from their real folders; `design_engine`'s source folder carries no `skill.yaml`, so a minimal `skill.yaml` envelope was generated for the kit copy (same precedent as earlier house kits). Considered and **excluded**: `character_intro_video` and `hyperframes_house_rules` — neither is cited by the Space or its executor; the Joe-lane production spec lives in the character sheet + `EXECUTOR.md`, and clip assembly is ffmpeg, not HyperFrames.

## House demo seed

The original board starts, in a fresh rebuild, **empty** (zero characters, zero clips — that is the Space's designed start state). The two characters on the house board — **Ada** ("Grandma Builds with Muse", a personal creator) and **Earl** ("Retired", a character influencer) — are the house's public demo characters, described here as seed *reference* only: a rebuild may recreate characters like them from text briefs to compare against `screenshots/`, but their records, media, and history do not travel.

## Honest status — read before relying

- **Second Check: APPROVED** (2026-12-07, independent checker, incl. the narrow D5 caption-track re-check on the current build v12). The verdict files live with the house, not in this kit.
- **Packaging handoff — Not verified live:** the caption track's carriage into Social Media Studio is verified in code (the package request carries the caption reference as a structured field) and specified in the executor runbook (embed the VTT as a `mov_text` subtitle stream in the handed-off file), but no package has ever been queued on the original (0 package requests), so no handed-off file has been probed. Stated plainly, per the D5 re-check.
- **Schedule-to-post live exercise — Not verified:** the approval gate and the `receiveItem` contract are verified in code and data state; the flow has never been exercised end-to-end (0 approved/scheduled clips on the original).
- **Ada bot / gateway reaction route — Not verified in this kit's audit:** reactions are verified as a Space action (`queueReaction`); the Telegram-side route that also calls it was outside this audit's reads.
- **Clip 9 (Earl, house demo) is on hold on the original:** its burned-in captions carry a rendering defect (a literal escape sequence at ~8s); its caption *track* is correct. It must not be packaged/scheduled until re-rendered. A fresh rebuild starts empty and is unaffected.
- **Prices in KEYS.md** are house-registry figures; re-verify any price on the service's own page at build time.
- **Approval rule:** nothing the replicated system produces publishes, sends, or spends without the new owner's per-item approval of that specific item.
- No private data travels: no member rows, no leads, no history — structure, method, and the two public house demo characters as labeled seed reference only.

Assembled 2026-12-08 from the live Space audit (21 published actions + live `getStudio` read-back) per the `replicate-space` skill and `space-to-git-to-whop` S1. Stages after S1 (git repo, kit page, Whop product, /spaces card) are separate approvals and have **not** run.
