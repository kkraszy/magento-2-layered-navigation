# Kkkonrad_LayeredNavigation

Better layered navigation for Hyvä category and search pages: several options
per filter, counts that stay useful, a price slider and filtering without page
reloads. Drop-in — no configuration and no template overrides in the theme.

![Two colours selected, price slider open](docs/images/filters.png)

## Features

- **Multi-select:** `?color=49,50` = black **or** blue; different attributes still combine
  with AND. Option links toggle their value, and every active option is listed in
  "Now shopping by" with its own remove button.
- **Counts that stay useful:** an attribute in use counts its options as if it were not
  filtered, so after picking "Black" the other colours are still offered with real numbers.
- **Price slider:** two handles plus number inputs, bounded by the listing's real min/max
  price. Sends core's `price=from-to`.
- **No reloads:** filter, swatch and pager links fetch the page (full page cache applies)
  and swap the product area. Back/forward work, open accordions stay open. With JS off it
  is plain links.
- **Long lists:** more than 8 options get a search box and "Show more".
- **Swatches:** Hyvä's swatch template is kept; selected swatches get `aria-current="true"` and a ring.

## Requirements

- Magento 2.4, PHP 8.1+, OpenSearch/Elasticsearch
- Hyvä theme (the filter template uses Alpine.js)

## Installation

```bash
git clone https://github.com/kkraszy/magento-2-layered-navigation.git app/code/Kkkonrad/LayeredNavigation
bin/magento module:enable Kkkonrad_LayeredNavigation
bin/magento setup:upgrade
bin/magento cache:flush
```

## How to use

There is nothing to configure in the module. Which attributes appear as filters is
core's setting:

1. **Stores → Attributes → Product → (attribute) → Storefront Properties.**
2. Set **Use in Layered Navigation** to *Filterable (with results)* and, for search pages,
   **Use in Search Results Layered Navigation** to *Yes*. The attribute's *Position* sets the order.
3. Flush the cache and open a category with **Anchor = Yes**.

Disable with `bin/magento module:disable Kkkonrad_LayeredNavigation` — the theme's
standard filters come back.

## Customising

- Styles: `view/frontend/web/css/layerednav.css` (unlayered CSS, `kk-ln-*` classes).
- Markup: override `Kkkonrad_LayeredNavigation::filter.phtml` in your theme as usual.
- Cost: one extra OpenSearch query per active attribute (`Model/Facets.php`).

## Not included

- SEO-friendly filter URLs (`/bags/black-blue.html`), robots/canonical rules for filtered pages.
- Per-attribute settings (single-select, display mode).
- Category tree, stock and rating filters.
- Sorting without reload (sorting still reloads the page).
