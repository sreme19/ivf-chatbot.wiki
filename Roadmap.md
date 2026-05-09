# Roadmap

Planned improvements documented in `STEERING.md`. Each item includes what it is, why it matters, and what effort is involved.

---

## Priority 1 — AWS Bedrock Guardrails (CRITICAL)
**Estimated effort: 2 days**

### What is it?
AWS Bedrock Guardrails is an infrastructure-level safety layer that sits between your application and the AI model. Instead of checking Claude's output in your code (which can potentially be bypassed), Bedrock enforces rules at the platform level.

### Current problem
The response validator in `lib/response-validator.ts` is application-level code. A sufficiently crafted adversarial prompt could potentially instruct Claude to ignore the system prompt rules. This is called a **prompt injection attack**.

### What Bedrock Guardrails adds
| Feature | Benefit |
|---|---|
| Topic blocks | Hard blocks on topics like "provide a diagnosis" — enforced by AWS, not Claude |
| Grounding check | Verifies Claude's response is grounded in the provided knowledge base |
| PII redaction | Automatically removes personal information (names, phone numbers) from inputs/outputs |
| Audit log | Every request and response is logged to CloudWatch for compliance |

### Why it's critical
This app is used by real patients with real medical concerns. A patient in distress could theoretically craft a message that tricks Claude into providing harmful advice. Infrastructure-layer enforcement eliminates that risk.

---

## Priority 2 — Evaluation Framework
**Estimated effort: 1 day**

### What is it?
A set of test questions with known correct answers (a "golden dataset") run automatically every week to measure whether the chatbot is still responding well.

### Current problem
Right now, the only way to know if response quality has degraded is if a patient complains. There's no automated quality measurement.

### What it adds
- A file of ~50 representative Q&A pairs: typical questions, expected response characteristics
- A weekly automated job that sends each question to the chatbot and checks responses against a rubric
- KPIs tracked over time: hallucination rate, refusal rate, response relevance score
- Alerts when quality drops below threshold

---

## Priority 3 — Structured Observability
**Estimated effort: 1 day**

### What is it?
Replacing `console.log` statements with structured, queryable log records.

### Current problem
The server logs things like:
```
[api/chat] Claude API error: ...
```
These are hard to search, filter, or aggregate. If something is wrong at 3am and you're trying to debug it, unstructured logs are painful.

### What it adds
- Structured JSON logs: `{ "event": "chat_completed", "tokens": 850, "latency_ms": 1240, "retrieval_score": 0.74 }`
- FAQ gap detection: log questions where no FAQ chunks scored above a threshold — these are topics the knowledge base doesn't cover well
- Session abandonment tracking: identify when users stop chatting after a particular type of response

---

## Priority 4 — Model Routing
**Estimated effort: 4 hours**

### What is it?
Using a cheaper/faster model (Haiku) for simple questions and a more capable model (Sonnet) for complex ones — automatically.

### Current state
Every question, regardless of complexity, goes to `claude-haiku-4-5-20251001`.

### How it would work
If the retrieval step finds FAQ chunks with a high relevance score (above a threshold), the question is clearly answered in the knowledge base — Haiku can handle it well.

If the retrieval score is low (the question isn't well covered by the FAQ), route to Sonnet for a better answer.

**Estimated cost savings:** ~15× reduction in API costs for questions with good FAQ coverage.

---

## Priority 5 — Prompt Caching
**Estimated effort: 2 hours**

### What is it?
Anthropic's Claude API supports **prompt caching** — storing the system prompt on Anthropic's servers for 5 minutes so it doesn't need to be re-sent on every request.

### Current state
Every API call sends the full system prompt (~1000 tokens) from scratch. This costs tokens on every request.

### What it adds
The first call of a session sends the full system prompt and marks it as cacheable. Subsequent calls within 5 minutes reference the cached version. The cached portion is charged at ~10× lower cost and has lower latency.

**How to implement:** Add `cache_control: { type: "ephemeral" }` to the system prompt parameter in the API call. The Anthropic SDK handles the rest.

**Estimated savings:** 50–70% reduction in input token costs during active chat sessions.

---

## Other Possible Improvements

These are not formally planned but have been discussed:

| Idea | Benefit | Complexity |
|---|---|---|
| Persistent conversation history | Users can return to previous chats | Medium — requires a database |
| Appointment booking integration | Direct booking from the chatbot | High — requires clinic's booking system API |
| Real-time availability | Show clinic availability in chat | High — requires calendar integration |
| Expanded language support | Tamil, Telugu, Marathi | Low per language — mostly content work |
| PDF export of conversation | Patients can share chat with doctor | Low |
| Feedback analysis dashboard | Visualise 👍/👎 ratings over time | Medium |
| Admin content editor | Non-developer can edit FAQ via UI | High |
