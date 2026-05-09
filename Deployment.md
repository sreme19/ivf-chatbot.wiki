# Deployment

Deployment means publishing the app so it's accessible on the internet, not just on your laptop. This app uses **Vercel** — the same company that makes Next.js, so it's the easiest and most reliable option.

---

## Before You Deploy

Make sure:
- [ ] The app runs correctly with `npm run dev`
- [ ] All tests pass with `npm test`
- [ ] You have a GitHub account and the code is pushed there
- [ ] You have your `ANTHROPIC_API_KEY` ready

---

## Option 1: Deploy to Vercel (Recommended)

Vercel offers a **free tier** that is more than enough for this clinic chatbot.

### Step 1: Create a Vercel Account
Go to [vercel.com](https://vercel.com) and sign up with your GitHub account.

### Step 2: Import the Project
1. From the Vercel dashboard, click **"Add New" → "Project"**
2. Find `ivf-chatbot` in the repository list and click **"Import"**
3. Vercel will automatically detect it's a Next.js project

### Step 3: Add Environment Variables
This is the most important step. Vercel does not read your `.env.local` file — you must add each variable manually.

1. In the "Configure Project" screen, find **"Environment Variables"**
2. Add each variable:

| Name | Value |
|---|---|
| `ANTHROPIC_API_KEY` | Your Anthropic key |
| `CLAUDE_MODEL` | `claude-haiku-4-5-20251001` |
| `NEXT_PUBLIC_CLINIC_PHONE` | e.g., `08867181100` |
| `NEXT_PUBLIC_BOOKING_URL` | Your booking URL |
| `NEXT_PUBLIC_CLINIC_LOCATION_URL` | Your Google Maps URL |
| `NEXT_PUBLIC_INSTAGRAM_URL` | Your Instagram URL |

> ⚠️ **The most common deployment mistake:** Forgetting to add `ANTHROPIC_API_KEY`. Without it, every chat message returns "Service temporarily unavailable."

### Step 4: Deploy
Click **"Deploy"**. Vercel will:
1. Clone your code
2. Run `npm run build`
3. Deploy the output to a global CDN

In 2–3 minutes, you'll have a live URL like `ivf-chatbot.vercel.app`.

### Step 5: Set Up a Custom Domain (Optional)
1. In your project settings → **"Domains"**
2. Add your domain (e.g., `chat.indiraivf.com`)
3. Follow Vercel's instructions to update your domain's DNS records

---

## Automatic Re-Deployment

Once connected to GitHub, **every `git push` to the `main` branch triggers a new deployment automatically.** This means:

1. You make a change on your laptop
2. You commit and push: `git push origin main`
3. Vercel detects the push, rebuilds the app, and deploys it
4. The live site is updated in ~2 minutes

You can also see deployment logs in the Vercel dashboard if something goes wrong.

---

## Option 2: Self-Host on a VPS

If you prefer to host on your own server (e.g., AWS EC2, DigitalOcean Droplet):

### Requirements
- Node.js 18+ installed on the server
- A process manager like `pm2` to keep the app running

### Steps

```bash
# On your server
git clone https://github.com/sreme19/ivf-chatbot.git
cd ivf-chatbot
npm install
npm run build

# Create the env file with your variables
nano .env.local
# (paste in your variables, save with Ctrl+X)

# Start the app
npm start
# App runs on port 3000

# To keep it running after closing the terminal, use pm2:
npm install -g pm2
pm2 start "npm start" --name ivf-chatbot
pm2 save
pm2 startup   # follow instructions to run on reboot
```

Set up **Nginx** or **Caddy** as a reverse proxy to serve the app on port 80/443 with HTTPS.

---

## Build Process

When you run `npm run build` (which Vercel does automatically), Next.js:

1. Compiles all TypeScript to JavaScript
2. Bundles and minifies all React components
3. Pre-renders any static pages
4. Creates the `.next/` output folder

The result is a production-optimised app that is much faster than the development version.

> **Note:** The `app/api/` routes cannot be statically exported — they require a Node.js server to run. This means you cannot deploy to purely static hosts like GitHub Pages. You need a host that supports Node.js server functions (Vercel, Railway, Render, AWS, etc.)

---

## Checking a Deployment

After deploying, run through this checklist:

1. **Consent screen appears** — open the URL in an Incognito window
2. **Chat works** — send a test message like "What is IVF?"
3. **Emergency detection works** — type "I have severe pain" (should show red banner)
4. **Language switching works** — switch to Hindi and send a message
5. **CTA buttons work** — click "Call Clinic" (phone dialler should open)
6. **No "Service temporarily unavailable"** — if you see this, check that `ANTHROPIC_API_KEY` is set in Vercel environment variables

---

## Monitoring and Logs

### Vercel logs
- Go to your project → **"Deployments"** → click a deployment → **"Functions"** tab
- All `console.log` and `console.error` calls from `/api/` routes appear here
- Look for `[api/chat] ANTHROPIC_API_KEY is not set` or `[api/chat] Claude API error`

### Error alerts
Vercel can send email or Slack alerts when deployments fail. Set this up in **Settings → Notifications**.

---

## Cost Estimates

### Vercel (hosting)
- Free tier: 100 GB bandwidth/month, unlimited deployments, serverless function calls up to 100GB-hours
- For a single clinic's chatbot, the free tier is sufficient

### Anthropic (Claude API)
- `claude-haiku-4-5-20251001` pricing (as of May 2026): approximately $0.00025 per 1000 input tokens and $0.00125 per 1000 output tokens
- A typical chat message exchange uses ~2000 tokens (system prompt + context + message + response)
- Cost per message: ~$0.003 (less than half a US cent)
- 1000 questions per month = ~$3 in API costs
