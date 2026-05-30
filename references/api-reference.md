# Chargily Pay V2 — API Reference

All requests require:
- Header `Authorization: Bearer <secret_key>`
- Header `Content-Type: application/json` (for POST bodies)
- HTTPS only. Plain HTTP or missing key → request fails.

Base URLs:
- Test: `https://pay.chargily.net/test/api/v2`
- Live: `https://pay.chargily.net/api/v2`

Amounts are **integers** in whole DZD (e.g. `2500` = 2500 DZD). Supported
`currency` for charging is `"dzd"`. Timestamps are Unix seconds.

## Table of contents
1. Conventions (lists, pagination, errors)
2. Checkouts
3. Payment Links
4. Products
5. Prices
6. Customers
7. Balance

---

## 1. Conventions

**List endpoints** return:
```json
{ "livemode": false, "current_page": 1, "data": [ ...objects... ],
  "...": "standard pagination fields (next/prev/last page links, totals)" }
```
Query param `per_page` (integer, min 1, max 50) controls page size. Use the
page navigation fields returned to walk through pages.

**Errors**: non-2xx status codes indicate failure (e.g. 401 bad/missing key,
4xx validation). Always check the HTTP status before trusting the body.

---

## 2. Checkouts

A checkout is a single payment session with a hosted `checkout_url`.

### Create a checkout — `POST /checkouts`
Body (send EITHER `amount`+`currency` OR `items`):

| Field | Type | Notes |
|-------|------|-------|
| `items` | array | Required if `amount`/`currency` absent. Each: `{ "price": <price_id>, "quantity": <int> }` |
| `amount` | integer | Required if `items` absent. Total in DZD. |
| `currency` | string | Required when `amount` given. `"dzd"`. |
| `payment_method` | string | `"edahabia"` (default), `"cib"`, or `"chargily_app"`. With `chargily_app`, response includes `qr_code_url`. |
| `success_url` | string | **Required.** Redirect after success. |
| `failure_url` | string | Redirect after failure/cancel. |
| `customer_id` | string | Existing customer ID. |
| `webhook_endpoint` | string | Per-checkout webhook URL (overrides dashboard). |
| `description` | string | Free note. |
| `locale` | string | `"ar"`, `"en"`, `"fr"`. |
| `shipping_address` | string | |
| `collect_shipping_address` | boolean | Ask customer for shipping address. |
| `percentage_discount` | integer | Mutually exclusive with `amount_discount`. |
| `amount_discount` | integer | Mutually exclusive with `percentage_discount`. |
| `chargily_pay_fees_allocation` | string | `"merchant"`, `"customer"`, or `"split"`. |
| `metadata` | object | Key-value pairs. |

Example request:
```json
{
  "amount": 2500,
  "currency": "dzd",
  "success_url": "https://my-app.com/payments/success",
  "failure_url": "https://my-app.com/payments/failure",
  "payment_method": "edahabia",
  "locale": "en"
}
```

Example response (status `pending`, redirect customer to `checkout_url`):
```json
{
  "id": "01hj5n7cqpaf0mt2d0xx85tgz8",
  "entity": "checkout",
  "livemode": false,
  "amount": 2500,
  "currency": "dzd",
  "fees": 0,
  "fees_on_merchant": 0,
  "fees_on_customer": 0,
  "chargily_pay_fees_allocation": "customer",
  "status": "pending",
  "locale": "en",
  "success_url": "https://my-app.com/payments/success",
  "failure_url": "https://my-app.com/payments/failure",
  "webhook_endpoint": null,
  "payment_method": null,
  "invoice_id": null,
  "customer_id": "01hj150206g0jxnh5r2yvvdrna",
  "payment_link_id": null,
  "created_at": 1703144567,
  "updated_at": 1703144567,
  "checkout_url": "https://pay.chargily.dz/test/checkouts/01hj5n7cqpaf0mt2d0xx85tgz8/pay"
}
```

Checkout `status`: `pending`, `processing`, `paid`, `failed`, `canceled`.

### Retrieve a checkout — `GET /checkouts/{id}`
Returns the checkout object. Use to reconcile real status server-side.

### List all checkouts — `GET /checkouts`
Paginated list (see Conventions). Supports `per_page`.

### Get a checkout's items — `GET /checkouts/{id}/items`
Returns the line items associated with the checkout.

### Expire a checkout — `POST /checkouts/{id}/expire`
Manually expires a pending checkout so it can no longer be paid.

---

## 3. Payment Links

A reusable hosted link built from line items (Prices). Share it anywhere.

### Create a payment link — `POST /payment-links`

| Field | Type | Notes |
|-------|------|-------|
| `name` | string | **Required.** Internal label (not shown to customers). |
| `items` | array | **Required.** Each: `{ "price": <price_id>, "quantity": <int>, "adjustable_quantity": <bool default false> }` |
| `after_completion_message` | string | Shown to customer after paying. |
| `locale` | string | `"ar"`, `"en"`, `"fr"`. |
| `collect_shipping_address` | boolean | |
| `pass_fees_to_customer` | boolean | |
| `metadata` | object | |

Response object:
```json
{
  "id": "01hhhtvg4w7gk4mcaxmgzb2ynw",
  "entity": "payment_link",
  "livemode": false,
  "name": "Payment Link for Facebook page.",
  "active": 1,
  "after_completion_message": "The product will arrive in 03 days.",
  "locale": "ar",
  "metadata": [],
  "collect_shipping_address": 0,
  "created_at": 1702479380,
  "updated_at": 1702479380,
  "url": "https://pay.chargily.dz/test/payment-links/01hhhtvg4w7gk4mcaxmgzb2ynw"
}
```
Share the `url`. Each visitor who pays generates a checkout under the hood,
confirmed by the same `checkout.paid` webhook.

### Retrieve — `GET /payment-links/{id}`
### Update — `POST /payment-links/{id}` (only supplied fields change)
### List — `GET /payment-links` (paginated, `per_page`)
### Get items — `GET /payment-links/{id}/items`

---

## 4. Products

A sellable item. Pair with one or more Prices.

### Create — `POST /products`

| Field | Type | Notes |
|-------|------|-------|
| `name` | string | **Required.** |
| `description` | string | |
| `images` | string[] | Up to 8 image URLs. |
| `metadata` | object | |

Response:
```json
{
  "id": "01hhyjnrdbc1xhgmd34hs1v3en",
  "entity": "product",
  "livemode": false,
  "name": "Super Product",
  "description": null,
  "images": [],
  "metadata": [],
  "created_at": 1702907011,
  "updated_at": 1702911993
}
```

### Retrieve — `GET /products/{id}`
### Update — `POST /products/{id}` (only supplied fields change)
### List — `GET /products` (paginated, `per_page`)
### Get a product's prices — `GET /products/{id}/prices`
### Delete — `DELETE /products/{id}` (only if no Prices are linked to it)

---

## 5. Prices

A fixed amount/currency attached to a Product. Reference its `id` in
checkout/payment-link `items`.

### Create — `POST /prices`

| Field | Type | Notes |
|-------|------|-------|
| `amount` | integer | **Required.** DZD. |
| `currency` | string | **Required.** `"dzd"`. |
| `product_id` | string | **Required.** Owning product. |
| `metadata` | object | |

Response:
```json
{
  "id": "01hhy57e5j3xzce7ama8gtk7m0",
  "entity": "price",
  "livemode": false,
  "amount": 200,
  "currency": "dzd",
  "metadata": null,
  "created_at": 1702892910,
  "updated_at": 1702892910,
  "product_id": "01hhy57dnhxf6pq4zcmw7tjnp6"
}
```

### Retrieve — `GET /prices/{id}`
### Update — `POST /prices/{id}` (only supplied fields, e.g. metadata)
### List — `GET /prices` (paginated, `per_page`)

---

## 6. Customers

Stores buyer info; optionally attach to checkouts via `customer_id`.

### Create — `POST /customers`

| Field | Type | Notes |
|-------|------|-------|
| `name` | string | |
| `email` | string | |
| `phone` | string | |
| `address` | object | `{ "country": "dz", "state": "...", "address": "..." }` (country is ISO 3166-1 alpha-2) |
| `metadata` | object | |

Response:
```json
{
  "id": "01hj0p5s3ygy2mx1czg2wzcc4x",
  "entity": "customer",
  "livemode": false,
  "name": "Hocine Saad",
  "email": null,
  "phone": null,
  "address": { "country": "Algeria", "state": "Tizi-Ouzou", "address": "123 Main Street" },
  "metadata": null,
  "created_at": 1702977791,
  "updated_at": 1702977791
}
```

### Retrieve — `GET /customers/{id}`
### Update — `POST /customers/{id}` (only supplied fields change)
### List — `GET /customers` (paginated, `per_page`)
### Delete — `DELETE /customers/{id}`

---

## 7. Balance

### Retrieve balance — `GET /balance`
Returns your balance across DZD, USD, EUR wallets:
```json
{
  "entity": "balance",
  "livemode": false,
  "wallets": [
    { "currency": "dzd", "balance": 50000, "ready_for_payout": "40000", "on_hold": 10000 },
    { "currency": "usd", "balance": 2000,  "ready_for_payout": "1800",  "on_hold": 200 },
    { "currency": "eur", "balance": 500,   "ready_for_payout": "250",   "on_hold": 250 }
  ]
}
```
- `balance`: total in the wallet.
- `ready_for_payout`: amount available to withdraw.
- `on_hold`: amount currently held.