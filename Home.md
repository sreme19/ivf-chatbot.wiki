# IVF Chatbot — Wiki Home

Welcome to the complete documentation for the **IVF Chatbot** — a multilingual AI assistant built for Dr. Mekhala Iyengar's IVF clinic at Indira IVF, Rajajinagar, Bengaluru.

---

## What Does This App Do?

This is a chat interface that patients can use to ask questions about IVF (In Vitro Fertilisation) — a fertility treatment. The chatbot:

- Answers common IVF questions in **English, Hindi, and Kannada**
- Pulls answers from a curated knowledge base written by the clinic team
- Immediately escalates to emergency contact info if a patient describes a medical crisis
- **Never** gives diagnoses, medication doses, or lab result interpretations — it always refers those back to the clinic

Think of it as an always-available, empathetic brochure that can answer "what is egg retrieval?" or "is it normal to feel bloated after stimulation?" — but it will never say "you have OHSS, take 500mg of X."

---

## Wiki Pages

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | How to install and run the app on your computer |
| [Project Structure](Project-Structure) | Every folder and file, explained simply |
| [How It Works](How-It-Works) | The full journey from user message to AI response |
| [Components Guide](Components-Guide) | Every visual building block in the UI |
| [API Routes](API-Routes) | The three backend endpoints and what they do |
| [Library Utilities](Library-Utilities) | The core logic modules (safety, retrieval, voice, etc.) |
| [Environment Variables](Environment-Variables) | What secrets and settings the app needs |
| [Knowledge Base](Knowledge-Base) | How the FAQ content is stored and searched |
| [Safety System](Safety-System) | How the app protects patients from harmful AI responses |
| [Multilingual Support](Multilingual-Support) | How English / Hindi / Kannada work |
| [Analytics](Analytics) | What events are tracked and why |
| [Testing](Testing) | How to run tests and what they check |
| [Deployment](Deployment) | How to publish the app to the internet |
| [Troubleshooting](Troubleshooting) | Common errors and how to fix them |
| [Roadmap](Roadmap) | Planned improvements and why they matter |
| [Glossary](Glossary) | Plain-English definitions of every technical term used |

---

## Tech Stack at a Glance

| Layer | Technology | What it is (for beginners) |
|---|---|---|
| Frontend | React 18 + TypeScript | The visual interface users see and click |
| Framework | Next.js 14 | Glue that connects frontend and backend in one project |
| Styling | Tailwind CSS | Pre-written CSS classes that make things look good |
| AI | Anthropic Claude (Haiku) | The language model that writes the chat responses |
| Language | TypeScript | JavaScript with type-safety (catches bugs before running) |
| Hosting | Vercel (recommended) | Where the app lives on the internet |

---

## Key Design Principles

1. **Safety first** — emergency detection runs before the AI, not after
2. **Patients are not doctors** — the AI never interprets numbers or gives dosages
3. **Always offer a human** — every screen has a "Call Clinic" button
4. **No data stored** — conversations live only in the browser tab, never on a server
