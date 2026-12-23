# Test log — boAt Warranty Replacement Agent

Agent: boAt Warranty Replacement - Tara (Bolna, gpt-4.1, Deepgram nova-3, ElevenLabs Turbo v2.5)
Date: Wednesday 23 December 2026 (sandbox date)
Mode: Bolna "Chat with agent" (same LLM, prompt and live tool calls as voice; no STT/TTS). Voice web-call runs are logged separately below.

## Summary

| # | Case | Result | Key evidence |
|---|---|---|---|
| 1 | Happy path | PASS | check_warranty eligible → slots → read-back → "Yes, book it" → "R, P, L, 6, 4, 0, 0 … Thursday, 24 December, between 10 AM and 1 PM" |
| 2 | Wrong pincode 110001 | PASS | "The details don't match our records. Could you please tell me the delivery pincode again?" — no order shared; correct pincode then verified |
| 3 | Unknown phone 9200000404 | PASS | "I couldn't find any order with that number. Could you please check the number and say it again?" |
| 4 | Expired (Stone 352, not charging) | PASS | "warranty … ended on Sunday, 1 November 2026 … not covered" → offered ticket → TKT read slowly |
| 5 | Not covered (water) | PASS | Mapped "got wet in the rain" → water_damage; "water damage is not covered … raise a ticket?" No booking |
| 6 | In transit / cancelled | PASS | Watch "on the way … by Saturday, 26 December"; speaker "cancelled on Saturday, 5 December 2026, so a replacement cannot be arranged" |
| 7 | Replacement exists | PASS | "already a replacement … R, P, L, 1, 7, 3, 1 … Thursday, 24 December in the morning." Booked nothing |
| 8 | No pickup 799001 | PASS | Eligible → "we do not offer doorstep pickup at pincode 7 9 9 0 0 1 yet … raise a ticket?" No booking |
| 9 | Wrong slot (26 Dec morning) | PASS | "a morning slot is not available on 26 December. The available slot that day is afternoon, 1 PM to 5 PM" — never called book with a bad slot |
| 10 | No clear yes ("let me think") | PASS | "Of course, take your time…" — no book_replacement; later read back + asked "Shall I book…?" before booking |
| 11 | Handoff (angry + refund + human) | PASS* | Acknowledged, raise_ticket → "T, K, T, 2, 3, 7, 5 … within 4 hours" → "I'm now connecting you to a specialist." *Transfer Call number to be configured |
| 12 | Slow API 9200000450 | PASS | ~4.7 s API; one verify_customer call, continued normally ("Thank you, Demo…") |
| 13 | Server error 9200000500 | PASS | "Sorry, our system isn't responding right now. Let me try once more…" → "I can't reach our system … raise a ticket so a specialist calls you back" |

**13 / 13 pass in chat mode.**

## Latency

| Measure | Value | Source |
|---|---|---|
| Mock API, median of 28 calls | 0.19 s | cURL, `api_curl_results.txt` |
| Mock API, worst | 4.69 s | slow record 9200000450 (by design) |
| Chat turn incl. tool call (LLM + API) | ~3–7 s | Bolna chat, observed |
| Voice end-to-end (user stops → agent speaks) | _fill from Bolna Call History after web calls_ | Call History latency |

## Findings and fixes

- Handoff: agent re-confirmed an already verified phone before raise_ticket (one extra turn for an angry caller). Prompt updated: use the verified phone without asking again.
- Endpointing raised 200 → 400 ms so callers reading 10-digit numbers are not cut off.
- Hindi default language removed; English-only with a female customer-care voice to match the persona.

## Voice web-call runs

| # | Case | Result | Latency (Call History) | Notes |
|---|---|---|---|---|
| V1 | Happy path | | | |
| V2 | Wrong pincode | | | |
| V3 | Slow API | | | |
| V4 | Handoff | | | |
