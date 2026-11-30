# KC3-37 Overture research: next 20 Place rows

Observed 2026-11-29 (America/Chicago). This is additional row-specific desk
research on the next 20 unresearched Place rows in spreadsheet order:
**P27–P35, P37–P38, P40–P44 and P46–P49**. P36 and P45 were covered in the
seed-evidence packets; P39 is owner-Excluded and was covered by the Ready
evidence audit. The source is the decisions copy at
`outputs/01a1cd62-c09b-72f2-b4cc-235c908e8f22/KC3_Overture_Review_decisions.xlsx`
(SHA-256 `94df86a101473e1067ca53ddcc5e1854992abd6987be8084bf85ea4eb015fd2d`).
The Overture snapshot release is `2026-09-23.1`. The workbook was read only:
all 20 selected Places and Hours statuses are **Pending**, `Places!P/R` and
`Hours!D:N` are blank. Their generic DuckDB URL in `Places!Q` does not verify
individual places. The original manifest/attribution remain the source for
unchanged snapshot facts. `Sources` records Apache-2.0 plus
CDLA-Permissive-2.0 for P28, CC0-1.0 plus CDLA-Permissive-2.0 for P37, and
CDLA-Permissive-2.0 for the other 18 rows.

The official pages below are verification observations. A visible public page
does not by itself grant reuse rights for copied or corrected canonical data,
prove current access at a specific point, or make a row Ready. Changes require
the [attended Overture review](OVERTURE_REVIEW.md) and field-specific evidence.
City pages expose Google-linked display coordinates; the distances below are
comparison checks, not a proposal to import those coordinates.

## Row-specific findings

| Row / Overture UUID | Evidence and discrepancy | Conditional review disposition |
| --- | --- | --- |
| **P27** `039226b2-7113-478e-a7b0-3880d0f4d6ca` — Electric Park - Lenexa | Workbook address `17101 W 87th St` points at the Lenexa civic campus, and P18 at the Public Market is **8 m** from the snapshot point. [Lenexa identifies Electric Park](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Electric-Park) at **9305 Loiret Blvd**, about **1.76 km** from P27's point. The real Electric Park is separately represented by P26. | Hold P27 Pending as a probable name/address/point mismatch. Do not treat the City Hall point as Electric Park or publish a second Electric Park. Resolve source identity and park footprint before Exclude or correction. |
| **P28** `3e1d2ab2-f372-4e4e-b543-ff207ddf91c6` — flat rock creek park | [Lenexa's park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Flat-Rock-Creek-Park) identifies a public park at workbook address `13120 W 103rd St`; its display point is about **30 m** away. The page distinguishes the **seasonal Flat Rock Creek Pool** from the year-round park. | Park identity/address are candidates. Review public access point and capitalization; do not transfer pool hours to the park. |
| **P29** `a785afb7-ff85-495c-9666-10841015e793` — Foundry Coffeehouse | [Foundry Church's coffeehouse page](https://www.foundrychurchkc.com/coffeehouse-1) confirms public customer service and regular hours. Its [location page](https://www.foundrychurchkc.com/locationtime) gives **8835 Lackman Rd**, while the workbook says **8839**; the church's [Church Center listing](https://foundrychurchkc.churchcenter.com/) also says 8839. P57 `Parkside Coffee House` is **16 m** away with 8835 in the workbook. | Keep P29/P57 Pending for same-store/rename and exact address review. Do not publish both or assign either source ID from proximity alone; use the operator's hours only after identity, reuse and access review. |
| **P30** `67b3015a-caef-414c-8fa7-ffebed3c1d4c` — Freedom Fields - Lenexa | [Lenexa's Freedom Fields page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Freedom-Fields) identifies sporting grounds at **22651 W 83rd St**, not workbook **22601**. The city display point is about **29 m** away. Fields have reservation rules, while general park hours are separately posted. | Review address correction, general public access versus reservable fields, and point precision before Ready. |
| **P31** `b12fab23-3730-40d6-a2b6-4b38e6b4bde1` — Gillette Park | [Lenexa's park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Gillette-Park) identifies a **1-acre** public park at **8950 Gillette St**, not workbook **9010**. The city display point is about **109 m** from the snapshot point and the page says there is no official parking. | Hold the point/address for park-footprint and entrance review; do not assume a 109 m offset is acceptable for this small park. |
| **P32** `5d0dec1c-dc86-42c7-a472-a3815b7cf3e2` — Green Prairie Park | [Lenexa's park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Green-Prairie-Park) confirms **14006 W 92nd Ter** and public playground access. The workbook address repeats that number with an added `& Cottonwood St` phrase; the city display point is about **9 m** away. | Identity is supported; simplify the composite address only with a permitted, sourced correction. Confirm the public approach and point precision. |
| **P33** `653ca991-743d-4496-8b34-ad03a8ad146f` — Harmony Park - Lenexa | Workbook address is blank. A [Lenexa cycling route map](https://www.lenexa.com/files/sharedassets/city/v/2/parks-places/parks-outdoors/documents/e-bike-route-20-mile.pdf) labels Harmony Park, but the inspected city park-directory page and searches did not establish a current facility page, exact address, access or hours for this point. | Hold Pending. Establish current park identity, address and public access from a specific primary source or attended observation before Ready; do not infer hours from the generic city park rule. |
| **P34** `d4cfc711-a5e6-482b-9d25-43c276040d51` — Hidden Woods Park | [Lenexa's park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Hidden-Woods-Park) gives **12241 W 83rd St**, not the workbook's composite `Quivira Rd & W 83rd Terrace, 8300 Quivira Rd`. The city point is about **67 m** away; the city describes a small north-side parking lot. | Review the address and entrance route before Ready; preserve the snapshot address until a permitted correction is documented. |
| **P35** `af93c89a-80c5-4cb2-86a1-a44eed7f423b` — John McNerney Park | [Lenexa's page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/John-McNerney-Park) confirms the 1-acre public park on **Pennycross Road east of Haskins Street**, refining workbook `Pennycross Rd`. Its display point is about **28 m** away. The provider lifecycle is blank. | Identity is supported; verify precise public approach, full location and current status before Ready. |
| **P37** `9154ba52-9937-4d53-b174-95b01fe08af4` — K10 & Woodland | A [Scooter's corporate account](https://www.scooterscoffee.com/blog/post/scooters-coffee-opens-third-location-in-olathe) historically calls its Lenexa store at **19641 W 101 St** “K10 & Woodland”; the [current Lenexa Chamber dining list](https://www.lenexa.org/convention-and-visitors-bureau/restaurants/) lists Scooter's at the same address. P65 is an explicitly named Scooter's workbook row **5 m** away. The provider status is blank. | Hold P37/P65 for one-store duplicate and source-ID selection; do not publish an intersection-name second place or copy P65's Hours. Confirm current operator access and the proper source ID. |
| **P38** `96bfa5e4-76ca-4e07-8f19-0dc1bd5fba02` — Kickapoo Park RIGHT | [Lenexa's page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Kickapoo-Park) identifies one **0.6-acre** Kickapoo Park at **14534 W 93rd St**; the workbook says `W 93rd St & Greenway Ln` and appends `RIGHT` to the name. Its display point is about **39 m** from the snapshot point. | Review the odd name suffix and street address as field corrections; confirm point within the small park before Ready. |
| **P40** `b6121124-d377-4092-a5b8-6e4a833eae22` — Lackman Park | [Lenexa's page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Lackman-Park) identifies the public park at **15123 W 79th St, 66219**, while the workbook has `Lackman Rd & W 79th St, 66215`. The city point is about **68 m** away and the park has no official parking. | Review both street address and ZIP correction, plus pedestrian access and point precision. Provider status is blank, so do not infer lifecycle solely from its snapshot confidence. |
| **P41** `e941ec8c-10a2-4ee6-8973-5a1a68b3bbf9` — Lenexa City Center | Workbook category is `park`, with no address or ZIP. [Lenexa's City Center Park](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/City-Center-Park) is at W 90th Street south of City Center, about **440 m** from the snapshot point. The workbook's shorter name and point are insufficient to identify it as that specific park. | Hold Pending for exact place identity and approved `park` category. Do not substitute City Center Park's address, Hours or identity without a footprint match. |
| **P42** `3f98053b-0640-4b6b-9b2a-4b552ded5fdd` — Lenexa Parks & Recreation | Workbook calls the department a `park` at `17201 W 87th St Pkwy`, but [Lenexa locates its Parks & Recreation desk](https://www.lenexa.com/Government/Departments-Divisions/Parks-Recreation) in the **Rec Center**, not a park. The [Rec Center facility page](https://www.lenexa.com/Parks-Places/City-Facility-Directory/Rec-Center-Facility-Info) displays a point about **1.83 km** from P42's snapshot point. P39, an owner-Excluded former library, is 119 m from P42; proximity does not identify P42. | Hold Pending for category, entity and severe point/address mismatch. Do not use Rec Center or department desk hours as park hours. |
| **P43** `1e01212a-5a16-4080-8507-d6f4ec73e508` — Little Mill Creek North Park | [Lenexa's current park page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Little-Mill-Creek-Park) uses **Little Mill Creek Park**, with the same `W 79th St & Cottonwood St` location as the workbook and a display point about **15 m** away. The [city park plan](https://www.lenexa.com/files/sharedassets/city/v/3/government/plans-studies/documents/parks-and-recreation-master-plan.pdf) describes parkland on both sides of 79th Street; `North` may describe a portion, not a separate whole-park identity. | Review current name and footprint before Ready; do not invent a second park from the directional suffix. |
| **P44** `361b9c8f-d85a-4eef-8820-2a9757ca568e` — Longview Beach | The workbook address repeats the name and confidence is `0.6179`. Searches found no Lenexa city facility or operator page establishing a public beach at this point. Search hits for **Longview Beach in Jackson County, Missouri** refer to a different place and cannot validate this Lenexa row; the municipal point check below confirms only that the snapshot point is in Lenexa. | Hold Pending for identity, public access, address and category. Do not mark closed or Exclude solely from an unsuccessful search; obtain a location-specific primary source or attended observation. |
| **P46** `266db03f-4665-4a7c-9fd8-276d39efc9cb` — Matt Taylor Park | [Lenexa's page](https://www.lenexa.com/Parks-Places/Parks-Outdoors/Parks/Matt-Taylor-Park) identifies a public 3.4-acre park at **12650 W 82nd Ter**, versus workbook `Rosehill Rd & W 82nd Terrace`. The city point is about **13 m** away. | Park identity is supported; review its street address and public approach before Ready. |
| **P47** `c79fed89-3308-40af-98bb-ecfad6a3fe5a` — Mill Creek Streamway Park | [JCPRD's park page](https://jcprd.com/facilities/facility/details/Mill-Creek-Streamway-Park-40?PREVIEW=YES) describes one long linear park through Lenexa and lists a Ridgeview access at **9700 Ridgeview Rd**, not workbook **10298 Ridgeview Rd**. Its official map is a better footprint/access source than a single centroid, and its page notes a separate Northgate closure farther south. | Hold P47 for access-point identity and address review. Do not assume the named park's entire route is represented by this point or use the county's Shawnee mailing address for the Lenexa access. |
| **P48** `911fb132-6609-4c84-bc81-3e29588221f7` — Mill Creek Streamway Park | [JCPRD](https://jcprd.com/facilities/facility/details/Mill-Creek-Streamway-Park-40?PREVIEW=YES) and [Johnson County's location page](https://www.jocogov.org/contact-us/all-locations/mill-creek-streamway-park) both list **19803 W 87th Lane, Lenexa** as a park access point, matching the workbook. P47's point is about **2.09 km** away along the linear park; distance does not establish a distinct whole-park entity. | Access identity is supported. Review whether KC3 represents the linear park once or distinct access points, and whether this point is the actual trailhead, before Ready. |
| **P49** `c453fc59-d646-4a23-bb45-04c5fa90c24f` — Mill Creek Streamway Trail | [Johnson County's page](https://www.jocogov.org/contact-us/all-locations/mill-creek-streamway-park) describes the long park/trail with several Lenexa access points, but provides no row-specific address for P49's addressless snapshot point. Its `park` taxonomy may describe a trail feature within the same corridor as P47/P48, not a third whole park. P48 is about **4.03 km** away. | Hold Pending for exact trail segment, public access, `park` category and relationship to P47/P48. Do not fabricate an address or duplicate one park ID from the shared name. |

## Municipality, proximity and Hours checks

On 2026-11-29, read-only ArcGIS REST `query` calls tested each **unchanged**
Overture point with `geometryType=esriGeometryPoint`, `inSR=4326`,
`spatialRel=esriSpatialRelIntersects`, `outFields=OBJECTID,Name` and
`returnGeometry=false` against [Olathe's official multi-city boundary layer](https://arcgis.olatheks.org/arcgis/rest/services/govoutreach/olathecc/MapServer/28).
All 20 returned Lenexa (`OBJECTID=103`). This is municipal containment only,
not proof of address, parcel, entrance or eligibility. A 150 m screen across
all 462 workbook points found P18/P50/P36/P62 near P27, P57 near P29, P65
near P37 and P39 near P42; the other selected rows had no 150 m neighbor.
No selected row had an exact same-city/same-address match in that screen.
P27/P26 are about 1.70 km apart; P47/P48 about 2.09 km apart; P48/P49 about
4.03 km apart. Proximity neither proves nor disproves a linear-park duplicate.

All 20 Hours rows remain Pending and D:N blank. Candidate policies below are
**not** workbook entries. Any future Hours Ready needs a matching Ready Place,
row-specific HTTPS source, fresh attended observation, exception check and
permitted reuse basis. `Closed` is not inferred from a blank cell.

| Hours rows | Candidate observation and limit |
| --- | --- |
| H28/H30/H31/H32/H34/H35/H38/H40/H43/H46 | The individual Lenexa city park pages linked above state `05:00-23:00` daily for the **park**. This fixed rule is not `dawn_to_dusk`. Pool, reserved field, court and facility schedules must stay separate. Address/point and name questions above remain open. |
| H29 | [Foundry's coffeehouse page](https://www.foundrychurchkc.com/coffeehouse-1): `09:00-12:00`; `Closed`; `07:00-16:30` × 4; `08:00-14:00` (Sun–Sat). Operator's hours differ from some directories; use the operator as the observation and recheck after P29/P57 identity review. |
| H47/H48/H49 | [JCPRD](https://jcprd.com/facilities/facility/details/Mill-Creek-Streamway-Park-40?PREVIEW=YES) says **dawn to dusk year-round** for Mill Creek Streamway Park. This may support KC3's `dawn_to_dusk` rule only after the specific park/access-point identity is resolved. The cited Northgate closure is location-specific and must not be generalized to these Lenexa points. |
| H27/H33/H37/H41/H42/H44 | No Hours proposal: place identity, category or public access remains unresolved. City Hall, Rec Center and department desk hours are not park hours for P27/P42. |

## Review queue and limits

1. Keep all selected Place and Hours rows Pending, `Places!P/R` blank and
   `Hours!D:N` blank. P39's owner Exclude and P26's separate Electric Park
   identity are unchanged. No KC3 seed ID is proposed here.
2. Resolve P27's wrong park/point, P29/P57 and P37/P65 duplicate candidates,
   P31's small-park point, P33/P44 current identity, P41/P42 category and
   location, and P47–P49 linear-park representation before Ready. Recheck
   current facts and site access at the attended review.
3. Before editing any Place field or schedule from a public page, record the
   row-specific HTTPS URL, actual review date, explanatory notes and permitted
   reuse basis. Reconcile any future matched KC3 UUID and `updated_at` at the
   publication gate. This packet grants no Ready, staging, publication, cutover
   or merge approval.

Validation: read the exact 20 Place, Hours and Sources rows by Overture UUID;
verified statuses/blank cells and source-license tags; queried official city
boundaries for all 20 snapshot points; screened all 462 workbook points for
150 m neighbors and exact same-city/same-address pairs; calculated 13 city
display-point comparisons and the cited workbook pair distances; inspected the
linked primary pages or indexed variants. No application, database, import,
staging, publication or workbook-write command was run. External duplicate
clearance, entrances, correction rights and flagged current operation remain
open.
