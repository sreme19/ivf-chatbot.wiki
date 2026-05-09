# Components Guide

A React **component** is a reusable piece of the user interface — like a LEGO brick. Each component is a TypeScript file in `components/` that returns HTML-like JSX markup.

---

## Component Map

```
app/page.tsx
└── ConsentScreen        ← shown before consent is given
└── ChatInterface        ← shown after consent
    ├── Header           (inside ChatInterface — not its own file)
    │   ├── Doctor avatar + name
    │   ├── Call / Book / Voice / Language controls
    │   └── LanguageSelector
    ├── EmergencyBanner  ← only visible during emergencies
    ├── MessageBubble    ← one per message (many rendered)
    ├── TypingIndicator  ← shown while AI is responding
    ├── ClinicCTABar     ← shown below error messages
    └── ChatInput        ← always at the bottom
```

---

## ConsentScreen

**File:** `components/ConsentScreen.tsx`

**What it does:** The gate before the chat. Patients must read and accept a disclaimer before talking to the AI.

**What it shows:**
- Dr. Mekhala's photo and title
- A "97% patient approval" badge
- Three key disclaimers:
  1. Educational information only — not medical advice
  2. Not for emergencies — call 112 in a crisis
  3. No conversation is stored
- Dr. Mekhala's credentials strip (MBBS, MS, Fellowship ART, FOGSI, ISAR)
- A single button: **"I understand, start chatting"**

**Props it receives:**
| Prop | Type | Purpose |
|---|---|---|
| `onAccept` | `() => void` | Function called when the button is clicked |

**Beginner note:** `() => void` means "a function that takes no arguments and returns nothing." In this case, it's the function in `page.tsx` that records the consent in `sessionStorage` and switches to the chat view.

---

## ChatInterface

**File:** `components/ChatInterface.tsx`

**What it does:** The main chat window. This is the largest, most complex component — it manages the entire chat experience.

**Props it receives:**
| Prop | Type | Purpose |
|---|---|---|
| `clinicPhone` | `string` | Phone number for the Call button |
| `bookingUrl` | `string` | URL for the Book Consultation button |
| `clinicLocationUrl` | `string` | URL for the Location button |
| `instagramUrl` | `string` | URL for the Instagram button |

**What state it manages** (internal data that changes over time):
| State variable | Type | What it tracks |
|---|---|---|
| `messages` | `Message[]` | The full conversation history |
| `isLoading` | `boolean` | Whether we're waiting for a Claude response |
| `showEmergency` | `boolean` | Whether to show the red emergency banner |
| `error` | `string \| null` | Any error message to display |
| `language` | `'en' \| 'hi' \| 'kn'` | Currently selected language |
| `voiceOutEnabled` | `boolean` | Whether to speak responses aloud |
| `hasUserAskedQuestion` | `boolean` | Whether to show starter question chips |
| `showCallbackDrawer` | `boolean` | Whether the "request callback" panel is open |

**The flow inside ChatInterface:**
1. User submits → `handleSubmit()` is called
2. Message added to `messages` state
3. `isLoading` set to `true` (shows typing indicator)
4. POST request sent to `/api/chat`
5. Response received → added to `messages`
6. `isLoading` set to `false`
7. If voice mode on → response spoken aloud

---

## MessageBubble

**File:** `components/MessageBubble.tsx`

**What it does:** Renders a single chat message. User messages appear on the right (brand colour background). Assistant messages appear on the left (white background).

**Props it receives:**
| Prop | Type | Purpose |
|---|---|---|
| `message` | `Message` | The message object (id, role, content, timestamp) |
| `isLatest` | `boolean` | Whether this is the most recent message (used for styling) |

**Formatting it handles:**
- `**text**` → **bold text**
- `\n` → line break
- Long messages don't overflow — they wrap naturally

---

## ChatInput

**File:** `components/ChatInput.tsx`

**What it does:** The text box at the bottom of the chat where users type their messages.

**Props it receives:**
| Prop | Type | Purpose |
|---|---|---|
| `onSubmit` | `(message: string) => void` | Called when the user sends a message |
| `isLoading` | `boolean` | Disables the input while waiting for a response |
| `disabled` | `boolean` | Disables the input (e.g., during emergencies) |
| `language` | `Language` | Determines placeholder text language |

**Features:**
- **Auto-expand:** The textarea grows as you type more lines
- **Character count:** Shows a warning at 500/1000 chars, blocks at 1000
- **Enter to send:** Pressing Enter sends the message; Shift+Enter adds a new line
- **Voice input button:** If the browser supports speech recognition, a microphone button appears. Clicking it starts voice input and appends the transcript to the text box.

---

## TypingIndicator

**File:** `components/TypingIndicator.tsx`

**What it does:** Shows three animated bouncing dots while the AI is generating a response. It appears as a "message" on the left side of the chat.

**Props:**
| Prop | Type | Purpose |
|---|---|---|
| `visible` | `boolean` | Show or hide the indicator |

When `visible` is `false`, the component renders nothing (`null`). This avoids layout jumps.

---

## EmergencyBanner

**File:** `components/EmergencyBanner.tsx`

**What it does:** A high-contrast red alert banner shown when the emergency detector identifies a crisis keyword in the user's message.

**Props:**
| Prop | Type | Purpose |
|---|---|---|
| `clinicPhone` | `string` | Phone number for the "Call Now" button |
| `language` | `Language \| undefined` | Used to show localised emergency text |

**Accessibility features:**
- `role="alert"` — screen readers announce it immediately
- `aria-live="assertive"` — interrupts whatever is being read to announce this

**What it shows:**
- A warning icon
- Localised emergency message ("Please contact the clinic immediately or seek emergency care...")
- A red "Call Now" button with the clinic phone number

---

## ClinicCTABar

**File:** `components/ClinicCTABar.tsx`

**CTA** stands for **Call To Action** — buttons that encourage users to do something.

**What it does:** A horizontal row of buttons that appears below error messages, giving users direct ways to reach the clinic.

**Props:**
| Prop | Type | Purpose |
|---|---|---|
| `clinicPhone` | `string` | Phone number for the Call button |
| `bookingUrl` | `string` | URL for the Book Consultation button |
| `clinicLocationUrl` | `string` | URL for the Location button |
| `instagramUrl` | `string` | URL for the Instagram button |
| `onCallClick` | `() => void` | Analytics callback when Call is clicked |
| `onBookingClick` | `() => void` | Analytics callback when Book is clicked |
| `onLocationClick` | `() => void` | Analytics callback when Location is clicked |
| `onInstagramClick` | `() => void` | Analytics callback when Instagram is clicked |

**The four buttons:**
| Button | Colour | Action |
|---|---|---|
| Call Clinic | Brand red | Opens phone dialler with `tel:` link |
| Book Consultation | Dark slate | Opens booking URL in new tab |
| Location | White/outlined | Opens Google Maps in new tab |
| Instagram | White/outlined | Opens Instagram in new tab |

---

## How Components Communicate

Components communicate in one direction — **top to bottom** (parent → child). A parent passes data and functions down as **props**. A child calls those functions to communicate back up.

**Example:**

```
ChatInterface (parent)
  → passes onSubmit function to ChatInput (child)
  
ChatInput (child)
  → user presses Send
  → calls onSubmit("Is this normal?")  ← calling the parent's function
  
ChatInterface
  → receives the message
  → updates its own state
  → re-renders everything
```

This is called **unidirectional data flow** — a core React concept.
