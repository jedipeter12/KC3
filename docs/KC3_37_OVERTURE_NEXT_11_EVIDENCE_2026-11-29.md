# KC3-37 Overture research: next 11 Place rows

Observed 2026-11-29 (America/Chicago). This is additional desk research on the
next 11 Place rows in spreadsheet order that were not in the earlier 19-row
packets: **P2–P8 and P11–P14**. The source is the decisions copy at
`outputs/01a1cd62-c09b-72f2-b4cc-235c908e8f22/KC3_Overture_Review_decisions.xlsx`
(SHA-256 `94df86a101473e1067ca53ddcc5e1854992abd6987be8084bf85ea4eb015fd2d`).
The Overture snapshot is release `2026-09-23.1`; the original manifest and
attribution remain the basis for unchanged snapshot facts. The workbook was
read only. All 11 cited Places and Hours rows remain **Pending**, their Place
review dates are blank, and their Hours D:N fields are blank. No KC3 seed ID
is entered in these 11 rows. P2 and P3 are already owner-held alternate source
IDs; this research does not reverse those choices.

Primary pages were inspected through the web index on the observation date.
A live-looking page or a recent crawl does not prove a physical visit, future
operation, an entrance coordinate, or permission to copy changed canonical
fields and schedules. The workbook's generic DuckDB URL in `Places!Q` is not
row-specific verification. `Sources` lists CC0 plus CDLA-Permissive for P2/P3,
Apache plus CDLA-Permissive for P6, and CDLA-Permissive for the other eight;
any unchanged Overture fact keeps its row-specific source/license provenance.
The public operator and city pages below are verification observations only.
Corrected fields and hours need a documented permitted reuse basis and the
attended review in [Overture Review](OVERTURE_REVIEW.md).

## Row-specific findings

| Row / Overture UUID | Research finding | Conditional review disposition |
| --- | --- | --- |
| **P2** `526125a6-a915-43b8-b08e-b32f4e8373d0` — workbook name `101` | [Dutch Bros' Lenexa store page](https://www.dutchbros.com/locations/ks/lenexa/18181-w-101st-st) identifies a customer-facing coffee drive-through at the workbook's `18181 W 101st St`. P25 is the named Dutch Bros row at the same address, **6 m** from P2 in the workbook. The owner already selected P25's source ID and held P2 as its alternate label. | Retain P2 Pending and held; do not publish a second place or assign a KC3 seed ID. The operator page supports the P25 identity candidate, but neither P2 nor P25 becomes Ready from this check. |
| **P3** `6dc2f128-f35b-45e5-9e53-c421063fb426` — `77th & Quivira` | The [Lenexa Chamber dining list](https://www.lenexa.org/convention-and-visitors-bureau/restaurants/) identifies one Scooter's Coffee at workbook address `7741 Quivira Rd`. P66 is the explicit Scooter's row there, **11 m** from P3. The owner selected P66's source ID and held P3 as its intersection label. The inspected Scooter's corporate home page did not supply row-specific hours or entrance evidence. | Retain P3 Pending and held; no second KC3 place. Check P66 current store operation, exact entrance, and row-specific operator evidence before any Ready decision. Leave H3 blank. |
| **P4** `2f3eed3a-3e96-47df-86fc-4bd061a9177e` — Ad Astra Nutrition | The [operator's site](https://sites.google.com/view/ad-astra-nutrition/home) gives `14910 W 87th Street Parkway`, customer pickup, and a menu link. The [Lenexa Chamber](https://www.lenexa.org/convention-and-visitors-bureau/restaurants/) lists it at that address under **Smoothie & Juice Bar**. This supports a public drinks business, but calls the workbook's `cafe` category into question. Neither primary page inspected provides a reliable regular weekly schedule or an entrance point. P73 Starbucks is **86 m** away with another address. | Keep Pending. Review whether the approved KC3 category can represent its current primary use; do not infer category or hours from nearby Starbucks or an old directory. Confirm operation and point precision at attended review. |
| **P5** `8ad4fd92-143e-4187-ae74-80aba0fd6b03` — Ad Astra Park | [Lenexa's park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Ad-Astra-Park) identifies a public park at workbook address `8265 Maurer Rd`, with trail, playground, and daily park hours. Its displayed map point is about **8 m** from the Overture snapshot point. Ad Astra Pool occupies the park but has separate seasonal operation; pool hours are not general park hours. | Park identity/address are supported as review candidates. Confirm the Overture point as a useful public access point and document reuse basis before correction or Ready. Do not import the city page's Google-linked display point as a replacement coordinate. |
| **P6** `87a64ced-a04a-4b8e-8566-f37ebb864f6e` — Adrian's Cafe, `13964 Santa Fe Trail Dr` | [Adrian's own current location page](https://www.adrianscafe.net/locations) lists only **16201 W 95th St**, the address of separate P7. Older directories still list P6's address, but no inspected current operator page confirms a second location at 13964. The two workbook points are far apart and no same-address or 150 m neighbor was found for P6. | Hold P6 Pending for current-operation and possible former-location review. Do not transfer P7's hours or assign P7's identity to P6. Determine whether 13964 is operating separately, closed, or historical before category/Ready review. |
| **P7** `d3cf7249-795e-4e29-98c1-934c1ea57d07` — Adrian's Cafe, `16201 W 95th St` | The [operator's location page](https://www.adrianscafe.net/locations) identifies this address in the CoreFirst Building's first floor, with public hours; its [menu](https://www.adrianscafe.net/menu) offers dine-in lunch. This supports a distinct public customer site, though the lunch-heavy menu warrants primary `cafe` category review. The inspected site does not certify the Overture point as an entrance. | Retain as an identity candidate, separate from unverified P6. Confirm current operation, building access, category, point precision, and reuse permission before Ready. |
| **P8** `83e7e591-5553-482a-8a03-a702d9cf1bac` — Amboseli Cafe | The workbook's `amboselicafe.com` site did not resolve through the web index. Search found only secondary listings, including old reviews, for `13323 W 104th Ct`; no inspected current operator or official page established present operation, general public access, or hours. The Overture provider status is blank. | Keep Pending with operation and category unresolved. Do not treat an old listing, a site's failed fetch, or Overture confidence as proof of current operation or closure. Obtain a current primary source or direct attended observation before Ready. |
| **P11** `da074fcc-269f-48d8-a322-00de647499fb` — `Blackhoof Park` | The row has no address or postcode. [Lenexa's Black Hoof Park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Black-Hoof-Park) identifies the named 231-acre public park at `9053 Monticello Rd`; researched P10 is another Overture park candidate. P11's snapshot point is about **1.6 km** from P10 and **1.27 km** from the city page's map point. The large park footprint and name similarity alone do not settle whether P11 is an alias or a distinct feature. | Hold P11 Pending, unmapped. Do not assign P10's proposed seed ID `…0004`, invent an address, or copy P10's hours into H11. Review park boundary, point meaning, and P10/P11 identity together. |
| **P12** `a69fecd7-12e1-4a1f-8626-9faa61def3b2` — Boba Love | The [operator's site](https://bobalovekansascity.com/) and [contact page](https://bobalovekansascity.com/contact-us/) identify a public bubble-tea shop at workbook address `15131 W 87th St Pkwy`. Bubble tea is the stated primary offering, supporting the workbook's `boba_tea` category. The site offers ordering but the inspected pages do not publish an unambiguous weekly schedule or entrance point. P13 is **124 m** away but is a different named park. | Retain as an identity/category candidate. Leave H12 blank; confirm current access, exact point, hours, exceptions, and reuse basis at attended review. Do not merge with P13 based on proximity. |
| **P13** `f6844f5d-79de-4ac4-819e-4eb314f39023` — Bois D'Arc Park | [Lenexa's park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Bois-DArc-Park) identifies the public park at **8870 Lackman Rd**, while the workbook says `W 88th Terrace`. Its displayed map point is about **28 m** from the Overture point. The city page lists playground, courts and regular park hours. | Preserve the workbook's existing snapshot fact while reviewing the address correction, point precision, and reuse rights. The displayed Google-linked map point is comparison evidence, not a coordinate to import. |
| **P14** `0e568dd7-9a1a-4949-aa4e-7065228ce21b` — Bradshaw Park | [Lenexa's park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Bradshaw-Park) identifies the small public park at **13301 Santa Fe Trail Dr**; workbook address `Fe Trail Dr` is incomplete. Its displayed map point is about **545 m** from the Overture point, beyond a simple entrance offset for a 0.7-acre park. The city says no official parking is available and posts regular park hours. | Hold the point/address for exact park-footprint and entrance review. Do not silently replace coordinates from the embedded map. A Ready row needs a resolved location and documented permission for any correction. |

## Municipality, proximity and hours checks

On 2026-11-29, read-only ArcGIS REST `query` calls used each **unchanged**
Overture point with `geometryType=esriGeometryPoint`, `inSR=4326`,
`spatialRel=esriSpatialRelIntersects`, `outFields=OBJECTID,Name`, and
`returnGeometry=false` against [Olathe's official multi-city boundary layer](https://arcgis.olatheks.org/arcgis/rest/services/govoutreach/olathecc/MapServer/28).
All 11 returned the Lenexa polygon (`OBJECTID=103`). This establishes only
the municipality of each snapshot point, not a parcel, public entrance, or
corrected address. A 150 m workbook-only neighbor screen found P25 near P2,
P66 near P3, P73 Starbucks near P4, and P12/P13 near one another; the other
selected rows had no other candidate within 150 m. Same-address matches were
only P2/P25 and P3/P66. Proximity is not a duplicate decision.

All 11 Hours rows remain Pending and D:N blank. The table below records only
candidate regular-hours observations from a row-specific primary page. Values
are workbook order **Sun, Mon, Tue, Wed, Thu, Fri, Sat**. No schedule is
entered, and any future edit needs a fresh attended observation date,
exceptions, identity decision, and documented reuse basis.

| Hours row | Candidate observation and limit |
| --- | --- |
| H5 | [Lenexa Ad Astra Park](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Ad-Astra-Park): `05:00-23:00` × 7 for the park, not the seasonal pool. This is a fixed park policy, not `dawn_to_dusk`. |
| H7 | [Adrian's location page](https://www.adrianscafe.net/locations): `Closed`; `08:00-16:00` × 5; `10:00-15:00`. Recheck current operation, building access and holidays. |
| H13 | [Lenexa Bois D'Arc Park](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Bois-DArc-Park): `05:00-23:00` × 7, not `dawn_to_dusk`. Address correction and point review remain open. |
| H14 | [Lenexa Bradshaw Park](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Bradshaw-Park): `05:00-23:00` × 7, not `dawn_to_dusk`. Do not apply while the 545 m point discrepancy is unresolved. |
| H2/H3/H4/H6/H8/H11/H12 | **No Hours-cell proposal.** P2/P3 are held aliases; P6/P8 operation is unresolved; P11 identity is unresolved. The inspected primary pages did not establish reliable regular schedules for P4/P12. Dutch Bros' store page showed shorter Wednesday/Thursday hours than its other weekdays, so that observation cannot establish a stable recurring H2 schedule. |

## Review queue and limits

1. Keep all 11 `Places!A` and `Hours!A` Pending, all `Places!R` blank, and all
   `Hours!D:N` blank. P2/P3 retain the owner's existing alternate-label holds;
   P25/P66 remain the selected but still Pending source IDs. No KC3 seed ID is
   proposed for these rows.
2. Resolve P4's primary category, P6's 13964-site status, P7's building access
   and category, P8's operation, and P11's relationship to P10. P13/P14 need
   field-specific address evidence and P14 needs a park-footprint point check.
   Recheck current facts at the attended review.
3. Before any corrected Place field or schedule is copied from a public page,
   document the applicable permission/reuse basis, row-specific HTTPS URL,
   actual review date, and explanatory notes. A public page's visibility alone
   is not that basis. Reconcile any future matched KC3 target UUID and
   `updated_at` immediately before publication. This packet grants no Ready,
   staging, publication, or cutover approval.

Validation: read the exact 11 Place, Hours and Sources rows from the decisions
workbook by Overture UUID; verified all cited statuses and blank Hours ranges;
queried the official municipality polygon for each snapshot point; screened all
462 workbook points for 150 m neighbors and same-address candidates; compared
four park snapshot points with city page display points by Haversine distance;
inspected the cited primary pages or indexed variants on 2026-11-29. No
application, database, import, staging, publication or workbook-write command
was run. External duplicate clearance, site entrances, rights, and operation
where flagged remain open.
