# Perf report: 2026-12-02-M-baseline-probefix-r1

## 1. Environment

| Item | Value |
|---|---|
| Run | 2026-12-02-M-baseline-probefix-r1 |
| Scenario / profile | baseline / baseline |
| Tier / dataset | M (anchor 2026-12-01, age 1 d, snapshot M-47fc68d2-202612011313) |
| Git SHA | f4c614f6770b1109e288a6d3b973195705a653fb |
| Image | sha256:72b843d7ebd4aaff881aef4a8d3137ee7e078ce7e42705cbb56825ec470a9188 |
| Migration head | 37868d0c05f7dd75 (latest Migration20261127212933_customers) |
| Env hash | 11266ab24421085f218aa3c8be05c237821987e0c195a38460881ca1735641a2 |
| Notable overrides | OM_INIT_SUPERADMIN_EMAIL=superadmin@perf.local, TENANT_DATA_ENCRYPTION=true, ENABLE_CRUD_API_CACHE=true, NODE_ENV=production, RATE_LIMIT_LOGIN_IP_POINTS=10000, TELEMETRY_SAMPLING_RATIO=0.01, DB_POOL_MAX=20, DB_POOL_MIN=2, NODE_OPTIONS=--max-old-space-size=4096, WORKER_DB_POOL_MAX=8, WORKER_NODE_OPTIONS=--max-old-space-size=2048, REDIS_MAXMEMORY=1gb, PG_MAX_CONNECTIONS=100, PG_SHARED_BUFFERS=2GB, PG_EFFECTIVE_CACHE_SIZE=6GB, PG_WORK_MEM=32MB, PG_MAINTENANCE_WORK_MEM=512MB |
| Hardware | vps-8c16g nproc=8 memBytes=16361058304 disk_sda=ssd kernel=Linux 7.0.0-44-generic dockerCpus=8 dockerMemBytes=16361058304 |
| Generator | laptop-kris-home-wifi-tsexit, RTT p50 74.89 ms / p95 82.07 ms before the run, p50 72.85 ms / p95 170.53 ms after |
| k6 | k6 v1.8.2 (commit/682f083071, go1.26.4, linux/arm64) |
| Window | 2026-12-02T06:01:33.344Z → 2026-12-02T06:42:41.305Z |
| Modules | 77 static (10 env-gated not counted) |

## 2. Summary

- Saturation point: not reached in this run
- Worst endpoints by p95: `search.list:common` 21.7 s, `heavy.encrypted.sort:people.name` 10.5 s, `heavy.encrypted.sort:people.primaryEmail` 10.3 s
- Error budget: 8800 requests, 0.00% errors, 0.00% optimistic-lock conflicts
- Server-side p95 at the proxy (Caddy, excludes the generator network): run 1094 ms avg / 10.0 s ms peak; step baseline 1097 ms avg / 10.0 s ms peak
- Generator is remote (RTT p50 74.89 ms): k6 latencies include the network path; compare rounds on the server-side p95 above.
- **Network was noisy:** RTT p95 82.07 ms before the run; RTT p95 170.53 ms after the run; RTT p95 doubled during the run (82.07 → 170.53 ms). Treat k6 latencies of this run as unreliable; re-run if the server-side p95 does not explain the result.
- Previous comparable run: `2026-12-01-M-baseline-main-r2`; 4 tags regressed by more than 10% at p95 (see `perf/bin/perf compare`)

## 3. Latency per tag

Reference lines (non-failing): read p95 < 500 ms, errors < 1.00%. Warmup excluded. Source: k6 CSV output.

### Load steps

| Step | VUs | Requests | Req/s | Read p95 ms | Errors | Started |
|---|---|---|---|---|---|---|
| baseline | 1 | 8800 | 3.7 | 403 | 0.00% | 2026-12-02T06:03:18.000Z |

### All measured steps

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | read | all | 50 | 132 | 175 | 188 | 189 | 0.00% | 0.00% | – |
| companies.list:definitions | read | all | 50 | 158 | 193 | 244 | 264 | 0.00% | 0.00% | – |
| companies.list:dictionary.lifecycle-stages | read | all | 50 | 155 | 190 | 237 | 245 | 0.00% | 0.00% | – |
| companies.list:dictionary.sources | read | all | 50 | 160 | 190 | 240 | 250 | 0.00% | 0.00% | – |
| companies.list:dictionary.statuses | read | all | 50 | 160 | 199 | 244 | 252 | 0.00% | 0.00% | – |
| companies.list:list | read | all | 100 | 163 | 205 | 275 | 331 | 0.00% | 0.00% | – |
| companies.list:perspectives | read | all | 50 | 116 | 138 | 160 | 177 | 0.00% | 0.00% | – |
| company.360:counts | read | all | 50 | 125 | 152 | 343 | 524 | 0.00% | 0.00% | – |
| company.360:detail | read | all | 50 | 280 | 343 | 536 | 709 | 0.00% | 0.00% | – |
| company.360:dictionary.lifecycle-stages | read | all | 50 | 149 | 178 | 198 | 210 | 0.00% | 0.00% | – |
| company.360:dictionary.sources | read | all | 50 | 152 | 186 | 239 | 250 | 0.00% | 0.00% | – |
| company.360:dictionary.statuses | read | all | 50 | 154 | 184 | 200 | 214 | 0.00% | 0.00% | – |
| company.360:people | read | all | 50 | 204 | 252 | 305 | 324 | 0.00% | 0.00% | – |
| company.360:planned | read | all | 50 | 141 | 186 | 662 | 1117 | 0.00% | 0.00% | – |
| company.360:roles | read | all | 50 | 136 | 184 | 366 | 524 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | all | 50 | 168 | 207 | 348 | 447 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | all | 50 | 157 | 190 | 339 | 447 | 0.00% | 0.00% | – |
| company.360:tab.customer_accounts | read | all | 50 | 113 | 133 | 336 | 527 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | all | 50 | 170 | 218 | 343 | 446 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | all | 50 | 315 | 382 | 466 | 479 | 0.00% | 0.00% | – |
| company.360:tab.eudr | read | all | 50 | 111 | 135 | 337 | 527 | 0.00% | 0.00% | – |
| company.360:tab.files | read | all | 50 | 156 | 190 | 334 | 445 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | all | 50 | 159 | 214 | 351 | 451 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | all | 50 | 125 | 147 | 345 | 528 | 0.00% | 0.00% | – |
| company.360:timeline | read | all | 50 | 143 | 188 | 397 | 594 | 0.00% | 0.00% | – |
| company.360:timeline.page | read | all | 1 | 520 | 520 | 520 | 520 | 0.00% | 0.00% | over ref |
| dashboard:layout | read | all | 50 | 168 | 200 | 367 | 522 | 0.00% | 0.00% | – |
| dashboard:widget.customer-todos | read | all | 50 | 272 | 304 | 411 | 503 | 0.00% | 0.00% | – |
| dashboard:widget.new-customers | read | all | 50 | 218 | 238 | 381 | 508 | 0.00% | 0.00% | – |
| dashboard:widget.new-deals | read | all | 50 | 187 | 230 | 372 | 508 | 0.00% | 0.00% | – |
| dashboard:widget.next-interactions | read | all | 50 | 210 | 233 | 349 | 456 | 0.00% | 0.00% | – |
| deal.detail:comments | read | all | 50 | 225 | 302 | 310 | 313 | 0.00% | 0.00% | – |
| deal.detail:companies | read | all | 50 | 155 | 190 | 247 | 253 | 0.00% | 0.00% | – |
| deal.detail:detail | read | all | 50 | 356 | 387 | 394 | 396 | 0.00% | 0.00% | – |
| deal.detail:interactions | read | all | 50 | 92.4 | 97.7 | 102 | 103 | 0.00% | 0.00% | – |
| deal.detail:people | read | all | 50 | 160 | 186 | 247 | 253 | 0.00% | 0.00% | – |
| deal.detail:planned | read | all | 50 | 314 | 344 | 357 | 362 | 0.00% | 0.00% | – |
| deals.list:definitions | read | all | 50 | 144 | 178 | 192 | 204 | 0.00% | 0.00% | – |
| deals.list:list | read | all | 100 | 346 | 471 | 481 | 594 | 0.00% | 0.00% | – |
| deals.list:perspectives | read | all | 50 | 147 | 178 | 200 | 201 | 0.00% | 0.00% | – |
| deals.list:pipelines | read | all | 50 | 144 | 179 | 202 | 206 | 0.00% | 0.00% | – |
| deals.list:summary | read | all | 50 | 772 | 861 | 873 | 873 | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | all | 50 | 118 | 134 | 136 | 136 | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | all | 50 | 265 | 349 | 1443 | 1967 | 0.00% | 0.00% | – |
| deals.pipeline:dictionary.currency | read | all | 50 | 182 | 246 | 389 | 525 | 0.00% | 0.00% | – |
| deals.pipeline:lane | read | all | 400 | 188 | 238 | 403 | 527 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | all | 50 | 127 | 189 | 303 | 378 | 0.00% | 0.00% | – |
| deals.pipeline:stages | read | all | 50 | 102 | 117 | 122 | 124 | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.100 | heavy | all | 50 | 100 | 111 | 113 | 113 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | all | 250 | 452 | 629 | 1023 | 1476 | 0.00% | 0.00% | – |
| heavy.deals.map:page | heavy | all | 250 | 795 | 1020 | 1092 | 1445 | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | all | 50 | 820 | 930 | 1021 | 1031 | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | all | 50 | 820 | 964 | 1024 | 1042 | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | all | 50 | 884 | 966 | 1027 | 1042 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | all | 50 | 115 | 139 | 223 | 224 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | all | 50 | 5822 | 6108 | 6250 | 6303 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | all | 50 | 10.1 s | 10.5 s | 10.8 s | 10.9 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | all | 50 | 9869 | 10.3 s | 10.4 s | 10.4 s | 0.00% | 0.00% | – |
| login:login | auth | all | 50 | 156 | 184 | 224 | 256 | 0.00% | 0.00% | – |
| people.list:assignable.staff | read | all | 50 | 156 | 205 | 283 | 314 | 0.00% | 0.00% | – |
| people.list:definitions | read | all | 50 | 149 | 194 | 230 | 258 | 0.00% | 0.00% | – |
| people.list:dictionary.lifecycle-stages | read | all | 50 | 154 | 205 | 244 | 248 | 0.00% | 0.00% | – |
| people.list:dictionary.sources | read | all | 50 | 156 | 214 | 247 | 257 | 0.00% | 0.00% | – |
| people.list:dictionary.statuses | read | all | 50 | 161 | 212 | 243 | 259 | 0.00% | 0.00% | – |
| people.list:list | read | all | 100 | 214 | 287 | 314 | 378 | 0.00% | 0.00% | – |
| people.list:perspectives | read | all | 50 | 125 | 261 | 403 | 501 | 0.00% | 0.00% | – |
| person.360:counts | read | all | 50 | 109 | 132 | 161 | 172 | 0.00% | 0.00% | – |
| person.360:detail | read | all | 50 | 208 | 247 | 261 | 261 | 0.00% | 0.00% | – |
| person.360:dictionary.lifecycle-stages | read | all | 50 | 152 | 173 | 182 | 189 | 0.00% | 0.00% | – |
| person.360:dictionary.sources | read | all | 50 | 153 | 174 | 179 | 182 | 0.00% | 0.00% | – |
| person.360:dictionary.statuses | read | all | 50 | 156 | 180 | 186 | 190 | 0.00% | 0.00% | – |
| person.360:planned | read | all | 50 | 124 | 173 | 179 | 183 | 0.00% | 0.00% | – |
| person.360:roles | read | all | 50 | 148 | 171 | 185 | 192 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | all | 50 | 179 | 206 | 225 | 230 | 0.00% | 0.00% | – |
| person.360:tab.changelog | read | all | 50 | 158 | 193 | 212 | 221 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | all | 50 | 181 | 202 | 212 | 221 | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | all | 50 | 107 | 125 | 128 | 130 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | all | 50 | 124 | 145 | 151 | 153 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | all | 50 | 190 | 345 | 348 | 348 | 0.00% | 0.00% | – |
| person.360:tab.files | read | all | 50 | 158 | 194 | 216 | 220 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | all | 50 | 168 | 203 | 216 | 220 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | all | 50 | 122 | 137 | 143 | 145 | 0.00% | 0.00% | – |
| person.360:timeline | read | all | 50 | 123 | 171 | 191 | 203 | 0.00% | 0.00% | – |
| person.360:timeline.page | read | all | 2 | 119 | 124 | 124 | 124 | 0.00% | 0.00% | – |
| search.global:query | read | all | 50 | 1241 | 6285 | 10.1 s | 11.4 s | 0.00% | 0.00% | over ref |
| search.list:common | read | all | 50 | 2018 | 21.7 s | 22.2 s | 22.5 s | 0.00% | 0.00% | over ref |
| search.list:noHit | read | all | 50 | 106 | 207 | 273 | 278 | 0.00% | 0.00% | – |
| search.list:prefix | read | all | 50 | 1825 | 2813 | 3763 | 3789 | 0.00% | 0.00% | over ref |
| search.list:unique | read | all | 50 | 163 | 272 | 771 | 870 | 0.00% | 0.00% | – |
| shell:ai.actions | shell | all | 400 | 144 | 179 | 257 | 384 | 0.00% | 0.00% | – |
| shell:feature.check | shell | all | 400 | 126 | 161 | 379 | 461 | 0.00% | 0.00% | – |
| shell:messages.unread | shell | all | 400 | 129 | 165 | 391 | 518 | 0.00% | 0.00% | – |
| shell:notifications | shell | all | 400 | 140 | 177 | 381 | 475 | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | all | 400 | 139 | 184 | 381 | 475 | 0.00% | 0.00% | – |
| shell:organization.switcher | shell | all | 400 | 130 | 166 | 391 | 518 | 0.00% | 0.00% | – |
| shell:progress.active | shell | all | 400 | 146 | 184 | 391 | 517 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | all | 50 | 129 | 157 | 217 | 250 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | all | 50 | 259 | 349 | 455 | 504 | 0.00% | 0.00% | – |
| write.deal.create:create | write | all | 50 | 148 | 170 | 175 | 178 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | all | 50 | 265 | 317 | 381 | 411 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | all | 50 | 206 | 231 | 271 | 300 | 0.00% | 0.00% | – |
| write.interaction:create | write | all | 50 | 171 | 258 | 314 | 351 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | all | 50 | 107 | 119 | 128 | 130 | 0.00% | 0.00% | – |
| write.person.create:address | write | all | 50 | 123 | 135 | 305 | 462 | 0.00% | 0.00% | – |
| write.person.create:create | write | all | 50 | 194 | 240 | 273 | 289 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | all | 50 | 130 | 153 | 168 | 171 | 0.00% | 0.00% | – |
| write.person.edit:update | write | all | 50 | 357 | 482 | 619 | 627 | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | all | 50 | 110 | 129 | 140 | 149 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | all | 50 | 168 | 221 | 234 | 237 | 0.00% | 0.00% | – |
| write.task.complete:create | write | all | 47 | 177 | 222 | 249 | 253 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | all | 50 | 95.5 | 107 | 112 | 113 | 0.00% | 0.00% | – |

## 4. Journeys and Web Vitals

| Journey | Count | p50 ms | p95 ms | Max ms |
|---|---|---|---|---|
| people.list | 50 | 636 | 919 | 1031 |
| person.360 | 50 | 716 | 881 | 930 |
| companies.list | 50 | 536 | 640 | 741 |
| company.360 | 50 | 756 | 864 | 3058 |
| deals.pipeline | 50 | 1434 | 1597 | 3335 |
| deals.list | 50 | 1243 | 1405 | 1420 |
| dashboard | 50 | 416 | 464 | 659 |
| search.list | 50 | 4112 | 23.8 s | 24.5 s |
| search.global | 50 | 1243 | 6287 | 11.4 s |
| write.interaction | 50 | 279 | 373 | 470 |
| write.person.edit | 50 | 493 | 622 | 773 |
| write.deal.stage | 50 | 471 | 551 | 638 |
| write.person.create | 50 | 322 | 382 | 671 |
| write.deal.create | 50 | 149 | 171 | 179 |
| write.task.complete | 50 | 436 | 536 | 587 |
| write.deal.comment | 50 | 387 | 524 | 636 |
| write.tag.assign | 50 | 111 | 130 | 151 |
| heavy.deals.summary | 50 | 888 | 994 | 1047 |
| heavy.encrypted.sort | 50 | 26.0 s | 26.6 s | 26.9 s |
| heavy.calendar.month | 50 | 2304 | 3099 | 3654 |
| heavy.deals.map | 50 | 1517 | 1821 | 2107 |
| heavy.bulk.owner | 50 | 104 | 114 | 119 |

Reference: LCP < 2500 ms, INP < 200 ms, CLS < 0.1.

_No data._

## 5. Resources by window

| Metric | Series | Window | Avg | Peak |
|---|---|---|---|---|
| CPU cores | app | run | 0.70 | 0.92 |
| CPU cores | meilisearch | run | 0.23 | 0.37 |
| CPU cores | monitoring (sum) | run | 0.09 | 0.19 |
| CPU cores | postgres | run | 0.37 | 0.51 |
| CPU cores | redis | run | 0.02 | 0.02 |
| CPU cores | tls | run | 0.00 | 0.01 |
| CPU cores | worker | run | 0.21 | 0.38 |
| Working set | app | run | 1.7 GiB | 4.0 GiB |
| Working set | meilisearch | run | 1.4 GiB | 1.5 GiB |
| Working set | monitoring (sum) | run | 1.2 GiB | 1.2 GiB |
| Working set | postgres | run | 2.4 GiB | 2.5 GiB |
| Working set | redis | run | 15.7 MiB | 18.0 MiB |
| Working set | scheduler | run | 4.2 MiB | 5.7 MiB |
| Working set | tls | run | 25.3 MiB | 28.0 MiB |
| Working set | worker | run | 535.9 MiB | 1.1 GiB |
| DB pool used | om-app | run | 0.1 | 2 |
| DB pool used | om-worker | run | 0.2 | 2 |
| DB pool pending | om-app | run | 0 | 0 |
| DB pool pending | om-worker | run | 0 | 0 |
| DB pool wait p95 | om-app | run | 46.2 ms | 145 ms |
| DB pool wait p95 | om-worker | run | 1.0 ms | 1.0 ms |
| Event loop utilization | om-app | run | 58.6% | 97.0% |
| Event loop utilization | om-worker | run | 14.9% | 64.6% |
| Event loop delay p99 | om-app | run | 2105 ms | 9504 ms |
| Event loop delay p99 | om-worker | run | 21.5 ms | 23.9 ms |
| V8 heap used | om-app | run | 1.1 GiB | 2.0 GiB |
| V8 heap used | om-worker | run | 332.0 MiB | 623.8 MiB |
| BullMQ active | total | run | 1.3 | 2 |
| Redis memory | total | run | 9.1 MiB | 11.5 MiB |
| Postgres backends | total | run | 11.0 | 27 |
| Postgres cache hit | total | run | 96.0% | 99.8% |
| Disk busy | total | run | 13.9% | 48.1% |
| CPU steal | total | run | 0.0% | 0.0% |
| Server-side p95 (Caddy) | total | run | 1094 ms | 10.0 s ms |

## 6. Database

- Cache hit ratio: 96.68%; temp files: 2 (69.4 MiB); deadlocks: 0; lock waits logged: 0; slow statements (> 500 ms) logged: 134
- Connections at capture: idle=3, active=1 (max_connections 100)

### Top statements by total time

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| 8176153706851281212 | 62 | 179.7 s | 2898 | 183371 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| -7965042535696492210 | 30 | 70.5 s | 2349 | 300 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| 7230366356365011178 | 22 | 39.2 s | 1782 | 25871 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| 7783702588199545481 | 260 | 38.1 s | 146 | 780 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -5380052300774415267 | 208 | 33.6 s | 161 | 21008 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -7650150044181167314 | 260 | 27.9 s | 107 | 8027255 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |
| -4256603657432147342 | 178 | 24.1 s | 136 | 37 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -6415956729649620497 | 2407 | 22.2 s | 9.2 | 2407 | – | `select count(*) as "count" from "entity_indexes" as "ei" where "ei"."entity_type" = $1 and "ei"."tenant_id" = $2 and "ei"."deleted_at" is null` |
| -6917138016680690405 | 52 | 19.0 s | 366 | 3901378 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| -7583346701877529958 | 52 | 18.4 s | 354 | 3901378 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."primary_email" as "primary_email" from "customer_entit` |

### Top statements by mean time (calls >= 5)

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| 8176153706851281212 | 62 | 179.7 s | 2898 | 183371 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| -7965042535696492210 | 30 | 70.5 s | 2349 | 300 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| 7230366356365011178 | 22 | 39.2 s | 1782 | 25871 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| 7490150353789644531 | 5 | 8695 | 1739 | 50 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2, $3) and ("search_tokens"."en` |
| 7523459720432802431 | 9 | 11.3 s | 1258 | 2563 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4, $5, $6, $7, $8) and "field" in ($9, $10, $11, $12, $13, $14, $` |
| -6917138016680690405 | 52 | 19.0 s | 366 | 3901378 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| -7583346701877529958 | 52 | 18.4 s | 354 | 3901378 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."primary_email" as "primary_email" from "customer_entit` |
| 4580799614292967401 | 36 | 11.3 s | 314 | 2323 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4, $5, $6) and "field" in ($7, $8, $9, $10, $11, $12, $13, $14, $` |
| -7970376996663189024 | 13 | 2419 | 186 | 13 | – | `select count(*) as "count" from "customer_interactions" as "b" where "b"."tenant_id" = $1 and "b"."deleted_at" is null` |
| -8872604358792476864 | 52 | 8485 | 163 | 5252 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |

### Plans

<details><summary>auto_explain 22.1 s ms at 2026-12-02 06:35:58.085 UTC</summary>

```
	Query Text: select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22) and tenant_id is not distinct from $23 and "organization_id" in ($24) group by "entity_id" having count(distinct token_hash) >= $25
	GroupAggregate  (cost=76734.50..77568.37 rows=9212 width=37) (actual time=22068.229..22120.285 rows=791 loops=1)
	  Group Key: entity_id
	  Filter: (count(DISTINCT token_hash) >= '2'::bigint)
	  Rows Removed by Filter: 74213
	  Buffers: shared hit=11878 read=187582 dirtied=5 written=1685
	  I/O Timings: shared read=21419.071 write=15.392
	  ->  Sort  (cost=76734.50..76897.31 rows=65124 width=102) (actual time=22068.167..22086.174 rows=199571 loops=1)
	        Sort Key: entity_id, token_hash
	        Sort Method: quicksort  Memory: 28849kB
	        Buffers: shared hit=11878 read=187582 dirtied=5 written=1685
	        I/O Timings: shared read=21419.071 write=15.392
	        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..71527.54 rows=65124 width=102) (actual time=0.917..21822.256 rows=199571 loops=1)
	              Index Cond: ((entity_type = 'customers:customer_person_profile'::text) AND (field = ANY ('{search_text,display_name,primary_email,primary_phone,status,lifecycle_stage,source,first_name,last_name,preferred_name,job_title,department,seniority,timezone,linked_in_url,twitter_url,cf:buying_role,cf:preferred_pronouns,cf:newsletter_opt_in}'::text[])) AND (token_hash = ANY ('{2f48b881ea7073f1c6f083b296a360bd4c9cf51edaacba1cd9c34d8ae3d994ec,9d8d7dcb8f6d4d71ffc8277e4a8a4326c93da239cace375d47c4a35830b3e88b}'::text[])) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid))
	              Filter: (NOT (tenant_id IS DISTINCT FROM 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	              Buffers: shared hit=11878 read=187582 dirtied=5 written=1685
	              I/O Timings: shared read=21419.071 write=15.392
```
</details>

<details><summary>auto_explain 21.5 s ms at 2026-12-02 06:30:24.309 UTC</summary>

```
	Query Text: select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22) and tenant_id is not distinct from $23 and "organization_id" in ($24) group by "entity_id" having count(distinct token_hash) >= $25
	GroupAggregate  (cost=76721.47..77555.23 rows=9211 width=37) (actual time=21496.899..21545.988 rows=791 loops=1)
	  Group Key: entity_id
	  Filter: (count(DISTINCT token_hash) >= '2'::bigint)
	  Rows Removed by Filter: 74211
	  Buffers: shared hit=15332 read=184117 dirtied=4 written=1735
	  I/O Timings: shared read=20858.638 write=15.693
	  ->  Sort  (cost=76721.47..76884.25 rows=65112 width=102) (actual time=21496.843..21513.560 rows=199567 loops=1)
	        Sort Key: entity_id, token_hash
	        Sort Method: quicksort  Memory: 28849kB
	        Buffers: shared hit=15332 read=184117 dirtied=4 written=1735
	        I/O Timings: shared read=20858.638 write=15.693
	        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..71515.56 rows=65112 width=102) (actual time=0.824..21276.240 rows=199567 loops=1)
	              Index Cond: ((entity_type = 'customers:customer_person_profile'::text) AND (field = ANY ('{search_text,display_name,primary_email,primary_phone,status,lifecycle_stage,source,first_name,last_name,preferred_name,job_title,department,seniority,timezone,linked_in_url,twitter_url,cf:buying_role,cf:preferred_pronouns,cf:newsletter_opt_in}'::text[])) AND (token_hash = ANY ('{2f48b881ea7073f1c6f083b296a360bd4c9cf51edaacba1cd9c34d8ae3d994ec,9d8d7dcb8f6d4d71ffc8277e4a8a4326c93da239cace375d47c4a35830b3e88b}'::text[])) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid))
	              Filter: (NOT (tenant_id IS DISTINCT FROM 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	              Buffers: shared hit=15332 read=184117 dirtied=4 written=1735
	              I/O Timings: shared read=20858.638 write=15.693
```
</details>

<details><summary>auto_explain 21.3 s ms at 2026-12-02 06:19:05.404 UTC</summary>

```
	Query Text: select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22) and tenant_id is not distinct from $23 and "organization_id" in ($24) group by "entity_id" having count(distinct token_hash) >= $25
	GroupAggregate  (cost=76693.93..77527.49 rows=9210 width=37) (actual time=21245.421..21293.114 rows=791 loops=1)
	  Group Key: entity_id
	  Filter: (count(DISTINCT token_hash) >= '2'::bigint)
	  Rows Removed by Filter: 74211
	  Buffers: shared hit=13966 read=185454 dirtied=5 written=1208
	  I/O Timings: shared read=20634.946 write=8.931
	  ->  Sort  (cost=76693.93..76856.65 rows=65090 width=102) (actual time=21245.363..21261.754 rows=199567 loops=1)
	        Sort Key: entity_id, token_hash
	        Sort Method: quicksort  Memory: 28849kB
	        Buffers: shared hit=13966 read=185454 dirtied=5 written=1208
	        I/O Timings: shared read=20634.946 write=8.931
	        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..71489.93 rows=65090 width=102) (actual time=1.109..21022.975 rows=199567 loops=1)
	              Index Cond: ((entity_type = 'customers:customer_person_profile'::text) AND (field = ANY ('{search_text,display_name,primary_email,primary_phone,status,lifecycle_stage,source,first_name,last_name,preferred_name,job_title,department,seniority,timezone,linked_in_url,twitter_url,cf:buying_role,cf:preferred_pronouns,cf:newsletter_opt_in}'::text[])) AND (token_hash = ANY ('{2f48b881ea7073f1c6f083b296a360bd4c9cf51edaacba1cd9c34d8ae3d994ec,9d8d7dcb8f6d4d71ffc8277e4a8a4326c93da239cace375d47c4a35830b3e88b}'::text[])) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid))
	              Filter: (NOT (tenant_id IS DISTINCT FROM 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	              Buffers: shared hit=13966 read=185454 dirtied=5 written=1208
	              I/O Timings: shared read=20634.946 write=8.931
```
</details>

<details><summary>generic plan for queryid 8176153706851281212</summary>

```
GroupAggregate  (cost=199.64..200.28 rows=11 width=37)
  Group Key: entity_id
  Filter: (count(DISTINCT token_hash) >= $25)
  ->  Sort  (cost=199.64..199.72 rows=32 width=102)
        Sort Key: entity_id, token_hash
        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..198.84 rows=32 width=102)
              Index Cond: ((entity_type = $1) AND (field = ANY (ARRAY[$4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22])) AND (token_hash = ANY (ARRAY[$2, $3])) AND (organization_id = $24))
              Filter: (NOT (tenant_id IS DISTINCT FROM $23))
```
</details>

<details><summary>generic plan for queryid -7965042535696492210</summary>

```
Limit  (cost=14956.02..14956.04 rows=8 width=99)
  ->  Sort  (cost=14956.02..14956.21 rows=76 width=99)
        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
        ->  GroupAggregate  (cost=14947.94..14953.64 rows=76 width=99)
              Group Key: search_tokens.entity_type, search_tokens.entity_id
              Filter: (count(DISTINCT search_tokens.token_hash) >= $732)
              ->  Sort  (cost=14947.94..14948.51 rows=228 width=148)
                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=0.56..14939.02 rows=228 width=148)
                          Index Cond: ((tenant_id = $640) AND (token_hash = ANY (ARRAY[$1, $2])))
                          Filter: ((organization_id = $667) AND (entity_type <> ALL (ARRAY[$641, $642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654, $655, $656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666])) AND (entity_type = ANY (ARRAY[$668, $669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719, $720, $721, $722, $723, $724, $725, $726, $727, $728, $729, $730, $731])) AND ((entity_type = ANY (ARRAY[$3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307])) OR ((entity_type <> ALL (ARRAY[$308, $309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633, $634, $635, $636, $637, $638])) AND EXISTS(SubPlan 1))))
                          SubPlan 1
                            ->  Seq Scan on custom_entities_storage om_search_source  (cost=0.00..1.24 rows=1 width=0)
                                  Filter: ((NOT (organization_id IS DISTINCT FROM search_tokens.organization_id)) AND (entity_type = search_tokens.entity_type) AND (entity_id = search_tokens.entity_id) AND (tenant_id = $639))
```
</details>

<details><summary>generic plan for queryid 7230366356365011178</summary>

```
GroupAggregate  (cost=299.60..300.56 rows=16 width=37)
  Group Key: entity_id
  Filter: (count(DISTINCT token_hash) >= $26)
  ->  Sort  (cost=299.60..299.72 rows=48 width=102)
        Sort Key: entity_id, token_hash
        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..298.26 rows=48 width=102)
              Index Cond: ((entity_type = $1) AND (field = ANY (ARRAY[$5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23])) AND (token_hash = ANY (ARRAY[$2, $3, $4])) AND (organization_id = $25))
              Filter: (NOT (tenant_id IS DISTINCT FROM $24))
```
</details>

### Lock waits

_No data._

## 7. Findings

Experimental build `f4c614f677` (main + #11434 plus a two-line local change that probes the profile entity types, `customer_person_profile` and `customer_company_profile`, for search tokens instead of `customer_entity`). Not a proposed change; local branch `perf/m-main-probefix`, never pushed to GitHub. Compared with `2026-12-01-M-baseline-main-r1` and `-r2` (same data, same hardware, build `e485d91c7a`).

1. **The no-match fallback is gone from the first request.** Before this run, with a fresh restore and no write, I ran no-match searches by hand: People `Qxvorbit` 0.71 s (the same request took 130 s on the unpatched build), then 0.12–0.15 s; Companies `Qxzandor` 2.7 s, then 0.12 s. In this baseline `search.list:noHit` p50 106 ms, p95 207 ms, max 278 ms over 50 measured samples, 0 errors in 8,800 requests. The harness warmup is excluded from the table and the app log has no timing per request, so the warmup request itself was not measured in this run; the manual runs above cover the cold case. Cause confirmed: #11434 gates the shortcut on search tokens for `customers:customer_entity`, which seeded or reindexed data lacks until the first write (see `results/2026-12-02-M-no-match-token-probe.md`).
2. **Everything else matches the unpatched runs**, as expected: `search.list:common` p95 21.7 s (main r1/r2: 21.5/18.4 s), `search.global:query` p95 6.3 s, encrypted sorts `people.name` 10.5 s, `people.primaryEmail` 10.3 s, `deals.title` 6.1 s, `companies.name` 139 ms, deals map p50 795 ms, calendar month p50 452 ms. `search.list:unique` p95 272 ms. The generator RTT p95 doubled after the run (82 → 171 ms), so latencies carry that noise; the server-side p95 at Caddy averaged 1.1 s.
3. **Remaining P2 candidates unchanged:** common-term and global search (disk reads on `search_tokens`, inferred from the soak plans) and the encrypted sorts.

## 8. Limitations of this run

- Protocol VUs do not hold SSE connections (core k6 has no EventSource); only browser VUs do, so SSE fan-out is under-represented.
- App runtime metrics (pool, event loop, heap) are exported by the OTLP metric reader every 60 s (the telemetry package builds the reader without an interval), so short spikes are averaged. The pool gauges are point samples at export time and can read 0 while the pool is saturated in between; use `DB pool wait p95`, `Postgres backends` and app `timeout exceeded when trying to connect` errors for pool saturation.
- Seeded records have no action_logs history; the changelog tab is sparse for them.
- The generator reaches the SUT over the internet (RTT p50 74.89 ms before the run): every k6 sample includes that path and its jitter. Runs are comparable only from the same generator location and connection.
