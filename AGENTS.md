# AGENTS.md

## Skills (progressive disclosure — full text loads only when a task matches)

- **transcription-with-music-id** — Transcribe audio on pink with faster-whisper while preserving timed segments, then identify songs by cutting 25-second probes on a fixed +90/+150/+210 grid into the music lane's inbox and running its single matcher strictly sequentially. Finalize with inline ♪ markers and a Songs block under strict wording discipline, with skip-list and labeled-partial handling for corrupt files. Full text: HyperNexus /api/skills/read?name=transcription-with-music-id (storage: skill-mining library, projects/transcribeme/transcription-with-music-id/)
