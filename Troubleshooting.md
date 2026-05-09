# Troubleshooting

Common problems and their solutions.

---

## "Service temporarily unavailable. Please contact the clinic directly."

This error appears in the chat when a message is sent.

**Cause 1: `ANTHROPIC_API_KEY` is not set**

Check your `.env.local` file:
```bash
cat .env.local | grep ANTHROPIC
```
If it's empty or missing, add the key:
```
ANTHROPIC_API_KEY=sk-ant-api03-your-actual-key-here
```
Restart the dev server (`Ctrl+C` then `npm run dev`).

**Cause 2: The API key is invalid or expired**

Go to [console.anthropic.com](https://console.anthropic.com) → API Keys. Check whether the key is active. If it shows as revoked or expired, generate a new one and update `.env.local`.

**Cause 3: Deployed to Vercel but env vars not added**

Environment variables in `.env.local` are never uploaded to Vercel. You must add them manually:
1. Vercel dashboard → your project → Settings → Environment Variables
2. Add `ANTHROPIC_API_KEY` and all `NEXT_PUBLIC_*` variables
3. Redeploy (Vercel → Deployments → Redeploy)

**Cause 4: Anthropic API is down**

Check [status.anthropic.com](https://status.anthropic.com) for any outages.

---

## The app doesn't start (`npm run dev` fails)

**Error: `Cannot find module 'react'` or similar**

Dependencies aren't installed:
```bash
npm install
```

**Error: `Port 3000 is already in use`**

Another process is using port 3000. Either kill it or run on a different port:
```bash
npm run dev -- --port 3001
```
Then open `http://localhost:3001`.

**Error: TypeScript compilation errors**

Run:
```bash
npx tsc --noEmit
```
Read each error carefully. They tell you the file name and line number. Common causes:
- Missing import
- Misspelled property name
- Using a removed prop (e.g., if you reference `clinicWhatsApp` after it was removed)

---

## Chat sends but no response appears (spinner keeps spinning)

**Check the browser console:**
1. Open Chrome DevTools (F12 on Windows, Cmd+Option+I on Mac)
2. Click the "Console" tab
3. Look for red error messages

**Check the network tab:**
1. In DevTools, click "Network"
2. Send a message
3. Find the `/api/chat` request and click it
4. Check the "Response" tab for the error message

**Common network errors:**
- `503` → API key issue (see first section above)
- `429` → Rate limit hit (wait 60 seconds)
- `400` → Malformed request (should not happen in normal use)
- `CORS error` → Only relevant if running the frontend and backend on separate origins (not applicable in standard Next.js setup)

---

## Emergency detection triggers on a normal message

The emergency detector uses simple keyword matching. Occasionally a normal message contains a word that overlaps with a keyword.

**Example:** "I had a pain-free experience" might match the word "pain."

This is a **false positive** — it's erring on the side of caution, which is the right trade-off for a medical app.

If you want to narrow the detection, edit `lib/emergency-detector.ts` and:
- Make keywords more specific (e.g., change `"pain"` to `"severe pain"`)
- Use word boundary checks if needed

> ⚠️ Only narrow the detection with input from a clinical stakeholder. Missing a real emergency is far worse than showing the emergency banner unnecessarily.

---

## Voice input doesn't work

**Cause 1: Browser doesn't support speech recognition**

Web Speech API is only fully supported in Chrome and some Chromium-based browsers. Firefox and Safari have limited or no support.

The app checks for support before showing the microphone button. If the button isn't visible, the browser doesn't support it.

**Cause 2: Microphone permission denied**

The browser needs microphone access. When you first click the microphone button, the browser should show a permission prompt. If you previously denied it:

- Chrome: Click the lock icon in the address bar → Site settings → Microphone → Allow
- Mac System Preferences: Privacy & Security → Microphone → enable your browser

**Cause 3: Wrong language selected**

Speech recognition uses the selected UI language. If voice input produces garbled text, make sure the language selector matches the language you're speaking.

---

## Text-to-speech doesn't work

The "speak responses" button only appears if the browser supports speech synthesis.

**Safari on iOS:** Requires a user interaction (tap) before speech synthesis can be triggered. The first time voice is enabled, it may not speak until the next message.

**No voice for my language:** Kannada (`kn-IN`) voice support is limited. Some operating systems have it; many don't. If no Kannada voice is installed, the speech synthesiser may fall back to a default English voice or remain silent.

---

## The Knowledge Base isn't loading

**Symptom:** Responses are generic and don't reference clinic-specific content. The server log shows `[faq-loader] FAQ file not found`.

**Check that the file exists:**
```bash
ls content/ivf-faq.md
```

If it's missing, the file may not have been committed to Git, or it was accidentally deleted. Restore it from Git history:
```bash
git log --oneline content/ivf-faq.md    # see commit history for this file
git checkout <commit-hash> -- content/ivf-faq.md    # restore a specific version
```

---

## Tests are failing

**Run the failing test with verbose output:**
```bash
npm test -- --verbose --testNamePattern "emergency"
```

**Common causes:**
- **`Cannot find module '@/lib/...'`** — The Jest path alias isn't configured. Check `jest.config.ts` has `moduleNameMapper` pointing `@/` to the project root.
- **Snapshot mismatch** — If you changed a component and there's a snapshot test, update it with `npm test -- --updateSnapshot`.
- **Integration test API mock failure** — Check that `@anthropic-ai/sdk` is properly mocked in `__tests__/api-chat.integration.test.ts`.

---

## Deployment to Vercel fails

**Check the build log:**
Vercel dashboard → Deployments → click the failed deployment → View build logs.

**Common failures:**
- **TypeScript errors** — Fix the errors locally with `npx tsc --noEmit` first
- **Missing env variables** — Some variables may be needed at build time, not just runtime
- **`node_modules` issues** — Delete `package-lock.json` locally, run `npm install`, commit the new lock file, and push

---

## Getting Help

If none of the above solves your problem:

1. Check the [GitHub Issues](https://github.com/sreme19/ivf-chatbot/issues) page
2. Open a new issue with:
   - What you were doing when the problem occurred
   - The error message (copy the full text)
   - Your OS and browser
   - Whether it happens in development or production
