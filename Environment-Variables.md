# Environment Variables

Environment variables are settings that live outside your code. They let you configure the app differently for different situations (development on your laptop vs. production on the internet) without changing any code.

---

## Where They Live

| File | Purpose | In Git? |
|---|---|---|
| `.env.local` | Your actual secrets and settings | ❌ No — never commit this |
| `.env.example` | A safe template showing what variables are needed | ✅ Yes — this is committed |

When you run `npm run dev` or `npm run build`, Next.js automatically reads `.env.local` and makes those values available to the code.

> **Why never commit `.env.local`?** It contains your API key. If that key is in Git, anyone who sees your repository can use it — racking up charges on your Anthropic account. The `.gitignore` file is set up to block `.env.local` from ever being committed.

---

## Complete Variable Reference

### `ANTHROPIC_API_KEY`
**Required: YES**

Your Anthropic Claude API key. This is the password that lets your app call Claude.

```
ANTHROPIC_API_KEY=sk-ant-api03-xxxxxxxxxxxxxxxxxxxx
```

**Where to get it:** [console.anthropic.com](https://console.anthropic.com) → API Keys → Create Key

**What happens without it:** Every chat message returns "Service temporarily unavailable. Please contact the clinic directly." The check is in `app/api/chat/route.ts` lines 85–94.

---

### `CLAUDE_MODEL`
**Required: NO** (defaults to `claude-haiku-4-5-20251001`)

Which Claude model to use for generating responses.

```
CLAUDE_MODEL=claude-haiku-4-5-20251001
```

**Available models (as of May 2026):**
| Model | Speed | Cost | Best for |
|---|---|---|---|
| `claude-haiku-4-5-20251001` | Fastest | Cheapest | Short factual answers (current default) |
| `claude-sonnet-4-6` | Medium | Medium | More nuanced, longer responses |
| `claude-opus-4-7` | Slowest | Most expensive | Complex reasoning (overkill for FAQ chatbot) |

**When to change it:** If responses feel too shallow or generic, try Sonnet. If costs are high, stick with Haiku.

---

### `NEXT_PUBLIC_CLINIC_PHONE`
**Required: YES** (used in multiple UI components)

The clinic's phone number. Appears in the chat header and CTA buttons as a `tel:` link (tapping it on mobile opens the phone dialler).

```
NEXT_PUBLIC_CLINIC_PHONE=08867181100
```

> **What does `NEXT_PUBLIC_` mean?** Next.js has two types of env variables. Variables starting with `NEXT_PUBLIC_` are embedded into the browser JavaScript bundle — the user's browser can see them. Variables *without* `NEXT_PUBLIC_` are server-only — never sent to the browser. API keys must **never** have `NEXT_PUBLIC_` because that would expose them to everyone.

---

### `NEXT_PUBLIC_BOOKING_URL`
**Required: YES** (defaults to `#` if missing)

The URL of the clinic's online booking system. Opens in a new tab when the user clicks "Book Consultation."

```
NEXT_PUBLIC_BOOKING_URL=https://www.indiraivf.com/karnataka/best-ivf-center-in-rajaji-nagar
```

---

### `NEXT_PUBLIC_CLINIC_LOCATION_URL`
**Required: NO** (defaults to a Google Maps search for "Indira IVF Rajajinagar")

Google Maps link to the clinic's location. Opens in a new tab when the user clicks "Location."

```
NEXT_PUBLIC_CLINIC_LOCATION_URL=https://maps.google.com/?q=Indira+IVF+Rajajinagar
```

---

### `NEXT_PUBLIC_INSTAGRAM_URL`
**Required: NO** (defaults to `https://www.instagram.com/kicks_and_cries`)

Dr. Mekhala's Instagram profile URL. Opens in a new tab when the user clicks "Instagram."

```
NEXT_PUBLIC_INSTAGRAM_URL=https://www.instagram.com/dr_mekhala_ivf
```

---

### `NEXT_PUBLIC_CLINIC_WHATSAPP`
**Required: NO**

A WhatsApp phone number in international format (e.g., `911234567890` for an Indian number). Currently defined but the WhatsApp button has been removed from the UI.

```
NEXT_PUBLIC_CLINIC_WHATSAPP=911234567890
```

---

### Analytics Variables (all optional)

These are only needed if you want to send event data to a third-party analytics platform. If none are set, events are only logged to the server console.

| Variable | Platform | Example value |
|---|---|---|
| `POSTHOG_API_KEY` | PostHog | `phc_xxxxxxxxxxxx` |
| `POSTHOG_HOST` | PostHog | `https://app.posthog.com/capture/` |
| `MIXPANEL_TOKEN` | Mixpanel | `abc123def456` |
| `GA4_MEASUREMENT_ID` | Google Analytics 4 | `G-XXXXXXXXXX` |
| `GA4_API_SECRET` | Google Analytics 4 | `xxxxxxxxxxxx` |

---

## Full `.env.local` Template

```bash
# ============================================
# REQUIRED
# ============================================

# Anthropic API key — get from console.anthropic.com
ANTHROPIC_API_KEY=sk-ant-api03-your-key-here

# ============================================
# OPTIONAL — Claude model selection
# ============================================
CLAUDE_MODEL=claude-haiku-4-5-20251001

# ============================================
# CLINIC CONTACT DETAILS (shown in UI)
# ============================================
NEXT_PUBLIC_CLINIC_PHONE=08867181100
NEXT_PUBLIC_CLINIC_WHATSAPP=911234567890
NEXT_PUBLIC_BOOKING_URL=https://www.indiraivf.com/your-booking-url
NEXT_PUBLIC_CLINIC_LOCATION_URL=https://maps.google.com/?q=Indira+IVF+Rajajinagar
NEXT_PUBLIC_INSTAGRAM_URL=https://www.instagram.com/your_handle

# ============================================
# ANALYTICS (all optional)
# ============================================
# POSTHOG_API_KEY=phc_xxxxx
# POSTHOG_HOST=https://app.posthog.com/capture/
# MIXPANEL_TOKEN=xxxxx
# GA4_MEASUREMENT_ID=G-XXXXXX
# GA4_API_SECRET=xxxxx
```

---

## For Deployment (Vercel)

When you deploy to Vercel, `.env.local` is **not** uploaded — it only exists on your machine. You must add each variable manually in the Vercel dashboard:

1. Go to your project on [vercel.com](https://vercel.com)
2. Click **Settings** → **Environment Variables**
3. Add each variable (Name + Value)
4. Make sure `ANTHROPIC_API_KEY` is added — this is the most common reason for "Service temporarily unavailable" errors in production

See [Deployment](Deployment) for the full step-by-step guide.
