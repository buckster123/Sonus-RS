# Demand pull: reference audio for NeuralSymphony's Dream voice

Filed 2026-08-04 by the NeuralSymphony M3 build. BACKLOG.md parks
`upload_audio` (`SUNO_FILE_API_BASE` + `POST /generate/upload-cover`) as
"as demand pulls" — **this is the pull.**

NeuralSymphony-RS composes deterministic MIDI from a CerebroCortex memory
graph and renders an instant WAV (`ns-synth`). Its Dream voice
(`neuralsymphony produce`, MCP `ns_render_full`) currently conditions Suno
with distilled style text + `style_pct`/`weirdness_pct` only. Andre's
intent (pinned in NeuralSymphony's PRD §2, 2026-08-04): **pass the Echo
rendering itself as reference audio, so the produced track inherits the
graph's actual harmony — not just a text description of it.**

What NS needs from Sonus, when it lands:

- A tool accepting a local audio file path (the Echo WAV/MP3) as
  generation reference — upstream's upload → cover flow.
- An influence weight, if upstream exposes one.
- Nothing else: NS already handles compose/distill/poll/download.

Until then NS documents the limitation honestly and stays text-only.
