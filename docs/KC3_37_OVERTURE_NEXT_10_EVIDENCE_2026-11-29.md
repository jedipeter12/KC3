# KC3-37 Overture research: next 10 Place rows

Observed 2026-11-29 (America/Chicago). This is additional row-specific desk
research on the next ten previously unresearched Place rows in spreadsheet order:
**P15–P22 and P25–P26**. P23/P24 were in an earlier packet. The source is the
decisions copy at `outputs/01a1cd62-c09b-72f2-b4cc-235c908e8f22/KC3_Overture_Review_decisions.xlsx`
(SHA-256 `94df86a101473e1067ca53ddcc5e1854992abd6987be8084bf85ea4eb015fd2d`).
The Overture snapshot release is `2026-09-23.1`. The workbook was read only:
all ten Places and Hours statuses remain **Pending**, `Places!P/R` and
`Hours!D:N` are blank. P25 was mentioned as P2's counterpart in the prior
packet, but had not received its own row review; it is counted here once.

The workbook's generic DuckDB URL in `Places!Q` is not row-specific evidence.
The original manifest and attribution remain the basis for unchanged snapshot
facts. `Sources` identifies Apache-2.0 plus CDLA-Permissive-2.0 for P15/P17,
and CDLA-Permissive-2.0 for the other eight rows. Operator/city pages below
are verification observations, not automatic permission to copy changed fields
or schedules. A web page's availability does not establish an entrance point,
future operation, or a reuse grant. All Ready, Hours Ready, and publication
decisions remain under the [attended review rules](OVERTURE_REVIEW.md).

## Row-specific findings

| Row / Overture UUID | Research finding | Conditional review disposition |
| --- | --- | --- |
| **P15** `ced5a344-2c8b-4daa-b808-00bbf044bfcb` — Brew Gallery | [Plexpod's current Lenexa page](https://www.plexpod.com/locations/lenexa/) confirms the `10000 Marshall Dr` host and coffee as an amenity, but does not identify Brew Gallery as a current tenant. [A 2016 account](https://www.kansascity.com/living/food-drink/article69855447.html) places Brew Gallery there historically. P59 is Plexpod at the same address, **9 m** from P15; host and cafe need distinct identities if both exist. Current primary Brew Gallery operation and public access were not established. | Keep Pending. Verify the tenant still operates separately and is publicly accessible. Do not treat Plexpod's coffee amenity as Brew Gallery, or copy P59's identity/hours. |
| **P16** `eb813f9c-2f76-4982-9380-43d0fb038f5e` — Buffalo Meadows Park | [Lenexa's park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Buffalo-Meadows-Park) identifies a public park at workbook address `9650 Lone Elm Rd`, with daily park hours. The city page's displayed map point is about **36 m** from the Overture point. | Park identity and address are review candidates. Confirm the Overture point is useful for public access and document any field correction's reuse basis before Ready; do not import the Google-linked display coordinate. |
| **P17** `6719aa95-2f79-4650-b4af-df3264465d3d` — Cafe Augusta | The workbook's `cafeaugusta.com` URL was inaccessible through the web index. A [historical local account](https://kclunchspots.com/category/lenexa/) says the `12122 W 87th Street Pkwy` cafe closed in late 2011, while [a recent directory](https://localks.com/lenexa-ks/cafes/cafe-augusta) repeats the address without current hours or reviews. These conflict and neither is a current operator confirmation. The Overture provider's `open` flag is not enough to resolve this. | Hold Pending for current operation/lifecycle. Find current primary operator evidence or direct attended observation before considering Ready; no Hours proposal. |
| **P18** `0d805004-f134-45fc-8c31-c529a7b61957` — Cardboard Corner Cafe at Lenexa Public Market | The [Market's merchant page](https://www.lenexapublicmarket.com/Food-Drink/Cardboard-Corner-Cafe) names the active cafe and its merchant schedule at `8750 Penrose Ln`. Its menu includes meals and drinks, supporting `cafe`. P50 Mr. D's Coffee shares the building but is a separate merchant under the existing owner decision; its workbook point is **13 m** away. P27's point is **8 m** away but is a different named place with another address. | Retain as a distinct identity candidate. Confirm the correct stall/public entrance and current operation before Ready; do not merge on building proximity or use the Market building's longer hours as merchant hours. |
| **P19** `86fd308e-dcd4-4c35-937b-81650ff6d540` — Cedar Station Park | [Lenexa's page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Cedar-Station-Park) identifies a 16-acre public park at **Shady Bend Road & Canyon Creek Boulevard**, while the workbook has only `Canyon Creek Blvd`. The city display point is about **654 m** from the Overture point. The snapshot provider status is blank and existence confidence is `0.5978`; neither determines actual park access. | Hold Pending. Resolve the point against the park footprint, trails and public entrance, then review the incomplete address and status. Do not silently substitute the Google-linked map point. |
| **P20** `45354229-5aca-49de-a7de-58c65b6ab419` — Central Green Park | [Lenexa's page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Central-Green-Park) identifies an 11.6-acre public park at **W. 87th Street Parkway & Penrose Lane**. The workbook gives only `W 87th St Pkwy`. Its point is about **28 m** from the city display point. The page describes a public trail and street parking; it does not certify an entrance coordinate. | Park identity is supported. Review the fuller intersection address and point precision with a permitted reuse basis before Ready. |
| **P21** `ff58b46d-4359-49bb-aa65-17917b7c388f` — Coffee, I'm In Love | [The operator's current site](https://coffeeiminlove.com/) describes **mobile coffee carts, a camper and truck for events**, not a fixed walk-in coffee shop; it publishes no street location or weekly storefront hours. A [KC Chamber directory entry](https://greaterkansascitychamberofcommerce-dev.growthzoneapp.com/memberdirectory/FindStartsWith?term=%23%21) and a [2025 food-inspection listing](https://dinespect.com/restaurants/ks/lenexa) associate the business/commissary with workbook address `8395 Melrose Dr`. These support a Lenexa base, not a customer-facing shop there. The snapshot confidence is low (`0.1484`). | Hold Pending for KC3 place eligibility and category/access review. Do not publish a fixed `coffee_shop` or invent storefront hours from mobile-event operations. |
| **P22** `7c87a6c8-031f-403a-9dc3-35f712c2598e` — Craig Crossing Park | [Lenexa's page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Craig-Crossing-Park) confirms a 9.8-acre public park at **9133 Woodland Rd, 66220**; the workbook says `9145 Woodland Rd`. Its displayed map point is about **29 m** from the snapshot point. | Identity is supported. Resolve the address mismatch and public entrance/point precision before Ready, preserving the snapshot value until an authorized, sourced correction. |
| **P25** `eaf4fdce-66ba-4903-a2e3-b17f34d5eb34` — Dutch Bros. Coffee | [Dutch Bros' Lenexa store page](https://www.dutchbros.com/locations/ks/lenexa/18181-w-101st-st) identifies the operating customer-facing coffee drive-through at workbook address `18181 W 101st St`. P2 is an alternate `101` label at that address and **6 m** away. The owner already selected P25's Overture ID and held P2, both still Pending. | Retain P25 as the selected identity candidate and P2 held. Confirm current operation, precise access point and permitted reuse before Ready. Do not publish a second P2 place. |
| **P26** `774e4203-79e4-4593-9089-9992a9450ada` — Electric Park | [Lenexa's park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Electric-Park) confirms the public park at workbook address `9305 Loiret Blvd`, with playgrounds, parking and daily park hours. Its display point is about **72 m** from the Overture point. The separately listed community garden has its own address and should not replace the park address. | Park identity/address are candidates. Confirm the snapshot point's relation to public access before Ready; do not import the embedded map coordinate. |

## Municipality, proximity and Hours checks

On 2026-11-29, read-only ArcGIS REST `query` calls used each **unchanged**
Overture point with `geometryType=esriGeometryPoint`, `inSR=4326`,
`spatialRel=esriSpatialRelIntersects`, `outFields=OBJECTID,Name`, and
`returnGeometry=false` against [Olathe's official multi-city boundary layer](https://arcgis.olatheks.org/arcgis/rest/services/govoutreach/olathecc/MapServer/28).
All ten returned Lenexa (`OBJECTID=103`). This establishes only municipality
of the snapshot point, not parcel, entrance or address. A 150 m screen of all
462 workbook points found P59 near P15; P27, P50, P36 and P62 near P18; and P2
near P25. All other selected rows had no 150 m neighbor. Exact same-address
matches were P15/P59, P18/P50 and P25/P2. Proximity alone is not a duplicate
decision; P18/P50 and P25/P2 follow the existing owner decisions.

All ten Hours rows remain Pending with D:N blank. Candidate observations below
are **not** workbook entries. Values are in workbook order Sun–Sat, and would
need fresh attended observation, exceptions check, matching Ready Place,
independent HTTPS source and permitted reuse basis before Hours Ready.

| Hours row | Candidate observation and limit |
| --- | --- |
| H16/H19/H20/H22/H26 | Each city park page linked in the row findings above states park hours `05:00-23:00` daily, a fixed rule rather than `dawn_to_dusk`. H19's point, and H22's address, need resolution first. |
| H18 | [Cardboard Corner merchant page](https://www.lenexapublicmarket.com/Food-Drink/Cardboard-Corner-Cafe): `09:00-20:00`; `10:00-21:00` × 5; `09:00-21:00`. The Market's own building opens earlier and had Thanksgiving closures; recheck merchant exceptions rather than transferring building hours. |
| H15/H17/H21 | No weekly Hours proposal: current fixed storefront operation is unconfirmed for Brew Gallery and Cafe Augusta; P21 describes mobile service by event. |
| H25 | No weekly Hours proposal yet. The [store page](https://www.dutchbros.com/locations/ks/lenexa/18181-w-101st-st) displayed shorter Wednesday/Thursday hours during the Thanksgiving week; do not mistake a possible holiday exception for a recurring schedule. |

## Review queue and limits

1. Keep all ten Place and Hours rows Pending, `Places!P/R` blank and
   `Hours!D:N` blank. The selected P25 versus held P2 choice remains intact.
2. Resolve P15/P17 current operation, P19's 654 m point discrepancy, P21's
   public-place eligibility, and P22's address mismatch. Confirm park entrances
   and P18's stall access. Fresh-check identity and hours at attended review.
3. For any corrected Place field or schedule, record row-specific HTTPS URL,
   actual review date, explanatory notes and permitted reuse basis before
   editing. Reconcile a future matched KC3 target UUID and `updated_at`
   immediately before publication. This research grants no Ready, staging,
   publication or cutover approval.

Validation: read the exact ten Place, Hours and Sources rows by Overture UUID;
verified statuses and blank cells; queried official municipal boundaries for
all ten snapshot points; screened all 462 workbook points for 150 m neighbors
and same-address candidates; compared five park snapshot points with city-page
display points by Haversine distance; and inspected the linked primary pages
or indexed variants. No application, database, import, staging, publication or
workbook-write command was run. External duplicate clearance, entrances,
field reuse permission and operation where flagged remain open.
