# Tier M: why the first no-match search per run is slow

Date 2026-12-02, tier M snapshot `M-47fc68d2-202612011313`, build `e485d91c7a` (performance branch, `main` at `f7e65e5fe1`, and [#11434](https://github.com/open-mercato/open-mercato/pull/11434) at `56f4455b9d`; that PR was merged afterwards as `108985f0c9` on top of `f7e65e5fe1`). Ad-hoc experiment with a short script that logs in with the perf users and calls `GET /api/customers/people?page=1&pageSize=20&search=<term>`, the same request as `search.list:noHit`. It is not a load run and has no report of its own. The finding was filed afterwards as #11482.

## Result

The fix in #11434 skips the slow text filter only when `search_tokens` holds rows of the entity type `customers:customer_entity` for the user's organizations. A freshly restored tier M snapshot has none, so every uncached no-match search runs the slow filter. One write to the organization creates those rows, and from then on the fix works.

## Evidence

1. **Restore, fresh app, no writes** (seeded data only). Time of the first request per user and term:

   | Request | Time |
   |---|---|
   | admin, no-match term A | 143.6 s |
   | same request again | 0.26 s |
   | employee, same term | 134.5 s |
   | admin, a term that does not exist in tier M data | 133.1 s |
   | admin, four more distinct no-match terms from the tier M catalog | 130.6 s to 137.1 s each |
   | any of them repeated | 0.24 to 0.29 s |

   The repeats are served by the API response cache: Redis gained `cache:tenant:<id>:key:k:<hash>` entries after the first request of a fresh term. Postgres log: two statements per slow request, a `count(*)` of 65 to 88 s and the list query of 67 to 100 s, both with correlated `search_tokens` subqueries.
2. **The probe finds nothing.** The probe from `hasSearchTokensInListScope` in `packages/core/src/modules/customers/api/utils.ts` (`select 1 from search_tokens where entity_type = 'customers:customer_entity' and tenant_id = ... and organization_id in (...) limit 1`) returned 0 rows in 0.5 ms (index-only scan). The same check for `customers:customer_person_profile`, `customers:customer_company_profile`, `customers:customer_deal` and `customers:customer_comment` found rows. `resolveListSearchEntityIds` gets `false` from the probe and returns `null`, so the text filter runs. The people and companies routes pass `listEntityType: E.customers.customer_entity`.
3. **One write changes it.** After `POST /api/customers/people` (201, 0.4 s) the `customers:customer_entity` rows existed within 1 s (10 rows counted, capped). Three new no-match terms then took 122 ms, 129 ms and 114 ms.

## What it explains

- The first no-match search of every baseline run (4 of 4, 88 to 100 s on the server) ran before the first write journey created those rows. The 50 measured ones ran after it, which is why their p50 is about 100 ms. The smoke runs had no slow one; that agrees with writes running before the no-match search there, but the order was not checked.
- The no-match numbers in the tier M baselines describe the state after the first write. They do not show the cost of a no-match search on a dataset that was only seeded or reindexed.

## What it does not show

- Where the `customer_entity` tokens come from (live indexing on write, *inferred*; the `search.ts` of the customers module lists the person and company profile entities, not `customer_entity`), and whether a production dataset has them in every organization.
- The Companies list: same code and same `listEntityType`, not measured.
- A fix. Probing the entity types that the token lookup actually queries is a direction, *not tested*.
- The seed: the tier S and tier M seeds do not create these rows, so a fresh snapshot always starts in the slow state.

## Validation of the profile-entity probe (experimental, not for a PR)

Build `f4c614f677` (branch `perf/m-main-probefix`, local only) changes the `listEntityType` of the People list to `customer_person_profile` and of the Companies list to `customer_company_profile`. On a fresh tier M restore with no write: first People no-match search 0.71 s (unpatched: 130 s), Companies 2.7 s, later ones about 0.12 s. Baseline `2026-12-02-M-baseline-probefix-r1`: `search.list:noHit` p50 106 ms, p95 207 ms, max 278 ms, 0 errors in 8,800 requests; other endpoints unchanged. This confirms the cause. Whether this is the right fix (for example indexing `customer_entity` instead) is for the module owner; the patch only shows that the probe target is the gap.
