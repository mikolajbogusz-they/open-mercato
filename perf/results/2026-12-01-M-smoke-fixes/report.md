# Perf report: 2026-12-01-M-smoke-fixes

## 1. Environment

| Item | Value |
|---|---|
| Run | 2026-12-01-M-smoke-fixes |
| Scenario / profile | smoke / smoke |
| Tier / dataset | M (anchor 2026-12-01, age 0 d, snapshot M-47fc68d2-202612011313) |
| Git SHA | dd4ef26bde8819a22deb49edd79f4883ce529b2f |
| Image | sha256:4417c2c1835bc2b70d7f3eb8fe2a4b304f8911135fb256c4ed236fd857a3f1ec |
| Migration head | 37868d0c05f7dd75 (latest Migration20261127212933_customers) |
| Env hash | 11266ab24421085f218aa3c8be05c237821987e0c195a38460881ca1735641a2 |
| Notable overrides | OM_INIT_SUPERADMIN_EMAIL=superadmin@perf.local, TENANT_DATA_ENCRYPTION=true, ENABLE_CRUD_API_CACHE=true, NODE_ENV=production, RATE_LIMIT_LOGIN_IP_POINTS=10000, TELEMETRY_SAMPLING_RATIO=0.01, DB_POOL_MAX=20, DB_POOL_MIN=2, NODE_OPTIONS=--max-old-space-size=4096, WORKER_DB_POOL_MAX=8, WORKER_NODE_OPTIONS=--max-old-space-size=2048, REDIS_MAXMEMORY=1gb, PG_MAX_CONNECTIONS=100, PG_SHARED_BUFFERS=2GB, PG_EFFECTIVE_CACHE_SIZE=6GB, PG_WORK_MEM=32MB, PG_MAINTENANCE_WORK_MEM=512MB |
| Hardware | vps-8c16g nproc=8 memBytes=16361058304 disk_sda=ssd kernel=Linux 7.0.0-44-generic dockerCpus=8 dockerMemBytes=16361058304 |
| Generator | laptop-kris-home-wifi-tsexit, RTT p50 74.34 ms / p95 161.03 ms before the run, p50 72.27 ms / p95 77.07 ms after |
| k6 | k6 v1.8.2 (commit/682f083071, go1.26.4, linux/arm64) |
| Window | 2026-12-01T14:25:29.990Z → 2026-12-01T14:30:33.169Z |
| Modules | 77 static (10 env-gated not counted) |

## 2. Summary

- Saturation point: not reached in this run
- Worst endpoints by p95: `heavy.encrypted.sort:people.name` 11.3 s, `heavy.encrypted.sort:people.primaryEmail` 10.6 s, `heavy.calendar.month:page` 10.5 s
- Error budget: 791 requests, 0.00% errors, 0.00% optimistic-lock conflicts
- Server-side p95 at the proxy (Caddy, excludes the generator network): run 5031 ms avg / 10.0 s ms peak; step smoke 5031 ms avg / 10.0 s ms peak
- Generator is remote (RTT p50 74.34 ms): k6 latencies include the network path; compare rounds on the server-side p95 above.
- **Network was noisy:** RTT p95 161.03 ms before the run; RTT p95 77.07 ms after the run. Treat k6 latencies of this run as unreliable; re-run if the server-side p95 does not explain the result.
- Previous comparable run: `2026-12-01-M-smoke-smoke`; 18 tags regressed by more than 10% at p95 (see `perf/bin/perf compare`)

## 3. Latency per tag

Reference lines (non-failing): read p95 < 500 ms, errors < 1.00%. Warmup excluded. Source: k6 CSV output.

### Load steps

| Step | VUs | Requests | Req/s | Read p95 ms | Errors | Started |
|---|---|---|---|---|---|---|
| smoke | 3 | 791 | 2.6 | 1176 | 0.00% | 2026-12-01T14:25:31.000Z |

### All measured steps

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | read | all | 5 | 196 | 250 | 256 | 258 | 0.00% | 0.00% | – |
| companies.list:definitions | read | all | 5 | 136 | 232 | 235 | 235 | 0.00% | 0.00% | – |
| companies.list:dictionary.lifecycle-stages | read | all | 5 | 214 | 312 | 328 | 333 | 0.00% | 0.00% | – |
| companies.list:dictionary.sources | read | all | 5 | 193 | 309 | 328 | 333 | 0.00% | 0.00% | – |
| companies.list:dictionary.statuses | read | all | 5 | 191 | 307 | 327 | 333 | 0.00% | 0.00% | – |
| companies.list:list | read | all | 10 | 246 | 2836 | 4431 | 4830 | 0.00% | 0.00% | over ref |
| companies.list:perspectives | read | all | 5 | 173 | 236 | 245 | 247 | 0.00% | 0.00% | – |
| company.360:counts | read | all | 5 | 124 | 188 | 194 | 196 | 0.00% | 0.00% | – |
| company.360:detail | read | all | 5 | 342 | 486 | 493 | 495 | 0.00% | 0.00% | – |
| company.360:dictionary.lifecycle-stages | read | all | 5 | 155 | 264 | 280 | 284 | 0.00% | 0.00% | – |
| company.360:dictionary.sources | read | all | 5 | 177 | 226 | 235 | 237 | 0.00% | 0.00% | – |
| company.360:dictionary.statuses | read | all | 5 | 155 | 217 | 226 | 229 | 0.00% | 0.00% | – |
| company.360:people | read | all | 5 | 224 | 309 | 318 | 320 | 0.00% | 0.00% | – |
| company.360:planned | read | all | 5 | 158 | 270 | 285 | 289 | 0.00% | 0.00% | – |
| company.360:roles | read | all | 5 | 170 | 281 | 293 | 296 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | all | 5 | 214 | 256 | 262 | 263 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | all | 5 | 188 | 241 | 250 | 252 | 0.00% | 0.00% | – |
| company.360:tab.customer_accounts | read | all | 5 | 117 | 149 | 156 | 157 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | all | 5 | 226 | 282 | 293 | 295 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | all | 5 | 337 | 390 | 391 | 391 | 0.00% | 0.00% | – |
| company.360:tab.eudr | read | all | 5 | 118 | 168 | 178 | 180 | 0.00% | 0.00% | – |
| company.360:tab.files | read | all | 5 | 187 | 230 | 238 | 240 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | all | 5 | 208 | 298 | 312 | 316 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | all | 5 | 127 | 184 | 193 | 195 | 0.00% | 0.00% | – |
| company.360:timeline | read | all | 5 | 189 | 260 | 266 | 268 | 0.00% | 0.00% | – |
| company.360:timeline.page | read | all | 1 | 102 | 102 | 102 | 102 | 0.00% | 0.00% | – |
| dashboard:layout | read | all | 4 | 160 | 199 | 202 | 203 | 0.00% | 0.00% | – |
| dashboard:widget.customer-todos | read | all | 4 | 252 | 436 | 458 | 463 | 0.00% | 0.00% | – |
| dashboard:widget.new-customers | read | all | 4 | 201 | 212 | 212 | 212 | 0.00% | 0.00% | – |
| dashboard:widget.new-deals | read | all | 4 | 176 | 203 | 206 | 207 | 0.00% | 0.00% | – |
| dashboard:widget.next-interactions | read | all | 4 | 191 | 215 | 215 | 215 | 0.00% | 0.00% | – |
| deal.detail:comments | read | all | 4 | 239 | 299 | 307 | 309 | 0.00% | 0.00% | – |
| deal.detail:companies | read | all | 4 | 188 | 238 | 242 | 243 | 0.00% | 0.00% | – |
| deal.detail:detail | read | all | 4 | 409 | 454 | 458 | 459 | 0.00% | 0.00% | – |
| deal.detail:interactions | read | all | 4 | 96.1 | 103 | 103 | 103 | 0.00% | 0.00% | – |
| deal.detail:people | read | all | 4 | 186 | 237 | 242 | 243 | 0.00% | 0.00% | – |
| deal.detail:planned | read | all | 4 | 339 | 352 | 352 | 353 | 0.00% | 0.00% | – |
| deals.list:definitions | read | all | 4 | 166 | 175 | 176 | 176 | 0.00% | 0.00% | – |
| deals.list:list | read | all | 8 | 441 | 516 | 519 | 519 | 0.00% | 0.00% | over ref |
| deals.list:perspectives | read | all | 4 | 168 | 187 | 189 | 189 | 0.00% | 0.00% | – |
| deals.list:pipelines | read | all | 4 | 156 | 174 | 176 | 176 | 0.00% | 0.00% | – |
| deals.list:sort.asc | read | all | 1 | 6569 | 6569 | 6569 | 6569 | 0.00% | 0.00% | over ref |
| deals.list:sort.desc | read | all | 1 | 6600 | 6600 | 6600 | 6600 | 0.00% | 0.00% | over ref |
| deals.list:sortField.asc | read | all | 1 | 6149 | 6149 | 6149 | 6149 | 0.00% | 0.00% | over ref |
| deals.list:sortField.desc | read | all | 1 | 6052 | 6052 | 6052 | 6052 | 0.00% | 0.00% | over ref |
| deals.list:summary | read | all | 4 | 910 | 930 | 931 | 932 | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | all | 4 | 128 | 208 | 220 | 223 | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | all | 4 | 2272 | 4558 | 4606 | 4618 | 0.00% | 0.00% | over ref |
| deals.pipeline:dictionary.currency | read | all | 4 | 219 | 294 | 297 | 298 | 0.00% | 0.00% | – |
| deals.pipeline:lane | read | all | 32 | 277 | 390 | 390 | 390 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | all | 4 | 121 | 139 | 141 | 141 | 0.00% | 0.00% | – |
| deals.pipeline:stages | read | all | 4 | 108 | 191 | 202 | 205 | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.100 | heavy | all | 4 | 143 | 297 | 315 | 320 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | all | 20 | 6065 | 10.5 s | 10.8 s | 10.9 s | 0.00% | 0.00% | – |
| heavy.deals.map:page | heavy | all | 20 | 949 | 1065 | 1121 | 1136 | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | all | 4 | 869 | 912 | 913 | 913 | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | all | 4 | 901 | 907 | 907 | 907 | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | all | 4 | 959 | 997 | 1001 | 1002 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | all | 4 | 2000 | 4128 | 4176 | 4188 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | all | 4 | 6224 | 6291 | 6298 | 6299 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | all | 4 | 10.9 s | 11.3 s | 11.3 s | 11.3 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | all | 4 | 10.2 s | 10.6 s | 10.6 s | 10.6 s | 0.00% | 0.00% | – |
| login:features | auth | all | 2 | 1177 | 1187 | 1188 | 1188 | 0.00% | 0.00% | – |
| login:login | auth | all | 5 | 720 | 1081 | 1149 | 1166 | 0.00% | 0.00% | – |
| people.list:assignable.staff | read | all | 5 | 282 | 346 | 357 | 360 | 0.00% | 0.00% | – |
| people.list:definitions | read | all | 5 | 155 | 279 | 300 | 305 | 0.00% | 0.00% | – |
| people.list:dictionary.lifecycle-stages | read | all | 5 | 271 | 363 | 374 | 377 | 0.00% | 0.00% | – |
| people.list:dictionary.sources | read | all | 5 | 266 | 301 | 307 | 309 | 0.00% | 0.00% | – |
| people.list:dictionary.statuses | read | all | 5 | 223 | 300 | 307 | 309 | 0.00% | 0.00% | – |
| people.list:list | read | all | 10 | 318 | 474 | 490 | 494 | 0.00% | 0.00% | – |
| people.list:perspectives | read | all | 5 | 244 | 322 | 335 | 339 | 0.00% | 0.00% | – |
| person.360:counts | read | all | 5 | 128 | 4627 | 5525 | 5749 | 0.00% | 0.00% | over ref |
| person.360:detail | read | all | 5 | 328 | 4954 | 5872 | 6102 | 0.00% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | all | 5 | 178 | 229 | 237 | 239 | 0.00% | 0.00% | – |
| person.360:dictionary.sources | read | all | 5 | 175 | 235 | 241 | 243 | 0.00% | 0.00% | – |
| person.360:dictionary.statuses | read | all | 5 | 163 | 262 | 280 | 285 | 0.00% | 0.00% | – |
| person.360:planned | read | all | 5 | 184 | 4722 | 5625 | 5851 | 0.00% | 0.00% | over ref |
| person.360:roles | read | all | 5 | 175 | 238 | 244 | 245 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | all | 5 | 204 | 334 | 346 | 350 | 0.00% | 0.00% | – |
| person.360:tab.changelog | read | all | 5 | 217 | 234 | 235 | 236 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | all | 5 | 208 | 309 | 320 | 322 | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | all | 5 | 109 | 187 | 198 | 200 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | all | 5 | 132 | 239 | 255 | 259 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | all | 5 | 352 | 582 | 623 | 633 | 0.00% | 0.00% | over ref |
| person.360:tab.files | read | all | 5 | 168 | 214 | 217 | 218 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | all | 5 | 213 | 247 | 253 | 254 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | all | 5 | 127 | 221 | 234 | 237 | 0.00% | 0.00% | – |
| person.360:timeline | read | all | 5 | 166 | 4633 | 5526 | 5749 | 0.00% | 0.00% | over ref |
| search.global:query | read | all | 4 | 1063 | 1987 | 2106 | 2136 | 0.00% | 0.00% | over ref |
| search.list:common | read | all | 4 | 2262 | 3408 | 3536 | 3568 | 0.00% | 0.00% | over ref |
| search.list:noHit | read | all | 4 | 113 | 130 | 132 | 132 | 0.00% | 0.00% | – |
| search.list:prefix | read | all | 4 | 1844 | 1956 | 1969 | 1972 | 0.00% | 0.00% | over ref |
| search.list:unique | read | all | 4 | 225 | 902 | 993 | 1016 | 0.00% | 0.00% | over ref |
| shell:ai.actions | shell | all | 36 | 127 | 249 | 262 | 262 | 0.00% | 0.00% | – |
| shell:feature.check | shell | all | 36 | 147 | 3844 | 4293 | 4307 | 0.00% | 0.00% | – |
| shell:messages.unread | shell | all | 36 | 159 | 3860 | 4321 | 4324 | 0.00% | 0.00% | – |
| shell:notifications | shell | all | 36 | 202 | 3895 | 4333 | 4359 | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | all | 36 | 198 | 3904 | 4344 | 4359 | 0.00% | 0.00% | – |
| shell:organization.switcher | shell | all | 36 | 186 | 3838 | 4279 | 4298 | 0.00% | 0.00% | – |
| shell:progress.active | shell | all | 36 | 205 | 3904 | 4344 | 4359 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | all | 4 | 124 | 132 | 133 | 133 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | all | 4 | 305 | 333 | 336 | 337 | 0.00% | 0.00% | – |
| write.deal.create:create | write | all | 4 | 148 | 161 | 161 | 161 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | all | 4 | 281 | 292 | 293 | 293 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | all | 4 | 175 | 184 | 185 | 186 | 0.00% | 0.00% | – |
| write.interaction:create | write | all | 4 | 172 | 445 | 484 | 493 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | all | 4 | 102 | 113 | 114 | 114 | 0.00% | 0.00% | – |
| write.person.create:address | write | all | 4 | 143 | 158 | 158 | 158 | 0.00% | 0.00% | – |
| write.person.create:create | write | all | 4 | 160 | 166 | 167 | 167 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | all | 4 | 142 | 154 | 155 | 156 | 0.00% | 0.00% | – |
| write.person.edit:update | write | all | 4 | 248 | 309 | 317 | 320 | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | all | 4 | 114 | 213 | 227 | 230 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | all | 4 | 135 | 142 | 143 | 144 | 0.00% | 0.00% | – |
| write.task.complete:create | write | all | 4 | 138 | 145 | 146 | 146 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | all | 4 | 92.7 | 95.1 | 95.4 | 95.5 | 0.00% | 0.00% | – |

## 4. Journeys and Web Vitals

| Journey | Count | p50 ms | p95 ms | Max ms |
|---|---|---|---|---|
| person.360 | 5 | 914 | 5828 | 7054 |
| companies.list | 5 | 737 | 7788 | 9529 |
| company.360 | 5 | 903 | 4436 | 5280 |
| people.list | 5 | 871 | 1047 | 1059 |
| deals.list | 4 | 2162 | 4735 | 5079 |
| deals.pipeline | 4 | 3813 | 6218 | 6270 |
| dashboard | 4 | 458 | 683 | 718 |
| search.global | 4 | 1065 | 1988 | 2137 |
| write.interaction | 4 | 277 | 553 | 600 |
| search.list | 4 | 4893 | 5734 | 5756 |
| write.person.edit | 4 | 394 | 461 | 472 |
| write.deal.stage | 4 | 459 | 473 | 474 |
| write.person.create | 4 | 305 | 326 | 326 |
| write.deal.create | 4 | 150 | 162 | 163 |
| write.task.complete | 4 | 373 | 377 | 377 |
| write.deal.comment | 4 | 431 | 469 | 475 |
| write.tag.assign | 4 | 115 | 215 | 232 |
| heavy.deals.summary | 4 | 963 | 999 | 1004 |
| heavy.encrypted.sort | 4 | 28.7 s | 32.0 s | 32.3 s |
| heavy.calendar.month | 4 | 28.2 s | 31.1 s | 31.6 s |
| heavy.bulk.owner | 4 | 146 | 299 | 322 |
| heavy.deals.map | 4 | 1716 | 1876 | 1896 |

Reference: LCP < 2500 ms, INP < 200 ms, CLS < 0.1.

_No data._

## 5. Resources by window

| Metric | Series | Window | Avg | Peak |
|---|---|---|---|---|
| CPU cores | app | run | 0.62 | 0.83 |
| CPU cores | meilisearch | run | 0.13 | 0.26 |
| CPU cores | monitoring (sum) | run | 0.11 | 0.19 |
| CPU cores | postgres | run | 0.29 | 0.38 |
| CPU cores | redis | run | 0.01 | 0.02 |
| CPU cores | tls | run | 0.00 | 0.01 |
| CPU cores | worker | run | 0.18 | 0.37 |
| Working set | app | run | 2.1 GiB | 2.9 GiB |
| Working set | meilisearch | run | 747.0 MiB | 1.2 GiB |
| Working set | monitoring (sum) | run | 938.5 MiB | 959.2 MiB |
| Working set | postgres | run | 2.2 GiB | 2.5 GiB |
| Working set | redis | run | 12.1 MiB | 12.9 MiB |
| Working set | scheduler | run | 2.8 MiB | 4.1 MiB |
| Working set | tls | run | 25.2 MiB | 27.0 MiB |
| Working set | worker | run | 721.2 MiB | 1.1 GiB |
| DB pool used | om-app | run | 0.3 | 1 |
| DB pool used | om-worker | run | 0 | 0 |
| DB pool pending | om-app | run | 0 | 0 |
| DB pool pending | om-worker | run | 0 | 0 |
| DB pool wait p95 | om-app | run | 101 ms | 198 ms |
| DB pool wait p95 | om-worker | run | 1.0 ms | 1.0 ms |
| Event loop utilization | om-app | run | 82.4% | 96.5% |
| Event loop utilization | om-worker | run | 0.7% | 0.7% |
| Event loop delay p99 | om-app | run | 4117 ms | 9227 ms |
| Event loop delay p99 | om-worker | run | 20.8 ms | 21.2 ms |
| V8 heap used | om-app | run | 1.6 GiB | 1.9 GiB |
| V8 heap used | om-worker | run | 468.0 MiB | 514.6 MiB |
| BullMQ active | total | run | 1.5 | 2 |
| Redis memory | total | run | 7.0 MiB | 8.1 MiB |
| Postgres backends | total | run | 13.7 | 25 |
| Postgres cache hit | total | run | 95.0% | 99.9% |
| Disk busy | total | run | 7.5% | 10.2% |
| CPU steal | total | run | 0.0% | 0.0% |
| Server-side p95 (Caddy) | total | run | 5031 ms | 10.0 s ms |

## 6. Database

- Cache hit ratio: 95.16%; temp files: 0 (0 B); deadlocks: 0; lock waits logged: 0; slow statements (> 500 ms) logged: 17
- Connections at capture: active=1 (max_connections 100)

### Top statements by total time

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| 8176153706851281212 | 4 | 6733 | 1683 | 11667 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| 7230366356365011178 | 3 | 6711 | 2237 | 4605 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| 7783702588199545481 | 24 | 3913 | 163 | 78 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -6415956729649620497 | 602 | 3540 | 5.9 | 602 | – | `select count(*) as "count" from "entity_indexes" as "ei" where "ei"."entity_type" = $1 and "ei"."tenant_id" = $2 and "ei"."deleted_at" is null` |
| -5380052300774415267 | 16 | 2943 | 184 | 1616 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -744275930277322797 | 2 | 2485 | 1242 | 20 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| -7650150044181167314 | 20 | 2429 | 121 | 617200 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |
| -4256603657432147342 | 15 | 2290 | 153 | 2 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -6917138016680690405 | 4 | 2013 | 503 | 300010 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| 7523459720432802431 | 1 | 1618 | 1618 | 283 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4, $5, $6, $7, $8) and "field" in ($9, $10, $11, $12, $13, $14, $` |

### Top statements by mean time (calls >= 5)

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -285006527626508308 | 8 | 1535 | 192 | 398154 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."title" as "title" from "customer_deals" as "b" left jo` |
| -5380052300774415267 | 16 | 2943 | 184 | 1616 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| 7783702588199545481 | 24 | 3913 | 163 | 78 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -4256603657432147342 | 15 | 2290 | 153 | 2 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -7650150044181167314 | 20 | 2429 | 121 | 617200 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |
| -6146900364914925725 | 20 | 1351 | 67.5 | 2000 | – | `select "b"."id" as "id", "b"."organization_id" as "organization_id", "b"."title" as "title", "b"."status" as "status", "b"."pipeline_id" as "pipeline_id", "b"."` |
| -1181091310666066486 | 8 | 514 | 64.3 | 36542 | – | `SELECT pipeline_stage AS stage, UPPER(COALESCE(value_currency, $1)) AS currency, COALESCE(SUM(value_amount), $2) AS total, COUNT(*) AS count, owner_user_id FROM` |
| -4963962845502370987 | 16 | 997 | 62.3 | 264725 | – | `select "deal_id", max("transitioned_at") as "last_transition" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "dele` |
| -6809823859587492790 | 16 | 969 | 60.6 | 796324 | – | `select distinct "deal_id" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "deleted_at" is null` |
| 5079341100942079392 | 5 | 260 | 52.0 | 14 | – | `select "c0".*, "e1"."id" as "e1__id", "e1"."organization_id" as "e1__organization_id", "e1"."tenant_id" as "e1__tenant_id", "e1"."kind" as "e1__kind", "e1"."dis` |

### Plans

<details><summary>auto_explain 3303 ms at 2026-12-01 14:28:33.132 UTC</summary>

```
	Query Text: select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23) and tenant_id is not distinct from $24 and "organization_id" = $25 group by "entity_id" having count(distinct token_hash) >= $26
	GroupAggregate  (cost=6374.74..6474.94 rows=1619 width=37) (actual time=3292.579..3302.876 rows=430 loops=1)
	  Group Key: entity_id
	  Filter: (count(DISTINCT token_hash) >= '3'::bigint)
	  Rows Removed by Filter: 7044
	  Buffers: shared hit=16755 read=28888
	  I/O Timings: shared read=3142.038
	  ->  Sort  (cost=6374.74..6387.90 rows=5267 width=102) (actual time=3292.545..3295.767 rows=45387 loops=1)
	        Sort Key: entity_id, token_hash
	        Sort Method: quicksort  Memory: 6855kB
	        Buffers: shared hit=16755 read=28888
	        I/O Timings: shared read=3142.038
	        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..6049.16 rows=5267 width=102) (actual time=1.364..3249.847 rows=45387 loops=1)
	              Index Cond: ((entity_type = 'customers:customer_person_profile'::text) AND (field = ANY ('{search_text,display_name,primary_email,primary_phone,status,lifecycle_stage,source,first_name,last_name,preferred_name,job_title,department,seniority,timezone,linked_in_url,twitter_url,cf:buying_role,cf:preferred_pronouns,cf:newsletter_opt_in}'::text[])) AND (token_hash = ANY ('{663fe9d615bd268ecf2d5d99cbd5ba382f828f5ffebd1acad62642ea4b60e5eb,0d45f5fd462b8c70bffb10021ac1bcff3f58f29b1faf7568595095427d42812c,c4bc5921686b0edcfd0e44082ef908cee0f10feee8dc72b6e3f3038b91dfef1a}'::text[])) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid))
	              Filter: (NOT (tenant_id IS DISTINCT FROM 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	              Buffers: shared hit=16752 read=28888
	              I/O Timings: shared read=3142.038
```
</details>

<details><summary>auto_explain 2149 ms at 2026-12-01 14:26:14.142 UTC</summary>

```
	Query Text: select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22) and tenant_id is not distinct from $23 and "organization_id" = $24 group by "entity_id" having count(distinct token_hash) >= $25
	GroupAggregate  (cost=4242.19..4310.09 rows=1108 width=37) (actual time=2144.100..2148.838 rows=743 loops=1)
	  Group Key: entity_id
	  Filter: (count(DISTINCT token_hash) >= '2'::bigint)
	  Rows Removed by Filter: 2904
	  Buffers: shared hit=9120 read=17390
	  I/O Timings: shared read=2074.306
	  ->  Sort  (cost=4242.19..4250.97 rows=3511 width=102) (actual time=2144.072..2145.642 rows=26336 loops=1)
	        Sort Key: entity_id, token_hash
	        Sort Method: quicksort  Memory: 3855kB
	        Buffers: shared hit=9120 read=17390
	        I/O Timings: shared read=2074.306
	        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..4035.44 rows=3511 width=102) (actual time=1.315..2119.510 rows=26336 loops=1)
	              Index Cond: ((entity_type = 'customers:customer_person_profile'::text) AND (field = ANY ('{search_text,display_name,primary_email,primary_phone,status,lifecycle_stage,source,first_name,last_name,preferred_name,job_title,department,seniority,timezone,linked_in_url,twitter_url,cf:buying_role,cf:preferred_pronouns,cf:newsletter_opt_in}'::text[])) AND (token_hash = ANY ('{4c75ea444d4c645ae142ec0fc4159b01d5973c9d7d6c4e97602137a3791f6873,aea086e52f27de633b15f2f000923376c4840c5443ac10bebcc1a85033e89e63}'::text[])) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid))
	              Filter: (NOT (tenant_id IS DISTINCT FROM 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	              Buffers: shared hit=9117 read=17390
	              I/O Timings: shared read=2074.306
```
</details>

<details><summary>auto_explain 1940 ms at 2026-12-01 14:29:36.971 UTC</summary>

```
	Query Text: select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity_type" in ($3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307, $308) or ("search_tokens"."entity_type" not in ($309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633) and exists (select 1 from "custom_entities_storage" as om_search_source where om_search_source.entity_type = "search_tokens"."entity_type" and om_search_source.entity_id = ("search_tokens"."entity_id")::text and om_search_source.tenant_id = $634 and om_search_source.organization_id is not distinct from "search_tokens"."organization_id"))) and "tenant_id" = $635 and "entity_type" not in ($636, $637, $638, $639, $640, $641, $642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654) and "organization_id" in ($655) and "entity_type" in ($656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666, $667, $668, $669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719) group by "entity_type", "entity_id", "organization_id" having count(distinct token_hash) >= $720 order by count(distinct token_hash) desc limit $721
	Limit  (cost=22057.75..22057.78 rows=10 width=99) (actual time=1940.160..1940.167 rows=10 loops=1)
	  Buffers: shared hit=17235 read=15869
	  I/O Timings: shared read=1815.800
	  ->  Sort  (cost=22057.75..22062.51 rows=1902 width=99) (actual time=1940.158..1940.161 rows=10 loops=1)
	        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
	        Sort Method: top-N heapsort  Memory: 26kB
	        Buffers: shared hit=17235 read=15869
	        I/O Timings: shared read=1815.800
	        ->  GroupAggregate  (cost=21873.60..22016.65 rows=1902 width=99) (actual time=1931.502..1939.443 rows=5389 loops=1)
	              Group Key: search_tokens.entity_type, search_tokens.entity_id
	              Filter: (count(DISTINCT search_tokens.token_hash) >= '1'::bigint)
	              Buffers: shared hit=17232 read=15869
	              I/O Timings: shared read=1815.800
	              ->  Sort  (cost=21873.60..21887.94 rows=5738 width=148) (actual time=1931.480..1933.459 rows=36178 loops=1)
	                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
	                    Sort Method: quicksort  Memory: 7418kB
	                    Buffers: shared hit=17232 read=15869
	                    I/O Timings: shared read=1815.800
	                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=2.35..21515.37 rows=5738 width=148) (actual time=0.320..1892.694 rows=36178 loops=1)
	                          Index Cond: ((tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (token_hash = ANY ('{19f2e5dee846cbd7accca80c83f769d456eab4aca0908fb37b5b3fe3e16f96b5,90f0528c6435cc197997a13bf5b8e5f8ba0b8db20f9a55cfbc9172d959fdf616}'::text[])))
	                          Filter: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (entity_type <> ALL ('{auth:password_reset,auth:session,auth:user_role,customer_accounts:customer_user_email_verification,customer_accounts:customer_user_password_reset,customer_accounts:customer_user_role,customer_accounts:customer_user_session,customers:customer_deal_company_link,customers:customer_deal_person_link,directory:tenant,example:example_item,forms:form_access_audit,forms:form_attachment,forms:form_submission_actor,forms:form_submission_revision,forms:forms_encryption_key,messages:message_access_token,messages:message_object,messages:message_recipient}'::text[])) AND (entity_type = ANY ('{customers:customer_person_profile,customers:customer_company_profile,customers:customer_comment,customers:customer_deal,customers:customer_activity,customers:customer_todo_link,attachments:attachment_document_section,catalog:catalog_product,catalog:catalog_product_variant,catalog:catalog_product_category,catalog:catalog_offer,catalog:catalog_product_tag,catalog:catalog_price_kind,catalog:catalog_product_unit_conversion,catalog:catalog_option_schema_template,sales:sales_channel,sales:sales_order,sales:sales_quote,sales:sales_order_line,sales:sales_qu
…(truncated)
```
</details>

<details><summary>generic plan for queryid 8176153706851281212</summary>

```
GroupAggregate  (cost=205.68..206.34 rows=11 width=37)
  Group Key: entity_id
  Filter: (count(DISTINCT token_hash) >= $25)
  ->  Sort  (cost=205.68..205.76 rows=33 width=102)
        Sort Key: entity_id, token_hash
        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..204.84 rows=33 width=102)
              Index Cond: ((entity_type = $1) AND (field = ANY (ARRAY[$4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22])) AND (token_hash = ANY (ARRAY[$2, $3])) AND (organization_id = $24))
              Filter: (NOT (tenant_id IS DISTINCT FROM $23))
```
</details>

<details><summary>generic plan for queryid 7230366356365011178</summary>

```
GroupAggregate  (cost=307.63..308.61 rows=16 width=37)
  Group Key: entity_id
  Filter: (count(DISTINCT token_hash) >= $26)
  ->  Sort  (cost=307.63..307.75 rows=49 width=102)
        Sort Key: entity_id, token_hash
        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..306.25 rows=49 width=102)
              Index Cond: ((entity_type = $1) AND (field = ANY (ARRAY[$5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23])) AND (token_hash = ANY (ARRAY[$2, $3, $4])) AND (organization_id = $25))
              Filter: (NOT (tenant_id IS DISTINCT FROM $24))
```
</details>

<details><summary>generic plan for queryid 7783702588199545481</summary>

```
Finalize GroupAggregate  (cost=31282.23..31282.53 rows=3 width=24)
  Group Key: deal_id
  ->  Gather Merge  (cost=31282.23..31282.49 rows=2 width=24)
        Workers Planned: 1
        ->  Partial GroupAggregate  (cost=30282.22..30282.25 rows=2 width=24)
              Group Key: deal_id
              ->  Sort  (cost=30282.22..30282.22 rows=2 width=16)
                    Sort Key: deal_id
                    ->  Parallel Index Scan using customer_interactions_type_idx on customer_interactions  (cost=0.43..30282.21 rows=2 width=16)
                          Index Cond: ((tenant_id = $22) AND (organization_id = $21))
                          Filter: ((deleted_at IS NULL) AND (status <> ALL (ARRAY[$23, $24, $25])) AND (deal_id = ANY (ARRAY[$1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20])))
```
</details>

### Lock waits

_No data._

## 7. Findings

Preview build `dd4ef26bde`: `c6b7e7f81c` plus the non-merge commits of [#11439](https://github.com/open-mercato/open-mercato/pull/11439) at `6c9ace73b3` (deals map, includes the #10584 commits) and [#11434](https://github.com/open-mercato/open-mercato/pull/11434) at `c20850234f` (no-match list search), cherry-picked. Neither PR was merged when the runs were made. The commit `dd4ef26bde` exists only on the tester's laptop and the SUT.

The smoke gate **passed**: 0 errors in 791 requests, no failed checks. Sample counts are small; findings are in `../2026-12-01-M-baseline-fixes-r1/report.md`.

## 8. Limitations of this run

- Protocol VUs do not hold SSE connections (core k6 has no EventSource); only browser VUs do, so SSE fan-out is under-represented.
- App runtime metrics (pool, event loop, heap) are exported by the OTLP metric reader every 60 s (the telemetry package builds the reader without an interval), so short spikes are averaged. The pool gauges are point samples at export time and can read 0 while the pool is saturated in between; use `DB pool wait p95`, `Postgres backends` and app `timeout exceeded when trying to connect` errors for pool saturation.
- Seeded records have no action_logs history; the changelog tab is sparse for them.
- The generator reaches the SUT over the internet (RTT p50 74.34 ms before the run): every k6 sample includes that path and its jitter. Runs are comparable only from the same generator location and connection.
