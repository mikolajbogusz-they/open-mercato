# Perf report: 2026-12-01-M-smoke-smoke

## 1. Environment

| Item | Value |
|---|---|
| Run | 2026-12-01-M-smoke-smoke |
| Scenario / profile | smoke / smoke |
| Tier / dataset | M (anchor 2026-12-01, age 0 d, snapshot M-47fc68d2-202612011313) |
| Git SHA | c6b7e7f81c2d13deb463cba3aafa3e6f116ca020 |
| Image | sha256:930e9106d7ba3e6e3817b5feeb493338e5aaadf48bb66deb28a7ca6f31a5132f |
| Migration head | 37868d0c05f7dd75 (latest Migration20261127212933_customers) |
| Env hash | 11266ab24421085f218aa3c8be05c237821987e0c195a38460881ca1735641a2 |
| Notable overrides | OM_INIT_SUPERADMIN_EMAIL=superadmin@perf.local, TENANT_DATA_ENCRYPTION=true, ENABLE_CRUD_API_CACHE=true, NODE_ENV=production, RATE_LIMIT_LOGIN_IP_POINTS=10000, TELEMETRY_SAMPLING_RATIO=0.01, DB_POOL_MAX=20, DB_POOL_MIN=2, NODE_OPTIONS=--max-old-space-size=4096, WORKER_DB_POOL_MAX=8, WORKER_NODE_OPTIONS=--max-old-space-size=2048, REDIS_MAXMEMORY=1gb, PG_MAX_CONNECTIONS=100, PG_SHARED_BUFFERS=2GB, PG_EFFECTIVE_CACHE_SIZE=6GB, PG_WORK_MEM=32MB, PG_MAINTENANCE_WORK_MEM=512MB |
| Hardware | vps-8c16g nproc=8 memBytes=16361058304 disk_sda=ssd kernel=Linux 7.0.0-44-generic dockerCpus=8 dockerMemBytes=16361058304 |
| Generator | laptop-kris-home-wifi-tsexit, RTT p50 71.52 ms / p95 80.72 ms before the run, p50 71.01 ms / p95 76.83 ms after |
| k6 | k6 v1.8.2 (commit/682f083071, go1.26.4, linux/arm64) |
| Window | 2026-12-01T13:17:57.072Z → 2026-12-01T13:23:39.701Z |
| Modules | 77 static (10 env-gated not counted) |

## 2. Summary

> k6 exited with code 99 (a threshold or safety abort fired).

- Saturation point: step smoke (3 VUs): error rate 1.75% > 1.00%
- Worst endpoints by p95: `search.list:noHit` 60.0 s, `heavy.deals.map:page` 26.3 s, `heavy.bulk.owner:post.100` 24.9 s
- Error budget: 515 requests, 1.75% errors, 0.00% optimistic-lock conflicts
- Server-side p95 at the proxy (Caddy, excludes the generator network): run 5564 ms avg / 10.0 s ms peak; step smoke 5564 ms avg / 10.0 s ms peak
- Generator is remote (RTT p50 71.52 ms): k6 latencies include the network path; compare rounds on the server-side p95 above.
- **Network was noisy:** RTT p95 80.72 ms before the run; RTT p95 76.83 ms after the run. Treat k6 latencies of this run as unreliable; re-run if the server-side p95 does not explain the result.
- Previous comparable run: none

## 3. Latency per tag

Reference lines (non-failing): read p95 < 500 ms, errors < 1.00%. Warmup excluded. Source: k6 CSV output.

### Load steps

| Step | VUs | Requests | Req/s | Read p95 ms | Errors | Started |
|---|---|---|---|---|---|---|
| smoke | 3 | 515 | 1.5 | 3796 | 1.75% | 2026-12-01T13:17:58.000Z |

### All measured steps

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | read | all | 3 | 204 | 494 | 520 | 526 | 0.00% | 0.00% | – |
| companies.list:definitions | read | all | 3 | 180 | 397 | 417 | 421 | 0.00% | 0.00% | – |
| companies.list:dictionary.lifecycle-stages | read | all | 3 | 212 | 355 | 367 | 371 | 0.00% | 0.00% | – |
| companies.list:dictionary.sources | read | all | 3 | 254 | 359 | 368 | 371 | 0.00% | 0.00% | – |
| companies.list:dictionary.statuses | read | all | 3 | 176 | 351 | 367 | 371 | 0.00% | 0.00% | – |
| companies.list:list | read | all | 6 | 380 | 2486 | 3015 | 3147 | 0.00% | 0.00% | over ref |
| companies.list:perspectives | read | all | 3 | 176 | 491 | 519 | 526 | 0.00% | 0.00% | – |
| company.360:counts | read | all | 3 | 192 | 550 | 582 | 589 | 0.00% | 0.00% | over ref |
| company.360:detail | read | all | 3 | 396 | 984 | 1036 | 1049 | 0.00% | 0.00% | over ref |
| company.360:dictionary.lifecycle-stages | read | all | 3 | 165 | 488 | 517 | 524 | 0.00% | 0.00% | – |
| company.360:dictionary.sources | read | all | 3 | 165 | 488 | 517 | 524 | 0.00% | 0.00% | – |
| company.360:dictionary.statuses | read | all | 3 | 168 | 488 | 516 | 524 | 0.00% | 0.00% | – |
| company.360:people | read | all | 3 | 275 | 499 | 519 | 524 | 0.00% | 0.00% | – |
| company.360:planned | read | all | 3 | 182 | 551 | 583 | 592 | 0.00% | 0.00% | over ref |
| company.360:roles | read | all | 3 | 145 | 547 | 583 | 592 | 0.00% | 0.00% | over ref |
| company.360:tab.addresses | read | all | 3 | 291 | 382 | 390 | 392 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | all | 3 | 267 | 380 | 389 | 392 | 0.00% | 0.00% | – |
| company.360:tab.customer_accounts | read | all | 3 | 213 | 319 | 328 | 331 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | all | 3 | 318 | 385 | 390 | 392 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | all | 3 | 467 | 698 | 719 | 724 | 0.00% | 0.00% | over ref |
| company.360:tab.eudr | read | all | 3 | 224 | 320 | 328 | 331 | 0.00% | 0.00% | – |
| company.360:tab.files | read | all | 3 | 272 | 380 | 390 | 392 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | all | 3 | 268 | 380 | 390 | 392 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | all | 3 | 232 | 321 | 329 | 331 | 0.00% | 0.00% | – |
| company.360:timeline | read | all | 3 | 210 | 609 | 644 | 653 | 0.00% | 0.00% | over ref |
| dashboard:layout | read | all | 3 | 182 | 186 | 186 | 186 | 0.00% | 0.00% | – |
| dashboard:widget.customer-todos | read | all | 3 | 292 | 341 | 345 | 346 | 0.00% | 0.00% | – |
| dashboard:widget.new-customers | read | all | 3 | 230 | 248 | 250 | 250 | 0.00% | 0.00% | – |
| dashboard:widget.new-deals | read | all | 3 | 209 | 218 | 218 | 218 | 0.00% | 0.00% | – |
| dashboard:widget.next-interactions | read | all | 3 | 224 | 227 | 227 | 227 | 0.00% | 0.00% | – |
| deal.detail:comments | read | all | 3 | 265 | 276 | 277 | 278 | 0.00% | 0.00% | – |
| deal.detail:companies | read | all | 3 | 164 | 202 | 206 | 207 | 0.00% | 0.00% | – |
| deal.detail:detail | read | all | 3 | 413 | 438 | 440 | 440 | 0.00% | 0.00% | – |
| deal.detail:interactions | read | all | 3 | 89.6 | 105 | 107 | 107 | 0.00% | 0.00% | – |
| deal.detail:people | read | all | 3 | 157 | 190 | 193 | 194 | 0.00% | 0.00% | – |
| deal.detail:planned | read | all | 3 | 312 | 352 | 356 | 356 | 0.00% | 0.00% | – |
| deals.list:definitions | read | all | 3 | 195 | 275 | 282 | 284 | 0.00% | 0.00% | – |
| deals.list:list | read | all | 6 | 458 | 647 | 689 | 699 | 0.00% | 0.00% | over ref |
| deals.list:perspectives | read | all | 3 | 195 | 249 | 254 | 255 | 0.00% | 0.00% | – |
| deals.list:pipelines | read | all | 3 | 172 | 290 | 301 | 304 | 0.00% | 0.00% | – |
| deals.list:sort.asc | read | all | 1 | 6671 | 6671 | 6671 | 6671 | 0.00% | 0.00% | over ref |
| deals.list:sort.desc | read | all | 1 | 6217 | 6217 | 6217 | 6217 | 0.00% | 0.00% | over ref |
| deals.list:sortField.asc | read | all | 1 | 5876 | 5876 | 5876 | 5876 | 0.00% | 0.00% | over ref |
| deals.list:sortField.desc | read | all | 1 | 5733 | 5733 | 5733 | 5733 | 0.00% | 0.00% | over ref |
| deals.list:summary | read | all | 3 | 1020 | 1068 | 1073 | 1074 | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | all | 3 | 154 | 193 | 196 | 197 | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | all | 3 | 4201 | 4379 | 4395 | 4399 | 0.00% | 0.00% | over ref |
| deals.pipeline:dictionary.currency | read | all | 3 | 139 | 338 | 356 | 361 | 0.00% | 0.00% | – |
| deals.pipeline:lane | read | all | 24 | 222 | 248 | 256 | 258 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | all | 3 | 131 | 217 | 225 | 226 | 0.00% | 0.00% | – |
| deals.pipeline:stages | read | all | 3 | 119 | 174 | 179 | 180 | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.100 | heavy | all | 2 | 17.5 s | 24.9 s | 25.6 s | 25.7 s | 50.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | all | 9 | 589 | 11.5 s | 13.5 s | 14.0 s | 11.11% | 0.00% | – |
| heavy.deals.map:page | heavy | all | 10 | 24.5 s | 26.3 s | 26.3 s | 26.3 s | 40.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | all | 2 | 1168 | 1194 | 1197 | 1197 | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | all | 2 | 1135 | 1137 | 1137 | 1137 | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | all | 2 | 1199 | 1201 | 1201 | 1201 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | all | 2 | 4024 | 4037 | 4038 | 4038 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | all | 2 | 6658 | 6794 | 6806 | 6809 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | all | 2 | 11.2 s | 11.3 s | 11.3 s | 11.3 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | all | 2 | 10.7 s | 10.8 s | 10.9 s | 10.9 s | 0.00% | 0.00% | – |
| login:features | auth | all | 2 | 809 | 816 | 817 | 817 | 0.00% | 0.00% | – |
| login:login | auth | all | 5 | 763 | 777 | 778 | 778 | 0.00% | 0.00% | – |
| people.list:assignable.staff | read | all | 3 | 263 | 344 | 351 | 353 | 0.00% | 0.00% | – |
| people.list:definitions | read | all | 3 | 217 | 292 | 299 | 301 | 0.00% | 0.00% | – |
| people.list:dictionary.lifecycle-stages | read | all | 3 | 278 | 318 | 321 | 322 | 0.00% | 0.00% | – |
| people.list:dictionary.sources | read | all | 3 | 253 | 315 | 321 | 322 | 0.00% | 0.00% | – |
| people.list:dictionary.statuses | read | all | 3 | 266 | 316 | 321 | 322 | 0.00% | 0.00% | – |
| people.list:list | read | all | 6 | 362 | 2998 | 3664 | 3830 | 0.00% | 0.00% | over ref |
| people.list:perspectives | read | all | 3 | 201 | 237 | 240 | 241 | 0.00% | 0.00% | – |
| person.360:counts | read | all | 3 | 110 | 5080 | 5522 | 5633 | 0.00% | 0.00% | over ref |
| person.360:detail | read | all | 3 | 319 | 5485 | 5945 | 6059 | 0.00% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | all | 3 | 178 | 249 | 255 | 257 | 0.00% | 0.00% | – |
| person.360:dictionary.sources | read | all | 3 | 171 | 275 | 285 | 287 | 0.00% | 0.00% | – |
| person.360:dictionary.statuses | read | all | 3 | 157 | 285 | 297 | 300 | 0.00% | 0.00% | – |
| person.360:planned | read | all | 3 | 164 | 5155 | 5598 | 5709 | 0.00% | 0.00% | over ref |
| person.360:roles | read | all | 3 | 167 | 263 | 271 | 273 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | all | 3 | 228 | 332 | 341 | 343 | 0.00% | 0.00% | – |
| person.360:tab.changelog | read | all | 3 | 209 | 327 | 337 | 340 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | all | 3 | 229 | 281 | 286 | 287 | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | all | 3 | 113 | 139 | 142 | 142 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | all | 3 | 135 | 216 | 223 | 225 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | all | 3 | 227 | 342 | 352 | 355 | 0.00% | 0.00% | – |
| person.360:tab.files | read | all | 3 | 203 | 236 | 239 | 240 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | all | 3 | 217 | 219 | 220 | 220 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | all | 3 | 126 | 195 | 201 | 202 | 0.00% | 0.00% | – |
| person.360:timeline | read | all | 3 | 151 | 5186 | 5634 | 5746 | 0.00% | 0.00% | over ref |
| search.global:query | read | all | 3 | 539 | 2207 | 2355 | 2392 | 0.00% | 0.00% | over ref |
| search.list:common | read | all | 3 | 1710 | 2022 | 2049 | 2056 | 0.00% | 0.00% | over ref |
| search.list:noHit | read | all | 3 | 60.0 s | 60.0 s | 60.0 s | 60.0 s | 100.00% | 0.00% | over ref |
| search.list:prefix | read | all | 3 | 1362 | 2761 | 2885 | 2916 | 0.00% | 0.00% | over ref |
| search.list:unique | read | all | 3 | 672 | 909 | 930 | 935 | 0.00% | 0.00% | over ref |
| shell:ai.actions | shell | all | 24 | 126 | 407 | 504 | 525 | 0.00% | 0.00% | – |
| shell:feature.check | shell | all | 24 | 157 | 4022 | 4362 | 4367 | 0.00% | 0.00% | – |
| shell:messages.unread | shell | all | 24 | 154 | 4045 | 4385 | 4391 | 0.00% | 0.00% | – |
| shell:notifications | shell | all | 24 | 204 | 4105 | 4449 | 4454 | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | all | 24 | 201 | 4105 | 4449 | 4454 | 0.00% | 0.00% | – |
| shell:organization.switcher | shell | all | 24 | 175 | 4034 | 4365 | 4367 | 0.00% | 0.00% | – |
| shell:progress.active | shell | all | 24 | 209 | 4105 | 4487 | 4504 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | all | 3 | 131 | 138 | 139 | 139 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | all | 3 | 370 | 494 | 505 | 508 | 0.00% | 0.00% | – |
| write.deal.create:create | write | all | 3 | 153 | 177 | 179 | 179 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | all | 3 | 322 | 387 | 392 | 394 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | all | 3 | 204 | 671 | 712 | 723 | 0.00% | 0.00% | – |
| write.interaction:create | write | all | 3 | 199 | 296 | 305 | 307 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | all | 3 | 342 | 387 | 391 | 392 | 0.00% | 0.00% | – |
| write.person.create:address | write | all | 3 | 130 | 168 | 172 | 172 | 0.00% | 0.00% | – |
| write.person.create:create | write | all | 3 | 178 | 208 | 211 | 211 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | all | 3 | 195 | 207 | 208 | 209 | 0.00% | 0.00% | – |
| write.person.edit:update | write | all | 3 | 309 | 339 | 342 | 342 | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | all | 2 | 142 | 164 | 166 | 167 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | all | 3 | 130 | 189 | 194 | 195 | 0.00% | 0.00% | – |
| write.task.complete:create | write | all | 2 | 165 | 173 | 173 | 174 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | all | 3 | 113 | 173 | 178 | 180 | 0.00% | 0.00% | – |

## 4. Journeys and Web Vitals

| Journey | Count | p50 ms | p95 ms | Max ms |
|---|---|---|---|---|
| person.360 | 3 | 816 | 6232 | 6834 |
| companies.list | 3 | 1551 | 7270 | 7905 |
| company.360 | 3 | 2345 | 5004 | 5299 |
| people.list | 3 | 906 | 4160 | 4521 |
| deals.pipeline | 3 | 5600 | 5779 | 5799 |
| deals.list | 3 | 1685 | 3443 | 3638 |
| dashboard | 3 | 485 | 552 | 559 |
| search.global | 3 | 540 | 2208 | 2393 |
| write.interaction | 3 | 542 | 684 | 700 |
| write.person.edit | 3 | 473 | 545 | 553 |
| write.deal.stage | 3 | 514 | 1059 | 1120 |
| write.person.create | 3 | 305 | 377 | 385 |
| write.deal.create | 3 | 154 | 177 | 180 |
| write.task.complete | 3 | 399 | 417 | 419 |
| write.deal.comment | 3 | 494 | 634 | 649 |
| write.tag.assign | 2 | 143 | 165 | 168 |
| heavy.deals.summary | 2 | 1203 | 1203 | 1203 |
| heavy.encrypted.sort | 2 | 32.5 s | 32.7 s | 32.7 s |
| search.list | 3 | 63.8 s | 65.7 s | 65.9 s |
| heavy.calendar.month | 2 | 14.6 s | 22.0 s | 22.9 s |
| heavy.bulk.owner | 2 | 17.5 s | 24.9 s | 25.7 s |
| heavy.deals.map | 2 | 34.0 s | 34.9 s | 35.0 s |

Reference: LCP < 2500 ms, INP < 200 ms, CLS < 0.1.

_No data._

## 5. Resources by window

| Metric | Series | Window | Avg | Peak |
|---|---|---|---|---|
| CPU cores | app | run | 0.64 | 1.00 |
| CPU cores | meilisearch | run | 0.07 | 0.29 |
| CPU cores | monitoring (sum) | run | 0.10 | 0.21 |
| CPU cores | postgres | run | 0.55 | 0.86 |
| CPU cores | redis | run | 0.01 | 0.02 |
| CPU cores | tls | run | 0.00 | 0.01 |
| CPU cores | worker | run | 0.08 | 0.33 |
| Working set | app | run | 3.3 GiB | 5.8 GiB |
| Working set | meilisearch | run | 631.3 MiB | 964.2 MiB |
| Working set | monitoring (sum) | run | 832.1 MiB | 851.9 MiB |
| Working set | postgres | run | 2.4 GiB | 2.4 GiB |
| Working set | redis | run | 13.2 MiB | 17.2 MiB |
| Working set | scheduler | run | 4.5 MiB | 8.6 MiB |
| Working set | tls | run | 26.3 MiB | 28.0 MiB |
| Working set | worker | run | 1.5 GiB | 3.1 GiB |
| DB pool used | om-app | run | 0 | 0 |
| DB pool used | om-worker | run | 0 | 0 |
| DB pool pending | om-app | run | 0 | 0 |
| DB pool pending | om-worker | run | 0 | 0 |
| DB pool wait p95 | om-app | run | 54.6 ms | 65.0 ms |
| DB pool wait p95 | om-worker | run | 4.7 ms | 10.1 ms |
| Event loop utilization | om-app | run | 66.1% | 94.6% |
| Event loop utilization | om-worker | run | 78.2% | 78.2% |
| Event loop delay p99 | om-app | run | 3582 ms | 9882 ms |
| Event loop delay p99 | om-worker | run | 837 ms | 837 ms |
| V8 heap used | om-app | run | 2.9 GiB | 3.4 GiB |
| V8 heap used | om-worker | run | 2.2 GiB | 2.7 GiB |
| BullMQ active | total | run | 1 | 1 |
| Redis memory | total | run | 7.2 MiB | 7.8 MiB |
| Postgres backends | total | run | 12.7 | 27 |
| Postgres cache hit | total | run | 87.8% | 94.9% |
| Disk busy | total | run | 53.6% | 69.4% |
| CPU steal | total | run | 0.0% | 0.0% |
| Server-side p95 (Caddy) | total | run | 5564 ms | 10.0 s ms |

## 6. Database

- Cache hit ratio: 90.44%; temp files: 0 (0 B); deadlocks: 0; lock waits logged: 0; slow statements (> 500 ms) logged: 26
- Connections at capture: active=2 (max_connections 100)

### Top statements by total time

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| 1782381430238645309 | 2 | 146.8 s | 73.4 s | 2 | – | `select count(*) as "count" from (select $117 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."dele` |
| -7892184462973829065 | 2 | 146.4 s | 73.2 s | 0 | – | `select "b"."id" as "id", "b"."display_name" as "display_name", "b"."description" as "description", "b"."owner_user_id" as "owner_user_id", "b"."created_by_user_` |
| -671810252638409561 | 10 | 9699 | 970 | 287160 | – | `select "c0"."id", "c0"."entity_id" from "customer_addresses" as "c0" where "c0"."latitude" is not null and "c0"."longitude" is not null and "c0"."tenant_id" = $` |
| 8176153706851281212 | 4 | 5929 | 1482 | 11863 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| -6415956729649620497 | 304 | 3207 | 10.5 | 304 | – | `select count(*) as "count" from "entity_indexes" as "ei" where "ei"."entity_type" = $1 and "ei"."tenant_id" = $2 and "ei"."deleted_at" is null` |
| 7783702588199545481 | 16 | 3026 | 189 | 54 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -744275930277322797 | 1 | 2077 | 2077 | 10 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| -285006527626508308 | 6 | 1890 | 315 | 298611 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."title" as "title" from "customer_deals" as "b" left jo` |
| 1416999149954163537 | 3 | 1887 | 629 | 3 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12) and "field" in ($13, $14, $` |
| 7523459720432802431 | 1 | 1776 | 1776 | 283 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4, $5, $6, $7, $8) and "field" in ($9, $10, $11, $12, $13, $14, $` |

### Top statements by mean time (calls >= 5)

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -671810252638409561 | 10 | 9699 | 970 | 287160 | – | `select "c0"."id", "c0"."entity_id" from "customer_addresses" as "c0" where "c0"."latitude" is not null and "c0"."longitude" is not null and "c0"."tenant_id" = $` |
| -285006527626508308 | 6 | 1890 | 315 | 298611 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."title" as "title" from "customer_deals" as "b" left jo` |
| -5380052300774415267 | 6 | 1293 | 216 | 606 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -4256603657432147342 | 9 | 1733 | 192 | 1 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| 7783702588199545481 | 16 | 3026 | 189 | 54 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -1895421705672493140 | 10 | 1645 | 164 | 277580 | – | `select "c0"."id", "c0"."deal_id" from "customer_deal_companies" as "c0" where "c0"."company_entity_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $1` |
| -1181091310666066486 | 5 | 623 | 125 | 22849 | – | `SELECT pipeline_stage AS stage, UPPER(COALESCE(value_currency, $1)) AS currency, COALESCE(SUM(value_amount), $2) AS total, COUNT(*) AS count, owner_user_id FROM` |
| -4963962845502370987 | 9 | 761 | 84.6 | 148870 | – | `select "deal_id", max("transitioned_at") as "last_transition" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "dele` |
| -6146900364914925725 | 6 | 484 | 80.6 | 600 | – | `select "b"."id" as "id", "b"."organization_id" as "organization_id", "b"."title" as "title", "b"."status" as "status", "b"."pipeline_id" as "pipeline_id", "b"."` |
| -397661293682408725 | 6 | 446 | 74.3 | 6 | – | `select count(*) as "count" from (select $30864 as "one" from "customer_deals" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."delet` |

### Plans

<details><summary>auto_explain 79.1 s ms at 2026-12-01 13:21:55.969 UTC</summary>

```
	Query Text: select count(*) as "count" from (select 1 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."deleted_at" is null and "b"."kind" = $3 and exists (select 1 as "one" from (select 1) as "om_count_seed" left join "entity_indexes" as "ei" on "ei"."entity_type" = $4 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $5 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where ((exists (select 1 as "one" from "search_tokens" as "st_0" where "st_0"."entity_type" = $6 and "st_0"."field" = $7 and "st_0"."entity_id" = "b"."id"::text and "st_0"."token_hash" in ($8, $9, $10, $11, $12, $13) and "st_0"."tenant_id" is not distinct from $14 and "st_0"."organization_id" in ($15) group by "st_0"."entity_id", "st_0"."field" having count(distinct "st_0"."token_hash") >= $16) or exists (select 1 as "one" from "search_tokens" as "st_1" where "st_1"."entity_type" = $17 and "st_1"."field" = $18 and "st_1"."entity_id" = "person_profile"."id"::text and "st_1"."token_hash" in ($19, $20, $21, $22, $23, $24) and "st_1"."tenant_id" is not distinct from $25 and "st_1"."organization_id" in ($26) group by "st_1"."entity_id", "st_1"."field" having count(distinct "st_1"."token_hash") >= $27)) or (exists (select 1 as "one" from "search_tokens" as "st_2" where "st_2"."entity_type" = $28 and "st_2"."field" = $29 and "st_2"."entity_id" = "b"."id"::text and "st_2"."token_hash" in ($30, $31, $32, $33, $34, $35) and "st_2"."tenant_id" is not distinct from $36 and "st_2"."organization_id" in ($37) group by "st_2"."entity_id", "st_2"."field" having count(distinct "st_2"."token_hash") >= $38) or exists (select 1 as "one" from "search_tokens" as "st_3" where "st_3"."entity_type" = $39 and "st_3"."field" = $40 and "st_3"."entity_id" = "person_profile"."id"::text and "st_3"."token_hash" in ($41, $42, $43, $44, $45, $46) and "st_3"."tenant_id" is not distinct from $47 and "st_3"."organization_id" in ($48) group by "st_3"."entity_id", "st_3"."field" having count(distinct "st_3"."token_hash") >= $49)) or (exists (select 1 as "one" from "search_tokens" as "st_4" where "st_4"."entity_type" = $50 and "st_4"."field" = $51 and "st_4"."entity_id" = "b"."id"::text and "st_4"."token_hash" in ($52, $53, $54, $55, $56, $57) and "st_4"."tenant_id" is not distinct from $58 and "st_4"."organization_id" in ($59) group by "st_4"."entity_id", "st_4"."field" having count(distinct "st_4"."token_hash") >= $60) or exists (select 1 as "one" from "search_tokens" as "st_5" where "st_5"."entity_type" = $61 and "st_5"."field" = $62 and "st_5"."entity_id" = "person_profile"."id"::text and "st_5"."token_hash" in ($63, $64, $65, $66, $67, $68) and "st_5"."tenant_id" is not distinct from $69 and "st_5"."organization_id" in ($70) group by "st_5"."entity_id", "st_5"."field" having count(distinct "st_5"."token_hash") >= $71)) or (exists (select 1 as "one" from "search_tokens" as "st_6" where "st_6"."entity_type" = $72 and "st_6"."field" = $73 and "st_6"."entity_id" = "b"."id"::text and "st_6"."token_hash" in ($74, $75, $76, $77, $78, $79) and "st_6"."tenant_id" is not distinct from $80 and "st_6"."organization_id" in ($81) group by "st_6"."entity_id", "st_6"."field" having count(distinct "st_6"."token_hash") >= $82) or exists (select 1 as "one" from "search_tokens" as "st_7" where "st_7"."entity_type" = $83 and "st_7"."field" = $84 and "st_7"."entity_id" = "person_profile"."id"::text and "st_7"."token_hash" in ($85, $86, $87, $88, $89, $90) and "st_7"."tenant_id" is not distinct from $91 and "st_7"."organization_id" in ($92) group by "st_7"."entity_id", "st_7"."field" having count(distinct "st_7"."token_hash") >= $93)) or (exists (select 1 as "one" from "search_tokens" as "st_8" where "st_8"."entity_type" = $94 and "st_8"."field" = $95 and "st_8"."entity_id" = "b"."id"::text and "st_8"."token_hash" in ($96, $97, $98, $99, $100, $101) and "st_8"."tenant_id" is not distinct from $102 and "st_8"."organization_id" in ($103) group by "st_8"."entity_id", "st_8"."field" having count(distinct "st_8"."token_hash") >= $104) or exists (select 1 as "one" from "search_tokens" as "st_9" where "st_9"."entity_type" = $105 and "st_9"."field" = $106 and "st_9"."entity_id" = "person_profile"."id"::text and "st_9"."token_hash" in ($107, $108, $109, $110, $111, $112) and "st_9"."tenant_id" is not distinct from $113 and "st_9"."organization_id" in ($114) group by "st_9"."entity_id", "st_9"."field" having count(distinct "st_9"."token_hash") >= $115)))) limit $116) as "om_count_probe"
	Aggregate  (cost=45911928.34..45911928.35 rows=1 width=8) (actual time=79071.972..79071.981 rows=1 loops=1)
	  Buffers: shared hit=8717768 read=825573 written=299
	  I/O Timings: shared read=61148.185 write=3.307
	  ->  Limit  (cost=0.29..45911803.33 rows=10001 width=4) (actual time=79071.932..79071.941 rows=0 loops=1)
	        Buffers: shared hit=8717768 read=825573 written=299
	        I/O Timings: shared read=61148.185 write=3.307
	        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..157705046.76 rows=34353 width=4) (actual time=78206.982..78206.990 rows=0 loops=1)
	              Index Cond: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (kind = 'person'::text))
	              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
	              Rows Removed by Filter: 75001
	              Buffers: shared hit=8717768 read=825573 written=299
	              I/O Timings: shared read=61148.185 write=3.307
	              SubPlan 11
	                ->  Nested Loop Left Join  (cost=15.17..2295.25 rows=1 width=0) (actual time=1.041..1.041 rows=0 loops=75001)
	                      Buffers: shared hit=8713007 read=823448 written=299
	                      I/O Timings: shared read=61136.322 write=3.307
	                      InitPlan 1
	                        ->  GroupAggregate  (cost=2.81..2.83 rows=1 width=52) (actual time=0.008..0.008 rows=0 loops=75001)
	                              Filter: (count(DISTINCT st_0.token_hash) >= '6'::bigint)
	                              Buffers: shared hit=300004 read=17
	                              I/O Timings: shared read=1.999
	                              ->  Sort  (cost=2.81..2.82 rows=1 width=113) (actual time=0.007..0.007 rows=0 loops=75001)
	                                    Sort Key: st_0.token_hash
	                                    Sort Method: quicksort  Memory: 25kB
	                                    Buffers: shared hit=300004 read=17
	                                    I/O Timings: shared read=1.999
	                                    ->  Index Scan using search_tokens_entity_idx on search_tokens st_0  (cost=0.57..2.80 rows=1 width=113) (actual time=0.006..0.006 rows=0 loops=75001)
	                                          Index Cond: ((entity_type = 'customers:customer_entity'::text) AND (entity_id = (b.id)::text))
	                                          Filter: ((NOT (tenant_id IS DISTINCT FROM 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid)) AND (field = 'display_name'::text) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (token_hash = ANY ('{bf6d4e43f780d5137284bad3061596a6bf79e908997d6a441444661d762e6377,55531d7dcdeb5c2a871f7d0d95fa49190e6e5f207f59b
…(truncated)
```
</details>

<details><summary>auto_explain 75.9 s ms at 2026-12-01 13:23:16.122 UTC</summary>

```
	Query Text: select "b"."id" as "id", "b"."display_name" as "display_name", "b"."description" as "description", "b"."owner_user_id" as "owner_user_id", "b"."created_by_user_id" as "created_by_user_id", "b"."primary_email" as "primary_email", "b"."primary_phone" as "primary_phone", "b"."status" as "status", "b"."lifecycle_stage" as "lifecycle_stage", "b"."source" as "source", "b"."next_interaction_at" as "next_interaction_at", "b"."next_interaction_name" as "next_interaction_name", "b"."next_interaction_ref_id" as "next_interaction_ref_id", "b"."next_interaction_icon" as "next_interaction_icon", "b"."next_interaction_color" as "next_interaction_color", "b"."organization_id" as "organization_id", "b"."tenant_id" as "tenant_id", "b"."kind" as "kind", "b"."created_at" as "created_at", "b"."updated_at" as "updated_at", coalesce(coalesce("ei"."doc" -> $1, "ei"."doc" -> $2), coalesce("ei_person_profile"."doc" -> $3, "ei_person_profile"."doc" -> $4)) as "cf_buying_role", coalesce(coalesce("ei"."doc" -> $5, "ei"."doc" -> $6), coalesce("ei_person_profile"."doc" -> $7, "ei_person_profile"."doc" -> $8)) as "cf_preferred_pronouns", coalesce(coalesce("ei"."doc" -> $9, "ei"."doc" -> $10), coalesce("ei_person_profile"."doc" -> $11, "ei_person_profile"."doc" -> $12)) as "cf_newsletter_opt_in" from "customer_entities" as "b" left join "entity_indexes" as "ei" on "ei"."entity_type" = $13 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $14 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where "b"."organization_id" in ($15) and "b"."tenant_id" = $16 and "b"."deleted_at" is null and "b"."kind" = $17 and ((exists (select 1 as "one" from "search_tokens" as "st_10" where "st_10"."entity_type" = $18 and "st_10"."field" = $19 and "st_10"."entity_id" = "b"."id"::text and "st_10"."token_hash" in ($20, $21, $22, $23, $24, $25) and "st_10"."tenant_id" is not distinct from $26 and "st_10"."organization_id" in ($27) group by "st_10"."entity_id", "st_10"."field" having count(distinct "st_10"."token_hash") >= $28) or exists (select 1 as "one" from "search_tokens" as "st_11" where "st_11"."entity_type" = $29 and "st_11"."field" = $30 and "st_11"."entity_id" = "person_profile"."id"::text and "st_11"."token_hash" in ($31, $32, $33, $34, $35, $36) and "st_11"."tenant_id" is not distinct from $37 and "st_11"."organization_id" in ($38) group by "st_11"."entity_id", "st_11"."field" having count(distinct "st_11"."token_hash") >= $39)) or (exists (select 1 as "one" from "search_tokens" as "st_12" where "st_12"."entity_type" = $40 and "st_12"."field" = $41 and "st_12"."entity_id" = "b"."id"::text and "st_12"."token_hash" in ($42, $43, $44, $45, $46, $47) and "st_12"."tenant_id" is not distinct from $48 and "st_12"."organization_id" in ($49) group by "st_12"."entity_id", "st_12"."field" having count(distinct "st_12"."token_hash") >= $50) or exists (select 1 as "one" from "search_tokens" as "st_13" where "st_13"."entity_type" = $51 and "st_13"."field" = $52 and "st_13"."entity_id" = "person_profile"."id"::text and "st_13"."token_hash" in ($53, $54, $55, $56, $57, $58) and "st_13"."tenant_id" is not distinct from $59 and "st_13"."organization_id" in ($60) group by "st_13"."entity_id", "st_13"."field" having count(distinct "st_13"."token_hash") >= $61)) or (exists (select 1 as "one" from "search_tokens" as "st_14" where "st_14"."entity_type" = $62 and "st_14"."field" = $63 and "st_14"."entity_id" = "b"."id"::text and "st_14"."token_hash" in ($64, $65, $66, $67, $68, $69) and "st_14"."tenant_id" is not distinct from $70 and "st_14"."organization_id" in ($71) group by "st_14"."entity_id", "st_14"."field" having count(distinct "st_14"."token_hash") >= $72) or exists (select 1 as "one" from "search_tokens" as "st_15" where "st_15"."entity_type" = $73 and "st_15"."field" = $74 and "st_15"."entity_id" = "person_profile"."id"::text and "st_15"."token_hash" in ($75, $76, $77, $78, $79, $80) and "st_15"."tenant_id" is not distinct from $81 and "st_15"."organization_id" in ($82) group by "st_15"."entity_id", "st_15"."field" having count(distinct "st_15"."token_hash") >= $83)) or (exists (select 1 as "one" from "search_tokens" as "st_16" where "st_16"."entity_type" = $84 and "st_16"."field" = $85 and "st_16"."entity_id" = "b"."id"::text and "st_16"."token_hash" in ($86, $87, $88, $89, $90, $91) and "st_16"."tenant_id" is not distinct from $92 and "st_16"."organization_id" in ($93) group by "st_16"."entity_id", "st_16"."field" having count(distinct "st_16"."token_hash") >= $94) or exists (select 1 as "one" from "search_tokens" as "st_17" where "st_17"."entity_type" = $95 and "st_17"."field" = $96 and "st_17"."entity_id" = "person_profile"."id"::text and "st_17"."token_hash" in ($97, $98, $99, $100, $101, $102) and "st_17"."tenant_id" is not distinct from $103 and "st_17"."organization_id" in ($104) group by "st_17"."entity_id", "st_17"."field" having count(distinct "st_17"."token_hash") >= $105)) or (exists (select 1 as "one" from "search_tokens" as "st_18" where "st_18"."entity_type" = $106 and "st_18"."field" = $107 and "st_18"."entity_id" = "b"."id"::text and "st_18"."token_hash" in ($108, $109, $110, $111, $112, $113) and "st_18"."tenant_id" is not distinct from $114 and "st_18"."organization_id" in ($115) group by "st_18"."entity_id", "st_18"."field" having count(distinct "st_18"."token_hash") >= $116) or exists (select 1 as "one" from "search_tokens" as "st_19" where "st_19"."entity_type" = $117 and "st_19"."field" = $118 and "st_19"."entity_id" = "person_profile"."id"::text and "st_19"."token_hash" in ($119, $120, $121, $122, $123, $124) and "st_19"."tenant_id" is not distinct from $125 and "st_19"."organization_id" in ($126) group by "st_19"."entity_id", "st_19"."field" having count(distinct "st_19"."token_hash") >= $127))) order by "b"."id" asc limit $128 offset $129
	Limit  (cost=1.53..34384.49 rows=20 width=744) (actual time=75915.633..75915.641 rows=0 loops=1)
	  Buffers: shared hit=8476929 read=811782 dirtied=59 written=147
	  I/O Timings: shared read=58991.046 write=1.528
	  ->  Nested Loop Left Join  (cost=1.53..118000580.15 rows=68639 width=744) (actual time=75915.631..75915.639 rows=0 loops=1)
	        Buffers: shared hit=8476929 read=811782 dirtied=59 written=147
	        I/O Timings: shared read=58991.046 write=1.528
	        ->  Nested Loop Left Join  (cost=1.10..117928882.16 rows=68639 width=1544) (actual time=75915.631..75915.638 rows=0 loops=1)
	              Join Filter: (ei.entity_id = (b.id)::text)
	              Buffers: shared hit=8476929 read=811782 dirtied=59 written=147
	              I/O Timings: shared read=58991.046 write=1.528
	              ->  Merge Left Join  (cost=0.83..117913778.85 rows=68639 width=664) (actual time=75915.630..75915.636 rows=0 loops=1)
	                    Merge Cond: (b.id = person_profile.entity_id)
	                    Filter: (EXISTS(SubPlan 1) OR EXISTS(SubPlan 2) OR EXISTS(SubPlan 3) OR EXISTS(SubPlan 4) OR EXISTS(SubPlan 5) OR EXISTS(SubPlan 6) OR EXISTS(SubPlan 7) OR EXISTS(SubPlan 8) OR EXISTS(SubPlan 9) OR EXISTS(SubPlan 10))
	                    Rows Removed by Filter: 75002
	                    Buffers: shared hit=8476929 read=811782 dirtied=59 written=147
	                    I/O Timings: shared read=58991.046 write=1.528
	                    ->  Index Scan using idx_ce_tenant_org_person_id on custome
…(truncated)
```
</details>

<details><summary>auto_explain 70.5 s ms at 2026-12-01 13:21:01.895 UTC</summary>

```
	Query Text: select "b"."id" as "id", "b"."display_name" as "display_name", "b"."description" as "description", "b"."owner_user_id" as "owner_user_id", "b"."created_by_user_id" as "created_by_user_id", "b"."primary_email" as "primary_email", "b"."primary_phone" as "primary_phone", "b"."status" as "status", "b"."lifecycle_stage" as "lifecycle_stage", "b"."source" as "source", "b"."next_interaction_at" as "next_interaction_at", "b"."next_interaction_name" as "next_interaction_name", "b"."next_interaction_ref_id" as "next_interaction_ref_id", "b"."next_interaction_icon" as "next_interaction_icon", "b"."next_interaction_color" as "next_interaction_color", "b"."organization_id" as "organization_id", "b"."tenant_id" as "tenant_id", "b"."kind" as "kind", "b"."created_at" as "created_at", "b"."updated_at" as "updated_at", coalesce(coalesce("ei"."doc" -> $1, "ei"."doc" -> $2), coalesce("ei_person_profile"."doc" -> $3, "ei_person_profile"."doc" -> $4)) as "cf_buying_role", coalesce(coalesce("ei"."doc" -> $5, "ei"."doc" -> $6), coalesce("ei_person_profile"."doc" -> $7, "ei_person_profile"."doc" -> $8)) as "cf_preferred_pronouns", coalesce(coalesce("ei"."doc" -> $9, "ei"."doc" -> $10), coalesce("ei_person_profile"."doc" -> $11, "ei_person_profile"."doc" -> $12)) as "cf_newsletter_opt_in" from "customer_entities" as "b" left join "entity_indexes" as "ei" on "ei"."entity_type" = $13 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $14 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where "b"."organization_id" in ($15) and "b"."tenant_id" = $16 and "b"."deleted_at" is null and "b"."kind" = $17 and ((exists (select 1 as "one" from "search_tokens" as "st_10" where "st_10"."entity_type" = $18 and "st_10"."field" = $19 and "st_10"."entity_id" = "b"."id"::text and "st_10"."token_hash" in ($20, $21, $22, $23, $24, $25) and "st_10"."tenant_id" is not distinct from $26 and "st_10"."organization_id" in ($27) group by "st_10"."entity_id", "st_10"."field" having count(distinct "st_10"."token_hash") >= $28) or exists (select 1 as "one" from "search_tokens" as "st_11" where "st_11"."entity_type" = $29 and "st_11"."field" = $30 and "st_11"."entity_id" = "person_profile"."id"::text and "st_11"."token_hash" in ($31, $32, $33, $34, $35, $36) and "st_11"."tenant_id" is not distinct from $37 and "st_11"."organization_id" in ($38) group by "st_11"."entity_id", "st_11"."field" having count(distinct "st_11"."token_hash") >= $39)) or (exists (select 1 as "one" from "search_tokens" as "st_12" where "st_12"."entity_type" = $40 and "st_12"."field" = $41 and "st_12"."entity_id" = "b"."id"::text and "st_12"."token_hash" in ($42, $43, $44, $45, $46, $47) and "st_12"."tenant_id" is not distinct from $48 and "st_12"."organization_id" in ($49) group by "st_12"."entity_id", "st_12"."field" having count(distinct "st_12"."token_hash") >= $50) or exists (select 1 as "one" from "search_tokens" as "st_13" where "st_13"."entity_type" = $51 and "st_13"."field" = $52 and "st_13"."entity_id" = "person_profile"."id"::text and "st_13"."token_hash" in ($53, $54, $55, $56, $57, $58) and "st_13"."tenant_id" is not distinct from $59 and "st_13"."organization_id" in ($60) group by "st_13"."entity_id", "st_13"."field" having count(distinct "st_13"."token_hash") >= $61)) or (exists (select 1 as "one" from "search_tokens" as "st_14" where "st_14"."entity_type" = $62 and "st_14"."field" = $63 and "st_14"."entity_id" = "b"."id"::text and "st_14"."token_hash" in ($64, $65, $66, $67, $68, $69) and "st_14"."tenant_id" is not distinct from $70 and "st_14"."organization_id" in ($71) group by "st_14"."entity_id", "st_14"."field" having count(distinct "st_14"."token_hash") >= $72) or exists (select 1 as "one" from "search_tokens" as "st_15" where "st_15"."entity_type" = $73 and "st_15"."field" = $74 and "st_15"."entity_id" = "person_profile"."id"::text and "st_15"."token_hash" in ($75, $76, $77, $78, $79, $80) and "st_15"."tenant_id" is not distinct from $81 and "st_15"."organization_id" in ($82) group by "st_15"."entity_id", "st_15"."field" having count(distinct "st_15"."token_hash") >= $83)) or (exists (select 1 as "one" from "search_tokens" as "st_16" where "st_16"."entity_type" = $84 and "st_16"."field" = $85 and "st_16"."entity_id" = "b"."id"::text and "st_16"."token_hash" in ($86, $87, $88, $89, $90, $91) and "st_16"."tenant_id" is not distinct from $92 and "st_16"."organization_id" in ($93) group by "st_16"."entity_id", "st_16"."field" having count(distinct "st_16"."token_hash") >= $94) or exists (select 1 as "one" from "search_tokens" as "st_17" where "st_17"."entity_type" = $95 and "st_17"."field" = $96 and "st_17"."entity_id" = "person_profile"."id"::text and "st_17"."token_hash" in ($97, $98, $99, $100, $101, $102) and "st_17"."tenant_id" is not distinct from $103 and "st_17"."organization_id" in ($104) group by "st_17"."entity_id", "st_17"."field" having count(distinct "st_17"."token_hash") >= $105)) or (exists (select 1 as "one" from "search_tokens" as "st_18" where "st_18"."entity_type" = $106 and "st_18"."field" = $107 and "st_18"."entity_id" = "b"."id"::text and "st_18"."token_hash" in ($108, $109, $110, $111, $112, $113) and "st_18"."tenant_id" is not distinct from $114 and "st_18"."organization_id" in ($115) group by "st_18"."entity_id", "st_18"."field" having count(distinct "st_18"."token_hash") >= $116) or exists (select 1 as "one" from "search_tokens" as "st_19" where "st_19"."entity_type" = $117 and "st_19"."field" = $118 and "st_19"."entity_id" = "person_profile"."id"::text and "st_19"."token_hash" in ($119, $120, $121, $122, $123, $124) and "st_19"."tenant_id" is not distinct from $125 and "st_19"."organization_id" in ($126) group by "st_19"."entity_id", "st_19"."field" having count(distinct "st_19"."token_hash") >= $127))) order by "b"."id" asc limit $128 offset $129
	Limit  (cost=1.41..34383.58 rows=20 width=744) (actual time=70507.021..70507.031 rows=0 loops=1)
	  Buffers: shared hit=8450968 read=837499 dirtied=49 written=275
	  I/O Timings: shared read=52754.028 write=3.455
	  ->  Nested Loop Left Join  (cost=1.41..117997888.65 rows=68639 width=744) (actual time=70507.019..70507.029 rows=0 loops=1)
	        Buffers: shared hit=8450968 read=837499 dirtied=49 written=275
	        I/O Timings: shared read=52754.028 write=3.455
	        ->  Nested Loop Left Join  (cost=0.98..117926210.79 rows=68639 width=1544) (actual time=70507.019..70507.028 rows=0 loops=1)
	              Buffers: shared hit=8450968 read=837499 dirtied=49 written=275
	              I/O Timings: shared read=52754.028 write=3.455
	              ->  Merge Left Join  (cost=0.83..117913778.85 rows=68639 width=664) (actual time=70507.018..70507.026 rows=0 loops=1)
	                    Merge Cond: (b.id = person_profile.entity_id)
	                    Filter: (EXISTS(SubPlan 1) OR EXISTS(SubPlan 2) OR EXISTS(SubPlan 3) OR EXISTS(SubPlan 4) OR EXISTS(SubPlan 5) OR EXISTS(SubPlan 6) OR EXISTS(SubPlan 7) OR EXISTS(SubPlan 8) OR EXISTS(SubPlan 9) OR EXISTS(SubPlan 10))
	                    Rows Removed by Filter: 75001
	                    Buffers: shared hit=8450968 read=837499 dirtied=49 written=275
	                    I/O Timings: shared read=52754.028 write=3.455
	                    ->  Index Scan using idx_ce_tenant_org_person_id on customer_entities b  (cost=0.42..10221.20 rows=68706 width=648) (
…(truncated)
```
</details>

<details><summary>generic plan for queryid 1782381430238645309</summary>

```
Aggregate  (cost=210745.54..210745.55 rows=1 width=8)
  ->  Limit  (cost=0.29..210741.72 rows=306 width=32)
        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..2104659.77 rows=3056 width=32)
              Index Cond: ((organization_id = $1) AND (tenant_id = $2) AND (kind = $3))
              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
              SubPlan 11
                ->  Nested Loop Left Join  (cost=169.28..344.00 rows=1 width=0)
                      InitPlan 1
                        ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                              Filter: (count(DISTINCT st_0.token_hash) >= $16)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_0  (cost=0.56..33.59 rows=1 width=113)
                                    Index Cond: ((entity_type = $6) AND (field = $7) AND (token_hash = ANY (ARRAY[$8, $9, $10, $11, $12, $13])) AND (organization_id = $15))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $14)) AND (entity_id = (b.id)::text))
                      InitPlan 3
                        ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                              Filter: (count(DISTINCT st_2.token_hash) >= $38)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_2  (cost=0.56..33.59 rows=1 width=113)
                                    Index Cond: ((entity_type = $28) AND (field = $29) AND (token_hash = ANY (ARRAY[$30, $31, $32, $33, $34, $35])) AND (organization_id = $37))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $36)) AND (entity_id = (b.id)::text))
                      InitPlan 5
                        ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                              Filter: (count(DISTINCT st_4.token_hash) >= $60)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_4  (cost=0.56..33.59 rows=1 width=113)
                                    Index Cond: ((entity_type = $50) AND (field = $51) AND (token_hash = ANY (ARRAY[$52, $53, $54, $55, $56, $57])) AND (organization_id = $59))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $58)) AND (entity_id = (b.id)::text))
                      InitPlan 7
                        ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                              Filter: (count(DISTINCT st_6.token_hash) >= $82)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_6  (cost=0.56..33.59 rows=1 width=113)
                                    Index Cond: ((entity_type = $72) AND (field = $73) AND (token_hash = ANY (ARRAY[$74, $75, $76, $77, $78, $79])) AND (organization_id = $81))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $80)) AND (entity_id = (b.id)::text))
                      InitPlan 9
                        ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                              Filter: (count(DISTINCT st_8.token_hash) >= $104)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_8  (cost=0.56..33.59 rows=1 width=113)
                                    Index Cond: ((entity_type = $94) AND (field = $95) AND (token_hash = ANY (ARRAY[$96, $97, $98, $99, $100, $101])) AND (organization_id = $103))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $102)) AND (entity_id = (b.id)::text))
                      ->  Nested Loop Left Join  (cost=0.84..173.33 rows=1 width=16)
                            Filter: ((InitPlan 1).col1 OR EXISTS(SubPlan 2) OR (InitPlan 3).col1 OR EXISTS(SubPlan 4) OR (InitPlan 5).col1 OR EXISTS(SubPlan 6) OR (InitPlan 7).col1 OR EXISTS(SubPlan 8) OR (InitPlan 9).col1 OR EXISTS(SubPlan 10))
                            ->  Nested Loop Left Join  (cost=0.43..2.67 rows=1 width=0)
                                  ->  Result  (cost=0.00..0.01 rows=1 width=0)
                                  ->  Index Scan using entity_indexes_type_entity_org_coalesced_unique on entity_indexes ei  (cost=0.43..2.65 rows=1 width=0)
                                        Index Cond: ((entity_type = $4) AND (entity_id = (b.id)::text))
                                        Filter: ((organization_id IS NOT NULL) AND (tenant_id IS NOT NULL) AND (deleted_at IS NULL) AND (organization_id = b.organization_id) AND (tenant_id = b.tenant_id))
                            ->  Index Scan using idx_customer_people_entity_id on customer_people person_profile  (cost=0.42..2.64 rows=1 width=16)
                                  Index Cond: (entity_id = b.id)
                            SubPlan 2
                              ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                    Filter: (count(DISTINCT st_1.token_hash) >= $27)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_1  (cost=0.56..33.59 rows=1 width=113)
                                          Index Cond: ((entity_type = $17) AND (field = $18) AND (token_hash = ANY (ARRAY[$19, $20, $21, $22, $23, $24])) AND (organization_id = $26))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $25)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 4
                              ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                    Filter: (count(DISTINCT st_3.token_hash) >= $49)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_3  (cost=0.56..33.59 rows=1 width=113)
                                          Index Cond: ((entity_type = $39) AND (field = $40) AND (token_hash = ANY (ARRAY[$41, $42, $43, $44, $45, $46])) AND (organization_id = $48))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $47)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 6
                              ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                    Filter: (count(DISTINCT st_5.token_hash) >= $71)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_5  (cost=0.56..33.59 rows=1 width=113)
                                          Index Cond: ((entity_type = $61) AND (field = $62) AND (token_hash = ANY (ARRAY[$63, $64, $65, $66, $67, $68])) AND (organization_id = $70))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $69)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 8
                              ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                    Filter: (count(DISTINCT st_7.token_hash) >= $93)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_7  (cost=0.56..33.59 rows=1 width=113)
                                          Index Cond: ((entity_type = $83) AND (field = $84) AND (token_hash = ANY (ARRAY[$85, $86, $87, $88, $89, $90])) AND (organization_id = $92))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $91)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 10
                              ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                    Filter: (count(DISTINCT st_9.token_hash) >= $115)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_9  (cost=0.56..33.59 rows=1 width=113)
                                          Index Cond: ((entity_type = $105) AND (field = $106) AND (token_hash = ANY (ARRAY[$107, $108, $109, $110, $111, $112])) AND (organization_id = $114))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $113)) AND (entity_id = (person_profile.id)::text))
                      ->  Index Scan using entity_indexes_type_entity_org_coalesced_unique on entity_indexes ei_person_profile  (cost=0.43..2.65 rows=1 width=37)
                            Index Cond: ((entity_type = $5) AND (entity_id = (person_profile.id)::text))
                            Filter: ((organization_id IS NOT NULL) AND (tenant_id IS NOT NULL) AND (deleted_at IS NULL) AND (organization_id = b.organization_id) AND (tenant_id = b.tenant_id))
JIT:
  Functions: 131
  Options: Inlining false, Optimization false, Expressions true, Deforming true
```
</details>

<details><summary>generic plan for queryid -7892184462973829065</summary>

```
Limit  (cost=14751.30..14752.83 rows=610 width=744)
  ->  Sort  (cost=14749.78..14765.04 rows=6105 width=744)
        Sort Key: b.id
        ->  Hash Left Join  (cost=5852.37..14365.90 rows=6105 width=744)
              Hash Cond: ((person_profile.id)::text = ei_person_profile.entity_id)
              ->  Hash Left Join  (cost=4197.92..12489.98 rows=6105 width=1544)
                    Hash Cond: ((b.id)::text = ei.entity_id)
                    ->  Hash Right Join  (cost=2543.46..10797.21 rows=6105 width=664)
                          Hash Cond: (person_profile.entity_id = b.id)
                          Filter: (EXISTS(SubPlan 1) OR EXISTS(SubPlan 2) OR EXISTS(SubPlan 3) OR EXISTS(SubPlan 4) OR EXISTS(SubPlan 5) OR EXISTS(SubPlan 6) OR EXISTS(SubPlan 7) OR EXISTS(SubPlan 8) OR EXISTS(SubPlan 9) OR EXISTS(SubPlan 10))
                          ->  Seq Scan on customer_people person_profile  (cost=0.00..7701.12 rows=82512 width=32)
                          ->  Hash  (cost=2467.07..2467.07 rows=6111 width=648)
                                ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..2467.07 rows=6111 width=648)
                                      Index Cond: ((organization_id = $15) AND (tenant_id = $16) AND (kind = $17))
                                      Filter: (deleted_at IS NULL)
                          SubPlan 1
                            ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                  Filter: (count(DISTINCT st_10.token_hash) >= $28)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_10  (cost=0.56..33.59 rows=1 width=113)
                                        Index Cond: ((entity_type = $18) AND (field = $19) AND (token_hash = ANY (ARRAY[$20, $21, $22, $23, $24, $25])) AND (organization_id = $27))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $26)) AND (entity_id = (b.id)::text))
                          SubPlan 2
                            ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                  Filter: (count(DISTINCT st_11.token_hash) >= $39)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_11  (cost=0.56..33.59 rows=1 width=113)
                                        Index Cond: ((entity_type = $29) AND (field = $30) AND (token_hash = ANY (ARRAY[$31, $32, $33, $34, $35, $36])) AND (organization_id = $38))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $37)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 3
                            ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                  Filter: (count(DISTINCT st_12.token_hash) >= $50)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_12  (cost=0.56..33.59 rows=1 width=113)
                                        Index Cond: ((entity_type = $40) AND (field = $41) AND (token_hash = ANY (ARRAY[$42, $43, $44, $45, $46, $47])) AND (organization_id = $49))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $48)) AND (entity_id = (b.id)::text))
                          SubPlan 4
                            ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                  Filter: (count(DISTINCT st_13.token_hash) >= $61)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_13  (cost=0.56..33.59 rows=1 width=113)
                                        Index Cond: ((entity_type = $51) AND (field = $52) AND (token_hash = ANY (ARRAY[$53, $54, $55, $56, $57, $58])) AND (organization_id = $60))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $59)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 5
                            ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                  Filter: (count(DISTINCT st_14.token_hash) >= $72)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_14  (cost=0.56..33.59 rows=1 width=113)
                                        Index Cond: ((entity_type = $62) AND (field = $63) AND (token_hash = ANY (ARRAY[$64, $65, $66, $67, $68, $69])) AND (organization_id = $71))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $70)) AND (entity_id = (b.id)::text))
                          SubPlan 6
                            ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                  Filter: (count(DISTINCT st_15.token_hash) >= $83)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_15  (cost=0.56..33.59 rows=1 width=113)
                                        Index Cond: ((entity_type = $73) AND (field = $74) AND (token_hash = ANY (ARRAY[$75, $76, $77, $78, $79, $80])) AND (organization_id = $82))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $81)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 7
                            ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                  Filter: (count(DISTINCT st_16.token_hash) >= $94)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_16  (cost=0.56..33.59 rows=1 width=113)
                                        Index Cond: ((entity_type = $84) AND (field = $85) AND (token_hash = ANY (ARRAY[$86, $87, $88, $89, $90, $91])) AND (organization_id = $93))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $92)) AND (entity_id = (b.id)::text))
                          SubPlan 8
                            ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                  Filter: (count(DISTINCT st_17.token_hash) >= $105)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_17  (cost=0.56..33.59 rows=1 width=113)
                                        Index Cond: ((entity_type = $95) AND (field = $96) AND (token_hash = ANY (ARRAY[$97, $98, $99, $100, $101, $102])) AND (organization_id = $104))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $103)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 9
                            ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                  Filter: (count(DISTINCT st_18.token_hash) >= $116)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_18  (cost=0.56..33.59 rows=1 width=113)
                                        Index Cond: ((entity_type = $106) AND (field = $107) AND (token_hash = ANY (ARRAY[$108, $109, $110, $111, $112, $113])) AND (organization_id = $115))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $114)) AND (entity_id = (b.id)::text))
                          SubPlan 10
                            ->  GroupAggregate  (cost=0.56..33.60 rows=1 width=80)
                                  Filter: (count(DISTINCT st_19.token_hash) >= $127)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_19  (cost=0.56..33.59 rows=1 width=113)
                                        Index Cond: ((entity_type = $117) AND (field = $118) AND (token_hash = ANY (ARRAY[$119, $120, $121, $122, $123, $124])) AND (organization_id = $126))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $125)) AND (entity_id = (person_profile.id)::text))
                    ->  Hash  (cost=1645.07..1645.07 rows=751 width=949)
                          ->  Bitmap Heap Scan on entity_indexes ei  (cost=823.83..1645.07 rows=751 width=949)
                                Recheck Cond: ((entity_type = $13) AND (tenant_id IS NOT NULL) AND (tenant_id = $16) AND (organization_id IS NOT NULL) AND (organization_id = $15))
                                Filter: (deleted_at IS NULL)
                                ->  BitmapAnd  (cost=823.83..823.83 rows=751 width=0)
                                      ->  Bitmap Index Scan on entity_indexes_type_tenant_idx  (cost=0.00..43.87 rows=3036 width=0)
                                            Index Cond: ((entity_type = $13) AND (tenant_id IS NOT NULL) AND (tenant_id = $16))
                                      ->  Bitmap Index Scan on entity_indexes_org_idx  (cost=0.00..779.33 rows=69091 width=0)
                                            Index Cond: ((organization_id IS NOT NULL) AND (organization_id = $15))
              ->  Hash  (cost=1645.07..1645.07 rows=751 width=949)
                    ->  Bitmap Heap Scan on entity_indexes ei_person_profile  (cost=823.83..1645.07 rows=751 width=949)
                          Recheck Cond: ((entity_type = $14) AND (tenant_id IS NOT NULL) AND (tenant_id = $16) AND (organization_id IS NOT NULL) AND (organization_id = $15))
                          Filter: (deleted_at IS NULL)
                          ->  BitmapAnd  (cost=823.83..823.83 rows=751 width=0)
                                ->  Bitmap Index Scan on entity_indexes_type_tenant_idx  (cost=0.00..43.87 rows=3036 width=0)
                                      Index Cond: ((entity_type = $14) AND (tenant_id IS NOT NULL) AND (tenant_id = $16))
                                ->  Bitmap Index Scan on entity_indexes_org_idx  (cost=0.00..779.33 rows=69091 width=0)
                                      Index Cond: ((organization_id IS NOT NULL) AND (organization_id = $15))
```
</details>

<details><summary>generic plan for queryid -671810252638409561</summary>

```
Seq Scan on customer_addresses c0  (cost=0.00..4739.16 rows=2106 width=32)
  Filter: ((latitude IS NOT NULL) AND (longitude IS NOT NULL) AND (tenant_id = $1) AND (organization_id = $2))
```
</details>

### Lock waits

_No data._

## 7. Findings

App `c6b7e7f81c`, without the fixes. The smoke gate **failed**: 9 of 515 requests, k6 exit 99.

| Failed requests | Request | Result |
|---|---|---|
| 4 of 10 | `heavy.deals.map:page` | HTTP 500 ([#11365](https://github.com/open-mercato/open-mercato/issues/11365)) |
| 1 | `heavy.calendar.month:page` | HTTP 500 while map requests were running |
| 1 | `heavy.bulk.owner:post.100` | HTTP 503 while map requests were running |
| 3 of 3 | `search.list:noHit` | no response within 60 s; no map request overlapped ([#11369](https://github.com/open-mercato/open-mercato/issues/11369)) |

- The app log shows database connection timeouts. That the calendar and bulk errors are a side effect of the map requests is inferred from the overlap.
- The no-match count and list statements averaged 73 s each over two completed calls, and one was still running after the test ended.
- Laptop: a local development server and containers were running during this run (overall CPU about 25-30% when checked beforehand).

## 8. Limitations of this run

- Protocol VUs do not hold SSE connections (core k6 has no EventSource); only browser VUs do, so SSE fan-out is under-represented.
- App runtime metrics (pool, event loop, heap) are exported by the OTLP metric reader every 60 s (the telemetry package builds the reader without an interval), so short spikes are averaged. The pool gauges are point samples at export time and can read 0 while the pool is saturated in between; use `DB pool wait p95`, `Postgres backends` and app `timeout exceeded when trying to connect` errors for pool saturation.
- Seeded records have no action_logs history; the changelog tab is sparse for them.
- The generator reaches the SUT over the internet (RTT p50 71.52 ms before the run): every k6 sample includes that path and its jitter. Runs are comparable only from the same generator location and connection.
