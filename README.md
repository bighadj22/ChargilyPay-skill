# Chargily Pay Integration — Claude Skill

A Claude skill that lets an AI agent add **Chargily Pay V2** (the Algerian payment
gateway — EDAHABIA, CIB, and Chargily App) to any store, SaaS, marketplace, or
web/mobile app. It's written so that even a developer who has never touched
Chargily can ship a working, secure integration in any language or framework
(PHP/Laravel, Node/Express, Python/Django/Flask, Go, etc.).

## What it does

Point an agent at this skill and ask it to "add payments to my store," "accept
EDAHABIA/CIB," "generate a payment link," or "handle Chargily webhooks," and it
will produce correct, secure code instead of guessing the API from memory.

It covers the full Chargily Pay V2 REST API:

- **Checkouts** — dynamic, per-order payment sessions
- **Payment Links** — reusable, shareable payment URLs
- **Products & Prices** — a catalog you can charge against
- **Customers** — stored buyer info
- **Balance** — DZD / USD / EUR wallets
- **Webhooks** — signature verification and the `checkout.paid` / `checkout.failed`
  flow that actually confirms a payment

## Why use it

The skill encodes the things that are easy to get wrong:

- Amounts are **integers in whole DZD** (`2500` = 2500 DZD), never floats.
- The secret key stays **server-side only** — never in front-end or mobile code.
- The redirect to `success_url` is **not** proof of payment — only a verified
  webhook is.
- **Test mode vs live mode** is chosen by the base URL + key together.
- Webhook signatures are verified with a **timing-safe HMAC-SHA256** check against
  the raw request body.

## What's inside

```
chargily-pay-integration/
├── SKILL.md                      # Rules, integration patterns, build checklist
├── references/
│   ├── api-reference.md          # Every endpoint: methods, params, examples
│   └── webhooks.md               # Payload structure + receivers (Python/Node/PHP/Go)
```

## Installation

Download the packaged skill (`chargily-pay-integration.skill`) and add it through
your Claude skills interface, or drop the `chargily-pay-integration/` folder into
wherever your agent loads skills from.

## Quick start

The two integration patterns the skill guides you through:

**Pattern A — Dynamic checkout (most stores & SaaS):** your backend creates a
checkout per order, redirects the customer to the returned `checkout_url`, and
fulfills the order when the `checkout.paid` webhook arrives.

**Pattern B — Reusable payment link:** pre-build Products → Prices → a Payment
Link once, then share the fixed URL anywhere.

Example using the bundled Node client:

```js
const { ChargilyClient } = require('./scripts/chargily_client');
const c = new ChargilyClient({ testMode: true }); // reads CHARGILY_SECRET_KEY

const checkout = await c.createCheckout({
  amount: 2500,
  currency: 'dzd',
  success_url: 'https://my-app.com/success',
  failure_url: 'https://my-app.com/failure',
});

// Redirect the customer to checkout.checkout_url
```

## Base URLs

| Mode | Base URL |
|------|----------|
| Test | `https://pay.chargily.net/test/api/v2` |
| Live | `https://pay.chargily.net/api/v2` |

Get your API keys from the **Developers Corner** in the Chargily Pay Dashboard.
Build and test entirely in test mode before switching to the live base URL + key.

## Webhooks

Chargily confirms payments by POSTing a signed event to your endpoint. Your
endpoint must read the **raw** body, verify the `signature` header (HMAC-SHA256 of
the raw body with your secret key), act on `event.type`, and return `200`. Ready-
to-use receivers for Python, Node, PHP, and Go are in `references/webhooks.md`.

Chargily can't reach `localhost`, so use a tunnel (e.g. ngrok) to test locally.