---
name: ipfs-file-upload
description: >-
  Upload oversized ODL envelopes to IPFS and broadcast batch_import. Use when an ODL
  envelope exceeds Hive custom_json limits and must be published via batch_import.
---

# IPFS file upload for ODL batch import

Use when an ODL envelope (create or update) exceeds Hive `custom_json` limits and must be published via **`batch_import`**.

## Endpoints

| Route | Content | Processing | Max size |
|-------|---------|------------|----------|
| `POST /ipfs-gateway/upload/image` | Multipart image | WebP via Sharp | **50 MiB** (gateway) |
| `POST /ipfs-gateway/upload/file` | Raw `application/octet-stream` | Streamed as-is | **16 MiB** (gateway) |

Agent-wallet **`ipfs_upload_image`** → `/upload/image`. **`ipfs_upload_file`** → `/upload/file` (ODL JSON envelopes).

## Agent-wallet limits

| Tool | Max bytes | Typical payload |
|------|-----------|-----------------|
| `ipfs_upload_image` | 50 MiB | Avatars, gallery photos |
| `ipfs_upload_file` | **10 MiB** | ODL batch file `{ "author": "...", "events": [...] }` for `batch_import` |

Gateway accepts up to 16 MiB on `/upload/file`; agent-wallet enforces 10 MiB client-side. Indexer `batch_import` cap is also 16 MiB.

## Shared Kubo node (ops)

**`ipfs-gateway` and `chain-indexer` must use the same Kubo HTTP API** (`IPFS_API_URL`). The gateway pins uploaded envelopes to its connected node; the indexer replays `batch_import` via `IpfsClient.cat(ref)` on **its** node. If those URLs point at different Kubos, a fresh CID may not resolve within the indexer retry window (~7s default) and the batch is dropped silently.

Docker Compose defaults both services to `http://ipfs:5001`. Split stacks or misconfigured env vars are a common production failure mode — verify before enabling IPFS overflow in production.

## Workflow (`requiresIpfsBatch`)

1. `odl_build_object_create` or `odl_build_update_create` → `requiresIpfsBatch: true`, `envelopeJson`
2. `ipfs_upload_file({ content: envelopeJson, account })` → `{ cid }`
3. `odl_build_batch_import({ account, cid })` → `{ ops }`
4. `wallet_broadcast` / `has_broadcast` signed by that same `account`

Web uses the same pattern via `uploadOdlToIpfs` + `buildOdlBatchImportOp` — see object-create-broadcast (`docs/apps/web/spec/object-create-broadcast.md`).

## Batch file author

`envelopeJson` from the builders is a batch file: `{ "author": "<creator>", "events": [...] }`, `author` first. Upload it **unchanged**.

- chain-indexer imports the file only when `author` is the account that signs the `batch_import`. Another account's CID, a missing `author`, or `author` after `events` → the whole file is dropped (nothing written, no `batch_import_completed`).
- So `creator` in the builder, `account` in `ipfs_upload_file` and `odl_build_batch_import`, and the broadcasting account must be the same account.
- A hand-built file (not from `odl_build_*`) must start with `"author": "<signing account>"`; in code use `buildOdlBatchFileJson` / `buildOdlBatchFileFromOp` from `@opden-data-layer/hive-broadcast`.

Rule, manual check and limits: authorship of IPFS batch files (`docs/spec/ipfs-batch-authorship.md`).

## Prerequisites

- agent-wallet bearer token, `WAIVIO_API_ORIGIN` pointing at the stack with ipfs-gateway.
- Upload credentials for the account, either:
  - `apiKey` (`opin_sk_…`, created at `/api-keys` on the site) in its `accounts.json` entry — no Waivio session needed; or
  - an active Waivio JWT (`waivio_auth_start` → `waivio_auth_status`).
  `wallet_accounts` shows which one is used (`ipfsAuth`: `api_key` / `jwt` / `none`).

## Upload limits

Uploads are limited per account; images and files share one counter, and all keys and the JWT of an account count together. **Do not assume numbers** — they change:

- `ipfs_upload_limits({ account })` → `{ mode, limits: { per_minute, per_day }, usage: { minute, day }, reset: { minute_sec, day_sec } }` (not counted). Call it before bulk work.
- Every upload result carries `rateLimit: { limit, remaining, resetSec }` when uploads are counted; pace by it.
- Over the limit the tool fails with `RATE_LIMIT_EXCEEDED` (minute) or `QUOTA_EXCEEDED` (UTC day) and the seconds to wait. Wait that long; do not loop retries. On `QUOTA_EXCEEDED` stop and continue the next day.
- `API key … was rejected` → the key was revoked: create a new one at `/api-keys` and update `accounts.json`.

HTTP clients without agent-wallet: `GET /ipfs-gateway/upload/rate-limit/me` with the same credentials, and the `RateLimit-*` / `Retry-After` headers. Spec: upload rate limit (`docs/apps/ipfs-gateway/spec/upload-rate-limit.md`).

## Related

- [hive-has-agent-wallet.md](../hive-has-agent-wallet/SKILL.md) — MCP tools and overflow recipe
- [hive-blockchain-broadcast.md](../hive-blockchain-broadcast/SKILL.md) — `buildOdlBatchImportOp`
- [ipfs-image-upload.md](../ipfs-image-upload/SKILL.md) — image uploads and avatar policy
- ipfs-gateway overview (`docs/apps/ipfs-gateway/spec/overview.md`) — gateway HTTP API
