# EXECUTOR — Virtual Influencer Studio

A kit without its executor is a dead Space whose buttons queue jobs nothing drains. This Space's executor is part of the product; a rebuild wires it exactly.

The Space itself holds **no keys and runs no inference**. It queues Jobs; the executor runs outside the Space, under the owner's own connections, via queue + write-back.

---

## The executor definition

- **Id:** `virtual-influencer-studio-executor` · **Owner:** `space:virtual-influencer-studio` · **Schedule:** interval, every **5 minutes** (backstop), plus **instant per-job dispatch** as the primary door · **Delivery:** the owner's chat (set at install; the kit ships no chat id).
- **Two doors, one queue:**
  - **On-demand dispatch (primary, real-time):** `createCharacter`, `generateClip`, `queueReaction`, `queuePackage`, `schedulePost`, and `sendRalphMessage` each dispatch a task inside the creating call, with a **per-job dedupe key** (`vis-anchor-char-<id>-job-<id>`, `vis-clip-<id>-job-<id>`, `vis-reaction-<clipId>-job-<jobId>`, `vis-package-<id>-job-<id>`, `vis-schedule-<clipId>-job-<jobId>`, `vis-ralph-<clipId>-job-<jobId>`), so work starts on the tap and parallel jobs never collapse into one worker. A new clip is already in `rendering` status when the creating call returns.
  - **Backstop cron (5m):** works the same queue through `claimNextJob` — the oldest queued job, or a stale claim reclaimed under the rule below. Cadence dues are **reported, never auto-fired**.
- **Stale-claim reclaim:** every claim stamps `claimedAt` and issues a fresh **claimToken** — keep yours and pass it as `claimToken` on every `record*` write-back for that job. A job still `claimed` **1 hour** after its claim (the single constant `STALE_CLAIM_THRESHOLD_MS = 60 * 60 * 1000`) has by definition had no write-back, so the next claimer gets it (`reclaimed: true` + a NEW token; the old token's late write-backs are **refused**). **Finish from disk first** on a reclaimed clip/reaction job: check the work dir for segments or a finished render the dead worker left, verify against the gates, generate only what is actually missing.
- **Transient-error retry (house standard):** on a transient Space-worker error, wait ~60 seconds and retry up to 3×; a recovered call counts as success. Never blindly retry a write whose outcome is unknown — read back first (`getStudio` / `getCharacter`).
- **Board polling:** ~4s while anything is building/rendering, 20s idle — the board feels real-time without hammering.

## The production lane — Joe's locked Sitdown base, IN COLOR (the ONLY lane)

This replaces any beat-mosaic / slow-zoom stills or silent image-to-video dubbed with separate TTS. Those are **retired and forbidden** here.

Every render prompt is, in order: (1) the character's `characterBlock` **VERBATIM**; (2) the character's `characterSheet` copied **word-for-word** after it; (3) the clip's gated script/topic and style direction. Every render is generated **fresh from ONE master reference — the character's anchor image — only**. Never chain from a previous clip's frames, posters, or snapshots; identity drift is a failed take.

The base, locked (from the character sheet):
- Performed **on camera, in full color, 9:16 vertical (720×1280)**. The character PERFORMS the lines — native voice, generated with the performance.
- **Frontal lock:** face to camera, eyes to lens, head-and-shoulders framing identical in every segment.
- **Already speaking on frame one:** every segment starts mid-delivery — never from silence, never a fade-in.
- **Hard cuts only** between segments. No dissolves, no slow zooms, no stills.
- **Head-sync gate ≤150ms**, verified before write-back.
- **Settled close:** mouth closed, relaxed, holding still for the final beat. **No end-laugh.**
- **Fish is narration-only:** the locked Fish `voiceRef` may voice non-on-camera narration; pace per the bundled `fish_audio_pace` skill. It is **never** dubbed over an on-camera performance.
- **Gate failures fail:** a take that misses sync, drifts from the anchor, or loses the performance is written back with `recordJobFailure` and the real reason — never shipped, never silently replaced with a fallback.

**Styles:** `personal` (the creator on camera in their own space, talking to camera) · `whiteboard` (the same performed base at the whiteboard, Sitdown-style — the character explains while the beats appear on the board).

**Formats:** `demonstration` (shows the thing doing its job) · `story` (a small story with it in it) · `howto` (hook → 3–5 clear steps taught on camera, each step named and screen-anchored, plain words → teach-back recap). There is deliberately **no hard-sell endorsement format**: a topic that can only be written as hard-sell gets rewritten as a demonstration or failed with the reason.

## The Writers' Room gate — before ANY render

Every clip and reaction script passes the gate **before** anything renders: hook/angle check, copy/voice check in the character's voice, claims check, and a **repetition check** (exact + near-duplicate sentences). A repeat triggers **ONE** Writers rewrite + re-check; still repeating → the clip is stored `failed` with the gate result, no job, no dispatch. The gate result (`writersGateStatus / Note / OriginalScript`) is recorded on the clip and shown on its card. If inference is unavailable in the creating call, the gate is `pending` — **pending never means skipped**: the executor completes the same pass before generating any segment and records it on write-back.

After render: **ASR repetition QA is mandatory** — ASR the finished audio (Fish ASR, KEYS.md row 2), compare to the gated script; any repeat beyond the script → `recordJobFailure` with the repetition reason. Segments are per-beat, each beat exactly once, never looped.

## Job kinds

### anchor (from `createCharacter`)
Read the character via `getCharacter`. Compose the ONE master anchor image from the `characterBlock` VERBATIM + `characterSheet` word-for-word, using your image-generation capability. Lock the voice: pick a Fish Audio library voice matching the persona notes and keep its reference id (narration only). Write back with `recordAnchorResult` (anchor file, voiceRef, cost steps labeled estimates).

### clip (from `generateClip`)
Read character + clip. Render **only** a pass/rewritten gated script, exactly as written, per beat once (if the gate is pending, complete it first). Render on the Joe lane, in the clip's style, fresh from the master anchor. Assemble locally (ffmpeg): vertical 720×1280, burned-in captions for the script lines, and the character's `disclosureText` burned in as a lower-third for the **WHOLE** clip. Extract a poster frame. Verify before write-back: duration inside **15–30s**, non-silent audio, disclosure legible in a mid-clip frame grab, head-sync ≤150ms, frontal lock, hard cuts only, settled close / no end-laugh, identity matches the master anchor, ASR repetition QA passed. Then build the **timed WebVTT caption track** from the gated script + ASR timing (the burned-in captions' cue timings are the timing source), scan the caption text for literal escape sequences (e.g. `\u2014`) before delivery, and write back with `recordClipResult`: media + poster + the VTT (**REQUIRED — the Space refuses ready without it**), final script as spoken, durationSec, engineNote naming the lanes that actually ran AND the gates as passed, `disclosureBurnedIn: true`, ASR fields, Writers fields if you completed a pending gate, `arcLast`/`arcNext` (the arc advances on this write-back), cost steps labeled estimates. **A clip is never written back ready without the disclosure burned in AND the caption track attached — no exceptions.**

*House-demo note:* the original's Ada character has a signature **beveled-phone format** (the whole 9:16 frame is a beveled phone; she performs full-bleed inside its screen; reactions sequenced inside the phone). That format belongs to that character's sheet — a rebuild applies it only to a character whose sheet carries it, never to every character.

### reaction (from `queueReaction`)
Same write-back path as **clip**. Fetch the sent clip from the row's `sourceClipUrl` and assemble **SEQUENCED**: PART 1 the sent clip plays FIRST, in full; PART 2 the character responds on camera in the same full frame — never split-screen, never character-first, never talking over the sent clip. Structure: react in character → name the problem the clip shows → stakes in the character's arc → work the solution (do / handle / show the fix — a build only when the problem calls for one) → payoff + a **NON-SALES** arc teaser in the character's own words ("the next video is Muse taking this one on", fitted to the story). Same Writers gate before segments, same ASR QA, same disclosure + caption-track requirements, total length inside 15–30s. If the source clip cannot be fetched or played → `recordJobFailure` with that real reason; never substitute a different clip.

### ralph (from `sendRalphMessage`)
Read the thread with `getRalphThread`, answer AS RALPH (the house Ralph manner, in the character's world), write back with `recordRalphReply`. If the owner asked for a change (script, angle, steps, style, captions): make it **real** — the new script/topic goes in the reply's script/topic fields (a replacement script must pass the same repetition rule; the action refuses a repeating script) and the reply body says exactly what changed. If nothing was asked to change, the reply gives the concrete recommendation. Never invent a change you did not apply. A failed ralph job posts an honest failure reply into the thread.

### package (from `queuePackage`)
The clip is ready and the owner asked to send it to Social Media Studio's packaging lane. Publish the clip on a temp page and file it into the Social Media Studio Space via its `dropclip` action, passing the package request's `note` (read via `getCharacter` — it is the clip's disclosure line, ONLY the disclosure line, for every clip including reactions) as the caption/copy, so the disclosure rides in the post copy. The request also carries the clip's **caption reference as a structured field**: embed the VTT as a subtitle stream (`mov_text`) in the file handed over, so the caption track survives the handoff. Then `recordPackageResult` with the outcome (item id, or the real refusal). **Packaging prepares a draft over there — this lane never posts anything, anywhere.** (Honest status on the original: this handoff's caption embed is code- and spec-verified but has never been exercised live — 0 package requests exist.)

### schedule (from `schedulePost`)
An **APPROVED** clip was scheduled (approval in this Studio is the gate; `schedulePost` already enforced it). Hand the video to Social Media Studio **only** through its `receiveItem` action: publish the clip on a temp page first, then call `receiveItem` with source `virtual-influencer-studio`, sourceRef `vis-clip-<clipId>`, title = the clip topic, videoUrl = the temp page URL, script = the gated script, durationSecs, description = the clip's disclosure line plus the scheduled-post line from the job summary. Write back with `recordScheduleResult` (the item id returned; status `posted` only when Social Media Studio confirms the post went out at the scheduled time). On any refusal → `recordJobFailure` with the real reason. **Never post from this lane directly, and never route around Social Media Studio.**

### replication-kit (from `queueReplicationKit`)
Assemble the kit from the stored replication manifest (this kit), run the secret scan, generate + re-verify `MANIFEST.json`, and write back via `completeReplicationKit` with an **https kit page URL only** — zip URLs, local paths, and http URLs are rejected by the action. No git push, kit page publish, or Whop product without the owner's per-item approval and a passed Second Check.

## Cadence check (backstop runs) — REMINDER ONLY, NEVER AUTO-FIRE

Read `getStudio`; for every ready character whose `nextDueAt` has passed, name it in the run's one-line report as a due reminder. **NEVER** invoke `generateClip` on a cadence — the owner queues each clip themselves. A clip job that exists without the owner's explicit `generateClip` call is a defect, not a feature.

## Hard rules

- **No keys, endpoints, or secrets ever enter the Space.** All rendering rides the owner's existing connections from this side of the queue.
- **Disclosure is law, not a setting** (FTC 2025 Endorsement Guides; NY AI Synthetic Performers Disclosure Law): burned into every clip, stored on every record, shown under every player, carried in the caption track and the package copy. A render that loses the disclosure is a failed render — fail the job with that reason rather than shipping it bare.
- **No sales pitch anywhere:** no storefront, no buying, no price, no product pitch — not in a spoken line, a caption, a teaser, an arc write-back (`arcNext` stays in life terms), or the package copy (disclosure line only). A write-back that re-seeds a pitch is a defect.
- **Reactions are sequenced:** the original plays FIRST, in full, then the character responds. Never split-screen, never character-first.
- **Schedule-to-post goes ONLY through Social Media Studio's `receiveItem`**; approval in this Studio is the gate; this lane never posts directly.
- **The character is the SAME character in every clip:** master anchor + characterBlock verbatim + characterSheet word-for-word in every render prompt, fresh from the anchor every time. Drift = failed render.
- **No mosaic fallback. Ever.** A failed gate is a failed job, not a different, lesser render.
- **No repeating script renders. Ever.** The Writers' Room gate precedes every render; ASR QA against the gated script is part of write-back.
- **Nothing publishes, posts, or sends from this lane. Ever.** On failure at any step: `recordJobFailure` with the real reason. Never invent media, voices, scripts, or costs.
