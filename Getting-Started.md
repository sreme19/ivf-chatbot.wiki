# Getting Started

This page will take you from zero to a running app on your computer. No prior experience needed — every step is explained.

---

## What You Need First

Before you begin, you need four things installed on your computer:

### 1. Node.js (version 18 or newer)
Node.js is the engine that runs JavaScript on your computer (outside of a browser).

- Go to [nodejs.org](https://nodejs.org) and download the **LTS** version (the one marked "Recommended for most users")
- Run the installer, click through the defaults
- To verify it worked, open your Terminal (Mac) or Command Prompt (Windows) and type:
  ```
  node --version
  ```
  You should see something like `v20.11.0`. If you do, Node.js is ready.

### 2. npm (comes with Node.js)
npm is a tool that downloads code packages. It's installed automatically with Node.js.

Verify it works:
```
npm --version
```
You should see something like `10.2.4`.

### 3. Git
Git is version control — it tracks changes to code and lets you download this project.

- Mac: Open Terminal and type `git --version`. If it's not installed, it will offer to install it for you.
- Windows: Download from [git-scm.com](https://git-scm.com)

### 4. An Anthropic API Key
The chatbot is powered by Claude, Anthropic's AI. You need an API key to access it.

- Go to [console.anthropic.com](https://console.anthropic.com)
- Create an account and generate an API key
- Copy it — you'll need it in Step 3 below. It looks like: `sk-ant-api03-...`

---

## Step 1: Download the Code

Open your Terminal and run:

```bash
git clone https://github.com/sreme19/ivf-chatbot.git
cd ivf-chatbot
```

**What just happened?** `git clone` downloaded a copy of the entire project to your computer into a folder called `ivf-chatbot`. `cd ivf-chatbot` moved your Terminal into that folder.

---

## Step 2: Install Dependencies

```bash
npm install
```

This downloads all the third-party packages the project needs (React, Tailwind, the Anthropic SDK, etc.) into a folder called `node_modules`. This can take 1–2 minutes.

> **Beginner tip:** `node_modules` can be hundreds of megabytes. It's never committed to Git — you always recreate it by running `npm install`. If something seems broken, deleting `node_modules` and running `npm install` again fixes many problems.

---

## Step 3: Set Up Your Environment Variables

The app needs secret keys and configuration values. These live in a file called `.env.local` that is **never uploaded to GitHub** (it's in `.gitignore` for security).

Copy the example file:
```bash
cp .env.example .env.local
```

Now open `.env.local` in any text editor and fill in the values:

```
ANTHROPIC_API_KEY=sk-ant-api03-your-actual-key-here
CLAUDE_MODEL=claude-haiku-4-5-20251001

NEXT_PUBLIC_CLINIC_PHONE=08867181100
NEXT_PUBLIC_BOOKING_URL=https://www.indiraivf.com/your-booking-link
NEXT_PUBLIC_CLINIC_LOCATION_URL=https://maps.google.com/?q=Indira+IVF+Rajajinagar
NEXT_PUBLIC_INSTAGRAM_URL=https://www.instagram.com/your_handle
```

**The only required secret is `ANTHROPIC_API_KEY`.** The others are clinic-specific URLs — replace them with the real ones or leave them as placeholders for local testing.

See [Environment Variables](Environment-Variables) for a full explanation of every setting.

---

## Step 4: Start the App

```bash
npm run dev
```

You'll see output like:
```
▲ Next.js 14.x
- Local:        http://localhost:3000
- Ready in 2.1s
```

Open your browser and go to **http://localhost:3000**. You should see the consent screen, and after accepting, the chatbot.

> **What is `localhost:3000`?** It's your computer acting as a web server. Only you can see it — it's not on the internet yet.

---

## Step 5: Try It Out

1. Click **"I understand, start chatting"** on the consent screen
2. Type a question like *"What is IVF?"* or *"How many injections will I need?"*
3. The chatbot should respond within a few seconds

If you see **"Service temporarily unavailable"**, your API key is missing or incorrect — see [Troubleshooting](Troubleshooting).

---

## Other Commands

| Command | What it does |
|---|---|
| `npm run dev` | Start the app in development mode (with live reload) |
| `npm run build` | Create a production-ready build |
| `npm start` | Run the production build locally |
| `npm test` | Run the automated tests |
| `npx tsc --noEmit` | Check for TypeScript type errors without building |

---

## Folder You're Now In

After setup, your folder should look like this:

```
ivf-chatbot/
├── .env.local          ← your secret keys (never commit this)
├── app/                ← pages and API routes
├── components/         ← visual building blocks
├── lib/                ← core logic utilities
├── content/            ← the FAQ knowledge base (Markdown)
├── types/              ← TypeScript type definitions
├── public/             ← images (Dr. Mekhala's photo, logo)
├── node_modules/       ← downloaded packages (don't touch)
└── package.json        ← project manifest
```

Next: read [Project Structure](Project-Structure) for a detailed breakdown of every file.
