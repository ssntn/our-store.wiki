# Content-Based Filtering for Store Inventory

Purpose: This document describes a practical, implementable approach for adding Content-Based Filtering (CBF) capabilities to a store-monitoring system (web + mobile). The goal is to enable features such as: low-stock alerts, most-popular item suggestions, personalized "more like this" recommendations, and analytics about item popularity and lifecycle.

# 1. High-level overview

Content-Based Filtering recommends items based on item attributes (content) rather than user co-occurrences. For store monitoring, CBF is ideal for:

* Finding similar items (e.g., suggest alternative brand or size when one is low in stock).
* Surfacing popular items within a category.
* Grouping/segmenting inventory for dashboards (e.g., by product type, consumption rate).

Key components:

1. Item Catalog: canonical store item metadata (sku, name, category, brand, size, unit, attributes).
2. Inventory/Stock: current supply counts, thresholds, location-level stocks.
3. Events / Usage Logs: sales, consumption, restock events (time-series).
4. Feature Extraction: building a vector representation for each item from metadata + derived attributes (text, numeric, categorical).
5. Similarity Index: nearest-neighbor search (approximate or exact) for fast "more like this" queries.
6. Analytics & Dashboard: aggregate queries for most-popular items, burn rate, days-of-stock.
7. APIs & Mobile/Web UI: endpoints consumed by web and mobile apps.

# 2. New tables (ERD & DDL)

Below are suggested additional tables to implement CBF and monitoring features. Each table includes a description and minimal DDL. Primary key columns use ``UUID``/``uniqueidentifier`` or BIGINT depending on your DB conventions.

## Tables added

1. ``Item`` (if not present) — canonical product metadata
* ``ItemId`` (PK)
* ``SKU`` (unique)
* ``Name``
* ``Description``
* ``CategoryId`` (FK)
* ``BrandId`` (FK)
* ``Unit`` (e.g., pcs, kg)
* ``Size`` (free text)
* ``Attributes`` (JSON / nvarchar(MAX)) — flexible key-value pairs
* ``CreatedAt``, ``UpdatedAt``
2. ``Category`` — hierarchical categories
* CategoryId (PK)
* ParentCategoryId (FK nullable)
* Name, Description
* Brand — product brand