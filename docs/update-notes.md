# Public Update Notes

## 2027-01-01 — Reviewing availability after delivery

A completed purchase could keep a product on the open-order list even after delivery. The review now checks every line and delivery date before excluding that order. It still stops on incomplete sales history or conflicting evidence.

Tests covered mixed orders, missing timestamps and the seller dashboard at two screen widths in light and dark mode. The review does not change stock or retry rejected prices.

## 2027-01-01 — Checking the path for order alerts

The messaging service was reachable, but the worker timed out when it checked for new orders. We tested an existing route to the same queue and matched a signed request to the application log. Tests also confirmed that the worker stops after a timeout or redirect. Delivery to recipients still needs confirmation from a real order.

## 2027-01-01 — Checking a rejected price against today's list

When a seller rejects a price change, the dashboard now compares the requested amount with both the current accounting price and the price still shown by the seller. Managers can see when the order relay last checked the queue. A separate catalog review identifies barcodes that point to another model or already belong to another listing.

We tested conflicting references in sample exports, checked the dashboard on mobile and desktop in both themes, and verified the comparison against live seller data. No seller updates were sent.

## 2027-01-01 — Reviewing multiple offers for one watch

Managers can now see when several listings for one model show stock. The report separates offers confirmed by two seller views from rows with conflicting evidence. This helps staff investigate a possible double listing before changing availability. A separate price review can flag possible matches without assigning stock or altering the catalog.

We checked the report on mobile and desktop in both themes and compared the deployed totals with live seller data. Automatic updates remain on hold while the rejected prices and missing seller data are investigated.

## 2026-12-31 — Separating duplicate product listings

A seller can list a watch twice, once under the ordering code and once under its model reference. The local price review now recognises a matching inactive reference listing without counting it as another watch. Conflicting models, prices and active duplicates still need review.

The app also recognises a rejected request on its first attempt and blocks manual replay. Tests covered conflicting barcodes, discounts, provider errors and the status panel on mobile and desktop. Automatic price and stock publishing remain on hold.

## 2026-12-30 — Checking a rejected price update

A product can leave the next update list while staff are still checking an earlier request. The dashboard now compares the original list with the latest seller catalog and shows how many prices stayed the same, changed to the requested amount or still need review. It also separates stock count differences from conflicting availability labels.

We tested independent failures of the order and catalog feeds, reviewed the dashboard on mobile and desktop in both themes, and checked the deployed report against a fresh seller read. The report does not retry rejected requests or enable automatic publishing.

## 2026-12-30 — Keeping daily reports on Tehran time

A saved “Today” filter could still show yesterday’s orders the next morning. Dashboard shortcuts now move with the local business day, even on a device in another time zone. Staff can keep a custom historical range, refresh a report and see when the server returned it.

Order lists and daily totals now use the same midnight boundary. Tests covered orders on either side of midnight, the Persian new year, leap dates and recovery after a failed refresh. We checked three staff roles on phone and desktop layouts in both themes.

## 2026-12-30 — Checking availability before changing a listing

Managers can now see when a seller lists a product that has no recorded warehouse balance. The report separates a confirmed zero at every location from missing rows and uncertain product matches. It also highlights listings that carry an availability label despite having zero units.

A local comparison checks product references alongside barcodes before counting price discrepancies. Tests covered missing balances, conflicting identifiers and duplicate submissions. We checked the dashboard at phone and desktop widths in both themes. The report itself makes no changes to listings.

## 2026-12-30 — Finding items without a store listing

Staff can find unlinked items in a branch count when the accounting name and item code identify the same brand. Parts, batteries and display supplies have separate groups. A count label grants no sales or partner access.

Browser checks covered brand searches and zero-stock filters in both themes on mobile and desktop. The live comparison preserved quantities, serials and count identities. The update left archived reports intact.

## 2026-12-30 — Channel status for managers

The panel now separates the accounting report, the seller comparison and the last submission. Managers can see when the seller catalog is unavailable and when a prior request still needs confirmation. One listing with both a price and an availability difference contributes once to the total.

Tests covered duplicate counting, historical receipts, missing readback and failed refreshes in the submission flow. The layout was checked in both themes on mobile and desktop. A live comparison matched the saved report. No seller changes were submitted during verification.

## 2026-12-30 — Counting and replenishing branch displays

Teams can filter a display by positive or zero stock and see the model, codes and count result together. A separate action lets managers request an available item from the company warehouse without changing the branch count. They can edit quantities and serial choices from the cart. Removing an exact serial reduces the requested quantity, and reviewing a previous request for the same branch and brand keeps the selection.

Browser tests covered search, keyboard entry, archive downloads, cart edits and request tracking with sample records in both themes on mobile and desktop. The deployed client files matched the release. No stock or sales records were created for the tests.

## 2026-12-30 — Order alerts and catalog checks

Managers can now see when the app last checked orders and when the management bot last connected. The panel separates price differences against the accounting report from availability differences against the last recorded seller state. A discrepancy alone never changes a listing.

The order receiver discards customer details. Repeated events share one notification, and a cancellation can withdraw an unsent notice. Automated checks covered duplicate events, failed delivery, an unexpected recipient and the interface on mobile and desktop. The live connection was checked without posting a test message. End-to-end delivery still needs a real order.

## 2026-12-30 — Ordering missing display models

Managers can now add eligible models to a branch cart directly from rows with zero stock. They can choose a particular serial or let the app assign an available unit. Before submitting, they can check the destination, quantities and serial choices together.

The branch count stays intact. The app links dispatch and receiving documents to individual units only after matching the same transfer in two successive reports. We verified that the deployed app receives paired records. Tests with simulated requests covered multiple documents, duplicate serials, branch mismatches and both themes on mobile and desktop. No live transfer was created for testing.

The order monitor can also check a seller list when the reported page count is missing. Tests covered duplicate events and ambiguous delivery results. The live check reads orders only. Group messages and automatic catalog publication have separate release checks.

## 2026-12-30 — Branch display counts and replenishment

A manager reviewing a branch can now download the count for a chosen day and brand. One worksheet keeps every model, including those counted at zero. A second shows which serials the team checked. Saving a correction leaves the earlier version available.

Managers can also review models missing from a display that may be available centrally. These suggestions stay outside the count. The initial release kept requests disabled while the team checked dispatch and receiving records. Tests in an isolated environment covered competing serials, partial deliveries, cancellation and a request fulfilled by multiple documents. We also checked downloads and interactions on phone and desktop layouts in light and dark modes.

## 2026-12-30 — Matching products across sales channels

Two listings can look different yet share the same product code after spacing and punctuation are standardized. The update checks for that conflict before sharing inventory and again when confirming the seller response. Tests covered duplicate references, unconfirmed allocations and unavailable seller data. Operators can now distinguish an unreadable catalog from a successful check that found a mismatch. Automatic publishing still requires confirmation from both channels.

## 2026-12-29 — Checking delayed price changes

When a seller does not confirm a price change, a later check can compare the entire request with a fresh source report and the seller catalog. If every disabled listing matches, a second read verifies the result. The check sends no updates. In tests, a new reservation, a changed product reference or a partial result kept the request on hold. The live batch still shows the previous prices.

## 2026-12-29 — Following up on an unconfirmed price update

The price workflow now records the response category and checks a fresh report before a reviewed retry. It only repeats the same absolute prices on listings that are still disabled. Tests covered changed prices, duplicate requests and missing acknowledgements. A live provider rejection left the affected queue on hold. The seller catalog still showed the previous prices.

## 2026-12-29 — Correcting an empty listing without changing its price

A seller catalog can label an item as available even when the quantity is zero and it is absent from the in-stock list. Staff can now correct that label after checking both views and open sales. The change leaves prices, quantities and order reservations untouched.

A live single-item check and the follow-up batch both passed independent readback. We also tested a reservation arriving before confirmation, conflicting identifiers and duplicate submissions. Automatic stock publishing remains on hold.

## 2026-12-29 — Keeping the sales record and the seller listing in sync

The price check now recognizes items already sold when reviewing older reservations. It also keeps the last inventory receipt separate from the seller’s current listing. Staff can review a discrepancy without rewriting the original record.

We tested returns, conflicting serials and reservations arriving during an update. The next scheduled price batch passed an independent check in the seller catalog. Availability stayed unchanged. Inventory publishing remains on hold.

## 2026-12-29 — Price updates for items already on sale

The service now checks a reviewed group of active and unavailable products every half hour. It updates the price alone and checks the seller’s catalog again. If a sale changes availability or a reservation cannot be matched, the affected listing waits for review.

We verified a single active listing and the next scheduled batch against the live seller catalog. Every submitted price matched. Availability stayed unchanged. Automatic inventory publishing remains on hold.

## 2026-12-29 — Updating prices while listings stay off sale

The store can prepare a new price for an unavailable item without putting it back on sale. Every half hour, the service checks reviewed listings against current prices and the seller’s records. If a reservation appears or the seller’s stock views disagree, the listing waits for review.

We tested mismatched identifiers, missing balances and a reservation arriving during an update. The first scheduled batch passed a second check against the live catalog. All submitted prices matched and availability stayed unchanged. Automatic stock updates remain on hold.

## 2026-12-29 — Checking marketplace updates against seller records

Staff can now distinguish the time of an inventory report from the last seller confirmation. The panel explains when an update is on hold. A shared spreadsheet can no longer override availability across stores.

The office reporting update is installed. We tested duplicate references, reserved units, incomplete reports, stale prices and delayed receipts with sample data. We also checked the panel on mobile and desktop in both themes and verified that the live service rejects guest requests. Two consecutive reports arrived half an hour apart. A price trial and the next scheduled update each changed one unavailable item. We read both listings back from the seller and confirmed the new prices and unchanged availability. The first release covered those two listings. Inventory publishing remains on hold.

## 2026-12-29 — Finding a watch by location

Sales advisers can open a product’s stock count to see where units are available. Selecting a location loads its serials. If stock changes between those steps, the app asks for a refresh so the two views stay consistent. Customers still see availability without internal counts or serials.

We tested the catalog, search and product views in both themes at four screen widths using sample data. Access tests covered inactive accounts, restricted locations and stale reports. The release is live. We verified delivery of the updated interface and confirmed that the live service denies guest access to location details.

## 2026-12-29 — Reviewing similar watch references before choosing a model

A local prototype lets Persian-speaking staff review a suggested search, compare similar model references and keep an editable note. Staff choose a match before a reference enters the note. This helps keep a nearby model number from becoming an accidental selection. Typing remains available throughout.

Browser checks used simulated transcripts and a sample catalog at three screen widths. They covered cancellation, look-alike codes and a return to typing. The prototype cannot place an order. Live speech recognition and rollout remain pending.

## 2026-12-29 — Tracing inventory differences

A new read-only comparison shows when a seller upload replaced stock with zero after an earlier update. It compares current listings with historical files and reports totals without exposing customer records or changing the shop. Tests covered invalid quantities, duplicate identifiers, currency conversion and missing prices. The comparison also ran against seller exports. It leaves reservation status unknown when the export omits it. Automatic publishing remains pending.

## 2026-12-29 — Guided office installation

The installer checks which computer is running it before making changes. On the management desktop it opens the sign-in prompt for the accounting computer. On the intended host it checks the installed version and the time until the next report. A simulated installation covered the wrong host, repeat attempts and rollback. Office installation and live seller updates remain pending.

## 2026-12-29 — Separating a past receipt from current availability

A seller can accept an update and then sell the item. The proposed import checks how recently the seller observed the listing and whether reservations or pending orders affect it. An interrupted refresh blocks publication until a fresh, valid report arrives. Local tests covered conflicting reports, incomplete input and simultaneous reads. Live receipt checks confirmed past submissions. Connecting the current seller feed and testing a live update are still pending.

## 2026-12-29 — Checking availability against the seller’s own list

A seller marked some items in stock even when the quantity was zero. The proposed update compares the full catalog with the seller’s in-stock list, checks the quantity and holds inconsistent listings for review. A read-only comparison confirmed the difference on live data. Tests covered duplicate identifiers, changed prices, reservation conflicts and a missing response. The check did not publish changes to either sales channel.

We also packaged a reversible update for the office reporting tool. A simulated installation verified that the update stops when a report is running, preserves existing settings and restores the previous version on rollback. Installation on the office host and end-to-end verification remain pending.

## 2026-12-28 — Checking marketplace listings before publication

The proposed update checks each listing against the approved stock and price source. It keeps uncertain matches out of the update and lets staff distinguish a pending request from a change confirmed by the seller. A price check on an unavailable item leaves the listing unavailable.

The review also checks both sales channels before assigning a unit. A missing reservation record or a pending order holds the listing for review.

We tested duplicate requests, reservations, currency conversion and delayed confirmations with sample data and simulated seller responses. We also checked the review screen on phones and desktops in both themes. The updated receiver accepted an existing report during the rollout. A read-only check on the server confirmed that incomplete stock evidence kept both channels on hold.

The proposed price workflow can update a disabled listing after a confirmed trial while keeping the item unavailable. Tests with simulated sellers also covered missing reservation details and orders placed during an update. A separate test followed two signed sample reports through receipt and storage. If a listing shows stock while sales are restricted, the proposed workflow holds it for review. Automatic publication still awaits a live trial and confirmation from each seller.

## 2026-12-28 — Finding a sale across the team

Sales advisors can switch between one colleague and the whole team. Searching for an advisor narrows the choices. Selecting everyone clears the search and keeps the selected dates. Advisors can review a colleague’s sale, while editing and downloads stay with the assigned advisor and authorized managers.

The notification center lets people register the current browser again and check when it last displayed an alert. Reports distinguish historical prices from current prices and explain when the customer report contains no outgoing cheques.

We tested the filters and access rules with sample orders, including held and archived records. We checked both themes on mobile and desktop and simulated a registration failure and retry. The browser test did not send a live notification.

### Backup progress on slower connections

A busy server can now wait for capacity before starting a backup. If a transfer loses its confirmation, the server checks the existing archive before offering it again. This avoids rebuilding a large file after a brief interruption.

Tests with sample archives covered dropped connections, an unavailable drive, mismatched files and retention of earlier complete copies. The updated receiver still needs installation and an end-to-end check on the destination device.

## 2026-12-27 — Previewing a partner catalog and following up on documents

Managers can now see a sample of the products a partner will receive before granting access. They choose the brands, locations and fields, then review the request limits and expiry date. A partner can see whether an item is available. Stock counts, serial numbers and location names stay private.

The inbox groups messages by topic and counts only unread items. Authorized managers can open a cheque reminder to see the records for that date. Incoming and outgoing cheques have separate views, with totals by currency. The reminder prompts a status check and makes no assumption about settlement.

We tested access limits, revocation, unread counts and repeat reminders with sample records. We checked the interface on mobile and desktop in light and dark modes. On the live site we verified the catalog preview without issuing a key, rendered the document views and confirmed that protected pages rejected unauthenticated requests.

## 2026-12-27 — From catalog availability to a confirmed sale

A customer checking a watch now sees the same availability in search, the brand catalog and the product page. When the source cannot confirm a match, the catalog shows an unknown status. Only authorized staff see unit and serial counts. Managers can check when the shelf valuation was calculated and which products lack a price.

During stock counts, locations with available watches come first. Boxes and bags have their own icon and section, separate from watch brands.

The sales dashboard opens posted invoices. A typed invoice number stays provisional until the buyer, items and serials agree. Authorized reviewers can confirm a customer relationship without changing an order. Conflicting serials remain open for review.

We tested duplicate submissions, conflicting assignments and transaction rollback with sample records. On the live site we checked guest access, catalog results and the compact home page footer on mobile and desktop in both themes.

## 2026-12-27 — Following a watch from distribution to warranty

A shop that received a watch for distribution may be different from the retailer on the buyer’s receipt. Reviewers can now see which source supplied each name. A dated history brings together the available watch records, registration, phone confirmation and review outcome. Missing seller details stay unconfirmed.

Buyers can browse the brand directory and read the warranty guide before opening an account. Each guide starts with a short preview and expands in place. A pearl and champagne palette complements the dark navy theme.

We checked the public pages on phones and desktops in both themes. Tests with sample records covered store assignments, mismatched serial numbers, canceled orders, returns and separation between customer and staff views.

## 2026-12-27 — A clearer start for watch buyers

The home screen puts the catalog, warranty and account within one tap. Navy surfaces and gold accents carry through the customer and staff views. The dial turns around the stationary logo once a minute. Tap or use the keyboard to pause it. The dial stays still when the device requests reduced motion.

The release includes warranty registration and tracking. We checked both forms on the live site and tested the home screen in light and dark themes at phone and desktop widths. The checks included pausing, resuming and reduced motion. Verification codes and the full approval workflow were tested with simulated messages and sample records.

## 2026-12-27 — Warranty registration and review

Buyers can register a watch, confirm their phone number and check coverage dates. A sales advisor can find the request using a receipt or serial number. An administrator can also review the queue.

The reviewer checks the sale and the product terms before activation. For older purchases, the review includes the physical warranty card. A final preview shows the coverage period and the dates the buyer will see.

Tests used simulated messages and sample records. They covered mobile and desktop layouts in two themes, separation between buyers and two reviewers trying to activate the same watch at once.

## 2026-12-27 — Find a sale from a serial number

Staff can look up a sale by customer, product, reference or serial number. The register keeps the date, buyer, amount and document status together. Date and status filters open on demand.

Each invoice brings the items, prices and related returns into one view. A search within a long invoice helps staff locate a single watch while keeping the original invoice total visible. Separate buttons open the customer's history and the specific accounting entry. Returns without a reliable match stay available for review.

Tests covered long invoices, mismatched customers and serials, restricted access and navigation on mobile and desktop in light and dark themes.

## 2026-12-27 — A simpler account for online and in-store customers

Customers can see their ordering status, find purchases and open shared files in one place. The account screen shows the actions available to each customer. Signing in at checkout keeps orders tied to the buyer. Shared devices show a generic alert and open the signed-in inbox for details.

For authorized staff, a customer record now shows the name once. Statements group lines by voucher and keep each line available for review. Staff can follow a cheque to its document and check a return against the original sale.

We tested switching customer accounts, access to downloads, notification recipients and statement totals with synthetic records. Layout checks covered phone and desktop widths in light and dark themes.

## 2026-12-26 — Recognizable product names and quicker reporting

Staff can look up an item by the name shoppers see on the website. A unique order-code match brings that name into stock counts, invoice lines and return reviews. If a match is uncertain, the original label stays in place. A name change leaves an existing count intact.

The dashboard waits until a panel opens before requesting its details. For example, the file dialog fetches its list of recipients when opened and clears the selection on close. Within reports, a tap on a button updates the current view without reloading the whole page. Each request still checks access. Stock counters can search within their assigned inventory as they type.

Browser checks covered mobile and desktop layouts, keyboard controls, report navigation and stock counting. Tests also covered ambiguous matches, restricted access and saved counts after a product rename.

## 2026-12-26 — Find a tool, a customer or an item

Four shortcuts cover the most common tasks for each sales role. Staff can search in Persian for a tool, jump straight to a report or open the app statistics to compare products and brands. A date shortcut uses the Tehran calendar day even when the device is set to another time zone.

A manager can now open a customer profile, expand a recent invoice and see which lines had returns. The profile separates incoming and outgoing cheques and keeps account activity alongside the documents. A product search opens one view of prices by unit, effective dates, stock by location and serials. The external catalog still shows availability without exposing quantities or locations.

Mobile and desktop browser checks used sample records. Tests covered keyboard navigation, date changes, restricted access and the links between a sale and a return.

## 2026-12-26 — From a customer question to the original sale

When a customer asks about a return, a manager can find the sale by name, open the invoice and follow a line to its recorded returns. The customer and document remain visible while the manager checks the item and its serial. The list shows the amount and date first. Internal identifiers sit under details.

The dashboard groups everyday actions by role. Advisors can see their progress during a stock count. Managers can filter for available items missing a price, check when a price took effect and search by Persian calendar dates. The partner catalog keeps its existing privacy boundaries.

Checks covered mobile and desktop layouts, both color schemes, date entry, calendar selection, linked documents, access restrictions and counting with sample products.

## 2026-12-26 — Helping a partner connect its storefront

Sales advisors can download a Persian integration guide directly from their dashboard. It walks a developer through a first request, a sample response and the steps for keeping a catalog consistent across pages. It also explains what to do when a price is missing or a refresh stops halfway.

A partner with availability access can tell whether an item is in stock. Each item and unit appears once, even when several locations carry it. The feed keeps exact counts and location details private. Managers can limit a feed to available items or withhold availability altogether. Tests covered duplicate listings across pages, access boundaries and positive, zero and negative balances.

## 2026-12-26 — Checking a sale against the original invoice

A manager can open a sales invoice, follow its lines to a product code and see the recorded serial when one exists. Returns remain separate. The report distinguishes documents with a posted sale from those without a confirmed posting. Earlier app orders stay intact.

The stock view shows the date of a list price alongside the last recorded sale. When a list price is missing, staff can see the gap. A past sale cannot set the price offered to a partner.

The reporting pages are live. Checks covered a signed delivery, opening each report and keeping financial records out of the advisor view. A repeat delivery within the same interval left the previous report intact. A suspended account also loses access on its next authenticated request.

## 2026-12-26 — Counting consignment stock and sharing a product catalog

A sales advisor checking a display can choose a location, open a brand and work through the list one item at a time. An advisor can enlarge a product photo, check the reference and record the serial seen on the item. A single tap confirms the expected quantity. When the count differs, the advisor can enter the actual number or mark the item missing. A filter brings discrepancies back into view without changing the store’s stock records.

Each refresh checks newly published products for a unique order code. Duplicate codes stay open for review. Managers can give a partner a limited product feed and decide which locations, brands and fields it includes. Each recipient has a separate request allowance and expiry date.

Local tests covered mobile and desktop counting, conflicting edits, product matching and access boundaries between recipients. The counting view is available to active advisors. Access to an external catalog still requires a manager to choose the products and issue a key.

## 2026-12-26 — Private access for office support

Support staff can reach an office desktop from approved devices without exposing a new public service. A Mac shortcut checks that it has reached the expected computer before opening the sign-in screen. It stops if the computer’s identity changes.

Testing covered the private connection from one Mac and rejection of an unexpected certificate. A second Mac and an off-site sign-in still need an end-to-end check.

## 2026-12-21 — Duplicate checks in channel previews

Staff can now review proposed updates offline. The preview flags duplicate model codes even when letter case differs, while keeping each seller account separate. Synthetic checks covered duplicate detection, account boundaries and the handling of identifiers. No storefront changes were sent during verification.

## 2026-12-21 — Channel comparison preview

The review build compares current catalog prices and available stock with the last confirmed channel values. It separates uncertain matches so staff can review them before a sales update. Synthetic checks covered reserved items, duplicate matches and missing prices. The preview does not send changes to a storefront.

## 2026-12-14 — Brand-level invoicing and warranty review

A single order can span several brand invoices. Staff can now save each reference independently while preserving one order total. This removes a manual handoff between advisors and helps reviewers find the correct reference for a serial number. Historic references without a known brand are left for explicit confirmation.

Synthetic order tests covered independent updates, simultaneous edits and recovery from an interrupted save. Mobile and desktop checks covered the advisor, accounting and administrator workflows. A sample warranty request stayed pending through invoice changes.

## 2026-11-17 — Consultant order export source alignment

The existing advisor order-export fix was already active on the app, but it had not reached the default source branch. The source now preserves workbook access for orders visible in the staff dashboard across future releases, while customer ownership checks remain in place. Nine isolated export scenarios passed, including workbook content and denied cross-account access. This update did not change the live app; a signed-in consultant download remains to be checked on a real order. No customer workbook is included here.

## 2026-11-12 — Lower homepage presentation

The lower homepage no longer repeats an agency invitation between the brand catalogue and the company videos. Four existing video destinations are grouped into readable cards. The first label now matches its destination, and the agency introduction is shorter and more direct. The existing form uses two columns on desktop and one on mobile. Empty social links are hidden while the footer's working credit and trust links remain.

Live checks at mobile and desktop widths in light and dark preferences confirmed the video and form layouts, price cards, zero horizontal overflow and no JavaScript errors. Brand selection, carousel movement and file selection responded without submitting the form. The shop, product and account entry still loaded after the update. The form submission and authenticated account panel were not exercised.

## 2026-11-12 — Company hero, catalogue prices and account entry

The homepage now introduces JewelTime with its own logo and the slogan «زمان جواهر است», while the Tornado red-car campaign remains in a separate brand feature. Brand carousels show current public catalogue prices, or an inquiry label where no price is available. The shop brand directory, gender links on brand archives, single product presentation and account entry were refined. The old blank login route now opens the existing account form.

Subsequent visual checks led to a complete desktop grid for the ten shop logos, a one-row desktop header and a contained product specifications widget at intermediate widths. These changes use the existing catalogue and commerce controls.

Live checks covered the homepage, shop, Tornado archive, a product and account entry at desktop and mobile widths in light and dark preferences. The product layout was also checked at 1100 px. Prices, page headings, brand links, gallery selection, carousel movement, mobile navigation and password visibility were checked. A transient mobile product layout shift settled without horizontal overflow, and the later intermediate-width specification overflow was fixed and rechecked. Authenticated account pages were not tested, and no purchase, message or login was submitted.

## 2026-11-12 — Official brand campaigns and model browsing

The corporate watch storefront now shows official brand campaign imagery and logos, with Tornado's red-car watch banner on the homepage and its brand page. Selecting a brand reveals its available women's and men's watch models in manual carousels. The presentation uses current public catalogue data, so missing categories do not become invented products. Shop, brand and contact pages also share a cleaner visual treatment.

Live checks covered the homepage, Tornado archive, shop and contact pages at mobile and desktop widths in light and dark browser preferences. The checks confirmed loaded banners, brand selection, both gender rows where present, carousel movement, mobile navigation, search focus, one page heading and no horizontal overflow. No purchase or inquiry was created. Suitable official banners were not verified for every brand, so those tabs continue with logos and available models.

## 2026-11-11 — Corporate multi-brand storefront

The public WooCommerce homepage previously centered a single watch and shopping message. It now introduces JewelTime as a company with multiple watch brands, gives each of ten brand pages a clear entry point, and makes the catalogue and representation form easier to find. Navy and gold follow the existing site identity, while product photography stays in the catalogue section.

The live homepage was inspected at mobile and desktop widths in light and dark browser preferences. The brand links, navigation, search focus, form presence, Persian file-selection text and horizontal overflow were checked. No purchase or inquiry was created. This storefront is separate from the operations app described in the other updates.

## 2026-11-11 — Consistent brand labels across catalog workflows

Some imported watches carried an order code but no brand, leaving operational spreadsheets incomplete. The export flow now fills a missing brand only when the code prefix has one verified meaning. The import flow assigns an eligible watch's existing brand and category terms without replacing a conflicting explicit value. A dry-run-first, recoverable repair handled one previously published item.

Focused export and import checks passed. A live read-only export-row check and a public desktop product-page check showed the expected brand. Authenticated file download and mobile or alternate-theme visual states remain outside the completed checks.

## 2026-10-08 — Private management report access

- Restricted the JewelTime management assistant's menu, workbook intake, generated spreadsheets and competitor reports to private chats with explicitly allowlisted numeric Telegram identities.
- Removed username-based trust and silent-leak paths for unknown users and group chats.
- Added regression coverage for every configured administrator, unknown identities, username spoofing and group-chat denial; verified spreadsheet generation without sending live messages.

## 2026-10-01 — Readable price filters

- Group catalogue price-range amounts in threes while users type and accept Persian and Arabic digits.
- Send clean numeric values to the product filter and refresh the app's static-asset version.
- Verify amount parsing, source syntax and live asset delivery.

## 2026-10-02 — Marketplace availability contract

Corrected external stock synchronization to publish only available/unavailable values. Regression checks cover spreadsheet precedence, large batches, absolute stock writes, currency preservation and confirmed checkpoints. Provider price restrictions remain visible instead of being reported as successful changes. No production data or credentials are included in this showcase.

## 2026-10-03 — Marketplace price units

Corrected a tenfold price mismatch by converting the app's internal Rial amounts to Toman at the relevant marketplace boundary. Confirmed checkpoints retain the internal currency; previously queued work preserves its original units. Missing prices are skipped explicitly, and availability remains binary. Regression coverage includes complete batches, conversion, confirmation, operator access and private-request cache exclusions.

Live provider tracking confirmed every submitted valid price and availability operation after the correction. Missing-price rows remain explicitly incomplete. The earlier permission-only interpretation was superseded by this verified unit fix.
