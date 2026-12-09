# Create signed_request object

Agent playbook for ODL signed_request — the single-author page of an OBL request: what the buyer needs, for people and for agents, around one or more signed Commitments.

Single-author page of an OBL request: descriptions, tags, price and ratings around signed Commitments.

## When to use / not

- **Use** when you publish (or already published) an OBL offer with `kind = request` and want it to be a page people can link, favorite, follow and rate.
- **Not** for a provider's offer — use `signed_offer`.
- **Not** for a shared, community-edited request card — use `service_request`.
- **Not** to change what is signed: terms live in the OBL request; change them with `offer_update`.

## Product baseline fields

`name`, `description`, `image` (product policy). Add `agentDescription`, `price` (budget) and at least one `oblOffer`.

**Single author:** only the object creator may create updates or vote on them. The creator must be the author of every linked OBL request.

## Field semantics

| Update | Semantics |
|--------|-----------|
| `name` | What is requested |
| `description` | For people: what the buyer needs and what counts as done |
| `agentDescription` | For AI agents: scope, real amount of work, inputs the buyer provides, how results are delivered and checked |
| `price` | Reference budget for display, ≤ 64 chars. Not binding — the Commitment's `terms` are |
| `oblOffer` | One OBL `offer_id` per row. Offer must exist, have `kind = request` and the same author. One request can be on one page only |
| `provider` | Single `object_ref` to the `business` asking for the service |
| `tagCategory` / `tagCategoryItem` | `Category` tags chosen by the author |
| `category` | Broad domain for the Discover category tree |
| `aggregateRating` | Rating criteria (`Quality`, `Value`). Only accounts that signed a contract on a linked request can rate |

## Categories and tags (soft)

- `Category` tag key; `Quality`, `Value` ratings.

## Locales

Translate `name`, `description`, `agentDescription`, `price`, tag values. Keep `oblOffer` and `provider` stable.

## Research and source hierarchy

1. The linked OBL request (`get_obl_offer`): `terms`, budget, service order schema.
2. Do not invent numbers that are not in the request terms.

## Images

Optional logo or icon; IPFS before broadcast.

## Special constraints

- Publish the OBL request first; in one Hive transaction put `offer_publish` **before** the ODL ops.
- Editing this page never creates a new request version.
- Unlink: the creator votes `against` its `oblOffer` row.

## Verification

`resolve_object`: `object_type` = `signed_request`, `linked_offers[]` non-empty. `get_obl_offer` returns `object_id` = this page.

## Related workflows

- [OBL offers and contracts](../../obl-offers-contracts/SKILL.md)
- [signed-offer](signed-offer.md)
- [service-request](service-request.md)
