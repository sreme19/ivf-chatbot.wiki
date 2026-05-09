# Testing

Automated tests verify that the critical parts of the app behave correctly. For a medical-adjacent application like this one, tests aren't optional — they're how we ensure that the safety system doesn't silently break when someone edits the code.

---

## Running Tests

```bash
# Run all tests
npm test

# Run a single test file
npm test -- emergency-detector

# Run with verbose output (see each test's name)
npm test -- --verbose

# Run with coverage report (see which lines are tested)
npm test -- --coverage
```

---

## Test Files Overview

All tests live in the `__tests__/` folder.

| File | Type | What it tests |
|---|---|---|
| `emergency-detector.test.ts` | Unit | Emergency keyword detection |
| `emergency-detector.pbt.test.ts` | Property-based | Emergency detection with random inputs |
| `faq-loader.test.ts` | Unit | Loading and caching the FAQ file |
| `faq-parser.test.ts` | Unit | Parsing Markdown into FAQ chunks |
| `retrieval.test.ts` | Unit | FAQ relevance scoring and ranking |
| `retrieval.pbt.test.ts` | Property-based | Retrieval with random queries |
| `response-validator.test.ts` | Unit | Forbidden pattern detection |
| `response-validator.pbt.test.ts` | Property-based | Validator with random responses |
| `prompt-builder.test.ts` | Unit | System prompt assembly |
| `api-chat.integration.test.ts` | Integration | Full `/api/chat` route |

---

## Types of Tests

### Unit Tests
A unit test checks one small, isolated piece of logic. It doesn't need a database, network, or Claude API.

**Example — from `emergency-detector.test.ts`:**
```typescript
it('detects "severe pain" as an emergency', () => {
  const result = detectEmergency('I have severe pain in my abdomen')
  expect(result.isEmergency).toBe(true)
  expect(result.matchedKeywords).toContain('severe pain')
})

it('does not flag a normal question as an emergency', () => {
  const result = detectEmergency('What is the two-week wait?')
  expect(result.isEmergency).toBe(false)
})
```

**What `expect(...).toBe(true)` means:** "Assert that this value equals `true`. If it doesn't, the test fails and prints a message."

---

### Property-Based Tests (PBT)

A property-based test doesn't check one specific example — it generates **hundreds of random inputs** and verifies that certain properties always hold.

**The library used:** `fast-check` (listed in `package.json` dev dependencies)

**Example — from `emergency-detector.pbt.test.ts`:**
```typescript
it('always returns isEmergency: false for non-keyword strings', () => {
  fc.assert(
    fc.property(fc.string(), (randomString) => {
      // Generate 100+ random strings that don't contain any keywords
      const result = detectEmergency(randomString.replace(/severe|bleeding|pain/gi, ''))
      return result.isEmergency === false || result.matchedKeywords.length > 0
    })
  )
})
```

**Why this matters:** Unit tests only check examples you thought of. Property-based tests find edge cases you didn't think of — like what happens with emoji, very long strings, strings in unusual Unicode ranges, or strings that accidentally match a keyword fragment.

---

### Integration Tests

Integration tests check multiple parts of the system working together.

**File:** `__tests__/api-chat.integration.test.ts`

This test mounts the actual Next.js API route and sends mock HTTP requests to it, checking that:
- A normal message returns a proper response shape
- An emergency message returns `isEmergency: true` and no Claude call is made
- A missing API key returns a 503 error
- Rate limiting blocks requests after 12 per minute

The Anthropic SDK is **mocked** in these tests — it returns a fake response rather than making real API calls. This keeps tests fast and free (no Claude API charges).

---

## What Is Tested and Why

### Emergency detection — tested most thoroughly
This is the most safety-critical logic. If emergency detection silently breaks, a patient in crisis might receive a chatty informational response instead of an urgent "call the clinic now" message.

Tests cover:
- Keywords in all three languages
- Keywords embedded in longer sentences
- Case insensitivity (`SEVERE PAIN` same as `severe pain`)
- No false positives on ordinary questions
- Random inputs (PBT)

### Response validation — tested for all forbidden patterns
Every forbidden pattern has at least one positive test (catches the bad content) and one negative test (doesn't falsely reject good content).

### Retrieval scoring — tested for correct ranking
Given a set of fake FAQ chunks, does the retrieval function return them in the correct order? Does it handle an empty chunk list? Does it handle a query with no matching keywords?

### FAQ parser — tested for Markdown structure
Does it correctly extract topics, headings, content, and keywords from a valid FAQ file? Does it gracefully handle malformed Markdown (missing headings, empty sections)?

---

## Writing a New Test

Here's a simple template:

```typescript
// __tests__/my-feature.test.ts
import { myFunction } from '@/lib/my-module'

describe('myFunction', () => {
  it('does the right thing with normal input', () => {
    const result = myFunction('normal input')
    expect(result).toBe('expected output')
  })

  it('handles empty input without crashing', () => {
    const result = myFunction('')
    expect(result).not.toBeNull()
  })
})
```

- `describe` groups related tests together
- `it` describes one specific scenario
- `expect(result).toBe(value)` asserts the result equals a value
- `expect(result).not.toBeNull()` asserts the result is not null
- `expect(fn).toThrow()` asserts the function throws an error

---

## Test Configuration

**File:** `jest.config.ts`

The test runner is **Jest**, configured to:
- Use `ts-jest` to compile TypeScript before running
- Use `jsdom` as the simulated browser environment (needed for components that use `window` or `document`)
- Resolve `@/` path alias (so `import { x } from '@/lib/foo'` works in tests)
