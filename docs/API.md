# Starlights External API Contract

**Status:** This contract is checked against the supplied `external_api.php` source. The live endpoints have not been called because no private API token was supplied.

Base URL:

`https://starlights.ir/external_api.php`

Every request requires one of these headers:

```http
Authorization: Bearer YOUR_TOKEN
```

If the host strips Authorization, the API also accepts:

```http
X-API-Token: YOUR_TOKEN
```

POST requests also require `Content-Type: application/json`.

## Response schemas

### Health

`GET ?endpoint=health`

Success response:

```json
{
  "success": true,
  "status": "ok",
  "token_name": "shortcut",
  "mysql": "connected",
  "time": "2026-12-24T12:00:00+00:00"
}
```

`mysql` can be `connected` or `json_fallback`. The endpoint does **not** return today's Jalali date.

### People

`GET ?endpoint=people`

```json
{
  "success": true,
  "count": 1,
  "data": [
    {
      "id": "p-123",
      "name": "Example",
      "index": 1,
      "numeric_id": 123
    }
  ]
}
```

The item may also include source fields such as `phone` and `note`.

### Categories

`GET ?endpoint=categories`

```json
{
  "success": true,
  "count": 1,
  "data": [
    {
      "id": "cat-5",
      "name": "Groceries",
      "type": "expense",
      "color": "#888888",
      "icon": "shopping-cart",
      "index": 1,
      "numeric_id": 5
    }
  ]
}
```

### Accounts

`GET ?endpoint=accounts`

```json
{
  "success": true,
  "count": 1,
  "data": [
    {
      "id": "acc-1",
      "name": "Cash",
      "initialBalance": 0,
      "index": 1,
      "numeric_id": 1
    }
  ]
}
```

For all three list endpoints, the actual response is an object containing `success`, `count`, and `data`. The Shortcut must select from `data`, display each item's `name`, and retain its exact `id` for submission. Do not rely on `index` or `numeric_id` when the exact ID is available.

## Create transaction

`POST ?endpoint=transactions`

Example request:

```json
{
  "title": "خرید سوپرمارکت",
  "amount": 500000,
  "date": "1405/10/03",
  "person_id": "p-123",
  "account_id": "acc-1",
  "category_id": "cat-5",
  "source": "ios_shortcut",
  "request_id": "unique-request-id"
}
```

Required fields:
- `title`: non-empty string, up to 255 characters.
- `amount`: positive numeric amount in toman.
- `date`: Jalali date in `YYYY/MM/DD` format.
- `person_id`, `account_id`, `category_id`: exact IDs from the corresponding list endpoint.
- `request_id`: unique string, 1–128 characters; allowed characters are English letters, digits, dot, underscore, colon and hyphen.

Optional fields:
- `source`: defaults to `external_api`; Shortcut should send `ios_shortcut`.
- `type`: `income` or `expense`. If omitted, inferred from the selected category's `type`.
- `description` (or `note`), `tag_id`.

New transaction response (HTTP 201):

```json
{
  "success": true,
  "duplicate": false,
  "message": "تراکنش با موفقیت ثبت شد.",
  "request_id": "unique-request-id",
  "source": "ios_shortcut",
  "transaction_id": "tx-...",
  "transaction": {
    "id": "tx-...",
    "title": "خرید سوپرمارکت",
    "amount": 500000,
    "type": "expense",
    "categoryId": "cat-5",
    "personId": "p-123",
    "accountId": "acc-1",
    "tagId": "",
    "date": "1405/10/03",
    "timestamp": 1798113600000,
    "description": "",
    "receiptUrl": ""
  }
}
```

A retry using the same `request_id` and identical transaction data returns HTTP 200 with `success: true` and `duplicate: true`. Reusing that ID with different transaction data returns HTTP 409. Preserve the same request ID only when retrying the same logical submission; generate a new one for every new transaction.

## Shortcut flow

1. Call `health` and stop if `success` is not true.
2. GET `people`, `accounts`, and `categories`; read each list from the response's `data` array.
3. Build selection menus from each item's `name`, while retaining the selected item's exact `id`.
4. Ask for title, amount, and Jalali date.
5. POST the JSON body to `transactions`.
6. Show success only when the response's `success` is true; distinguish `duplicate: true` from a new insert.

## Date limitation

The supplied source has no `today_jalali` endpoint or Jalali date field in `health`. The Shortcut must either convert the current date to Jalali on-device or the API must be extended to return today's Jalali date. Do not treat the server's ISO `time` field as a Jalali date.

## Security

- Keep the raw token only in the private Shortcut. Never commit it to GitHub.
- The server stores SHA-256 token hashes, not raw tokens.
- Keep the endpoint HTTPS-only and do not enable permissive CORS.
- Ensure `external_api_config.php` is outside the public web root where possible, or deny web access to it.
