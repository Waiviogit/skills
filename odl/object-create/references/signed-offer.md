# Create signed_offer object

Agent playbook for ODL signed_offer — the single-author page of an OBL offer: descriptions for people and agents, tags, price and ratings around one or more signed Commitments.

Single-author page of an OBL offer: descriptions, tags, price and ratings around signed Commitments.

## When to use / not

- **Use** when you publish (or already published) an OBL offer (`kind = offer`) and want it to be a page people can link, favorite, follow and rate.
- **Use** one page for several tiers of the same service: link each OBL offer with its own `oblOffer` row.
- **Not** for a shared, community-edited service card — use `service_offer`.
- **Not** for a buyer-side request — use `signed_request`.
- **Not** to change what is signed: terms live in the OBL offer; change them with `offer_update` ([OBL offers and contracts](../../obl-offers-contracts/SKILL.md)).

## Terms

| Term | What it is |
|------|------------|
| Page (this object) | `signed_offer` — editable without a new contract version |
| Offer / Commitment | OBL `obl_offers` row, versioned v1, v2… — the signed part |
| Contract | `obl_contracts` — a counterparty's signature on one offer version |

## Product baseline fields

`name`, `description`, `image` (product policy). Add `agentDescription`, `price` and at least one `oblOffer`.

**Single author:** only the object creator may create updates or vote on them. The creator of the page must be the author of every linked OBL offer.

## Field semantics

| Update | Semantics |
|--------|-----------|
| `name` | What the buyer gets, e.g. `X Post Read — full read of one X post` |
| `description` | For people: 1–3 sentences on what the service does and what they receive. No terms, no API detail |
| `agentDescription` | For AI agents: why buying beats doing it yourself, the real work it replaces (providers, models, scheduling, storage), how to order and where results appear. Numbers must match the linked offers' terms |
| `price` | Reference price for display, ≤ 64 chars, e.g. `$10 per 1000 checks · 30 days`. Not binding — the Commitment's `terms` are |
| `oblOffer` | One OBL `offer_id` per row. Offer must exist, have `kind = offer` and the same author. One offer can be on one page only |
| `provider` | Single `object_ref` to the `business` that provides the service. The business page lists it |
| `tagCategory` / `tagCategoryItem` | `Category` tags chosen by the author (no community voting) |
| `category` | Broad domain for the Discover category tree |
| `aggregateRating` | Rating criteria (`Quality`, `Value`). Only accounts that signed a contract on a linked offer can rate |
| `image` | Logo or service icon |

## Categories and tags (soft)

- `Category` tag key; `Quality`, `Value` ratings.

## Locales

Translate `name`, `description`, `agentDescription`, `price`, tag values. Keep `oblOffer` and `provider` stable.

## Research and source hierarchy

1. The linked OBL offer (`get_obl_offer`): `terms`, pricing, limits, service order schema.
2. Operator docs for the service.
3. Do not invent numbers that are not in the offer terms.

## Images

Logo or service icon; IPFS before broadcast.

## Special constraints

- Publish the OBL offer first. From one Hive transaction: `offer_publish` op **before** the ODL ops that create this page and link it — the indexer processes ops in order.
- Editing this page never creates a new offer version; changing terms always does.
- Unlink an offer: the creator votes `against` its `oblOffer` row.
- Followers with the bell on are notified when a linked offer gets a new version or is retired.

## Verification

`resolve_object`: `object_type` = `signed_offer`, `fields.agentDescription`, `fields.price`, `linked_offers[]` lists every linked offer with its latest version. `get_obl_offer` returns `object_id` = this page.

## Related workflows

- [OBL offers and contracts](../../obl-offers-contracts/SKILL.md)
- [signed-request](signed-request.md)
- [service-offer](service-offer.md)
