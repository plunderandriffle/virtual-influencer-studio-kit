---
name: fish-audio-pace
description: "Set and verify a Fish Audio narration pace with the per-request prosody speed parameter (a speed multiplier from 0.5 to 2.0), measured from decoded audio instead of trusting voice settings, which have no measurable effect on rendered pace."
---

# Fish Audio pace control

## Know where the pace actually lives

- Set pace in the request, never in the voice, because Fish takes a per-request prosody object with a speed multiplier from 0.5 to 2.0 and a default of 1.0, documented on the Fish Audio SDK types page under Prosody and TTSConfig.

- Expect a voice's saved settings and its design prompt to have no measurable effect on rendered pace, because the evidence is consistent across two voices: the romance narrator was prompted near 0.85 to 0.9 and measured 184 wpm, and the sleep narrator was prompted at 120 to 130 wpm and measured 162 to 165 wpm.

- Expect an in-app speed edit on the voice to change nothing in API renders, because the sleep voice measured 162.4 wpm before Dave set 0.8 in Fish and 164.7 wpm after, which is run-to-run noise.

- Route around the local helper for pace work, because `fish tts` in the custom.fish-audio connector exposes text, reference-id, model, format and out only, with no speed parameter, verified from its help output on 2026-11-22.

- Call the Fish API directly when pace matters, following the connector's own auth pattern exactly and adding a prosody field with the chosen speed to the request body, and never print or copy a credential value while doing it.

## Measure the pace before trusting it

- Run a pace test on a fixed span of known word count before banking any episode, using the same span every time so measurements compare across attempts. The sleep channel standard span is the first 650 words of the episode narration file.

- Decode the test render fully with `ffmpeg` and divide the word count by the decoded duration in minutes, because MP3 metadata duration has hidden silent holes on this stack before and only a decode census is trusted.

- Compute the speed multiplier from the measured natural pace, not from the requested one, using target wpm divided by measured wpm. Worked example from the sleep voice: 127 divided by 164.7 gives 0.77.

- Gate banking on the measured number landing inside the product's accept band, and stop and report the measured pace when it falls outside. The sleep band is 120 to 135 wpm with 115 to 140 accepted, set against a 127 wpm lock.

- Verify the opening with ASR after any pace change, because the first spoken words must match the script opening with no labels or headings read aloud.

## Generate without tripping the account

- Run Fish generations strictly one call at a time, because six parallel jobs tripped an HTTP 429 concurrency cap during romance production while the sequential mop-up run hit zero.

- Keep narration text as pure spoken prose with no headings, labels, digits or expression tags, because structural text has been read aloud by this pipeline before and Dave ruled tags out for the sleep channel on 2026-11-22.

- Chunk long narrations at paragraph boundaries into roughly 800 to 1100 word pieces, decode-verify every chunk against its stated duration, and stitch with short silence gaps only after each chunk passes.

## Fall back to time-stretch only when the request path is closed

- Stretch a finished render with the `rubberband` filter in `ffmpeg` when no request-side control exists, holding pitch constant and computing the tempo from measured durations.

- Treat the stretch proof from 2026-11-22 as measurement-clean and ear-unproven: 236.85 seconds stretched to a decode-verified 304.711 seconds at 128.0 wpm, ASR matched the script opening word for word, no clipping and no introduced silence holes, and only a human listen can judge warble or softened transients on a sleep product.

- Prefer the native prosody render over any stretch whenever the API path works, because a native render carries no stretch artifacts by construction.

- Stop speed-hunting when the response turns non-monotonic, because the sleep voice measured 133.3 wpm at speed 0.79 and 132.2 wpm at 0.80, so no interpolation can thread a segment where a slower setting renders faster.

- Finish deterministically instead: render at the most central measured speed, measure the stitched episode, then set the final pace with one rubberband pass. On this ffmpeg build the rubberband tempo that slows a render to the target is target pace divided by measured pace, verified empirically (tempo 1.1 shortened a 20 second clip to 18.18 seconds, and Episode 5 landed at exactly 128.00 wpm with tempo 128 over 143.09). Episode 1 finished this way at exactly 128.00 wpm from a 141.08 wpm render with a 10.2 percent stretch, loudness on spec and ASR clean.

- Treat any stretch cap as a caution bound, not a quality law, because Episodes 2 to 4 rendered at 143 to 149 wpm and their corrective stretches of 13.7 to 16.2 percent were initially skipped under a 12 percent cap, leaving clean but out-of-band files that then needed a second pass from their saved chunks. Set the cap from the largest stretch a human ear has accepted on the channel, and keep the verified chunks so a correction never needs re-billing.

## Gate on the episode, not only on the span

- Expect pace at a fixed prosody speed to vary by passage, because Episode 1 of the sleep slate banked at speed 0.825 after its wind-down span tested at 138.6 wpm, yet the finished episode computed to 146.8 wpm overall with chunk-level pace ranging from about 137 to 156 wpm.

- Treat a span test as a calibration instrument only, and add an episode-level acceptance check after stitching: total words divided by narration minutes, with any silence gaps you inserted subtracted and the subtraction stated.

- Aim the span calibration below the episode target by the observed passage spread when the opening passage is a slow one, and report the episode number prominently whether it lands inside the band or not.

## Status of the method

- The prosody parameter, its range and its default are verified from Fish's own SDK documentation, linked from the Websites section.

- The request path is proven live as of 2026-11-22: a direct API call carrying prosody speed changed the measured pace on the first attempt, and the sleep voice calibration curve on a fixed 650-word span reads speed 1.0 at about 163.5 wpm, 0.86 at 142.1, 0.825 at 138.6 and 0.77 at 104.3, so the response is real, non-linear and steep between 0.77 and 0.86.

- The curve points are voice-specific measurements, not a Fish-wide law, so recalibrate per voice with the same fixed-span protocol instead of reusing another voice's numbers.

## Available connectors

- [Fish Audio](~/workspace/custom-connectors/custom.fish-audio/CONNECTOR.md) for the registered API access, the helper commands and the auth pattern the direct call must follow.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Fish Audio API types](https://docs.fish.audio/api-reference/sdk/python/types) for the Prosody object, the speed range and the from_speed_override helper. Read the Prosody and TTSConfig sections before writing a direct request.
