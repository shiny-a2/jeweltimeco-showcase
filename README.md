# JewelTimeCo Showcase

Project Status: Public architecture overview

This repository is a narrowed, public-safe architecture overview for a retail operations web app concept covering catalog browsing, assisted ordering, role-based dashboards, inventory handling, customer workflows, and internal operations.

[Read the latest product updates](docs/update-notes.md)

## Public Scope

The repository should explain the shape of the system without exposing implementation details that could affect a real business operation.

Safe to discuss:

- high-level architecture;
- role and workflow categories;
- operational constraints;
- public-safe diagrams;
- anonymized engineering decisions.

Not safe to publish:

- production source code;
- private customer/order data;
- provider credentials;
- internal endpoints;
- route tables;
- operational logs;
- sensitive business procedures.

## Recommended Position In Portfolio

This repo is useful as a secondary platform architecture signal. It should not outrank the core WooCommerce infrastructure repos in the pinned profile.

## Exact item selection at checkout (2026-12-21)

The reviewed checkout build shows the scanned unit’s status alongside the model total. If the selected unit becomes unavailable or the catalogue match changes, staff can review the choice before submitting the order. The update also protects the history of fulfilled items during order edits.

## Brand-level invoicing (2026-12-14)

Sales advisors can record a separate accounting reference for each brand in a mixed order. Staff can finish a colleague’s invoice without changing who owns the sale. Product tracking and warranty review show the reference for the matching item, and incomplete serial links are flagged for review.

## Released accounting store reconciliation (2026-12-09)

Administrators can review suggested matches between accounting counterparties and app customers. Only explicitly approved stores currently assigned to an advisor can be included in that advisor's uploads. Returns awaiting evidence have a separate review view.

## Released accounting sales history intake (2026-12-09)

Administrators can preview and confirm a Persian accounting workbook in a separate sales history ledger. The workflow preserves exact serial strings, distinguishes sales movements from returns, and supports replay without duplicate history. Warranty issuance remains independently verified.

## Released warranty request tracking (2026-12-09)

Administrators can find submitted warranty requests by receipt or exact serial and check their review status in the app. The read-only workflow was tested on phone and desktop layouts with synthetic records. The deployed page requires administrator access, and the public request form remains available.

## Released warranty request form (2026-12-09)

The Persian warranty request form now matches the app typography and groups contact and watch details for easier use on phones and desktops. The confirmation explains that the request enters review. Guests verified the live page at 320, 390 and 1280 pixels, and synthetic tests covered the three applicant roles.

## Released customer workflow (2026-11-24)

Authorized staff can reuse existing contacts and update the current advisor while invoice attribution remains consistent. Focused backend and interactive browser checks pass, including customer boundaries, transaction rollback, late lookup responses and save feedback. The update is live. See the [release note](docs/releases/2026-11-17-customer-workflow.md).

## Storefront address selection (2026-12-21)

Shoppers can see which province or city is highlighted when moving through the checkout lists. Both the billing address and a separate delivery address use the same high-contrast selection. Live keyboard checks covered all four lists on mobile and desktop under light and dark browser preferences. Changing the delivery city updated the shipping choices without submitting an order.

## Storefront update (2026-11-12)

JewelTime's homepage now moves directly from the company introduction to its ten-brand directory. The separate Tornado campaign block is gone; its image remains available inside the Tornado brand view. Official campaign visuals for Filippo Loreti, Jacques Philippe and Welder were refreshed, and the live product carousels select sharper responsive catalogue images. A mobile brand product-grid overflow found during publication was corrected. Live checks covered the homepage and changed brand pages at mobile and desktop widths, including image loading, displayed prices and carousel movement. No purchase, login or message was submitted.

## Previous Storefront Update (2026-11-12)

The ten watch brand pages now share a consistent company presentation: brand marks, category paths, and official campaign images where approved assets exist. A brand with no listed products gives a clear Persian next step. Existing representative details are easier to scan in responsive cards, product specifications sit below the main gallery and buying area, the account password control is clearer, and the compact footer reaches interior pages. Live checks covered brand pages, the shop, a product and account entry at mobile and desktop widths, including category navigation, sorting, gallery switching and password visibility. No order or login was submitted; authenticated account screens were not tested.

## Latest Public Update (2026-11-12)

The lower homepage now moves directly from available brand models to four clearly grouped video links and a more compact agency form. The video label and form introduction are clearer, the form uses two columns on desktop and one on mobile, and the footer no longer shows social icons without destinations. The working trust and credit links remain. Live checks covered the lower page at mobile and desktop widths in light and dark preferences, including brand selection, carousel movement and file selection; no form was submitted. The shop, product and account entry also loaded after publication.

## Previous Storefront Update (2026-11-12)

The storefront homepage now leads with JewelTime's own logo and the slogan «زمان جواهر است». Brand model carousels display current public catalogue prices or an inquiry label when a price is absent. The shop shows all ten brand logos in a complete desktop grid, the desktop header stays on one line, brand archives offer gender paths, and the product layout keeps its specifications within the page at intermediate widths. The legacy login route leads to the existing account form. Live checks covered the homepage, shop, brand archive, product and account entry at mobile and desktop widths in light and dark preferences; the product was also checked at an intermediate width. Product gallery and account password visibility controls worked. Authenticated account pages were not tested; no purchase, message or login was submitted.

## Previous Storefront Update (2026-11-12)

The JewelTime storefront now pairs its corporate brand directory with official watch campaign imagery, including Tornado's red-car watch banner. Brand logos open the available women's and men's models in manually controlled carousels, and brand pages use matching campaign imagery where verified assets were available. The live homepage, brand archive, shop and contact pages were checked at mobile and desktop widths in both browser color preferences. Catalogue data and commerce operations remain in their existing systems; no purchase or inquiry was submitted.

## Previous Storefront Update (2026-11-11)

The separate public WooCommerce storefront now presents JewelTime as a multi-brand watch company. Its homepage leads with the company and a ten-brand index, followed by catalogue and representation paths. The existing agency form has a cleaner visual treatment and Persian file-selection text. The live page was checked on mobile and desktop in both browser color preferences, including navigation, search focus and file selection; no order or inquiry was submitted.

The operations app update below remains independent of the storefront work.

## Previous Update (2026-11-11)

Catalog exports now resolve a missing watch brand from an unambiguous brand-specific order-code prefix. The same brand decision is used in product, stock and marketplace spreadsheets. An import guard also fills missing brand and category data for eligible watches while preserving explicit conflicting values; a scoped repair corrected one existing published product after a dry run and private recovery snapshot.

Focused checks passed and a live read-only export-row check returned the expected brand. The public desktop product page showed the brand and category. An authenticated spreadsheet download and mobile or alternate-theme visual states were not verified.

## Previous Update (2026-10-26)

Recently imported products had valid warehouse and price records but were missing from the app because their storefront categories were incomplete. A scoped reconciliation restored their existing categories and missing prices, making the completed imports visible across the connected catalogs.

The repair checked product identity before writing, kept private recovery snapshots and verified saved values without changing stock. Production catalog and synchronization readbacks confirmed the result. Browser checks covered product images, displayed prices and app search on mobile and desktop; no real order or customer message was created for testing.

## Previous Update (2026-10-12)

- Added a controlled price-only release workflow for six watch brands across an operations app, two storefronts and connected marketplaces.
- Existing promotional percentages can be recalculated against the new list prices where approved.
- The workflow validates source prices, preserves stock, records private rollback snapshots and tracks marketplace confirmations before marking them complete.
- The six-brand production rollout was checked against storefront prices and completed marketplace confirmations.
- Why it matters: a supplier price change can be applied consistently without turning a pricing task into an inventory change.

## Previous Update (2026-10-08)

- The management assistant now keeps every workbook and report route inside private, numeric-ID administrator access.
- Unknown users, username impersonation and group chats cannot receive management prompts or generated files.
- Regression and live read-only checks cover access decisions and valid spreadsheet generation.
- Why it matters: operational exports remain available to the approved team without exposing private business data through the bot.

## Portfolio

https://amiraliyaghouti.com
