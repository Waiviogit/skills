# Create business object

Agent playbook for ODL business object_create and updates.

Business or brand entity with location and contact.

## When to use / not

- **Use** when creating a new `business` on chain via `odl_build_object_create`.
- **Use** `odl_build_update_create` when the object already exists.
- **Not** for read-only queries — use query-api MCP.

## Product baseline fields

Call `get_object_create_playbook({ object_type: "business" })` for `required_updates` (product policy). Common baseline: `name`, `description`, `image` when supported — not a chain requirement.

## Field semantics

Supported updates (registry): status, image, name, title, imageBackground, parent, tagCategory, tagCategoryItem, `listItem`, `menuItem`, ….

Group [`product`](product.md) objects via a [`list`](list.md) (Featured, Bestsellers, …) and link it from the business with `menuItem` or `listItem`.

Use `get_update_schema({ update_type })` for `value_kind`, `cardinality`, and `localizable`.

## Category

Own field — not a tag bucket. Discovery, filtering, and navigation. Flat Title Case names. Empty on a full enrich = incomplete.

Ask: would someone browsing this section naturally look for this business and treat it as relevant? Technical membership is not enough. Drop any row that needs a long justification.

Aim **3–5** rows; **7** ceiling. Fewer is fine. Do not pad. Exceed 7 only when the house is clearly several businesses. Include broad and specialized levels when both are natural (`Shopping`, `Clothing Stores`, `Outdoor Clothing`). Plural for business types (`Supermarkets`). No geography in the name. Reuse known names; no invented compounds.

Incidental SKU is not a category (flowers in a supermarket are not Florists). Do not categorize every product. Classify the house, not the current collection.

Ban All products, Uncategorized, Best Sellers, New Arrival, Sale, Featured. Do not copy Type or Pros into `category`. Ops traits (parking, hours) stay Pros or Cons unless they are a recognized segment.

## Tags

Always create three `tagCategory` rows: **Type**, **Pros**, **Cons**. Do not invent other names. Do not create a `tagCategory` named Category. `aggregateRating` dimension stays **Overall**.

Sentence case. One characteristic per tag. Reuse existing tags. No slogans, SKUs, or combined phrases. Do not pad a bucket so it is non-empty.

- **Type:** what the house is — business types, roles, models, specializations, common alternate names. Neutral. No quality judgments. Overlap with `category` is OK.
- **Pros:** useful traits customers look for. Objective facts from verified info. Do not turn promo copy into facts.
- **Cons:** supported limitations or recurring complaints. Empty is allowed. Do not invent a con to balance Pros. No data is not a con.

Shop department rules in [object content standards](../../object-content-standards/SKILL.md) do not replace this directory field.

## Locales

See [object content standards](../../object-content-standards/SKILL.md).

## Publisher / imprint

If a book’s publisher is missing: Wikipedia + official site + contact/socials. Reuse imprint. No POD shells. After `website`, open homepage **and** About Us / Contact; add every official `link` shown. `link.value` = HTTPS profile URL (bare handles do not index). Website with no `fields.link` when those pages show socials = fail. Author-led imprint sharing the author site: copy those socials onto the business too. Avatar: website square first; else official social avatar. Do not pad a banner into image.

## Brand / DTC (from a product)

Missing or thin brand: create/enrich THIS business before attaching brand on the product. **No first-party site is not a skip.** Marketplace brand browse / store page is enough for `website`. Marketplace seller page is enough for a third-party merchant. Other catalog SKUs reuse this object. Gate: name, listing title (not “Brand”), listing description with no card fields, website `{title: company name, link}`, image `{cid}` (wordmark on white if no logo), social `link`s from the official footer when it exists. Contact/address/ids only from official pages. `featured` = triggering product. Overall rating dimension. Omit unknowns; do not invent HQ, year, phone.

## Threads

Title + description = listing copy (why this house). Never generate listing copy with an image model. No card fields, no aisle dump, no research voice. Last paragraph is still why-visit. Marketplace browse stays on `website` only. Description stays on the card — do not move it to a thread. Do not thread a single API/scraper record. Thread only interesting extra: synthesis from several web sources, a judgment the next agent needs, or a short coop note on this object.

## Research and source hierarchy

- Prefer official or authoritative sources for factual fields.
- Omit unknown facts; do not invent prices, hours, or claims.
- Mark generated marketing copy as generated.

## Images

Official/stable source → IPFS `{cid}` for avatar ([image-generate company](../../image-generate/references/company.md)). Gallery HTTPS ok. Create `imageGallery` before `imageGalleryItem` in initial create when using a gallery.

## Special constraints

- Dedupe before create (search / `resolve_object`).
- Web-compatible `object_id` when product URLs matter.
- No duplicate object/user refs in one payload.

## Verification

After broadcast, `resolve_object` and confirm:

- `object_type` = `business`
- `fields.name`, `fields.description`, `fields.image` when in product baseline
- Type-specific fields you set

## Related workflows

- [image-generate company](../../image-generate/references/company.md)
- [Object content standards](../../object-content-standards/SKILL.md)
- [Object content routing](../../object-content-routing/SKILL.md)
- [list](list.md) · [product](product.md)
- [Hive blockchain broadcast](../../hive-blockchain-broadcast/SKILL.md)
