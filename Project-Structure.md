# Project Structure

Every folder and file explained. You don't need to understand all of this on day one — use it as a reference map when you're trying to find where something lives.

---

## Top-Level Layout

```
ivf-chatbot/
│
├── app/                 ← Next.js "App Router" — pages and API
├── components/          ← React UI components (visual pieces)
├── lib/                 ← Business logic (no UI here)
├── content/             ← Static content (the FAQ knowledge base)
├── types/               ← TypeScript interfaces (data shape definitions)
├── public/              ← Static files served directly (images)
├── __tests__/           ← Automated tests
├── docs/                ← Internal design documents
│
├── .env.local           ← Secret keys (not in Git)
├── .env.example         ← Template for .env.local (safe to commit)
├── .gitignore           ← Files Git should not track
├── package.json         ← Project name, scripts, and dependencies
├── tsconfig.json        ← TypeScript compiler settings
├── tailwind.config.ts   ← Design tokens (colours, animations)
├── next.config.mjs      ← Next.js build settings
└── jest.config.ts       ← Test runner settings
```

---

## `app/` — Pages and Backend

Next.js uses a folder-based routing system. Every `page.tsx` inside `app/` becomes a URL, and every `route.ts` inside `app/api/` becomes an API endpoint.

```
app/
├── page.tsx             ← The root page (URL: /)
├── layout.tsx           ← HTML shell wrapping every page
├── globals.css          ← Global CSS (Tailwind base imports)
├── favicon.ico          ← Browser tab icon
│
└── api/
    ├── chat/
    │   └── route.ts     ← POST /api/chat — main chatbot endpoint
    ├── leads/
    │   └── route.ts     ← POST /api/leads — callback form submission
    └── analytics/
        └── route.ts     ← POST /api/analytics — event tracking
```

### `app/page.tsx`
The first thing a user sees. It checks if they've accepted the consent disclaimer (stored in their browser's sessionStorage). If yes → show the chat. If no → show the consent screen.

### `app/layout.tsx`
The HTML skeleton. Sets the page title ("IVF Chatbot | Dr. Mekhala Iyengar"), metadata (no search engine indexing — `robots: noindex`), and mobile viewport settings. Wraps every page.

### `app/api/chat/route.ts`
The brain of the app. Receives chat messages, runs safety checks, fetches relevant FAQ content, calls Claude, validates the response, and returns it. See [API Routes](API-Routes) for full detail.

---

## `components/` — Visual Building Blocks

Each file here is a React component — a reusable piece of UI.

```
components/
├── ChatInterface.tsx    ← Main chat window (orchestrates everything)
├── ChatInput.tsx        ← The text box where users type
├── MessageBubble.tsx    ← A single chat message (user or assistant)
├── TypingIndicator.tsx  ← Three bouncing dots shown while AI responds
├── EmergencyBanner.tsx  ← Red alert bar shown during emergencies
├── ClinicCTABar.tsx     ← Row of action buttons (Call, Book, Location, Instagram)
└── ConsentScreen.tsx    ← Disclaimer screen shown before first chat
```

Think of `ChatInterface.tsx` as the director — it imports and coordinates all the other components. See [Components Guide](Components-Guide) for a breakdown of each one.

---

## `lib/` — Business Logic

These files contain pure logic — no visual elements. They're imported by components and API routes.

```
lib/
├── analytics.ts          ← Sends tracking events to the analytics API
├── emergency-detector.ts ← Scans messages for medical emergency keywords
├── faq-loader.ts         ← Reads the FAQ file and caches it in memory
├── faq-parser.ts         ← Converts raw Markdown into structured FAQ objects
├── i18n.ts               ← Language strings and locale mappings
├── prompt-builder.ts     ← Assembles the instruction text sent to Claude
├── response-validator.ts ← Scans Claude's reply for forbidden content
├── retrieval.ts          ← Finds the most relevant FAQ chunks for a query
└── voice.ts              ← Wraps the browser's speech recognition/synthesis APIs
```

See [Library Utilities](Library-Utilities) for a detailed breakdown of each.

---

## `content/` — Knowledge Base

```
content/
└── ivf-faq.md    ← The IVF FAQ in Markdown format
```

This is the only file that a non-developer (e.g., a clinic nurse) might edit. It contains question-and-answer content about IVF that the chatbot draws from when answering. Written in plain Markdown. See [Knowledge Base](Knowledge-Base) for how it's structured and how to add new content.

---

## `types/` — Data Shape Definitions

```
types/
└── index.ts    ← All TypeScript interfaces and types
```

TypeScript uses "types" to define the shape of data objects. For example, a `Message` must have an `id`, `role`, `content`, and `timestamp`. This file is the single source of truth for what every data object in the app looks like. If two parts of the code disagree on a data structure, TypeScript catches it as a build error.

---

## `public/` — Static Images

```
public/
├── dr-mekhala.webp    ← Dr. Mekhala's photo (shown in the header)
└── indiraivf-logo.png ← Clinic logo
```

Anything in `public/` is served directly as a static file. You can reference `dr-mekhala.webp` in code as `/dr-mekhala.webp`.

---

## `__tests__/` — Automated Tests

```
__tests__/
├── emergency-detector.test.ts      ← Unit tests for emergency keyword detection
├── emergency-detector.pbt.test.ts  ← Property-based tests for the same
├── faq-loader.test.ts              ← Tests for loading the FAQ file
├── faq-parser.test.ts              ← Tests for Markdown parsing
├── retrieval.test.ts               ← Tests for FAQ search / ranking
├── retrieval.pbt.test.ts           ← Property-based tests for retrieval
├── response-validator.test.ts      ← Tests for forbidden-pattern detection
├── response-validator.pbt.test.ts  ← Property-based tests for the same
├── prompt-builder.test.ts          ← Tests for system prompt construction
└── api-chat.integration.test.ts    ← End-to-end test of the chat API route
```

See [Testing](Testing) for a full explanation. The `.pbt.test.ts` files use **property-based testing** — instead of testing one example, they generate hundreds of random inputs to find edge cases.

---

## Key Config Files

### `package.json`
Defines the project name, the scripts you can run (`npm run dev`, `npm test`, etc.), and the list of packages the project depends on. When you run `npm install`, npm reads this file to know what to download.

### `tsconfig.json`
Configures the TypeScript compiler. Tells it things like "treat `@/` as a shortcut for the project root" and "target modern JavaScript."

### `tailwind.config.ts`
Extends Tailwind CSS with custom brand colours (the dark red/magenta palette used for buttons) and a `fade-in` animation used when messages appear.

### `next.config.mjs`
Tells Next.js to not fail builds when there are ESLint warnings. Very minimal.

### `.gitignore`
Lists files that Git should never track. Includes `.env.local` (secrets), `node_modules/` (too large), and `.next/` (build output). If a file is in `.gitignore`, it will never accidentally be uploaded to GitHub.
