# Multilingual Support

The chatbot supports three languages: **English**, **Hindi (हिन्दी)**, and **Kannada (ಕನ್ನಡ)**. This page explains how the language system works end to end.

---

## Supported Languages

| Code | Language | Script | Locale (Voice) |
|---|---|---|---|
| `en` | English | Latin | `en-IN` (Indian English) |
| `hi` | Hindi | Devanagari | `hi-IN` |
| `kn` | Kannada | Kannada script | `kn-IN` |

**Why Indian English (`en-IN`)?** The patients are primarily in Bengaluru, India. Using `en-IN` for the Web Speech API ensures voice recognition understands Indian accents and pronunciation.

---

## How Language Selection Works

### 1. Default language
The app starts in English (`DEFAULT_LANGUAGE = 'en'`).

### 2. Changing language
A `<select>` dropdown in the chat header lists all three languages in their native scripts:
```
English / हिन्दी / ಕನ್ನಡ
```

When the user changes the language:
- The selection is saved to `sessionStorage` under the key `ivf_language`
- All UI strings update immediately
- The welcome message updates to the new language (if it hasn't been replaced yet)
- Subsequent Claude calls include a language directive

### 3. Persistence
The chosen language is remembered for the duration of the browser session. If the user refreshes the page, their language preference is restored.

---

## What Gets Translated

### UI Strings (`lib/i18n.ts`)
Every button label, placeholder text, and message in the interface has a translation:

| String key | English | Hindi | Kannada |
|---|---|---|---|
| Welcome message | "Hello, I'm here to help..." | "नमस्ते! मैं आपकी मदद..." | "ನಮಸ್ಕಾರ! ನಾನು..." |
| Input placeholder | "Ask a question..." | "कोई सवाल पूछें..." | "ಪ್ರಶ್ನೆ ಕೇಳಿ..." |
| Call Now button | "Call Now" | "अभी कॉल करें" | "ಈಗ ಕರೆ ಮಾಡಿ" |
| Emergency title | "Important" | "महत्वपूर्ण" | "ಮುಖ್ಯವಾದದ್ದು" |
| Voice toggle on | "Turn off voice" | "आवाज़ बंद करें" | "ಧ್ವನಿ ಆಫ್ ಮಾಡಿ" |

Usage in components:
```typescript
const t = UI_STRINGS[language]
// Then use: t.welcome, t.callNow, t.emergencyTitle, etc.
```

### Emergency Messages (hardcoded in `app/api/chat/route.ts`)
Emergency responses are hardcoded directly in the API — not fetched from `i18n.ts` — to ensure they are never accidentally empty or missing:

```typescript
const EMERGENCY_GUIDANCE: Record<Language, string> = {
  en: 'Please contact the clinic immediately...',
  hi: 'कृपया तुरंत क्लिनिक से संपर्क करें...',
  kn: 'ದಯವಿಟ್ಟು ಕ್ಲಿನಿಕ್ ಅನ್ನು ತಕ್ಷಣ ಸಂಪರ್ಕಿಸಿ...',
}
```

### Claude's Response Language
The language directive is added to the end of the system prompt:

```
Please respond in Hindi.
```

This instructs Claude to write its response in the user's selected language. Claude is multilingual and handles all three of these languages well.

---

## How Emergency Keywords Work Across Languages

The emergency detector (`lib/emergency-detector.ts`) maintains keywords in all three languages in a single flat array. Since the detector lowercases the message before checking, it doesn't need to worry about capitalisation.

For Kannada and Hindi, the keywords are in their native scripts — no transliteration needed:

```typescript
export const EMERGENCY_KEYWORDS = [
  // English
  'severe pain', 'heavy bleeding', 'fainting',
  // Hindi
  'तेज दर्द', 'भारी रक्तस्राव', 'बेहोश',
  // Kannada
  'ತೀವ್ರ ನೋವು', 'ರಕ್ತಸ್ರಾವ', 'ಬೇಹೋಶ',
]
```

A patient could write a Hindi message and trigger the emergency detection even if the UI language is set to English — the detector checks the **content of the message**, not the UI language setting.

---

## Voice and Language

The Web Speech API needs a locale to recognise speech correctly. The mapping is in `lib/i18n.ts`:

```typescript
export const VOICE_LOCALE: Record<Language, string> = {
  en: 'en-IN',
  hi: 'hi-IN',
  kn: 'kn-IN',
}
```

When the user clicks the microphone button, the locale passed to the speech recognition engine matches the currently selected language. This improves accuracy significantly — without it, a Hindi speaker would be interpreted by an English model and produce garbage.

---

## Adding a New Language

To add a fourth language (e.g., Tamil — `ta`):

1. **`types/index.ts`** — Add `'ta'` to the `Language` type:
   ```typescript
   export type Language = 'en' | 'hi' | 'kn' | 'ta'
   ```

2. **`lib/i18n.ts`** — Add the new language to all constants:
   ```typescript
   export const SUPPORTED_LANGUAGES = [
     { code: 'en', nativeLabel: 'English' },
     { code: 'hi', nativeLabel: 'हिन्दी' },
     { code: 'kn', nativeLabel: 'ಕನ್ನಡ' },
     { code: 'ta', nativeLabel: 'தமிழ்' },   // ← add
   ]

   export const VOICE_LOCALE: Record<Language, string> = {
     en: 'en-IN', hi: 'hi-IN', kn: 'kn-IN',
     ta: 'ta-IN',   // ← add
   }

   export const UI_STRINGS: Record<Language, UIStrings> = {
     en: { ... },
     hi: { ... },
     kn: { ... },
     ta: { ... },   // ← add full translation object
   }
   ```

3. **`app/api/chat/route.ts`** — Add the emergency message:
   ```typescript
   const EMERGENCY_GUIDANCE: Record<Language, string> = {
     en: '...',
     hi: '...',
     kn: '...',
     ta: 'உடனடியாக கிளினிக்கை தொடர்பு கொள்ளவும்...',   // ← add
   }
   ```

4. **`lib/emergency-detector.ts`** — Add Tamil emergency keywords to the array.

5. TypeScript will show compile errors everywhere the `Language` type is used without a `'ta'` case, guiding you to every place that needs updating.
