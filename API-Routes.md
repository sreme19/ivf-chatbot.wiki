# API Routes

An **API route** is a URL on the server that the browser can send data to or request data from. This app has three API routes, all inside `app/api/`.

> **Beginner tip:** In Next.js, any file named `route.ts` inside the `app/api/` folder automatically becomes an API endpoint. The folder path becomes the URL.

---

## Overview

| File | URL | Method | Purpose |
|---|---|---|---|
| `app/api/chat/route.ts` | `POST /api/chat` | POST | Main chatbot — receives a message, returns a response |
| `app/api/leads/route.ts` | `POST /api/leads` | POST | Callback form — saves a patient's name and phone |
| `app/api/analytics/route.ts` | `POST /api/analytics` | POST | Event tracking — records what users click and do |

---

## POST /api/chat

**File:** `app/api/chat/route.ts`

This is the heart of the application. Every user message goes through here.

### Request body
```json
{
  "userMessage": "What is IVF?",
  "messages": [
    { "role": "user", "content": "Hello" },
    { "role": "assistant", "content": "Hello! How can I help?" }
  ],
  "language": "en"
}
```

### Successful response
```json
{
  "response": "IVF stands for In Vitro Fertilisation...",
  "isEmergency": false,
  "retrievedChunks": 3
}
```

### Emergency response (no Claude call made)
```json
{
  "response": "",
  "isEmergency": true,
  "emergencyMessage": "Please contact the clinic immediately or seek emergency care..."
}
```

### Error responses

| HTTP Status | When it happens | Error message |
|---|---|---|
| `400 Bad Request` | Message is empty, too long, or malformed | "userMessage is required..." |
| `429 Too Many Requests` | More than 12 messages in 60 seconds | "Too many messages in a short time..." |
| `503 Service Unavailable` | `ANTHROPIC_API_KEY` is missing or Claude API fails | "Service temporarily unavailable. Please contact the clinic directly." |

### Processing steps (in order)
1. Rate limit check (12 req/min/IP)
2. Parse and validate the request body
3. Emergency keyword detection → short-circuit if found
4. Retrieve top 3 FAQ chunks
5. Build system prompt
6. Call Claude API (model: `claude-haiku-4-5-20251001`, max 1024 tokens)
7. Validate response for forbidden patterns
8. Return the response

---

## POST /api/leads

**File:** `app/api/leads/route.ts`

Receives callback requests from the "Request Callback" drawer in the chat interface.

### Request body
```json
{
  "name": "Priya Sharma",
  "phone": "9876543210"
}
```

### Validation rules
| Field | Rules |
|---|---|
| `name` | Required, 2–80 characters |
| `phone` | Required, must match `PHONE_PATTERN` (international phone number format) |

### Successful response
```json
{ "success": true }
```

### Current behaviour
The lead is logged to the server console (`console.log`). There is no database — this is a placeholder implementation. A production version would write to a CRM (like HubSpot or Salesforce) or a database.

> **Note for developers:** To add real storage, edit the `POST` function in `app/api/leads/route.ts` and replace the `console.log` with a database write or API call.

---

## POST /api/analytics

**File:** `app/api/analytics/route.ts`

Receives event data when users do things like click a button or ask a question. This data helps the clinic understand how patients use the chatbot.

### Request body
```json
{
  "event": "question_asked",
  "timestamp": "2026-05-09T10:30:00.000Z",
  "sessionId": "abc123",
  "metadata": { "language": "en" }
}
```

### Valid event names
| Event | When it fires |
|---|---|
| `chat_started` | User accepts the consent screen |
| `question_asked` | User sends a message |
| `emergency_escalation` | Emergency keywords detected |
| `call_clicked` | User clicks "Call Clinic" |
| `booking_clicked` | User clicks "Book Consultation" |
| `location_clicked` | User clicks "Location" |
| `instagram_clicked` | User clicks "Instagram" |
| `feedback_submitted` | User rates a response 👍 or 👎 |
| `suggestion_clicked` | User clicks a suggestion chip |
| `language_selected` | User changes the language |
| `voice_input_started` | User starts speaking |
| `voice_input_completed` | Voice input finishes transcription |
| `lead_submitted` | Callback form is submitted |

### Third-party integrations
The server can forward events to analytics platforms. Configure these via environment variables:

| Platform | Env variable needed |
|---|---|
| PostHog | `POSTHOG_API_KEY` + `POSTHOG_HOST` |
| Mixpanel | `MIXPANEL_TOKEN` |
| Google Analytics 4 | `GA4_MEASUREMENT_ID` + `GA4_API_SECRET` |

If none of those variables are set, events are only logged to the server console.

---

## How the Frontend Calls These Routes

The frontend uses the browser's built-in `fetch` function:

```typescript
// Inside ChatInterface.tsx (simplified)
const response = await fetch('/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    userMessage: 'What is IVF?',
    messages: conversationHistory,
    language: 'en'
  })
})

const data = await response.json()
// data.response contains the chatbot's reply
```

> **Beginner tip:** `fetch` is how JavaScript sends HTTP requests. `JSON.stringify()` converts a JavaScript object into a JSON string for transmission. `response.json()` parses the response back into a JavaScript object.
