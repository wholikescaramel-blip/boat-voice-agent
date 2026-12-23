# APIs used by the agent

Base URL: `https://api-production-ace1b4c4.up.railway.app/v1` (mock boAt D2C API, Mesa class sandbox)
Auth: `Authorization: Bearer <class key>` on every call. GET takes query params; POST takes a JSON body.
Every response includes `message`, one sentence the agent can say aloud. Sandbox "today" is Wednesday 23 December 2026.

Measured from cURL on 23 Dec 2026 (28 calls): median 0.19 s, worst 4.69 s (the deliberate slow record 9200000450).

| # | Tool | Method + path | Params | When the agent calls it |
|---|---|---|---|---|
| 1 | verify_customer | GET /d2c/customers | phone, pincode | First, once it has both phone and pincode |
| 2 | get_order_status | GET /d2c/orders | order_id (BOAT-482301 or 482301) | Caller asks where an order is |
| 3 | check_warranty | GET /d2c/warranty | order_id, issue | Caller said which order and what is wrong |
| 4 | get_pickup_slots | GET /d2c/pickup-slots | pincode | Only after eligible:true and caller wants replacement |
| 5 | book_replacement | POST /d2c/replacements | order_id, issue, pickup_date (YYYY-MM-DD), slot | Only after read-back + clear yes |
| 6 | raise_ticket | POST /d2c/tickets | phone, reason, summary, order_id (optional) | Before any human transfer, or when stuck |
| 7 | Handoff (simulated, Bolna "Hangup using a prompt") | — | — | After raise_ticket for damaged_on_arrival, wrong_item, refund_request, angry_customer: agent announces the transfer to a human agent with the reason, then the call ends. No live transfer. |

`issue` values: no_sound, not_charging, bluetooth_pairing, battery_drain, physical_damage, water_damage.
`reason` values: damaged_on_arrival, wrong_item, refund_request, angry_customer (these two P1), other (P2).

## Responses and agent behaviour

| Tool | Response | Agent does |
|---|---|---|
| verify_customer | 200 verified:true | Greets by first name, lists orders |
| verify_customer | 200 verified:false | Asks for pincode again, shares nothing; after 2 fails offers ticket |
| verify_customer | 404 CUSTOMER_NOT_FOUND | Asks caller to check the number |
| verify_customer | 500 UPSTREAM_ERROR | Apologises, retries once, then offers ticket |
| get_order_status | 200 in_transit / cancelled | Reads expected delivery / cancellation date |
| get_order_status | 404 ORDER_NOT_FOUND | Reads ID back, asks again |
| check_warranty | 200 eligible:true | Offers free replacement pickup |
| check_warranty | 200 eligible:false (warranty_expired, not_covered, not_delivered) | Reads reason, no booking, offers ticket |
| check_warranty | 409 REPLACEMENT_EXISTS | Reads existing RPL and pickup, books nothing |
| check_warranty | 422 BAD_REQUEST field=issue | Re-maps words to a valid issue |
| get_pickup_slots | 200 serviceable:false | Offers ticket, no booking |
| book_replacement | 200 created | Reads RPL number one character at a time + window |
| book_replacement | 409 SLOT_NOT_AVAILABLE | Offers slots from `available` |
| book_replacement | 409 NOT_ELIGIBLE / PICKUP_NOT_AVAILABLE / REPLACEMENT_EXISTS | Reads message, no booking, offers ticket / reads open RPL |
| raise_ticket | 200 created | Reads TKT number + "within 4 hours" |
| raise_ticket | 422 BAD_REQUEST field=reason | Uses one of the five reasons |
| any | 401 UNAUTHORIZED / 503 PACK_NOT_RELEASED | Treated as a failure: apologise, offer callback |

Raw run of every case: `tests/api_curl_results.txt`.
