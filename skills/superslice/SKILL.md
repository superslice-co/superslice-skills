---
name: superslice
description: Integrate the Superslice slicing API into an app, so it can quote 3D prints with print time, filament grams and a price from the real Bambu Studio, PrusaSlicer, Creality Print, ElegooSlicer or OrcaSlicer engines. Use when the user mentions Superslice, wants instant quotes for 3D print uploads, or wants to slice STL or 3MF files from their backend.
---

# Superslice integration

Superslice slices a 3D model on the real desktop slicer engine and returns the print time, the filament used and, if pricing rules are set, a price. You are writing the server code that calls it.

The docs are the source of truth. Read the page for the task before you write code:

- Index: https://docs.superslice.co/llms.txt
- Every guide as Markdown in one file: https://docs.superslice.co/llms-full.txt (download it once and search it)
- OpenAPI: https://api.superslice.co/openapi.json

## Superslice tools

When the `superslice` MCP tools are available (the Claude Code plugin includes them; elsewhere, see https://github.com/superslice-co/superslice-mcp), use them instead of fetching pages and calling the API by hand:

- `search_docs` and `read_doc`: answer a question from the docs before writing code. `read_doc` on an `/api/...` page includes the endpoint's OpenAPI description.
- `list_slicers` and `list_catalogue`: the exact release ids and catalogue names to write into the config.
- `upload_presets`: when the user gives you presets exported from their desktop slicer, upload them and slice with the returned `preset_id`.
- `get_pricing` and `set_pricing`: read or set the organisation's pricing rules, so slices come back with a price.
- `slice_model`: slice the user's test file with the settings you chose, to show the numbers their integration should get. It counts toward their plan unless it repeats an earlier slice, so slice once, not in a loop.
- `get_slice` and `list_slices`: check what a slice your integration created got.

Pricing rules, slicer versions, partner presets and models are the user's live account settings. Say what you will change before you change them.

## Rules

1. **The key stays on the server.** Read it from `SUPERSLICE_API_KEY`. Never put it in browser code, a mobile app or a committed file. The browser sends the file to the user's server, and the server calls Superslice. Keys start with `sk_live_`; there is no test mode, so every slice counts toward the plan.
2. **Never guess a catalogue name.** `printer`, `process`, `filament` and `plate_type` must match the catalogue exactly, such as `Bambu Lab A1 0.4 nozzle` and `0.20mm Standard @BBL A1`. Look them up (see below) and store them in config. If the user tuned their own settings, they upload them as partner presets and send `{ "preset_id": "pst_..." }` instead.
3. **Use the official SDK** when the project's language has one. It handles uploads, release encoding, retries, waiting and callback signatures.
4. **Send an `Idempotency-Key`** on `POST /v1/slices`, one per quote request: `${orderId}-${lineItemId}`, or a UUID saved with the line before the call. A retry with the same key returns the same slice. The same key with a different file or settings returns `409 idempotency_conflict`, so never reuse one order or cart id for every file in it. The SDKs only retry a create call when it has a key.
5. **Quote from `result.print_time_s`.** It includes heating. Money is in `price.total_minor`, an integer in the currency's minor unit. Get the decimals from the currency (`Intl.NumberFormat(...).resolvedOptions().maximumFractionDigits`), don't divide by 100.

## SDKs

| Language | Install |
|---|---|
| Node.js | `npm install @superslice-co/node` |
| Python | `pip install superslice` |
| Go | `go get github.com/superslice-co/superslice-go` |
| Ruby | `gem install superslice` |
| PHP | `composer require superslice-co/superslice-php` |
| .NET | `dotnet add package Superslice` |
| Rust | `cargo add superslice-sdk` |
| Java | see https://docs.superslice.co/sdks/java |

Each SDK's page is at `https://docs.superslice.co/sdks/{node,python,go,ruby,php,java,dotnet,rust}`, and the same text is the README of `github.com/superslice-co/superslice-{node,python,go,ruby,php,java,dotnet,rust}`. Read it for the exact method names before writing code. With no SDK, call the HTTP API at `https://api.superslice.co/v1` with `Authorization: Bearer $SUPERSLICE_API_KEY`.

## The flow

### 1. Pick settings from the catalogue

The catalogue needs no key. Release ids contain `@` and `+`, so URL-encode them.

```bash
curl https://api.superslice.co/v1/engines
curl "https://api.superslice.co/v1/engines/bambu-studio%4002.09.01.70%2B02.09.00.74/printers"
curl "https://api.superslice.co/v1/engines/{release}/processes?printer=Bambu%20Lab%20A1%200.4%20nozzle"
curl "https://api.superslice.co/v1/engines/{release}/filaments?printer=..."
curl "https://api.superslice.co/v1/engines/{release}/plate-types?printer=..."
```

Take the release from `GET /v1/slicers` (needs the key). It lists the releases the user's organisation allows and the default a slice runs on. `GET /v1/engines` also lists releases the organisation may not allow, and a slice naming one fails with `engine_release_not_allowed`.

Ask the user which slicer, printer and materials they quote for. Then fetch the names and write them into config. Each printer has a `vendor`, the brand it ships under (OrcaSlicer lists about 1,150 printers), so filter by it to find theirs. Don't hard-code the names from this file. `plate_type` is required when the printer has plate types.

If customers pick a material, offer only names from the filaments list and check the submitted value against that list on the server.

### 2. Optional: set prices

`PUT /v1/pricing` with lines per `gram`, `hour`, `order` or `percent`, a `currency` and a `minimum`. From then on every successful slice carries `price`. Usually this is a one-time setup step or done in the console, not per request. See https://docs.superslice.co/pricing.

### 3. Create the slice

`POST /v1/slices` as `multipart/form-data` with two parts: `file` (`.stl` or `.3mf`, up to 95 MB) and `request`, the settings as a JSON string. To reuse an uploaded model or fetch one from a URL, send JSON with `"model": { "id": "mdl_..." }` or `"model": { "source_url": "https://..." }` instead.

```json
{
  "slicer": "bambu-studio",
  "printer": "Bambu Lab A1 0.4 nozzle",
  "process": "0.20mm Standard @BBL A1",
  "filament": "Bambu PLA Basic @BBL A1",
  "plate_type": "Textured PEI Plate",
  "callback_url": "https://shop.example.com/hooks/superslice",
  "metadata": { "order_id": "1042" }
}
```

The answer is `202` with the slice. It is usually `queued`, but a repeat of a file and settings sliced before comes back already `succeeded` (a cache hit, which is free). Handle both.

### 4. Get the result

Pick one:

- **Poll** `GET /v1/slices/{id}` every 2 seconds until `status` is `succeeded` or `failed`. Use this for a customer waiting on a page, and in local development. The SDKs have a `wait` helper.
- **Callback.** Superslice posts `slice.completed` or `slice.failed` to `callback_url`. Use this for orders processed in the background.

For callbacks:

- Verify `Superslice-Signature` against the **raw** body with the SDK's `verify` and `SUPERSLICE_SIGNING_SECRET` (the signing secret from the console, under **Callbacks**). Parse the JSON only after it passes. Configure the framework to give this route the raw bytes, such as `express.raw({ type: "application/json" })`.
- Reply `2xx` within 10 seconds. Do slow work after replying.
- The same event can arrive twice. Skip `event_id`s you have already handled.
- `callback_url` must be public HTTPS. `localhost` is refused, so poll in local development or use a tunnel.

`data` in the callback is the same slice object that `GET /v1/slices/{id}` returns. `metadata` comes back unchanged, so use it to find the order.

### 5. Show the quote

From a succeeded slice: `result.print_time_s`, `result.filament_g` and `price` (`null` without pricing rules). On `failed`, `result` is `null`, and `error.code` and `error.message` say why.

## Errors

Errors arrive in two places. Handle both.

### HTTP errors

A refused request gets a non-2xx status and an `application/problem+json` body with a stable `code`. No slice is created and nothing is billed.

| Code | HTTP | What to do |
|---|---|---|
| `model_too_large` | 413 | Tell the customer the file is over 95 MB and to try a smaller export. |
| `plate_type_required` | 400 | A bug in your config: the printer has plate types. Add `plate_type` from the catalogue. |
| `preset_not_found` | 400 | A bug in your config: a name isn't in this release. Look it up again in the catalogue. |
| `idempotency_conflict` | 409 | The key was used for a different file or settings. Use a new key for each quote request. |
| `engine_release_retired` | 410 | The slicer version retired. Log it so the business picks a newer version in the console, or send a newer `engine_release`. |
| `slice_limit_reached` | 402 | Tell the customer quotes are paused and to contact the business. Log it: the plan's monthly slice limit is reached. |
| `rate_limited` | 429 | Wait `Retry-After` seconds and resend with the same `Idempotency-Key`. |

### `error.code` on a failed slice

An accepted slice that fails has `status: "failed"` and `error.code`, both from `GET /v1/slices/{id}` (with HTTP 200) and in the `slice.failed` callback. Check `status` before reading `result`.

| Code | Tell the customer |
|---|---|
| `model_unreadable` | We couldn't read that file. Export it again as STL or 3MF. |
| `model_out_of_bed` | The model is bigger than the printer. Scale it down or get in touch. |
| `unsupported_feature` | We can only quote single-colour models. |
| `engine_release_retired` | Nothing yet. The slice was queued when its slicer version retired, and it isn't billed. Resend it on a newer version. |
| `internal_error` | Something went wrong on our side. Try again later. |

Other codes: log `code` and show a general message. The full list is at https://docs.superslice.co/errors. The limit is 20 requests a second per key.

## Before you finish

- `grep` the codebase for `sk_live_`: the key must be in no file and no client bundle.
- Run one real slice with a small test file and print the result. Slicing the same file with the same settings again is a free cache hit.
- If callbacks are used, send a test event from the console (**Callbacks**, **Send test event**) and check that the handler verifies the signature and returns `2xx`.
