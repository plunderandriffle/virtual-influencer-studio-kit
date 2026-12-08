# Build Virtual Influencer Studio outside Muse — Agent37 / any-agent path

Generated from the house `AGENT37-BUILD-TEMPLATE.md` (v1.4.0) at kit assembly, filled from the live audit of the original Space (2026-12-08). This file is the kit's non-Muse build path. The Muse path stays in `BUILD-PROMPT.md`; this file never contradicts it — where they differ, the difference is the platform, never the rules.

## Standing brief (load this first, verbatim rules)

You are building Virtual Influencer Studio for its owner, the person who handed you this kit, on your own instance/host — not inside Muse. You work from this kit only.

RULES THAT DO NOT BEND
- Nothing publishes, sends, or spends without the owner's explicit approval for that specific item. One yes is one item. Silence is not acceptance.
- Never invent a number, metric, testimonial, or result. Anything you cannot verify is labeled Unverified.
- Keys are names-only in this kit. Each value enters only through your platform's own secret store (instance env / secret config) — never chat, never a file in the repo, never a log.
- Read-back or it didn't happen: every step below closes on a check you can run from a shell or over HTTP. If a check fails, stop, report what it showed, and name the one unblocking step.

## What you are building INSTEAD of a Muse Space

A Muse Space cannot be created outside Muse — so you do not build one. You build the equivalent, per the Lane B pattern:

- **The app/service:** a small web service + job queue on this instance implementing the kit's schema (`SCHEMA.md`) and action contract as HTTP endpoints, with a board UI matched against the kit's `screenshots/` and built only from the bundled `design_engine` contract values (warm skin — the tokens ship inside that skill folder's method; apply the same values in your own CSS). The service holds the five tables (characters, promo_clips, jobs, ralph_messages, package_requests) in a local SQLite database — structure from SCHEMA.md, starting empty.
- **Queue + write-back shape:** the service queues jobs; you (the agent) execute them with your own tools/connectors (image generation, video generation, Fish Audio, ffmpeg — see KEYS.md) and write results back to its store — the same shape the Space uses, on your host. Instant dispatch = your service notifies you (webhook or a watched queue file) when a job lands; the 5-minute sweep = a cron entry on this instance running your claim loop.
- **The shell/panel:** there is no Muse shell here. You present state and results in this chat / the service's own pages. Where the kit's Muse path reads the member record through the P&R bridge, you do the same **only if** this instance is wired with the owner's per-member bridge token (MCP client → bridge, scope enforced server-side); otherwise those steps run in the kit's scoped/local lane and you say so plainly.

Per-piece mapping (from the audit — one row per Muse-only piece of the original):

| Muse piece | What you build/use instead | Verification outside Muse |
|---|---|---|
| Space creation + hosting | The equivalent web service on this instance (your HTTPS port), schema + screenshots as the spec | HTTP 200 on its URL + the board loads with the honest empty state (0 characters, 0 clips) |
| Space actions surface (21 actions) | Service endpoints (or CLI commands you expose) implementing the same contract from SCHEMA.md — including the ready gates, the disclosure-schema exclusion, and the claimToken/stale-claim rules | Run the primary flow over HTTP: create character → anchor job appears in the queue → generate clip → read the clip row back with media + caption fields set |
| Hosted gateway actions (credits, member record) | Bridge MCP tools if this instance is wired with the owner's bridge token; else the scoped lane — the service runs entirely on the owner's own keys and no credits are spent or claimed | Bridge read-back (`list_my_spaces` returns the owner's record), or the lane stated plainly in your setup report |
| Super Muse shell | This chat + the service's own pages | State shown to the owner in chat + read back from the service over HTTP |
| Social Media Studio handoff (package / schedule) | If the owner is bridge-connected: the same hosted Studio via the bridge. If not: your service prepares the identical package (temp page + disclosure-only note + the VTT embedded as a `mov_text` subtitle stream in the file) and holds it as a draft for the owner's own posting lane — it never posts by itself | `ffprobe` on the handed-off file shows the subtitle stream; the package/schedule result is read back on the clip record in your service |
| The Replicate panel | A page in your service rendering the same stored manifest (skills, KEYS names-only, actions, schema summary) with a copyable build prompt (this kit's BUILD-PROMPT.md) | The page renders from the manifest data (change a manifest value in a test copy → the page changes); no URL is shown for a repo/page that doesn't exist |

## Capabilities you need (all generic)

shell · git · python 3 · ffmpeg (media work — this kit names it) · an MCP client (only for the bridge-connected lane) · REST/HTTPS calls · file read/write · image generation and video generation capabilities on your own account (the anchor + performed-segment lanes — see KEYS.md; if your instance has neither, stop and report which is missing — never substitute a guess or a lesser render).

## Provisioning notes (Agent37)

- One instance per owner — sessions are not a security boundary.
- Provision a Hermes instance on the owner's own Agent37 account and LLM route (Agent37 dashboard/API, or the house `a37llm provision` route when the house provisions it — born on the owner's LLM, never a bare managed instance), Hermes config applied + read back, context compression cap set (house standard: 200k) and verified in the config read-back.
- This brief is the instance's first instruction (the gateway has no system-prompt field — prepend it to the first turn) and its hash is recorded by the giver; later edits are new versions.
- Keys the build needs live in the instance's own store only (see KEYS.md — names and routes; values never travel in this kit). The Fish Audio key is the one true API key this build needs beyond the owner's agent account; the P&R bridge token, if the connected lane is used, is per-member and lives in the instance's store the same way.

## Build checklist (from the kit's BUILD-PROMPT, in order)

0. **Onboarding Audit** — run the kit's ONBOARDING-AUDIT.md as written (skills have/missing/fallback, keys connected/skipped/unverified), with one substitution: where it names Muse's secure entry, use this platform's secret store (the rule — values never in chat/files — is identical). "Skills" here = this kit's bundled instruction folders: load each SKILL.md as instructions in your own format and verify you can follow it. End with the setup report; wait for the owner's go.
1. **Service + schema** — create the database with the five tables from SCHEMA.md (additive migrations, in the kit's order) and the board UI from the screenshots + `design_engine` values. *Verification:* shell — the schema file/PRAGMA read-back lists all five tables with the caption fields (`caption_blob_key` on promo_clips and package_requests) present; HTTP 200 on the board with the empty state.
2. **Action contract** — implement the endpoints from SCHEMA.md, including: create composes block + sheet and excludes disclosure from update; the Writers' Room gate (repetition detection is deterministic string work — implement it as a function and unit-test it on a repeating sample); the ready gates (disclosure burned in + caption track + gate pass + ASR QA + 15–30s); approve-before-schedule; retire refusals; claimToken + 1-hour stale reclaim. *Verification:* shell/HTTP — a repeating script is refused/stored failed; a ready write-back without a caption file is refused; a stale-token write-back is refused. Show the three refusal outputs.
3. **Executor loop** — the claim/work/write-back loop from EXECUTOR.md as a script on this instance + a 5-minute cron entry; instant dispatch via your service's job notification. *Verification:* queue a throwaway anchor job; the loop claims it (claimToken recorded), works it, writes back; delete the throwaway character. Read the cron entry back.
4. **Production lane proof** — one real clip end to end per EXECUTOR.md (anchor from block+sheet via your image capability; Fish voice lock, narration only; gated script; performed segments via your video capability, fresh from the ONE anchor; ffmpeg assembly 720×1280 with burned-in captions + disclosure; poster; the full QA list; timed WebVTT from the gated script + ASR timing, escape-scanned). *Verification:* `ffprobe` the finished file (720×1280, duration 15–30s, audio present); the clip row reads back ready with media, poster, and caption references set; the WebVTT file parses (header + cues inside the duration).
5. **Handoff lanes** — package (temp page + disclosure-only note + `mov_text` embed) and schedule (approval gate first; bridge route if wired, else the held-draft lane above). *Verification:* `ffprobe` shows the subtitle stream in the packaged file; the schedule result (item id or the held-draft state) reads back on the clip record.
6. **First win:** the owner creates a character from a text brief and gets their first gated clip — anchor generated, script through the Writers' Room gate, one performed 15–30s clip rendered fresh from the master anchor, disclosure burned in, caption track attached, all read back on the board. Run it end to end on the equivalent you built; read the result back and show the owner.

## What this path cannot do (state honestly)

- It does not create a Muse Space, and the copy does not appear in anyone's Muse shell. It is the same job, on the owner's own host, under the same rules.
- Without a bridge connection, there are no hosted gateway actions, no engine credits, and no hosted Social Media Studio: the package/schedule lanes run in the held-draft form above, and the copy does not appear on the owner's Plunder & Riffle member record. The on-ramp in the kit README (bridge code → connect → keys via secure entry, after the first win) is how that changes.
- The Ada bot / Telegram reaction route that also calls the original's `queueReaction` is a house bot surface; it has no equivalent in this path and is not rebuilt here. Reactions inside your service (paste a clip link on the board) are the equivalent.

## Report back (when done)

What was built + its URL · the first-win read-back · keys connected/skipped (names only) · anything labeled Unverified · the one next action for the owner, in one sentence.
