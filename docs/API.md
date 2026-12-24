# Starlights Finance API Contract

**Status: proposed.** Implement these endpoints on the website, or revise this contract to match the actual API before building/testing the Shortcut.

Base URL: `https://starlights.ir`

## 1. Load form options

`GET /api/transactions/options.php`

Headers:
```http
Accept: application/json
Authorization: Bearer YOUR_API_TOKEN
```

Example response:
```json
{
  "success": true,
  "today_jalali": "1405/10/03",
  "persons": [{ "id": 1, "name": "صادق" }],
  "accounts": [{ "id": 1, "name": "بانک ملت" }],
  "categories": [{ "id": 5, "name": "خوراک" }]
}
```

The endpoint must return only options available to the authenticated user. IDs must be stable. `today_jalali` must use `YYYY/MM/DD`. Return UTF-8 JSON with `Content-Type: application/json; charset=utf-8`.

## 2. Create transaction

`POST /api/transactions/create.php`

Headers:
```http
Accept: application/json
Content-Type: application/json
Authorization: Bearer YOUR_API_TOKEN
```

Request:
```json
{
  "title": "خرید سوپرمارکت",
  "amount": 500000,
  "date": "1405/10/03",
  "person_id": 1,
  "account_id": 1,
  "category_id": 5,
  "source": "ios_shortcut",
  "request_id": "unique-id-for-this-submission"
}
```

| Field | Type | Rule |
|---|---|---|
| title | string | Required, trimmed, non-empty |
| amount | integer | Positive, in toman |
| date | string | Jalali `YYYY/MM/DD` |
| person_id | integer/string | Valid available person |
| account_id | integer/string | Valid available account |
| category_id | integer/string | Valid available category |
| source | string | `ios_shortcut` |
| request_id | string | Unique idempotency key |

Success:
```json
{
  "success": true,
  "message": "تراکنش با موفقیت ثبت شد",
  "transaction_id": 125
}
```

Error:
```json
{
  "success": false,
  "message": "اطلاعات ارسالی معتبر نیست"
}
```

## Security and reliability

1. Require HTTPS and authenticate both endpoints.
2. Never expose the bearer token in a response or repository.
3. Validate title length, positive integer amount, Jalali date, and every referenced ID server-side.
4. Use prepared SQL statements.
5. Enforce uniqueness of `request_id` per user. Retrying the same request must not create a duplicate.
6. Do not trust `source` for authorization.
7. Return valid UTF-8 JSON on every path; do not leak PHP warnings/notices into the response.
8. Consider rate limiting and safe logging.

## Expected Shortcut flow

Fetch options → ask title and amount → prefill editable date from `today_jalali` → choose person/account/category from returned arrays → POST selected IDs → display API result.
