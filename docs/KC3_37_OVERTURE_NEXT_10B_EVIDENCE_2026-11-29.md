# KC3-37 Overture research: next 10 Place rows after P49

Observed 2026-11-29 (America/Chicago). This is additional row-specific desk
research on the next ten unresearched Place rows in spreadsheet order:
**P50–P52, P54–P57 and P59–P61**. P53 and P58 are already owner-Excluded and
covered by the [Ready evidence audit](KC3_37_READY_EVIDENCE_AUDIT_2026-11-11.md).
P50, P57 and P59 had been mentioned as counterparts in earlier reviews but had
not received their own full row packet. The source is the decisions copy at
`outputs/01a1cd62-c09b-72f2-b4cc-235c908e8f22/KC3_Overture_Review_decisions.xlsx`
(SHA-256 `94df86a101473e1067ca53ddcc5e1854992abd6987be8084bf85ea4eb015fd2d`).
The Overture snapshot release is `2026-09-23.1`. The workbook was read only:
all ten selected Places and Hours statuses remain **Pending**, `Places!P/R`
and `Hours!D:N` are blank. The generic DuckDB URL in `Places!Q` is not
row-specific verification. The original manifest and attribution remain the
source for unchanged snapshot facts. `Sources` records Apache-2.0 plus
CDLA-Permissive-2.0 for P57, and CDLA-Permissive-2.0 for the other nine rows.

The linked operator and city pages are verification observations, not an
automatic content-reuse grant or proof of an entrance coordinate. Corrected
fields and schedules need a documented permitted basis and the
[attended review](OVERTURE_REVIEW.md). City pages expose Google-linked display
points; distances below compare those with the unchanged Overture points and
do not propose importing the display coordinates.

## Row-specific findings

| Row / Overture UUID | Evidence and discrepancy | Conditional review disposition |
| --- | --- | --- |
| **P50** `7871af25-c3dd-417d-bac4-f207f3f362cb` — Mr. D's Coffee | [The operator's location page](https://www.mrdsdonuts.com/locations) and [Lenexa Public Market's merchant page](https://www.lenexapublicmarket.com/Food-Drink/Mr-Ds-Coffee) confirm a customer-facing **coffee shop** at workbook address `8750 Penrose Ln`. The Market page lists espresso and donuts and has merchant-specific hours. P18 Cardboard Corner is another merchant at the same address, **13 m** away in the workbook; the owner already chose to keep both distinct and Pending. Nearby P27 is mislabeled Electric Park, not a reason to merge these merchants. | Retain P50 as a distinct identity candidate; confirm its stall/public entrance, current operation and rights before Ready. Do not copy the operator's **Shawnee donut-shop** hours or the Market building's longer hours into H50. |
| **P51** `1f5ddd1f-8454-4bfd-acfa-0e6d64210a58` — Mullen Park | [Lenexa's park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Mullen-Park) identifies a public **0.14-acre** playground at **9344 Mullen Rd**, versus workbook `Mullen Rd & W 94th St`. Its displayed point is about **23 m** from the snapshot point. | Park identity is supported; review the street-number correction and public approach carefully because the park is very small. |
| **P52** `0dd3b252-5c63-4487-9099-55f76b1e490b` — Na Nex Se Park | [Lenexa's park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Na-Nex-Se-Park) spells the name **Na-Nex-Se Park** and places it at the **W 83rd Terrace cul-de-sac south of W 83rd Street**, with street parking there. Workbook `Lackman Rd & W 83rd Pl` is a different location description. The displayed point is about **7 m** from the snapshot point. | Identity is supported; review name, street description and entrance as sourced corrections before Ready. |
| **P54** `23921323-e481-4351-8534-b443b218d0e5` — Oak Valley Park | Workbook says only `W 84th Terrace`; provider lifecycle is blank. [Lenexa's HOA directory](https://www.lenexa.com/Your-Residence/Neighborhood/Homeowners-Associations) identifies **Oak Valley** as an HOA and an east grassy area at 84th Terrace. An older [city trail-crossing map](https://www.lenexa.com/files/sharedassets/city/v/5/city-services/public-improvement-projects/documents/capital-improvement-program-2022-2026.pdf) labels **Oak Valley Trail Park** along the nearby creek corridor, but neither source establishes that P54's point is a current, general-public park entrance or that the HOA common area and trail park are one entity. | Hold Pending for ownership, public access, exact footprint, name and status. Do not infer City of Lenexa park hours from secondary map listings or the HOA name. |
| **P55** `ce880c43-8a42-47d8-ba4e-243a1d19b542` — Park Edge, Lenexa | Workbook address/ZIP and provider status are blank; existence confidence is `0.6620`. [Park Edge Apartments' current site](https://www.parkedgeapts.com/availableunits) identifies an apartment property at **8201 Renner Rd**, and a [Lenexa fire assessment](https://www.lenexa.com/files/sharedassets/city/v/2/government/departments-divisions/fire/documents/lfd-2020-community-risk-assessment-standards-of-cover.pdf) also names Park Edge Apartments there. Neither establishes a separately named public **park** at P55's snapshot point. | Hold Pending for exact feature, public access and `park` category. The apartment match is a hypothesis, not authorization to Exclude or to use leasing-office hours. |
| **P56** `110c6f4b-780a-41ac-8b0a-1c5e45260b6f` — Parkhurst | [Lenexa's current page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Parkhurst-Park) names **Parkhurst Park**, a public **19.2-acre** park west of Renner Road near 86th Street; workbook address repeats only `Parkhurst`. The city's displayed point is about **439 m** from the snapshot point. Multiple trail/playground accesses and the park's size make a point comparison insufficient to resolve the footprint. | Review name, usable public entrance, point and address before Ready; do not silently replace the snapshot coordinate. |
| **P57** `c4764115-0c81-46ee-ac45-ee6c80aeae0e` — Parkside Coffee House | Workbook address is **8835 Lackman Rd** and the old `parksidecoffeehouse.com` URL was inaccessible through the web index. [Foundry Church's current coffeehouse page](https://www.foundrychurchkc.com/coffeehouse-1) identifies **Foundry Coffeehouse** at 8835, and its [community-center page](https://www.foundrychurchkc.com/community-center) still calls the building **Parkside**. P29 Foundry Coffeehouse is **16 m** away but has workbook address 8839; the church's [Church Center listing](https://foundrychurchkc.churchcenter.com/) also says 8839. Current primary sources do not establish two operating coffee counters. | Hold P57/P29 for former-name versus distinct-tenant and source-ID choice. Do not publish both or copy Foundry hours into H57 until identity and address are resolved. |
| **P59** `d1ce32b5-977c-4ab3-abb3-6fcb7c9f7657` — Plexpod Lenexa | [Plexpod's current Lenexa page](https://www.plexpod.com/locations/lenexa/) confirms coworking and day passes at workbook **10000 Marshall Dr**, supporting public customer access to a coworking service. P15 Brew Gallery is **9 m** away at the same address, but the owner treats the coffee tenant and coworking host as separate candidates; P15's current coffee operation remains unconfirmed. | Retain P59 as a distinct coworking candidate. Confirm day-pass access, precise entrance and current terms before Ready; do not borrow P15's identity or assume fresh coffee amenity proves that tenant still operates. |
| **P60** `f307c8c5-88ed-48ee-b138-d2d7f920f229` — Post Oak Park | [Lenexa's park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Post-Oak-Park) confirms a public **0.8-acre** park at **8111 Pflumm Rd**, not workbook `Pflumm Rd & W 81st Terrace`. Its display point is about **11 m** from the snapshot point, and the city says there is no official parking. The earlier Ready audit already flagged this address correction. | Identity is supported; review the street-number correction, pedestrian entrance and permission before Ready. |
| **P61** `d741b740-acab-4b1f-8367-58a5ece1386b` — Range Beverage House | A [2019 sponsored visit](https://kansascitymomcollective.com/grocery-shopping-goes-glam-a-trip-to-mckeevers-market-and-eatery/) describes a coffee/tea bar named Range Beverage House inside McKeever's Lenexa market. [McKeever's current store page](https://mckeeversmarketandeatery.com/locations/) identifies the host at **8800 Maurer Court**, while the workbook says **8800 Maurer Rd**. Its [current store-hours page](https://mckeeversmarketandeatery.com/location/957/) lists grocery hours but does not identify Range or its own schedule. No inspected current primary source establishes Range as a separately operating walk-in shop. | Hold Pending for present operation, separate merchant identity, address and customer entrance. Do not use grocery-store hours for H61 or infer a still-open Range from the snapshot `open` flag. |

## Municipality, proximity and Hours checks

On 2026-11-29, read-only ArcGIS REST `query` calls tested each **unchanged**
Overture point with `geometryType=esriGeometryPoint`, `inSR=4326`,
`spatialRel=esriSpatialRelIntersects`, `outFields=OBJECTID,Name`, and
`returnGeometry=false` against [Olathe's official multi-city boundary layer](https://arcgis.olatheks.org/arcgis/rest/services/govoutreach/olathecc/MapServer/28).
All ten returned Lenexa (`OBJECTID=103`). This proves municipal containment of
the snapshot point only, not parcel, public entrance, corrected address or
reuse permission. A 150 m screen of all 462 workbook points found P18/P27/P36/
P62 near P50, P29 near P57, and P15 near P59. The other seven selected rows
had no 150 m neighbor. Exact same-city/same-address pairs were P50/P18 and
P59/P15. The P50/P18 and P59/P15 relationships follow existing owner choices;
P57/P29 remains unresolved. Proximity is not itself a duplicate decision.

All ten Hours rows remain Pending with D:N blank. Candidate observations below
are **not** workbook entries. Any Hours Ready decision requires a matching
Ready Place, row-specific HTTPS source, fresh attended observation, schedule
exception check and permitted reuse basis.

| Hours row | Candidate observation and limit |
| --- | --- |
| H50 | [Mr. D's Market merchant page](https://www.lenexapublicmarket.com/Food-Drink/Mr-Ds-Coffee), rechecked 2026-11-29: `07:00-17:00` Sunday; `07:00-16:00` Monday; `07:00-17:00` Tuesday–Saturday. The separate Shawnee donut shop has different hours; the Market building also stays open longer. |
| H51/H52/H56/H60 | The respective city park pages linked above each state **05:00-23:00 daily** for the park, a fixed rule rather than `dawn_to_dusk`. H56's 439 m point discrepancy and each address/name review remain open. |
| H54/H55/H57/H59/H61 | No weekly Hours proposal: park/tenant identity or current operation is unresolved, or the inspected current primary page gives no row-specific schedule. Foundry's posted hours are not automatically H57; the apartment leasing office is not a park; McKeever's grocery hours are not Range's. |

## Review queue and limits

1. Keep all ten selected Places and Hours statuses Pending, `Places!P/R`
   blank and `Hours!D:N` blank. P53/P58 owner exclusions and the P18/P50,
   P15/P59 separate-entity decisions remain unchanged. No new KC3 seed ID is
   proposed.
2. Resolve P54/P55 park eligibility, P56's park footprint/point, P57/P29
   identity and address, and P61's current operation. Confirm P50's merchant
   stall, P59's coworking entrance, and all relevant access points and hours
   at an attended review.
3. For any corrected Place field or schedule, record a row-specific HTTPS URL,
   actual review date, explanatory notes and permitted reuse basis before
   editing. Reconcile any future matched KC3 target UUID and `updated_at`
   immediately before publication. This packet grants no Ready, staging,
   publication, cutover or merge approval.

Validation: read the exact ten Place, Hours and Sources rows by Overture UUID;
verified Pending/blank cells and license tags; queried official municipal
boundaries for all ten snapshot points; screened all 462 workbook points for
150 m neighbors and same-address pairs; compared four city display points by
Haversine distance; inspected linked current and historical source pages or
indexed variants. No application, database, import, staging, publication or
workbook-write command was run. External duplicate clearance, entrances,
rights and flagged current operation remain open.
