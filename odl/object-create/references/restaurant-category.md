# Restaurant Object — Category Formation Rules

## Purpose

The Category field is used for restaurant discovery, filtering, navigation, and dynamic organization of restaurants within catalogs, collections, and user profiles.

Each restaurant may belong to multiple categories. Categories are not restricted to a predefined taxonomy or hierarchical structure.

The Category field is independent of the three restaurant tag categories: Cuisine, Features, and Good For.

## Fundamental Principle

Imagine a comprehensive restaurant and dining catalog.

Identify the most meaningful sections and subsections of this catalog in which people would naturally look for the restaurant.

For every proposed category, ask:

Would someone browsing this category naturally expect to find this restaurant and consider it a relevant result?

The fact that a restaurant could technically belong to a category is not sufficient justification for including it.

## 1. Include multiple levels of specificity

Assign both broad and specialized categories where appropriate.

For example:

Asian Restaurants
Japanese Restaurants
Sushi Restaurants

Different levels of specificity may become useful in different collections.

Do not omit meaningful broader categories simply because more specialized categories are available. However, avoid unnecessary intermediate classifications.

Avoid redundant object-type classification. Do not assign generic categories that merely repeat the existing object type, such as Restaurants or Dining Establishments. Categories should provide meaningful classification beyond what is already established by the Restaurant object type. Broad cuisine classifications, specialized restaurant types, dining formats, and alternative establishment types such as Bars, Pubs, Cafés, and Coffee Shops remain valid when substantially relevant. Prioritize classifications that reflect how people naturally discover and organize dining establishments rather than classifications that are merely technically correct.

## 2. Consider multiple classification dimensions

Categories may reflect the following dimensions.

Cuisine and culinary tradition — Asian Restaurants, Japanese Restaurants, Mediterranean Restaurants, Italian Restaurants, Chinese Restaurants, Indian Restaurants.

Food specialization — Sushi Restaurants, Seafood Restaurants, Steakhouses, Pizzerias, Burger Restaurants, Ramen Restaurants, Barbecue Restaurants.

Dining format and business model — Fine Dining, Casual Elegant, Casual Dining, Fast Food, Fast Casual, Buffet Restaurants, Cafés, Pubs, Food Trucks.

Meal specialization — Breakfast & Brunch, Dessert Shops, Coffee Shops.

Dietary specialization — Vegan Restaurants, Vegetarian Restaurants, Halal Restaurants, Kosher Restaurants.

Dining concept and market positioning — Family Restaurants, Gastropubs, Farm-to-Table Restaurants, All-You-Can-Eat Restaurants.

These dimensions and examples are illustrative, not a predefined taxonomy.

There is no requirement to represent every applicable dimension. Select only those that provide meaningful and natural discovery paths.

## 3. Draw upon established classifications

Use knowledge of commonly recognized restaurant classifications and dining directories, including those used by Google Maps, Yelp, Tripadvisor, OpenTable, Michelin Guide, and restaurant and dining directories.

Treat these systems as conceptual references rather than mandatory taxonomies.

Prefer familiar, consumer-friendly terminology that reflects how people naturally search for and organize restaurants.

## 4. Require substantial relevance

Each category must represent a meaningful aspect of the restaurant's identity, specialization, or dining concept.

Do not create categories based on incidental menu items, ordinary amenities, or secondary characteristics.

For example:

A restaurant that serves a few seafood dishes is not necessarily a Seafood Restaurant.
A restaurant offering vegan options is not necessarily a Vegan Restaurant.
A restaurant serving breakfast is not necessarily a Breakfast & Brunch destination.
A restaurant whose identity is breakfast/brunch (all-day breakfast, Maps type Breakfast restaurant, hours that end mid-afternoon) does belong under Breakfast & Brunch.
A restaurant selling burgers is not necessarily a Burger Restaurant.
A pizza tag on a brew pub is not necessarily a Pizzeria.
A restaurant accepting reservations is not necessarily a Fine Dining restaurant.
A Michelin Bib Gourmand is not Fine Dining when the listing dining style is Casual Dining.
OpenTable Casual Dining dining style is Casual Dining. OpenTable Casual Elegant, or first-party premium casual in that band, is Casual Elegant — not Casual Dining and not Fine Dining.
A tasting-menu hotel room is Fine Dining only when listings call it that.
A restaurant welcoming children is not necessarily a Family Restaurant.
`Cafe` in a Club / Grill / Restaurant / Bar name is not a Café. A house whose name is only "X Cafe" (no Club / Grill / Restaurant / Bar) can be Cafés when that is the identity.
Sibling names in group marketing copy are not this restaurant's cuisine.
Do not classify from the object-id slug when the winning name is empty or different.

Consider whether the restaurant is a natural destination for someone specifically interested in the proposed category.

Do not attempt to categorize every cuisine influence, menu item, service, or dining occasion.

## 5. Distinguish categories from tags

Categories represent where a restaurant belongs within a dining catalog.
Tags describe its cuisine, available features, and suitability for particular meals or occasions.

Overlap between categories and tags is acceptable when both independently serve their intended purposes.

For example:

Category: Italian Restaurants — Cuisine tag: Italian
Category: Breakfast & Brunch — Good For tags: Breakfast, Brunch
Category: Vegan Restaurants — Features tag: Vegan options, when supported and permitted by the existing tagging rules.

Do not automatically convert every Cuisine, Features, or Good For tag into a category.

Ordinary amenities and dining occasions should generally remain tags rather than categories.

Examples of characteristics that should normally remain tags:

Outdoor Seating
Reservations
Free Parking
Live Music
Wheelchair Access
Gluten-Free Options
Date Night
Groups
Dog-Friendly

A category requires a stronger association with the restaurant's overall identity than a tag does.

Follow the existing restaurant tagging rules independently. Assigning categories does not modify those rules or introduce additional tag categories.

## 6. Maintain naming consistency

Use concise, recognizable, standalone category names.
Use consistent Title Case.
Prefer conventional terminology over newly invented expressions.
Reuse existing platform category names when they adequately represent the restaurant.
Avoid synonyms, alternative spellings, and unnecessary naming variations.
Generally use plural forms for restaurant types and conventional forms for dining formats and concepts.
Avoid excessively specific combinations of otherwise independent classifications.

For example, use Japanese Restaurants and Fine Dining rather than inventing Fine Dining Japanese Restaurants.

Create new categories only when justified by a meaningful and recognizable restaurant classification.

## 7. Classify independently of collection context

Assign categories based on the restaurant itself, independently of other restaurants or businesses in any particular catalog, collection, or user profile.

Do not omit a meaningful category simply because it may be shared by many restaurants.

Different categories will become useful in different collections. The presentation system is responsible for determining which categories provide meaningful differentiation within each collection.

## 8. Maintain a flat category structure

Return categories as a flat collection of category names.

Do not construct explicit parent-child relationships, hierarchical paths, or classification codes.

Broad and specialized categories may coexist without formally defining their relationships.

## 9. Require factual support

Assign categories using reliable information about the restaurant, including established business listings, official restaurant websites, published menus, and credible independent sources.

Do not infer cuisine, specialization, dietary compliance, or dining format solely from the restaurant's name.

Do not assign speculative or unsupported categories.

## 10. Prioritize precision over quantity

Aim for three to five meaningful categories per restaurant, with seven as a recommended upper limit.

This is a guideline, not a strict requirement.

Assign fewer categories when sufficient.
Do not add categories merely to reach the recommended range.
Prioritize the most natural discovery paths.
Exceed seven only in exceptional circumstances.
Exclude marginal, incidental, speculative, and weakly relevant classifications.

A smaller set of highly relevant categories is preferable to a larger set containing marginal classifications.

## Examples

Japanese Sushi Restaurant — Asian Restaurants, Japanese Restaurants, Sushi Restaurants

Upscale Italian Restaurant — European Restaurants, Italian Restaurants, Fine Dining

Casual Vietnamese Pho Restaurant — Asian Restaurants, Vietnamese Restaurants, Pho Restaurants, Casual Dining

Vegan Breakfast Café — Cafés, Breakfast & Brunch, Vegan Restaurants

Traditional American Steakhouse — American Restaurants, Steakhouses

Chinese Dim Sum Restaurant — Asian Restaurants, Chinese Restaurants, Cantonese Restaurants, Dim Sum Restaurants

Neighborhood Gastropub — Pubs, Gastropubs, Casual Dining

Casual Elegant downtown room (OpenTable Casual Elegant / premium casual) — Casual Elegant

These examples are illustrative, not predefined templates. Actual categories must reflect the specific restaurant and available factual information.

## Final Validation

Before finalizing the Category field, verify that each category:

- Represents a meaningful section of a hypothetical dining catalog.
- Is a natural discovery path for the restaurant.
- Represents a substantial aspect of the restaurant's identity.
- Uses conventional and recognizable terminology.
- Is not merely a synonym of another assigned category.
- Is not merely a restatement of the Restaurant object type (`Restaurants`, `Dining Establishments`).
- Is supported by available information.

Remove any category whose inclusion requires substantial explanation or justification.

The objective is not to identify every possible classification, but to select the most useful categories for restaurant discovery and dynamic organization across different collections.
