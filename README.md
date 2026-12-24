# Starlights Transaction Shortcut

An iPhone Apple Shortcuts workflow for quickly adding a transaction to the Starlights finance API.

## Form fields

- Title
- Amount in toman (integer)
- Persian/Jalali date (today by default, editable)
- Person (loaded from API)
- Account (loaded from API)
- Category (loaded from API)

The shortcut sends option IDs, not display names. Transaction data is not stored locally.

## Status

This repository contains the proposed API contract and a Persian guide for building the native Apple Shortcut. It does **not** contain an installable `.shortcut` file or an iCloud share link. The endpoints below must be implemented on the website before end-to-end testing.

## API

- `GET https://starlights.ir/api/transactions/options.php`
- `POST https://starlights.ir/api/transactions/create.php`

See [API contract](docs/API.md) and [Persian iPhone setup guide](docs/SHORTCUT-SETUP.fa.md).

## Security

- Keep the API token private; never commit it here.
- Use HTTPS only.
- Validate all fields and IDs on the server.
- Enforce idempotency using `request_id` to prevent duplicate submissions.
