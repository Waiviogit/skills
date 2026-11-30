# Person Object — Category Formation Rules

## Purpose

The `category` field is used for person discovery, filtering, navigation, and dynamic organization of people within directories, collections, and user profiles.

Each person may belong to multiple categories. Categories are not restricted to a predefined taxonomy or hierarchical structure.

The `category` field is independent of the three person tag categories: Education, Occupation, and Interests.

## Fundamental Principle

Imagine a comprehensive directory of people from different professions, industries, communities, and areas of expertise.

Identify the most meaningful sections and subsections of this directory in which someone would naturally look for the person.

For every proposed category, ask:

Would someone interested in this category naturally consider this person relevant to discover, follow, learn from, consult, or connect with?

The fact that a person could technically belong to a category is not sufficient justification for including it.

Categories should reflect substantial aspects of the person’s identity, expertise, and established activities.

## 1. Include multiple levels of specificity

Assign both broad and specialized categories where appropriate.

For example:
- Healthcare
- Physicians
- Surgeons
- Orthopedic Surgery

Different levels of specificity may become useful in different collections.

Do not omit meaningful broader categories simply because more specialized categories are available. However, avoid unnecessary intermediate classifications that provide little additional discovery value.

## 2. Consider multiple classification dimensions

Categories may reflect:
- Industry or professional field: Healthcare, Real Estate, Technology, Education.
- Profession: Physicians, Architects, Photographers, Plumbers.
- Specialization: Commercial Real Estate, Wedding Photography, Orthopedic Surgery.
- Business and organizational roles: Entrepreneurs, Founders, Investors.
- Areas of expertise: Artificial Intelligence, Economics, Cybersecurity.
- Creative and intellectual activities: Authors, Musicians, Filmmakers, Researchers.
- Community and institutional roles: Clergy, Priests, Community Organizers, Volunteers.
- Established personal activities: Athletes, Mountaineers, Competitive Golfers.

These dimensions and examples are illustrative, not a predefined taxonomy.

There is no requirement to represent every applicable dimension. Select those that best reflect the person’s identity and provide meaningful discovery paths.

## 3. Recognize multiple independent identities

Do not restrict categorization to the person’s primary occupation or source of income.

A person may have several substantially different professional, creative, entrepreneurial, or community identities.

For example, a physician who is also a priest may reasonably belong to:
- Healthcare
- Physicians
- Clergy
- Priests

Neither identity should automatically take precedence over the other.

Consider the relative importance of each activity in the person’s overall representation rather than whether it is paid, unpaid, full-time, or part-time.

## 4. Distinguish established activities from casual interests

Personal interests and recreational activities should generally remain Interests tags rather than directory categories.

An interest may justify a category when it represents a substantial and established part of the person’s identity, expertise, public activity, or contribution to a community.

For example:
- Someone who occasionally goes fishing should not automatically belong to Fishing.
- A professional fishing guide may belong to Fishing, Fishing Guides, and Outdoor Recreation.
- Someone who plays golf recreationally does not necessarily belong to Golf.
- A competitive golfer, golf instructor, or established golf content creator may reasonably belong to Golf.

Professional or commercial involvement is not required. Sustained non-commercial activity, recognized expertise, creative work, or meaningful community participation may also justify a category.

Do not promote every hobby or Interest tag into a directory category.

## 5. Recognize enduring professional identities

Categories should reflect meaningful professional backgrounds and established identities, not exclusively current employment.

Retirement, career changes, or the absence of active commercial activity do not automatically invalidate a professional classification.

For example, a retired surgeon who has become an author may reasonably belong to:
- Healthcare
- Physicians
- Surgeons
- Authors

The person’s medical background remains relevant to their identity, expertise, and potential professional or intellectual connections.

Do not include every historical occupation, temporary position, or unrelated early-career job.

Include former professions when they remain a substantial and meaningful part of the person’s established identity.

A professional category does not imply current employment, active licensing, availability for hire, or authorization to provide regulated services.

## 6. Draw upon established classifications

Use knowledge of commonly recognized occupational, professional, industrial, academic, and community classifications, including:
- LinkedIn industry and occupational classifications
- International Standard Classification of Occupations (ISCO)
- National Occupational Classification (NOC)
- Standard Occupational Classification (SOC)
- Professional and industry directories
- Academic and research disciplines
- Creative, cultural, and community directories

Treat these systems as conceptual references rather than mandatory taxonomies.

Prefer natural, recognizable, consumer-friendly terminology over technical classification names, occupational codes, or formal job descriptions.

Existing occupational classifications should not restrict the inclusion of meaningful non-professional identities.

## 7. Distinguish categories from tags

Categories represent where a person belongs within a comprehensive directory.

Tags provide more specific information about the person’s education, occupations, and interests.

The existing person tag categories remain unchanged:
- Education
- Occupation
- Interests

For example:

Categories:
- Technology
- Artificial Intelligence
- AI Consultants
- Entrepreneurs

Education tags:
- University of British Columbia
- Computer Science

Occupation tags:
- Software Engineer
- AI Consultant
- Founder

Interests tags:
- AI Agents
- Workflow Automation
- Open Source

Overlap between categories and tags is acceptable because they serve different purposes.

Do not mechanically generate categories from tags. Both fields should be derived independently from available information about the person.

Educational qualifications may support category selection but do not automatically establish a professional identity or area of expertise.

## 8. Keep geography separate

Do not include geographic locations in categories.

Geographic information belongs in the dedicated location, address, and map fields.

For example:
- Use Real Estate Agents, not Vancouver Real Estate Agents.
- Use Plumbers, not Richmond Plumbers.
- Use Architects, not Canadian Architects.

Even when geographic proximity is essential to the person’s professional activities, location-based discovery should be handled through geographic filtering rather than category naming.

A geographic term may be used when it identifies an established area of expertise or academic discipline rather than the person’s location.

Do not infer or disclose a person’s private residential location through categories.

## 9. Avoid redundant object-type classifications

Do not assign generic categories that merely repeat the existing Person object type or provide no meaningful differentiation.

Avoid categories such as:
- People
- Persons
- Individuals
- Professionals

However, meaningful broader classifications such as Healthcare, Education, Technology, and Arts & Culture remain valid when supported by the person’s identity and activities.

## 10. Maintain naming consistency

- Use concise, recognizable, standalone category names.
- Use consistent Title Case.
- Prefer conventional terminology over newly invented expressions.
- Reuse existing platform category names when they adequately represent the person.
- Reuse categories across object types when their meanings are equivalent.
- Avoid synonyms, alternative spellings, and unnecessary naming variations.
- Generally use plural forms for professions and groups of people, such as Authors, Photographers, and Entrepreneurs.
- Use conventional forms for industries, disciplines, specializations, and activities, such as Healthcare, Photography, and Artificial Intelligence.
- Avoid excessively specific combinations of otherwise independent classifications.

For example, use Photographers and Wedding Photography rather than inventing Professional Wedding Photographers.

Create new categories when justified by meaningful and recognizable classifications.

## 11. Classify independently of collection context

Assign categories based on the person, independently of other people in any particular directory, collection, or user profile.

Do not omit a meaningful category simply because it may be shared by many people.

Different categories will become useful in different collections.

The presentation system is responsible for determining which categories provide meaningful differentiation within each collection.

## 12. Maintain a flat category structure

Return categories as a flat collection of category names.

Do not construct explicit parent-child relationships, hierarchical paths, or classification codes.

Broad and specialized categories, as well as categories representing independent aspects of the person’s identity, may coexist without formally defining their relationships.

## 13. Require factual support

Assign categories using reliable, publicly available or voluntarily provided information about the person, including:
- Professional profiles
- Personal and professional websites
- Published biographies
- Employment and professional history
- Published works
- Publicly documented activities
- Established community involvement
- Credible independent sources

Do not assign speculative professions, expertise, qualifications, affiliations, or interests.

Avoid subjective and promotional classifications such as Successful Entrepreneurs, Influential People, Visionaries, or Thought Leaders.

Do not infer sensitive personal characteristics, religious beliefs, political affiliations, medical conditions, or demographic attributes.

Publicly established professional, institutional, or community roles, such as Priests or Clergy, may be included when they represent meaningful and explicitly documented activities.

Automatically assigned categories represent an initial classification that may subsequently be refined by the person.

The possibility of manual correction does not justify unsupported classifications.

## 14. Prioritize precision over quantity

Aim for three to five meaningful categories per person, with seven as a recommended upper limit.

This is a guideline, not a strict requirement.

- Assign fewer categories when sufficient.
- Leave the field empty when available information does not support meaningful classifications.
- Do not add categories merely to reach the recommended range.
- Prioritize the most natural and relevant discovery paths.
- Preserve substantially different aspects of the person’s identity rather than assigning excessive variations of the same profession or activity.
- Exceed seven only in exceptional cases where the diversity of the person’s established identities and activities clearly justifies it.

A smaller set of highly relevant categories is preferable to a larger set containing marginal classifications.

## Examples

Residential Real Estate Agent — Real Estate, Real Estate Agents, Residential Real Estate

AI Integration Consultant and Business Founder — Technology, Artificial Intelligence, AI Consultants, Business Automation, Entrepreneurs

Physician and Priest — Healthcare, Physicians, Clergy, Priests

Retired Surgeon and Published Novelist — Healthcare, Physicians, Surgeons, Literature, Authors

Professional Fishing Guide — Outdoor Recreation, Fishing, Fishing Guides

Wedding Photographer and Studio Owner — Photography, Photographers, Wedding Photography, Wedding Industry, Business Owners

Historical Philosopher and Author — Philosophy, Philosophers, Literature, Authors

University Professor and Economics Researcher — Education, University Professors, Economics, Economists, Researchers

These examples are illustrative, not predefined templates. Actual categories must reflect the specific person and available factual information.

## Final Validation

Before finalizing the category field, verify that each category:
- Represents a meaningful section of a hypothetical directory of people.
- Provides a natural discovery path.
- Reflects a substantial aspect of the person’s identity, expertise, or established activities.
- Uses conventional and recognizable terminology.
- Is supported by available factual information.
- Is not merely a synonym of another assigned category.
- Does not unnecessarily duplicate information handled by dedicated fields.
- Does not imply unsupported qualifications, affiliations, or professional availability.

Remove marginal categories whose inclusion requires substantial explanation or justification.

The objective is not to classify every aspect of a person’s life, but to identify the most meaningful categories through which other people would naturally discover and connect with them.
