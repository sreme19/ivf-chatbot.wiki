# How It Works

This page traces the complete journey of a single chat message — from the moment a user presses Send to the moment a response appears on screen.

---

## The Big Picture

```
User types a message
        ↓
Frontend (browser)
  • Validates the message
  • Sends it to the backend via HTTP
        ↓
Backend (/api/chat)
  1. Rate limit check
  2. Input validation
  3. Emergency detection  ← SAFETY FIRST
  4. FAQ retrieval        ← find relevant knowledge
  5. Prompt assembly      ← compose instructions for Claude
  6. Claude API call      ← AI generates a response
  7. Response validation  ← strip any unsafe content
        ↓
Response sent back to browser
        ↓
Frontend displays the message
  • Appends to chat history
  • Speaks it aloud (if voice mode on)
  • Saves to sessionStorage
```

---

## Step-by-Step Walkthrough

### 1. User Types and Sends a Message

The user types in `ChatInput.tsx` and presses Enter or clicks Send.

`ChatInterface.tsx` immediately:
- Adds the user's message to the chat display
- Shows the typing indicator (three bouncing dots)
- Sends a **POST request** to `/api/chat` with this payload:

```json
{
  "userMessage": "Is it normal to feel bloated during injections?",
  "messages": [ ...last 19 messages for context... ],
  "language": "en"
}
```

> **What is a POST request?** It's how browsers send data to a server. Like filling out a form and clicking Submit — the browser packages the data and delivers it to the server.

---

### 2. Rate Limit Check (Backend)

Before doing anything else, the server checks whether this user has sent too many messages recently.

- **Limit:** 12 messages per 60-second window per IP address
- **Why?** Prevents abuse and keeps API costs manageable

If the limit is exceeded, the server immediately returns:
```json
{ "error": "Too many messages in a short time. Please wait a moment before trying again." }
```
with an HTTP `429 Too Many Requests` status.

---

### 3. Input Validation

The server checks that the message is valid:
- `userMessage` must exist and not be empty
- `userMessage` must be under 1000 characters
- `messages` must be an array with at most 20 items

This protects against malformed requests or attempts to send giant payloads.

---

### 4. Emergency Detection ⚠️

**This is the most important safety step.** The server scans the user's message for ~65 emergency keywords across all three languages — things like "severe pain", "heavy bleeding", "fainting", "suicidal", "ambulance", "बेहोश" (unconscious in Hindi), "ತೀವ್ರ ನೋವು" (severe pain in Kannada).

**If a keyword is found:**
- The server returns a hardcoded, compassionate emergency message in the user's language
- **Claude is never called** — this short-circuits entirely
- The frontend shows a red `EmergencyBanner` with a "Call Now" button

This step runs **before** any AI, so there is no risk of the AI generating an inappropriate response to someone in distress.

---

### 5. FAQ Retrieval

If it's not an emergency, the server looks up the most relevant content from the knowledge base (`content/ivf-faq.md`).

The FAQ file is split into "chunks" — each chunk is one question-and-answer pair. The retrieval system scores every chunk against the user's message using two signals:

| Signal | Weight | Example |
|---|---|---|
| Keyword overlap | ×2 | If the user says "injections" and a chunk is about injections, that chunk scores higher |
| Token (word) overlap | ×1 | Short common words that appear in both the message and the chunk |

The **top 3 highest-scoring chunks** are selected. These become the "context" given to Claude so it can answer grounded in real clinic information rather than making things up.

---

### 6. Prompt Assembly

The server assembles the full instruction text ("system prompt") that it will send to Claude. It has three parts:

**Part A — Persona and rules:**
> "You are Dr. Mekhala Iyengar's IVF educational assistant. You are compassionate, warm, and factual. You never give diagnoses, medication dosages, or lab result interpretations..."

**Part B — Retrieved FAQ content:**
> "Use the following knowledge base when answering: [chunk 1 text] [chunk 2 text] [chunk 3 text]"

**Part C — Language directive:**
> "Reply in English" (or Hindi or Kannada, depending on the user's selection)

---

### 7. Claude API Call

The server sends the assembled prompt plus the full conversation history to Anthropic's Claude API.

```
Model: claude-haiku-4-5-20251001
Max tokens: 1024
```

Claude reads everything and generates a response. This typically takes 1–3 seconds.

> **What is "max tokens"?** Tokens are roughly word-pieces. Setting `max_tokens: 1024` limits the response length to ~750 words. This keeps responses concise and controls cost.

---

### 8. Response Validation

Before sending Claude's response to the user, the server runs it through a safety filter. It checks for forbidden patterns using regular expressions (text search patterns):

| Forbidden pattern | Example | Why blocked |
|---|---|---|
| Dosage advice | "take 150 IU", "75mg" | Only a doctor can prescribe |
| Diagnostic language | "you likely have OHSS", "your AMH indicates" | Claude cannot diagnose |
| Lab interpretation | "your beta-hCG means" | Requires a clinician |

**If a forbidden pattern is found**, Claude's response is discarded and replaced with a safe fallback message: *"This is something I'd like Dr. Mekhala's team to address directly — please contact the clinic."*

Responses longer than 1,500 characters are trimmed at a sentence boundary (so they don't cut off mid-sentence).

---

### 9. Response Back to the Frontend

The server returns:
```json
{
  "response": "Bloating is very common during ovarian stimulation...",
  "isEmergency": false,
  "retrievedChunks": 3
}
```

The frontend:
- Removes the typing indicator
- Adds the assistant's message to the chat
- Saves the updated conversation to `sessionStorage`
- If voice mode is enabled, reads the response aloud using the browser's text-to-speech engine

---

## Consent Gate

Before any of the above can happen, the user must go through the consent screen (`ConsentScreen.tsx`). This screen:

- Shows Dr. Mekhala's credentials (MBBS, MS, Fellowship in ART, FOGSI, ISAR member)
- Displays a clear disclaimer: "This chatbot provides educational information only. It is not a substitute for medical advice."
- Requires a click to proceed

The consent is stored as a flag in `sessionStorage`. If the user closes and reopens the tab, they must consent again. If they navigate away and return within the same browser tab session, they skip the consent screen.

---

## Session Storage (How Chat Persists)

The app stores three things in the browser's `sessionStorage`:

| Key | What it stores |
|---|---|
| `ivf_consent_accepted` | Whether the user has accepted the disclaimer |
| `ivf_chat_messages` | The full conversation history (serialised JSON) |
| `ivf_language` | The user's chosen language (en / hi / kn) |

**`sessionStorage` vs `localStorage`:** sessionStorage is cleared when the browser tab is closed. localStorage persists indefinitely. The app uses sessionStorage deliberately — conversations are private and ephemeral.

---

## What Never Happens

To be clear about the system's boundaries:

- ❌ No conversation is stored on any server or database
- ❌ Claude never receives identifying patient information
- ❌ The AI never makes a diagnosis or recommends medication
- ❌ The AI is never called if an emergency keyword is detected
