# SCHEMA — Virtual Influencer Studio

Structure only. No owner's rows travel in this kit. A fresh rebuild starts **empty** (zero characters, zero clips) — that is the Space's designed start state. Field lists are read from the live Space's `server/src/schema.ts` at audit time (2026-12-08); types are SQLite/Drizzle (`text` / `integer` / `real`, timestamps as `timestamp_ms`).

## Tables

### `characters` — one row per virtual influencer
| Field | Type | Notes |
|---|---|---|
| `id` | integer PK | |
| `name` | text | |
| `creatorType` | text enum: `business` \| `creator` \| `character` | spokesperson / personal creator / character influencer (migration 0003) |
| `businessName`, `businessWhat`, `productFocus` | text | for creators: channel/project, what it's about, what they share |
| `niche`, `personaNotes` | text | |
| `arcPremise`, `arcLast`, `arcNext` | text | story arc (migration 0005); `arcChapter` integer, starts 1, advances only on a finished clip |
| `characterBlock` | text | the verbatim consistency contract — composed at creation, used word-for-word in every render prompt |
| `characterSheet` | text | the mandatory Joe-base production sheet, copied word-for-word after the block in every render prompt |
| `anchorBlobKey` | text (nullable) | the ONE master anchor portrait (blob reference) |
| `voiceRef` | text (nullable) | locked Fish voice reference id — narration only |
| `cadence` | text enum: `daily` \| `weekdays` \| `weekly` | reminder-only; `nextDueAt` timestamp |
| `disclosureText` | text | built-in AI-persona disclosure — **never editable** (no action accepts it) |
| `status` | text | e.g. building / ready |
| `createdAt` | timestamp_ms | |

### `promo_clips` — one row per clip (promos and reactions)
| Field | Type | Notes |
|---|---|---|
| `id` | integer PK | |
| `characterId` | integer FK → characters | |
| `topic`, `script` | text | `script` is the Writers'-gated script as spoken |
| `format` | text enum: `demonstration` \| `story` \| `howto` | no hard-sell format exists, deliberately |
| `style` | text enum: `personal` \| `whiteboard` | |
| `kind` | text enum: `promo` \| `reaction` | migration 0004; reactions carry `sourceClipUrl` + `sourceNote` |
| `durationSec` | real (nullable) | ready clips are 15–30s, enforced at write-back |
| `status` | text | queued / rendering / ready / failed |
| `mediaBlobKey`, `posterBlobKey` | text (nullable) | blob references; read paths resolve them to URLs |
| `captionBlobKey` | text (nullable) | **migration 0010** — the timed WebVTT caption track's blob reference. Required for ready (see gates below) |
| `disclosureText` | text | copied from the character at creation |
| `disclosureBurnedIn` | boolean | ready refuses unless true |
| `writersGateStatus` | text enum: `pending` \| `pass` \| `rewritten` \| `failed` | migration 0006; with `writersGateNote` + `writersOriginalScript` |
| `retired` | boolean | Dave's veto exhibit flag (migration 0007) — record never deleted, excluded from packaging/scheduling/counts |
| `approved` | boolean | migration 0008 — the approval gate for scheduling |
| `scheduleStatus` | text enum: `none` \| `queued` \| `scheduled` \| `posted` \| `failed` | with `scheduledFor`, `schedulePlatforms` (JSON), `smsItemId`, `scheduleNote` |
| `error`, `engineNote` | text (nullable) | honest failure reason / the lanes + gates that actually ran |
| `createdAt` | timestamp_ms | |

### `jobs` — the executor queue
| Field | Type | Notes |
|---|---|---|
| `id` | integer PK | |
| `kind` | text enum: `anchor` \| `clip` \| `reaction` \| `package` \| `schedule` \| `ralph` (+ `replication-kit` added by this kit's wiring) | |
| `characterId`, `clipId` | integer FK (nullable) | |
| `status` | text enum: `queued` \| `claimed` \| `done` \| `failed` | |
| `dedupeKey` | text | per-job dispatch dedupe (`vis-anchor-char-<id>-job-<id>`, `vis-clip-…`, `vis-reaction-…`, `vis-package-…`, `vis-schedule-…`, `vis-ralph-…`) |
| `claimToken` | text (nullable) | migration 0009 — fresh token per claim; stale claims (no write-back for 1 hour, `STALE_CLAIM_THRESHOLD_MS = 60 * 60 * 1000`) become claimable again and the old token's write-backs are refused |
| `summary`, `costSteps` (JSON), `error` | text | cost steps are labeled estimates |
| `claimedAt`, `createdAt` | timestamp_ms | claims are FIFO by `createdAt` |

### `ralph_messages` — the per-clip customize thread (migration 0008)
`id` · `clipId` FK · `role` enum `user` \| `ralph` · `body` · `createdAt`.

### `package_requests` — handoffs to Social Media Studio packaging
`id` · `clipId` FK · `status` enum `queued` \| `filed` \| `failed` · `captionBlobKey` (nullable, migration 0010 — the clip's caption reference copied at handoff, as a structured field, never inside the note) · `note` (the clip's disclosure line, ONLY the disclosure line) · `createdAt`.

### Replication tables (added by this kit's wiring, following the house pattern)
- `replication_kits` — one row per kit-generation job: status, the kit page URL written back on completion (https only; never a local path, never a zip URL), createdAt.
- `replication_manifest` — the single stored manifest the Replicate panel renders from (skills, KEYS rows names-only, actions, schema summary, crons, executor note). The panel renders ONLY from this row — it never guesses.

## Migrations (additive only, in order)
`0001_initial` · `0002_studio_tables` · `0003_creator_types_styles_and_character_sheet` · `0004_reaction_clips` · `0005_story_arc` · `0006_writers_gate_and_beveled_phone` · `0007_clip_retired_flag` · `0008_howto_approval_scheduling_and_ralph_thread` · `0009_add_claim_token_to_jobs` · `0010_add_caption_track_to_clips_and_package_requests` · plus the replication migration added with this kit's wiring (next number in sequence).

## Published action surface

**The Studio's 21 actions** (read back live, 2026-12-08):

Member-facing: `getStudio` (board: stat tiles + every character with clips) · `getCharacter` · `createCharacter` (text brief only; composes block + sheet, sets the built-in disclosure, queues the anchor job, dispatches in the same call) · `updateCharacter` (disclosure field is NOT in its schema — it can never be changed) · `deleteCharacter` (with its clips, jobs, package requests) · `generateClip` (demonstration / story / howto × personal / whiteboard; Writers gate runs before dispatch) · `queueReaction` (sequenced: source first, in full, then the response) · `queuePackage` (records the handoff request; note = disclosure line only; copies the caption reference onto the request) · `approveClip` (the gate for scheduling; refuses retired / not-ready) · `schedulePost` (approved ready clips only; queues the schedule job + dispatches) · `sendRalphMessage` / `getRalphThread` (customize thread) · `retireClip` (veto exhibit flag; record never deleted).

Executor-facing: `claimNextJob` (FIFO + stale-claim reclaim; returns the claimToken) · `recordAnchorResult` (master anchor + locked Fish voiceRef) · `recordClipResult` (media + poster + **caption track required for ready** + disclosure-burned-in required; refuses on Writers-gate failure or ASR repetition) · `recordClipCaptions` (backfill an existing clip's WebVTT; refuses retired clips; touches ONLY the caption reference) · `recordPackageResult` · `recordScheduleResult` (Social Media Studio item id + scheduled/posted) · `recordRalphReply` (applies any script/topic change to the clip record) · `recordJobFailure` (the real reason, always).

**Replication actions added by this kit's wiring (4):** `getReplicationManifest` (the stored manifest, fast, no generation) · `queueReplicationKit` (job row; the owner's agent assembles + writes back) · `completeReplicationKit` (write-back: https kit page URL only) · `getReplicationKitStatus`.

## Gates that live in the schema's enforcement (not just in copy)
- Ready requires `disclosureBurnedIn = true` **and** a caption track (`captionBlobKey` set via `recordClipResult`'s required caption file) — both refusals are in the write-back action.
- Ready requires the Writers' Room gate to have passed (or been rewritten + passed) and ASR repetition QA clean.
- Scheduling requires `approved = true` and `status = ready` and not retired.
- Retired clips are refused by approve / schedule / package / caption-backfill alike.
- A write-back carrying a stale claim's token is refused.
