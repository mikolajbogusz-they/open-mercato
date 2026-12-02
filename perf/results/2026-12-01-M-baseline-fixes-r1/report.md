# Perf report: 2026-12-01-M-baseline-fixes-r1

## 1. Environment

| Item | Value |
|---|---|
| Run | 2026-12-01-M-baseline-fixes-r1 |
| Scenario / profile | baseline / baseline |
| Tier / dataset | M (anchor 2026-12-01, age 0 d, snapshot M-47fc68d2-202612011313) |
| Git SHA | dd4ef26bde8819a22deb49edd79f4883ce529b2f |
| Image | sha256:4417c2c1835bc2b70d7f3eb8fe2a4b304f8911135fb256c4ed236fd857a3f1ec |
| Migration head | 37868d0c05f7dd75 (latest Migration20261127212933_customers) |
| Env hash | 11266ab24421085f218aa3c8be05c237821987e0c195a38460881ca1735641a2 |
| Notable overrides | OM_INIT_SUPERADMIN_EMAIL=superadmin@perf.local, TENANT_DATA_ENCRYPTION=true, ENABLE_CRUD_API_CACHE=true, NODE_ENV=production, RATE_LIMIT_LOGIN_IP_POINTS=10000, TELEMETRY_SAMPLING_RATIO=0.01, DB_POOL_MAX=20, DB_POOL_MIN=2, NODE_OPTIONS=--max-old-space-size=4096, WORKER_DB_POOL_MAX=8, WORKER_NODE_OPTIONS=--max-old-space-size=2048, REDIS_MAXMEMORY=1gb, PG_MAX_CONNECTIONS=100, PG_SHARED_BUFFERS=2GB, PG_EFFECTIVE_CACHE_SIZE=6GB, PG_WORK_MEM=32MB, PG_MAINTENANCE_WORK_MEM=512MB |
| Hardware | vps-8c16g nproc=8 memBytes=16361058304 disk_sda=ssd kernel=Linux 7.0.0-44-generic dockerCpus=8 dockerMemBytes=16361058304 |
| Generator | laptop-kris-home-wifi-tsexit, RTT p50 76.49 ms / p95 118.25 ms before the run, p50 72 ms / p95 79.64 ms after |
| k6 | k6 v1.8.2 (commit/682f083071, go1.26.4, linux/arm64) |
| Window | 2026-12-01T14:33:07.909Z → 2026-12-01T15:16:25.425Z |
| Modules | 77 static (10 env-gated not counted) |

## 2. Summary

- Saturation point: not reached in this run
- Worst endpoints by p95: `search.list:common` 17.8 s, `heavy.encrypted.sort:people.name` 11.1 s, `heavy.encrypted.sort:people.primaryEmail` 10.6 s
- Error budget: 8800 requests, 0.00% errors, 0.00% optimistic-lock conflicts
- Server-side p95 at the proxy (Caddy, excludes the generator network): run 1163 ms avg / 10.0 s ms peak; step baseline 1103 ms avg / 10.0 s ms peak
- Generator is remote (RTT p50 76.49 ms): k6 latencies include the network path; compare rounds on the server-side p95 above.
- **Network was noisy:** RTT p95 118.25 ms before the run; RTT p95 79.64 ms after the run. Treat k6 latencies of this run as unreliable; re-run if the server-side p95 does not explain the result.
- Previous comparable run: none

## 3. Latency per tag

Reference lines (non-failing): read p95 < 500 ms, errors < 1.00%. Warmup excluded. Source: k6 CSV output.

### Load steps

| Step | VUs | Requests | Req/s | Read p95 ms | Errors | Started |
|---|---|---|---|---|---|---|
| baseline | 1 | 8800 | 3.6 | 466 | 0.00% | 2026-12-01T14:36:01.000Z |

### All measured steps

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | read | all | 50 | 135 | 261 | 1261 | 2003 | 0.00% | 0.00% | – |
| companies.list:definitions | read | all | 50 | 168 | 205 | 228 | 248 | 0.00% | 0.00% | – |
| companies.list:dictionary.lifecycle-stages | read | all | 50 | 166 | 260 | 510 | 521 | 0.00% | 0.00% | – |
| companies.list:dictionary.sources | read | all | 50 | 171 | 243 | 390 | 521 | 0.00% | 0.00% | – |
| companies.list:dictionary.statuses | read | all | 50 | 171 | 201 | 229 | 248 | 0.00% | 0.00% | – |
| companies.list:list | read | all | 100 | 173 | 258 | 524 | 667 | 0.00% | 0.00% | – |
| companies.list:perspectives | read | all | 50 | 121 | 250 | 1162 | 2002 | 0.00% | 0.00% | – |
| company.360:counts | read | all | 50 | 132 | 183 | 208 | 221 | 0.00% | 0.00% | – |
| company.360:detail | read | all | 50 | 314 | 396 | 423 | 445 | 0.00% | 0.00% | – |
| company.360:dictionary.lifecycle-stages | read | all | 50 | 161 | 201 | 228 | 245 | 0.00% | 0.00% | – |
| company.360:dictionary.sources | read | all | 50 | 164 | 201 | 209 | 210 | 0.00% | 0.00% | – |
| company.360:dictionary.statuses | read | all | 50 | 166 | 203 | 216 | 224 | 0.00% | 0.00% | – |
| company.360:people | read | all | 50 | 244 | 330 | 334 | 334 | 0.00% | 0.00% | – |
| company.360:planned | read | all | 50 | 154 | 204 | 291 | 348 | 0.00% | 0.00% | – |
| company.360:roles | read | all | 50 | 140 | 192 | 211 | 216 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | all | 50 | 184 | 219 | 233 | 243 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | all | 50 | 166 | 199 | 228 | 243 | 0.00% | 0.00% | – |
| company.360:tab.customer_accounts | read | all | 50 | 121 | 159 | 174 | 187 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | all | 50 | 181 | 226 | 237 | 243 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | all | 50 | 369 | 434 | 456 | 461 | 0.00% | 0.00% | – |
| company.360:tab.eudr | read | all | 50 | 118 | 148 | 165 | 175 | 0.00% | 0.00% | – |
| company.360:tab.files | read | all | 50 | 166 | 206 | 228 | 243 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | all | 50 | 178 | 220 | 233 | 243 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | all | 50 | 132 | 169 | 210 | 231 | 0.00% | 0.00% | – |
| company.360:timeline | read | all | 50 | 156 | 203 | 245 | 258 | 0.00% | 0.00% | – |
| company.360:timeline.page | read | all | 1 | 130 | 130 | 130 | 130 | 0.00% | 0.00% | – |
| dashboard:layout | read | all | 50 | 179 | 277 | 345 | 374 | 0.00% | 0.00% | – |
| dashboard:widget.customer-todos | read | all | 50 | 318 | 363 | 388 | 403 | 0.00% | 0.00% | – |
| dashboard:widget.new-customers | read | all | 50 | 245 | 310 | 370 | 374 | 0.00% | 0.00% | – |
| dashboard:widget.new-deals | read | all | 50 | 206 | 262 | 339 | 368 | 0.00% | 0.00% | – |
| dashboard:widget.next-interactions | read | all | 50 | 230 | 307 | 340 | 355 | 0.00% | 0.00% | – |
| deal.detail:comments | read | all | 50 | 253 | 336 | 369 | 383 | 0.00% | 0.00% | – |
| deal.detail:companies | read | all | 50 | 170 | 217 | 247 | 272 | 0.00% | 0.00% | – |
| deal.detail:detail | read | all | 50 | 421 | 485 | 535 | 548 | 0.00% | 0.00% | – |
| deal.detail:interactions | read | all | 50 | 93.0 | 118 | 173 | 176 | 0.00% | 0.00% | – |
| deal.detail:people | read | all | 50 | 174 | 218 | 285 | 345 | 0.00% | 0.00% | – |
| deal.detail:planned | read | all | 50 | 374 | 412 | 421 | 422 | 0.00% | 0.00% | – |
| deals.list:definitions | read | all | 50 | 150 | 214 | 347 | 473 | 0.00% | 0.00% | – |
| deals.list:list | read | all | 100 | 398 | 493 | 525 | 532 | 0.00% | 0.00% | – |
| deals.list:perspectives | read | all | 50 | 150 | 199 | 341 | 466 | 0.00% | 0.00% | – |
| deals.list:pipelines | read | all | 50 | 151 | 210 | 349 | 473 | 0.00% | 0.00% | – |
| deals.list:summary | read | all | 50 | 827 | 902 | 972 | 1005 | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | all | 50 | 131 | 143 | 190 | 192 | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | all | 50 | 278 | 475 | 915 | 1109 | 0.00% | 0.00% | – |
| deals.pipeline:dictionary.currency | read | all | 50 | 180 | 266 | 386 | 465 | 0.00% | 0.00% | – |
| deals.pipeline:lane | read | all | 400 | 204 | 252 | 318 | 327 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | all | 50 | 128 | 197 | 221 | 235 | 0.00% | 0.00% | – |
| deals.pipeline:stages | read | all | 50 | 109 | 123 | 190 | 192 | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.100 | heavy | all | 50 | 104 | 154 | 346 | 515 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | all | 250 | 500 | 779 | 1029 | 3577 | 0.00% | 0.00% | – |
| heavy.deals.map:page | heavy | all | 250 | 853 | 1181 | 1424 | 1675 | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | all | 50 | 875 | 1055 | 1350 | 1393 | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | all | 50 | 874 | 1043 | 1111 | 1144 | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | all | 50 | 934 | 1157 | 1417 | 1463 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | all | 50 | 123 | 196 | 243 | 248 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | all | 50 | 6156 | 6455 | 6532 | 6586 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | all | 50 | 10.6 s | 11.1 s | 11.3 s | 11.3 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | all | 50 | 10.1 s | 10.6 s | 10.7 s | 10.7 s | 0.00% | 0.00% | – |
| login:login | auth | all | 50 | 166 | 263 | 408 | 520 | 0.00% | 0.00% | – |
| people.list:assignable.staff | read | all | 50 | 177 | 409 | 527 | 532 | 0.00% | 0.00% | – |
| people.list:definitions | read | all | 50 | 161 | 249 | 482 | 523 | 0.00% | 0.00% | – |
| people.list:dictionary.lifecycle-stages | read | all | 50 | 167 | 306 | 482 | 523 | 0.00% | 0.00% | – |
| people.list:dictionary.sources | read | all | 50 | 170 | 287 | 482 | 522 | 0.00% | 0.00% | – |
| people.list:dictionary.statuses | read | all | 50 | 170 | 299 | 482 | 522 | 0.00% | 0.00% | – |
| people.list:list | read | all | 100 | 242 | 360 | 556 | 642 | 0.00% | 0.00% | – |
| people.list:perspectives | read | all | 50 | 138 | 400 | 554 | 575 | 0.00% | 0.00% | – |
| person.360:counts | read | all | 50 | 114 | 198 | 427 | 519 | 0.00% | 0.00% | – |
| person.360:detail | read | all | 50 | 220 | 324 | 364 | 387 | 0.00% | 0.00% | – |
| person.360:dictionary.lifecycle-stages | read | all | 50 | 163 | 191 | 335 | 386 | 0.00% | 0.00% | – |
| person.360:dictionary.sources | read | all | 50 | 164 | 196 | 335 | 386 | 0.00% | 0.00% | – |
| person.360:dictionary.statuses | read | all | 50 | 166 | 194 | 335 | 386 | 0.00% | 0.00% | – |
| person.360:planned | read | all | 50 | 124 | 216 | 439 | 519 | 0.00% | 0.00% | – |
| person.360:roles | read | all | 50 | 157 | 188 | 333 | 383 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | all | 50 | 194 | 242 | 426 | 521 | 0.00% | 0.00% | – |
| person.360:tab.changelog | read | all | 50 | 164 | 210 | 242 | 271 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | all | 50 | 186 | 245 | 425 | 521 | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | all | 50 | 110 | 188 | 299 | 358 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | all | 50 | 132 | 215 | 315 | 361 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | all | 50 | 200 | 455 | 497 | 521 | 0.00% | 0.00% | – |
| person.360:tab.files | read | all | 50 | 165 | 207 | 244 | 271 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | all | 50 | 182 | 230 | 314 | 326 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | all | 50 | 125 | 215 | 313 | 361 | 0.00% | 0.00% | – |
| person.360:timeline | read | all | 50 | 132 | 259 | 646 | 768 | 0.00% | 0.00% | – |
| person.360:timeline.page | read | all | 2 | 235 | 346 | 355 | 358 | 0.00% | 0.00% | – |
| search.global:query | read | all | 50 | 1255 | 5800 | 19.7 s | 20.1 s | 0.00% | 0.00% | over ref |
| search.list:common | read | all | 50 | 1378 | 17.8 s | 19.0 s | 19.7 s | 0.00% | 0.00% | over ref |
| search.list:noHit | read | all | 50 | 108 | 197 | 387 | 451 | 0.00% | 0.00% | – |
| search.list:prefix | read | all | 50 | 1431 | 2487 | 3216 | 3401 | 0.00% | 0.00% | over ref |
| search.list:unique | read | all | 50 | 191 | 517 | 779 | 788 | 0.00% | 0.00% | over ref |
| shell:ai.actions | shell | all | 400 | 151 | 214 | 384 | 522 | 0.00% | 0.00% | – |
| shell:feature.check | shell | all | 400 | 130 | 202 | 405 | 524 | 0.00% | 0.00% | – |
| shell:messages.unread | shell | all | 400 | 134 | 203 | 417 | 524 | 0.00% | 0.00% | – |
| shell:notifications | shell | all | 400 | 146 | 216 | 424 | 525 | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | all | 400 | 146 | 216 | 418 | 524 | 0.00% | 0.00% | – |
| shell:organization.switcher | shell | all | 400 | 136 | 206 | 424 | 524 | 0.00% | 0.00% | – |
| shell:progress.active | shell | all | 400 | 154 | 244 | 427 | 525 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | all | 50 | 119 | 140 | 190 | 191 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | all | 50 | 307 | 464 | 558 | 575 | 0.00% | 0.00% | – |
| write.deal.create:create | write | all | 50 | 135 | 201 | 388 | 392 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | all | 50 | 314 | 478 | 524 | 524 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | all | 50 | 160 | 375 | 489 | 526 | 0.00% | 0.00% | – |
| write.interaction:create | write | all | 50 | 142 | 232 | 444 | 508 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | all | 50 | 107 | 153 | 352 | 523 | 0.00% | 0.00% | – |
| write.person.create:address | write | all | 50 | 116 | 192 | 328 | 340 | 0.00% | 0.00% | – |
| write.person.create:create | write | all | 50 | 144 | 346 | 711 | 888 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | all | 50 | 134 | 197 | 412 | 415 | 0.00% | 0.00% | – |
| write.person.edit:update | write | all | 50 | 225 | 355 | 524 | 527 | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | all | 50 | 113 | 127 | 135 | 140 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | all | 50 | 126 | 176 | 211 | 230 | 0.00% | 0.00% | – |
| write.task.complete:create | write | all | 47 | 135 | 217 | 467 | 533 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | all | 50 | 98.4 | 114 | 128 | 139 | 0.00% | 0.00% | – |

## 4. Journeys and Web Vitals

| Journey | Count | p50 ms | p95 ms | Max ms |
|---|---|---|---|---|
| people.list | 50 | 696 | 1063 | 1913 |
| person.360 | 50 | 789 | 1253 | 2231 |
| companies.list | 50 | 545 | 703 | 2958 |
| company.360 | 50 | 849 | 1033 | 1176 |
| deals.pipeline | 50 | 1591 | 1855 | 2339 |
| deals.list | 50 | 1371 | 1491 | 1675 |
| dashboard | 50 | 470 | 522 | 557 |
| search.list | 50 | 3142 | 19.3 s | 22.0 s |
| search.global | 50 | 1257 | 5802 | 20.1 s |
| write.interaction | 50 | 254 | 355 | 903 |
| write.person.edit | 50 | 364 | 510 | 942 |
| write.deal.stage | 50 | 483 | 749 | 1051 |
| write.person.create | 50 | 265 | 509 | 1029 |
| write.deal.create | 50 | 135 | 202 | 393 |
| write.task.complete | 50 | 361 | 454 | 864 |
| write.deal.comment | 50 | 427 | 589 | 703 |
| write.tag.assign | 50 | 114 | 128 | 140 |
| heavy.deals.summary | 50 | 938 | 1160 | 1465 |
| heavy.encrypted.sort | 50 | 27.0 s | 27.8 s | 28.5 s |
| heavy.calendar.month | 50 | 2532 | 3780 | 6107 |
| heavy.deals.map | 50 | 1600 | 2020 | 2361 |
| heavy.bulk.owner | 50 | 106 | 157 | 518 |

Reference: LCP < 2500 ms, INP < 200 ms, CLS < 0.1.

_No data._

## 5. Resources by window

| Metric | Series | Window | Avg | Peak |
|---|---|---|---|---|
| CPU cores | app | run | 0.71 | 0.91 |
| CPU cores | meilisearch | run | 0.22 | 0.39 |
| CPU cores | monitoring (sum) | run | 0.10 | 0.21 |
| CPU cores | postgres | run | 0.44 | 0.79 |
| CPU cores | redis | run | 0.02 | 0.02 |
| CPU cores | tls | run | 0.00 | 0.01 |
| CPU cores | worker | run | 0.22 | 0.40 |
| Working set | app | run | 1.5 GiB | 2.7 GiB |
| Working set | meilisearch | run | 1.3 GiB | 1.5 GiB |
| Working set | monitoring (sum) | run | 998.5 MiB | 1.0 GiB |
| Working set | postgres | run | 2.4 GiB | 2.5 GiB |
| Working set | redis | run | 14.1 MiB | 16.4 MiB |
| Working set | scheduler | run | 3.3 MiB | 3.3 MiB |
| Working set | tls | run | 24.9 MiB | 27.5 MiB |
| Working set | worker | run | 528.9 MiB | 1.1 GiB |
| DB pool used | om-app | run | 0.0 | 2 |
| DB pool used | om-worker | run | 0.3 | 3 |
| DB pool pending | om-app | run | 0 | 0 |
| DB pool pending | om-worker | run | 0 | 0 |
| DB pool wait p95 | om-app | run | 50.2 ms | 198 ms |
| DB pool wait p95 | om-worker | run | 1.0 ms | 1.0 ms |
| Event loop utilization | om-app | run | 66.2% | 97.5% |
| Event loop utilization | om-worker | run | 14.2% | 66.6% |
| Event loop delay p99 | om-app | run | 2203 ms | 9639 ms |
| Event loop delay p99 | om-worker | run | 21.9 ms | 27.8 ms |
| V8 heap used | om-app | run | 992.5 MiB | 1.8 GiB |
| V8 heap used | om-worker | run | 327.2 MiB | 528.4 MiB |
| BullMQ waiting | total | run | 0 | 0 |
| BullMQ active | total | run | 1.4 | 2 |
| Redis memory | total | run | 8.5 MiB | 11.0 MiB |
| Postgres backends | total | run | 11.6 | 31 |
| Postgres cache hit | total | run | 95.6% | 99.8% |
| Disk busy | total | run | 16.2% | 71.6% |
| CPU steal | total | run | 0.0% | 0.0% |
| Server-side p95 (Caddy) | total | run | 1163 ms | 10.0 s ms |

## 6. Database

- Cache hit ratio: 95.59%; temp files: 2 (69.4 MiB); deadlocks: 0; lock waits logged: 0; slow statements (> 500 ms) logged: 142
- Connections at capture: active=1 (max_connections 100)

### Top statements by total time

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| 8176153706851281212 | 62 | 145.2 s | 2342 | 183371 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| -7892184462973829065 | 1 | 95.9 s | 95.9 s | 0 | – | `select "b"."id" as "id", "b"."display_name" as "display_name", "b"."description" as "description", "b"."owner_user_id" as "owner_user_id", "b"."created_by_user_` |
| 1782381430238645309 | 1 | 83.6 s | 83.6 s | 1 | – | `select count(*) as "count" from (select $117 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."dele` |
| -744275930277322797 | 30 | 82.7 s | 2757 | 300 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| 7783702588199545481 | 260 | 49.8 s | 191 | 780 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -5380052300774415267 | 208 | 41.2 s | 198 | 21008 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -4256603657432147342 | 178 | 31.5 s | 177 | 37 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -7650150044181167314 | 260 | 31.3 s | 120 | 8027255 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |
| 7230366356365011178 | 22 | 29.7 s | 1349 | 25871 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| -6415956729649620497 | 2715 | 24.3 s | 8.9 | 2715 | – | `select count(*) as "count" from "entity_indexes" as "ei" where "ei"."entity_type" = $1 and "ei"."tenant_id" = $2 and "ei"."deleted_at" is null` |

### Top statements by mean time (calls >= 5)

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -744275930277322797 | 30 | 82.7 s | 2757 | 300 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| 8176153706851281212 | 62 | 145.2 s | 2342 | 183371 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| -4906834316677706238 | 5 | 7398 | 1480 | 50 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2, $3) and ("search_tokens"."en` |
| 7230366356365011178 | 22 | 29.7 s | 1349 | 25871 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| 7523459720432802431 | 9 | 7917 | 880 | 2563 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4, $5, $6, $7, $8) and "field" in ($9, $10, $11, $12, $13, $14, $` |
| -6917138016680690405 | 52 | 23.2 s | 446 | 3901378 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| -7583346701877529958 | 52 | 21.6 s | 415 | 3901378 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."primary_email" as "primary_email" from "customer_entit` |
| 4580799614292967401 | 36 | 8393 | 233 | 2323 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4, $5, $6) and "field" in ($7, $8, $9, $10, $11, $12, $13, $14, $` |
| -7970376996663189024 | 15 | 3481 | 232 | 15 | – | `select count(*) as "count" from "customer_interactions" as "b" where "b"."tenant_id" = $1 and "b"."deleted_at" is null` |
| -7847573425669466750 | 52 | 10.6 s | 203 | 2 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |

### Plans

<details><summary>auto_explain 95.9 s ms at 2026-12-01 14:36:30.734 UTC</summary>

```
	Query Text: select "b"."id" as "id", "b"."display_name" as "display_name", "b"."description" as "description", "b"."owner_user_id" as "owner_user_id", "b"."created_by_user_id" as "created_by_user_id", "b"."primary_email" as "primary_email", "b"."primary_phone" as "primary_phone", "b"."status" as "status", "b"."lifecycle_stage" as "lifecycle_stage", "b"."source" as "source", "b"."next_interaction_at" as "next_interaction_at", "b"."next_interaction_name" as "next_interaction_name", "b"."next_interaction_ref_id" as "next_interaction_ref_id", "b"."next_interaction_icon" as "next_interaction_icon", "b"."next_interaction_color" as "next_interaction_color", "b"."organization_id" as "organization_id", "b"."tenant_id" as "tenant_id", "b"."kind" as "kind", "b"."created_at" as "created_at", "b"."updated_at" as "updated_at", coalesce(coalesce("ei"."doc" -> $1, "ei"."doc" -> $2), coalesce("ei_person_profile"."doc" -> $3, "ei_person_profile"."doc" -> $4)) as "cf_buying_role", coalesce(coalesce("ei"."doc" -> $5, "ei"."doc" -> $6), coalesce("ei_person_profile"."doc" -> $7, "ei_person_profile"."doc" -> $8)) as "cf_preferred_pronouns", coalesce(coalesce("ei"."doc" -> $9, "ei"."doc" -> $10), coalesce("ei_person_profile"."doc" -> $11, "ei_person_profile"."doc" -> $12)) as "cf_newsletter_opt_in" from "customer_entities" as "b" left join "entity_indexes" as "ei" on "ei"."entity_type" = $13 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $14 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where "b"."organization_id" in ($15) and "b"."tenant_id" = $16 and "b"."deleted_at" is null and "b"."kind" = $17 and ((exists (select 1 as "one" from "search_tokens" as "st_10" where "st_10"."entity_type" = $18 and "st_10"."field" = $19 and "st_10"."entity_id" = "b"."id"::text and "st_10"."token_hash" in ($20, $21, $22, $23, $24, $25) and "st_10"."tenant_id" is not distinct from $26 and "st_10"."organization_id" in ($27) group by "st_10"."entity_id", "st_10"."field" having count(distinct "st_10"."token_hash") >= $28) or exists (select 1 as "one" from "search_tokens" as "st_11" where "st_11"."entity_type" = $29 and "st_11"."field" = $30 and "st_11"."entity_id" = "person_profile"."id"::text and "st_11"."token_hash" in ($31, $32, $33, $34, $35, $36) and "st_11"."tenant_id" is not distinct from $37 and "st_11"."organization_id" in ($38) group by "st_11"."entity_id", "st_11"."field" having count(distinct "st_11"."token_hash") >= $39)) or (exists (select 1 as "one" from "search_tokens" as "st_12" where "st_12"."entity_type" = $40 and "st_12"."field" = $41 and "st_12"."entity_id" = "b"."id"::text and "st_12"."token_hash" in ($42, $43, $44, $45, $46, $47) and "st_12"."tenant_id" is not distinct from $48 and "st_12"."organization_id" in ($49) group by "st_12"."entity_id", "st_12"."field" having count(distinct "st_12"."token_hash") >= $50) or exists (select 1 as "one" from "search_tokens" as "st_13" where "st_13"."entity_type" = $51 and "st_13"."field" = $52 and "st_13"."entity_id" = "person_profile"."id"::text and "st_13"."token_hash" in ($53, $54, $55, $56, $57, $58) and "st_13"."tenant_id" is not distinct from $59 and "st_13"."organization_id" in ($60) group by "st_13"."entity_id", "st_13"."field" having count(distinct "st_13"."token_hash") >= $61)) or (exists (select 1 as "one" from "search_tokens" as "st_14" where "st_14"."entity_type" = $62 and "st_14"."field" = $63 and "st_14"."entity_id" = "b"."id"::text and "st_14"."token_hash" in ($64, $65, $66, $67, $68, $69) and "st_14"."tenant_id" is not distinct from $70 and "st_14"."organization_id" in ($71) group by "st_14"."entity_id", "st_14"."field" having count(distinct "st_14"."token_hash") >= $72) or exists (select 1 as "one" from "search_tokens" as "st_15" where "st_15"."entity_type" = $73 and "st_15"."field" = $74 and "st_15"."entity_id" = "person_profile"."id"::text and "st_15"."token_hash" in ($75, $76, $77, $78, $79, $80) and "st_15"."tenant_id" is not distinct from $81 and "st_15"."organization_id" in ($82) group by "st_15"."entity_id", "st_15"."field" having count(distinct "st_15"."token_hash") >= $83)) or (exists (select 1 as "one" from "search_tokens" as "st_16" where "st_16"."entity_type" = $84 and "st_16"."field" = $85 and "st_16"."entity_id" = "b"."id"::text and "st_16"."token_hash" in ($86, $87, $88, $89, $90, $91) and "st_16"."tenant_id" is not distinct from $92 and "st_16"."organization_id" in ($93) group by "st_16"."entity_id", "st_16"."field" having count(distinct "st_16"."token_hash") >= $94) or exists (select 1 as "one" from "search_tokens" as "st_17" where "st_17"."entity_type" = $95 and "st_17"."field" = $96 and "st_17"."entity_id" = "person_profile"."id"::text and "st_17"."token_hash" in ($97, $98, $99, $100, $101, $102) and "st_17"."tenant_id" is not distinct from $103 and "st_17"."organization_id" in ($104) group by "st_17"."entity_id", "st_17"."field" having count(distinct "st_17"."token_hash") >= $105)) or (exists (select 1 as "one" from "search_tokens" as "st_18" where "st_18"."entity_type" = $106 and "st_18"."field" = $107 and "st_18"."entity_id" = "b"."id"::text and "st_18"."token_hash" in ($108, $109, $110, $111, $112, $113) and "st_18"."tenant_id" is not distinct from $114 and "st_18"."organization_id" in ($115) group by "st_18"."entity_id", "st_18"."field" having count(distinct "st_18"."token_hash") >= $116) or exists (select 1 as "one" from "search_tokens" as "st_19" where "st_19"."entity_type" = $117 and "st_19"."field" = $118 and "st_19"."entity_id" = "person_profile"."id"::text and "st_19"."token_hash" in ($119, $120, $121, $122, $123, $124) and "st_19"."tenant_id" is not distinct from $125 and "st_19"."organization_id" in ($126) group by "st_19"."entity_id", "st_19"."field" having count(distinct "st_19"."token_hash") >= $127))) order by "b"."id" asc limit $128 offset $129
	Limit  (cost=1.41..35771.24 rows=20 width=744) (actual time=95921.147..95921.156 rows=0 loops=1)
	  Buffers: shared hit=8711029 read=877615 dirtied=61 written=1230
	  I/O Timings: shared read=77401.662 write=14.414
	  ->  Nested Loop Left Join  (cost=1.41..122202261.04 rows=68327 width=744) (actual time=95921.145..95921.153 rows=0 loops=1)
	        Buffers: shared hit=8711029 read=877615 dirtied=61 written=1230
	        I/O Timings: shared read=77401.662 write=14.414
	        ->  Nested Loop Left Join  (cost=0.98..122130909.91 rows=68327 width=1537) (actual time=95921.144..95921.151 rows=0 loops=1)
	              Buffers: shared hit=8711029 read=877615 dirtied=61 written=1230
	              I/O Timings: shared read=77401.662 write=14.414
	              ->  Merge Left Join  (cost=0.83..122118534.12 rows=68327 width=664) (actual time=95921.143..95921.150 rows=0 loops=1)
	                    Merge Cond: (b.id = person_profile.entity_id)
	                    Filter: (EXISTS(SubPlan 1) OR EXISTS(SubPlan 2) OR EXISTS(SubPlan 3) OR EXISTS(SubPlan 4) OR EXISTS(SubPlan 5) OR EXISTS(SubPlan 6) OR EXISTS(SubPlan 7) OR EXISTS(SubPlan 8) OR EXISTS(SubPlan 9) OR EXISTS(SubPlan 10))
	                    Rows Removed by Filter: 75001
	                    Buffers: shared hit=8711029 read=877615 dirtied=61 written=1230
	                    I/O Timings: shared read=77401.662 write=14.414
	                    ->  Index Scan using idx_ce_tenant_org_person_id on customer_entities b  (cost=0.42..10201.18 rows=68394 widt
…(truncated)
```
</details>

<details><summary>auto_explain 83.6 s ms at 2026-12-01 14:34:51.672 UTC</summary>

```
	Query Text: select count(*) as "count" from (select 1 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."deleted_at" is null and "b"."kind" = $3 and exists (select 1 as "one" from (select 1) as "om_count_seed" left join "entity_indexes" as "ei" on "ei"."entity_type" = $4 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $5 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where ((exists (select 1 as "one" from "search_tokens" as "st_0" where "st_0"."entity_type" = $6 and "st_0"."field" = $7 and "st_0"."entity_id" = "b"."id"::text and "st_0"."token_hash" in ($8, $9, $10, $11, $12, $13) and "st_0"."tenant_id" is not distinct from $14 and "st_0"."organization_id" in ($15) group by "st_0"."entity_id", "st_0"."field" having count(distinct "st_0"."token_hash") >= $16) or exists (select 1 as "one" from "search_tokens" as "st_1" where "st_1"."entity_type" = $17 and "st_1"."field" = $18 and "st_1"."entity_id" = "person_profile"."id"::text and "st_1"."token_hash" in ($19, $20, $21, $22, $23, $24) and "st_1"."tenant_id" is not distinct from $25 and "st_1"."organization_id" in ($26) group by "st_1"."entity_id", "st_1"."field" having count(distinct "st_1"."token_hash") >= $27)) or (exists (select 1 as "one" from "search_tokens" as "st_2" where "st_2"."entity_type" = $28 and "st_2"."field" = $29 and "st_2"."entity_id" = "b"."id"::text and "st_2"."token_hash" in ($30, $31, $32, $33, $34, $35) and "st_2"."tenant_id" is not distinct from $36 and "st_2"."organization_id" in ($37) group by "st_2"."entity_id", "st_2"."field" having count(distinct "st_2"."token_hash") >= $38) or exists (select 1 as "one" from "search_tokens" as "st_3" where "st_3"."entity_type" = $39 and "st_3"."field" = $40 and "st_3"."entity_id" = "person_profile"."id"::text and "st_3"."token_hash" in ($41, $42, $43, $44, $45, $46) and "st_3"."tenant_id" is not distinct from $47 and "st_3"."organization_id" in ($48) group by "st_3"."entity_id", "st_3"."field" having count(distinct "st_3"."token_hash") >= $49)) or (exists (select 1 as "one" from "search_tokens" as "st_4" where "st_4"."entity_type" = $50 and "st_4"."field" = $51 and "st_4"."entity_id" = "b"."id"::text and "st_4"."token_hash" in ($52, $53, $54, $55, $56, $57) and "st_4"."tenant_id" is not distinct from $58 and "st_4"."organization_id" in ($59) group by "st_4"."entity_id", "st_4"."field" having count(distinct "st_4"."token_hash") >= $60) or exists (select 1 as "one" from "search_tokens" as "st_5" where "st_5"."entity_type" = $61 and "st_5"."field" = $62 and "st_5"."entity_id" = "person_profile"."id"::text and "st_5"."token_hash" in ($63, $64, $65, $66, $67, $68) and "st_5"."tenant_id" is not distinct from $69 and "st_5"."organization_id" in ($70) group by "st_5"."entity_id", "st_5"."field" having count(distinct "st_5"."token_hash") >= $71)) or (exists (select 1 as "one" from "search_tokens" as "st_6" where "st_6"."entity_type" = $72 and "st_6"."field" = $73 and "st_6"."entity_id" = "b"."id"::text and "st_6"."token_hash" in ($74, $75, $76, $77, $78, $79) and "st_6"."tenant_id" is not distinct from $80 and "st_6"."organization_id" in ($81) group by "st_6"."entity_id", "st_6"."field" having count(distinct "st_6"."token_hash") >= $82) or exists (select 1 as "one" from "search_tokens" as "st_7" where "st_7"."entity_type" = $83 and "st_7"."field" = $84 and "st_7"."entity_id" = "person_profile"."id"::text and "st_7"."token_hash" in ($85, $86, $87, $88, $89, $90) and "st_7"."tenant_id" is not distinct from $91 and "st_7"."organization_id" in ($92) group by "st_7"."entity_id", "st_7"."field" having count(distinct "st_7"."token_hash") >= $93)) or (exists (select 1 as "one" from "search_tokens" as "st_8" where "st_8"."entity_type" = $94 and "st_8"."field" = $95 and "st_8"."entity_id" = "b"."id"::text and "st_8"."token_hash" in ($96, $97, $98, $99, $100, $101) and "st_8"."tenant_id" is not distinct from $102 and "st_8"."organization_id" in ($103) group by "st_8"."entity_id", "st_8"."field" having count(distinct "st_8"."token_hash") >= $104) or exists (select 1 as "one" from "search_tokens" as "st_9" where "st_9"."entity_type" = $105 and "st_9"."field" = $106 and "st_9"."entity_id" = "person_profile"."id"::text and "st_9"."token_hash" in ($107, $108, $109, $110, $111, $112) and "st_9"."tenant_id" is not distinct from $113 and "st_9"."organization_id" in ($114) group by "st_9"."entity_id", "st_9"."field" having count(distinct "st_9"."token_hash") >= $115)))) limit $116) as "om_count_probe"
	Aggregate  (cost=47759638.47..47759638.48 rows=1 width=8) (actual time=83562.261..83562.268 rows=1 loops=1)
	  Buffers: shared hit=8965799 read=877516 written=20
	  I/O Timings: shared read=66292.648 write=0.262
	  ->  Limit  (cost=0.29..47759513.46 rows=10001 width=4) (actual time=83562.224..83562.231 rows=0 loops=1)
	        Buffers: shared hit=8965799 read=877516 written=20
	        I/O Timings: shared read=66292.648 write=0.262
	        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..163306876.78 rows=34197 width=4) (actual time=82630.796..82630.803 rows=0 loops=1)
	              Index Cond: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (kind = 'person'::text))
	              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
	              Rows Removed by Filter: 75000
	              Buffers: shared hit=8965799 read=877516 written=20
	              I/O Timings: shared read=66292.648 write=0.262
	              SubPlan 11
	                ->  Nested Loop Left Join  (cost=15.15..2387.62 rows=1 width=0) (actual time=1.100..1.100 rows=0 loops=75000)
	                      Buffers: shared hit=8961482 read=874949 written=20
	                      I/O Timings: shared read=66275.711 write=0.262
	                      InitPlan 1
	                        ->  GroupAggregate  (cost=2.81..2.83 rows=1 width=52) (actual time=0.007..0.007 rows=0 loops=75000)
	                              Filter: (count(DISTINCT st_0.token_hash) >= '6'::bigint)
	                              Buffers: shared hit=299996 read=4
	                              I/O Timings: shared read=0.562
	                              ->  Sort  (cost=2.81..2.82 rows=1 width=113) (actual time=0.007..0.007 rows=0 loops=75000)
	                                    Sort Key: st_0.token_hash
	                                    Sort Method: quicksort  Memory: 25kB
	                                    Buffers: shared hit=299996 read=4
	                                    I/O Timings: shared read=0.562
	                                    ->  Index Scan using search_tokens_entity_idx on search_tokens st_0  (cost=0.57..2.80 rows=1 width=113) (actual time=0.006..0.006 rows=0 loops=75000)
	                                          Index Cond: ((entity_type = 'customers:customer_entity'::text) AND (entity_id = (b.id)::text))
	                                          Filter: ((NOT (tenant_id IS DISTINCT FROM 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid)) AND (field = 'display_name'::text) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (token_hash = ANY ('{0a8962c3e8cee0e67a368656dee7917dbe665135595b13872024c1e8d9f6fe67,4c604a01d0d71ef0b3f8a0512502c6d25fa24ca5bbb0ecad23d
…(truncated)
```
</details>

<details><summary>auto_explain 19.8 s ms at 2026-12-01 14:46:31.439 UTC</summary>

```
	Query Text: select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity_type" in ($3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307, $308) or ("search_tokens"."entity_type" not in ($309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633) and exists (select 1 from "custom_entities_storage" as om_search_source where om_search_source.entity_type = "search_tokens"."entity_type" and om_search_source.entity_id = ("search_tokens"."entity_id")::text and om_search_source.tenant_id = $634 and om_search_source.organization_id is not distinct from "search_tokens"."organization_id"))) and "tenant_id" = $635 and "entity_type" not in ($636, $637, $638, $639, $640, $641, $642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654) and "organization_id" in ($655) and "entity_type" in ($656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666, $667, $668, $669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719) group by "entity_type", "entity_id", "organization_id" having count(distinct token_hash) >= $720 order by count(distinct token_hash) desc limit $721
	Limit  (cost=450787.73..450787.75 rows=10 width=100) (actual time=19822.928..19822.933 rows=10 loops=1)
	  Buffers: shared hit=7781 read=209134 dirtied=27 written=1217, temp read=4440 written=4441
	  I/O Timings: shared read=18796.787 write=9.883, temp read=7.436 write=24.683
	  ->  Sort  (cost=450787.73..450878.34 rows=36245 width=100) (actual time=19814.526..19814.529 rows=10 loops=1)
	        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
	        Sort Method: top-N heapsort  Memory: 26kB
	        Buffers: shared hit=7781 read=209134 dirtied=27 written=1217, temp read=4440 written=4441
	        I/O Timings: shared read=18796.787 write=9.883, temp read=7.436 write=24.683
	        ->  GroupAggregate  (cost=447149.56..450004.49 rows=36245 width=100) (actual time=19716.619..19801.700 rows=86924 loops=1)
	              Group Key: search_tokens.entity_type, search_tokens.entity_id
	              Filter: (count(DISTINCT search_tokens.token_hash) >= '1'::bigint)
	              Buffers: shared hit=7778 read=209134 dirtied=27 written=1217, temp read=4440 written=4441
	              I/O Timings: shared read=18796.787 write=9.883, temp read=7.436 write=24.683
	              ->  Sort  (cost=447149.56..447448.71 rows=119659 width=149) (actual time=19716.552..19753.161 rows=224199 loops=1)
	                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
	                    Sort Method: external merge  Disk: 35520kB
	                    Buffers: shared hit=7778 read=209134 dirtied=27 written=1217, temp read=4440 written=4441
	                    I/O Timings: shared read=18796.787 write=9.883, temp read=7.436 write=24.683
	                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=2.35..437057.18 rows=119659 width=149) (actual time=0.908..19294.179 rows=224199 loops=1)
	                          Index Cond: ((tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (token_hash = ANY ('{2f48b881ea7073f1c6f083b296a360bd4c9cf51edaacba1cd9c34d8ae3d994ec,9d8d7dcb8f6d4d71ffc8277e4a8a4326c93da239cace375d47c4a35830b3e88b}'::text[])))
	                          Filter: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (entity_type <> ALL ('{auth:password_reset,auth:session,auth:user_role,customer_accounts:customer_user_email_verification,customer_accounts:customer_user_password_reset,customer_accounts:customer_user_role,customer_accounts:customer_user_session,customers:customer_deal_company_link,customers:customer_deal_person_link,directory:tenant,example:example_item,forms:form_access_audit,forms:form_attachment,forms:form_submission_actor,forms:form_submission_revision,forms:forms_encryption_key,messages:message_access_token,messages:message_object,messages:message_recipient}'::text[])) AND (entity_type = ANY ('{customers:customer_person_profile,customers:customer_company_profile,customers:customer_comment,customers:customer_deal,customers:custome
…(truncated)
```
</details>

<details><summary>generic plan for queryid 8176153706851281212</summary>

```
GroupAggregate  (cost=178.03..178.57 rows=9 width=37)
  Group Key: entity_id
  Filter: (count(DISTINCT token_hash) >= $25)
  ->  Sort  (cost=178.03..178.09 rows=27 width=102)
        Sort Key: entity_id, token_hash
        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..177.38 rows=27 width=102)
              Index Cond: ((entity_type = $1) AND (field = ANY (ARRAY[$4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22])) AND (token_hash = ANY (ARRAY[$2, $3])) AND (organization_id = $24))
              Filter: (NOT (tenant_id IS DISTINCT FROM $23))
```
</details>

<details><summary>generic plan for queryid -7892184462973829065</summary>

```
Limit  (cost=14510.86..14512.39 rows=611 width=744)
  ->  Sort  (cost=14509.34..14524.61 rows=6110 width=744)
        Sort Key: b.id
        ->  Hash Left Join  (cost=5663.27..14125.11 rows=6110 width=744)
              Hash Cond: ((person_profile.id)::text = ei_person_profile.entity_id)
              ->  Hash Left Join  (cost=4104.72..12344.94 rows=6110 width=1537)
                    Hash Cond: ((b.id)::text = ei.entity_id)
                    ->  Hash Right Join  (cost=2546.18..10748.06 rows=6110 width=664)
                          Hash Cond: (person_profile.entity_id = b.id)
                          Filter: (EXISTS(SubPlan 1) OR EXISTS(SubPlan 2) OR EXISTS(SubPlan 3) OR EXISTS(SubPlan 4) OR EXISTS(SubPlan 5) OR EXISTS(SubPlan 6) OR EXISTS(SubPlan 7) OR EXISTS(SubPlan 8) OR EXISTS(SubPlan 9) OR EXISTS(SubPlan 10))
                          ->  Seq Scan on customer_people person_profile  (cost=0.00..7702.24 rows=82524 width=32)
                          ->  Hash  (cost=2469.73..2469.73 rows=6116 width=648)
                                ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..2469.73 rows=6116 width=648)
                                      Index Cond: ((organization_id = $15) AND (tenant_id = $16) AND (kind = $17))
                                      Filter: (deleted_at IS NULL)
                          SubPlan 1
                            ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                  Filter: (count(DISTINCT st_10.token_hash) >= $28)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_10  (cost=0.56..28.29 rows=1 width=113)
                                        Index Cond: ((entity_type = $18) AND (field = $19) AND (token_hash = ANY (ARRAY[$20, $21, $22, $23, $24, $25])) AND (organization_id = $27))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $26)) AND (entity_id = (b.id)::text))
                          SubPlan 2
                            ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                  Filter: (count(DISTINCT st_11.token_hash) >= $39)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_11  (cost=0.56..28.29 rows=1 width=113)
                                        Index Cond: ((entity_type = $29) AND (field = $30) AND (token_hash = ANY (ARRAY[$31, $32, $33, $34, $35, $36])) AND (organization_id = $38))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $37)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 3
                            ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                  Filter: (count(DISTINCT st_12.token_hash) >= $50)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_12  (cost=0.56..28.29 rows=1 width=113)
                                        Index Cond: ((entity_type = $40) AND (field = $41) AND (token_hash = ANY (ARRAY[$42, $43, $44, $45, $46, $47])) AND (organization_id = $49))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $48)) AND (entity_id = (b.id)::text))
                          SubPlan 4
                            ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                  Filter: (count(DISTINCT st_13.token_hash) >= $61)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_13  (cost=0.56..28.29 rows=1 width=113)
                                        Index Cond: ((entity_type = $51) AND (field = $52) AND (token_hash = ANY (ARRAY[$53, $54, $55, $56, $57, $58])) AND (organization_id = $60))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $59)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 5
                            ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                  Filter: (count(DISTINCT st_14.token_hash) >= $72)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_14  (cost=0.56..28.29 rows=1 width=113)
                                        Index Cond: ((entity_type = $62) AND (field = $63) AND (token_hash = ANY (ARRAY[$64, $65, $66, $67, $68, $69])) AND (organization_id = $71))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $70)) AND (entity_id = (b.id)::text))
                          SubPlan 6
                            ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                  Filter: (count(DISTINCT st_15.token_hash) >= $83)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_15  (cost=0.56..28.29 rows=1 width=113)
                                        Index Cond: ((entity_type = $73) AND (field = $74) AND (token_hash = ANY (ARRAY[$75, $76, $77, $78, $79, $80])) AND (organization_id = $82))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $81)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 7
                            ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                  Filter: (count(DISTINCT st_16.token_hash) >= $94)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_16  (cost=0.56..28.29 rows=1 width=113)
                                        Index Cond: ((entity_type = $84) AND (field = $85) AND (token_hash = ANY (ARRAY[$86, $87, $88, $89, $90, $91])) AND (organization_id = $93))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $92)) AND (entity_id = (b.id)::text))
                          SubPlan 8
                            ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                  Filter: (count(DISTINCT st_17.token_hash) >= $105)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_17  (cost=0.56..28.29 rows=1 width=113)
                                        Index Cond: ((entity_type = $95) AND (field = $96) AND (token_hash = ANY (ARRAY[$97, $98, $99, $100, $101, $102])) AND (organization_id = $104))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $103)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 9
                            ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                  Filter: (count(DISTINCT st_18.token_hash) >= $116)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_18  (cost=0.56..28.29 rows=1 width=113)
                                        Index Cond: ((entity_type = $106) AND (field = $107) AND (token_hash = ANY (ARRAY[$108, $109, $110, $111, $112, $113])) AND (organization_id = $115))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $114)) AND (entity_id = (b.id)::text))
                          SubPlan 10
                            ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                  Filter: (count(DISTINCT st_19.token_hash) >= $127)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_19  (cost=0.56..28.29 rows=1 width=113)
                                        Index Cond: ((entity_type = $117) AND (field = $118) AND (token_hash = ANY (ARRAY[$119, $120, $121, $122, $123, $124])) AND (organization_id = $126))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $125)) AND (entity_id = (person_profile.id)::text))
                    ->  Hash  (cost=1550.38..1550.38 rows=653 width=942)
                          ->  Bitmap Heap Scan on entity_indexes ei  (cost=834.45..1550.38 rows=653 width=942)
                                Recheck Cond: ((entity_type = $13) AND (tenant_id IS NOT NULL) AND (tenant_id = $16) AND (organization_id IS NOT NULL) AND (organization_id = $15))
                                Filter: (deleted_at IS NULL)
                                ->  BitmapAnd  (cost=834.45..834.45 rows=653 width=0)
                                      ->  Bitmap Index Scan on entity_indexes_type_tenant_idx  (cost=0.00..37.87 rows=2644 width=0)
                                            Index Cond: ((entity_type = $13) AND (tenant_id IS NOT NULL) AND (tenant_id = $16))
                                      ->  Bitmap Index Scan on entity_indexes_org_idx  (cost=0.00..796.00 rows=70538 width=0)
                                            Index Cond: ((organization_id IS NOT NULL) AND (organization_id = $15))
              ->  Hash  (cost=1550.38..1550.38 rows=653 width=942)
                    ->  Bitmap Heap Scan on entity_indexes ei_person_profile  (cost=834.45..1550.38 rows=653 width=942)
                          Recheck Cond: ((entity_type = $14) AND (tenant_id IS NOT NULL) AND (tenant_id = $16) AND (organization_id IS NOT NULL) AND (organization_id = $15))
                          Filter: (deleted_at IS NULL)
                          ->  BitmapAnd  (cost=834.45..834.45 rows=653 width=0)
                                ->  Bitmap Index Scan on entity_indexes_type_tenant_idx  (cost=0.00..37.87 rows=2644 width=0)
                                      Index Cond: ((entity_type = $14) AND (tenant_id IS NOT NULL) AND (tenant_id = $16))
                                ->  Bitmap Index Scan on entity_indexes_org_idx  (cost=0.00..796.00 rows=70538 width=0)
                                      Index Cond: ((organization_id IS NOT NULL) AND (organization_id = $15))
```
</details>

<details><summary>generic plan for queryid 1782381430238645309</summary>

```
Aggregate  (cost=178335.36..178335.37 rows=1 width=8)
  ->  Limit  (cost=0.29..178331.53 rows=306 width=32)
        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..1782147.11 rows=3058 width=32)
              Index Cond: ((organization_id = $1) AND (tenant_id = $2) AND (kind = $3))
              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
              SubPlan 11
                ->  Nested Loop Left Join  (cost=142.78..290.99 rows=1 width=0)
                      InitPlan 1
                        ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                              Filter: (count(DISTINCT st_0.token_hash) >= $16)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_0  (cost=0.56..28.29 rows=1 width=113)
                                    Index Cond: ((entity_type = $6) AND (field = $7) AND (token_hash = ANY (ARRAY[$8, $9, $10, $11, $12, $13])) AND (organization_id = $15))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $14)) AND (entity_id = (b.id)::text))
                      InitPlan 3
                        ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                              Filter: (count(DISTINCT st_2.token_hash) >= $38)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_2  (cost=0.56..28.29 rows=1 width=113)
                                    Index Cond: ((entity_type = $28) AND (field = $29) AND (token_hash = ANY (ARRAY[$30, $31, $32, $33, $34, $35])) AND (organization_id = $37))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $36)) AND (entity_id = (b.id)::text))
                      InitPlan 5
                        ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                              Filter: (count(DISTINCT st_4.token_hash) >= $60)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_4  (cost=0.56..28.29 rows=1 width=113)
                                    Index Cond: ((entity_type = $50) AND (field = $51) AND (token_hash = ANY (ARRAY[$52, $53, $54, $55, $56, $57])) AND (organization_id = $59))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $58)) AND (entity_id = (b.id)::text))
                      InitPlan 7
                        ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                              Filter: (count(DISTINCT st_6.token_hash) >= $82)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_6  (cost=0.56..28.29 rows=1 width=113)
                                    Index Cond: ((entity_type = $72) AND (field = $73) AND (token_hash = ANY (ARRAY[$74, $75, $76, $77, $78, $79])) AND (organization_id = $81))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $80)) AND (entity_id = (b.id)::text))
                      InitPlan 9
                        ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                              Filter: (count(DISTINCT st_8.token_hash) >= $104)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_8  (cost=0.56..28.29 rows=1 width=113)
                                    Index Cond: ((entity_type = $94) AND (field = $95) AND (token_hash = ANY (ARRAY[$96, $97, $98, $99, $100, $101])) AND (organization_id = $103))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $102)) AND (entity_id = (b.id)::text))
                      ->  Nested Loop Left Join  (cost=0.84..146.82 rows=1 width=16)
                            Filter: ((InitPlan 1).col1 OR EXISTS(SubPlan 2) OR (InitPlan 3).col1 OR EXISTS(SubPlan 4) OR (InitPlan 5).col1 OR EXISTS(SubPlan 6) OR (InitPlan 7).col1 OR EXISTS(SubPlan 8) OR (InitPlan 9).col1 OR EXISTS(SubPlan 10))
                            ->  Nested Loop Left Join  (cost=0.43..2.67 rows=1 width=0)
                                  ->  Result  (cost=0.00..0.01 rows=1 width=0)
                                  ->  Index Scan using entity_indexes_type_entity_org_coalesced_unique on entity_indexes ei  (cost=0.43..2.65 rows=1 width=0)
                                        Index Cond: ((entity_type = $4) AND (entity_id = (b.id)::text))
                                        Filter: ((organization_id IS NOT NULL) AND (tenant_id IS NOT NULL) AND (deleted_at IS NULL) AND (organization_id = b.organization_id) AND (tenant_id = b.tenant_id))
                            ->  Index Scan using idx_customer_people_entity_id on customer_people person_profile  (cost=0.42..2.64 rows=1 width=16)
                                  Index Cond: (entity_id = b.id)
                            SubPlan 2
                              ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                    Filter: (count(DISTINCT st_1.token_hash) >= $27)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_1  (cost=0.56..28.29 rows=1 width=113)
                                          Index Cond: ((entity_type = $17) AND (field = $18) AND (token_hash = ANY (ARRAY[$19, $20, $21, $22, $23, $24])) AND (organization_id = $26))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $25)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 4
                              ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                    Filter: (count(DISTINCT st_3.token_hash) >= $49)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_3  (cost=0.56..28.29 rows=1 width=113)
                                          Index Cond: ((entity_type = $39) AND (field = $40) AND (token_hash = ANY (ARRAY[$41, $42, $43, $44, $45, $46])) AND (organization_id = $48))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $47)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 6
                              ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                    Filter: (count(DISTINCT st_5.token_hash) >= $71)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_5  (cost=0.56..28.29 rows=1 width=113)
                                          Index Cond: ((entity_type = $61) AND (field = $62) AND (token_hash = ANY (ARRAY[$63, $64, $65, $66, $67, $68])) AND (organization_id = $70))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $69)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 8
                              ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                    Filter: (count(DISTINCT st_7.token_hash) >= $93)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_7  (cost=0.56..28.29 rows=1 width=113)
                                          Index Cond: ((entity_type = $83) AND (field = $84) AND (token_hash = ANY (ARRAY[$85, $86, $87, $88, $89, $90])) AND (organization_id = $92))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $91)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 10
                              ->  GroupAggregate  (cost=0.56..28.30 rows=1 width=80)
                                    Filter: (count(DISTINCT st_9.token_hash) >= $115)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_9  (cost=0.56..28.29 rows=1 width=113)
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

### Lock waits

_No data._

## 7. Findings

Draft from `r1` and `r2` (tier M, 1 VU, same snapshot). Values are `r1` / `r2`. "Mechanism" marked *inferred* is not proven by a profile or an experiment.

Preview build `dd4ef26bde`: `c6b7e7f81c` plus the non-merge commits of [#11439](https://github.com/open-mercato/open-mercato/pull/11439) at `6c9ace73b3` (deals map, includes the #10584 commits) and [#11434](https://github.com/open-mercato/open-mercato/pull/11434) at `c20850234f` (no-match list search), cherry-picked. Neither PR was merged when the runs were made. The commit `dd4ef26bde` exists only on the tester's laptop and the SUT.

**This is a preview, not a before-and-after comparison.** No tier M baseline without the fixes exists. The tier S values below come from `c6b7e7f81c`, so a difference between S and M mixes dataset size and the two fixes. No issues were filed from these runs.

### Effect of the two fixes

| p50 | S baseline, no fixes | M smoke, no fixes | M baseline, with fixes |
|---|---|---|---|
| `heavy.deals.map:page` | 13.2 s / 12.9 s | 24.5 s (4 of 10 failed) | 853 ms / 805 ms |
| `search.list:noHit` | 16.0 s / 16.7 s | no response in 60 s (3 of 3) | 108 ms / 104 ms |

- The no-match rows above describe the state after the first write of the run; before it, a no-match search still took the slow path (finding 1).
- 0 errors in 8,800 measured requests in each run. The 250 measured map page requests per run all succeeded (p95 1.18 s / 999 ms).
- `search.list:noHit` p95 197 ms / 121 ms over 50 samples.
- The preview smoke run (`../2026-12-01-M-smoke-fixes`) had 0 errors in 791 requests.

### 1. P2: the no-match fix only works after the first write; before it, a no-match search takes 88-143 s

- **Evidence:** in both runs the first no-match search, during warmup about 20 s after the run started, got no response within 60 s. On the server its People count took 88.1 s / 87.8 s and its list query 99.6 s / 95.0 s, with correlated `search_tokens` subqueries in the plan. Every later no-match search was fast. The same occurred in all 4 baseline runs of the two tier M builds (this build and the later `main` + #11434 build); the smoke runs had none.
- **Cause (established later by a separate experiment on the next build, `../2026-12-02-M-no-match-token-probe.md`):** #11434 skips the text filter only when `search_tokens` has rows of the entity type `customers:customer_entity` in the user's organizations (`hasSearchTokensInListScope`, `packages/core/src/modules/customers/api/utils.ts`). The seeded tier M data has none. After one person is created the rows exist and new no-match terms take about 120 ms; before it each new term took 130-143 s on a fresh app. The warmup search runs before the first write journey, the measured ones after it.
- **Consequence for these numbers:** the no-match p50 above describes the state after the first write.

### 2. P2: some common-term searches take 16-21 s

- **Evidence:**
  - `search.list:common`: p50 1.38 s / 1.62 s, p95 17.8 s / 17.0 s; 5 of 50 samples above 16 s in each run. Tier S p95 was 859 ms / 632 ms.
  - `search.global:query`: p50 1.26 s / 1.27 s, p95 5.8 s / 5.5 s, maximum 20.1 s / 21.0 s. Tier S p95 was 1.93 s / 1.84 s.
  - The token lookup on `search_tokens` (`select entity_id ... group by entity_id having count(distinct token_hash) >= n`) ran up to 19.4 s / 20.1 s, mean 2.3 s / 2.4 s over 62 calls. The global search lookup (`select entity_type, entity_id, ... count(*) as match_count`) averaged 2.8 s in both runs over 30 calls.
- **Mechanism (inferred):** `search_tokens` (17 GB with indexes) no longer fits in memory on this 16 GB host, so some terms read from disk. Global search is not changed by either PR, which argues against the fixes as the cause; no tier M baseline without them exists to confirm it.

### 3. P2: sorting by an encrypted column takes about twice as long as on tier S

| Sort (p50) | S `r1` / `r2` | M `r1` / `r2` |
|---|---|---|
| `people.name` | 5.1 s / 4.9 s | 10.6 s / 10.3 s |
| `people.primaryEmail` | 4.8 s / 4.8 s | 10.1 s / 10.0 s |
| `deals.title` | 3.0 s / 3.2 s | 6.2 s / 6.0 s |
| `companies.name` | 121 ms / 116 ms | 123 ms / 115 ms |

Neither PR addresses this. It is finding 3 of the tier S baselines.

### Other observations

- Read p95 over the step: 466 ms / 414 ms (tier S: 323 ms / 340 ms).
- `heavy.calendar.month:page`: p50 500 ms / 426 ms, p95 779 ms / 567 ms. The 6 s p50 of the 2-3 VU preview smoke run did not occur at 1 VU.
- Deal summary, stuck and needs-attention: p50 0.8-0.9 s, p95 0.9-1.2 s.
- Postgres: 0 deadlocks, 0 lock waits logged, 2 temp files (69 MiB). CPU steal 0%.
- Resource peaks in section 5 include warmup, and so the slow fallback of finding 1. They were not analyzed.

### Run validity

- `r1` against `r2`: 106 of 111 tags are within 10% at p50. Outside: `deals.pipeline:companies` 278 to 236 ms, `heavy.calendar.month:page` 500 to 426 ms, `person.360:timeline.page` 235 to 108 ms (2 samples), `search.list:common` 1.38 to 1.62 s, `search.list:prefix` 1.43 to 1.63 s. The Phase 5 criterion is therefore not strictly met. See `../2026-12-01-M-baseline-fixes-r1-vs-r2.md`.
- "Network was noisy": RTT p95 before / after was 118 / 80 ms (`r1`) and 84 / 78 ms (`r2`). `perf/scripts/report.mjs` flags any p95 above 50 ms, which this path always exceeds.
- Generator: laptop on Wi-Fi through a VPN exit node, a deviation from the README. Laptop load was not monitored during the baselines.
- Seeding: the full-text reindex request outlived the harness HTTP client (5 minute header timeout). The harness was fixed and the full-text index was rebuilt a second time before the snapshot.

## 8. Limitations of this run

- Protocol VUs do not hold SSE connections (core k6 has no EventSource); only browser VUs do, so SSE fan-out is under-represented.
- App runtime metrics (pool, event loop, heap) are exported by the OTLP metric reader every 60 s (the telemetry package builds the reader without an interval), so short spikes are averaged. The pool gauges are point samples at export time and can read 0 while the pool is saturated in between; use `DB pool wait p95`, `Postgres backends` and app `timeout exceeded when trying to connect` errors for pool saturation.
- Seeded records have no action_logs history; the changelog tab is sparse for them.
- The generator reaches the SUT over the internet (RTT p50 76.49 ms before the run): every k6 sample includes that path and its jitter. Runs are comparable only from the same generator location and connection.
