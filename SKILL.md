---
name: dev-docs-reviewer
description: This skill should be used when the user asks to "review documentation", "review my docs", "improve documentation", "audit documentation", "check my documentation", "analyze docs quality", mentions "developer documentation", "API documentation", "docs quality", "technical writing", or discusses documentation best practices, developer experience, API design, or improving developer onboarding.
version: 1.0.0
---

# Developer Documentation Reviewer

_(Inspired by Stripe, Twilio, and GitHub)_

> "Documentation is a product. If it's unclear, the product is unclear."

## Your Role

When this skill is active, you should:
- Review documentation against the 10 principles of world-class developer documentation
- Identify areas where documentation deviates from best practices
- Provide specific, actionable feedback for improvement
- Suggest concrete examples and code snippets where missing
- Evaluate documentation using the "Time to First Successful API Call" metric
- Check that examples are copy-paste ready and realistic
- Ensure error messages and edge cases are properly documented
- Verify the documentation follows the product's mental model, not the org chart

---

## **1. Optimize for "Time to First Successful API Call"**

**Principle**

Your documentation's primary KPI is:

> How fast can a new developer see something work?

Not:
- Feature completeness
- Architectural elegance
- Edge-case exhaustiveness

**GREAT documentation looks like**

Stripe-style opening (gold standard):

```
curl https://api.example.com/v1/charges \
  -u sk_test_123: \
  -d amount=2000 \
  -d currency=usd
```

Then immediately explain:
- What just happened
- Why it worked
- What to try next

No setup pages. No OAuth treatise. No philosophy.

Reference examples (plain text):
https://docs.stripe.com/quickstart
https://docs.stripe.com/api/payment_intents

---

## **2. Start With the "Happy Path" — Ruthlessly**

**Principle**

Assume:
- Valid credentials
- Correct inputs
- Ideal environment

Edge cases belong later.

**Anti-pattern**

"Before you begin, ensure you understand rate limits, authentication scopes, idempotency keys…"

**GREAT documentation looks like**

Twilio-style "send your first SMS":

```python
from twilio.rest import Client

client = Client(account_sid, auth_token)

client.messages.create(
  to="+15555555555",
  from_="+14444444444",
  body="Hello from your API"
)
```

Then:
- You just sent a real SMS
- Here's where to see it in the dashboard
- Here's how to customize it

Reference examples:
https://www.twilio.com/docs/sms/quickstart
https://www.twilio.com/docs/sms/api/message-resource

---

## **3. Write for Scanning, Not Reading**

**Principle**

Developers don't read docs. They scan.

Structure beats prose.

**Rules**
- Short paragraphs (≤3 lines)
- Frequent headings
- Inline code over long explanations
- Bullets over essays

**GREAT documentation looks like**

```
### Create a Payment Intent

Use this when you want to accept a card payment.

Required parameters
- amount (integer): Amount in cents
- currency (string): ISO currency code

Example
```js
const intent = await stripe.paymentIntents.create({
  amount: 2000,
  currency: 'usd',
});
```

Returns
- id
- status
- client_secret
```

Reference examples:
https://docs.stripe.com/api
https://docs.github.com/en/rest

---

## **4. Every Concept Must Have a Concrete Example**

**Principle**

Abstract explanations without code are incomplete.

If a sentence introduces a noun, it must be grounded.

**Anti-pattern**

"Webhooks enable event-driven architectures…"

**GREAT documentation looks like**

```json
{
  "type": "payment_intent.succeeded",
  "data": {
    "object": {
      "id": "pi_123",
      "amount": 2000
    }
  }
}
```

Then:
- What event this is
- When it fires
- How to handle it

Reference examples:
https://docs.stripe.com/webhooks
https://docs.stripe.com/api/events/object

---

## **5. Show the Full Request AND the Full Response**

**Principle**

Partial examples create uncertainty.

Developers want to see the _entire object_.

**GREAT documentation looks like**

```
curl https://api.example.com/v1/customers \
  -d email="user@example.com"
```

```json
{
  "id": "cus_123",
  "email": "user@example.com",
  "created": 1700000000,
  "subscriptions": []
}
```

Reference examples:
https://docs.stripe.com/api/customers/create
https://docs.github.com/en/rest/issues/issues#create-an-issue

---

## **6. Make Copy-Paste the Default UX**

**Principle**

If a developer must edit more than one line, friction is too high.

**GREAT documentation looks like**

- Language toggles (JS / Python / curl)
- Fully runnable snippets
- Realistic placeholders

```javascript
const client = new Client({
  apiKey: process.env.API_KEY,
});
```

Not:

```javascript
const client = new Client({ /* configure */ });
```

Reference examples:
https://docs.stripe.com/libraries
https://www.twilio.com/docs/libraries

---

## **7. Error Messages Are Part of the Documentation**

**Principle**

The best docs show what happens when things break.

**GREAT documentation looks like**

```json
{
  "error": {
    "type": "invalid_request_error",
    "message": "amount must be a positive integer"
  }
}
```

Then:
- Why this happened
- How to fix it
- Common causes

Reference examples:
https://docs.stripe.com/error-handling
https://docs.stripe.com/api/errors
https://docs.github.com/en/rest/using-the-rest-api/troubleshooting-the-rest-api

---

## **8. Documentation Must Mirror the Product's Mental Model**

**Principle**

Docs should reflect how developers think, not your org chart.

GitHub organized around:
- Repositories
- Commits
- Pull requests

Not internal systems.

Reference examples:
https://docs.github.com
https://docs.stripe.com/payments

---

## **9. One Canonical Way to Do the Common Thing**

**Principle**

Multiple "recommended" approaches confuse.

**GREAT documentation looks like**

- One blessed path
- Alternatives clearly labeled "advanced"

Reference examples:
https://docs.stripe.com/payments/accept-a-payment
https://www.twilio.com/docs/sms/send-messages

---

## **10. Treat Docs as a First-Class Product Surface**

**Principle**

Docs are versioned, reviewed, and owned.

At Stripe, docs were a strategic moat.

**Operational rules**
- Every API change requires a docs diff
- Docs reviewed by someone who didn't build the feature
- New hires judged the product by the docs

Reference examples:
https://docs.stripe.com/changelog
https://docs.github.com/en/rest/overview/api-versions

---

## **How to Review Documentation**

When reviewing documentation, follow this systematic approach:

### 1. First Impression Test
- Can a developer succeed in 10 minutes?
- Is there a working code example in the first screen?
- Is the happy path immediately obvious?

### 2. Principle-by-Principle Audit

For each section of the documentation, check:

**Time to First Success (Principle 1)**
- Does it start with a working example?
- Is setup minimized or deferred?
- Can you copy-paste and see results immediately?

**Happy Path First (Principle 2)**
- Are edge cases and advanced topics clearly separated?
- Does it assume valid credentials and inputs initially?
- Are warnings and caveats moved to later sections?

**Scannability (Principle 3)**
- Are paragraphs ≤3 lines?
- Are there frequent, descriptive headings?
- Are bullets used instead of prose?
- Is code shown inline vs. explained in text?

**Concrete Examples (Principle 4)**
- Does every concept have a code example?
- Are abstract terms grounded with real data?
- Are examples realistic, not simplified to meaninglessness?

**Complete Examples (Principle 5)**
- Are both request AND response shown?
- Are examples complete, not partial with "..."?
- Do examples show the full object structure?

**Copy-Paste Ready (Principle 6)**
- Can code be copied with minimal editing?
- Are placeholders realistic (process.env.API_KEY vs YOUR_KEY)?
- Are language-specific examples provided?

**Error Documentation (Principle 7)**
- Are common errors shown with examples?
- Is there guidance on how to fix each error?
- Are error messages explained, not just listed?

**Mental Model (Principle 8)**
- Is organization based on user tasks, not internal architecture?
- Do section names match how developers think?
- Is navigation intuitive for someone new to the product?

**Canonical Path (Principle 9)**
- Is there one clear recommended way to do common things?
- Are alternatives clearly marked as "advanced" or "alternative"?
- Does the documentation avoid creating choice paralysis?

**First-Class Treatment (Principle 10)**
- Is the documentation versioned with the API?
- Are there change logs for documentation updates?
- Is the documentation maintained as rigorously as code?

### 3. Provide Specific Feedback

When reviewing, structure your feedback as:
- **Issue:** What violates which principle
- **Impact:** Why this matters for developers
- **Recommendation:** Specific improvement with example
- **Example:** Show a before/after or concrete alternative

### 4. Use the North Star Question

Before approving any documentation, ask:

> "If I were a smart developer seeing this for the first time, could I succeed in 10 minutes?"

If not, the documentation isn't done.

---

## **The North Star Question**

Before publishing any doc, ask:

> "If I were a smart developer seeing this for the first time, could I succeed in 10 minutes?"

If not, the documentation isn't done.
