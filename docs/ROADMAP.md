# Roadmap

This file tracks project state. It should describe what is finished, what is being worked on, and what is likely next.

## Current Objective

The broader third-space data model now records independent suitability,
social/activity, financial-access, and private intake classifications. New
Google discoveries remain outside the MVP public RPCs pending review. This is a
data-model milestone; it does not close KC3-37's source-rights or launch gate.

KC3-35's operator workflow is implemented and merged; its previously stale
Notion status is reconciled with repository completion evidence. Accessibility
work is on hold at the Product Owner's request as of 2026-10-02. KC3-34 continues
to govern the remaining KC3-21/KC3-23 release gate when work resumes. Before
production deployment, KC3-37 must resolve the completed KC3-36 provider-content
rights audit; the current Google-backed storage/display architecture is not
cleared for launch. On 2026-10-02 the Product Owner selected Overture as the
starting source with spreadsheet review and independently maintained hours.

## In Progress

- [ ] Pilot the reusable AI Operations Standard on several real KC3 tickets,
  recording criterion evidence, fresh-context review findings, and owner approval
  decisions. Verify whether GitHub can enforce both existing CI jobs as required
  checks; do not claim merge enforcement until a failing-check attempt is blocked.
- [ ] KC3-37: Sourcing/remediation preparation started 2026-10-02. Ticket and
  audit reviewed; aggregate read-only local inventory executed; phased plan in
  `docs/KC3_37_REMEDIATION_PLAN.md`. Overture was selected by the Product Owner.
  A 462-row workbook with separate verification/missing flags and a tested
  CSV preview/private staging boundary are prepared for attended review; see
  `docs/OVERTURE_REVIEW.md`. Current database records remain unchanged.
  A synthetic end-to-end rehearsal of the implemented staging and offline
  planning path passed in a disposable Supabase project on 2026-10-29; see
  `docs/KC3_37_SYNTHETIC_REHEARSAL.md`. It did not publish or retire records.
  Overture sampling found 462 raw category candidates across the three target
  postal localities; coverage/quality and hours limits are recorded in
  `docs/KC3_37_SOURCE_EVALUATION.md`. Direct Foursquare sampling is deferred at
  the Product Owner's request because its portal requires account access.
  Implementation must resolve provenance, retention, attribution, navigation,
  and applicable use/account permissions while preserving KC3 enrichment.
  Reconciled directory cutover, Google/history/secondary-copy retirement,
  source/attribution/navigation display, and adapted operator eligibility remain
  open after the review. No research threshold is a publication rule.
  A private reviewed-source ledger, per-place publisher, Google write retirement,
  public source gate, operator source eligibility, and attribution copy are now
  fixture tested. The review contract also supports verified park-only
  `dawn_to_dusk` hours with server-calculated transitions. This source gate is
  combined with the separate MVP publication and hours-review gates. No actual
  workbook row has been published. Exact target reconciliation, correction-history
  disposition, secondary-copy retirement, native
  verification, and production clearance remain open. KC3-39 and final
  content-rights/privacy declarations remain gated.
  On 2026-11-11 the 266 unsupported Ready markings were removed in a new
  review copy: 445 Places are Pending, 17 Exclude, and zero Ready. The Product
  Owner selected one source ID for each of 17 Dutch Bros/Scooter's label pairs,
  kept the two Lenexa Public Market merchants separate, approved three
  same-site seed ID links, and reserved Downtown Olathe's link pending review.
  Exact IDs and remaining evidence limits are in
  `docs/KC3_37_READY_EVIDENCE_AUDIT_2026-11-11.md` and
  `docs/KC3_37_OVERTURE_IDENTITY_DECISIONS_2026-11-11.json`. No staging or
  publication occurred.
  Read-only evidence screening for all 15 seed candidates is recorded in
  [batch 1](KC3_37_OVERTURE_EVIDENCE_BATCH_2026-11-18.md),
  [batch 2](KC3_37_OVERTURE_EVIDENCE_BATCH_2_2026-11-18.md), and
  [batch 3](KC3_37_OVERTURE_EVIDENCE_BATCH_3_2026-11-18.md). These are
  2026-11-18 observations and proposed review inputs; all cited Place and Hours
  rows remain Pending. Fresh attended fact, rights, target, and approval checks
  remain required before any Ready or publication decision.
  A read-only correction-history review found no rows in the now-reset running
  KC3 database; original snapshots still need access and field-level review.
  Two detached PostgreSQL volumes remain uncounted. The bounded audit procedure
  in `docs/KC3_37_DETACHED_VOLUME_AUDIT_PROPOSAL.md` awaits a data-owner decision;
  no copy or recovery has occurred. Neither finding clears the rights gate.
  Client checks now reject malformed public dates/timestamps, format Kansas
  City transition times consistently, and recover from attribution-link errors.
  A disposable local project also supports the full database and anonymous HTTP
  suites without resetting curated KC3 data; native rechecks remain open.
  Post-cutover operator regression coverage now exercises reviewed-publication
  eligibility, protected writes, stale edits, correction evidence, and
  cancellation. Attended checks on the eventual curated dataset and live
  service-role API remain open; see the remediation plan.
  Post-cutover pgTAP and
  anonymous HTTP fixture coverage now exercises every public RPC, stale weekly
  hours, authorization, and Google exclusion. Internal fixture checks cover
  unknown hours and dawn-to-dusk transitions while the separate MVP gate keeps
  those fixtures private.
  Review safeguards now require the exact API base URL in the publication
  confirmation and enforce the three-city time zone on staged records through
  a forward migration. Synthetic tests do not authorize any real publication.
- [ ] KC3-34: Complete user-attended VoiceOver and TalkBack verification for the
  KC3 place discovery/detail experience, implement and recheck any resulting
  fixes, and record spoken evidence for the KC3-21/KC3-23 closeout gate.
  **On hold by Product Owner request, 2026-10-02.** The
  2026-09-26 TalkBack pass fixed and rechecked ordinary-card address and compact
  KC3-summary speech, and recorded search/filter/detail/Back/no-match evidence.
  A 2026-09-29 attended follow-up confirmed the below-fold Regular hours and
  About this information speech, but the emulator's 180-second recorder limit
  prevented retaining the attempted clips. A short, segmented Android evidence
  pass remains for the unrecorded checkpoints. VoiceOver requires a physical
  iPhone because Apple does not provide it in iOS Simulator.
- [ ] KC3-23: Final automated verification and live Expo Web and iOS Simulator
  functional smoke passes complete; milestone closure remains blocked by the
  KC3-21 native accessibility checks. See `docs/MVP_VERIFICATION.md` for evidence
  and closeout requirements.
- [ ] KC3-21: Web keyboard/responsive checks, native interaction and large-text
  checks, and accessibility fixes verified; spoken screen-reader checks remain
  open under KC3-34.

## Next

- [ ] Build an attended, source-agnostic operator for the new KC3-owned
  classifications and discovery checklist, with reviewed changes and constrained
  privileges. The current place-detail editor remains Google-specific.
- [ ] Reconcile reviewed Overture candidates into canonical places under KC3-37,
  preserving private publication and independently sourced hours; assess existing
  records against the expanded third-space/MVP checklist before reasserting
  eligibility.
- [ ] Design any public social/activity/cost filters and event system only after
  separate product approval; keep the current client MVP unchanged.
- [ ] Resolve the Boba Tea area-only identity/address only if authoritative
  evidence establishes the exact physical place. Do not infer a mall tenant or
  silently normalize it in the UI.
- [ ] Decide whether KC3 needs an explicit parent, tenant, or related-location
  model for legitimate host/tenant and adjacent-place relationships. Do not use
  client name/proximity heuristics to merge records.
- [ ] Keep unrestricted raw Google payload retention disabled; require a new
  privacy/licensing/access decision before adding it later.
- [ ] Define the Google import workflow and any later curated seed expansion.
- [ ] Select hosting and release tooling when deployment work is approved.

## Later

- [ ] Evaluate post-MVP product ideas only after the first MVP boundary is
  approved.
- [ ] Consider a separate web frontend only if requirements such as public search
  discoverability justify it.
- [ ] Consider more autonomous delivery orchestration after the supervised
  workflow is proven and repeatable.

## Completed

- [x] 2026-11-15: Kept one compact `AGENTS.md` entry point, routed detailed
  standards on demand, and added staged-file formatting/lint and credential
  checks with CI coverage. Human review and database target checks remain
  required; the AI Operations Standard pilot continues separately.
- [x] 2026-11-05: Drafted a portable two-layer AI Operations Standard and KC3 software
  adapter with task permissions, independent review, handoff, release decision,
  and bug-response records. Added a PR evidence template. No hosting, monitoring
  subscription, production access, or automated orchestration was added.
- [x] 2026-10-29 attended third-space operator: private source-agnostic
  discovery review, canonical review start with explicit provenance, nullable
  KC3 classification editing, optimistic concurrency, and an hours-change
  eligibility revision that pauses public visibility until review. The Google
  importer loses publication-column write privilege. See
  `docs/THIRD_SPACE_OPERATOR.md`. Overture rights/cutover and release gates stay open.
- [x] Expanded the third-space data foundation with six broad venue types,
  independent work/hangout/social suitability, overlapping social and financial
  access facts, two structured activity classifications, private discovery
  records, and a separate MVP publication gate. Existing public records and the
  local seed retain visibility; new Google imports begin private. Database and
  application contract tests cover the migration.

- [x] 2026-10-03 background readiness: offline Overture reconciliation planner
  and exact protected-snapshot verification, bounded/cancellable anonymous
  list/detail requests, and expanded HTTP authorization regression coverage.
  The planner requires explicit mappings and never publishes, merges, clears
  hours, or retires records; see `docs/OVERTURE_RECONCILIATION.md`. KC3-37
  cutover and all release gates remain open.

- [x] KC3-36 (Notion board): Audit Google Maps/Places launch data rights and
  attribution. The 2026-10-02 audit inventories every provider field and copy,
  checks current Google/Apple sources, identifies release blockers, and gives
  field-level dispositions plus a concrete KC3-37 remediation handoff. Audit
  completion does not clear production use; see
  `docs/KC3_36_PROVIDER_CONTENT_AUDIT.md`.
- [x] Canonical-correction work (historically labeled KC3-36 in the repository,
  separate from the board's rights audit) adds an attended workflow for name,
  address, address precision, and place type; requires authoritative HTTPS
  evidence, observation date, notes, reviewed diff, exact confirmation, and
  optimistic concurrency; atomically appends immutable before/after evidence;
  and cannot mutate city, provider data, lifecycle, details, hours, overrides,
  or relationships. The first local run applies sourced corrections for
  Kickapoo Park, Heritage Forest Park, and Raven Ridge Park while preserving
  provider values and three immutable audit rows; it also fixes ISO timestamp
  compatibility found by the real CLI path. Boba Tea remains evidence-blocked,
  and Hermetheus remains a cafe pending explicit relationship modeling.
- [x] KC3-35 operator curation workflow searches and distinguishes active
  provider-backed places, creates or updates the existing KC3 detail contract
  with explicit unknown and verification semantics, requires a reviewed
  before/after confirmation, rejects stale edits, and enforces a constrained
  database ownership boundary that cannot mutate provider-owned fields. Merged
  in PR #18 on 2026-09-24 (America/Chicago), with both CI jobs passing.
  Rechecked on 2026-10-02 and synchronized to the previously stale Notion
  ticket; see `docs/PLACE_DETAILS_OPERATOR.md` for the evidence.
- [x] KC3-33 exercises every record from a fresh bounded 160-place provider run
  through summary, detail, and applicable discovery paths; fixes stable filter
  ordering, narrow-dialog entry focus, Web Back restoration, duplicate-location
  accessible names, map query duplication, and external-action recovery; proves
  missing/approximate/unverified states remain intentional; and records broader
  source and related-location findings as non-release-blocking follow-ups. No
  release-critical regression was found; KC3-34 remains the spoken accessibility
  gate.
- [x] KC3-31 implements responsive summary/detail discovery, richer filters,
  state-preserving navigation, accessible states, and practical Web/iOS/Android
  behavior; native passes found and fixed iOS text scaling, Maps routing,
  filter-modal safe-area/large-text reflow, Android list restoration, and Android
  external-link invocation. User-attended VoiceOver/TalkBack work moved to
  KC3-34 without being removed from the release gate. This delivery also absorbs
  KC3-32's approved discovery and filtering scope; Open late and Recently
  verified remain unapproved follow-on ideas rather than incomplete KC3-32 work.
- [x] KC3-30 expands the anonymous public summary/detail contract with structured
  address precision, effective regular hours and source-specific freshness,
  KC3-owned suitability fields, and separate nullable drive-thru values while
  retaining least-privilege RPC-only access.
- [x] KC3-29 reviews the real 164-place snapshot and approves the field-to-
  surface matrix, compact list cards, place-detail hierarchy, navigation,
  filters, regular-hours/open-state behavior, unknown/unavailable/stale copy,
  separate drive-thru concepts, representative-record walkthrough, and mobile,
  Web, and accessibility contract for KC3-30 and KC3-31.
- [x] KC3-28 proves the bounded Google import is repeatable and ownership-safe;
  verifies provider refresh, missing/closed/malformed/interrupted behavior and
  timestamp boundaries; exercises the anonymous RPC and production filters at
  164-record volume; records passing local and hosted application/database
  checks; and received Product Owner approval on 2026-09-21.
- [x] KC3-27 constructs and audits the first provider-backed local MVP dataset:
  all 18 city/category queries attempted, 162 canonical places stored, 161
  provider-backed, 14 representative seeds atomically reconciled, caps and gaps
  recorded, no material duplicate/source/hours/ownership issue left unresolved,
  and the anonymous RPC plus Expo Web and iOS Simulator verified against real
  data.
- [x] KC3-26 verifies the KC3-24/KC3-25 Google-owned persistence path for
  ordinary, closed, split, overnight, unchanged, changed, missing, and failed
  weekly-hours refreshes; distinguishes provider freshness from KC3 verification;
  and confirms the existing schema and atomic importer require no expansion.
- [x] KC3-25 adds a bounded, dry-run-first Google Places CLI; exact KC3-24 field
  masks and normalization; continuation handling; stable identity refreshes; a
  constrained transactional server-only write boundary; ownership-preserving
  database behavior; sanitized summaries; offline provider/error tests; and
  documented operator usage without client credentials or live CI calls.
- [x] Google Places ingestion contract defines the exact MVP field mask, source
  ownership, deterministic comparisons, duplicate/new/move/closure semantics,
  regular-hours normalization, non-destructive overrides, timestamps, and atomic
  refresh behavior; supporting schema and fixtures added without an importer or
  API calls (KC3-24).
- [x] GitHub Actions CI installs locked dependencies, checks application quality
  and all Expo exports, and verifies local Supabase reset, pgTAP, database lint,
  and live RPC tests without production credentials. Hosted passing and
  intentional-failure runs verified; temporary probe removed (KC3-22).
- [x] Live client-to-RPC smoke suite verifies all 15 seeded places, exact raw
  five-field serialization, production data-layer results, and explicit anonymous
  base-table denial; local prerequisites and failure guidance documented (KC3-20).
- [x] Repository initialized
- [x] Initial working stack approved: TypeScript, React Native/Expo, Expo Web, and
  Supabase/PostgreSQL.
- [x] Repository-centered roles and supervised delivery workflow documented.
- [x] Documentation gap analysis completed against the 2026-08-19 conversation
  context.
- [x] MVP place data model approved.
- [x] Initial Supabase migration authored with RLS enabled and no permissive
  policies.
- [x] Defensive repository security review completed; deny-by-default grants,
  signup closure, and credential ignore rules added.
- [x] pgTAP regression coverage and PostgreSQL lint commands added for the
  approved MVP data model.
- [x] Initial Supabase schema hardened, tested, approved, and merged.
- [x] Transactional, rerunnable local MVP seed added, reviewed, and merged with 15
  representative Lenexa, Overland Park, and Olathe places and seed-specific
  regression coverage.
- [x] Anonymous public place boundary approved and implemented as a read-only RPC
  limited to active place IDs, names, cities, addresses, and place types, with
  dedicated-role, RLS, privilege, status, column, and write-denial tests.
- [x] List-first Expo MVP approved with an anonymous place list, client-side name
  search and city/place-type filters, loading/empty/error states, and no map,
  accounts, writes, hours, or place-detail screen.
- [x] Prioritized implementation and historical tickets captured in the KC3
  Notion tracker while retaining this roadmap as the source of truth.
- [x] Expo SDK 57 TypeScript application scaffolded with a documented `src/` and
  `tests/` structure, Node/npm pinning, Jest, ESLint, Prettier, strict typechecking,
  and verified Web/iOS/Android export commands.
- [x] Expo-safe public Supabase client configured with documented public
  environment variables, sanitized validation, an exact five-field RPC type,
  focused unit coverage, and no privileged client credentials (KC3-15).
- [x] Typed public-place data layer implemented over `list_public_places()` with
  ordered exact-field results, explicit empty behavior, sanitized application
  errors, and focused client-level tests (KC3-16).
- [x] Responsive public place-list screen implemented with ordered four-field
  rows, human-readable place types, explicit loading and empty states, sanitized
  error recovery, retry behavior, and focused component coverage (KC3-17).
- [x] Client-side place-name search and derived city/place-type filters
  implemented with AND behavior, local clearing, a distinct no-match state, no
  additional database calls, and focused unit and interaction coverage (KC3-18).
- [x] List-first automated UI coverage verified and strengthened for successful
  mixed-case search, independent combined filters and resets, selected controls,
  and exclusion of IDs and unapproved runtime fields (KC3-19).

## Deferred / Rejected

Use this section for ideas intentionally postponed or rejected so they are not repeatedly rediscovered.

- Lyfe project implementation is parked while KC3 establishes the initial
  product-to-deployment workflow.
- User accounts, user submissions, freshness reports, "I'm working here" status,
  notifications, community/social features, complex moderation, and real-time
  occupancy are not approved MVP work. They remain tentative future ideas.
- Autonomous multi-agent orchestration is not required for the initial workflow.

## Known Bugs / Issues

- KC3-34 tracks the outstanding user-attended VoiceOver and TalkBack passes. The
  practical iOS and Android interaction and large-text checks are complete; see
  `docs/ACCESSIBILITY_REVIEW.md` for the partial 2026-09-26 TalkBack evidence,
  the remaining spoken checks, and the physical-iPhone VoiceOver requirement.
