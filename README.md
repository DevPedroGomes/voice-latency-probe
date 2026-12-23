# voice-latency-probe

[![CI](https://github.com/DevPedroGomes/voice-latency-probe/actions/workflows/ci.yml/badge.svg)](https://github.com/DevPedroGomes/voice-latency-probe/actions/workflows/ci.yml)

A synthetic caller for LiveKit voice agents. It joins a room like a person would, speaks in real time and measures, on its own clock, how long the agent takes to answer. Then it splits each turn into end of turn, agent and delivery.

I built it because the number my agent reported was not the number a caller felt.

## What it found on a production agent

I pointed it at Gom, the voice agent on the public demo of my company, Gomio ([voz.gomio.com.br](https://voz.gomio.com.br)). Gom runs LiveKit Agents on a VPS, with Deepgram Flux deciding the end of turn (eager end of turn at 0.4, so the LLM starts early), Gemini 3.1 Flash-Lite through LiveKit Inference and Cartesia Sonic 3.5. It publishes the SDK's own per-turn total, `e2e_latency`, on the data channel. That is the number its dashboard shows.

I ran the same 6 calls twice on 12 December 2026: on LiveKit Agents 1.8.2, then again after upgrading Gom to 1.9.2.

| Milliseconds, p50 / p90 | 1.8.2 | 1.9.2 |
|---|---|---|
| **What the caller heard**, every turn (42) | **2390 / 3258** | **2295 / 3157** |
| Turns where the agent reported a total | 19 of 42 | 17 of 42 |
| What the agent reported, on those turns | 1380 / 2628 | 2314 / 3219 |
| What the caller heard, same turns | 2945 / 3502 | 2768 / 3406 |
| **Caller minus agent**, same turns | **1359 / 1708** | **296 / 507** |
| End of turn as the agent reported it | 1 to 5 on every turn | 1086 / 1451 |
| End of turn as the caller measured it, same turns | 1093 / 1389 | 1092 / 1354 |

![Per turn, what the caller heard and what the agent reported, before and after the upgrade](docs/img/gom-production-2026-12-12-before-after.png)

What it showed:

1. **On 1.8.2 the agent's number left out the end of turn.** The SDK put the end-of-turn delay at 1 to 5 ms, while the caller saw the agent close the turn 1093 ms after the last word at the median. Add the 207 ms the voice took to arrive and that is about the 1.36 s the agent's number read short.
2. **The upgrade fixed the number and left the wait alone.** LiveKit Agents 1.8.11, released on 5 November 2026, had already changed the Deepgram plugin to send the time the speech ended; Gom was five weeks behind it. On 1.9.2 the agent's end of turn matches the caller's at the median (1086 and 1092 ms), and its total is 296 ms short at the median and 613 ms at most. What is left should be the trip from the agent to the caller, which the agent cannot see. What the caller heard moved by 96 ms at the median, within the noise between two runs.
3. **It still reports less than half the turns.** 19 of 42 on 1.8.2 and 17 of 42 on 1.9.2. The missing ones are the turns where the LLM called a tool and the engine spoke the line, the turns answered by a rule with no LLM, and every goodbye. On 1.8.2 the slowest turn of the run, a goodbye at 4963 ms, was one of them.
4. **One turn does not compare.** On 1.8.2, one turn was answered in two messages. The caller heard the first one 3329 ms after it stopped talking. The metric came only with the second message and read 16837 ms: the time from the caller's final transcript to the start of that second message, 16.82 s on the caller's clock. So the metric was right about the second message, and the 13.5 s gap comes from pairing it with the first one, not from an error in the agent. The 1.9.2 run had no reply in two messages, so this case is untested there.
5. **On 1.8.2 the agent's stages did not add up.** On 5 of the 19 reported turns its total was smaller than its own time to first token, which fits a total that starts after the eager end of turn has already started the LLM. On 1.9.2 none of the 17 did.

On one 1.9.2 turn the `speaking` state arrived 3.45 s after the agent's voice. That throws off the split by state for that turn (agent 5507 ms, delivery −3451 ms), as [docs/method.md](docs/method.md) warns. Voice to voice and the reply stage do not use the state.

The blind spot is not new. On 30 October 2026 the same agent, then on 1.8.2 without eager end of turn, measured the same way with the harness this tool grew out of, came out at 3153 ms p50 and 4366 ms p90 from the caller over 42 turns. Its own number covered 17 of them and read 0.95 s low at the median.

**The sample.** 6 calls on 1.8.2 from 12:03 to 12:16 and 6 on 1.9.2 from 12:47 to 13:00, Brasília time (15:03 to 16:00 UTC), one at a time, in the same kind of room the demo page opens (a `web-` room with automatic dispatch), over WebRTC. The upgrade went out at 12:46 and changed only the LiveKit packages and their dependencies. Two scripts of 7 turns in Brazilian Portuguese, alternated: a question, a callback request, a name, a phone number dictated in groups, a yes, a reason, a goodbye. The voice is macOS `say` (Luciana), from a Mac in Brazil to the agent's LiveKit Cloud project. Before each run, no process in the agent's container had memory in swap, which had once caused a slow cold start. 42 turns per run is a small sample: p95 is close to the second largest value, so the table stops at p90.

The records are in `examples/`, with data packets trimmed to the rule code and the latency fields and no transcript text. These reproduce the numbers:

```bash
voice-probe analyze examples/gom-production-2026-12-12.jsonl --labels examples/gom-labels.json
voice-probe analyze examples/gom-production-2026-12-12-livekit-1.9.2.jsonl --labels examples/gom-labels.json
voice-probe compare examples/gom-production-2026-12-12.jsonl examples/gom-production-2026-12-12-livekit-1.9.2.jsonl
```

<details>
<summary>Output on 1.8.2</summary>

```text
6 calls, 42 turns sent, 0 unanswered, 0 with the agent talking over the caller

milliseconds                                    p50     p90     p95     min     max
caller: voice to voice                 n=42    2390    3258    4150    1375    4963
  LLM calls a tool, engine speaks      n=12    2300    2819    2902    1915    3004
  LLM writes the reply                 n=19    2945    3502    4243    1699    4689
  not reported                          n=6    2176    3802    4382    1657    4963
  rule, no LLM                          n=5    1668    1789    1819    1375    1849

stage: end of turn                     n=42    1132    1707    1719     494    2070
stage: reply (agent + delivery)        n=42    1288    2293    2764     373    4369
  by state: agent (LLM, tools, TTS)    n=42     991    1972    2538     218    4113
  by state: delivery                   n=42     256     488     501     140     539

agent reported a total on 19 of 42 turns
agent's own number                     n=19    1380    2628    4054     386   16837
caller, same turns                     n=19    2945    3502    4243    1699    4689
caller minus agent                     n=19    1359    1708    1775  -13508    2055
```

</details>

<details>
<summary>Output on 1.9.2</summary>

```text
6 calls, 42 turns sent, 0 unanswered, 0 with the agent talking over the caller

milliseconds                                    p50     p90     p95     min     max
caller: voice to voice                 n=42    2295    3157    3305    1607    5494
  LLM calls a tool, engine speaks      n=13    2295    2574    2744    1932    2921
  LLM writes the reply                 n=17    2768    3406    3938    1878    5494
  not reported                          n=6    2189    2536    2574    1607    2612
  rule, no LLM                          n=6    1718    1832    1866    1640    1901

stage: end of turn                     n=41    1120    1556    1640     485    1719
stage: reply (agent + delivery)        n=41    1188    2031    2175     469    4207
  by state: agent (LLM, tools, TTS)    n=41     809    1771    1994     115    5507
  by state: delivery                   n=42     400     477     503   -3451     575

agent reported a total on 17 of 42 turns
agent's own number                     n=17    2314    3219    3590    1611    5054
caller, same turns                     n=17    2768    3406    3938    1878    5494
caller minus agent                     n=17     296     507     556      10     613
```

</details>

Each probe call went through Gom's real flow, so each one also delivered a test lead.

## Why measure from the caller

Metrics inside a voice stack start where that stack can see. In the LiveKit Agents 1.8.2 deployment this tool came from, with the STT deciding the end of turn, `e2e_latency` started at the STT's end-of-turn event. The wait for that event was left out. LiveKit Agents 1.8.11 fixed that for Deepgram, as the run above shows. Turns spoken with `session.say`, or answered by a rule with no model, still report nothing on 1.9.2, so the slowest and the fastest turns can both be missing from the dashboard.

A caller has neither blind spot. It knows when it stopped talking and when it first heard an answer. Both instants come from one monotonic clock in one process, so there is no clock to synchronize.

## What it measures

| Instant | Meaning |
|---|---|
| `t_speech_end` | The last voiced frame the caller sent. Trailing silence in the WAV does not count |
| `t_final` | The caller's final transcript came back on `lk.transcription`: the agent closed the turn |
| `t_speaking` | The agent's `lk.agent.state` attribute became `speaking` |
| `t_agent_voice` | The first frame received from the agent with voice in it |

| Number | Formula | Where the time goes |
|---|---|---|
| Voice to voice | `t_agent_voice - t_speech_end` | What the caller feels |
| End of turn | `t_final - t_speech_end` | VAD or STT deciding the person stopped, plus the path to the worker and back |
| Reply | `t_agent_voice - t_final` | Agent plus delivery. Needs no state attribute |
| Agent | `t_speaking - t_final` | LLM, tools and TTS |
| Delivery | `t_agent_voice - t_speaking` | Send buffer, network and jitter buffer |

Details and known errors are in [docs/method.md](docs/method.md).

## How I know the numbers are right

The repo includes an agent with known delays. It has no STT, LLM or TTS and needs no paid key: it waits for the caller's audio to go quiet, holds for exactly the configured times and answers with a tone. CI measures it against a real LiveKit server on every push, and the build fails if the probe does not recover the delays.

Results from one CI run on the GitHub runner, loopback to a local server, 8 turns each:

| Delay set in the agent | End of turn, measured p50 | Agent, measured p50 | Delivery p50 | Voice to voice p50 |
|---|---|---|---|---|
| 300 ms and 200 ms | 360 ms | 200 ms | 60 ms | 620 ms |
| 500 ms and 700 ms | 556 ms | 700 ms | 53 ms | 1309 ms |
| 800 ms and 1500 ms | 848 ms | 1500 ms | 54 ms | 2400 ms |

The agent stage came back within 2 ms in that run. The total read about 100 to 125 ms above the sum of the delays across runs, always above and never below: 50 ms is the caller's send queue, and the rest is the agent's own 50 ms queue plus the media path. The tests check that direction and a ceiling, since a symmetric tolerance would accept an error the instrument cannot make. A real caller's device has buffers of its own, so read this as the floor of the instrument. It matters less when you compare two runs, because it is in both.

Here is a run against the fake agent set to hold 800 ms before closing the turn and 1500 ms before answering, reporting a total on one turn in three. `voice-probe analyze examples/sample-run.jsonl` reproduces it with no keys and no server:

```text
1 calls, 8 turns sent, 0 unanswered, 0 with the agent talking over the caller

milliseconds                                    p50     p90     p95     min     max
caller: voice to voice                  n=8    2400    2410    2420    2400    2431
  not reported                          n=6    2400    2416    2424    2400    2431
  reported by the agent                 n=2    2400    2400    2400    2400    2400

stage: end of turn                      n=8     848     849     850     846     850
stage: reply (agent + delivery)         n=8    1553    1562    1572    1551    1581
  by state: agent (LLM, tools, TTS)     n=8    1500    1500    1500    1497    1500
  by state: delivery                    n=8      54      63      74      52      84

agent reported a total on 2 of 8 turns
agent's own number                      n=2    1500    1500    1500    1500    1500
caller, same turns                      n=2    2400    2400    2400    2400    2400
caller minus agent                      n=2     900     900     900     900     900

small sample (8 turns): p90 and p95 are close to the largest value measured.
```

It also misreports itself on purpose, the way a real stack can: its total leaves out the end of turn, and it can stay silent on some turns. The second calibration test checks that the probe catches both.

## Install

Python 3.12 or later.

```bash
git clone https://github.com/DevPedroGomes/voice-latency-probe
cd voice-latency-probe
python3 -m venv .venv && source .venv/bin/activate
pip install -e .
voice-probe --version
```

## Try it

Without a server at all, on the recorded runs:

```bash
voice-probe analyze examples/gom-production-2026-12-12.jsonl --labels examples/gom-labels.json
voice-probe analyze examples/gom-production-2026-12-12-livekit-1.9.2.jsonl --labels examples/gom-labels.json
voice-probe analyze examples/sample-run.jsonl
```

Against the fake agent, with a local server and no keys:

```bash
livekit-server --dev   # in another terminal; or the Docker image
export LIVEKIT_URL=ws://127.0.0.1:7880 LIVEKIT_API_KEY=devkey LIVEKIT_API_SECRET=secret
scripts/calibrate.sh runs
```

## Measure your own agent

You need WAV files with real speech, 48 kHz, mono and 16-bit, because your STT has to understand them. On macOS:

```bash
say -o utterances/01.wav --data-format=LEI16@48000 "Hi, what are your opening hours?"
```

Then call the agent. `--calls` repeats the whole script, each call in a new room:

```bash
voice-probe call utterances/ -o runs/before.jsonl --calls 6 --agent-name my-agent
voice-probe analyze runs/before.jsonl
```

Change something, measure again the same way, and compare at the median:

```bash
voice-probe compare runs/before.jsonl runs/after.jsonl
```

Useful options:

- `--agent-name` uses explicit dispatch. `--room-prefix` fits a dispatch rule by prefix.
- `--attr key=value` sets participant attributes your agent reads, such as a language.
- `--reported-field` names the JSON field your agent publishes on the data channel with its own total. The default is `total_ms`. Without it, the agent-versus-caller lines stay empty.
- `--labels rules.json` names kinds of turn from your agent's data packets, so a rule-answered turn and an LLM turn get separate rows.

```json
[{"field": "rule_code", "prefix": "CONFIRM", "label": "rule, no LLM"}]
```

The Gom run above used automatic dispatch by room prefix and an attribute for the language:

```bash
voice-probe call utterances/script-a -o runs/gom.jsonl --room-prefix web- --attr gomio.idioma=pt-BR
```

A real call has real effects. If your agent writes leads, books appointments or spends a daily cap, each probe call does that too, so point it at a test project.

## Limits

- **LiveKit only.** It reads LiveKit's attributes and streams. On Vapi or Retell you can reuse the method, not the tool.
- **WebRTC only.** No SIP. Phone audio at 8 kHz tends to make STT and end of turn slower, so a phone number can be worse than these numbers.
- **Synthetic speech is regular.** It has no hesitation and no "uh-huh", which affects end of turn in either direction.
- **It measures first voice, not quality.** A fast wrong answer scores well.
- **Small samples lie at the tail.** With 40 turns, p95 is about the second largest value. The report warns below 20.
- **It stops at the received frame.** It does not include a browser's or phone's output buffer.

## Development

```bash
pip install -e '.[dev]'
ruff check src tests && ruff format --check src tests && mypy
pytest -m "not integration"
pytest -m integration     # needs LIVEKIT_URL and a server
```

MIT licensed.
