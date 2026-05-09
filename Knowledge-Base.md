# Knowledge Base

The chatbot's knowledge comes from a single Markdown file: `content/ivf-faq.md`. This page explains how that file is structured, how the app uses it, and how to add or update content.

---

## What Is the Knowledge Base?

Instead of relying entirely on Claude's general training data, the chatbot has a curated set of Q&A content written and approved by Dr. Mekhala's team. This ensures:

- Answers reflect the **clinic's specific approach** and protocols
- Content is **medically reviewed** rather than pulled from general internet sources
- Responses are **grounded in real information**, reducing the risk of hallucination

When a user asks a question, the system searches this file for the 3 most relevant Q&A pairs and includes them in Claude's instructions. Claude then writes a response informed by that content.

---

## File Location

```
content/ivf-faq.md
```

This is a plain Markdown file. Anyone who can edit a text file can update it — no programming knowledge required.

---

## File Structure

The file uses standard Markdown heading levels:

```markdown
## Topic Name

### Question?
Answer text goes here. Can be multiple paragraphs.

Can include lists:
- Point one
- Point two

### Another Question?
Another answer.

## Another Topic

### Question in this topic?
Answer here.
```

### Rules for the structure
| Rule | Why it matters |
|---|---|
| `##` (two hashes) = Topic | Used to group related questions |
| `###` (three hashes) = Question | Each `###` heading becomes one searchable "chunk" |
| Content under a `###` = Answer | Included in the chunk for retrieval |
| No `#` (one hash) headings | Single `#` is treated as a document title; the parser ignores it |

---

## Topics Covered

The current knowledge base covers:

| Topic | Example questions |
|---|---|
| IVF Process | What is IVF? How many stages are there? |
| Stimulation & Injections | How many injections? What do they do? Can I self-inject? |
| Egg Retrieval | What happens during egg pickup? Is it painful? How many eggs is normal? |
| Embryo Transfer | What is the procedure? How many embryos are transferred? |
| The Two-Week Wait | What symptoms should I expect? How do I manage anxiety? |
| Failed Cycles | What does it mean if IVF fails? What are the next steps? |
| Emotional Support | Is it normal to feel this way? How do I cope? |

---

## How It Is Processed

When the server starts up, `lib/faq-loader.ts` reads the file once and passes it to `lib/faq-parser.ts`. Here is what happens:

### Step 1: Split by topics
The parser splits the file at every `##` heading. Each section becomes a topic.

### Step 2: Split by questions
Within each topic, the content is split at every `###` heading. Each Q&A pair becomes a `FAQChunk`.

### Step 3: Extract keywords
For each chunk, the parser tokenises the content (splits it into words), removes stopwords (common words like "the", "and", "is", "for"), and keeps words longer than 2 characters as keywords.

### Step 4: Generate IDs
Each chunk gets a URL-slug-style ID based on its topic and heading:

```
Topic: "Egg Retrieval"
Heading: "How many eggs are retrieved?"
ID: "egg-retrieval-how-many-eggs-are-retrieved"
```

### Result: An array of FAQChunk objects
```typescript
{
  id: "egg-retrieval-how-many-eggs-are-retrieved",
  topic: "Egg Retrieval",
  heading: "How many eggs are retrieved?",
  content: "The number of eggs retrieved varies...",
  keywords: ["eggs", "retrieved", "number", "varies", "stimulation"]
}
```

---

## How Retrieval Works

When a user sends a message, `lib/retrieval.ts` scores every chunk:

```
chunk score = (keywords in user message × 2) + (words in user message that appear in chunk × 1)
```

The top 3 chunks are selected and passed to Claude as context.

**Example:**

User: *"How painful is egg retrieval?"*

Chunks scored:
- `egg-retrieval-procedure` → high score (matches "egg", "retrieval")
- `egg-retrieval-number-of-eggs` → medium score (matches "egg", "retrieval")
- `stimulation-ohss-risk` → low score (matches "retrieval" weakly)

Claude receives the top 3 chunks and uses them to write a grounded answer.

---

## How to Add New Content

1. Open `content/ivf-faq.md` in any text editor (Notepad, VS Code, etc.)

2. To add a **new question to an existing topic**, find the right `##` topic heading and add a new `###` question + answer below it:

```markdown
## Stimulation & Injections

### Is it safe to travel during stimulation?
Short-distance travel is generally fine, but we recommend staying within 1–2 hours of the clinic during the monitoring phase. Long-haul international travel is not advised. Always check with Dr. Mekhala's team before any travel plans during your cycle.
```

3. To add a **new topic**, add a new `##` heading anywhere in the file:

```markdown
## Frozen Embryo Transfer (FET)

### What is a frozen embryo transfer?
A frozen embryo transfer uses embryos that were created in a previous IVF cycle and stored (cryopreserved). The frozen embryos are thawed and transferred to the uterus in a subsequent cycle...

### How does FET differ from a fresh transfer?
In a fresh transfer, embryos are transferred 3–5 days after egg retrieval in the same cycle...
```

4. Save the file and restart the development server (`npm run dev`). The new content is loaded automatically on startup.

---

## Content Guidelines

When writing FAQ answers:

✅ **Do:**
- Write in a warm, reassuring tone
- Give general ranges (e.g., "most patients need 10–14 days of injections")
- End with a prompt to contact the clinic for personalised advice
- Keep answers under ~300 words per chunk

❌ **Don't:**
- Give specific dosage instructions or medication names
- State specific numbers as universal (every patient is different)
- Write anything that could be interpreted as a diagnosis
- Reference competitor clinics

---

## Keeping the Knowledge Base Updated

The FAQ should be reviewed quarterly (every 3 months) with Dr. Mekhala or the nursing team. IVF protocols and best practices evolve, and outdated content can erode patient trust.

**Suggested review checklist:**
- [ ] Are stimulation protocol descriptions still accurate?
- [ ] Have any success rate figures changed?
- [ ] Are there common questions from patients that aren't covered?
- [ ] Have any answers generated patient confusion or complaints?
