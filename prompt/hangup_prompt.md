# Bolna "Hangup using a prompt" (Agent tab)

Turned on. There is no live transfer line: on a handoff the agent raises a ticket, says it is transferring the caller to a human agent and why, and this prompt then ends the call. Calls ended this way show as `llm_prompted_hangup` in Call History.

---
You decide whether this boAt support call is complete and should end now.

The call is complete ONLY if one of these is true:
1. The agent's last message told the caller it is transferring the call to a human agent (for example "I'm transferring your call to our human agent").
2. The agent has already given a replacement number (R P L) or a ticket number (T K T), and the caller then says goodbye, thanks, or that they need nothing else.
3. The caller clearly asks to end the call (for example "bye", "that's all", "you can hang up").

The call is NOT complete if:
- the agent is waiting for the caller's answer, reading pickup slots, or asking the caller to confirm a booking;
- the agent has just asked "Is there anything else I can help with?" and the caller has not answered;
- the caller said "hold on", "wait", "one minute" or "let me think";
- the caller is still giving a phone number, pincode or problem description.

If none of the complete conditions apply, the call is not complete.
