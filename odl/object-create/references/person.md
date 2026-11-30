# Create person object

Agent playbook for ODL person object_create and updates.

Person or user profile.

## When to use / not

- **Use** when creating a new `person` on chain via `odl_build_object_create`.
- **Use** `odl_build_update_create` when the object already exists.
- **Not** for read-only queries — use query-api MCP.

## Product baseline fields

Call `get_object_create_playbook({ object_type: "person" })` for `required_updates` (product policy). Common baseline: `name`, `description`, `image` when supported — not a chain requirement.

`person` = a named human (even a solo consultant). **Not** a company, agency, studio, shop, consultancy brand, or product/team Instagram. Those are `business` even if the task said “list of persons.” Wrong type = stop.

## Identity

Author name + the specific book when this is an author job. Homonyms do not count as found. Fetch the **profile URL / slug they gave**, not a same-name search hit. Do not merge Scholar, news, or other slugs that share the name.

**Same-name external match is not identity.** Before writing Wikidata, Wikipedia, VIAF, ISNI, LCCN, title, category, or occupation from an external record onto an existing person, the record must agree with a fact already on the object. A search hit that is merely a human with the same name is a skip.

Agree means at least one of: official site domain matches; a book already linked to this object is theirs; a second legal name on the object appears on the external record; the profession in the existing description or title is the same profession. Stage names, nicknames, and brand-like names always need that second anchor.

If the existing description's profession conflicts with the external profession, write nothing from that record. Do not overwrite title, category, occupation, or identifiers. A wrong authority id is worse than an empty identifier.

If a wrong external identity already won, vote against that title, category, occupation, and the Wikidata, Wikipedia, VIAF, ISNI, and LCCN rows. Replacing the title alone leaves the wrong authority id winning.

## Title

Who they are professionally. Not `Author`. Not awards-as-identity. Not `New York Times bestselling` / `acclaimed` / `award-winning`.

Do not use the first Wikidata occupation as `title`. Title is the profession the existing listing and the lead sentence actually support. Drop a minor occupation that is not that profession (a voice-actor occupation on a novelist, a pentathlete occupation on a running coach).

## Description

The **person / career**. Not a blurb of a triggering book. Not why they sit on a list.

**Fail and rewrite** if title or description contains: `this object`, `this profile`, `this listing`, `this record`, `supports authorship links`, `ODL`, `object_id`, `shortlist`, `outreach`, `added to this list`, `follower count`, `category tagging`, `buyers evaluating`, `matches positioning`, `despite a small following`. List purpose stays on the list object.

LinkedIn term counts, awards, and “three terms as …” are self-report. Keep a dated role only unless an independent minutes, agenda, or press page confirms the count. Description is the person’s career, not the employer’s service menu.

## Website, socials, email

`website` = official site when it exists: `{ title: host without www, link }`. Homepage socials → `link` HTTPS URLs. Skip YouTube search URLs (`youtube.com/results?`) — they are not a channel. Public **personal** contact on that site → `email` (decode `[at]`). Skip `info@` / `hello@` / support, speaker-bureau / PR / booking inboxes, and a university office email that is not on the person's own site. Placeholders skip. Do not scrape Instagram from the agent IP.

**Deceased authors:** if a foundation, estate, or relatives (copyright holders) still run a company that carries the person's work, `website` may be that company's official site. If that company already exists as an ODL `business`, `parent` may be that object_id. Do not invent a parent. Do not use `parent` as a living person's employer.

## LinkedIn (when the user gave an `/in/<slug>` URL)

1. Dedupe on name and that slug. Update if found.
2. Fetch **that slug**, not a homonym. On 404/private, ask for headline/role; do not pick a bio from web search.
3. `name` = display name, `title` = headline, `description` from summary or a factual role/education condensation. `identifier`/`link` for the profile URL. Occupation/Education `tagCategoryItem` from positions/schools. Skip empty About. Skip contact-enrichment endpoints.
4. Avatar — profile photo CDNs expire. Download, IPFS, `{ cid }`. Omit image if there is no photo.

## Field semantics

Supported updates (registry): status, image, name, title, description, imageBackground, parent, tagCategory, tagCategoryItem, website, link, email, identifier, …. Use `get_update_schema({ update_type })` for `value_kind`, `cardinality`, and `localizable`.

## Category

Own field — independent of Education / Occupation / Interests. Discovery, filtering, and navigation. Not a `tagCategory` named Category. Do not assign categories that only repeat the object type (`People`, `Persons`, `Individuals`, `Professionals`).

Ask: would someone interested in this category naturally consider this person relevant to discover, follow, learn from, consult, or connect with? Technical membership is not enough.

Aim **3–5** rows; **7** ceiling. Empty if the notes do not support any. Missing `category` on create or a full enrich = incomplete unless the notes truly support none. Title Case. Plural for professions (`Authors`, not Author). No geography in the name. No promotional labels (Thought Leaders, Visionaries). Casual interests stay Interests tags. Full rules: [person-category.md](person-category.md).

## Tags

Registry buckets only: `Education`, `Occupation`, `Interests`. Do not invent extra `tagCategory` names (`Location` included). Interests = body of work, not a tool or stack dump. Do not mechanically generate `category` from tags.

See [object content standards](../../object-content-standards/SKILL.md) for shop `category` vs discover tags. That shop rule does not apply to a person.

## Locales

See [object content standards](../../object-content-standards/SKILL.md).

## Research and source hierarchy

- Prefer official or authoritative sources for factual fields.
- Omit unknown facts; do not invent prices, hours, or claims.
- Mark generated marketing copy as generated.

## Images

Photograph of the person's face. A credited About or profile headshot beats a wide street selfie and beats a Commons festival or podium shot, even when Commons is higher resolution. Not a company logo, book cover, or trailer thumb. Pad 1:1 white, IPFS `{cid}`. Do not generate a face unless asked.

## Special constraints

- Dedupe before create (search / `resolve_object`).
- Web-compatible `object_id` when product URLs matter.
- No duplicate object/user refs in one payload.
- Link from [`book`](book.md) via `author` when this person wrote one or more publications.

## Verification

After broadcast, `resolve_object` and confirm:

- `object_type` = `person`
- `fields.name`, `fields.description`, `fields.image` when in product baseline
- Type-specific fields you set

## Related workflows

- [book](book.md) — link as `author` ref. Do not ship a stub so a book can link.
- [Object content standards](../../object-content-standards/SKILL.md)
- [Object content routing](../../object-content-routing/SKILL.md)
- [Hive blockchain broadcast](../../hive-blockchain-broadcast/SKILL.md)
