# MB-330 complete study topic list

_Follows Microsoft's MB-330 skills outline as of October 21, 2026. The same checklist is built into the ops console under **Exam topics** (`ops-console/index.html#topics`), where ticks are saved with your progress._

## How to use this list

This list follows Microsoft's official MB-330 skills outline (skills measured as of October 21, 2026), with every bullet broken down into the concepts, setup steps and terms you need to explain in your own words. You pass with 700 out of 1000. Tick a box when you can explain the topic without notes and have done it once in a demo environment.

| Area | Exam weight | Study priority |
|---|---|---|
| 1. Product information management | 25–30% | Highest |
| 2. Inventory and asset management | 20–25% | High |
| 4. Warehouse and transportation management | 20–25% | High |
| 3. Supply chain processes (procurement, landed cost, sales) | 15–20% | Medium |
| 5. Master planning | 10–15% | Medium |

The exam is scenario-based: most questions describe a business requirement and ask which setup, parameter or form meets it. For each topic, know three things: what it is for, where it is configured, and which setting changes the behaviour.

## 1. Product information management (25–30%)

This is the biggest area and the foundation for everything else: every item's behaviour in purchasing, inventory, warehouse and costing comes from how the product and its groups are set up.

### 1.1 Create and manage products

- [ ] **Products vs released products**
  - Shared product (company-independent, created in Product information management) vs released product (company-specific, holds the financial and logistics settings).
  - Product subtype: Product vs Product master. Product type: Item vs Service.
  - Releasing one product to several legal entities with Release products.
- [ ] **Product masters and variants**
  - Product dimension group decides which variant dimensions exist (Configuration, Size, Colour, Style, Version).
  - Configuration technology: Predefined variant vs Dimension-based vs Constraint-based (know when each fits).
  - Generating variants from the Variant suggestions form; releasing variants.
  - Product master and variant naming, and how variants inherit settings from the master.
- [ ] **Product templates**
  - Creating a template from an existing released product (personal vs shared templates).
  - Applying a template when creating a new product to default groups and settings.
- [ ] **Bills of materials (BOMs) and BOM versions**
  - BOM header, BOM lines, line types (Item, Phantom, Pegged supply, Vendor).
  - BOM versions: from/to dates, from quantity, approval and activation, site-specific vs global versions.
  - BOM designer; BOM approval workflow; Where-used inquiry.
  - Phantom items and how they explode into the parent BOM.
- [ ] **Category hierarchies**
  - Hierarchy types and roles: procurement, sales, retail, commodity code, cost groups.
  - Building a hierarchy, assigning products to categories, inheriting attributes from categories.
- [ ] **Product lifecycle states**
  - Creating states (e.g. Design, Active, Phase-out, Obsolete) and the "Is active for planning" flag.
  - Rules per state that block or warn on processes (sales orders, purchase orders, production).
  - Assigning a state to a product or variant and changing it over time.
- [ ] **Product attributes**
  - Attribute types (text, integer, decimal, boolean, date/time) and allowed values.
  - Attribute groups; attaching attributes through category hierarchies; setting values on products.

### 1.2 Configure prerequisites for products

- [ ] **Inventory dimensions** — the three dimension groups
  - **Product dimension group**: Configuration, Size, Colour, Style, Version (what defines a variant).
  - **Storage dimension group**: Site, Warehouse, Location, Inventory status, License plate. "Use warehouse management processes" flag and what it requires (Location, Inventory status, License plate become mandatory).
  - **Tracking dimension group**: Batch number, Serial number, Owner. Settings: Active, Active in sales process, Physical inventory, Financial inventory, Coverage plan by dimension, Primary stocking, Blank receipt/issue allowed.
  - Know which dimensions can be financially tracked and what that does to costing.
- [ ] **Item model groups**
  - Inventory model: FIFO, LIFO, LIFO date, Weighted average, Weighted average date, Standard cost, Moving average.
  - Stocked product flag (unchecked = non-inventory/service style items).
  - Physical and financial negative inventory; post physical and financial inventory.
  - Receiving/registration requirements, quarantine management, include physical value, fixed receipt price.
  - Ledger integration settings.
- [ ] **Reservation hierarchies**
  - Default hierarchy for warehouse management items; dimensions above and below Location.
  - Batch-above-location vs batch-below-location and why it matters for picking.
  - Allow reservation on demand order.
- [ ] **Unit sequence groups**
  - Unit sequence order (e.g. ea → box → pallet) used by warehouse work and license plates.
  - Default units for purchase, transfer, production, sales and how units roll up.

### 1.3 Configure additional product details

- [ ] **Bar codes and GTIN codes**
  - Bar code setup (EAN-13, Code 128, etc.), bar code masks, assigning a bar code per item/variant/unit.
  - GTIN codes per item, variant and unit; their use in warehouse scanning and GS1 labels.
- [ ] **Unit conversions**
  - Standard (global) vs intra-class vs inter-class conversions; product-specific conversions.
  - Rounding and factor/numerator/denominator.
- [ ] **Default order settings**
  - Default order settings vs site-specific order settings for purchase, inventory and sales.
  - Minimum, maximum, standard and multiple quantities; lead time; stopped flag; default site/warehouse.
- [ ] **Product filter codes**
  - Up to 10 filter codes and filter groups on released products.
  - Using them in location directives, work templates and wave templates to route specific items.

### 1.4 Manage inventory pricing and costing

- [ ] **Costing versions**
  - Costing version types: Standard cost vs Planned cost; fallback principles.
  - Blocking pending prices / blocking activation; activating pending prices and what posts on activation (revaluation).
  - Cost groups, costing sheets, BOM calculation to roll up costs.
- [ ] **Price groups**
  - Customer and vendor price groups used to select trade agreements.
- [ ] **Standard cost items**
  - Entering pending item cost, activating it, revaluation of on-hand.
  - Standard cost conversion from another inventory model.
  - Variance types (purchase price variance, production variances).
- [ ] **Trade agreements**
  - Default prices on the released product vs trade agreements.
  - Trade agreement journals: price (sales/purchase), line discount, multiline discount, total discount.
  - Relations: Table / Group / All for both item and account; activation parameters on AR/AP parameters.
  - "Find next" logic and quantity breaks; posting a journal to activate prices.

## 2. Inventory and asset management (20–25%)

This area mixes day-to-day inventory transactions, quality control and the full Asset management module, which many candidates underestimate.

### 2.1 Manage and process inventory activities

- [ ] **Inventory journals** — know each type, when to use it and what it posts
  - Journal names and setup (Inventory management > Setup > Journal names), voucher series, detail level.
  - **Movement journal**: adjust quantity with a manually chosen offset ledger account.
  - **Inventory adjustment journal**: adjust quantity using the default inventory posting profile accounts.
  - **Transfer journal**: move stock between dimensions (site, warehouse, batch, status) in one step.
  - **BOM journal**: report a BOM item as finished and consume its components (without production orders).
  - **Item arrival journal**: register receipts, often created from the Arrival overview; link to quarantine.
  - **Counting journal**: create lines by on-hand or by counting group, enter counted quantities, post differences; counting groups and counting policies.
  - **Tag counting journal**.
- [ ] **Transfer orders**
  - Transfer order lifecycle: Created → Shipped → Received; in-transit warehouse.
  - Ship and receive (with and without warehouse management); partial shipments; transfer order journals.
  - Transfer order parameters, automatic ship-and-receive, and freight/charges on transfers.
- [ ] **Inventory closing and adjustment**
  - Why closing is required (settle issues against receipts for FIFO/LIFO/weighted average).
  - Running closing vs recalculation; cancelling a closing; closing and adjustment frequency.
  - Manual adjustments of on-hand and of transactions; marking (inventory marking) and how it overrides the model.
  - Effect of "Include physical value" on closing.
- [ ] **Inventory blocking**
  - Manual blocking (Inventory blocking form) vs automatic blocking (quality orders, inventory status).
  - Expected receipts option; removing a block.
  - Blocking inventory statuses (e.g. Damaged) in warehouse management.
- [ ] **Batch disposition codes**
  - Disposition codes and their rules (e.g. allow sales, allow picking, allow master planning).
  - Batch attributes, shelf life / best before / expiration dates, FEFO.
- [ ] **Inventory reports and ABC classification**
  - ABC classification by value, contribution margin, revenue or carrying cost; category percentages.
  - Inventory value reports (setup and running), on-hand list, Inventory aging, Physical inventory by dimension.

### 2.2 Manage quality

- [ ] **Nonconformances**
  - Problem types, nonconformance types (customer, vendor, internal, production, service request).
  - Approving nonconformances, corrective actions, diagnostic types, operations, related charges.
  - Creating a nonconformance from a quality order or from an item.
- [ ] **Quality associations**
  - Reference types (purchase, sales, production, inventory, route operation) and execution points (before/after).
  - Event blocking and processing (e.g. block invoicing until a quality order passes).
  - Acceptable quality level (AQL) and item sampling; quality groups.
- [ ] **Quality control components**
  - Test instruments, tests, test variables and outcomes, test groups, item sampling plans, quality groups.
  - Quality management parameters; enabling quality management processes.
- [ ] **Quality orders**
  - Creating manually vs automatically from associations.
  - Validating results, pass/fail, and what happens to inventory status and blocking.
- [ ] **Quarantine orders**
  - Quarantine management on the item model group; quarantine warehouse.
  - Start, report as finished, and end a quarantine order; scrapping from quarantine.
  - Difference between quarantine orders and quality orders, and when each is used.

### 2.3 Configure asset management

- [ ] **Assets and asset types**
  - Asset types (with default maintenance plans, counters, fault types), manufacturers and models.
  - Asset hierarchy (parent/child) and assets on functional locations.
  - Asset attributes, documents, counters (e.g. running hours) and asset statuses.
- [ ] **Asset lifecycle models and states**
  - Lifecycle states (e.g. Created, Active, Under repair, Retired) and their flags (allow work orders, allow requests, etc.).
  - Lifecycle models assigned to asset types or functional locations.
- [ ] **Work orders**
  - Work order types (corrective, preventive), job types, job variants, job trades.
  - Creating work orders manually, from maintenance requests, or from maintenance schedules.
  - Work order lifecycle states and models; workers and worker groups.
- [ ] **Work order settings**
  - Asset management parameters: work order number sequences, scheduling, default lifecycle, cost settings.
  - Fault symptoms, areas, types, causes and remedies.
- [ ] **Preventive vs reactive maintenance**
  - Preventive: maintenance plans run on time or counters; maintenance schedule.
  - Reactive: maintenance requests converted to work orders.
- [ ] **Capacity for work orders**
  - Viewing capacity load of workers and worker groups; resource capacity calendars.
- [ ] **Asset loans**
  - Loaning assets/equipment, loan agreements and return tracking.

### 2.4 Implement asset management

- [ ] **Maintenance plans**
  - Time-based vs counter-based plans; plan lines with intervals and job types.
  - Maintenance schedule: Run the maintenance schedule, create work orders from schedule lines; maintenance rounds.
- [ ] **Functional locations**
  - Functional location types and hierarchy; installing and removing assets on a location.
  - Lifecycle states on functional locations.
- [ ] **Maintenance requests**
  - Request types, lifecycle states, creating work orders from requests.
- [ ] **Work order consumption**
  - Registering hours, items and expenses on a work order journal; posting and costs on projects.
  - Item forecasts and expense forecasts on jobs.
- [ ] **Work order scheduling**
  - Scheduling work orders to workers or groups; dispatching; Gantt view; rescheduling and unscheduling.

## 3. Supply chain processes (15–20%)

This area covers the buy side (procurement and landed cost) and the sell side (sales and marketing). Know each document's lifecycle and which parameter controls it.

### 3.1 Implement procurement and sourcing

- [ ] **Vendors**
  - Vendor groups, posting profiles, terms of payment, delivery terms and modes, vendor hold (Invoice, All, Payment, Requisition).
  - Vendor onboarding (prospective vendor registration) and vendor categories.
- [ ] **Purchase requisitions**
  - Requisition purpose (Consumption vs Replenishment), requisition workflow and review/approval.
  - Purchasing policies and the requisition rules (catalog, category access, replenishment control, re-approval).
  - Release approved requisitions to purchase orders; consolidation opportunities.
- [ ] **Requests for quotation (RFQs)**
  - RFQ case, sending to vendors, entering replies (manual or vendor collaboration), comparing and accepting.
  - Solicitation types, scoring methods, amendments; accepting creates a PO or purchase agreement.
- [ ] **Purchase orders**
  - PO types (Purchase order, Journal, Returned order) and statuses (Approval status vs Document status).
  - Change management on POs and the approval workflow; confirmations.
  - Order lifecycle: Confirm → Product receipt → Invoice; charges; mode of delivery.
- [ ] **Purchase agreements and vendor rebates**
  - Agreement classifications, commitment types (product quantity, product value, category value, value).
  - Releasing POs from agreements; validity dates.
  - Vendor rebates (rebate management): deals, deal lines, provisions, processing and claiming.
- [ ] **Consignment inventory**
  - Owner tracking dimension; vendor as owner; consignment replenishment orders.
  - Ownership change journal and when the vendor is paid; inbound consignment flow.
- [ ] **Over and under deliveries and delivery schedules**
  - Over/under delivery percentages on the item and on the line; parameter to accept them.
  - Delivery schedules on PO lines (multiple dates for one line).
- [ ] **Procurement categories, charge codes, purchasing policies**
  - Procurement category hierarchy, category policies, vendors per category.
  - Charge codes (auto charges on header/line, item/group/all, distribution).
  - Purchasing policies by organization and rule types.
- [ ] **Vendor collaboration**
  - Vendor collaboration portal: confirming/rejecting POs, consignment views, RFQ replies.
  - Vendor collaboration users and security roles; collaboration activation per vendor (Active auto-confirm vs needing approval).
- [ ] **Vendor returns**
  - Return orders to vendors (PO type Returned order), return item numbers, credit notes.
- [ ] **Registration and product receipt**
  - Arrival overview, registering received items, posting product receipts, partial receipts.
  - Three-way matching basics (PO, product receipt, invoice).
- [ ] **Procurement workflows**
  - PO workflow and purchase requisition workflow configuration (approvals, conditions, escalation).

### 3.2 Implement landed cost

- [ ] **Parameters and voyage statuses**
  - Landed cost parameters, number sequences, in-transit warehouse setup.
  - Voyage statuses and their meaning (e.g. Shipped, In transit, Arrived at port, Received at warehouse).
- [ ] **Voyages**
  - Voyage → shipping container → folio hierarchy.
  - Adding PO lines or transfer order lines to a voyage; goods-in-transit orders.
- [ ] **Cost estimations and tracking**
  - Estimated costs vs actual costs and apportionment methods (quantity, amount, weight, volume, measurement).
  - Tracking control center; over/under tolerance setup; journey templates (legs, statuses, dates).
- [ ] **Cost type codes and auto costs**
  - Cost types and how they post; auto costs (automatic charges on voyages by vendor, mode, port).
- [ ] **Track inbound voyages and containers**
  - Tracking containers through journey legs; updating statuses; receiving at destination; landed cost workspace.

### 3.3 Implement common sales and marketing features

- [ ] **Customers**
  - Customer groups, posting profiles, credit limits, customer hold, terms of payment and delivery.
  - Global address book (party records shared across entities).
- [ ] **Sales agreements**
  - Commitment types; releasing sales orders from an agreement; agreement validity and fulfillment tracking.
- [ ] **Sales quotations**
  - Prospects vs customers, quotation templates, sending, confirming to sales order, lost/cancelled reasons.
- [ ] **Sales orders**
  - Order types (Sales order, Journal, Returned order, Subscription), statuses, holds.
  - Confirm → Picking list / release to warehouse → Packing slip → Invoice.
- [ ] **Reservations**
  - Reservation options: Manual, Automatic, Explosion; reserving from the sales line; reservation hierarchies.
- [ ] **Sales returns**
  - Return material authorization (RMA): return reason codes, disposition codes (credit, replace, scrap, return to customer).
  - Return arrival, return order and replacement order.
- [ ] **Sales groups and commissions**
  - Sales groups, commission sales rep groups, commission calculation (by customer, item, sales rep), commission percentage on revenue or margin.
- [ ] **Intercompany orders**
  - Intercompany setup: trading relationships, endpoints, policies, value mapping.
  - Direct delivery vs indirect intercompany chains; what posts automatically in each company.
- [ ] **Customer rebates**
  - Rebate management deals for customers; provisions, accruals and posting credit notes.
- [ ] **Delivery schedules, ATP and CTP**
  - Delivery date control options: None, Sales lead time, ATP, ATP + Issue margin, CTP.
  - ATP time fence and backward/forward ATP; when CTP requires master planning.
  - Delivery schedules on sales lines.
- [ ] **Product bundles**
  - Bundle items (BOM-based), exploding a bundle on the sales line, pricing and invoicing of bundle components.

## 4. Warehouse and transportation management (20–25%)

Warehouse management (WMS) questions are the most configuration-heavy on the exam. Learn the outbound chain end to end: sales order → release to warehouse → wave → work (via work template) → put location (via location directive) → mobile app → load → shipment.

### 4.1 Configure warehouse management

- [ ] **Sites, warehouses and locations**
  - Site and warehouse setup; "Use warehouse management processes" on the warehouse; default receipt, issue, and inventory status.
  - Location formats (e.g. aisle-rack-shelf-bin), location profiles (license plate tracking, mixed items/batches, dimensions, cycle counting), location types (e.g. STAGE, FINAL SHIPPING, BULK), zones and zone groups.
  - Location setup wizard; warehouse management parameters (user location type, final shipping location type, staging location type).
- [ ] **Work policies and work breaks**
  - Work policies: when no work is created (e.g. inventory movement, production report as finished) for given locations/items.
  - Work breaks within work templates (split by quantity or line count) and work header breaks.
- [ ] **Location directives**
  - Work order types (Purchase orders, Sales orders, Transfer receipt/issue, Replenishment, Raw material picking, etc.) and work types (Pick, Put).
  - Directive header → lines (quantity ranges, unit, allow split) → actions (location query, strategy: Fixed location, Consolidate, Empty location with no incoming work, Round up to full LP, FEFO batch reservation, etc.).
  - Sequence numbers and the restrict-by query; multiple SKU; troubleshooting "no location found".
- [ ] **Wave, load and work templates**
  - Wave templates: process wave automatically on release, auto-release, wave methods (allocate wave, create work, replenishment, containerization, sort verification), wave steps.
  - Load templates: maximum weight/volume, equipment.
  - Work templates: work order type, query, lines (Pick/Put pairs), work class IDs, maximum work quantity, work header breaks.
- [ ] **Labels**
  - License plate labels, product labels, wave labels and their layouts (ZPL via document routing).
  - Document routing layouts and printers; GS1 application identifiers and label segments (SSCC).
- [ ] **Packing dimensions**
  - Physical dimensions per item and unit (weight, length, width, height); used for containerization and load building.
- [ ] **Inbound receiving process**
  - Purchase order receiving, license plate receiving (ASN), mixed license plate receiving, load item receiving.
  - Put-away work and inbound location directives; quality check at receipt.
- [ ] **Outbound shipment process**
  - Release to warehouse (automatic or manual), shipments, loads, waves, picking work, staging, loading.
  - Ship confirmation, outbound sorting, packing station.
- [ ] **Inventory status**
  - Creating statuses (Available, Damaged, Blocked) and the Inventory blocking flag.
  - Changing status via mobile app, inventory status change, quality orders.

### 4.2 Perform warehouse management processes

- [ ] **Replenishment**
  - Min/max replenishment, wave demand replenishment, load demand replenishment, zone threshold.
  - Replenishment templates, fixed locations, scheduling the replenishment batch job.
- [ ] **Inbound and outbound load planning workbenches**
  - Creating loads from open lines, assigning loads to shipments, releasing loads to warehouse.
- [ ] **Inventory movement via warehouse work**
  - Movement by mobile device (with/without template), movement by template, license plate moves.
- [ ] **Cycle counting**
  - Cycle count plans, cycle count thresholds (quantity, percentage), spot counting.
  - Cycle counting work, review and approval of differences, counting tolerance.
- [ ] **Inbound and outbound orders in the mobile app**
  - Purchase receipt, put-away, picking (cluster picking, sort), loading, transfer receipt, menu-based flows.
- [ ] **Containerization and packaging**
  - Container types, container groups, container build templates; manual packing at packing station.
  - Containerization as a wave step; closing containers.
- [ ] **Cross docking**
  - Cross-docking templates (fulfil from receipt to waiting demand); planned cross docking vs opportunistic.

### 4.3 Implement transportation management

- [ ] **Shipping carriers and carrier groups**
  - Carriers, carrier services, carrier groups; mode of delivery; carrier interface.
- [ ] **Planning and executing loads and shipments**
  - Load building, load planning workbench, rating and routing a load, Route workbench.
  - Shipment and load statuses; ship confirm.
- [ ] **Freight bills and invoices**
  - Freight bill types, freight bill type assignments, freight bill and invoice matching, posting to AP.
- [ ] **Route plans and guides**
  - Route plans (stops, hubs), route guides (criteria to choose a route plan), multi-stop routes, spot rates.
- [ ] **Route and rate engines**
  - Rate engines and rate masters, rate base types and assignments, engine parameters; zones, transit time engines.
  - Hub types and hubs; break masters.
- [ ] **Dock appointment scheduling**
  - Appointment scheduling for inbound and outbound loads; dock locations; check-in and check-out.
- [ ] **Freight reconciliation**
  - Manual vs automatic reconciliation; reconciliation reasons and tolerances; audit masters.

### 4.4 Implement the Warehouse Management mobile app

- [ ] **Mobile device menus, menu items and display settings**
  - Menu items: Indirect mode (e.g. license plate inquiry, movement) vs Work activity / work-created processes.
  - Work classes and work class IDs on menu items; directed by (user, system, system grouping).
  - Main menu structure; display settings and field priorities.
- [ ] **Detours**
  - Configuring detours from one mobile step to another menu item and returning with data (field mapping).
- [ ] **Install and configure the app**
  - Install from app store; connect via Microsoft Entra ID app registration; connection settings file or QR code.
  - Enable required features in Feature management.
- [ ] **Warehouse workers**
  - Worker records (based on HR workers), user IDs and passwords, default warehouse, work pools, worker permissions (e.g. allow work override).

## 5. Master planning (10–15%)

The exam tests Planning Optimization (the cloud planning engine), not the deprecated built-in engine. Know how coverage settings turn demand into planned orders and how fences limit what the plan does.

### 5.1 Configure master planning

- [ ] **Coverage groups and item coverage**
  - Coverage codes: Period, Requirement (lot-for-lot), Min/Max, Manual; coverage period; which fits which scenario.
  - Item coverage per site/warehouse/dimension overrides the coverage group; minimum and maximum inventory; preferred vendor; planned order type (purchase, production, transfer, kanban).
- [ ] **Master planning parameters and master plans**
  - Static vs dynamic master plan; current static and dynamic plan in parameters.
  - Plan settings: include forecast, reduction keys and forecast reduction principles, include requests for quotation/requisitions, use of on-hand.
  - Forecast models and demand forecasts as plan input.
- [ ] **Positive and negative days**
  - Negative days: how long to wait for incoming receipts before creating a new planned order.
  - Positive days: how far ahead on-hand or receipts can cover demand; set on coverage group, item coverage or plan.
- [ ] **Action messages, delay and time fences**
  - Action messages (advance, postpone, increase, decrease, delete) and action time fence.
  - Delay messages (futures) and the delay time fence; calculated delays.
  - Time fences: coverage, freeze, firming, forecast plan, capacity, explosion; where they are set and which wins (plan vs coverage group vs item coverage).
- [ ] **Period templates**
  - Period templates for viewing demand/supply in buckets and for period-based coverage.

### 5.2 Manage master plans

- [ ] **Run Planning Optimization and analyse results**
  - Enabling the Planning Optimization add-in; running a plan (full vs net change); scheduling batch runs.
  - Fit analysis, run history, plan results; Net requirements form and explosion (pegging).
- [ ] **Planned purchase and transfer orders**
  - Reviewing, editing and firming planned orders; grouping by vendor/period; approving planned orders.
  - Planned transfer orders from refilling warehouses (warehouse refilling and main warehouse setup).
- [ ] **Supply schedule page**
  - Using the Supply schedule to view and act on supply vs demand over time and to firm orders.
- [ ] **Safety margins**
  - Receipt margin, issue margin and reorder margin; where set (coverage group, master plan) and how they shift dates.
- [ ] **Safety stock**
  - Minimum inventory on item coverage; safety stock fulfilment methods (Today's date, Today's date + procurement time, First issue).
  - Safety stock journal: calculate proposals from historical usage, adjust and post new minimums.

## Suggested study order

Study in dependency order rather than exam order, because later areas assume the product setup from area 1.

1. Area 1, product setup and the three dimension groups, item model groups and reservation hierarchies.
1. Area 3, procurement and sales document lifecycles (they create the demand and supply the rest uses).
1. Area 2.1 and 2.2, inventory journals, transfer orders, closing and quality.
1. Area 4, warehouse setup then processes, then transportation, then the mobile app. Build one full outbound and one inbound flow in a demo environment.
1. Area 5, master planning with Planning Optimization.
1. Area 2.3 and 2.4, asset management, as its own block since it shares little with the rest.
1. Practice tests; for every wrong answer, find the matching box here and re-study it.

## Sources

- [Study guide for Exam MB-330 (Microsoft Learn)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/mb-330), skills measured as of October 21, 2026, passing score 700.
- [Exam MB-330 page (Microsoft Learn)](https://learn.microsoft.com/en-us/credentials/exams/mb-330/)
- [Official MB-330 practice test (MindHub)](https://www.mindhub.com/p/MU-MB-330), linked from the study guide.

The sub-points under each box expand Microsoft's bullets from the product's standard setup; they are a study aid, not Microsoft's wording. Check the study guide's change log before your exam date, since Microsoft updates the outline a few times a year.

