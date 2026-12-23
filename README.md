# boAt Warranty Replacement Voice Agent (MRS #4)

Inbound voice agent ("Tara") for a mock boAt support line. It verifies the caller, checks warranty and books a free replacement pickup, or raises a ticket and hands off to a human.

Case study for Mesa School. Mock API and mock data. Not affiliated with or endorsed by boAt.

**Talk to Tara (web call):** https://wholikescaramel-blip.github.io/boat-voice-agent/ — allow the microphone, then try mobile 9200000301 and pincode 560102.

## Contents

| Path | What it is |
|---|---|
| `prompt/system_prompt.md` | Full system prompt pasted into Bolna |
| `tools/1_verify_customer.json` … `6_raise_ticket.json` | Paste-ready Bolna custom-function JSON, one per tool (class API key filled in) |
| `tools/all_tools.json` | All six tools in one array |
| `tests/eval_set.md` | Eval set: 13 test cases with pass criteria |
| `tests/test_log.md` | Test results: pass/fail, latency, transcripts |
| `tests/api_curl_results.txt` | Raw cURL run of every endpoint and error code |
| `docs/api_reference.md` | Every API used, params, responses and how the agent handles them |

## Bolna configuration

| Setting | Value |
|---|---|
| Agent name | boAt Warranty Replacement - Tara |
| Agent ID | e570f166-8007-46b0-b25d-4f6993a607e0 |
| Voice engine | Cascaded (STT → LLM → TTS) |
| STT | Deepgram Flux (Multilingual), English and Hindi with mid-call switching; end-of-turn threshold 0.7, timeout 2000 ms; keywords: boAt, boat, Airdopes, Rockerz, Stone, Wave Call, neckband, pincode, replacement, double, triple |
| LLM | OpenAI gpt-4.1, temperature 0.2, 250 max tokens |
| TTS | ElevenLabs Eleven Turbo v2.5, voice "Anika – Customer Care Agent" |
| Endpointing | 1000 ms (callers pause mid-number and mid-sentence) |
| Silence check-in | After 5 s: "I'm still here. Take your time." Hang up after 30 s of silence |
| Tools | 6 custom functions |
| Handoff | Simulated: raise_ticket, agent says it is transferring to a human agent and why, then "Hangup using a prompt" ends the call (`prompt/hangup_prompt.md`). No live transfer number. |

## API

Base URL `https://api-production-ace1b4c4.up.railway.app/v1` · Auth `Authorization: Bearer <class key>` (class key from the assignment deck; in Bolna it sits in each tool's `api_token`).

The Bolna account API key is **not** in this repo, on purpose.
