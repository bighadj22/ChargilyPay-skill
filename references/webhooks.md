# Chargily Pay V2 — Webhooks

Webhooks are how your app learns a payment actually happened. **This is the only
trustworthy confirmation** — the browser redirect to `success_url` is not.

## How it works
1. An event occurs (e.g. a checkout is paid).
2. Chargily sends an HTTPS `POST` to your endpoint with a JSON body and a
   `signature` header.
3. The `signature` is an HMAC-SHA256 of the **raw request body**, keyed with your
   **API secret key**, hex-encoded.
4. Your endpoint verifies the signature, acts on the event, and returns `200`.

## Registering your endpoint
- Add the URL in the Dashboard → Developers Corner, **or**
- Pass `webhook_endpoint` when creating a checkout (per-checkout override).
- Chargily can't reach `localhost`; for local testing expose your server with a
  tunnel such as ngrok and register the public URL.

## Payload structure
```json
{
  "id": "01hjjjzf7wbc454te45mwx35fe",
  "entity": "event",
  "livemode": "false",
  "type": "checkout.paid",
  "data": { "...": "the object that triggered the event (e.g. a checkout)" },
  "created_at": 1703578418,
  "updated_at": 1703578418
}
```
- `type` — the event name. Switch on this.
- `data` — the full related object (e.g. the checkout, including `id`, `amount`,
  `status`, `customer_id`, `metadata`, etc.).

## Common event types
- `checkout.paid` — payment succeeded → fulfill the order.
- `checkout.failed` — payment failed/canceled → mark accordingly.

Handle unknown types gracefully (log and return 200) so new event types don't
break your endpoint.

## What your endpoint MUST do
1. Read the **raw** body (bytes/string), not a re-serialized parsed object.
2. Read the `signature` header. If missing → return `400`.
3. Compute `HMAC_SHA256(secret_key, raw_body)` hex, and compare to `signature`
   using a **timing-safe** comparison. If it doesn't match → return `403`.
4. Parse the JSON, switch on `type`, do the work (idempotently — the same event
   may arrive more than once; key off `data.id` / your order ID).
5. Return `200` quickly. Do slow work asynchronously if needed.

---

## Receiver examples

### Python (Django)
```python
import hashlib, hmac, json
from django.http import HttpResponse, JsonResponse
from django.views.decorators.csrf import csrf_exempt
from django.views.decorators.http import require_POST

API_SECRET_KEY = 'test_sk_xxxxxxxxxxxxxxxxxxxxxxxxxxxx'  # from env in real code

@csrf_exempt
@require_POST
def webhook(request):
    signature = request.headers.get('signature')
    payload = request.body  # raw bytes
    if not signature:
        return HttpResponse(status=400)

    computed = hmac.new(API_SECRET_KEY.encode(), payload, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(signature, computed):
        return HttpResponse(status=403)

    event = json.loads(payload)
    if event['type'] == 'checkout.paid':
        checkout = event['data']          # mark order paid (idempotent)
    elif event['type'] == 'checkout.failed':
        checkout = event['data']          # mark order failed
    return JsonResponse({}, status=200)
```

### Node.js (Express)
Capture the raw body so the HMAC matches exactly:
```js
const express = require('express');
const crypto = require('crypto');
const app = express();

const API_SECRET_KEY = process.env.CHARGILY_SECRET_KEY;

// IMPORTANT: keep the raw body for signature verification
app.use('/webhook', express.raw({ type: '*/*' }));

app.post('/webhook', (req, res) => {
  const signature = req.get('signature');
  const payload = req.body; // Buffer (raw)
  if (!signature) return res.sendStatus(400);

  const computed = crypto
    .createHmac('sha256', API_SECRET_KEY)
    .update(payload)
    .digest('hex');

  const a = Buffer.from(signature);
  const b = Buffer.from(computed);
  if (a.length !== b.length || !crypto.timingSafeEqual(a, b)) {
    return res.sendStatus(403);
  }

  const event = JSON.parse(payload.toString('utf8'));
  switch (event.type) {
    case 'checkout.paid':   /* fulfill order (idempotent) */ break;
    case 'checkout.failed': /* mark failed */ break;
  }
  res.sendStatus(200);
});
```

### PHP
```php
<?php
$apiSecretKey = getenv('CHARGILY_SECRET_KEY');
$signature = $_SERVER['HTTP_SIGNATURE'] ?? '';
$payload = file_get_contents('php://input'); // raw body

if (!$signature) { http_response_code(400); exit(); }

$computed = hash_hmac('sha256', $payload, $apiSecretKey);
if (!hash_equals($signature, $computed)) { http_response_code(403); exit(); }

$event = json_decode($payload, true);
switch ($event['type']) {
    case 'checkout.paid':   /* fulfill order */ break;
    case 'checkout.failed': /* mark failed */   break;
}
http_response_code(200);
echo json_encode([]);
```

### Go
```go
func webhook(w http.ResponseWriter, r *http.Request) {
    secret := os.Getenv("CHARGILY_SECRET_KEY")
    signature := r.Header.Get("signature")
    payload, _ := io.ReadAll(r.Body) // raw body
    if signature == "" { w.WriteHeader(http.StatusBadRequest); return }

    mac := hmac.New(sha256.New, []byte(secret))
    mac.Write(payload)
    computed := hex.EncodeToString(mac.Sum(nil))
    if !hmac.Equal([]byte(signature), []byte(computed)) {
        w.WriteHeader(http.StatusForbidden); return
    }

    var event map[string]interface{}
    json.Unmarshal(payload, &event)
    switch event["type"] {
    case "checkout.paid":   // fulfill
    case "checkout.failed": // mark failed
    }
    w.WriteHeader(http.StatusOK)
}
```

## Idempotency reminder
Webhooks can be retried/duplicated. Make handlers idempotent: look up the order
by `data.id` (or your stored checkout ID) and skip if already in the target state.