# Glossary

Plain-English definitions of every technical term used in this wiki and codebase.

---

## A

**API (Application Programming Interface)**
A way for two programs to talk to each other. When the browser sends a message to `/api/chat`, it's using an API — the browser is one program, the server is another. The API defines the rules: what format to send data in, what URL to use, what you'll get back.

**API Key**
A secret password that identifies you to an external service. The `ANTHROPIC_API_KEY` tells Anthropic "this request comes from this account, charge this billing account, and enforce this account's rate limits." Never share it publicly.

**Async / Asynchronous**
When a task can run "in the background" without blocking everything else. Waiting for a response from Claude is async — your browser continues rendering while it waits for the server to reply. The JavaScript keywords `async` and `await` manage this.

---

## B

**Backend**
The part of an application that runs on a server, not in the user's browser. In this project, the `app/api/` routes are the backend. Users never see backend code — only its results.

**Build**
The process of converting your source code (TypeScript, JSX) into optimised JavaScript that browsers can run. `npm run build` does this. The output goes into the `.next/` folder.

**Bundle**
The combined, compressed JavaScript file(s) that get sent to the user's browser. The build process "bundles" all your component files into a few efficient files.

---

## C

**Cache / Caching**
Storing a computed result so it doesn't need to be recomputed. The FAQ file is loaded from disk once and cached in memory — subsequent requests use the memory copy, not the disk.

**CDN (Content Delivery Network)**
A global network of servers. When Vercel deploys your app, it copies it to data centres around the world. A user in Bengaluru gets files from a nearby server, not one in the US. This makes the app faster.

**Circuit Breaker (pattern)**
A pattern where you short-circuit a process early if a condition is met. The emergency detection is a circuit breaker — it stops the normal flow (call Claude) and immediately returns a different response.

**Client-Side**
Code that runs in the user's browser. React components marked with `'use client'` run client-side. They can access browser APIs like `sessionStorage`, `window`, and the Web Speech API.

**Component (React)**
A reusable piece of UI. Like a function that returns HTML. `<MessageBubble>` is a component that renders one chat message. You can use it many times by calling it with different `props`.

**CSS (Cascading Style Sheets)**
The language that controls how HTML looks — colours, sizes, spacing, fonts. This project uses Tailwind CSS, which provides pre-written CSS classes you apply directly to elements.

---

## D

**Dependency**
A package your project uses. Listed in `package.json`. Installed by `npm install`. The Anthropic SDK, React, and Tailwind CSS are all dependencies.

**Dev Server**
The local development server started with `npm run dev`. It runs on `localhost:3000` and provides features like live reload (changes refresh automatically) that the production server doesn't have.

---

## E

**Environment Variable**
A configuration value stored outside your code. Set in `.env.local` locally or in the Vercel dashboard for production. Useful for secrets (API keys) and for values that differ between environments (dev vs. production).

**ESLint**
A tool that analyses your code and flags problems — unused variables, potential bugs, style issues. Configured in `.eslintrc.json`. Runs during builds but warnings don't block the build in this project.

---

## F

**FAQ (Frequently Asked Questions)**
In this project, the curated Q&A knowledge base in `content/ivf-faq.md`. The chatbot draws from this when answering questions.

**FAQ Chunk**
One Q&A pair from the knowledge base — a single `### Question` heading and its answer. The unit of retrieval.

**FAQChunk (TypeScript type)**
```typescript
{ id, topic, heading, content, keywords }
```
The structured object representing a parsed Q&A pair.

**Fire and Forget**
Starting an asynchronous operation without waiting for it to finish. Analytics events are fire-and-forget — the app doesn't wait to confirm the event was received before continuing.

**Frontend**
The part of the application that runs in the user's browser. React components are the frontend. Users see and interact directly with the frontend.

---

## G

**Git**
A version control system. Tracks every change to every file. Lets you go back to any previous version. Used with GitHub to share code.

**GitHub**
A website that hosts Git repositories (code projects). The code for this project lives at `github.com/sreme19/ivf-chatbot`.

**`.gitignore`**
A file that lists files and folders Git should not track. `.env.local`, `node_modules/`, and `.next/` are all ignored — they're either secret, too large, or automatically generated.

---

## H

**Hook (React)**
A function starting with `use` that gives components access to React features. `useState` manages component state. `useEffect` runs code when the component loads. `useRef` holds a reference to a DOM element.

**HTTP Status Code**
A number that tells the browser the result of a request:
- `200 OK` — success
- `400 Bad Request` — the data you sent was invalid
- `429 Too Many Requests` — rate limit exceeded
- `503 Service Unavailable` — server error (API key missing, etc.)

---

## I

**i18n (Internationalisation)**
Making software adaptable to different languages and regions. "i18n" is shorthand — there are 18 letters between the 'i' and 'n' in "internationalisation."

**Integration Test**
A test that checks multiple parts of the system working together, as opposed to a unit test that checks one piece in isolation.

---

## J

**JSON (JavaScript Object Notation)**
A text format for representing data. Looks like: `{ "name": "Priya", "age": 32 }`. Used to send data between the browser and server.

**JSX**
A syntax extension for JavaScript that lets you write HTML-like code inside JavaScript. Used in React components. `<div className="flex">...</div>` is JSX.

---

## L

**Locale**
A code that specifies a language and region. `en-IN` = English (India). `hi-IN` = Hindi (India). `kn-IN` = Kannada (India). Used by the Web Speech API to select the right speech engine.

**localhost**
Your own computer, when acting as a web server. `http://localhost:3000` means "talk to port 3000 on my own machine." Only you can see it — it's not on the internet.

---

## M

**Markdown**
A simple text formatting syntax. `**bold**` → **bold**. `### Heading` → a heading. The FAQ knowledge base is written in Markdown.

**Max Tokens**
A limit on how long Claude's response can be. 1 token ≈ ¾ of a word. `max_tokens: 1024` allows responses up to ~750 words.

**Mock (testing)**
A fake version of an external service used in tests. The Anthropic API is mocked in integration tests so tests don't make real API calls (slow, expensive, and unpredictable).

---

## N

**Next.js**
A framework built on top of React. It adds server-side features: API routes, server-side rendering, automatic bundling, and file-based routing.

**`node_modules/`**
The folder where npm installs all downloaded packages. It can be hundreds of megabytes. Never commit it to Git — always recreate it with `npm install`.

**npm**
Node Package Manager. A tool for installing and managing JavaScript packages. Comes with Node.js. You use it with commands like `npm install`, `npm run dev`, `npm test`.

---

## P

**POST request**
An HTTP request that sends data to a server. Used when submitting a chat message, submitting the callback form, or sending analytics events. (Contrast with GET, which retrieves data.)

**Props (React)**
Short for "properties." Data passed from a parent component to a child component. Like function arguments but for components. `<MessageBubble message={msg} isLatest={true} />` passes two props.

**Property-Based Testing (PBT)**
A testing technique that generates hundreds of random inputs and checks that certain properties always hold, rather than testing specific examples. Uses the `fast-check` library.

---

## R

**Rate Limiting**
Restricting how many requests a user can make in a given time window. The chat API allows 12 messages per 60 seconds per IP address. Protects against abuse and runaway costs.

**React**
A JavaScript library for building user interfaces. You define components (functions that return JSX), React manages efficiently updating the DOM when data changes.

**Regex (Regular Expression)**
A pattern for matching text. The response validator uses regexes to detect forbidden content. `/\d+\s*(mg|iu)/i` matches "75 IU" or "150mg" (a number followed by a dosage unit).

**Repository (repo)**
A folder tracked by Git, usually stored on GitHub. The entire `ivf-chatbot/` project is a repository.

---

## S

**Server-Side**
Code that runs on a server, not in the browser. API routes (`app/api/`) are server-side. They can access environment variables, make API calls to Anthropic, and read files from disk.

**sessionStorage**
A browser storage mechanism that holds data for the duration of a browser tab session. Data is wiped when the tab is closed. This project uses it to store the conversation, language preference, and consent status.

**State (React)**
Data that can change over time and causes the component to re-render when it does. `const [messages, setMessages] = useState([])` creates a state variable `messages` and a function `setMessages` to update it.

**Stopwords**
Common words (like "the", "and", "is", "for") that are removed before processing text. The FAQ parser removes stopwords when extracting keywords so that common words don't skew retrieval scores.

**System Prompt**
Instructions sent to Claude before the conversation. It defines the AI's persona, rules, constraints, and context (the retrieved FAQ chunks). The user never sees the system prompt.

---

## T

**Tailwind CSS**
A utility-first CSS framework. Instead of writing custom CSS, you apply pre-built classes directly to HTML elements: `className="bg-red-600 text-white px-4 py-3 rounded-xl"`.

**Token (AI)**
The unit of text that language models process. Roughly ¾ of a word. "IVF treatment" = approximately 3 tokens. Billing for Claude API is based on token count.

**TypeScript**
A superset of JavaScript that adds type annotations. `const name: string = "Priya"` — declaring that `name` must be a string. TypeScript catches type-related bugs before the code runs.

---

## U

**Unit Test**
A test that checks one small, isolated function. Fast, no external dependencies. Most tests in `__tests__/` are unit tests.

---

## V

**Vercel**
A cloud platform for deploying Next.js applications. Made by the same team as Next.js. Offers a generous free tier, automatic HTTPS, global CDN, and automatic re-deployment on every `git push`.

---

## W

**Web Speech API**
A browser API for voice recognition (speech-to-text) and speech synthesis (text-to-speech). Wrapped by `lib/voice.ts`. Chrome has the best support.
