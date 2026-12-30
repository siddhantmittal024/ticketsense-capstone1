# TicketSense: order-desk ticket triage for Kartly

Mini Capstone 1, AI Forward Deployed Engineering (IIT Delhi x Varsity by InterviewBit).
Built by Siddhant Mittal.

Kartly is an online shop in India that gets about 5,000 order-desk messages a day.
TicketSense reads each message, labels what the customer wants, resolves the routine
ones using tools, and sends everything else to a person. The one rule it must never
break: **never tell a customer something that is not true in Kartly's systems.**

Everything is in one notebook: `SIDDHANT_MITTAL_FDE_MINI_CAPSTONE_1.ipynb`
(saved with outputs from a full run).

## What it does

1. **Labels the intent** of a message: 12 order-desk intents plus `OTHER`.
2. **Runs a small agent** for tickets that can be solved with tools: track an order,
   cancel an order, start a refund, check a refund.
3. **Verifies every reply** against what the tools returned before it is sent. If a
   reply contains an order id, amount, date or claim that the tools did not show, it is
   replaced by a holding message and the ticket goes to a person.
4. **Runs under free-tier limits** with async batching, retries and backoff.
5. **Exposes a FastAPI service** (`POST /tickets`, `GET /healthz`) with 5 tests.

## How a ticket flows

```
ticket text
   |
   v
intent label (small model, JSON, checked with Pydantic)
   |
   +-- OTHER or low confidence ---------------------------> human queue
   |
   +-- track / cancel / refund intent
          |
          v
       agent (large model) calls tools: get_order, track_shipment,
       get_refund_status, get_policy, cancel_order, handoff_to_human
          |
          v
       verify + gate: facts and policy checked in code
          |
          +-- problem found ---------------------------------> human queue
          |
          v
       reply to the customer
```

Anything that goes wrong (bad JSON, a model error, a rate limit, a failed check) ends
in the human queue. The service never returns a 500 for a model failure.

## Results

| Check | Result |
|---|---|
| Intent accuracy on TEST (small model) | 0.850 (51/60) |
| Intent accuracy on TEST (large model) | 0.917 (55/60) |
| Agent action accuracy | 0.938 (30/32) |
| Unverified facts sent to a customer | 0 |
| Policy violations | 0 |
| Cost per 1,000 tickets (small / large) | USD 0.085 / USD 0.167 |
| API tests | 5 / 5 pass |

**Prompt choice (DEV, 30 tickets, small model).** Zero-shot, few-shot and
chain-of-thought all scored 0.933. The zero-shot prompt is the cheapest at 448 tokens per
ticket, so it won by my tie rule (highest accuracy, then fewer tokens). The extra tokens
in the other two bought no accuracy.

**Model choice (TEST, 60 tickets).** The rule is "cheapest model that reaches 0.85", so
the small model is used for labelling. The large model was better on REFUND and CANCEL,
and costs about twice as much. The large model is used for the agent, because a wrong tool
step costs more than a wrong label.

## Design choices worth knowing

- **Verification is code, not a prompt.** The model can write a nice reply, but a regex
  check compares every order id, amount, date and tracking id in it with the tool
  outputs. A "cancelled" message is only allowed if `cancel_order` really returned ok.
  During development this check stopped an agent that told a customer an order was
  cancelled without ever running the cancel tool.
- **Policy lives in the tools.** `cancel_order` refuses anything that is not
  placed or packed, whatever the model asks for.
- **Strict output contract.** Labels are validated with Pydantic (`extra="forbid"`,
  fixed set of intents). Anything that does not parse is treated as "ask a human".
- **No RAG.** The policy is short, so it is a tool (`get_policy`), not a retrieval step.
- **Data hygiene.** DEV, TEST and POOL are split once with a fixed seed and checked for
  overlap. Few-shot examples come only from POOL. TEST is never placed in a prompt.
- **Logs have no ticket text**, only ids, intents, tokens and timings.

## Known limits

- The small model passes the 0.85 bar exactly, on only 60 tickets (one ticket is 1.7
  points). A bigger TEST set is the first thing I would add.
- The agent escalates two tickets it could answer (a cancel request on a recently
  delivered order, and a refund-status question). These are safe misses, because a person
  replies, but the rules need tightening.
- DELIVERY labels (0.625 for both models) and `get_refund` vs `delivery_period` are the
  weakest, probably because the tickets are ambiguous.
- Run on Groq's free tier, which meant retries and pacing, and a paid Developer plan for
  the last part of the work. See the notes at the end of the notebook.

## How to run it

1. Open the notebook in Google Colab (CPU runtime is enough).
2. Create a free Groq key at console.groq.com/keys and save it in Colab Secrets as
   `GROQ_API_KEY`, with notebook access switched on.
3. In cell 0.4 set `SAVE_CACHE_TO_DRIVE = True` so answers are cached across sessions.
4. Run **Runtime > Restart session and run all**.

Never paste the key into a cell or output. Do not commit a `.env` file.

## Stack

Python, Groq API (`openai/gpt-oss-20b` and `openai/gpt-oss-120b`), Pydantic, asyncio,
FastAPI, and a plain-Python test runner.

## Repo layout

```
.
|-- SIDDHANT_MITTAL_FDE_MINI_CAPSTONE_1.ipynb   # the graded notebook, with outputs
`-- README.md
```
