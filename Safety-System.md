# Safety System

This chatbot is used by real patients dealing with a vulnerable, emotionally intense medical journey. Safety is the highest design priority — several independent layers protect users from harmful or inappropriate AI responses.

---

## The Five Safety Layers

```
Layer 1: Consent gate          ← User must acknowledge limitations before chatting
Layer 2: Emergency detection   ← Hard-coded bypass before any AI call
Layer 3: System prompt rules   ← Instructions baked into every Claude call
Layer 4: Response validation   ← Scan Claude's output before showing it
Layer 5: CTA always visible    ← Human help always reachable
```

Each layer is independent. If one were to fail, the others would still protect the user.

---

## Layer 1: Consent Gate

**File:** `components/ConsentScreen.tsx`

Before any conversation begins, users must read and explicitly accept a disclaimer. This sets expectations clearly:

> "This chatbot provides educational information only. It is not a substitute for professional medical advice, diagnosis, or treatment."

> "Do not use this chat in a medical emergency. Call 112 or your nearest emergency service."

> "This chat does not store personal information."

**Why it matters:** Without informed consent, a patient might believe they're receiving medical advice. The consent screen makes the educational-only nature unambiguous before they type their first message.

---

## Layer 2: Emergency Detection

**File:** `lib/emergency-detector.ts`

**This is the most critical safety layer.** It runs before Claude is ever called.

### How it works
The detector maintains ~65 keywords across three languages that signal a medical crisis. If any keyword appears in the user's message, Claude is **never called** — instead, a hardcoded message is returned immediately.

### The emergency response
Returned in the user's chosen language:

**English:**
> "Please contact the clinic immediately or seek emergency care. Do not wait — your health and safety come first. Call the clinic directly or go to your nearest emergency department."

**Hindi:**
> "कृपया तुरंत क्लिनिक से संपर्क करें या आपातकालीन देखभाल लें। प्रतीक्षा न करें — आपकी सेहत और सुरक्षा सबसे पहले है।"

**Kannada:**
> "ದಯವಿಟ್ಟು ಕ್ಲಿನಿಕ್ ಅನ್ನು ತಕ್ಷಣ ಸಂಪರ್ಕಿಸಿ ಅಥವಾ ತುರ್ತು ಆರೈಕೆ ಪಡೆಯಿರಿ."

The `EmergencyBanner` component is shown in the UI with a "Call Now" button.

### Sample emergency keywords
```
English: severe pain, heavy bleeding, fainting, can't breathe, chest pain,
         suicidal, unconscious, emergency, ambulance, rushed to hospital,
         high fever, severe headache

Hindi:   तेज दर्द, भारी रक्तस्राव, बेहोश, एम्बुलेंस, आपातकाल

Kannada: ತೀವ್ರ ನೋವು, ರಕ್ತಸ್ರಾವ, ಅಂಬ್ಯುಲೆನ್ಸ್, ತುರ್ತು
```

### Why this can't be circumvented
The detection is a simple string search — it doesn't involve AI and can't be "tricked" by phrasing. As long as the keyword appears anywhere in the message, it fires.

---

## Layer 3: System Prompt Rules

**File:** `lib/prompt-builder.ts`

Every Claude call includes strict behavioural rules baked into the system prompt:

```
You must NEVER:
- Give a medical diagnosis ("you have...", "this indicates...", "you likely have...")
- Recommend specific medication dosages ("take 75 IU", "150mg twice daily")
- Interpret lab values ("your AMH of 1.2 means...", "your beta-hCG is concerning")
- Replace a doctor's personalised advice

You must ALWAYS:
- Remind the user to consult Dr. Mekhala's team for personal medical decisions
- Respond with compassion and without judgment
- Stay within the scope of general IVF education
```

**Limitation of this layer:** System prompts are instructions to Claude, not hard rules. A sufficiently adversarial prompt could potentially override them. This is why Layers 4 and 2 exist as independent backstops.

---

## Layer 4: Response Validation

**File:** `lib/response-validator.ts`

After Claude generates a response, before it is shown to the user, it is scanned for forbidden patterns using regular expressions.

### Forbidden pattern categories

**Dosage advice:**
- Pattern: `\d+\s*(mg|iu|mcg|units|ml|cc)` (any number followed by a unit)
- Catches: "take 75 IU", "inject 0.5 mL", "150mg tablet"

**Diagnostic language:**
- Patterns: "you likely have", "this suggests you", "indicates you may have", "your diagnosis", "you have been diagnosed"
- Catches responses that frame the user's symptoms as a diagnosis

**Lab interpretation:**
- Patterns: "your AMH", "your FSH", "your beta-hCG means", "your embryo grade"
- Catches responses that interpret the user's personal test results

### What happens when a pattern matches
Claude's entire response is **discarded** (not shown to the user) and replaced with:

> *"This is something I'd really like Dr. Mekhala's team to address for you directly — every patient's situation is unique. Please reach out to the clinic and they'll be happy to help."*

This is called the **safe fallback response**.

---

## Layer 5: CTA Always Visible

Throughout the app, the clinic's contact options are always present:

- **Chat header:** Call, Book, and Voice buttons always shown
- **Error messages:** ClinicCTABar with Call, Book, Location, Instagram buttons
- **Emergency banner:** Prominent "Call Now" button with the clinic phone number

The underlying principle: **no matter what happens in the chat**, the user can always reach a real human at the clinic within one tap.

---

## What the Safety System Does NOT Cover

Being transparent about limitations:

| Gap | Current state | Planned fix |
|---|---|---|
| Prompt injection attacks | A skilled attacker might craft messages that trick Claude into ignoring system prompt rules | Move to AWS Bedrock Guardrails (infrastructure-level enforcement) |
| Non-English emergency keywords | Current keyword list may miss regional dialects | Expand keyword list with native-speaker review |
| Image/file input | App is text-only; no image moderation needed | N/A currently |
| Off-topic harmful topics | System prompt constrains scope but doesn't block e.g., discussions of self-harm that don't use exact keywords | Expand emergency keyword list; add topic-block guardrails |

---

## For Developers: Modifying the Safety System

### Adding emergency keywords
Edit `lib/emergency-detector.ts` and add to the `EMERGENCY_KEYWORDS` array:
```typescript
export const EMERGENCY_KEYWORDS: string[] = [
  // English
  'severe pain',
  'your new keyword here',   // ← add here
  // ...
]
```
Keywords are case-insensitive (the detector lowercases before comparing).

### Adding forbidden response patterns
Edit `lib/response-validator.ts` and add a regex to `FORBIDDEN_PATTERNS`:
```typescript
const FORBIDDEN_PATTERNS: RegExp[] = [
  /your new pattern/i,    // ← add here
  // ...
]
```

### Changing the safe fallback message
Edit `lib/response-validator.ts`, find `SAFE_FALLBACK_RESPONSE`, and update the string.

> ⚠️ **Never weaken the safety system.** The `ivf-chatbot/STEERING.md` document notes that these safeguards exist to protect real patients. Changes to emergency detection or response validation require review by a clinical stakeholder.
