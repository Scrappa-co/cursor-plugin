---
name: product-search
description: Search and compare products across Amazon and Vinted using Scrappa tools. Find prices, reviews, and availability.
---

# Product Search

## When to use

- When searching for products to buy
- When comparing prices across marketplaces
- When looking for secondhand or vintage items
- When researching product reviews and ratings

## Instructions

1. For new products, use `amazon-search` with relevant keywords. Filter by `domain` for specific marketplaces (US, UK, DE, etc.).
2. Get detailed product info with `amazon-product` using the ASIN from search results.
3. For secondhand items, use `vinted-search` with `country` parameter for the right marketplace.
4. Get item details with `vinted-item-details` and check shipping with `vinted-item-shipping`.
5. Use `vinted-similar-items` to find alternatives.
6. Compare prices, conditions, and ratings across platforms.
7. Present results with key details: price, rating, availability, and direct links.
