---
name: query-api-mcp-routing
description: >-
  First-visit map for query-api MCP live-data tools and how they differ from
  knowledge-api docs search. Use when fetching live platform data via query-api MCP,
  including viewing objects as a given account would see them as a governance admin.
---

# Query API MCP routing for agents

## When to use

- You need **live platform data** (objects, users, posts, feeds, shop listings, currency rates, **OBL** offers/ledger).
- You are connected to **query-api** MCP (`POST /query/mcp`).
- You already know what to fetch and need the right tool name or HTTP parity.

## When not to use

- You need **how/why** a feature works — use **knowledge-api** (`search_knowledge`, `resolve_doc`, `docs/apps/query-api/spec/`).
- OBL **write** workflows (publish, sign, invoice, pay, dispute) — knowledge skills `obl-offers-contracts`, `obl-ledger`, `obl-disputes` + broadcast.
- You need to **write** drafts or authenticated mutations — not exposed via MCP.
- You confuse `search` (live) with `search_knowledge` (indexed docs) — they are different servers.

## First visit steps

1. Read MCP **server instructions** on `initialize` or resource `odl-query://routing`.
2. Read `odl-query://catalog/tools` — JSON tool list with HTTP equivalents.
3. Pick a tool from the decision table below.
4. Pass `locale`, `viewer`, `governance_object_id`, `governance_admin` when personalization or governance masking matters (see [Governance context](#governance-context)).

## Decision table

| User intent | Tool |
|-------------|------|
| Header / quick lookup | `search`, `search_counts` |
| Discover browse by type/tags | `discover_objects`, `discover_tag_categories` |
| Object detail projection | `resolve_object` |
| See an object as a given account would as admin (e.g. the customer of a contract) | `resolve_object` (or any object / feed tool) with `governance_admin` |
| Nested menu / catalog items (batch) | `resolve_nested_objects` |
| Related / similar / add-on rails | `get_object_related`, `get_object_similar`, `get_object_add_on` |
| Object gallery Related album | `get_object_related_album_preview`, `get_object_related_album` |
| Object update history | `get_object_updates` |
| User profile shell | `get_user_profile` |
| User feeds | `get_user_blog`, `get_user_threads`, `get_user_comments`, `get_user_mentions` |
| User shop | `get_user_categories`, `get_user_shop_objects`, `get_user_shop_sections` |
| Post + comment tree | `get_post`, `get_post_discussion` |
| Rates / rewards display | `get_currency_*`, `get_engine_*` |
| OBL offer search / detail | `search_obl_offers`, `get_obl_offer` |
| OBL contract by id | `get_obl_contract` |
| OBL pair ledger / balance | `get_obl_ledger`, `get_obl_balance` |
| OBL relationships list | `get_obl_relationships` |
| OBL arbitration inbox | `get_obl_arbitration` |
| USD → WAIV conversion hint | `convert_usd_to_waiv` |
| Messaging inbox / channels | `get_channels`, `get_channel_by_id`, `get_channel_messages` |
| Object channel feed | `get_object_channel`, `get_object_channel_messages` (authors-only activity: `authors_only`) |
| Followed objects message feed | `get_followed_objects_messages` (authors-only activity: `authors_only`) |
| Memo key for encrypt | `get_memo_public_key` |
| Hive L1 wallet summary | `get_user_hive_wallet` |
| HP / RC delegation lists | `get_user_hive_hp_delegations`, `get_user_hive_rc_delegations` |
| HIVE → BTC / LTC / ETH withdraw quote | `get_user_hive_withdraw_range`, `post_user_hive_withdraw_estimate` (create is web-only: the user signs the transfer) |
| Receive HIVE paid in BTC / ETH / USDT / … (Changelly, any Hive account) | `get_hive_deposit_currencies`, `get_user_hive_deposit_range`, `post_user_hive_deposit_estimate`, `post_user_hive_deposit_create`, `get_user_hive_deposit_status`, `get_user_hive_deposit_history` — [changelly-hive-deposit-for-agents](../changelly-hive-deposit-for-agents/SKILL.md) |
| WAIV / Engine balances | `get_user_waiv_wallet`, `get_user_engine_wallet` |
| Engine token delegations | `get_user_engine_token_delegations` (symbol e.g. `WAIV`) |
| Engine swaps / withdraw quotes | `get_user_engine_swap_list`, `post_user_engine_swap_quote`, `post_user_engine_withdraw_quote` |
| Engine deposit address / list | `get_user_engine_deposit_list`, `get_user_engine_deposit_address` — then [hive-engine-deposit-for-agents](../hive-engine-deposit-for-agents/SKILL.md) + **agent-wallet** `osl_build_hive_engine_deposit` |
| Who delegated authority to me / who can I post as | `get_user_authority_grantors` (404 = account absent from indexer, not “no grantors”) |
| Who did this account delegate authority to | `get_user_authority_grantees` |
| Build / broadcast delegations | Not in query-api MCP — [wallet-delegation-swap-for-agents](../wallet-delegation-swap-for-agents/SKILL.md) + **agent-wallet** (`hive_build_*`, `engine_build_*`, `wallet_broadcast`) |
| Grant/revoke posting authority / act as grantor | Not in query-api MCP — [hive-account-authority-for-agents](../hive-account-authority-for-agents/SKILL.md) + **agent-wallet** (`hive_build_posting_authority_grant`, `hive_build_post`, `wallet_broadcast`) |
| Send / encrypt / inbound notify | Not in query-api MCP — use [osl-messaging](../osl-messaging/SKILL.md) skill + **agent-wallet** (`osl_build_*`, `wallet_broadcast`, `notifications_pull`) |

## Governance context

Object and feed tools resolve data under the platform governance. Two optional arguments change it for one call; plain HTTP uses the headers.

| Argument | HTTP header | Effect |
|----------|-------------|--------|
| `governance_object_id` | `X-Governance-Object-Id` | Merges another governance object (its lists and its moderators' mutes) |
| `governance_admin` | `X-Governance-Admin` | Adds one Hive account to governance `admins`: its validity and rank votes decide, so you see the object as that account would as an admin |

- `governance_admin` takes one account; `@` and letter case are normalized. An invalid name is an argument error (HTTP 400), not a silent default view.
- It does not change mutes or hidden posts, and grants nothing beyond reading public data.
- Use it to check an object on behalf of a specific account; omit it for the public view.

## Contrast with knowledge-api

| | query-api MCP | knowledge-api MCP |
|--|---------------|-------------------|
| Data | Live DB / Hive | Indexed markdown specs |
| Search tool | `search` | `search_knowledge` |
| Object shape docs | `resolve_object` returns data | `get_object_type` / specs |
| Onboarding | `odl-query://routing` | `odl-knowledge://routing` |

## MCP resources

| URI | Content |
|-----|---------|
| `odl-query://routing` | This routing map |
| `odl-query://catalog/tools` | Tool catalog JSON |

Canonical detail: query-api MCP spec (`docs/apps/query-api/spec/mcp.md`).

## Verification

- `tools/list` on `POST /query/mcp` includes `resolve_object`, `search`, `get_post_discussion`, `search_obl_offers`, `get_obl_balance`.
- Resource `odl-query://catalog/tools` lists all registered tools (includes OBL tools above).
- OBL write playbooks: [obl-offers-contracts](../obl-offers-contracts/SKILL.md), [obl-ledger](../obl-ledger/SKILL.md), [obl-disputes](../obl-disputes/SKILL.md).
