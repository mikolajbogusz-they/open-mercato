# Perf round 1: tier S and tier M on `vps-8c16g`

Written 2026-12-02. Scope: smoke and baseline on tier S; smoke, baselines, step, interference, stress and soak on tier M. Build under test for most tier M phases: main at `f7e65e5fe1` plus #11434 (`e485d91c7a`, "main + #11434"; #11434 has since merged as `108985f0c9`).

## Deviations and limits (read first)

- One SUT VPS (8 shared vCPU, 16 GB), k6 on a laptop over Wi-Fi through a VPN exit node (RTT p50 about 75 ms). Every report is flagged "Network was noisy". Compare server-side p95 (Caddy), not k6 latencies.
- One run per phase except the baselines (two) and stress (two, the second with a lower knee). No repeat of step, interference or soak.
- Tier L does not fit this hardware and was not run.
- The app runs as one Node process, as shipped.
- Recovery after overload could not be evaluated: every stress run aborted (error rate > 20%) before its recovery window.
- The root cause of two items below is inferred, marked as such.

## Ranked findings

| # | Pri | Finding | Evidence |
|---|---|---|---|
| 1 | P1 | The single app process saturates at about 25–30 VUs and fails at about 40. The event loop is the limit, not CPU (app CPU at most 1.2 cores of 8). | Step (read p95 583 ms → 1.7 s → 9.7 s over steps 1–3, errors 0.06% / 0.32% / 1.56%, abort at 23.7% near 42 VUs, event loop utilization 100% peak); stress (abort at 26.7% with 45 VUs) and stress-gentle (abort at 20.5% with 40 VUs) agree. Soak at 15 VUs still shows 10 s event loop stalls (delay p99 peak 9.5 s) and p95 of 4.2–4.6 s on cheap shell calls. |
| 2 | P2 | Encrypted sorts take about 10 s on tier M for people (name 10.5 s, primary email 10.3 s) and 6 s for deal title; companies by name is fast (about 120 ms). While one runs, the shared event loop serves nothing else, which matches the soak stalls (the link between the sorts and the stalls is inferred from matching durations, not measured). | Baselines r1/r2, soak, probe-fix baseline. |
| 3 | P2 | Common-term and global search have 17–22 s outliers (`search.list:common` p95 18–22 s, `search.global` max about 21 s). The `search_tokens` table (about 17 GB, inferred from the seed size) does not fit in memory; auto_explain shows 53k–187k buffer reads, 6–21 s of I/O, for index scans (inferred cause: cold reads). | Baselines, soak (section 6). |
| 4 | P2 | #11434's no-match shortcut works only after the first write. On seeded or reindexed data the first no-match search ran the slow text filter (84–130 s). Cause established: `hasSearchTokensInListScope` probes `customers:customer_entity`, which `search.ts` does not index; one `POST /api/customers/people` creates those tokens. Two-line experiment (probe the profile entity types) gives 0.7 s on the first request; not a proposed patch. | `2026-12-02-M-no-match-token-probe.md`, baseline `probefix-r1`. The comment on #11434 still says "Cause: not established" and is outdated. |
| 5 | P3 | Deal interaction counts/lists and deal stage transition queries are the top statements by total time in the soak (60–154 s each over 4 h; the deal id is a row filter, not an index condition). | Soak section 6. |
| + | positive | Deals map went from 13 s to 0.85 s p50 (#11439 effect, tier M baselines vs smoke). Interference is small: read p95 417 → 923 → 363 ms with a 100-row bulk update running, 0.03% errors, bulk done in about 71 s, BullMQ waiting 1. Soak at 15 VUs for 4 h 8 min: 0.07% errors, no leak (heap flat, queue and connections flat, app working set plateau at about 1.5 GiB, Redis 7 → 25 MiB still creeping up). |

Other open questions: the calendar month p50 of 5.7 s in the main smoke (against about 0.5 s in baselines) has no established cause; the failing writes in the soak (0.3–1.8%) were not classified by status code.

## Issues filed (2026-12-02)

| Finding | Issue |
|---|---|
| 1 Single-process saturation | #11483 |
| 2 Encrypted sorts | #11486 |
| 3 Search outliers | #11484 |
| 4 No-match gate | #11482 |
| 5 Deal queries | #11485 |

## Runs

| Phase | Run |
|---|---|
| Tier S smoke / baselines | `2026-11-30-S-smoke-smoke`, `2026-11-30-S-baseline-r1`, `-r2` |
| Tier M smoke (without fixes / preview with fixes / main) | `2026-12-01-M-smoke-smoke`, `2026-12-01-M-smoke-fixes`, `2026-12-01-M-smoke-main-smoke` |
| Tier M baselines | `2026-12-01-M-baseline-fixes-r1`, `-r2`, `2026-12-01-M-baseline-main-r1`, `-r2`, `2026-12-01-M-baseline-probefix-r1` |
| Step | `2026-12-01-M-step-main-step` |
| Interference | `2026-12-02-M-interference-main-intf` |
| Stress | `2026-12-02-M-stress-main-stress`, `2026-12-02-M-stress-main-stress-gentle` |
| Soak | `2026-12-02-M-soak-main-soak` |

## Remaining gaps in this round

1. Recovery after overload was not evaluated: both stress runs aborted before the recovery window. Needs a stress profile that holds about 25–30 VUs, then drops.
2. The `browser` scenario was not run on the VPS, so there are no Web Vitals (LCP, INP, CLS) for tier S or M.
3. Every report is flagged "Network was noisy" (laptop on Wi-Fi through a VPN exit node). A rerun from a wired laptop or a generator VPS would make comparisons more reliable.
4. Optional: a disk benchmark (the VPS disk is a non-rotational QEMU virtual disk; the physical medium and its speed are unknown), and a soak at the knee (30 VUs) instead of half of it.

## Retest plan after the fixes

Each run starts with `perf/bin/perf restore --tier M` and is compared with `perf/bin/perf compare` against the matching main baseline (`2026-12-01-M-baseline-main-r1` and `-r2`), from the same generator location. Run the baseline twice (r1, r2) when the fix changes more than one tag.

| Issue | Rerun | What should change | Target in the issue |
|---|---|---|---|
| #11482 no-match gate | First no-match People and Companies search on a fresh restore with no prior write (manual request, then a baseline) | First request about 0.1–1 s instead of 84–144 s | under 1 s |
| #11485 deal queries | Baseline, then a soak (or the shorter mixed run) and the pg_stat_statements table | The `customer_interactions` and stage-transition statements drop; `deals.list:summary`, `deals.list:list`, `heavy.deals.summary:*` and `heavy.deals.map` p95 fall | statements under about 20 ms mean |
| #11484 search outliers | Baseline | `search.list:common` p95 (now 18–22 s), `search.global:query` p95 (now 6.3 s) | under 2 s and under 3 s |
| #11486 encrypted sorts | Baseline | `heavy.encrypted.sort:*` p95 (now 10.5 s people, 6 s deals) | people by name under 1 s; sort order unchanged |
| #11483 single process | Step (then stress with recovery, then a soak at the knee) | Saturation and error knee above about 30 VUs; event loop delay and the `shell:*` tail in the soak | step reaches 50 VUs before saturation |

Order: #11482, #11485, #11484 and #11486 can be checked on baselines in any order. The step and soak reruns for #11483 only show a change once #11486 is fixed (the sorts are the suspected stall source, inferred), so run them last. Record the build SHA of each fix in the run, and keep one run per phase unless the result is borderline.

## Not done

A tier M baseline on main before #11434; a recovery measurement; any run with k6 on a wired connection or a generator VPS; a run with more than one app process (the finding 1 limit was not tested against horizontal scaling).
