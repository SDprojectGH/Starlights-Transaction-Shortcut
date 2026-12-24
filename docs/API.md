# Starlights External API Contract

**Status:** Based on the API deployment details supplied for the Starlights website. The live endpoints have not been called from this repository because the private bearer token is not available here.

Base URL:

`https://starlights.ir/external_api.php`

Every request must include:

```http
Authorization: Bearer YOUR_TOKEN
```

For POST requests also include:

```http
Content-Type: application/json
```

## 1. Health check

`GET /external_api.php?endpoint=health`

Use this to test API authentication and database connectivity before loading the form. Do not assume it returns the current Jalali date; the deployment notes only specify it as a connection/database health check.

## 2. Load people

`GET /external_api.php?endpoint=people`

Returns the people list. Each item provides the original `id`, a sequential `index`, and `numeric_id`. Use the exact `id` returned by the API when submitting a transaction.

## 3. Load categories

`GET /external_api.php?endpoint=categories`

Returns categories. Each item provides `id`, `index`, and `numeric_id`. Preserve the exact `id`; it may be a string such as `cat-5`.

The API can infer transaction type (income/expense) from the selected category if `type` is omitted.

## 4. Load accounts

`GET /external_api.php?endpoint=accounts`

Returns accounts. Each item provides `id`, `index`, and `numeric_id`. Preserve the exact `id` returned.

## 5. Create transaction

`POST /external_api.php?endpoint=transactions`

Example request:

```json
{
  "title": "خرید سوپرمارکت",
  "amount": 500000,
  "date": "1405/10/03",
  "person_id": 2,
  "account_id": 1,
  "category_id": 5,
  "source": "ios_shortcut",
  "request_id": "unique-request-id"
}
```

Field notes:
- `title`: transaction title.
- `amount`: amount in toman. The API normalizes Persian/Arabic numerals.
- `date`: Jalali date. The API normalizes Persian/Arabic numerals.
- `person_id`, `account_id`, `category_id`: exact IDs returned by the corresponding GET endpoint. The API also accepts numeric IDs and sequential indexes, but the Shortcut should prefer the exact `id`.
- `source`: use `ios_shortcut`.
- `request_id`: unique identifier for this logical submission.
- `type`: optional; if omitted, the API infers income/expense from the category.
- `description` and `tag_id`: optional.

The deployment notes state that retrying an identical request with the same `request_id` returns a duplicate response instead of inserting a second transaction. Reusing the same `request_id` with different request data returns HTTP 409.

## Shortcut request sequence

1. GET `health` and stop with an error message if the connection/authentication check fails.
2. GET `people`, `accounts`, and `categories`.
3. Build the three selection menus from the returned names, retaining each item's exact `id`.
4. Ask for title, amount, and Jalali date.
5. POST the transaction body to `endpoint=transactions`.
6. Display the API response, distinguishing a new success from `duplicate: true` and HTTP 409.

## Security notes

- The raw token belongs only in the private Shortcut. Never commit it to GitHub.
- The server stores SHA-256 token hashes, not raw tokens.
- The API should remain HTTPS-only and should not enable permissive CORS.
- Keep the same `request_id` when retrying a request after a network interruption; generate a new one for a new transaction.
- The server-side config file must not be publicly accessible.
