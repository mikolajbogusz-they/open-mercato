# Perf report: 2026-12-01-M-baseline-main-r2

## 1. Environment

| Item | Value |
|---|---|
| Run | 2026-12-01-M-baseline-main-r2 |
| Scenario / profile | baseline / baseline |
| Tier / dataset | M (anchor 2026-12-01, age 0 d, snapshot M-47fc68d2-202612011313) |
| Git SHA | e485d91c7ae7e07c7c9b691e1c00d30acb790918 |
| Image | sha256:64cf172388b7df29745ff8013bbe6b88601b8744474c55d7d0ede324b131a208 |
| Migration head | 37868d0c05f7dd75 (latest Migration20261127212933_customers) |
| Env hash | 11266ab24421085f218aa3c8be05c237821987e0c195a38460881ca1735641a2 |
| Notable overrides | OM_INIT_SUPERADMIN_EMAIL=superadmin@perf.local, TENANT_DATA_ENCRYPTION=true, ENABLE_CRUD_API_CACHE=true, NODE_ENV=production, RATE_LIMIT_LOGIN_IP_POINTS=10000, TELEMETRY_SAMPLING_RATIO=0.01, DB_POOL_MAX=20, DB_POOL_MIN=2, NODE_OPTIONS=--max-old-space-size=4096, WORKER_DB_POOL_MAX=8, WORKER_NODE_OPTIONS=--max-old-space-size=2048, REDIS_MAXMEMORY=1gb, PG_MAX_CONNECTIONS=100, PG_SHARED_BUFFERS=2GB, PG_EFFECTIVE_CACHE_SIZE=6GB, PG_WORK_MEM=32MB, PG_MAINTENANCE_WORK_MEM=512MB |
| Hardware | vps-8c16g nproc=8 memBytes=16361058304 disk_sda=ssd kernel=Linux 7.0.0-44-generic dockerCpus=8 dockerMemBytes=16361058304 |
| Generator | laptop-kris-home-wifi-tsexit, RTT p50 76.38 ms / p95 80.97 ms before the run, p50 72.11 ms / p95 79.12 ms after |
| k6 | k6 v1.8.2 (commit/682f083071, go1.26.4, linux/arm64) |
| Window | 2026-12-01T22:35:17.240Z → 2026-12-01T23:18:46.911Z |
| Modules | 77 static (10 env-gated not counted) |

## 2. Summary

- Saturation point: not reached in this run
- Worst endpoints by p95: `search.list:common` 18.4 s, `heavy.encrypted.sort:people.name` 10.9 s, `heavy.encrypted.sort:people.primaryEmail` 10.8 s
- Error budget: 8800 requests, 0.00% errors, 0.00% optimistic-lock conflicts
- Server-side p95 at the proxy (Caddy, excludes the generator network): run 1377 ms avg / 10.0 s ms peak; step baseline 1250 ms avg / 10.0 s ms peak
- Generator is remote (RTT p50 76.38 ms): k6 latencies include the network path; compare rounds on the server-side p95 above.
- **Network was noisy:** RTT p95 80.97 ms before the run; RTT p95 79.12 ms after the run. Treat k6 latencies of this run as unreliable; re-run if the server-side p95 does not explain the result.
- Previous comparable run: `2026-12-01-M-baseline-main-r1`; 3 tags regressed by more than 10% at p95 (see `perf/bin/perf compare`)

## 3. Latency per tag

Reference lines (non-failing): read p95 < 500 ms, errors < 1.00%. Warmup excluded. Source: k6 CSV output.

### Load steps

| Step | VUs | Requests | Req/s | Read p95 ms | Errors | Started |
|---|---|---|---|---|---|---|
| baseline | 1 | 8800 | 3.6 | 436 | 0.00% | 2026-12-01T22:38:07.000Z |

### All measured steps

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | read | all | 50 | 135 | 180 | 194 | 203 | 0.00% | 0.00% | – |
| companies.list:definitions | read | all | 50 | 160 | 212 | 233 | 240 | 0.00% | 0.00% | – |
| companies.list:dictionary.lifecycle-stages | read | all | 50 | 159 | 191 | 201 | 202 | 0.00% | 0.00% | – |
| companies.list:dictionary.sources | read | all | 50 | 166 | 205 | 218 | 219 | 0.00% | 0.00% | – |
| companies.list:dictionary.statuses | read | all | 50 | 168 | 194 | 214 | 222 | 0.00% | 0.00% | – |
| companies.list:list | read | all | 100 | 165 | 223 | 231 | 234 | 0.00% | 0.00% | – |
| companies.list:perspectives | read | all | 50 | 118 | 150 | 171 | 172 | 0.00% | 0.00% | – |
| company.360:counts | read | all | 50 | 131 | 157 | 177 | 192 | 0.00% | 0.00% | – |
| company.360:detail | read | all | 50 | 318 | 355 | 385 | 401 | 0.00% | 0.00% | – |
| company.360:dictionary.lifecycle-stages | read | all | 50 | 163 | 194 | 197 | 197 | 0.00% | 0.00% | – |
| company.360:dictionary.sources | read | all | 50 | 165 | 190 | 199 | 199 | 0.00% | 0.00% | – |
| company.360:dictionary.statuses | read | all | 50 | 165 | 196 | 200 | 202 | 0.00% | 0.00% | – |
| company.360:people | read | all | 50 | 244 | 278 | 309 | 331 | 0.00% | 0.00% | – |
| company.360:planned | read | all | 50 | 151 | 178 | 267 | 338 | 0.00% | 0.00% | – |
| company.360:roles | read | all | 50 | 134 | 179 | 188 | 193 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | all | 50 | 177 | 204 | 216 | 218 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | all | 50 | 162 | 194 | 200 | 203 | 0.00% | 0.00% | – |
| company.360:tab.customer_accounts | read | all | 50 | 117 | 134 | 162 | 183 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | all | 50 | 181 | 211 | 230 | 237 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | all | 50 | 374 | 414 | 421 | 422 | 0.00% | 0.00% | – |
| company.360:tab.eudr | read | all | 50 | 116 | 136 | 159 | 179 | 0.00% | 0.00% | – |
| company.360:tab.files | read | all | 50 | 162 | 188 | 197 | 204 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | all | 50 | 172 | 211 | 217 | 218 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | all | 50 | 132 | 153 | 175 | 192 | 0.00% | 0.00% | – |
| company.360:timeline | read | all | 50 | 155 | 184 | 233 | 271 | 0.00% | 0.00% | – |
| company.360:timeline.page | read | all | 1 | 122 | 122 | 122 | 122 | 0.00% | 0.00% | – |
| dashboard:layout | read | all | 50 | 175 | 201 | 208 | 210 | 0.00% | 0.00% | – |
| dashboard:widget.customer-todos | read | all | 50 | 303 | 353 | 376 | 390 | 0.00% | 0.00% | – |
| dashboard:widget.new-customers | read | all | 50 | 235 | 281 | 301 | 317 | 0.00% | 0.00% | – |
| dashboard:widget.new-deals | read | all | 50 | 198 | 234 | 247 | 250 | 0.00% | 0.00% | – |
| dashboard:widget.next-interactions | read | all | 50 | 223 | 252 | 271 | 274 | 0.00% | 0.00% | – |
| deal.detail:comments | read | all | 50 | 248 | 317 | 334 | 336 | 0.00% | 0.00% | – |
| deal.detail:companies | read | all | 50 | 168 | 191 | 196 | 199 | 0.00% | 0.00% | – |
| deal.detail:detail | read | all | 50 | 417 | 466 | 514 | 544 | 0.00% | 0.00% | – |
| deal.detail:interactions | read | all | 50 | 90.2 | 103 | 273 | 430 | 0.00% | 0.00% | – |
| deal.detail:people | read | all | 50 | 170 | 197 | 202 | 205 | 0.00% | 0.00% | – |
| deal.detail:planned | read | all | 50 | 366 | 403 | 414 | 419 | 0.00% | 0.00% | – |
| deals.list:definitions | read | all | 50 | 146 | 174 | 202 | 220 | 0.00% | 0.00% | – |
| deals.list:list | read | all | 100 | 409 | 481 | 635 | 658 | 0.00% | 0.00% | – |
| deals.list:perspectives | read | all | 50 | 146 | 175 | 211 | 243 | 0.00% | 0.00% | – |
| deals.list:pipelines | read | all | 50 | 147 | 172 | 181 | 186 | 0.00% | 0.00% | – |
| deals.list:summary | read | all | 50 | 817 | 910 | 963 | 998 | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | all | 50 | 124 | 138 | 172 | 205 | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | all | 50 | 278 | 360 | 395 | 397 | 0.00% | 0.00% | – |
| deals.pipeline:dictionary.currency | read | all | 50 | 170 | 237 | 299 | 336 | 0.00% | 0.00% | – |
| deals.pipeline:lane | read | all | 400 | 205 | 242 | 254 | 264 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | all | 50 | 138 | 178 | 197 | 199 | 0.00% | 0.00% | – |
| deals.pipeline:stages | read | all | 50 | 103 | 118 | 122 | 124 | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.100 | heavy | all | 50 | 100 | 114 | 133 | 148 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | all | 250 | 495 | 637 | 765 | 1356 | 0.00% | 0.00% | – |
| heavy.deals.map:page | heavy | all | 250 | 885 | 1124 | 1186 | 1312 | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | all | 50 | 850 | 1034 | 1180 | 1297 | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | all | 50 | 852 | 1033 | 1054 | 1058 | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | all | 50 | 908 | 1095 | 1213 | 1297 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | all | 50 | 117 | 141 | 177 | 189 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | all | 50 | 6104 | 6418 | 6548 | 6563 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | all | 50 | 10.5 s | 10.9 s | 11.0 s | 11.0 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | all | 50 | 10.2 s | 10.8 s | 11.0 s | 11.1 s | 0.00% | 0.00% | – |
| login:login | auth | all | 50 | 159 | 180 | 189 | 194 | 0.00% | 0.00% | – |
| people.list:assignable.staff | read | all | 50 | 172 | 215 | 267 | 279 | 0.00% | 0.00% | – |
| people.list:definitions | read | all | 50 | 161 | 205 | 217 | 219 | 0.00% | 0.00% | – |
| people.list:dictionary.lifecycle-stages | read | all | 50 | 161 | 227 | 293 | 345 | 0.00% | 0.00% | – |
| people.list:dictionary.sources | read | all | 50 | 168 | 223 | 311 | 338 | 0.00% | 0.00% | – |
| people.list:dictionary.statuses | read | all | 50 | 169 | 218 | 232 | 240 | 0.00% | 0.00% | – |
| people.list:list | read | all | 100 | 233 | 316 | 365 | 443 | 0.00% | 0.00% | – |
| people.list:perspectives | read | all | 50 | 142 | 176 | 223 | 248 | 0.00% | 0.00% | – |
| person.360:counts | read | all | 50 | 109 | 138 | 210 | 267 | 0.00% | 0.00% | – |
| person.360:detail | read | all | 50 | 224 | 299 | 382 | 429 | 0.00% | 0.00% | – |
| person.360:dictionary.lifecycle-stages | read | all | 50 | 158 | 180 | 185 | 186 | 0.00% | 0.00% | – |
| person.360:dictionary.sources | read | all | 50 | 160 | 185 | 188 | 189 | 0.00% | 0.00% | – |
| person.360:dictionary.statuses | read | all | 50 | 163 | 191 | 197 | 200 | 0.00% | 0.00% | – |
| person.360:planned | read | all | 50 | 126 | 171 | 236 | 292 | 0.00% | 0.00% | – |
| person.360:roles | read | all | 50 | 154 | 176 | 182 | 182 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | all | 50 | 192 | 228 | 254 | 278 | 0.00% | 0.00% | – |
| person.360:tab.changelog | read | all | 50 | 174 | 190 | 194 | 195 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | all | 50 | 190 | 224 | 238 | 249 | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | all | 50 | 107 | 123 | 160 | 184 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | all | 50 | 123 | 145 | 194 | 225 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | all | 50 | 192 | 413 | 470 | 478 | 0.00% | 0.00% | – |
| person.360:tab.files | read | all | 50 | 169 | 189 | 192 | 192 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | all | 50 | 178 | 220 | 236 | 239 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | all | 50 | 121 | 149 | 220 | 228 | 0.00% | 0.00% | – |
| person.360:timeline | read | all | 50 | 130 | 176 | 275 | 280 | 0.00% | 0.00% | – |
| person.360:timeline.page | read | all | 2 | 119 | 127 | 128 | 128 | 0.00% | 0.00% | – |
| search.global:query | read | all | 50 | 1126 | 6270 | 19.8 s | 21.1 s | 0.00% | 0.00% | over ref |
| search.list:common | read | all | 50 | 1852 | 18.4 s | 20.0 s | 20.7 s | 0.00% | 0.00% | over ref |
| search.list:noHit | read | all | 50 | 105 | 117 | 123 | 127 | 0.00% | 0.00% | – |
| search.list:prefix | read | all | 50 | 1639 | 2566 | 3374 | 3447 | 0.00% | 0.00% | over ref |
| search.list:unique | read | all | 50 | 186 | 314 | 611 | 809 | 0.00% | 0.00% | – |
| shell:ai.actions | shell | all | 400 | 148 | 182 | 199 | 208 | 0.00% | 0.00% | – |
| shell:feature.check | shell | all | 400 | 130 | 169 | 413 | 499 | 0.00% | 0.00% | – |
| shell:messages.unread | shell | all | 400 | 134 | 177 | 423 | 515 | 0.00% | 0.00% | – |
| shell:notifications | shell | all | 400 | 145 | 184 | 430 | 522 | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | all | 400 | 144 | 195 | 429 | 522 | 0.00% | 0.00% | – |
| shell:organization.switcher | shell | all | 400 | 134 | 186 | 429 | 525 | 0.00% | 0.00% | – |
| shell:progress.active | shell | all | 400 | 151 | 193 | 429 | 529 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | all | 50 | 129 | 149 | 170 | 189 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | all | 50 | 327 | 422 | 454 | 471 | 0.00% | 0.00% | – |
| write.deal.create:create | write | all | 50 | 151 | 165 | 172 | 175 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | all | 50 | 315 | 412 | 439 | 453 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | all | 50 | 214 | 308 | 432 | 480 | 0.00% | 0.00% | – |
| write.interaction:create | write | all | 50 | 183 | 257 | 282 | 291 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | all | 50 | 107 | 117 | 120 | 123 | 0.00% | 0.00% | – |
| write.person.create:address | write | all | 50 | 125 | 142 | 154 | 165 | 0.00% | 0.00% | – |
| write.person.create:create | write | all | 50 | 201 | 229 | 293 | 315 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | all | 50 | 135 | 155 | 204 | 237 | 0.00% | 0.00% | – |
| write.person.edit:update | write | all | 50 | 368 | 508 | 529 | 534 | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | all | 50 | 109 | 128 | 152 | 164 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | all | 50 | 179 | 209 | 220 | 222 | 0.00% | 0.00% | – |
| write.task.complete:create | write | all | 47 | 185 | 223 | 228 | 230 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | all | 50 | 95.9 | 107 | 119 | 127 | 0.00% | 0.00% | – |

## 4. Journeys and Web Vitals

| Journey | Count | p50 ms | p95 ms | Max ms |
|---|---|---|---|---|
| people.list | 50 | 675 | 960 | 1100 |
| person.360 | 50 | 744 | 949 | 1137 |
| companies.list | 50 | 539 | 616 | 630 |
| company.360 | 50 | 845 | 923 | 1185 |
| deals.pipeline | 50 | 1562 | 1726 | 1928 |
| deals.list | 50 | 1387 | 1496 | 1558 |
| dashboard | 50 | 455 | 517 | 539 |
| search.list | 50 | 3760 | 20.1 s | 22.8 s |
| search.global | 50 | 1128 | 6273 | 21.1 s |
| write.interaction | 50 | 289 | 366 | 408 |
| write.person.edit | 50 | 510 | 673 | 725 |
| write.deal.stage | 50 | 548 | 697 | 803 |
| write.person.create | 50 | 331 | 367 | 459 |
| write.deal.create | 50 | 152 | 167 | 176 |
| write.task.complete | 50 | 455 | 535 | 544 |
| write.deal.comment | 50 | 465 | 556 | 620 |
| write.tag.assign | 50 | 111 | 129 | 166 |
| heavy.deals.summary | 50 | 916 | 1100 | 1299 |
| heavy.encrypted.sort | 50 | 27.0 s | 28.0 s | 28.2 s |
| heavy.calendar.month | 50 | 2499 | 3145 | 3607 |
| heavy.deals.map | 50 | 1660 | 1893 | 2147 |
| heavy.bulk.owner | 50 | 103 | 116 | 150 |

Reference: LCP < 2500 ms, INP < 200 ms, CLS < 0.1.

_No data._

## 5. Resources by window

| Metric | Series | Window | Avg | Peak |
|---|---|---|---|---|
| CPU cores | app | run | 0.69 | 0.95 |
| CPU cores | meilisearch | run | 0.24 | 0.41 |
| CPU cores | monitoring (sum) | run | 0.10 | 0.18 |
| CPU cores | postgres | run | 0.44 | 0.78 |
| CPU cores | redis | run | 0.02 | 0.02 |
| CPU cores | tls | run | 0.00 | 0.01 |
| CPU cores | worker | run | 0.21 | 0.50 |
| Working set | app | run | 1.7 GiB | 2.9 GiB |
| Working set | meilisearch | run | 486.8 MiB | 1.2 GiB |
| Working set | monitoring (sum) | run | 1.1 GiB | 1.3 GiB |
| Working set | postgres | run | 2.3 GiB | 2.5 GiB |
| Working set | redis | run | 16.8 MiB | 22.1 MiB |
| Working set | scheduler | run | 3.0 MiB | 3.0 MiB |
| Working set | tls | run | 33.4 MiB | 40.9 MiB |
| Working set | worker | run | 538.0 MiB | 1.1 GiB |
| DB pool used | om-app | run | 0.1 | 2 |
| DB pool used | om-worker | run | 0.1 | 2 |
| DB pool pending | om-app | run | 0 | 0 |
| DB pool pending | om-worker | run | 0 | 0 |
| DB pool wait p95 | om-app | run | 606 ms | 9250 ms |
| DB pool wait p95 | om-worker | run | 1.0 ms | 1.0 ms |
| Event loop utilization | om-app | run | 61.0% | 96.7% |
| Event loop utilization | om-worker | run | 15.3% | 67.7% |
| Event loop delay p99 | om-app | run | 1978 ms | 10.2 s ms |
| Event loop delay p99 | om-worker | run | 21.5 ms | 24.6 ms |
| V8 heap used | om-app | run | 1.1 GiB | 2.0 GiB |
| V8 heap used | om-worker | run | 335.1 MiB | 634.5 MiB |
| BullMQ waiting | total | run | 4.5 | 6 |
| BullMQ active | total | run | 1.4 | 3 |
| Redis memory | total | run | 8.8 MiB | 11.6 MiB |
| Postgres backends | total | run | 12.5 | 29 |
| Postgres cache hit | total | run | 95.4% | 99.8% |
| Disk busy | total | run | 17.2% | 73.2% |
| CPU steal | total | run | 0.0% | 0.0% |
| Server-side p95 (Caddy) | total | run | 1377 ms | 10.0 s ms |

## 6. Database

- Cache hit ratio: 95.55%; temp files: 4 (129.8 MiB); deadlocks: 0; lock waits logged: 0; slow statements (> 500 ms) logged: 150
- Connections at capture: active=1, idle=1 (max_connections 100)

### Top statements by total time

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| 8176153706851281212 | 62 | 157.1 s | 2534 | 183371 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| -7892184462973829065 | 1 | 95.0 s | 95.0 s | 0 | – | `select "b"."id" as "id", "b"."display_name" as "display_name", "b"."description" as "description", "b"."owner_user_id" as "owner_user_id", "b"."created_by_user_` |
| 1782381430238645309 | 1 | 87.8 s | 87.8 s | 1 | – | `select count(*) as "count" from (select $117 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."dele` |
| -7965042535696492210 | 30 | 85.2 s | 2840 | 300 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| 7783702588199545481 | 260 | 49.7 s | 191 | 780 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -5380052300774415267 | 208 | 41.8 s | 201 | 21008 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| 7230366356365011178 | 22 | 35.4 s | 1607 | 25871 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| -4256603657432147342 | 178 | 32.0 s | 180 | 37 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -7650150044181167314 | 260 | 31.5 s | 121 | 8027255 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |
| -6415956729649620497 | 2702 | 23.4 s | 8.7 | 2702 | – | `select count(*) as "count" from "entity_indexes" as "ei" where "ei"."entity_type" = $1 and "ei"."tenant_id" = $2 and "ei"."deleted_at" is null` |

### Top statements by mean time (calls >= 5)

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -7965042535696492210 | 30 | 85.2 s | 2840 | 300 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| 8176153706851281212 | 62 | 157.1 s | 2534 | 183371 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| 7230366356365011178 | 22 | 35.4 s | 1607 | 25871 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| 7490150353789644531 | 5 | 7326 | 1465 | 50 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2, $3) and ("search_tokens"."en` |
| 7523459720432802431 | 9 | 9601 | 1067 | 2563 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4, $5, $6, $7, $8) and "field" in ($9, $10, $11, $12, $13, $14, $` |
| -7583346701877529958 | 52 | 21.9 s | 421 | 3901378 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."primary_email" as "primary_email" from "customer_entit` |
| -6917138016680690405 | 52 | 21.9 s | 421 | 3901378 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| 4580799614292967401 | 36 | 10.5 s | 292 | 2323 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4, $5, $6) and "field" in ($7, $8, $9, $10, $11, $12, $13, $14, $` |
| -7970376996663189024 | 14 | 3218 | 230 | 14 | – | `select count(*) as "count" from "customer_interactions" as "b" where "b"."tenant_id" = $1 and "b"."deleted_at" is null` |
| -8872604358792476864 | 52 | 10.5 s | 202 | 5252 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |

### Plans

<details><summary>auto_explain 95.0 s ms at 2026-12-01 22:38:38.673 UTC</summary>

```
	Query Text: select "b"."id" as "id", "b"."display_name" as "display_name", "b"."description" as "description", "b"."owner_user_id" as "owner_user_id", "b"."created_by_user_id" as "created_by_user_id", "b"."primary_email" as "primary_email", "b"."primary_phone" as "primary_phone", "b"."status" as "status", "b"."lifecycle_stage" as "lifecycle_stage", "b"."source" as "source", "b"."next_interaction_at" as "next_interaction_at", "b"."next_interaction_name" as "next_interaction_name", "b"."next_interaction_ref_id" as "next_interaction_ref_id", "b"."next_interaction_icon" as "next_interaction_icon", "b"."next_interaction_color" as "next_interaction_color", "b"."organization_id" as "organization_id", "b"."tenant_id" as "tenant_id", "b"."kind" as "kind", "b"."created_at" as "created_at", "b"."updated_at" as "updated_at", coalesce(coalesce("ei"."doc" -> $1, "ei"."doc" -> $2), coalesce("ei_person_profile"."doc" -> $3, "ei_person_profile"."doc" -> $4)) as "cf_buying_role", coalesce(coalesce("ei"."doc" -> $5, "ei"."doc" -> $6), coalesce("ei_person_profile"."doc" -> $7, "ei_person_profile"."doc" -> $8)) as "cf_preferred_pronouns", coalesce(coalesce("ei"."doc" -> $9, "ei"."doc" -> $10), coalesce("ei_person_profile"."doc" -> $11, "ei_person_profile"."doc" -> $12)) as "cf_newsletter_opt_in" from "customer_entities" as "b" left join "entity_indexes" as "ei" on "ei"."entity_type" = $13 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $14 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where "b"."organization_id" in ($15) and "b"."tenant_id" = $16 and "b"."deleted_at" is null and "b"."kind" = $17 and ((exists (select 1 as "one" from "search_tokens" as "st_10" where "st_10"."entity_type" = $18 and "st_10"."field" = $19 and "st_10"."entity_id" = "b"."id"::text and "st_10"."token_hash" in ($20, $21, $22, $23, $24, $25) and "st_10"."tenant_id" is not distinct from $26 and "st_10"."organization_id" in ($27) group by "st_10"."entity_id", "st_10"."field" having count(distinct "st_10"."token_hash") >= $28) or exists (select 1 as "one" from "search_tokens" as "st_11" where "st_11"."entity_type" = $29 and "st_11"."field" = $30 and "st_11"."entity_id" = "person_profile"."id"::text and "st_11"."token_hash" in ($31, $32, $33, $34, $35, $36) and "st_11"."tenant_id" is not distinct from $37 and "st_11"."organization_id" in ($38) group by "st_11"."entity_id", "st_11"."field" having count(distinct "st_11"."token_hash") >= $39)) or (exists (select 1 as "one" from "search_tokens" as "st_12" where "st_12"."entity_type" = $40 and "st_12"."field" = $41 and "st_12"."entity_id" = "b"."id"::text and "st_12"."token_hash" in ($42, $43, $44, $45, $46, $47) and "st_12"."tenant_id" is not distinct from $48 and "st_12"."organization_id" in ($49) group by "st_12"."entity_id", "st_12"."field" having count(distinct "st_12"."token_hash") >= $50) or exists (select 1 as "one" from "search_tokens" as "st_13" where "st_13"."entity_type" = $51 and "st_13"."field" = $52 and "st_13"."entity_id" = "person_profile"."id"::text and "st_13"."token_hash" in ($53, $54, $55, $56, $57, $58) and "st_13"."tenant_id" is not distinct from $59 and "st_13"."organization_id" in ($60) group by "st_13"."entity_id", "st_13"."field" having count(distinct "st_13"."token_hash") >= $61)) or (exists (select 1 as "one" from "search_tokens" as "st_14" where "st_14"."entity_type" = $62 and "st_14"."field" = $63 and "st_14"."entity_id" = "b"."id"::text and "st_14"."token_hash" in ($64, $65, $66, $67, $68, $69) and "st_14"."tenant_id" is not distinct from $70 and "st_14"."organization_id" in ($71) group by "st_14"."entity_id", "st_14"."field" having count(distinct "st_14"."token_hash") >= $72) or exists (select 1 as "one" from "search_tokens" as "st_15" where "st_15"."entity_type" = $73 and "st_15"."field" = $74 and "st_15"."entity_id" = "person_profile"."id"::text and "st_15"."token_hash" in ($75, $76, $77, $78, $79, $80) and "st_15"."tenant_id" is not distinct from $81 and "st_15"."organization_id" in ($82) group by "st_15"."entity_id", "st_15"."field" having count(distinct "st_15"."token_hash") >= $83)) or (exists (select 1 as "one" from "search_tokens" as "st_16" where "st_16"."entity_type" = $84 and "st_16"."field" = $85 and "st_16"."entity_id" = "b"."id"::text and "st_16"."token_hash" in ($86, $87, $88, $89, $90, $91) and "st_16"."tenant_id" is not distinct from $92 and "st_16"."organization_id" in ($93) group by "st_16"."entity_id", "st_16"."field" having count(distinct "st_16"."token_hash") >= $94) or exists (select 1 as "one" from "search_tokens" as "st_17" where "st_17"."entity_type" = $95 and "st_17"."field" = $96 and "st_17"."entity_id" = "person_profile"."id"::text and "st_17"."token_hash" in ($97, $98, $99, $100, $101, $102) and "st_17"."tenant_id" is not distinct from $103 and "st_17"."organization_id" in ($104) group by "st_17"."entity_id", "st_17"."field" having count(distinct "st_17"."token_hash") >= $105)) or (exists (select 1 as "one" from "search_tokens" as "st_18" where "st_18"."entity_type" = $106 and "st_18"."field" = $107 and "st_18"."entity_id" = "b"."id"::text and "st_18"."token_hash" in ($108, $109, $110, $111, $112, $113) and "st_18"."tenant_id" is not distinct from $114 and "st_18"."organization_id" in ($115) group by "st_18"."entity_id", "st_18"."field" having count(distinct "st_18"."token_hash") >= $116) or exists (select 1 as "one" from "search_tokens" as "st_19" where "st_19"."entity_type" = $117 and "st_19"."field" = $118 and "st_19"."entity_id" = "person_profile"."id"::text and "st_19"."token_hash" in ($119, $120, $121, $122, $123, $124) and "st_19"."tenant_id" is not distinct from $125 and "st_19"."organization_id" in ($126) group by "st_19"."entity_id", "st_19"."field" having count(distinct "st_19"."token_hash") >= $127))) order by "b"."id" asc limit $128 offset $129
	Limit  (cost=48.67..34447.89 rows=20 width=743) (actual time=95043.970..95043.978 rows=0 loops=1)
	  Buffers: shared hit=8713003 read=875643 dirtied=61 written=1957
	  I/O Timings: shared read=78200.731 write=20.669
	  ->  Nested Loop Left Join  (cost=48.67..117131123.86 rows=68101 width=743) (actual time=95043.969..95043.976 rows=0 loops=1)
	        Buffers: shared hit=8713003 read=875643 dirtied=61 written=1957
	        I/O Timings: shared read=78200.731 write=20.669
	        ->  Nested Loop Left Join  (cost=48.24..117060008.73 rows=68101 width=1537) (actual time=95043.968..95043.975 rows=0 loops=1)
	              Buffers: shared hit=8713003 read=875643 dirtied=61 written=1957
	              I/O Timings: shared read=78200.731 write=20.669
	              ->  Merge Left Join  (cost=48.09..117047673.63 rows=68101 width=663) (actual time=95043.968..95043.974 rows=0 loops=1)
	                    Merge Cond: (b.id = person_profile.entity_id)
	                    Filter: (EXISTS(SubPlan 1) OR EXISTS(SubPlan 2) OR EXISTS(SubPlan 3) OR EXISTS(SubPlan 4) OR EXISTS(SubPlan 5) OR EXISTS(SubPlan 6) OR EXISTS(SubPlan 7) OR EXISTS(SubPlan 8) OR EXISTS(SubPlan 9) OR EXISTS(SubPlan 10))
	                    Rows Removed by Filter: 75001
	                    Buffers: shared hit=8713003 read=875643 dirtied=61 written=1957
	                    I/O Timings: shared read=78200.731 write=20.669
	                    ->  Index Scan using idx_ce_tenant_org_person_id on customer_entities b  (cost=0.42..10190.28 rows=68168 
…(truncated)
```
</details>

<details><summary>auto_explain 87.8 s ms at 2026-12-01 22:37:03.622 UTC</summary>

```
	Query Text: select count(*) as "count" from (select 1 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."deleted_at" is null and "b"."kind" = $3 and exists (select 1 as "one" from (select 1) as "om_count_seed" left join "entity_indexes" as "ei" on "ei"."entity_type" = $4 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $5 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where ((exists (select 1 as "one" from "search_tokens" as "st_0" where "st_0"."entity_type" = $6 and "st_0"."field" = $7 and "st_0"."entity_id" = "b"."id"::text and "st_0"."token_hash" in ($8, $9, $10, $11, $12, $13) and "st_0"."tenant_id" is not distinct from $14 and "st_0"."organization_id" in ($15) group by "st_0"."entity_id", "st_0"."field" having count(distinct "st_0"."token_hash") >= $16) or exists (select 1 as "one" from "search_tokens" as "st_1" where "st_1"."entity_type" = $17 and "st_1"."field" = $18 and "st_1"."entity_id" = "person_profile"."id"::text and "st_1"."token_hash" in ($19, $20, $21, $22, $23, $24) and "st_1"."tenant_id" is not distinct from $25 and "st_1"."organization_id" in ($26) group by "st_1"."entity_id", "st_1"."field" having count(distinct "st_1"."token_hash") >= $27)) or (exists (select 1 as "one" from "search_tokens" as "st_2" where "st_2"."entity_type" = $28 and "st_2"."field" = $29 and "st_2"."entity_id" = "b"."id"::text and "st_2"."token_hash" in ($30, $31, $32, $33, $34, $35) and "st_2"."tenant_id" is not distinct from $36 and "st_2"."organization_id" in ($37) group by "st_2"."entity_id", "st_2"."field" having count(distinct "st_2"."token_hash") >= $38) or exists (select 1 as "one" from "search_tokens" as "st_3" where "st_3"."entity_type" = $39 and "st_3"."field" = $40 and "st_3"."entity_id" = "person_profile"."id"::text and "st_3"."token_hash" in ($41, $42, $43, $44, $45, $46) and "st_3"."tenant_id" is not distinct from $47 and "st_3"."organization_id" in ($48) group by "st_3"."entity_id", "st_3"."field" having count(distinct "st_3"."token_hash") >= $49)) or (exists (select 1 as "one" from "search_tokens" as "st_4" where "st_4"."entity_type" = $50 and "st_4"."field" = $51 and "st_4"."entity_id" = "b"."id"::text and "st_4"."token_hash" in ($52, $53, $54, $55, $56, $57) and "st_4"."tenant_id" is not distinct from $58 and "st_4"."organization_id" in ($59) group by "st_4"."entity_id", "st_4"."field" having count(distinct "st_4"."token_hash") >= $60) or exists (select 1 as "one" from "search_tokens" as "st_5" where "st_5"."entity_type" = $61 and "st_5"."field" = $62 and "st_5"."entity_id" = "person_profile"."id"::text and "st_5"."token_hash" in ($63, $64, $65, $66, $67, $68) and "st_5"."tenant_id" is not distinct from $69 and "st_5"."organization_id" in ($70) group by "st_5"."entity_id", "st_5"."field" having count(distinct "st_5"."token_hash") >= $71)) or (exists (select 1 as "one" from "search_tokens" as "st_6" where "st_6"."entity_type" = $72 and "st_6"."field" = $73 and "st_6"."entity_id" = "b"."id"::text and "st_6"."token_hash" in ($74, $75, $76, $77, $78, $79) and "st_6"."tenant_id" is not distinct from $80 and "st_6"."organization_id" in ($81) group by "st_6"."entity_id", "st_6"."field" having count(distinct "st_6"."token_hash") >= $82) or exists (select 1 as "one" from "search_tokens" as "st_7" where "st_7"."entity_type" = $83 and "st_7"."field" = $84 and "st_7"."entity_id" = "person_profile"."id"::text and "st_7"."token_hash" in ($85, $86, $87, $88, $89, $90) and "st_7"."tenant_id" is not distinct from $91 and "st_7"."organization_id" in ($92) group by "st_7"."entity_id", "st_7"."field" having count(distinct "st_7"."token_hash") >= $93)) or (exists (select 1 as "one" from "search_tokens" as "st_8" where "st_8"."entity_type" = $94 and "st_8"."field" = $95 and "st_8"."entity_id" = "b"."id"::text and "st_8"."token_hash" in ($96, $97, $98, $99, $100, $101) and "st_8"."tenant_id" is not distinct from $102 and "st_8"."organization_id" in ($103) group by "st_8"."entity_id", "st_8"."field" having count(distinct "st_8"."token_hash") >= $104) or exists (select 1 as "one" from "search_tokens" as "st_9" where "st_9"."entity_type" = $105 and "st_9"."field" = $106 and "st_9"."entity_id" = "person_profile"."id"::text and "st_9"."token_hash" in ($107, $108, $109, $110, $111, $112) and "st_9"."tenant_id" is not distinct from $113 and "st_9"."organization_id" in ($114) group by "st_9"."entity_id", "st_9"."field" having count(distinct "st_9"."token_hash") >= $115)))) limit $116) as "om_count_probe"
	Aggregate  (cost=45934314.33..45934314.34 rows=1 width=8) (actual time=87779.376..87779.384 rows=1 loops=1)
	  Buffers: shared hit=8962290 read=878303 written=218
	  I/O Timings: shared read=71401.827 write=2.822
	  ->  Limit  (cost=0.29..45934189.32 rows=10001 width=4) (actual time=87779.339..87779.346 rows=0 loops=1)
	        Buffers: shared hit=8962290 read=878303 written=218
	        I/O Timings: shared read=71401.827 write=2.822
	        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..156546435.53 rows=34084 width=4) (actual time=86871.661..86871.668 rows=0 loops=1)
	              Index Cond: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (kind = 'person'::text))
	              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
	              Rows Removed by Filter: 75000
	              Buffers: shared hit=8962290 read=878303 written=218
	              I/O Timings: shared read=71401.827 write=2.822
	              SubPlan 11
	                ->  Nested Loop Left Join  (cost=15.15..2296.37 rows=1 width=0) (actual time=1.157..1.157 rows=0 loops=75000)
	                      Buffers: shared hit=8958022 read=875687 written=218
	                      I/O Timings: shared read=71387.407 write=2.822
	                      InitPlan 1
	                        ->  GroupAggregate  (cost=2.81..2.83 rows=1 width=52) (actual time=0.007..0.007 rows=0 loops=75000)
	                              Filter: (count(DISTINCT st_0.token_hash) >= '6'::bigint)
	                              Buffers: shared hit=299996 read=4
	                              I/O Timings: shared read=0.541
	                              ->  Sort  (cost=2.81..2.82 rows=1 width=113) (actual time=0.006..0.006 rows=0 loops=75000)
	                                    Sort Key: st_0.token_hash
	                                    Sort Method: quicksort  Memory: 25kB
	                                    Buffers: shared hit=299996 read=4
	                                    I/O Timings: shared read=0.541
	                                    ->  Index Scan using search_tokens_entity_idx on search_tokens st_0  (cost=0.57..2.80 rows=1 width=113) (actual time=0.006..0.006 rows=0 loops=75000)
	                                          Index Cond: ((entity_type = 'customers:customer_entity'::text) AND (entity_id = (b.id)::text))
	                                          Filter: ((NOT (tenant_id IS DISTINCT FROM 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid)) AND (field = 'display_name'::text) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (token_hash = ANY ('{0a8962c3e8cee0e67a368656dee7917dbe665135595b13872024c1e8d9f6fe67,4c604a01d0d71ef0b3f8a0512502c6d25fa24ca5bbb0eca
…(truncated)
```
</details>

<details><summary>auto_explain 20.8 s ms at 2026-12-01 22:48:23.994 UTC</summary>

```
	Query Text: select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity_type" in ($3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307) or ("search_tokens"."entity_type" not in ($308, $309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633, $634, $635, $636, $637, $638) and exists (select 1 from "custom_entities_storage" as om_search_source where om_search_source.entity_type = "search_tokens"."entity_type" and om_search_source.entity_id = ("search_tokens"."entity_id")::text and om_search_source.tenant_id = $639 and om_search_source.organization_id is not distinct from "search_tokens"."organization_id"))) and "tenant_id" = $640 and "entity_type" not in ($641, $642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654, $655, $656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666) and "organization_id" in ($667) and "entity_type" in ($668, $669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719, $720, $721, $722, $723, $724, $725, $726, $727, $728, $729, $730, $731) group by "entity_type", "entity_id", "organization_id" having count(distinct token_hash) >= $732 order by count(distinct token_hash) desc limit $733
	Limit  (cost=414373.05..414373.08 rows=10 width=99) (actual time=20810.771..20810.776 rows=10 loops=1)
	  Buffers: shared hit=7757 read=209158 dirtied=18 written=1158, temp read=4440 written=4441
	  I/O Timings: shared read=19774.185 write=11.094, temp read=6.555 write=23.236
	  ->  Sort  (cost=414373.05..414455.62 rows=33026 width=99) (actual time=20800.349..20800.352 rows=10 loops=1)
	        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
	        Sort Method: top-N heapsort  Memory: 26kB
	        Buffers: shared hit=7757 read=209158 dirtied=18 written=1158, temp read=4440 written=4441
	        I/O Timings: shared read=19774.185 write=11.094, temp read=6.555 write=23.236
	        ->  GroupAggregate  (cost=411062.52..413659.37 rows=33026 width=99) (actual time=20695.718..20786.041 rows=86924 loops=1)
	              Group Key: search_tokens.entity_type, search_tokens.entity_id
	              Filter: (count(DISTINCT search_tokens.token_hash) >= '1'::bigint)
	              Buffers: shared hit=7754 read=209158 dirtied=18 written=1158, temp read=4440 written=4441
	              I/O Timings: shared read=19774.185 write=11.094, temp read=6.555 write=23.236
	              ->  Sort  (cost=411062.52..411334.20 rows=108669 width=148) (actual time=20695.649..20734.402 rows=224199 loops=1)
	                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
	                    Sort Method: external merge  Disk: 35520kB
	                    Buffers: shared hit=7754 read=209158 dirtied=18 written=1158, temp read=4440 written=4441
	                    I/O Timings: shared read=19774.185 write=11.094, temp read=6.555 write=23.236
	                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=2.38..401972.59 rows=108669 width=148) (actual time=0.949..20265.329 rows=224199 loops=1)
	                          Index Cond: ((tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (token_hash = ANY ('{2f48b881ea7073f1c6f083b296a360bd4c9cf51edaacba1cd9c34d8ae3d994ec,9d8d7dcb8f6d4d71ffc8277e4a8a4326c93da239cace375d47c4a35830b3e88b}'::text[])))
	                          Filter: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (entity_type <> ALL ('{auth:app_initialization,auth:password_reset,auth:session,auth:user_role,catalog:catalog_service,catalog:catalog_service_media,catalog:catalog_service_work_requirement,communication_channels:system_email_delivery,customer_accounts:customer_user_email_verification,customer_accounts:customer_user_password_reset,customer_accounts:customer_user_role,customer_accounts:customer_user_session,customers:customer_deal_company_link,customers:customer_deal_person_link,directory:tenant,example:example_item,forms:form_access_audit,forms:form_attachment,forms:form_submission_actor,forms:form_submission_revision,forms:forms_encryption_key,messages:message_ac
…(truncated)
```
</details>

<details><summary>generic plan for queryid 8176153706851281212</summary>

```
GroupAggregate  (cost=188.73..189.31 rows=10 width=37)
  Group Key: entity_id
  Filter: (count(DISTINCT token_hash) >= $25)
  ->  Sort  (cost=188.73..188.80 rows=29 width=102)
        Sort Key: entity_id, token_hash
        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..188.03 rows=29 width=102)
              Index Cond: ((entity_type = $1) AND (field = ANY (ARRAY[$4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22])) AND (token_hash = ANY (ARRAY[$2, $3])) AND (organization_id = $24))
              Filter: (NOT (tenant_id IS DISTINCT FROM $23))
```
</details>

<details><summary>generic plan for queryid -7892184462973829065</summary>

```
Limit  (cost=14584.28..14585.81 rows=611 width=743)
  ->  Sort  (cost=14582.75..14598.02 rows=6109 width=743)
        Sort Key: b.id
        ->  Hash Left Join  (cost=5725.72..14198.59 rows=6109 width=743)
              Hash Cond: ((person_profile.id)::text = ei_person_profile.entity_id)
              ->  Hash Left Join  (cost=4135.69..12386.97 rows=6109 width=1537)
                    Hash Cond: ((b.id)::text = ei.entity_id)
                    ->  Hash Right Join  (cost=2545.66..10758.61 rows=6109 width=663)
                          Hash Cond: (person_profile.entity_id = b.id)
                          Filter: (EXISTS(SubPlan 1) OR EXISTS(SubPlan 2) OR EXISTS(SubPlan 3) OR EXISTS(SubPlan 4) OR EXISTS(SubPlan 5) OR EXISTS(SubPlan 6) OR EXISTS(SubPlan 7) OR EXISTS(SubPlan 8) OR EXISTS(SubPlan 9) OR EXISTS(SubPlan 10))
                          ->  Seq Scan on customer_people person_profile  (cost=0.00..7702.24 rows=82524 width=32)
                          ->  Hash  (cost=2469.22..2469.22 rows=6115 width=647)
                                ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..2469.22 rows=6115 width=647)
                                      Index Cond: ((organization_id = $15) AND (tenant_id = $16) AND (kind = $17))
                                      Filter: (deleted_at IS NULL)
                          SubPlan 1
                            ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                  Filter: (count(DISTINCT st_10.token_hash) >= $28)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_10  (cost=0.56..29.39 rows=1 width=113)
                                        Index Cond: ((entity_type = $18) AND (field = $19) AND (token_hash = ANY (ARRAY[$20, $21, $22, $23, $24, $25])) AND (organization_id = $27))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $26)) AND (entity_id = (b.id)::text))
                          SubPlan 2
                            ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                  Filter: (count(DISTINCT st_11.token_hash) >= $39)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_11  (cost=0.56..29.39 rows=1 width=113)
                                        Index Cond: ((entity_type = $29) AND (field = $30) AND (token_hash = ANY (ARRAY[$31, $32, $33, $34, $35, $36])) AND (organization_id = $38))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $37)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 3
                            ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                  Filter: (count(DISTINCT st_12.token_hash) >= $50)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_12  (cost=0.56..29.39 rows=1 width=113)
                                        Index Cond: ((entity_type = $40) AND (field = $41) AND (token_hash = ANY (ARRAY[$42, $43, $44, $45, $46, $47])) AND (organization_id = $49))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $48)) AND (entity_id = (b.id)::text))
                          SubPlan 4
                            ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                  Filter: (count(DISTINCT st_13.token_hash) >= $61)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_13  (cost=0.56..29.39 rows=1 width=113)
                                        Index Cond: ((entity_type = $51) AND (field = $52) AND (token_hash = ANY (ARRAY[$53, $54, $55, $56, $57, $58])) AND (organization_id = $60))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $59)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 5
                            ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                  Filter: (count(DISTINCT st_14.token_hash) >= $72)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_14  (cost=0.56..29.39 rows=1 width=113)
                                        Index Cond: ((entity_type = $62) AND (field = $63) AND (token_hash = ANY (ARRAY[$64, $65, $66, $67, $68, $69])) AND (organization_id = $71))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $70)) AND (entity_id = (b.id)::text))
                          SubPlan 6
                            ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                  Filter: (count(DISTINCT st_15.token_hash) >= $83)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_15  (cost=0.56..29.39 rows=1 width=113)
                                        Index Cond: ((entity_type = $73) AND (field = $74) AND (token_hash = ANY (ARRAY[$75, $76, $77, $78, $79, $80])) AND (organization_id = $82))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $81)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 7
                            ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                  Filter: (count(DISTINCT st_16.token_hash) >= $94)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_16  (cost=0.56..29.39 rows=1 width=113)
                                        Index Cond: ((entity_type = $84) AND (field = $85) AND (token_hash = ANY (ARRAY[$86, $87, $88, $89, $90, $91])) AND (organization_id = $93))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $92)) AND (entity_id = (b.id)::text))
                          SubPlan 8
                            ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                  Filter: (count(DISTINCT st_17.token_hash) >= $105)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_17  (cost=0.56..29.39 rows=1 width=113)
                                        Index Cond: ((entity_type = $95) AND (field = $96) AND (token_hash = ANY (ARRAY[$97, $98, $99, $100, $101, $102])) AND (organization_id = $104))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $103)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 9
                            ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                  Filter: (count(DISTINCT st_18.token_hash) >= $116)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_18  (cost=0.56..29.39 rows=1 width=113)
                                        Index Cond: ((entity_type = $106) AND (field = $107) AND (token_hash = ANY (ARRAY[$108, $109, $110, $111, $112, $113])) AND (organization_id = $115))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $114)) AND (entity_id = (b.id)::text))
                          SubPlan 10
                            ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                  Filter: (count(DISTINCT st_19.token_hash) >= $127)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_19  (cost=0.56..29.39 rows=1 width=113)
                                        Index Cond: ((entity_type = $117) AND (field = $118) AND (token_hash = ANY (ARRAY[$119, $120, $121, $122, $123, $124])) AND (organization_id = $126))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $125)) AND (entity_id = (person_profile.id)::text))
                    ->  Hash  (cost=1581.54..1581.54 rows=679 width=943)
                          ->  Bitmap Heap Scan on entity_indexes ei  (cost=837.05..1581.54 rows=679 width=943)
                                Recheck Cond: ((entity_type = $13) AND (tenant_id IS NOT NULL) AND (tenant_id = $16) AND (organization_id IS NOT NULL) AND (organization_id = $15))
                                Filter: (deleted_at IS NULL)
                                ->  BitmapAnd  (cost=837.05..837.05 rows=679 width=0)
                                      ->  Bitmap Index Scan on entity_indexes_type_tenant_idx  (cost=0.00..39.16 rows=2747 width=0)
                                            Index Cond: ((entity_type = $13) AND (tenant_id IS NOT NULL) AND (tenant_id = $16))
                                      ->  Bitmap Index Scan on entity_indexes_org_idx  (cost=0.00..797.30 rows=70668 width=0)
                                            Index Cond: ((organization_id IS NOT NULL) AND (organization_id = $15))
              ->  Hash  (cost=1581.54..1581.54 rows=679 width=943)
                    ->  Bitmap Heap Scan on entity_indexes ei_person_profile  (cost=837.05..1581.54 rows=679 width=943)
                          Recheck Cond: ((entity_type = $14) AND (tenant_id IS NOT NULL) AND (tenant_id = $16) AND (organization_id IS NOT NULL) AND (organization_id = $15))
                          Filter: (deleted_at IS NULL)
                          ->  BitmapAnd  (cost=837.05..837.05 rows=679 width=0)
                                ->  Bitmap Index Scan on entity_indexes_type_tenant_idx  (cost=0.00..39.16 rows=2747 width=0)
                                      Index Cond: ((entity_type = $14) AND (tenant_id IS NOT NULL) AND (tenant_id = $16))
                                ->  Bitmap Index Scan on entity_indexes_org_idx  (cost=0.00..797.30 rows=70668 width=0)
                                      Index Cond: ((organization_id IS NOT NULL) AND (organization_id = $15))
```
</details>

<details><summary>generic plan for queryid 1782381430238645309</summary>

```
Aggregate  (cost=185075.07..185075.08 rows=1 width=8)
  ->  Limit  (cost=0.29..185071.24 rows=306 width=32)
        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..1849500.20 rows=3058 width=32)
              Index Cond: ((organization_id = $1) AND (tenant_id = $2) AND (kind = $3))
              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
              SubPlan 11
                ->  Nested Loop Left Join  (cost=148.31..302.05 rows=1 width=0)
                      InitPlan 1
                        ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                              Filter: (count(DISTINCT st_0.token_hash) >= $16)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_0  (cost=0.56..29.39 rows=1 width=113)
                                    Index Cond: ((entity_type = $6) AND (field = $7) AND (token_hash = ANY (ARRAY[$8, $9, $10, $11, $12, $13])) AND (organization_id = $15))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $14)) AND (entity_id = (b.id)::text))
                      InitPlan 3
                        ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                              Filter: (count(DISTINCT st_2.token_hash) >= $38)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_2  (cost=0.56..29.39 rows=1 width=113)
                                    Index Cond: ((entity_type = $28) AND (field = $29) AND (token_hash = ANY (ARRAY[$30, $31, $32, $33, $34, $35])) AND (organization_id = $37))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $36)) AND (entity_id = (b.id)::text))
                      InitPlan 5
                        ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                              Filter: (count(DISTINCT st_4.token_hash) >= $60)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_4  (cost=0.56..29.39 rows=1 width=113)
                                    Index Cond: ((entity_type = $50) AND (field = $51) AND (token_hash = ANY (ARRAY[$52, $53, $54, $55, $56, $57])) AND (organization_id = $59))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $58)) AND (entity_id = (b.id)::text))
                      InitPlan 7
                        ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                              Filter: (count(DISTINCT st_6.token_hash) >= $82)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_6  (cost=0.56..29.39 rows=1 width=113)
                                    Index Cond: ((entity_type = $72) AND (field = $73) AND (token_hash = ANY (ARRAY[$74, $75, $76, $77, $78, $79])) AND (organization_id = $81))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $80)) AND (entity_id = (b.id)::text))
                      InitPlan 9
                        ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                              Filter: (count(DISTINCT st_8.token_hash) >= $104)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_8  (cost=0.56..29.39 rows=1 width=113)
                                    Index Cond: ((entity_type = $94) AND (field = $95) AND (token_hash = ANY (ARRAY[$96, $97, $98, $99, $100, $101])) AND (organization_id = $103))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $102)) AND (entity_id = (b.id)::text))
                      ->  Nested Loop Left Join  (cost=0.84..152.35 rows=1 width=16)
                            Filter: ((InitPlan 1).col1 OR EXISTS(SubPlan 2) OR (InitPlan 3).col1 OR EXISTS(SubPlan 4) OR (InitPlan 5).col1 OR EXISTS(SubPlan 6) OR (InitPlan 7).col1 OR EXISTS(SubPlan 8) OR (InitPlan 9).col1 OR EXISTS(SubPlan 10))
                            ->  Nested Loop Left Join  (cost=0.43..2.67 rows=1 width=0)
                                  ->  Result  (cost=0.00..0.01 rows=1 width=0)
                                  ->  Index Scan using entity_indexes_type_entity_org_coalesced_unique on entity_indexes ei  (cost=0.43..2.65 rows=1 width=0)
                                        Index Cond: ((entity_type = $4) AND (entity_id = (b.id)::text))
                                        Filter: ((organization_id IS NOT NULL) AND (tenant_id IS NOT NULL) AND (deleted_at IS NULL) AND (organization_id = b.organization_id) AND (tenant_id = b.tenant_id))
                            ->  Index Scan using idx_customer_people_entity_id on customer_people person_profile  (cost=0.42..2.64 rows=1 width=16)
                                  Index Cond: (entity_id = b.id)
                            SubPlan 2
                              ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                    Filter: (count(DISTINCT st_1.token_hash) >= $27)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_1  (cost=0.56..29.39 rows=1 width=113)
                                          Index Cond: ((entity_type = $17) AND (field = $18) AND (token_hash = ANY (ARRAY[$19, $20, $21, $22, $23, $24])) AND (organization_id = $26))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $25)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 4
                              ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                    Filter: (count(DISTINCT st_3.token_hash) >= $49)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_3  (cost=0.56..29.39 rows=1 width=113)
                                          Index Cond: ((entity_type = $39) AND (field = $40) AND (token_hash = ANY (ARRAY[$41, $42, $43, $44, $45, $46])) AND (organization_id = $48))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $47)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 6
                              ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                    Filter: (count(DISTINCT st_5.token_hash) >= $71)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_5  (cost=0.56..29.39 rows=1 width=113)
                                          Index Cond: ((entity_type = $61) AND (field = $62) AND (token_hash = ANY (ARRAY[$63, $64, $65, $66, $67, $68])) AND (organization_id = $70))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $69)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 8
                              ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                    Filter: (count(DISTINCT st_7.token_hash) >= $93)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_7  (cost=0.56..29.39 rows=1 width=113)
                                          Index Cond: ((entity_type = $83) AND (field = $84) AND (token_hash = ANY (ARRAY[$85, $86, $87, $88, $89, $90])) AND (organization_id = $92))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $91)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 10
                              ->  GroupAggregate  (cost=0.56..29.41 rows=1 width=80)
                                    Filter: (count(DISTINCT st_9.token_hash) >= $115)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_9  (cost=0.56..29.39 rows=1 width=113)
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

Draft from `main-r1` and `main-r2` (tier M, 1 VU, same snapshot). Values are `r1` / `r2`. "Mechanism" marked *inferred* is not proven by a profile or an experiment.

Build `e485d91c7a` (branch `perf/m-main-preview`, on the SUT and the tester's laptop only): the performance branch, plus `main` at `f7e65e5fe1`, plus the head `56f4455b9d` of [#11434](https://github.com/open-mercato/open-mercato/pull/11434) (no-match list search, not merged when the runs were made). [#11439](https://github.com/open-mercato/open-mercato/pull/11439) (deals map) was already in `main`. The tier M snapshot was seeded on an older build; the app applied the newer migrations from `main` at startup (migration head `37868d0c05f7dd75`). This is not a before-and-after comparison: no tier M baseline of `main` alone exists yet. No issues were filed from these runs.

### Effect of the fixes

| p50 | S baseline, no fixes | M, preview with #11439 and #11434 at `c20850234f` | M, this build (`main` + #11434 at `56f4455b9d`) |
|---|---|---|---|
| `heavy.deals.map:page` | 13.2 s / 12.9 s | 853 ms / 805 ms | 836 ms / 885 ms |
| `search.list:noHit` | 16.0 s / 16.7 s | 108 ms / 104 ms | 103 ms / 104 ms |

- The no-match rows above describe the state after the first write of the run; before it, a no-match search still took the slow path (finding 1).
- 0 errors in 8,800 measured requests in each run. Deals map p95 1.09 s / 1.12 s; no-match p95 119 ms / 117 ms over 50 samples (maximum 216 ms / 126 ms).
- The smoke run on this build (`../2026-12-01-M-smoke-main-smoke`) had 0 errors in 790 requests.
- Read p95 over the step: 432 ms / 436 ms.

### 1. P2: the no-match fix only works after the first write; before it, a no-match search takes 88-143 s

- **Evidence:** in both runs the first no-match search, during warmup about 20 s after the run started, got no response within 60 s. On the server its People count took 88.1 s / 87.8 s and its list query 99.6 s / 95.0 s, with correlated `search_tokens` subqueries in the plan. Every later no-match search was fast. The same occurred in all 4 baseline runs of the two tier M builds; the smoke runs had none.
- **Cause (established by a separate experiment, `../2026-12-02-M-no-match-token-probe.md`):** #11434 skips the text filter only when `search_tokens` has rows of the entity type `customers:customer_entity` in the user's organizations (`hasSearchTokensInListScope`, `packages/core/src/modules/customers/api/utils.ts`). The seeded tier M data has none. After one person is created the rows exist and new no-match terms take about 120 ms; before it each new term took 130-143 s on a fresh app. The warmup search runs before the first write journey, the measured ones after it.
- **Consequence for these numbers:** the no-match p50 above describes the state after the first write.

### 2. P2: some common-term searches take 17-22 s

- **Evidence:**
  - `search.list:common`: p50 2.04 s / 1.85 s, p95 21.5 s / 18.4 s, maximum 22.1 s / 20.7 s. The preview build had p95 17.8 s / 17.0 s; tier S had 859 ms / 632 ms.
  - `search.global:query`: p50 1.23 s / 1.13 s, p95 6.4 s / 6.3 s, maximum 21.3 s / 21.1 s.
  - Top statements by total time (`r1`): the `search_tokens` token lookup (`select entity_id ... token_hash in ($2, $3)`), 62 calls with a mean of 2.8 s and a total of 175 s; the global search lookup (`select entity_type, entity_id, organization_id, count(*) as match_count`), 30 calls with a mean of 3.0 s.
- **Mechanism (inferred):** `search_tokens` (17 GB with indexes) does not fit in memory on this 16 GB host, so some terms read from disk. Global search is not changed by #11434.

### 3. P2: sorting by an encrypted column takes about twice as long as on tier S

| Sort (p50) | S `r1` / `r2` | M `r1` / `r2` |
|---|---|---|
| `people.name` | 5.1 s / 4.9 s | 10.7 s / 10.5 s |
| `people.primaryEmail` | 4.8 s / 4.8 s | 10.4 s / 10.2 s |
| `deals.title` | 3.0 s / 3.2 s | 6.1 s / 6.1 s |
| `companies.name` | 121 ms / 116 ms | 118 ms / 116 ms |

Neither #11434 nor #11439 addresses this.

### Other observations

- `heavy.calendar.month:page`: p50 480 ms / 494 ms, p95 640 ms / 636 ms.
- App event loop utilization averaged 59.5% with a peak of 96.4% in `r1`; app CPU peaked at 0.91 cores (one app process).
- Postgres: 0 deadlocks, 0 lock waits logged, 2 temp files (69 MiB). CPU steal 0%.
- Resource peaks in section 5 include warmup, and so the slow fallback of finding 1. They were not analyzed.

### Run validity

- `r1` against `r2`: 108 of 111 tags are within 10% at p50. Outside: `deals.pipeline:dictionary.currency` 188 to 170 ms, `search.list:common` 2038 to 1852 ms, `search.list:prefix` 1821 to 1639 ms. See `../2026-12-01-M-baseline-main-r1-vs-r2.md`.
- "Network was noisy": RTT p95 before / after was 78 / 80 ms (`r1`) and 81 / 79 ms (`r2`). `perf/scripts/report.mjs` flags any p95 above 50 ms, which this path always exceeds.
- Generator: laptop on Wi-Fi through a VPN exit node, a deviation from the README. Laptop load was not monitored during the baselines.

## 8. Limitations of this run

- Protocol VUs do not hold SSE connections (core k6 has no EventSource); only browser VUs do, so SSE fan-out is under-represented.
- App runtime metrics (pool, event loop, heap) are exported by the OTLP metric reader every 60 s (the telemetry package builds the reader without an interval), so short spikes are averaged. The pool gauges are point samples at export time and can read 0 while the pool is saturated in between; use `DB pool wait p95`, `Postgres backends` and app `timeout exceeded when trying to connect` errors for pool saturation.
- Seeded records have no action_logs history; the changelog tab is sparse for them.
- The generator reaches the SUT over the internet (RTT p50 76.38 ms before the run): every k6 sample includes that path and its jitter. Runs are comparable only from the same generator location and connection.
