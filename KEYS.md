# KEYS — Virtual Influencer Studio

**The rule: kits list keys, kits NEVER contain keys.** Every value enters only through the recipient's own secure entry (their platform's secure entry page / secret store) and lands in *their* secure storage. Never in chat, never in a file, never inside the Space. The Space holds NO keys — the owner's agent executes through its own connectors via queue + write-back.

Derived from the Space's actual connectors and executor lanes (audit 2026-12-08), starting from the house KEYS-REGISTRY — only the rows this Space uses. Services the Space does **not** use (Exa, Starimg, Upload-Post, Whop, Telegram, and the rest of the registry) are deliberately **not** listed: this Studio has no research lane, no direct-posting lane, and no storefront.

| # | Service / Key | Used for in THIS Space | Req? | Where you get your own | Start cost | Verification (your agent runs this) |
|---|---|---|---|---|---|---|
| 1 | **Muse account + Plunder & Riffle (P&R) MCP key / bridge** (registry row 1) | The hosted Space itself: board, characters, clips, jobs, Ralph threads — every hosted action runs through the gateway on your member record. Also the door to **Social Media Studio** (package + schedule-to-post handoffs), which is a Space on the same record. | **Required** | Join via Whop (Plunder & Riffle) → connect in your Muse app (bridge code flow) → key issued to your member account | 100 free credits/mo; packs $0.01/credit; BYOK calls 1 credit (house registry figures — re-verify on the service's page at build time) | `list_my_spaces` (or `list_my_offers`) through the bridge returns your record, and the Virtual Influencer Studio + Social Media Studio Spaces are visible on it |
| 2 | **Fish Audio API key** (registry row 2) | The character's locked voice reference (non-on-camera narration only — never dubbed over a performance) and **ASR transcription** for the mandatory post-render QA (ASR the finished audio, compare to the gated script, repetition check). Connector: Fish Audio REST API, host `api.fish.audio`, bearer key. | **Required** for any clip lane | fish.audio → sign up → API key under the API keys page (fish.audio/app/api-keys) | Free account to start; usage-based after (house registry figure — re-verify at build time) | One TTS call with a locked reference_id returns audio, AND one ASR transcript of a short clip returns text |

## Capabilities that are NOT keys (do not go hunting for one)

| Capability | What it is in this Space | How the recipient gets it |
|---|---|---|
| **Image generation** (the ONE master anchor portrait per character) | The executor's house image lane: the anchor is composed from the characterBlock verbatim + characterSheet word-for-word | Your own agent's built-in image-generation capability on your own account. No separate key is listed because the original's lane names none — if your agent has no image generation, the anchor lane stays off and that is reported, not worked around. |
| **Video generation** (performed on-camera segments, Joe base in color) | The executor's media lane (on the original it surfaces as the agent's `media.generate_video` capability) | Your own agent's built-in video-generation capability on your own account. Note from the original's records: this lane has a daily budget — a `video_daily_budget_exhausted` refusal is a real, honestly-recorded failure, retried when the limit resets, never faked around. |
| **ffmpeg** (clip assembly, caption burn-in, beveled-phone composite where used, VTT timing) | Local tooling on the executor's machine | Install ffmpeg locally (shell capability). Verify: `ffmpeg -version` returns. |
| **Temp-page publishing** (the here.now page a schedule/package handoff publishes the clip on first) | House delivery surface used by the executor's schedule/package steps | No key — the anonymous publish route the executor already uses. A page that must live 7 days goes on the owner's own surfaces, not anonymous temp pages. |
| **Your agent's own LLM** (Writers' Room gate drafting, Ralph replies, script work) | Inference runs in the creating call and in the executor — the Space itself runs no inference | Your agent's own model access on your own account/billing. No separate key is named because the original's design uses the agent's own session inference. |

## How each key enters

Your agent shows a secure entry page → you paste the key there → it lands in your secure storage / connector registration. Read-back only ever shows saved-or-not. You can delete a key at any time. A key value in chat, in a file, or baked into the Space is a defect to fix, not a shortcut.
