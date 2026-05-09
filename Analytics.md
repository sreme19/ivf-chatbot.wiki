# Analytics

The app tracks user interactions so the clinic team can understand how patients use the chatbot — which questions are most common, whether users are completing the consent process, whether the callback drawer is being used, and more.

---

## How It Works (Overview)

```
User does something (clicks a button, sends a message, etc.)
          ↓
Frontend calls emitEvent('event_name') from lib/analytics.ts
          ↓
emitEvent() POSTs to /api/analytics
          ↓
Server logs the event (+ optionally forwards to PostHog/Mixpanel/GA4)
```

All analytics calls are **fire and forget** — if they fail (e.g., network error), the error is silently swallowed. Analytics must never interrupt the chat experience.

---

## All Tracked Events

| Event name | When it fires | What it tells you |
|---|---|---|
| `chat_started` | User accepts the consent screen | How many unique sessions begin |
| `question_asked` | User sends any chat message | Volume of questions; combined with server logs, question content |
| `emergency_escalation` | Emergency keywords detected | How often patients mention crisis symptoms |
| `call_clicked` | User clicks "Call Clinic" | Conversion to phone contact |
| `booking_clicked` | User clicks "Book Consultation" | Conversion to booking |
| `location_clicked` | User clicks "Location" | Interest in in-person visits |
| `instagram_clicked` | User clicks "Instagram" | Social media engagement |
| `feedback_submitted` | User clicks 👍 or 👎 on a response | Response quality signal |
| `suggestion_clicked` | User clicks a suggested question chip | Which pre-written questions are popular |
| `language_selected` | User changes language | Language distribution |
| `voice_input_started` | User taps microphone button | Voice feature adoption |
| `voice_input_completed` | Voice transcription finishes | Successful voice input rate |
| `lead_submitted` | Callback form is submitted | Conversion to lead |

---

## Event Payload Structure

Every event sends:

```json
{
  "event": "question_asked",
  "timestamp": "2026-05-09T10:30:00.000Z",
  "sessionId": "abc123def456",
  "metadata": {
    "language": "hi"
  }
}
```

| Field | Type | Source | Purpose |
|---|---|---|---|
| `event` | string | Hardcoded at call site | What happened |
| `timestamp` | ISO 8601 string | `new Date().toISOString()` | When it happened |
| `sessionId` | string | Generated once, stored in `sessionStorage` | Group events from one user session |
| `metadata` | object (optional) | Passed by caller | Extra context (e.g., which language was selected) |

### Session ID
The session ID is generated using `Math.random()` when the user first loads the app and stored in `sessionStorage` under `ivf_session_id`. It's the same for all events within one browser tab session and is wiped when the tab is closed — it is not a persistent user ID.

---

## The Client-Side Emitter

**File:** `lib/analytics.ts`

```typescript
emitEvent('suggestion_clicked', { question: 'What is IVF?' })
```

Internally:
1. Reads `sessionId` from `sessionStorage` (or generates and saves a new one)
2. Builds the full `AnalyticsEvent` object
3. Calls `fetch('/api/analytics', { method: 'POST', body: JSON.stringify(event) })`
4. The `.catch()` swallows any errors

---

## The Server Handler

**File:** `app/api/analytics/route.ts`

The server:
1. Validates the event name is in the `VALID_EVENTS` list
2. Logs the event to the console
3. If the relevant environment variables are set, forwards to:
   - **PostHog** — via HTTP POST to `POSTHOG_HOST`
   - **Mixpanel** — via HTTP POST to `track.mixpanel.com/track`
   - **Google Analytics 4** — via HTTP POST to the GA4 Measurement Protocol

---

## Setting Up a Real Analytics Platform

### PostHog (recommended — open source, self-hostable)

1. Create a free account at [posthog.com](https://posthog.com)
2. Create a project and copy the API key
3. Add to your environment variables:
   ```
   POSTHOG_API_KEY=phc_your_key_here
   POSTHOG_HOST=https://app.posthog.com/capture/
   ```
4. Events will appear in your PostHog dashboard under "Live Events"

### Google Analytics 4

1. Create a GA4 property at [analytics.google.com](https://analytics.google.com)
2. Go to Admin → Data Streams → Add Stream → Web
3. Note the **Measurement ID** (starts with `G-`)
4. Go to Admin → Data Streams → your stream → Measurement Protocol API Secrets → Create
5. Add to environment variables:
   ```
   GA4_MEASUREMENT_ID=G-XXXXXXXXXX
   GA4_API_SECRET=your_secret_here
   ```

---

## What to Monitor

The most useful metrics to watch:

| Metric | How to measure | What it signals |
|---|---|---|
| Consent acceptance rate | `chat_started` ÷ total page visits | Are patients clearing the consent gate? |
| Questions per session | `question_asked` count grouped by `sessionId` | Engagement depth |
| Emergency escalation rate | `emergency_escalation` ÷ `question_asked` | Are crisis messages reaching the chatbot? |
| Call conversion | `call_clicked` ÷ `chat_started` | Is the chatbot driving clinic calls? |
| Callback submission | `lead_submitted` ÷ `chat_started` | Is the callback form effective? |
| Language distribution | `language_selected` grouped by metadata.language | Which languages are patients using? |
| Voice adoption | `voice_input_completed` ÷ `chat_started` | Is the voice feature being used? |
