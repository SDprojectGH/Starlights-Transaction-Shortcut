# Starlights Transaction Shortcut

An iPhone Apple Shortcuts workflow for adding transactions to the Starlights finance system through its independent external API.

## Form fields

- Title
- Amount in toman
- Persian/Jalali date
- Person (loaded from API)
- Account (loaded from API)
- Category (loaded from API)

The Shortcut must submit the exact option identifiers returned by the API. These may be strings such as `cat-5`; do not assume every ID is numeric.

## API

Base endpoint:

`https://starlights.ir/external_api.php`

GET endpoints:
- `?endpoint=health`
- `?endpoint=people`
- `?endpoint=categories`
- `?endpoint=accounts`

POST endpoint:
- `?endpoint=transactions`

All requests require `Authorization: Bearer YOUR_TOKEN`. Transaction requests also require `Content-Type: application/json`.

See [API contract](docs/API.md) and [Persian iPhone setup guide](docs/SHORTCUT-SETUP.fa.md).

## Status

The website's external API is reported as deployed. The repository documents the supplied API contract; live requests have not been tested here because no private API token was provided.

This repository does not currently contain an installable Apple `.shortcut` file or an iCloud share link.

## Security

- Never commit the raw API token.
- Store only the SHA-256 token hash in the server-side configuration, as described by the API deployment instructions.
- Keep the raw token only in the private Shortcut.
- Use HTTPS and do not enable permissive CORS for this API.
- Keep `request_id` stable when retrying the same submission.
