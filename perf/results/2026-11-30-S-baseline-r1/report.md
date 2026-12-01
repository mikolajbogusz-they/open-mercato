# Perf report: 2026-11-30-S-baseline-r1

## 1. Environment

| Item | Value |
|---|---|
| Run | 2026-11-30-S-baseline-r1 |
| Scenario / profile | baseline / baseline |
| Tier / dataset | S (anchor 2026-11-30, age 0 d, snapshot S-d8ac68e7-202611301926) |
| Git SHA | c6b7e7f81c2d13deb463cba3aafa3e6f116ca020 |
| Image | sha256:930e9106d7ba3e6e3817b5feeb493338e5aaadf48bb66deb28a7ca6f31a5132f |
| Migration head | 37868d0c05f7dd75 (latest Migration20261127212933_customers) |
| Env hash | 11266ab24421085f218aa3c8be05c237821987e0c195a38460881ca1735641a2 |
| Notable overrides | OM_INIT_SUPERADMIN_EMAIL=superadmin@perf.local, TENANT_DATA_ENCRYPTION=true, ENABLE_CRUD_API_CACHE=true, NODE_ENV=production, RATE_LIMIT_LOGIN_IP_POINTS=10000, TELEMETRY_SAMPLING_RATIO=0.01, DB_POOL_MAX=20, DB_POOL_MIN=2, NODE_OPTIONS=--max-old-space-size=4096, WORKER_DB_POOL_MAX=8, WORKER_NODE_OPTIONS=--max-old-space-size=2048, REDIS_MAXMEMORY=1gb, PG_MAX_CONNECTIONS=100, PG_SHARED_BUFFERS=2GB, PG_EFFECTIVE_CACHE_SIZE=6GB, PG_WORK_MEM=32MB, PG_MAINTENANCE_WORK_MEM=512MB |
| Hardware | vps-8c16g nproc=8 memBytes=16361058304 disk_sda=ssd kernel=Linux 7.0.0-44-generic dockerCpus=8 dockerMemBytes=16361058304 |
| Generator | laptop-kris-home-wifi-tsexit, RTT p50 76.1 ms / p95 178.73 ms before the run, p50 69.62 ms / p95 74.47 ms after |
| k6 | k6 v1.8.2 (commit/682f083071, go1.26.4, linux/arm64) |
| Window | 2026-11-30T20:03:44.258Z → 2026-11-30T20:54:24.610Z |
| Modules | 77 static (10 env-gated not counted) |

## 2. Summary

- Saturation point: not reached in this run
- Worst endpoints by p95: `search.list:noHit` 17.6 s, `heavy.deals.map:page` 14.3 s, `heavy.encrypted.sort:people.name` 5458 ms
- Error budget: 8802 requests, 0.18% errors, 0.00% optimistic-lock conflicts
- Server-side p95 at the proxy (Caddy, excludes the generator network): run 2493 ms avg / 10.0 s ms peak; step baseline 2504 ms avg / 10.0 s ms peak
- Generator is remote (RTT p50 76.1 ms): k6 latencies include the network path; compare rounds on the server-side p95 above.
- **Network was noisy:** RTT p95 178.73 ms before the run; RTT p95 74.47 ms after the run. Treat k6 latencies of this run as unreliable; re-run if the server-side p95 does not explain the result.
- Previous comparable run: none

## 3. Latency per tag

Reference lines (non-failing): read p95 < 500 ms, errors < 1.00%. Warmup excluded. Source: k6 CSV output.

### Load steps

| Step | VUs | Requests | Req/s | Read p95 ms | Errors | Started |
|---|---|---|---|---|---|---|
| baseline | 1 | 8802 | 3.0 | 323 | 0.18% | 2026-11-30T20:06:12.000Z |

### All measured steps

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | read | all | 50 | 130 | 166 | 182 | 189 | 0.00% | 0.00% | – |
| companies.list:definitions | read | all | 50 | 157 | 189 | 301 | 400 | 0.00% | 0.00% | – |
| companies.list:dictionary.lifecycle-stages | read | all | 50 | 161 | 196 | 304 | 396 | 0.00% | 0.00% | – |
| companies.list:dictionary.sources | read | all | 50 | 161 | 203 | 308 | 404 | 0.00% | 0.00% | – |
| companies.list:dictionary.statuses | read | all | 50 | 163 | 197 | 311 | 405 | 0.00% | 0.00% | – |
| companies.list:list | read | all | 100 | 164 | 208 | 469 | 512 | 0.00% | 0.00% | – |
| companies.list:perspectives | read | all | 50 | 120 | 140 | 152 | 155 | 0.00% | 0.00% | – |
| company.360:counts | read | all | 50 | 123 | 150 | 159 | 161 | 0.00% | 0.00% | – |
| company.360:detail | read | all | 50 | 269 | 333 | 531 | 597 | 0.00% | 0.00% | – |
| company.360:dictionary.lifecycle-stages | read | all | 50 | 155 | 207 | 316 | 340 | 0.00% | 0.00% | – |
| company.360:dictionary.sources | read | all | 50 | 158 | 210 | 318 | 339 | 0.00% | 0.00% | – |
| company.360:dictionary.statuses | read | all | 50 | 158 | 213 | 365 | 409 | 0.00% | 0.00% | – |
| company.360:people | read | all | 50 | 194 | 249 | 376 | 432 | 0.00% | 0.00% | – |
| company.360:planned | read | all | 50 | 140 | 184 | 201 | 204 | 0.00% | 0.00% | – |
| company.360:roles | read | all | 50 | 128 | 165 | 181 | 193 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | all | 50 | 174 | 203 | 229 | 235 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | all | 50 | 160 | 185 | 206 | 218 | 0.00% | 0.00% | – |
| company.360:tab.customer_accounts | read | all | 50 | 118 | 129 | 188 | 243 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | all | 50 | 172 | 203 | 223 | 235 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | all | 50 | 281 | 309 | 352 | 391 | 0.00% | 0.00% | – |
| company.360:tab.eudr | read | all | 50 | 115 | 133 | 190 | 244 | 0.00% | 0.00% | – |
| company.360:tab.files | read | all | 50 | 159 | 186 | 213 | 226 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | all | 50 | 166 | 197 | 221 | 223 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | all | 50 | 128 | 146 | 208 | 253 | 0.00% | 0.00% | – |
| company.360:timeline | read | all | 50 | 142 | 183 | 188 | 189 | 0.00% | 0.00% | – |
| company.360:timeline.page | read | all | 3 | 113 | 113 | 113 | 113 | 0.00% | 0.00% | – |
| dashboard:layout | read | all | 50 | 167 | 194 | 200 | 205 | 0.00% | 0.00% | – |
| dashboard:widget.customer-todos | read | all | 50 | 260 | 296 | 310 | 318 | 0.00% | 0.00% | – |
| dashboard:widget.new-customers | read | all | 50 | 195 | 212 | 221 | 224 | 0.00% | 0.00% | – |
| dashboard:widget.new-deals | read | all | 50 | 167 | 190 | 198 | 199 | 0.00% | 0.00% | – |
| dashboard:widget.next-interactions | read | all | 50 | 183 | 205 | 207 | 207 | 0.00% | 0.00% | – |
| deal.detail:comments | read | all | 50 | 211 | 267 | 308 | 332 | 0.00% | 0.00% | – |
| deal.detail:companies | read | all | 50 | 164 | 197 | 253 | 291 | 0.00% | 0.00% | – |
| deal.detail:detail | read | all | 50 | 317 | 365 | 409 | 443 | 0.00% | 0.00% | – |
| deal.detail:interactions | read | all | 50 | 92.4 | 105 | 117 | 119 | 0.00% | 0.00% | – |
| deal.detail:people | read | all | 50 | 166 | 205 | 258 | 300 | 0.00% | 0.00% | – |
| deal.detail:planned | read | all | 50 | 263 | 307 | 320 | 321 | 0.00% | 0.00% | – |
| deals.list:definitions | read | all | 50 | 148 | 181 | 196 | 205 | 0.00% | 0.00% | – |
| deals.list:list | read | all | 100 | 269 | 336 | 360 | 421 | 0.00% | 0.00% | – |
| deals.list:perspectives | read | all | 50 | 148 | 184 | 196 | 203 | 0.00% | 0.00% | – |
| deals.list:pipelines | read | all | 50 | 149 | 175 | 190 | 198 | 0.00% | 0.00% | – |
| deals.list:summary | read | all | 50 | 515 | 585 | 694 | 750 | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | all | 50 | 114 | 130 | 132 | 132 | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | all | 50 | 217 | 346 | 531 | 555 | 0.00% | 0.00% | – |
| deals.pipeline:dictionary.currency | read | all | 50 | 180 | 280 | 383 | 429 | 0.00% | 0.00% | – |
| deals.pipeline:lane | read | all | 400 | 173 | 210 | 234 | 320 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | all | 50 | 129 | 204 | 315 | 337 | 0.00% | 0.00% | – |
| deals.pipeline:stages | read | all | 50 | 105 | 114 | 122 | 122 | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.100 | heavy | all | 50 | 102 | 123 | 190 | 231 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | all | 250 | 295 | 459 | 547 | 744 | 0.00% | 0.00% | – |
| heavy.deals.map:page | heavy | all | 250 | 13.2 s | 14.3 s | 14.4 s | 14.5 s | 6.40% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | all | 50 | 594 | 695 | 728 | 730 | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | all | 50 | 595 | 675 | 686 | 691 | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | all | 50 | 657 | 735 | 748 | 750 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | all | 50 | 121 | 150 | 262 | 352 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | all | 50 | 3004 | 3209 | 3267 | 3270 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | all | 50 | 5065 | 5458 | 5565 | 5589 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | all | 50 | 4811 | 5092 | 5162 | 5174 | 0.00% | 0.00% | – |
| login:login | auth | all | 50 | 161 | 193 | 280 | 287 | 0.00% | 0.00% | – |
| people.list:assignable.staff | read | all | 50 | 165 | 207 | 254 | 271 | 0.00% | 0.00% | – |
| people.list:definitions | read | all | 50 | 155 | 198 | 277 | 289 | 0.00% | 0.00% | – |
| people.list:dictionary.lifecycle-stages | read | all | 50 | 161 | 227 | 282 | 293 | 0.00% | 0.00% | – |
| people.list:dictionary.sources | read | all | 50 | 165 | 226 | 284 | 293 | 0.00% | 0.00% | – |
| people.list:dictionary.statuses | read | all | 50 | 165 | 222 | 300 | 305 | 0.00% | 0.00% | – |
| people.list:list | read | all | 100 | 202 | 291 | 301 | 442 | 0.00% | 0.00% | – |
| people.list:perspectives | read | all | 50 | 118 | 168 | 185 | 196 | 0.00% | 0.00% | – |
| person.360:counts | read | all | 50 | 108 | 137 | 145 | 149 | 0.00% | 0.00% | – |
| person.360:detail | read | all | 50 | 216 | 268 | 294 | 299 | 0.00% | 0.00% | – |
| person.360:dictionary.lifecycle-stages | read | all | 50 | 158 | 179 | 195 | 208 | 0.00% | 0.00% | – |
| person.360:dictionary.sources | read | all | 50 | 160 | 187 | 208 | 210 | 0.00% | 0.00% | – |
| person.360:dictionary.statuses | read | all | 50 | 165 | 190 | 217 | 223 | 0.00% | 0.00% | – |
| person.360:planned | read | all | 50 | 122 | 180 | 192 | 202 | 0.00% | 0.00% | – |
| person.360:roles | read | all | 50 | 154 | 182 | 200 | 216 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | all | 50 | 181 | 214 | 227 | 229 | 0.00% | 0.00% | – |
| person.360:tab.changelog | read | all | 50 | 163 | 199 | 204 | 207 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | all | 50 | 181 | 222 | 256 | 285 | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | all | 50 | 102 | 124 | 138 | 140 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | all | 50 | 125 | 147 | 163 | 168 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | all | 50 | 192 | 306 | 333 | 347 | 0.00% | 0.00% | – |
| person.360:tab.files | read | all | 50 | 159 | 191 | 194 | 195 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | all | 50 | 170 | 204 | 222 | 231 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | all | 50 | 118 | 139 | 157 | 164 | 0.00% | 0.00% | – |
| person.360:timeline | read | all | 50 | 127 | 181 | 198 | 209 | 0.00% | 0.00% | – |
| person.360:timeline.page | read | all | 2 | 105 | 114 | 115 | 115 | 0.00% | 0.00% | – |
| search.global:query | read | all | 50 | 460 | 1926 | 2108 | 2216 | 0.00% | 0.00% | over ref |
| search.list:common | read | all | 50 | 253 | 859 | 1161 | 1185 | 0.00% | 0.00% | over ref |
| search.list:noHit | read | all | 50 | 16.0 s | 17.6 s | 18.2 s | 18.3 s | 0.00% | 0.00% | over ref |
| search.list:prefix | read | all | 50 | 277 | 409 | 524 | 611 | 0.00% | 0.00% | – |
| search.list:unique | read | all | 50 | 176 | 215 | 260 | 274 | 0.00% | 0.00% | – |
| shell:ai.actions | shell | all | 400 | 145 | 183 | 304 | 403 | 0.00% | 0.00% | – |
| shell:feature.check | shell | all | 400 | 128 | 172 | 403 | 484 | 0.00% | 0.00% | – |
| shell:messages.unread | shell | all | 400 | 133 | 186 | 412 | 484 | 0.00% | 0.00% | – |
| shell:notifications | shell | all | 400 | 143 | 199 | 424 | 484 | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | all | 400 | 143 | 191 | 421 | 484 | 0.00% | 0.00% | – |
| shell:organization.switcher | shell | all | 400 | 134 | 191 | 409 | 484 | 0.00% | 0.00% | – |
| shell:progress.active | shell | all | 400 | 150 | 201 | 426 | 484 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | all | 50 | 114 | 125 | 130 | 132 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | all | 50 | 221 | 239 | 241 | 241 | 0.00% | 0.00% | – |
| write.deal.create:create | write | all | 50 | 133 | 153 | 160 | 161 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | all | 50 | 258 | 305 | 318 | 329 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | all | 50 | 155 | 187 | 211 | 230 | 0.00% | 0.00% | – |
| write.interaction:create | write | all | 50 | 151 | 213 | 330 | 364 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | all | 50 | 112 | 170 | 213 | 247 | 0.00% | 0.00% | – |
| write.person.create:address | write | all | 50 | 115 | 131 | 140 | 144 | 0.00% | 0.00% | – |
| write.person.create:create | write | all | 50 | 142 | 160 | 169 | 175 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | all | 50 | 139 | 169 | 195 | 216 | 0.00% | 0.00% | – |
| write.person.edit:update | write | all | 50 | 219 | 268 | 312 | 347 | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | all | 50 | 108 | 118 | 146 | 171 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | all | 50 | 121 | 133 | 137 | 140 | 0.00% | 0.00% | – |
| write.task.complete:create | write | all | 47 | 126 | 141 | 146 | 148 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | all | 50 | 97.5 | 106 | 109 | 110 | 0.00% | 0.00% | – |

## 4. Journeys and Web Vitals

| Journey | Count | p50 ms | p95 ms | Max ms |
|---|---|---|---|---|
| people.list | 50 | 619 | 901 | 1012 |
| person.360 | 50 | 724 | 816 | 940 |
| companies.list | 50 | 531 | 655 | 938 |
| company.360 | 50 | 750 | 888 | 1067 |
| deals.pipeline | 50 | 1333 | 1578 | 1762 |
| deals.list | 50 | 902 | 1015 | 1186 |
| dashboard | 50 | 406 | 454 | 466 |
| search.list | 50 | 16.9 s | 18.3 s | 20.0 s |
| search.global | 50 | 461 | 1927 | 2218 |
| write.interaction | 50 | 266 | 380 | 495 |
| write.person.edit | 50 | 363 | 422 | 484 |
| write.deal.stage | 50 | 418 | 464 | 536 |
| write.person.create | 50 | 258 | 289 | 299 |
| write.deal.create | 50 | 134 | 155 | 162 |
| write.task.complete | 50 | 345 | 375 | 377 |
| write.deal.comment | 50 | 338 | 362 | 369 |
| write.tag.assign | 50 | 109 | 119 | 171 |
| heavy.deals.summary | 50 | 660 | 739 | 753 |
| heavy.encrypted.sort | 50 | 13.0 s | 13.6 s | 13.7 s |
| heavy.calendar.month | 50 | 1556 | 1980 | 2391 |
| heavy.deals.map | 50 | 17.2 s | 18.2 s | 18.4 s |
| heavy.bulk.owner | 50 | 104 | 125 | 233 |

Reference: LCP < 2500 ms, INP < 200 ms, CLS < 0.1.

_No data._

## 5. Resources by window

| Metric | Series | Window | Avg | Peak |
|---|---|---|---|---|
| CPU cores | app | run | 0.63 | 0.99 |
| CPU cores | meilisearch | run | 0.14 | 0.27 |
| CPU cores | monitoring (sum) | run | 0.10 | 0.23 |
| CPU cores | postgres | run | 0.48 | 0.71 |
| CPU cores | redis | run | 0.01 | 0.02 |
| CPU cores | tls | run | 0.00 | 0.01 |
| CPU cores | worker | run | 0.13 | 0.37 |
| Working set | app | run | 2.0 GiB | 4.1 GiB |
| Working set | meilisearch | run | 663.7 MiB | 722.4 MiB |
| Working set | monitoring (sum) | run | 1.2 GiB | 1.3 GiB |
| Working set | postgres | run | 2.3 GiB | 2.5 GiB |
| Working set | redis | run | 16.1 MiB | 20.8 MiB |
| Working set | scheduler | run | 5.4 MiB | 5.4 MiB |
| Working set | tls | run | 45.7 MiB | 50.4 MiB |
| Working set | worker | run | 921.2 MiB | 1.6 GiB |
| DB pool used | om-app | run | 0.1 | 2 |
| DB pool used | om-worker | run | 0.2 | 2 |
| DB pool pending | om-app | run | 0 | 0 |
| DB pool pending | om-worker | run | 0 | 0 |
| DB pool wait p95 | om-app | run | 375 ms | 4125 ms |
| DB pool wait p95 | om-worker | run | 1.0 ms | 1.0 ms |
| Event loop utilization | om-app | run | 63.1% | 100.0% |
| Event loop utilization | om-worker | run | 11.7% | 63.9% |
| Event loop delay p99 | om-app | run | 1020 ms | 4484 ms |
| Event loop delay p99 | om-worker | run | 21.3 ms | 23.4 ms |
| V8 heap used | om-app | run | 1.2 GiB | 2.1 GiB |
| V8 heap used | om-worker | run | 377.7 MiB | 700.6 MiB |
| BullMQ active | total | run | 1.4 | 2 |
| Redis memory | total | run | 8.2 MiB | 10.5 MiB |
| Postgres backends | total | run | 11.3 | 30 |
| Postgres cache hit | total | run | 93.9% | 95.7% |
| Disk busy | total | run | 6.9% | 37.7% |
| CPU steal | total | run | 0.0% | 0.0% |
| Server-side p95 (Caddy) | total | run | 2493 ms | 10.0 s ms |

## 6. Database

- Cache hit ratio: 93.93%; temp files: 0 (0 B); deadlocks: 0; lock waits logged: 0; slow statements (> 500 ms) logged: 143
- Connections at capture: active=1 (max_connections 100)

### Top statements by total time

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -955798750865547464 | 29 | 247.5 s | 8534 | 29 | – | `select count(*) as "count" from (select $107 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."dele` |
| 1782381430238645309 | 23 | 233.9 s | 10.2 s | 23 | – | `select count(*) as "count" from (select $117 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."dele` |
| -1487919719801697460 | 29 | 195.0 s | 6724 | 0 | – | `select "b"."id" as "id", "b"."display_name" as "display_name", "b"."description" as "description", "b"."owner_user_id" as "owner_user_id", "b"."created_by_user_` |
| -7892184462973829065 | 23 | 172.3 s | 7491 | 0 | – | `select "b"."id" as "id", "b"."display_name" as "display_name", "b"."description" as "description", "b"."owner_user_id" as "owner_user_id", "b"."created_by_user_` |
| -671810252638409561 | 260 | 29.3 s | 113 | 3696940 | – | `select "c0"."id", "c0"."entity_id" from "customer_addresses" as "c0" where "c0"."latitude" is not null and "c0"."longitude" is not null and "c0"."tenant_id" = $` |
| 7783702588199545481 | 260 | 26.6 s | 102 | 728 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -5380052300774415267 | 208 | 22.1 s | 106 | 21008 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -4256603657432147342 | 180 | 18.5 s | 103 | 37 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -6917138016680690405 | 52 | 17.3 s | 333 | 1951378 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| -6415956729649620497 | 2724 | 16.5 s | 6.1 | 2724 | – | `select count(*) as "count" from "entity_indexes" as "ei" where "ei"."entity_type" = $1 and "ei"."tenant_id" = $2 and "ei"."deleted_at" is null` |

### Top statements by mean time (calls >= 5)

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| 1782381430238645309 | 23 | 233.9 s | 10.2 s | 23 | – | `select count(*) as "count" from (select $117 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."dele` |
| -955798750865547464 | 29 | 247.5 s | 8534 | 29 | – | `select count(*) as "count" from (select $107 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."dele` |
| -7892184462973829065 | 23 | 172.3 s | 7491 | 0 | – | `select "b"."id" as "id", "b"."display_name" as "display_name", "b"."description" as "description", "b"."owner_user_id" as "owner_user_id", "b"."created_by_user_` |
| -1487919719801697460 | 29 | 195.0 s | 6724 | 0 | – | `select "b"."id" as "id", "b"."display_name" as "display_name", "b"."description" as "description", "b"."owner_user_id" as "owner_user_id", "b"."created_by_user_` |
| -4906834316677706238 | 6 | 4963 | 827 | 60 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2, $3) and ("search_tokens"."en` |
| -744275930277322797 | 27 | 10.3 s | 382 | 270 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| -6917138016680690405 | 52 | 17.3 s | 333 | 1951378 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| 7230366356365011178 | 22 | 4433 | 202 | 12863 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| 7523459720432802431 | 9 | 1639 | 182 | 1336 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4, $5, $6, $7, $8) and "field" in ($9, $10, $11, $12, $13, $14, $` |
| -7583346701877529958 | 52 | 8899 | 171 | 1951378 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."primary_email" as "primary_email" from "customer_entit` |

### Plans

<details><summary>auto_explain 26.2 s ms at 2026-11-30 20:04:23.899 UTC</summary>

```
	Query Text: select count(*) as "count" from (select 1 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."deleted_at" is null and "b"."kind" = $3 and exists (select 1 as "one" from (select 1) as "om_count_seed" left join "entity_indexes" as "ei" on "ei"."entity_type" = $4 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $5 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where ((exists (select 1 as "one" from "search_tokens" as "st_0" where "st_0"."entity_type" = $6 and "st_0"."field" = $7 and "st_0"."entity_id" = "b"."id"::text and "st_0"."token_hash" in ($8, $9, $10, $11, $12, $13) and "st_0"."tenant_id" is not distinct from $14 and "st_0"."organization_id" in ($15) group by "st_0"."entity_id", "st_0"."field" having count(distinct "st_0"."token_hash") >= $16) or exists (select 1 as "one" from "search_tokens" as "st_1" where "st_1"."entity_type" = $17 and "st_1"."field" = $18 and "st_1"."entity_id" = "person_profile"."id"::text and "st_1"."token_hash" in ($19, $20, $21, $22, $23, $24) and "st_1"."tenant_id" is not distinct from $25 and "st_1"."organization_id" in ($26) group by "st_1"."entity_id", "st_1"."field" having count(distinct "st_1"."token_hash") >= $27)) or (exists (select 1 as "one" from "search_tokens" as "st_2" where "st_2"."entity_type" = $28 and "st_2"."field" = $29 and "st_2"."entity_id" = "b"."id"::text and "st_2"."token_hash" in ($30, $31, $32, $33, $34, $35) and "st_2"."tenant_id" is not distinct from $36 and "st_2"."organization_id" in ($37) group by "st_2"."entity_id", "st_2"."field" having count(distinct "st_2"."token_hash") >= $38) or exists (select 1 as "one" from "search_tokens" as "st_3" where "st_3"."entity_type" = $39 and "st_3"."field" = $40 and "st_3"."entity_id" = "person_profile"."id"::text and "st_3"."token_hash" in ($41, $42, $43, $44, $45, $46) and "st_3"."tenant_id" is not distinct from $47 and "st_3"."organization_id" in ($48) group by "st_3"."entity_id", "st_3"."field" having count(distinct "st_3"."token_hash") >= $49)) or (exists (select 1 as "one" from "search_tokens" as "st_4" where "st_4"."entity_type" = $50 and "st_4"."field" = $51 and "st_4"."entity_id" = "b"."id"::text and "st_4"."token_hash" in ($52, $53, $54, $55, $56, $57) and "st_4"."tenant_id" is not distinct from $58 and "st_4"."organization_id" in ($59) group by "st_4"."entity_id", "st_4"."field" having count(distinct "st_4"."token_hash") >= $60) or exists (select 1 as "one" from "search_tokens" as "st_5" where "st_5"."entity_type" = $61 and "st_5"."field" = $62 and "st_5"."entity_id" = "person_profile"."id"::text and "st_5"."token_hash" in ($63, $64, $65, $66, $67, $68) and "st_5"."tenant_id" is not distinct from $69 and "st_5"."organization_id" in ($70) group by "st_5"."entity_id", "st_5"."field" having count(distinct "st_5"."token_hash") >= $71)) or (exists (select 1 as "one" from "search_tokens" as "st_6" where "st_6"."entity_type" = $72 and "st_6"."field" = $73 and "st_6"."entity_id" = "b"."id"::text and "st_6"."token_hash" in ($74, $75, $76, $77, $78, $79) and "st_6"."tenant_id" is not distinct from $80 and "st_6"."organization_id" in ($81) group by "st_6"."entity_id", "st_6"."field" having count(distinct "st_6"."token_hash") >= $82) or exists (select 1 as "one" from "search_tokens" as "st_7" where "st_7"."entity_type" = $83 and "st_7"."field" = $84 and "st_7"."entity_id" = "person_profile"."id"::text and "st_7"."token_hash" in ($85, $86, $87, $88, $89, $90) and "st_7"."tenant_id" is not distinct from $91 and "st_7"."organization_id" in ($92) group by "st_7"."entity_id", "st_7"."field" having count(distinct "st_7"."token_hash") >= $93)) or (exists (select 1 as "one" from "search_tokens" as "st_8" where "st_8"."entity_type" = $94 and "st_8"."field" = $95 and "st_8"."entity_id" = "b"."id"::text and "st_8"."token_hash" in ($96, $97, $98, $99, $100, $101) and "st_8"."tenant_id" is not distinct from $102 and "st_8"."organization_id" in ($103) group by "st_8"."entity_id", "st_8"."field" having count(distinct "st_8"."token_hash") >= $104) or exists (select 1 as "one" from "search_tokens" as "st_9" where "st_9"."entity_type" = $105 and "st_9"."field" = $106 and "st_9"."entity_id" = "person_profile"."id"::text and "st_9"."token_hash" in ($107, $108, $109, $110, $111, $112) and "st_9"."tenant_id" is not distinct from $113 and "st_9"."organization_id" in ($114) group by "st_9"."entity_id", "st_9"."field" having count(distinct "st_9"."token_hash") >= $115)))) limit $116) as "om_count_probe"
	Aggregate  (cost=25313082.42..25313082.43 rows=1 width=8) (actual time=26210.865..26210.874 rows=1 loops=1)
	  Buffers: shared hit=4534162 read=380460 written=10
	  I/O Timings: shared read=18141.882 write=0.279
	  ->  Limit  (cost=0.29..25312957.41 rows=10001 width=4) (actual time=26210.821..26210.829 rows=0 loops=1)
	        Buffers: shared hit=4534162 read=380460 written=10
	        I/O Timings: shared read=18141.882 write=0.279
	        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..43050504.01 rows=17009 width=4) (actual time=25347.122..25347.130 rows=0 loops=1)
	              Index Cond: ((organization_id = 'a01cef22-eca5-41c4-9bea-fb0b10db0a8e'::uuid) AND (tenant_id = '1ec49bf2-fe58-4491-b71d-28cecce60893'::uuid) AND (kind = 'person'::text))
	              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
	              Rows Removed by Filter: 37500
	              Buffers: shared hit=4534162 read=380460 written=10
	              I/O Timings: shared read=18141.882 write=0.279
	              SubPlan 11
	                ->  Nested Loop Left Join  (cost=15.00..1265.44 rows=1 width=0) (actual time=0.675..0.675 rows=0 loops=37500)
	                      Buffers: shared hit=4530744 read=380444 written=10
	                      I/O Timings: shared read=18141.175 write=0.279
	                      InitPlan 1
	                        ->  GroupAggregate  (cost=2.81..2.83 rows=1 width=52) (actual time=0.006..0.006 rows=0 loops=37500)
	                              Filter: (count(DISTINCT st_0.token_hash) >= '6'::bigint)
	                              Buffers: shared hit=149996 read=4
	                              I/O Timings: shared read=0.539
	                              ->  Sort  (cost=2.81..2.82 rows=1 width=113) (actual time=0.006..0.006 rows=0 loops=37500)
	                                    Sort Key: st_0.token_hash
	                                    Sort Method: quicksort  Memory: 25kB
	                                    Buffers: shared hit=149996 read=4
	                                    I/O Timings: shared read=0.539
	                                    ->  Index Scan using search_tokens_entity_idx on search_tokens st_0  (cost=0.57..2.80 rows=1 width=113) (actual time=0.005..0.005 rows=0 loops=37500)
	                                          Index Cond: ((entity_type = 'customers:customer_entity'::text) AND (entity_id = (b.id)::text))
	                                          Filter: ((NOT (tenant_id IS DISTINCT FROM '1ec49bf2-fe58-4491-b71d-28cecce60893'::uuid)) AND (field = 'display_name'::text) AND (organization_id = 'a01cef22-eca5-41c4-9bea-fb0b10db0a8e'::uuid) AND (token_hash = ANY ('{0a8962c3e8cee0e67a368656dee7917dbe665135595b13872024c1e8d9f6fe67,4c604a01d0d71ef0b3f8a0512502c6d25fa24ca5bbb0ecad23d7
…(truncated)
```
</details>

<details><summary>auto_explain 11.6 s ms at 2026-11-30 20:05:28.155 UTC</summary>

```
	Query Text: select count(*) as "count" from (select 1 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."deleted_at" is null and "b"."kind" = $3 and exists (select 1 as "one" from (select 1) as "om_count_seed" left join "entity_indexes" as "ei" on "ei"."entity_type" = $4 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $5 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where ((exists (select 1 as "one" from "search_tokens" as "st_0" where "st_0"."entity_type" = $6 and "st_0"."field" = $7 and "st_0"."entity_id" = "b"."id"::text and "st_0"."token_hash" in ($8, $9, $10, $11, $12, $13) and "st_0"."tenant_id" is not distinct from $14 and "st_0"."organization_id" in ($15) group by "st_0"."entity_id", "st_0"."field" having count(distinct "st_0"."token_hash") >= $16) or exists (select 1 as "one" from "search_tokens" as "st_1" where "st_1"."entity_type" = $17 and "st_1"."field" = $18 and "st_1"."entity_id" = "person_profile"."id"::text and "st_1"."token_hash" in ($19, $20, $21, $22, $23, $24) and "st_1"."tenant_id" is not distinct from $25 and "st_1"."organization_id" in ($26) group by "st_1"."entity_id", "st_1"."field" having count(distinct "st_1"."token_hash") >= $27)) or (exists (select 1 as "one" from "search_tokens" as "st_2" where "st_2"."entity_type" = $28 and "st_2"."field" = $29 and "st_2"."entity_id" = "b"."id"::text and "st_2"."token_hash" in ($30, $31, $32, $33, $34, $35) and "st_2"."tenant_id" is not distinct from $36 and "st_2"."organization_id" in ($37) group by "st_2"."entity_id", "st_2"."field" having count(distinct "st_2"."token_hash") >= $38) or exists (select 1 as "one" from "search_tokens" as "st_3" where "st_3"."entity_type" = $39 and "st_3"."field" = $40 and "st_3"."entity_id" = "person_profile"."id"::text and "st_3"."token_hash" in ($41, $42, $43, $44, $45, $46) and "st_3"."tenant_id" is not distinct from $47 and "st_3"."organization_id" in ($48) group by "st_3"."entity_id", "st_3"."field" having count(distinct "st_3"."token_hash") >= $49)) or (exists (select 1 as "one" from "search_tokens" as "st_4" where "st_4"."entity_type" = $50 and "st_4"."field" = $51 and "st_4"."entity_id" = "b"."id"::text and "st_4"."token_hash" in ($52, $53, $54, $55, $56, $57) and "st_4"."tenant_id" is not distinct from $58 and "st_4"."organization_id" in ($59) group by "st_4"."entity_id", "st_4"."field" having count(distinct "st_4"."token_hash") >= $60) or exists (select 1 as "one" from "search_tokens" as "st_5" where "st_5"."entity_type" = $61 and "st_5"."field" = $62 and "st_5"."entity_id" = "person_profile"."id"::text and "st_5"."token_hash" in ($63, $64, $65, $66, $67, $68) and "st_5"."tenant_id" is not distinct from $69 and "st_5"."organization_id" in ($70) group by "st_5"."entity_id", "st_5"."field" having count(distinct "st_5"."token_hash") >= $71)) or (exists (select 1 as "one" from "search_tokens" as "st_6" where "st_6"."entity_type" = $72 and "st_6"."field" = $73 and "st_6"."entity_id" = "b"."id"::text and "st_6"."token_hash" in ($74, $75, $76, $77, $78, $79) and "st_6"."tenant_id" is not distinct from $80 and "st_6"."organization_id" in ($81) group by "st_6"."entity_id", "st_6"."field" having count(distinct "st_6"."token_hash") >= $82) or exists (select 1 as "one" from "search_tokens" as "st_7" where "st_7"."entity_type" = $83 and "st_7"."field" = $84 and "st_7"."entity_id" = "person_profile"."id"::text and "st_7"."token_hash" in ($85, $86, $87, $88, $89, $90) and "st_7"."tenant_id" is not distinct from $91 and "st_7"."organization_id" in ($92) group by "st_7"."entity_id", "st_7"."field" having count(distinct "st_7"."token_hash") >= $93)) or (exists (select 1 as "one" from "search_tokens" as "st_8" where "st_8"."entity_type" = $94 and "st_8"."field" = $95 and "st_8"."entity_id" = "b"."id"::text and "st_8"."token_hash" in ($96, $97, $98, $99, $100, $101) and "st_8"."tenant_id" is not distinct from $102 and "st_8"."organization_id" in ($103) group by "st_8"."entity_id", "st_8"."field" having count(distinct "st_8"."token_hash") >= $104) or exists (select 1 as "one" from "search_tokens" as "st_9" where "st_9"."entity_type" = $105 and "st_9"."field" = $106 and "st_9"."entity_id" = "person_profile"."id"::text and "st_9"."token_hash" in ($107, $108, $109, $110, $111, $112) and "st_9"."tenant_id" is not distinct from $113 and "st_9"."organization_id" in ($114) group by "st_9"."entity_id", "st_9"."field" having count(distinct "st_9"."token_hash") >= $115)))) limit $116) as "om_count_probe"
	Aggregate  (cost=25313432.45..25313432.46 rows=1 width=8) (actual time=11580.514..11580.521 rows=1 loops=1)
	  Buffers: shared hit=4560520 read=316883 dirtied=29 written=1053
	  I/O Timings: shared read=3979.638 write=7.995
	  ->  Limit  (cost=0.29..25313307.43 rows=10001 width=4) (actual time=11580.472..11580.479 rows=0 loops=1)
	        Buffers: shared hit=4560520 read=316883 dirtied=29 written=1053
	        I/O Timings: shared read=3979.638 write=7.995
	        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..43051099.30 rows=17009 width=4) (actual time=10764.368..10764.375 rows=0 loops=1)
	              Index Cond: ((organization_id = 'a01cef22-eca5-41c4-9bea-fb0b10db0a8e'::uuid) AND (tenant_id = '1ec49bf2-fe58-4491-b71d-28cecce60893'::uuid) AND (kind = 'person'::text))
	              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
	              Rows Removed by Filter: 37501
	              Buffers: shared hit=4560520 read=316883 dirtied=29 written=1053
	              I/O Timings: shared read=3979.638 write=7.995
	              SubPlan 11
	                ->  Nested Loop Left Join  (cost=15.02..1265.46 rows=1 width=0) (actual time=0.286..0.286 rows=0 loops=37501)
	                      Buffers: shared hit=4557530 read=316436 dirtied=29 written=1053
	                      I/O Timings: shared read=3978.291 write=7.995
	                      InitPlan 1
	                        ->  GroupAggregate  (cost=2.81..2.83 rows=1 width=52) (actual time=0.006..0.006 rows=0 loops=37501)
	                              Filter: (count(DISTINCT st_0.token_hash) >= '6'::bigint)
	                              Buffers: shared hit=150009 read=23 dirtied=22
	                              I/O Timings: shared read=0.064
	                              ->  Sort  (cost=2.81..2.82 rows=1 width=113) (actual time=0.006..0.006 rows=0 loops=37501)
	                                    Sort Key: st_0.token_hash
	                                    Sort Method: quicksort  Memory: 25kB
	                                    Buffers: shared hit=150009 read=23 dirtied=22
	                                    I/O Timings: shared read=0.064
	                                    ->  Index Scan using search_tokens_entity_idx on search_tokens st_0  (cost=0.57..2.80 rows=1 width=113) (actual time=0.005..0.005 rows=0 loops=37501)
	                                          Index Cond: ((entity_type = 'customers:customer_entity'::text) AND (entity_id = (b.id)::text))
	                                          Filter: ((NOT (tenant_id IS DISTINCT FROM '1ec49bf2-fe58-4491-b71d-28cecce60893'::uuid)) AND (field = 'display_name'::text) AND (organization_id = 'a01cef22-eca5-41c4-9bea-fb0b10db0a8e'::uuid) AND (token_hash = ANY ('{3aec2d2306c02daa9ca3741e9c2260c0db6f137a09527
…(truncated)
```
</details>

<details><summary>auto_explain 10.4 s ms at 2026-11-30 20:15:16.698 UTC</summary>

```
	Query Text: select count(*) as "count" from (select 1 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."deleted_at" is null and "b"."kind" = $3 and exists (select 1 as "one" from (select 1) as "om_count_seed" left join "entity_indexes" as "ei" on "ei"."entity_type" = $4 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $5 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where ((exists (select 1 as "one" from "search_tokens" as "st_0" where "st_0"."entity_type" = $6 and "st_0"."field" = $7 and "st_0"."entity_id" = "b"."id"::text and "st_0"."token_hash" in ($8, $9, $10, $11, $12, $13) and "st_0"."tenant_id" is not distinct from $14 and "st_0"."organization_id" in ($15) group by "st_0"."entity_id", "st_0"."field" having count(distinct "st_0"."token_hash") >= $16) or exists (select 1 as "one" from "search_tokens" as "st_1" where "st_1"."entity_type" = $17 and "st_1"."field" = $18 and "st_1"."entity_id" = "person_profile"."id"::text and "st_1"."token_hash" in ($19, $20, $21, $22, $23, $24) and "st_1"."tenant_id" is not distinct from $25 and "st_1"."organization_id" in ($26) group by "st_1"."entity_id", "st_1"."field" having count(distinct "st_1"."token_hash") >= $27)) or (exists (select 1 as "one" from "search_tokens" as "st_2" where "st_2"."entity_type" = $28 and "st_2"."field" = $29 and "st_2"."entity_id" = "b"."id"::text and "st_2"."token_hash" in ($30, $31, $32, $33, $34, $35) and "st_2"."tenant_id" is not distinct from $36 and "st_2"."organization_id" in ($37) group by "st_2"."entity_id", "st_2"."field" having count(distinct "st_2"."token_hash") >= $38) or exists (select 1 as "one" from "search_tokens" as "st_3" where "st_3"."entity_type" = $39 and "st_3"."field" = $40 and "st_3"."entity_id" = "person_profile"."id"::text and "st_3"."token_hash" in ($41, $42, $43, $44, $45, $46) and "st_3"."tenant_id" is not distinct from $47 and "st_3"."organization_id" in ($48) group by "st_3"."entity_id", "st_3"."field" having count(distinct "st_3"."token_hash") >= $49)) or (exists (select 1 as "one" from "search_tokens" as "st_4" where "st_4"."entity_type" = $50 and "st_4"."field" = $51 and "st_4"."entity_id" = "b"."id"::text and "st_4"."token_hash" in ($52, $53, $54, $55, $56, $57) and "st_4"."tenant_id" is not distinct from $58 and "st_4"."organization_id" in ($59) group by "st_4"."entity_id", "st_4"."field" having count(distinct "st_4"."token_hash") >= $60) or exists (select 1 as "one" from "search_tokens" as "st_5" where "st_5"."entity_type" = $61 and "st_5"."field" = $62 and "st_5"."entity_id" = "person_profile"."id"::text and "st_5"."token_hash" in ($63, $64, $65, $66, $67, $68) and "st_5"."tenant_id" is not distinct from $69 and "st_5"."organization_id" in ($70) group by "st_5"."entity_id", "st_5"."field" having count(distinct "st_5"."token_hash") >= $71)) or (exists (select 1 as "one" from "search_tokens" as "st_6" where "st_6"."entity_type" = $72 and "st_6"."field" = $73 and "st_6"."entity_id" = "b"."id"::text and "st_6"."token_hash" in ($74, $75, $76, $77, $78, $79) and "st_6"."tenant_id" is not distinct from $80 and "st_6"."organization_id" in ($81) group by "st_6"."entity_id", "st_6"."field" having count(distinct "st_6"."token_hash") >= $82) or exists (select 1 as "one" from "search_tokens" as "st_7" where "st_7"."entity_type" = $83 and "st_7"."field" = $84 and "st_7"."entity_id" = "person_profile"."id"::text and "st_7"."token_hash" in ($85, $86, $87, $88, $89, $90) and "st_7"."tenant_id" is not distinct from $91 and "st_7"."organization_id" in ($92) group by "st_7"."entity_id", "st_7"."field" having count(distinct "st_7"."token_hash") >= $93)) or (exists (select 1 as "one" from "search_tokens" as "st_8" where "st_8"."entity_type" = $94 and "st_8"."field" = $95 and "st_8"."entity_id" = "b"."id"::text and "st_8"."token_hash" in ($96, $97, $98, $99, $100, $101) and "st_8"."tenant_id" is not distinct from $102 and "st_8"."organization_id" in ($103) group by "st_8"."entity_id", "st_8"."field" having count(distinct "st_8"."token_hash") >= $104) or exists (select 1 as "one" from "search_tokens" as "st_9" where "st_9"."entity_type" = $105 and "st_9"."field" = $106 and "st_9"."entity_id" = "person_profile"."id"::text and "st_9"."token_hash" in ($107, $108, $109, $110, $111, $112) and "st_9"."tenant_id" is not distinct from $113 and "st_9"."organization_id" in ($114) group by "st_9"."entity_id", "st_9"."field" having count(distinct "st_9"."token_hash") >= $115)))) limit $116) as "om_count_probe"
	Aggregate  (cost=25377437.90..25377437.91 rows=1 width=8) (actual time=10423.171..10423.178 rows=1 loops=1)
	  Buffers: shared hit=4443213 read=323656 dirtied=26 written=1666
	  I/O Timings: shared read=3303.675 write=9.303
	  ->  Limit  (cost=0.29..25377312.89 rows=10001 width=4) (actual time=10423.133..10423.140 rows=0 loops=1)
	        Buffers: shared hit=4443213 read=323656 dirtied=26 written=1666
	        I/O Timings: shared read=3303.675 write=9.303
	        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..43182792.60 rows=17018 width=4) (actual time=9639.995..9640.001 rows=0 loops=1)
	              Index Cond: ((organization_id = 'a01cef22-eca5-41c4-9bea-fb0b10db0a8e'::uuid) AND (tenant_id = '1ec49bf2-fe58-4491-b71d-28cecce60893'::uuid) AND (kind = 'person'::text))
	              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
	              Rows Removed by Filter: 37511
	              Buffers: shared hit=4443213 read=323656 dirtied=26 written=1666
	              I/O Timings: shared read=3303.675 write=9.303
	              SubPlan 11
	                ->  Nested Loop Left Join  (cost=15.15..1268.66 rows=1 width=0) (actual time=0.256..0.256 rows=0 loops=37511)
	                      Buffers: shared hit=4439926 read=323487 dirtied=26 written=1666
	                      I/O Timings: shared read=3298.406 write=9.303
	                      InitPlan 1
	                        ->  GroupAggregate  (cost=2.81..2.83 rows=1 width=52) (actual time=0.005..0.005 rows=0 loops=37511)
	                              Filter: (count(DISTINCT st_0.token_hash) >= '6'::bigint)
	                              Buffers: shared hit=150087 read=120 dirtied=13
	                              I/O Timings: shared read=3.995
	                              ->  Sort  (cost=2.81..2.82 rows=1 width=113) (actual time=0.005..0.005 rows=0 loops=37511)
	                                    Sort Key: st_0.token_hash
	                                    Sort Method: quicksort  Memory: 25kB
	                                    Buffers: shared hit=150087 read=120 dirtied=13
	                                    I/O Timings: shared read=3.995
	                                    ->  Index Scan using search_tokens_entity_idx on search_tokens st_0  (cost=0.57..2.80 rows=1 width=113) (actual time=0.005..0.005 rows=0 loops=37511)
	                                          Index Cond: ((entity_type = 'customers:customer_entity'::text) AND (entity_id = (b.id)::text))
	                                          Filter: ((NOT (tenant_id IS DISTINCT FROM '1ec49bf2-fe58-4491-b71d-28cecce60893'::uuid)) AND (field = 'display_name'::text) AND (organization_id = 'a01cef22-eca5-41c4-9bea-fb0b10db0a8e'::uuid) AND (token_hash = ANY ('{bf6d4e43f780d5137284bad3061596a6bf79e908997d6
…(truncated)
```
</details>

<details><summary>generic plan for queryid -955798750865547464</summary>

```
Aggregate  (cost=47861.78..47861.79 rows=1 width=8)
  ->  Limit  (cost=0.29..47859.86 rows=153 width=32)
        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..478283.23 rows=1529 width=32)
              Index Cond: ((organization_id = $1) AND (tenant_id = $2) AND (kind = $3))
              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
              SubPlan 11
                ->  Nested Loop Left Join  (cost=75.19..155.95 rows=1 width=0)
                      InitPlan 1
                        ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                              Filter: (count(DISTINCT st_0.token_hash) >= $15)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_0  (cost=0.56..14.80 rows=1 width=113)
                                    Index Cond: ((entity_type = $6) AND (field = $7) AND (token_hash = ANY (ARRAY[$8, $9, $10, $11, $12])) AND (organization_id = $14))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $13)) AND (entity_id = (b.id)::text))
                      InitPlan 3
                        ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                              Filter: (count(DISTINCT st_2.token_hash) >= $35)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_2  (cost=0.56..14.80 rows=1 width=113)
                                    Index Cond: ((entity_type = $26) AND (field = $27) AND (token_hash = ANY (ARRAY[$28, $29, $30, $31, $32])) AND (organization_id = $34))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $33)) AND (entity_id = (b.id)::text))
                      InitPlan 5
                        ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                              Filter: (count(DISTINCT st_4.token_hash) >= $55)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_4  (cost=0.56..14.80 rows=1 width=113)
                                    Index Cond: ((entity_type = $46) AND (field = $47) AND (token_hash = ANY (ARRAY[$48, $49, $50, $51, $52])) AND (organization_id = $54))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $53)) AND (entity_id = (b.id)::text))
                      InitPlan 7
                        ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                              Filter: (count(DISTINCT st_6.token_hash) >= $75)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_6  (cost=0.56..14.80 rows=1 width=113)
                                    Index Cond: ((entity_type = $66) AND (field = $67) AND (token_hash = ANY (ARRAY[$68, $69, $70, $71, $72])) AND (organization_id = $74))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $73)) AND (entity_id = (b.id)::text))
                      InitPlan 9
                        ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                              Filter: (count(DISTINCT st_8.token_hash) >= $95)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_8  (cost=0.56..14.80 rows=1 width=113)
                                    Index Cond: ((entity_type = $86) AND (field = $87) AND (token_hash = ANY (ARRAY[$88, $89, $90, $91, $92])) AND (organization_id = $94))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $93)) AND (entity_id = (b.id)::text))
                      ->  Nested Loop Left Join  (cost=0.71..79.24 rows=1 width=16)
                            Filter: ((InitPlan 1).col1 OR EXISTS(SubPlan 2) OR (InitPlan 3).col1 OR EXISTS(SubPlan 4) OR (InitPlan 5).col1 OR EXISTS(SubPlan 6) OR (InitPlan 7).col1 OR EXISTS(SubPlan 8) OR (InitPlan 9).col1 OR EXISTS(SubPlan 10))
                            ->  Nested Loop Left Join  (cost=0.42..2.67 rows=1 width=0)
                                  ->  Result  (cost=0.00..0.01 rows=1 width=0)
                                  ->  Index Scan using entity_indexes_type_entity_org_coalesced_unique on entity_indexes ei  (cost=0.42..2.65 rows=1 width=0)
                                        Index Cond: ((entity_type = $4) AND (entity_id = (b.id)::text))
                                        Filter: ((organization_id IS NOT NULL) AND (tenant_id IS NOT NULL) AND (deleted_at IS NULL) AND (organization_id = b.organization_id) AND (tenant_id = b.tenant_id))
                            ->  Index Scan using idx_customer_people_entity_id on customer_people person_profile  (cost=0.29..2.51 rows=1 width=16)
                                  Index Cond: (entity_id = b.id)
                            SubPlan 2
                              ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                    Filter: (count(DISTINCT st_1.token_hash) >= $25)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_1  (cost=0.56..14.80 rows=1 width=113)
                                          Index Cond: ((entity_type = $16) AND (field = $17) AND (token_hash = ANY (ARRAY[$18, $19, $20, $21, $22])) AND (organization_id = $24))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $23)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 4
                              ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                    Filter: (count(DISTINCT st_3.token_hash) >= $45)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_3  (cost=0.56..14.80 rows=1 width=113)
                                          Index Cond: ((entity_type = $36) AND (field = $37) AND (token_hash = ANY (ARRAY[$38, $39, $40, $41, $42])) AND (organization_id = $44))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $43)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 6
                              ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                    Filter: (count(DISTINCT st_5.token_hash) >= $65)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_5  (cost=0.56..14.80 rows=1 width=113)
                                          Index Cond: ((entity_type = $56) AND (field = $57) AND (token_hash = ANY (ARRAY[$58, $59, $60, $61, $62])) AND (organization_id = $64))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $63)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 8
                              ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                    Filter: (count(DISTINCT st_7.token_hash) >= $85)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_7  (cost=0.56..14.80 rows=1 width=113)
                                          Index Cond: ((entity_type = $76) AND (field = $77) AND (token_hash = ANY (ARRAY[$78, $79, $80, $81, $82])) AND (organization_id = $84))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $83)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 10
                              ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                    Filter: (count(DISTINCT st_9.token_hash) >= $105)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_9  (cost=0.56..14.80 rows=1 width=113)
                                          Index Cond: ((entity_type = $96) AND (field = $97) AND (token_hash = ANY (ARRAY[$98, $99, $100, $101, $102])) AND (organization_id = $104))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $103)) AND (entity_id = (person_profile.id)::text))
                      ->  Index Scan using entity_indexes_type_entity_org_coalesced_unique on entity_indexes ei_person_profile  (cost=0.42..2.65 rows=1 width=37)
                            Index Cond: ((entity_type = $5) AND (entity_id = (person_profile.id)::text))
                            Filter: ((organization_id IS NOT NULL) AND (tenant_id IS NOT NULL) AND (deleted_at IS NULL) AND (organization_id = b.organization_id) AND (tenant_id = b.tenant_id))
```
</details>

<details><summary>generic plan for queryid 1782381430238645309</summary>

```
Aggregate  (cost=56233.65..56233.66 rows=1 width=8)
  ->  Limit  (cost=0.29..56231.73 rows=153 width=32)
        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..561947.20 rows=1529 width=32)
              Index Cond: ((organization_id = $1) AND (tenant_id = $2) AND (kind = $3))
              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
              SubPlan 11
                ->  Nested Loop Left Join  (cost=88.87..183.30 rows=1 width=0)
                      InitPlan 1
                        ->  GroupAggregate  (cost=0.56..17.55 rows=1 width=80)
                              Filter: (count(DISTINCT st_0.token_hash) >= $16)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_0  (cost=0.56..17.53 rows=1 width=113)
                                    Index Cond: ((entity_type = $6) AND (field = $7) AND (token_hash = ANY (ARRAY[$8, $9, $10, $11, $12, $13])) AND (organization_id = $15))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $14)) AND (entity_id = (b.id)::text))
                      InitPlan 3
                        ->  GroupAggregate  (cost=0.56..17.55 rows=1 width=80)
                              Filter: (count(DISTINCT st_2.token_hash) >= $38)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_2  (cost=0.56..17.53 rows=1 width=113)
                                    Index Cond: ((entity_type = $28) AND (field = $29) AND (token_hash = ANY (ARRAY[$30, $31, $32, $33, $34, $35])) AND (organization_id = $37))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $36)) AND (entity_id = (b.id)::text))
                      InitPlan 5
                        ->  GroupAggregate  (cost=0.56..17.55 rows=1 width=80)
                              Filter: (count(DISTINCT st_4.token_hash) >= $60)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_4  (cost=0.56..17.53 rows=1 width=113)
                                    Index Cond: ((entity_type = $50) AND (field = $51) AND (token_hash = ANY (ARRAY[$52, $53, $54, $55, $56, $57])) AND (organization_id = $59))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $58)) AND (entity_id = (b.id)::text))
                      InitPlan 7
                        ->  GroupAggregate  (cost=0.56..17.55 rows=1 width=80)
                              Filter: (count(DISTINCT st_6.token_hash) >= $82)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_6  (cost=0.56..17.53 rows=1 width=113)
                                    Index Cond: ((entity_type = $72) AND (field = $73) AND (token_hash = ANY (ARRAY[$74, $75, $76, $77, $78, $79])) AND (organization_id = $81))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $80)) AND (entity_id = (b.id)::text))
                      InitPlan 9
                        ->  GroupAggregate  (cost=0.56..17.55 rows=1 width=80)
                              Filter: (count(DISTINCT st_8.token_hash) >= $104)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_8  (cost=0.56..17.53 rows=1 width=113)
                                    Index Cond: ((entity_type = $94) AND (field = $95) AND (token_hash = ANY (ARRAY[$96, $97, $98, $99, $100, $101])) AND (organization_id = $103))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $102)) AND (entity_id = (b.id)::text))
                      ->  Nested Loop Left Join  (cost=0.71..92.91 rows=1 width=16)
                            Filter: ((InitPlan 1).col1 OR EXISTS(SubPlan 2) OR (InitPlan 3).col1 OR EXISTS(SubPlan 4) OR (InitPlan 5).col1 OR EXISTS(SubPlan 6) OR (InitPlan 7).col1 OR EXISTS(SubPlan 8) OR (InitPlan 9).col1 OR EXISTS(SubPlan 10))
                            ->  Nested Loop Left Join  (cost=0.42..2.67 rows=1 width=0)
                                  ->  Result  (cost=0.00..0.01 rows=1 width=0)
                                  ->  Index Scan using entity_indexes_type_entity_org_coalesced_unique on entity_indexes ei  (cost=0.42..2.65 rows=1 width=0)
                                        Index Cond: ((entity_type = $4) AND (entity_id = (b.id)::text))
                                        Filter: ((organization_id IS NOT NULL) AND (tenant_id IS NOT NULL) AND (deleted_at IS NULL) AND (organization_id = b.organization_id) AND (tenant_id = b.tenant_id))
                            ->  Index Scan using idx_customer_people_entity_id on customer_people person_profile  (cost=0.29..2.51 rows=1 width=16)
                                  Index Cond: (entity_id = b.id)
                            SubPlan 2
                              ->  GroupAggregate  (cost=0.56..17.55 rows=1 width=80)
                                    Filter: (count(DISTINCT st_1.token_hash) >= $27)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_1  (cost=0.56..17.53 rows=1 width=113)
                                          Index Cond: ((entity_type = $17) AND (field = $18) AND (token_hash = ANY (ARRAY[$19, $20, $21, $22, $23, $24])) AND (organization_id = $26))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $25)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 4
                              ->  GroupAggregate  (cost=0.56..17.55 rows=1 width=80)
                                    Filter: (count(DISTINCT st_3.token_hash) >= $49)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_3  (cost=0.56..17.53 rows=1 width=113)
                                          Index Cond: ((entity_type = $39) AND (field = $40) AND (token_hash = ANY (ARRAY[$41, $42, $43, $44, $45, $46])) AND (organization_id = $48))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $47)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 6
                              ->  GroupAggregate  (cost=0.56..17.55 rows=1 width=80)
                                    Filter: (count(DISTINCT st_5.token_hash) >= $71)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_5  (cost=0.56..17.53 rows=1 width=113)
                                          Index Cond: ((entity_type = $61) AND (field = $62) AND (token_hash = ANY (ARRAY[$63, $64, $65, $66, $67, $68])) AND (organization_id = $70))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $69)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 8
                              ->  GroupAggregate  (cost=0.56..17.55 rows=1 width=80)
                                    Filter: (count(DISTINCT st_7.token_hash) >= $93)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_7  (cost=0.56..17.53 rows=1 width=113)
                                          Index Cond: ((entity_type = $83) AND (field = $84) AND (token_hash = ANY (ARRAY[$85, $86, $87, $88, $89, $90])) AND (organization_id = $92))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $91)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 10
                              ->  GroupAggregate  (cost=0.56..17.55 rows=1 width=80)
                                    Filter: (count(DISTINCT st_9.token_hash) >= $115)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_9  (cost=0.56..17.53 rows=1 width=113)
                                          Index Cond: ((entity_type = $105) AND (field = $106) AND (token_hash = ANY (ARRAY[$107, $108, $109, $110, $111, $112])) AND (organization_id = $114))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $113)) AND (entity_id = (person_profile.id)::text))
                      ->  Index Scan using entity_indexes_type_entity_org_coalesced_unique on entity_indexes ei_person_profile  (cost=0.42..2.65 rows=1 width=37)
                            Index Cond: ((entity_type = $5) AND (entity_id = (person_profile.id)::text))
                            Filter: ((organization_id IS NOT NULL) AND (tenant_id IS NOT NULL) AND (deleted_at IS NULL) AND (organization_id = b.organization_id) AND (tenant_id = b.tenant_id))
```
</details>

<details><summary>generic plan for queryid -1487919719801697460</summary>

```
Limit  (cost=7228.88..7229.65 rows=306 width=743)
  ->  Sort  (cost=7228.12..7235.76 rows=3056 width=743)
        Sort Key: b.id
        ->  Hash Left Join  (cost=2812.02..7051.22 rows=3056 width=743)
              Hash Cond: ((person_profile.id)::text = ei_person_profile.entity_id)
              ->  Hash Left Join  (cost=2044.25..6172.61 rows=3056 width=1535)
                    Hash Cond: ((b.id)::text = ei.entity_id)
                    ->  Hash Right Join  (cost=1276.48..5385.68 rows=3056 width=663)
                          Hash Cond: (person_profile.entity_id = b.id)
                          Filter: (EXISTS(SubPlan 1) OR EXISTS(SubPlan 2) OR EXISTS(SubPlan 3) OR EXISTS(SubPlan 4) OR EXISTS(SubPlan 5) OR EXISTS(SubPlan 6) OR EXISTS(SubPlan 7) OR EXISTS(SubPlan 8) OR EXISTS(SubPlan 9) OR EXISTS(SubPlan 10))
                          ->  Seq Scan on customer_people person_profile  (cost=0.00..3852.74 rows=41274 width=32)
                          ->  Hash  (cost=1238.24..1238.24 rows=3059 width=647)
                                ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..1238.24 rows=3059 width=647)
                                      Index Cond: ((organization_id = $15) AND (tenant_id = $16) AND (kind = $17))
                                      Filter: (deleted_at IS NULL)
                          SubPlan 1
                            ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                  Filter: (count(DISTINCT st_10.token_hash) >= $27)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_10  (cost=0.56..14.80 rows=1 width=113)
                                        Index Cond: ((entity_type = $18) AND (field = $19) AND (token_hash = ANY (ARRAY[$20, $21, $22, $23, $24])) AND (organization_id = $26))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $25)) AND (entity_id = (b.id)::text))
                          SubPlan 2
                            ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                  Filter: (count(DISTINCT st_11.token_hash) >= $37)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_11  (cost=0.56..14.80 rows=1 width=113)
                                        Index Cond: ((entity_type = $28) AND (field = $29) AND (token_hash = ANY (ARRAY[$30, $31, $32, $33, $34])) AND (organization_id = $36))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $35)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 3
                            ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                  Filter: (count(DISTINCT st_12.token_hash) >= $47)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_12  (cost=0.56..14.80 rows=1 width=113)
                                        Index Cond: ((entity_type = $38) AND (field = $39) AND (token_hash = ANY (ARRAY[$40, $41, $42, $43, $44])) AND (organization_id = $46))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $45)) AND (entity_id = (b.id)::text))
                          SubPlan 4
                            ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                  Filter: (count(DISTINCT st_13.token_hash) >= $57)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_13  (cost=0.56..14.80 rows=1 width=113)
                                        Index Cond: ((entity_type = $48) AND (field = $49) AND (token_hash = ANY (ARRAY[$50, $51, $52, $53, $54])) AND (organization_id = $56))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $55)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 5
                            ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                  Filter: (count(DISTINCT st_14.token_hash) >= $67)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_14  (cost=0.56..14.80 rows=1 width=113)
                                        Index Cond: ((entity_type = $58) AND (field = $59) AND (token_hash = ANY (ARRAY[$60, $61, $62, $63, $64])) AND (organization_id = $66))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $65)) AND (entity_id = (b.id)::text))
                          SubPlan 6
                            ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                  Filter: (count(DISTINCT st_15.token_hash) >= $77)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_15  (cost=0.56..14.80 rows=1 width=113)
                                        Index Cond: ((entity_type = $68) AND (field = $69) AND (token_hash = ANY (ARRAY[$70, $71, $72, $73, $74])) AND (organization_id = $76))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $75)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 7
                            ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                  Filter: (count(DISTINCT st_16.token_hash) >= $87)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_16  (cost=0.56..14.80 rows=1 width=113)
                                        Index Cond: ((entity_type = $78) AND (field = $79) AND (token_hash = ANY (ARRAY[$80, $81, $82, $83, $84])) AND (organization_id = $86))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $85)) AND (entity_id = (b.id)::text))
                          SubPlan 8
                            ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                  Filter: (count(DISTINCT st_17.token_hash) >= $97)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_17  (cost=0.56..14.80 rows=1 width=113)
                                        Index Cond: ((entity_type = $88) AND (field = $89) AND (token_hash = ANY (ARRAY[$90, $91, $92, $93, $94])) AND (organization_id = $96))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $95)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 9
                            ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                  Filter: (count(DISTINCT st_18.token_hash) >= $107)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_18  (cost=0.56..14.80 rows=1 width=113)
                                        Index Cond: ((entity_type = $98) AND (field = $99) AND (token_hash = ANY (ARRAY[$100, $101, $102, $103, $104])) AND (organization_id = $106))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $105)) AND (entity_id = (b.id)::text))
                          SubPlan 10
                            ->  GroupAggregate  (cost=0.56..14.81 rows=1 width=80)
                                  Filter: (count(DISTINCT st_19.token_hash) >= $117)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_19  (cost=0.56..14.80 rows=1 width=113)
                                        Index Cond: ((entity_type = $108) AND (field = $109) AND (token_hash = ANY (ARRAY[$110, $111, $112, $113, $114])) AND (organization_id = $116))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $115)) AND (entity_id = (person_profile.id)::text))
                    ->  Hash  (cost=763.91..763.91 rows=309 width=941)
                          ->  Bitmap Heap Scan on entity_indexes ei  (cost=424.58..763.91 rows=309 width=941)
                                Recheck Cond: ((entity_type = $13) AND (tenant_id IS NOT NULL) AND (tenant_id = $16) AND (organization_id IS NOT NULL) AND (organization_id = $15))
                                Filter: (deleted_at IS NULL)
                                ->  BitmapAnd  (cost=424.58..424.58 rows=309 width=0)
                                      ->  Bitmap Index Scan on entity_indexes_type_tenant_idx  (cost=0.00..18.37 rows=1260 width=0)
                                            Index Cond: ((entity_type = $13) AND (tenant_id IS NOT NULL) AND (tenant_id = $16))
                                      ->  Bitmap Index Scan on entity_indexes_org_idx  (cost=0.00..405.81 rows=35821 width=0)
                                            Index Cond: ((organization_id IS NOT NULL) AND (organization_id = $15))
              ->  Hash  (cost=763.91..763.91 rows=309 width=941)
                    ->  Bitmap Heap Scan on entity_indexes ei_person_profile  (cost=424.58..763.91 rows=309 width=941)
                          Recheck Cond: ((entity_type = $14) AND (tenant_id IS NOT NULL) AND (tenant_id = $16) AND (organization_id IS NOT NULL) AND (organization_id = $15))
                          Filter: (deleted_at IS NULL)
                          ->  BitmapAnd  (cost=424.58..424.58 rows=309 width=0)
                                ->  Bitmap Index Scan on entity_indexes_type_tenant_idx  (cost=0.00..18.37 rows=1260 width=0)
                                      Index Cond: ((entity_type = $14) AND (tenant_id IS NOT NULL) AND (tenant_id = $16))
                                ->  Bitmap Index Scan on entity_indexes_org_idx  (cost=0.00..405.81 rows=35821 width=0)
                                      Index Cond: ((organization_id IS NOT NULL) AND (organization_id = $15))
```
</details>

### Lock waits

_No data._

## 7. Findings

Draft from the round analysis of `r1` and `r2` (tier S, 1 VU, same snapshot, app `c6b7e7f81c`). Values are `r1` / `r2`. "Mechanism" marked *inferred* is not proven by a profile or an experiment. Issues filed on 2026-12-01: [#11365](https://github.com/open-mercato/open-mercato/issues/11365) (finding 1) and [#11369](https://github.com/open-mercato/open-mercato/issues/11369) (finding 2); none for finding 3.

### 1. P1: `deals/map` fails and dominates request time, with a single user

- **Evidence:**
  - Page requests: p50 13.2 s / 12.9 s, p95 14.3 s / 14.0 s.
  - HTTP 500 on 16 / 17 of 250 measured page requests (17 / 17 of 260 with warmup), logged as `DriverException: timeout exceeded when trying to connect`.
  - 49% of all measured request time in both runs.
  - Each page request returns 14,219 geocoded addresses from Postgres (3,696,940 rows over 260 calls; mean query time 113 ms / 105 ms).
  - App during the run: event loop utilization peak 100%, event loop delay p99 peak 4.5 s / 4.3 s, CPU peak about 1 core, DB pool wait p95 peak 4.1 s / 2.1 s.
- **Code:** `packages/core/src/modules/customers/api/deals/map/route.ts:266` loads every located address of the tenant, and `:283` builds `$in` lists over all located entity ids, before paging. `packages/core/src/modules/customers/backend/customers/deals/map/components/DealsMapView.tsx:379` requests pages 2-5 in parallel, which the k6 journey mirrors.
- **Mechanism (inferred):** each page request hydrates the whole located set on the single Node main thread. Four concurrent requests block the event loop long enough for new database connections to time out. Pool exhaustion has not been ruled out.
- **Related:** the failed smoke run (`../2026-11-30-S-smoke-smoke`) had shell and list 503s overlapping map requests at 2 VUs. No 503 occurred in either baseline.
- **Recommendation:** resolve located deals in SQL (join or `EXISTS` on addresses with coordinates) and fetch and decrypt only the page's rows.

### 2. P2: a people search with no match takes about 16 s

- **Evidence:**
  - `search.list:noHit`: p50 16.0 s / 16.7 s, p95 17.6 s / 18.1 s over 50 samples; 14% of all measured request time.
  - Two statements per request, a count and a list, over 52 calls each: count mean 8.5-10.2 s, list mean 6.7-7.6 s.
  - Slowest captured count (early in the run): 26.2 s / 24.6 s.
  - The plan scans all 37,500 people and runs correlated `search_tokens` subqueries per row, returning 0 rows.
- **Code:** `packages/core/src/modules/customers/api/people/route.ts:188` applies an `$ilike` `$or` over five fields when the token lookup (`:139`) finds nothing. The query engine turns it into `EXISTS` subqueries (`packages/core/src/modules/query_index/lib/engine.ts:2043`).
- **Mechanism (inferred):** the fallback searches tokenized fields again, row by row, after the indexed lookup has already returned nothing.
- **Recommendation:** return an empty result when the token lookup is available and finds nothing, or bound the fallback. Check which fields only the fallback covers first.

### 3. P2: sorting by an encrypted column reads the whole match set

- **Evidence (p50):**

  | Sort | `r1` | `r2` |
  |---|---|---|
  | `people.name` | 5.1 s | 4.9 s |
  | `people.primaryEmail` | 4.8 s | 4.8 s |
  | `deals.title` | 3.0 s | 3.2 s |
  | `companies.name` | 121 ms | 116 ms |

  - The candidate queries return about 37,500 people or 24,800 deals per call.
  - Why `companies.name` is so much faster was not investigated.
- **Code:** `packages/core/src/modules/query_index/lib/engine.ts:1588` (candidate scan, decrypt, in-memory sort); `packages/shared/src/lib/query/encrypted-sort.ts:39` (no cap unless `OM_ENCRYPTED_SORT_MAX_ROWS` is set).
- **Recommendation:** a deterministic sort key, or a default cap for list views.

### Not findings at 1 VU

- Deal summary, stuck and needs-attention: p95 675-808 ms. The roughly 5 s seen in smoke happened under concurrency.
- Postgres: 0 deadlocks, 0 lock waits logged, 0 temp files; CPU peak under 0.8 core. CPU steal 0%.

### Run validity

- `r1` against `r2`: 107 of 111 tags are within 10% at p50. Outside: `search.list:unique` 176 to 212 ms, `search.list:common` 253 to 286 ms, `heavy.calendar.month:page` 295 to 334 ms, `deals.pipeline:dictionary.currency` 180 to 151 ms. The Phase 5 criterion is therefore not strictly met. See `../2026-11-30-S-baseline-r1-vs-r2.md`.
- "Network was noisy": `r1` had a real spike before the run (RTT p95 179 ms; 74 ms after). `r2` was steady (77 ms and 76 ms) and is flagged only because `perf/scripts/report.mjs:70` treats any p95 above 50 ms as noisy, which this path (about 70 ms) always exceeds.
- Generator: laptop on Wi-Fi through a Tailscale exit node, a deviation from the README (wired, no VPN).
- The smoke gate (0 unexpected errors) failed before these runs.

## 8. Limitations of this run

- Protocol VUs do not hold SSE connections (core k6 has no EventSource); only browser VUs do, so SSE fan-out is under-represented.
- App runtime metrics (pool, event loop, heap) are exported by the OTLP metric reader every 60 s (the telemetry package builds the reader without an interval), so short spikes are averaged. The pool gauges are point samples at export time and can read 0 while the pool is saturated in between; use `DB pool wait p95`, `Postgres backends` and app `timeout exceeded when trying to connect` errors for pool saturation.
- Seeded records have no action_logs history; the changelog tab is sparse for them.
- The generator reaches the SUT over the internet (RTT p50 76.1 ms before the run): every k6 sample includes that path and its jitter. Runs are comparable only from the same generator location and connection.
