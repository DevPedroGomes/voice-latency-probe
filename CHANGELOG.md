# Changelog

## Unreleased

- First measurement of a production agent, with the record in `examples/gom-production-2026-12-12.jsonl` and its turn labels in `examples/gom-labels.json`.
- A second production run after upgrading the agent to LiveKit Agents 1.9.2, in `examples/gom-production-2026-12-12-livekit-1.9.2.jsonl`, and a before-and-after chart.
- README: install steps, the production results and the method note on matching the agent's own number to a turn.

## 0.1.0

- `voice-probe call`: a synthetic caller that speaks in real time and records timings on one clock.
- `voice-probe analyze`: voice to voice, end of turn, reply, agent and delivery, plus the agent's own number against the caller's.
- `voice-probe compare`: two runs at the median.
- `voice-probe fake-agent`: an agent with known delays, used by CI to check the probe against a real LiveKit server.
