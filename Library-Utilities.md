# Library Utilities

The `lib/` folder contains the core logic of the application — pure functions with no visual elements. Each file has a single responsibility.

---

## `lib/emergency-detector.ts`

**Purpose:** Scan a user message for medical emergency keywords and return whether the message is an emergency.

### How it works
It maintains a list of ~65 keywords across English, Hindi, and Kannada:

**English examples:** `severe pain`, `heavy bleeding`, `fainting`, `chest pain`, `can't breathe`, `suicidal`, `ambulance`, `rushed to hospital`

**Hindi examples:** `तेज दर्द` (severe pain), `बेहोश` (unconscious), `खून बह रहा` (bleeding), `एम्बुलेंस`

**Kannada examples:** `ತೀವ್ರ ನೋವು` (severe pain), `ರಕ್ತಸ್ರಾವ` (bleeding), `ಅಂಬ್ಯುಲೆನ್ಸ್`

### The function
```typescript
detectEmergency(message: string): { isEmergency: boolean, matchedKeywords: string[] }
```

It lowercases the message and checks whether any keyword appears inside it. If one does, it returns `isEmergency: true` along with which keywords matched.

### Why this matters
This check runs **before** Claude is ever called. Even if Claude were to malfunction or produce an unexpected response, the emergency escalation is independent of it. This is called a **circuit breaker** pattern.

---

## `lib/faq-loader.ts`

**Purpose:** Load the FAQ Markdown file from disk and cache it in memory.

### How it works
On the first call, it reads `content/ivf-faq.md` from the filesystem using Node.js's `fs.readFileSync`. It then calls `faq-parser.ts` to convert the Markdown into structured FAQ chunks. The result is stored in a module-level variable (`cachedChunks`).

Every subsequent call returns the cached result without re-reading the file.

### Why caching matters
File I/O (reading from disk) is slow relative to memory access. On a busy server handling 100 requests per second, you want to read the file once on startup, not once per request.

### Graceful fallback
If the FAQ file doesn't exist, the loader logs a warning and returns an empty array. The chatbot will still work — it just won't have knowledge base context.

---

## `lib/faq-parser.ts`

**Purpose:** Convert raw Markdown text into a structured array of `FAQChunk` objects.

### Input (Markdown structure)
```markdown
## IVF Process

### What is IVF?
IVF stands for In Vitro Fertilisation. It is a fertility treatment...

### How long does IVF take?
A typical IVF cycle takes 4–6 weeks from start to embryo transfer...
```

### Output (FAQChunk objects)
```typescript
[
  {
    id: "ivf-process-what-is-ivf",
    topic: "IVF Process",
    heading: "What is IVF?",
    content: "IVF stands for In Vitro Fertilisation...",
    keywords: ["ivf", "vitro", "fertilisation", "fertility", "treatment"]
  },
  ...
]
```

### How parsing works
1. Split the file by `##` headings → each becomes a **topic**
2. Within each topic, split by `###` headings → each becomes a **chunk**
3. Extract keywords: tokenise the content, remove stopwords (common words like "the", "and", "is"), keep words longer than 2 characters
4. Generate a slug-based ID from the topic and heading

---

## `lib/retrieval.ts`

**Purpose:** Given a user's query, find the most relevant FAQ chunks to use as context.

### Scoring formula
For each chunk, compute a relevance score:

```
score = (keyword_overlap_count × 2) + (token_overlap_count × 1)
```

- **Keyword overlap:** How many of the chunk's pre-extracted keywords appear in the user's message
- **Token overlap:** How many words (>3 chars) appear in both the user's message and the chunk content

### Example
User asks: *"How many eggs are retrieved in IVF?"*

| Chunk topic | Keyword matches | Token matches | Score |
|---|---|---|---|
| Egg retrieval procedure | 4 (eggs, retrieved, ivf, retrieval) | 3 | 11 |
| Stimulation injections | 1 (ivf) | 1 | 3 |
| Embryo transfer | 1 (ivf) | 0 | 2 |

→ The egg retrieval chunk is selected.

### How many chunks are retrieved?
Always 3 (the `MAX_CHUNKS` constant). Even if only 1 is relevant, 3 are returned — the less relevant ones just have very low scores.

---

## `lib/prompt-builder.ts`

**Purpose:** Assemble the full system prompt that is sent to Claude along with the user's message.

### What it builds
```
[Base persona and rules]
You are Dr. Mekhala Iyengar's IVF educational assistant...
You must never diagnose, prescribe dosages, or interpret lab values...

[Retrieved context]
Use the following knowledge base when answering questions:
---
Topic: Egg Retrieval
Q: How many eggs are retrieved?
A: The number varies widely...
---
Topic: Stimulation
Q: How many injections will I need?
A: Most patients need 10–14 days of injections...

[Language directive]
Please respond in English.
```

### Why a system prompt matters
The system prompt is Claude's instruction manual for this conversation. It constrains Claude's behaviour — telling it what persona to adopt, what not to say, and what knowledge to draw from. Without this, Claude might give generic responses that don't reflect the clinic's approach.

---

## `lib/response-validator.ts`

**Purpose:** Check Claude's generated response for any forbidden content before showing it to the user.

### Forbidden patterns (regex checks)
| Pattern | Example | Why blocked |
|---|---|---|
| Specific dosages | "take 75 IU", "150mg" | Only a licensed prescriber can give dosages |
| Diagnostic language | "you likely have OHSS", "this indicates PCOS" | Claude cannot diagnose |
| Lab interpretation | "your AMH of 1.2 means", "beta-hCG suggests" | Requires a clinician |

### What happens if a pattern is found
The validator discards Claude's entire response and substitutes a **safe fallback**:

> *"This is something I'd really like Dr. Mekhala's team to address for you directly — every patient's situation is unique. Please reach out to the clinic and they'll be happy to help."*

### Length truncation
If the response exceeds 1500 characters, it's trimmed at the nearest sentence boundary (`.`, `!`, or `?`) before the limit. This ensures responses never cut off mid-sentence.

---

## `lib/i18n.ts`

**Purpose:** Centralise all text strings that need to be translated.

**i18n** stands for **internationalisation** (18 letters between the 'i' and 'n'). It's the practice of making software adaptable to different languages.

### What it contains
- `SUPPORTED_LANGUAGES`: `[{ code: 'en', nativeLabel: 'English' }, { code: 'hi', nativeLabel: 'हिन्दी' }, { code: 'kn', nativeLabel: 'ಕನ್ನಡ' }]`
- `VOICE_LOCALE`: Maps language codes to Web Speech API locales (`en` → `en-IN`, `hi` → `hi-IN`, `kn` → `kn-IN`)
- `UI_STRINGS`: A nested object mapping each language code to every UI string (button labels, placeholder text, error messages, emergency text, etc.)
- `isLanguage(value)`: A type guard — checks whether a string is a valid Language code

### Usage example
```typescript
const t = UI_STRINGS['hi']
// t.welcome → "नमस्ते! मैं आपकी मदद के लिए यहाँ हूँ..."
// t.callNow → "अभी कॉल करें"
```

---

## `lib/analytics.ts`

**Purpose:** Send tracking events from the browser to `/api/analytics`.

### How it works
```typescript
emitEvent('question_asked', { language: 'en' })
```

Internally:
1. Reads (or generates) a `sessionId` from `sessionStorage`
2. Builds an `AnalyticsEvent` object with a timestamp
3. POSTs it to `/api/analytics`
4. The call is **fire-and-forget** — if it fails, the error is silently swallowed so the user experience isn't affected

> **What is "fire and forget"?** It means you start an async operation and don't wait for it to complete. Like posting a letter — you drop it in the box and walk away without waiting for a delivery confirmation.

---

## `lib/voice.ts`

**Purpose:** Wrap the browser's Web Speech API for both voice input (speech-to-text) and voice output (text-to-speech).

### Speech Recognition (input)
```typescript
startRecognition({ locale: 'en-IN', onResult, onEnd, onError })
```
Opens the browser's microphone, streams audio to the device's speech recognition engine, and calls `onResult` with the transcribed text. Supports interim results (partial transcriptions shown while still speaking).

### Speech Synthesis (output)
```typescript
speak({ text: "IVF involves...", locale: 'en-IN', onEnd })
stopSpeaking()
```
Uses the browser's text-to-speech engine to read the assistant's response aloud. Strips Markdown formatting (`**bold**`, `###`) before speaking so the spoken text sounds natural.

### Capability detection
```typescript
isSpeechRecognitionSupported() → boolean
isSpeechSynthesisSupported()   → boolean
```
These check whether the user's browser supports these APIs before offering the voice buttons. Chrome and Safari support both. Some browsers don't.
