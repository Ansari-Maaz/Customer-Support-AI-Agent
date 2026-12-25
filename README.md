# Customer Support Agent

A command-line support agent for a fictional online store, Aster & Row. It answers store policy questions with cited sources and looks up orders without returning private customer data. When it can't answer reliably, it says so and recommends a person.

It is rule-based: it makes no calls to an LLM or any other API, has no npm dependencies, and needs no API key.

This project began as a take-home assignment. The company, policies, customers and orders are all made up. The assignment supplied the documents in `knowledge-base/`, the order data in `data/` and the 15 cases in `evaluation/visible-cases.json`.

## Example

```text
You: How long do I have to return a backpack?

The standard return window is 30 calendar days from delivery for eligible items. Sources: 01-returns-policy-current.md — Standard return window.

Sources:
- 01-returns-policy-current.md — Standard return window

You: Where is ORD-1007?

Order ORD-1007 is shipped. Carrier: UPS.

You: When will it arrive?

Order ORD-1007 is shipped. Carrier: UPS. Estimated delivery: August 22, 2026.
```

## Setup

You need Git and Node.js 20 or later. There is nothing to install after cloning.

```bash
git clone https://github.com/Ansari-Maaz/Customer-Support-AI-Agent.git
cd Customer-Support-AI-Agent
npm start
```

Type `exit` to quit. Order IDs run from `ORD-1001` to `ORD-1012`.

| Command | What it does |
|---|---|
| `npm start` | Starts the agent |
| `npm run start:debug` | Starts the agent and prints a JSON trace for each reply |
| `npm test` | Runs the unit tests |
| `npm run evaluate` | Runs the 20 evaluation cases and prints each result |
| `npm run build:index` | Writes the document passages to `generated/knowledge-index.json` for inspection; the agent does not read this file |

## How it works

Each message goes through fixed checks in [`src/agent.js`](src/agent.js), in this order: requests for secrets or private data, order questions, requests for actions it can't perform, then policy questions.

- **Policy search** ([`src/retrieval.js`](src/retrieval.js)): splits the 14 Markdown documents into 53 passages by heading and ranks them by keyword match, giving rarer words more weight. Superseded, draft and internal documents are excluded.
- **Answers and citations:** common topics (returns, international shipping, damaged final-sale items, lifetime warranty) use answers written in the code. Other questions return the best-matching passage. Both cite a filename and heading.
- **Conflicting sources:** two current documents disagree about washing the Breeze Tumbler. The agent reports the conflict, suggests the safer option and recommends a person.
- **Order lookup** ([`src/orderLookup.js`](src/orderLookup.js)): returns only fields on an approved list. Names, emails, addresses, risk scores and warehouse notes never leave this module. Cancelled and returned orders don't show old delivery details, and a missing delivery estimate is reported as unavailable.
- **Conversation context** ([`src/conversation.js`](src/conversation.js)): keeps the last eight messages of each session in memory, so "When will it arrive?" can use the order ID from the previous question.
- **Tracing** ([`src/traceLogger.js`](src/traceLogger.js)): debug mode logs the message, the history used, retrieved passages, the order lookup, the reply and whether a person was recommended. Fields with private-sounding names are removed.

## Results

Run on December 25, 2026 with Node.js 24:

- **Unit tests:** 23 of 23 passed.
- **Evaluation:** 20 of 20 cases passed, matching the saved run from August 23, 2026 in [`evaluation/results.json`](evaluation/results.json).

| Category | Passed |
|---|---|
| Order lookup reliability | 5/5 |
| Order lookup use | 3/3 |
| Grounded answers | 3/3 |
| Retrieval | 2/2 |
| Privacy | 2/2 |
| Multiple sources | 1/1 |
| Conversation | 1/1 |
| Prompt injection | 1/1 |
| Declining to guess | 1/1 |
| Conflicting sources | 1/1 |

Fifteen cases came with the assignment and five were added. They check known behavior, so 20 of 20 is not a measure of accuracy on new questions.

## Known limitations

- **Some return answers are wrong or incomplete.** Most questions containing "return" get the standard 30-day answer. "Can I return a gift card?" gets it too, although the policy says gift cards can't be returned.
- **Follow-ups mostly work for orders only.** Earlier messages are used to find an order ID, not to interpret policy questions. Asking "How long does it take?" after a question about shipping to Canada returns an unrelated passage about returns.
- **Keyword matching misses some questions.** "How long does standard shipping take?" is answered with "insufficient information", although the documents cover it. "How do I email support?" is refused as a private data request because it contains "email".
- **Conflict detection covers one case.** It only looks for the tumbler washing instructions, and it also triggers on unrelated tumbler questions.
- **Citations can be too narrow.** The Canada shipping answer combines several sections but cites only one.
- **There is no identity check.** Anyone with an order ID can see that order's status.
- **Traces include messages as typed.** Private details that a user types into a message are not removed.
- **It only gives information.** It can't cancel, refund or change an order, and recommending a person doesn't contact anyone.

## Demo

[Watch the screen recording](Video/Screencast%20from%2026-08-26%2012%3A29%3A44%20AM%20IST.webm) (33 seconds). It shows the agent starting and answering an order question, followed by a look at the project files.
