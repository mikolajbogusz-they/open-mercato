# Perf report: 2026-12-01-M-smoke-main-smoke

## 1. Environment

| Item | Value |
|---|---|
| Run | 2026-12-01-M-smoke-main-smoke |
| Scenario / profile | smoke / smoke |
| Tier / dataset | M (anchor 2026-12-01, age 0 d, snapshot M-47fc68d2-202612011313) |
| Git SHA | e485d91c7ae7e07c7c9b691e1c00d30acb790918 |
| Image | sha256:64cf172388b7df29745ff8013bbe6b88601b8744474c55d7d0ede324b131a208 |
| Migration head | 37868d0c05f7dd75 (latest Migration20261127212933_customers) |
| Env hash | 11266ab24421085f218aa3c8be05c237821987e0c195a38460881ca1735641a2 |
| Notable overrides | OM_INIT_SUPERADMIN_EMAIL=superadmin@perf.local, TENANT_DATA_ENCRYPTION=true, ENABLE_CRUD_API_CACHE=true, NODE_ENV=production, RATE_LIMIT_LOGIN_IP_POINTS=10000, TELEMETRY_SAMPLING_RATIO=0.01, DB_POOL_MAX=20, DB_POOL_MIN=2, NODE_OPTIONS=--max-old-space-size=4096, WORKER_DB_POOL_MAX=8, WORKER_NODE_OPTIONS=--max-old-space-size=2048, REDIS_MAXMEMORY=1gb, PG_MAX_CONNECTIONS=100, PG_SHARED_BUFFERS=2GB, PG_EFFECTIVE_CACHE_SIZE=6GB, PG_WORK_MEM=32MB, PG_MAINTENANCE_WORK_MEM=512MB |
| Hardware | vps-8c16g nproc=8 memBytes=16361058304 disk_sda=ssd kernel=Linux 7.0.0-44-generic dockerCpus=8 dockerMemBytes=16361058304 |
| Generator | laptop-kris-home-wifi-tsexit, RTT p50 73.91 ms / p95 95.05 ms before the run, p50 69.17 ms / p95 75.3 ms after |
| k6 | k6 v1.8.2 (commit/682f083071, go1.26.4, linux/arm64) |
| Window | 2026-12-01T21:41:03.858Z → 2026-12-01T21:46:04.903Z |
| Modules | 77 static (10 env-gated not counted) |

## 2. Summary

- Saturation point: not reached in this run
- Worst endpoints by p95: `heavy.encrypted.sort:people.primaryEmail` 11.0 s, `heavy.encrypted.sort:people.name` 10.8 s, `heavy.calendar.month:page` 10.5 s
- Error budget: 790 requests, 0.00% errors, 0.00% optimistic-lock conflicts
- Server-side p95 at the proxy (Caddy, excludes the generator network): run 3834 ms avg / 10.0 s ms peak; step smoke 3575 ms avg / 10.0 s ms peak
- Generator is remote (RTT p50 73.91 ms): k6 latencies include the network path; compare rounds on the server-side p95 above.
- **Network was noisy:** RTT p95 95.05 ms before the run; RTT p95 75.3 ms after the run. Treat k6 latencies of this run as unreliable; re-run if the server-side p95 does not explain the result.
- Previous comparable run: `2026-12-01-M-smoke-fixes`; 43 tags regressed by more than 10% at p95 (see `perf/bin/perf compare`)

## 3. Latency per tag

Reference lines (non-failing): read p95 < 500 ms, errors < 1.00%. Warmup excluded. Source: k6 CSV output.

### Load steps

| Step | VUs | Requests | Req/s | Read p95 ms | Errors | Started |
|---|---|---|---|---|---|---|
| smoke | 3 | 790 | 2.7 | 884 | 0.00% | 2026-12-01T21:41:05.000Z |

### All measured steps

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | read | all | 5 | 170 | 257 | 274 | 278 | 0.00% | 0.00% | – |
| companies.list:definitions | read | all | 5 | 122 | 231 | 244 | 247 | 0.00% | 0.00% | – |
| companies.list:dictionary.lifecycle-stages | read | all | 5 | 169 | 216 | 224 | 226 | 0.00% | 0.00% | – |
| companies.list:dictionary.sources | read | all | 5 | 169 | 176 | 178 | 178 | 0.00% | 0.00% | – |
| companies.list:dictionary.statuses | read | all | 5 | 167 | 181 | 183 | 184 | 0.00% | 0.00% | – |
| companies.list:list | read | all | 10 | 240 | 2486 | 3626 | 3911 | 0.00% | 0.00% | over ref |
| companies.list:perspectives | read | all | 5 | 191 | 259 | 264 | 265 | 0.00% | 0.00% | – |
| company.360:counts | read | all | 5 | 122 | 138 | 140 | 141 | 0.00% | 0.00% | – |
| company.360:detail | read | all | 5 | 313 | 348 | 349 | 350 | 0.00% | 0.00% | – |
| company.360:dictionary.lifecycle-stages | read | all | 5 | 163 | 169 | 170 | 170 | 0.00% | 0.00% | – |
| company.360:dictionary.sources | read | all | 5 | 170 | 178 | 179 | 179 | 0.00% | 0.00% | – |
| company.360:dictionary.statuses | read | all | 5 | 124 | 169 | 176 | 177 | 0.00% | 0.00% | – |
| company.360:people | read | all | 5 | 231 | 245 | 247 | 248 | 0.00% | 0.00% | – |
| company.360:planned | read | all | 5 | 169 | 196 | 196 | 196 | 0.00% | 0.00% | – |
| company.360:roles | read | all | 5 | 158 | 190 | 195 | 196 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | all | 5 | 208 | 528 | 569 | 580 | 0.00% | 0.00% | over ref |
| company.360:tab.changelog | read | all | 5 | 189 | 518 | 559 | 569 | 0.00% | 0.00% | over ref |
| company.360:tab.customer_accounts | read | all | 5 | 123 | 347 | 366 | 371 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | all | 5 | 200 | 839 | 920 | 940 | 0.00% | 0.00% | over ref |
| company.360:tab.deals | read | all | 5 | 372 | 619 | 627 | 630 | 0.00% | 0.00% | over ref |
| company.360:tab.eudr | read | all | 5 | 126 | 343 | 363 | 368 | 0.00% | 0.00% | – |
| company.360:tab.files | read | all | 5 | 189 | 515 | 558 | 569 | 0.00% | 0.00% | over ref |
| company.360:tab.tasks | read | all | 5 | 209 | 513 | 561 | 573 | 0.00% | 0.00% | over ref |
| company.360:tab.warranty_claims | read | all | 5 | 144 | 354 | 368 | 371 | 0.00% | 0.00% | – |
| company.360:timeline | read | all | 5 | 152 | 161 | 162 | 163 | 0.00% | 0.00% | – |
| dashboard:layout | read | all | 4 | 170 | 235 | 243 | 245 | 0.00% | 0.00% | – |
| dashboard:widget.customer-todos | read | all | 4 | 316 | 357 | 362 | 363 | 0.00% | 0.00% | – |
| dashboard:widget.new-customers | read | all | 4 | 190 | 258 | 267 | 269 | 0.00% | 0.00% | – |
| dashboard:widget.new-deals | read | all | 4 | 208 | 308 | 317 | 319 | 0.00% | 0.00% | – |
| dashboard:widget.next-interactions | read | all | 4 | 237 | 313 | 318 | 319 | 0.00% | 0.00% | – |
| deal.detail:comments | read | all | 4 | 235 | 340 | 351 | 354 | 0.00% | 0.00% | – |
| deal.detail:companies | read | all | 4 | 170 | 218 | 222 | 223 | 0.00% | 0.00% | – |
| deal.detail:detail | read | all | 4 | 397 | 489 | 501 | 504 | 0.00% | 0.00% | – |
| deal.detail:interactions | read | all | 4 | 132 | 222 | 230 | 232 | 0.00% | 0.00% | – |
| deal.detail:people | read | all | 4 | 184 | 222 | 227 | 228 | 0.00% | 0.00% | – |
| deal.detail:planned | read | all | 4 | 308 | 387 | 398 | 401 | 0.00% | 0.00% | – |
| deals.list:definitions | read | all | 4 | 178 | 267 | 279 | 282 | 0.00% | 0.00% | – |
| deals.list:list | read | all | 8 | 523 | 659 | 683 | 689 | 0.00% | 0.00% | over ref |
| deals.list:perspectives | read | all | 4 | 185 | 269 | 279 | 282 | 0.00% | 0.00% | – |
| deals.list:pipelines | read | all | 4 | 158 | 184 | 186 | 187 | 0.00% | 0.00% | – |
| deals.list:sort.asc | read | all | 1 | 6543 | 6543 | 6543 | 6543 | 0.00% | 0.00% | over ref |
| deals.list:sort.desc | read | all | 1 | 6384 | 6384 | 6384 | 6384 | 0.00% | 0.00% | over ref |
| deals.list:sortField.asc | read | all | 1 | 6331 | 6331 | 6331 | 6331 | 0.00% | 0.00% | over ref |
| deals.list:sortField.desc | read | all | 1 | 5966 | 5966 | 5966 | 5966 | 0.00% | 0.00% | over ref |
| deals.list:summary | read | all | 4 | 827 | 873 | 880 | 881 | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | all | 4 | 216 | 327 | 331 | 332 | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | all | 4 | 2662 | 4438 | 4462 | 4468 | 0.00% | 0.00% | over ref |
| deals.pipeline:dictionary.currency | read | all | 4 | 179 | 475 | 514 | 524 | 0.00% | 0.00% | – |
| deals.pipeline:lane | read | all | 32 | 335 | 398 | 398 | 398 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | all | 4 | 148 | 168 | 169 | 170 | 0.00% | 0.00% | – |
| deals.pipeline:stages | read | all | 4 | 191 | 322 | 330 | 332 | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.100 | heavy | all | 4 | 155 | 214 | 214 | 215 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | all | 20 | 5664 | 10.5 s | 10.8 s | 10.9 s | 0.00% | 0.00% | – |
| heavy.deals.map:page | heavy | all | 20 | 893 | 1142 | 1184 | 1194 | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | all | 4 | 920 | 1015 | 1020 | 1021 | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | all | 4 | 885 | 1012 | 1021 | 1023 | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | all | 4 | 1044 | 9263 | 10.4 s | 10.7 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | all | 4 | 2152 | 4144 | 4151 | 4153 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | all | 4 | 5865 | 6026 | 6040 | 6043 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | all | 4 | 10.4 s | 10.8 s | 10.8 s | 10.8 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | all | 4 | 10.5 s | 11.0 s | 11.1 s | 11.1 s | 0.00% | 0.00% | – |
| login:features | auth | all | 2 | 1190 | 1192 | 1192 | 1192 | 0.00% | 0.00% | – |
| login:login | auth | all | 5 | 805 | 1086 | 1143 | 1157 | 0.00% | 0.00% | – |
| people.list:assignable.staff | read | all | 5 | 266 | 271 | 272 | 272 | 0.00% | 0.00% | – |
| people.list:definitions | read | all | 5 | 165 | 309 | 327 | 332 | 0.00% | 0.00% | – |
| people.list:dictionary.lifecycle-stages | read | all | 5 | 207 | 266 | 277 | 279 | 0.00% | 0.00% | – |
| people.list:dictionary.sources | read | all | 5 | 207 | 281 | 282 | 282 | 0.00% | 0.00% | – |
| people.list:dictionary.statuses | read | all | 5 | 193 | 261 | 272 | 275 | 0.00% | 0.00% | – |
| people.list:list | read | all | 10 | 309 | 2159 | 3263 | 3539 | 0.00% | 0.00% | over ref |
| people.list:perspectives | read | all | 5 | 220 | 275 | 280 | 281 | 0.00% | 0.00% | – |
| person.360:counts | read | all | 5 | 114 | 4491 | 5336 | 5547 | 0.00% | 0.00% | over ref |
| person.360:detail | read | all | 5 | 340 | 4796 | 5686 | 5909 | 0.00% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | all | 5 | 179 | 220 | 224 | 226 | 0.00% | 0.00% | – |
| person.360:dictionary.sources | read | all | 5 | 178 | 224 | 230 | 232 | 0.00% | 0.00% | – |
| person.360:dictionary.statuses | read | all | 5 | 177 | 266 | 270 | 271 | 0.00% | 0.00% | – |
| person.360:planned | read | all | 5 | 185 | 4534 | 5363 | 5570 | 0.00% | 0.00% | over ref |
| person.360:roles | read | all | 5 | 193 | 230 | 231 | 232 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | all | 5 | 210 | 303 | 317 | 320 | 0.00% | 0.00% | – |
| person.360:tab.changelog | read | all | 5 | 177 | 307 | 323 | 327 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | all | 5 | 219 | 271 | 279 | 281 | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | all | 5 | 112 | 139 | 144 | 145 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | all | 5 | 135 | 204 | 217 | 221 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | all | 5 | 212 | 422 | 462 | 472 | 0.00% | 0.00% | – |
| person.360:tab.files | read | all | 5 | 175 | 248 | 260 | 262 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | all | 5 | 209 | 214 | 214 | 214 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | all | 5 | 127 | 167 | 173 | 175 | 0.00% | 0.00% | – |
| person.360:timeline | read | all | 5 | 169 | 4577 | 5425 | 5637 | 0.00% | 0.00% | over ref |
| person.360:timeline.page | read | all | 1 | 198 | 198 | 198 | 198 | 0.00% | 0.00% | – |
| search.global:query | read | all | 4 | 763 | 2028 | 2203 | 2247 | 0.00% | 0.00% | over ref |
| search.list:common | read | all | 4 | 2112 | 3757 | 3985 | 4041 | 0.00% | 0.00% | over ref |
| search.list:noHit | read | all | 4 | 113 | 116 | 116 | 116 | 0.00% | 0.00% | – |
| search.list:prefix | read | all | 4 | 509 | 1698 | 1865 | 1906 | 0.00% | 0.00% | over ref |
| search.list:unique | read | all | 4 | 252 | 870 | 953 | 974 | 0.00% | 0.00% | over ref |
| shell:ai.actions | shell | all | 36 | 118 | 241 | 283 | 291 | 0.00% | 0.00% | – |
| shell:feature.check | shell | all | 36 | 155 | 3056 | 3862 | 4215 | 0.00% | 0.00% | – |
| shell:messages.unread | shell | all | 36 | 162 | 3066 | 3907 | 4280 | 0.00% | 0.00% | – |
| shell:notifications | shell | all | 36 | 211 | 3111 | 3935 | 4294 | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | all | 36 | 211 | 3125 | 3946 | 4280 | 0.00% | 0.00% | – |
| shell:organization.switcher | shell | all | 36 | 197 | 3049 | 3897 | 4271 | 0.00% | 0.00% | – |
| shell:progress.active | shell | all | 36 | 216 | 3118 | 3969 | 4332 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | all | 4 | 151 | 198 | 203 | 204 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | all | 4 | 315 | 377 | 385 | 387 | 0.00% | 0.00% | – |
| write.deal.create:create | write | all | 4 | 158 | 234 | 245 | 248 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | all | 4 | 282 | 295 | 296 | 297 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | all | 4 | 245 | 274 | 276 | 276 | 0.00% | 0.00% | – |
| write.interaction:create | write | all | 4 | 264 | 529 | 561 | 569 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | all | 4 | 118 | 170 | 176 | 178 | 0.00% | 0.00% | – |
| write.person.create:address | write | all | 4 | 137 | 143 | 143 | 143 | 0.00% | 0.00% | – |
| write.person.create:create | write | all | 4 | 225 | 261 | 262 | 263 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | all | 4 | 146 | 186 | 191 | 193 | 0.00% | 0.00% | – |
| write.person.edit:update | write | all | 4 | 453 | 611 | 627 | 631 | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | all | 4 | 113 | 149 | 153 | 154 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | all | 4 | 197 | 304 | 314 | 317 | 0.00% | 0.00% | – |
| write.task.complete:create | write | all | 3 | 179 | 181 | 182 | 182 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | all | 4 | 116 | 168 | 174 | 175 | 0.00% | 0.00% | – |

## 4. Journeys and Web Vitals

| Journey | Count | p50 ms | p95 ms | Max ms |
|---|---|---|---|---|
| person.360 | 5 | 859 | 5633 | 6731 |
| companies.list | 5 | 727 | 6335 | 7599 |
| company.360 | 5 | 879 | 4513 | 5264 |
| people.list | 5 | 821 | 3585 | 4257 |
| deals.pipeline | 4 | 4599 | 5739 | 5743 |
| dashboard | 4 | 548 | 608 | 615 |
| deals.list | 4 | 1907 | 3945 | 4278 |
| search.global | 4 | 765 | 2029 | 2248 |
| write.interaction | 4 | 402 | 652 | 696 |
| search.list | 4 | 2972 | 6446 | 7042 |
| write.person.edit | 4 | 600 | 803 | 831 |
| write.deal.stage | 4 | 537 | 560 | 562 |
| write.person.create | 4 | 365 | 405 | 406 |
| write.deal.create | 4 | 160 | 236 | 249 |
| write.task.complete | 4 | 471 | 515 | 518 |
| write.deal.comment | 4 | 500 | 528 | 530 |
| write.tag.assign | 4 | 114 | 150 | 156 |
| heavy.deals.summary | 4 | 1049 | 9267 | 10.7 s |
| heavy.encrypted.sort | 4 | 28.9 s | 31.9 s | 32.0 s |
| heavy.calendar.month | 4 | 29.0 s | 31.1 s | 31.1 s |
| heavy.bulk.owner | 4 | 158 | 216 | 217 |
| heavy.deals.map | 4 | 1787 | 1934 | 1940 |

Reference: LCP < 2500 ms, INP < 200 ms, CLS < 0.1.

_No data._

## 5. Resources by window

| Metric | Series | Window | Avg | Peak |
|---|---|---|---|---|
| CPU cores | app | run | 0.62 | 0.86 |
| CPU cores | meilisearch | run | 0.14 | 0.28 |
| CPU cores | monitoring (sum) | run | 0.11 | 0.23 |
| CPU cores | postgres | run | 0.28 | 0.37 |
| CPU cores | redis | run | 0.01 | 0.02 |
| CPU cores | tls | run | 0.00 | 0.01 |
| CPU cores | worker | run | 0.16 | 0.37 |
| Working set | app | run | 2.1 GiB | 2.6 GiB |
| Working set | meilisearch | run | 792.3 MiB | 1.2 GiB |
| Working set | monitoring (sum) | run | 1.1 GiB | 1.1 GiB |
| Working set | postgres | run | 2.2 GiB | 2.4 GiB |
| Working set | redis | run | 13.0 MiB | 14.0 MiB |
| Working set | scheduler | run | 3.4 MiB | 4.7 MiB |
| Working set | tls | run | 30.9 MiB | 33.1 MiB |
| Working set | worker | run | 1.0 GiB | 1.4 GiB |
| DB pool used | om-app | run | 0 | 0 |
| DB pool used | om-worker | run | 0 | 0 |
| DB pool pending | om-app | run | 0 | 0 |
| DB pool pending | om-worker | run | 0 | 0 |
| DB pool wait p95 | om-app | run | 126 ms | 325 ms |
| DB pool wait p95 | om-worker | run | 1.0 ms | 1.0 ms |
| Event loop utilization | om-app | run | 89.2% | 96.5% |
| Event loop utilization | om-worker | run | 91.9% | 91.9% |
| Event loop delay p99 | om-app | run | 3322 ms | 9546 ms |
| Event loop delay p99 | om-worker | run | 2025 ms | 2025 ms |
| V8 heap used | om-app | run | 959.4 MiB | 1.1 GiB |
| V8 heap used | om-worker | run | 539.7 MiB | 586.6 MiB |
| BullMQ active | total | run | 1.5 | 2 |
| Redis memory | total | run | 7.6 MiB | 8.5 MiB |
| Postgres backends | total | run | 13.3 | 24 |
| Postgres cache hit | total | run | 94.9% | 99.9% |
| Disk busy | total | run | 6.3% | 13.0% |
| CPU steal | total | run | 0.0% | 0.0% |
| Server-side p95 (Caddy) | total | run | 3834 ms | 10.0 s ms |

## 6. Database

- Cache hit ratio: 95.38%; temp files: 0 (0 B); deadlocks: 0; lock waits logged: 0; slow statements (> 500 ms) logged: 14
- Connections at capture: active=1 (max_connections 100)

### Top statements by total time

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -6415956729649620497 | 600 | 6040 | 10.1 | 600 | – | `select count(*) as "count" from "entity_indexes" as "ei" where "ei"."entity_type" = $1 and "ei"."tenant_id" = $2 and "ei"."deleted_at" is null` |
| 7230366356365011178 | 2 | 5543 | 2772 | 845 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| 7783702588199545481 | 24 | 3846 | 160 | 78 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -5380052300774415267 | 16 | 2794 | 175 | 1616 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -7650150044181167314 | 20 | 2422 | 121 | 617225 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |
| -7965042535696492210 | 2 | 2274 | 1137 | 20 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| 8176153706851281212 | 5 | 2010 | 402 | 15282 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| -6917138016680690405 | 4 | 1941 | 485 | 300010 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| -4256603657432147342 | 12 | 1823 | 152 | 0 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| 7523459720432802431 | 1 | 1554 | 1554 | 285 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4, $5, $6, $7, $8) and "field" in ($9, $10, $11, $12, $13, $14, $` |

### Top statements by mean time (calls >= 5)

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| 8176153706851281212 | 5 | 2010 | 402 | 15282 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| -5380052300774415267 | 16 | 2794 | 175 | 1616 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -285006527626508308 | 8 | 1379 | 172 | 398154 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."title" as "title" from "customer_deals" as "b" left jo` |
| 7783702588199545481 | 24 | 3846 | 160 | 78 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -4256603657432147342 | 12 | 1823 | 152 | 0 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -7650150044181167314 | 20 | 2422 | 121 | 617225 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |
| -1181091310666066486 | 8 | 560 | 70.0 | 36568 | – | `SELECT pipeline_stage AS stage, UPPER(COALESCE(value_currency, $1)) AS currency, COALESCE(SUM(value_amount), $2) AS total, COUNT(*) AS count, owner_user_id FROM` |
| -4963962845502370987 | 16 | 1072 | 67.0 | 265194 | – | `select "deal_id", max("transitioned_at") as "last_transition" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "dele` |
| -6146900364914925725 | 5 | 326 | 65.2 | 500 | – | `select "b"."id" as "id", "b"."organization_id" as "organization_id", "b"."title" as "title", "b"."status" as "status", "b"."pipeline_id" as "pipeline_id", "b"."` |
| -7468909616875201721 | 5 | 311 | 62.1 | 500 | – | `select "b"."id" as "id", "b"."organization_id" as "organization_id", "b"."title" as "title", "b"."status" as "status", "b"."pipeline_id" as "pipeline_id", "b"."` |

### Plans

<details><summary>auto_explain 3695 ms at 2026-12-01 21:41:49.614 UTC</summary>

```
	Query Text: select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23) and tenant_id is not distinct from $24 and "organization_id" in ($25) group by "entity_id" having count(distinct token_hash) >= $26
	GroupAggregate  (cost=6316.69..6415.95 rows=1604 width=37) (actual time=3686.524..3695.200 rows=430 loops=1)
	  Group Key: entity_id
	  Filter: (count(DISTINCT token_hash) >= '3'::bigint)
	  Rows Removed by Filter: 7043
	  Buffers: shared hit=14151 read=31487
	  I/O Timings: shared read=3578.026
	  ->  Sort  (cost=6316.69..6329.72 rows=5213 width=102) (actual time=3686.500..3689.136 rows=45385 loops=1)
	        Sort Key: entity_id, token_hash
	        Sort Method: quicksort  Memory: 6855kB
	        Buffers: shared hit=14151 read=31487
	        I/O Timings: shared read=3578.026
	        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..5994.84 rows=5213 width=102) (actual time=1.835..3646.219 rows=45385 loops=1)
	              Index Cond: ((entity_type = 'customers:customer_person_profile'::text) AND (field = ANY ('{search_text,display_name,primary_email,primary_phone,status,lifecycle_stage,source,first_name,last_name,preferred_name,job_title,department,seniority,timezone,linked_in_url,twitter_url,cf:buying_role,cf:preferred_pronouns,cf:newsletter_opt_in}'::text[])) AND (token_hash = ANY ('{663fe9d615bd268ecf2d5d99cbd5ba382f828f5ffebd1acad62642ea4b60e5eb,0d45f5fd462b8c70bffb10021ac1bcff3f58f29b1faf7568595095427d42812c,c4bc5921686b0edcfd0e44082ef908cee0f10feee8dc72b6e3f3038b91dfef1a}'::text[])) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid))
	              Filter: (NOT (tenant_id IS DISTINCT FROM 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	              Buffers: shared hit=14151 read=31487
	              I/O Timings: shared read=3578.026
```
</details>

<details><summary>auto_explain 2005 ms at 2026-12-01 21:45:11.251 UTC</summary>

```
	Query Text: select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity_type" in ($3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307) or ("search_tokens"."entity_type" not in ($308, $309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633, $634, $635, $636, $637, $638) and exists (select 1 from "custom_entities_storage" as om_search_source where om_search_source.entity_type = "search_tokens"."entity_type" and om_search_source.entity_id = ("search_tokens"."entity_id")::text and om_search_source.tenant_id = $639 and om_search_source.organization_id is not distinct from "search_tokens"."organization_id"))) and "tenant_id" = $640 and "entity_type" not in ($641, $642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654, $655, $656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666) and "organization_id" in ($667) and "entity_type" in ($668, $669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719, $720, $721, $722, $723, $724, $725, $726, $727, $728, $729, $730, $731) group by "entity_type", "entity_id", "organization_id" having count(distinct token_hash) >= $732 order by count(distinct token_hash) desc limit $733
	Limit  (cost=22280.58..22280.61 rows=10 width=99) (actual time=2004.510..2004.514 rows=10 loops=1)
	  Buffers: shared hit=17358 read=16439
	  I/O Timings: shared read=1883.686
	  ->  Sort  (cost=22280.58..22285.38 rows=1918 width=99) (actual time=2004.507..2004.510 rows=10 loops=1)
	        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
	        Sort Method: top-N heapsort  Memory: 26kB
	        Buffers: shared hit=17358 read=16439
	        I/O Timings: shared read=1883.686
	        ->  GroupAggregate  (cost=22094.91..22239.13 rows=1918 width=99) (actual time=1995.111..2003.807 rows=5517 loops=1)
	              Group Key: search_tokens.entity_type, search_tokens.entity_id
	              Filter: (count(DISTINCT search_tokens.token_hash) >= '1'::bigint)
	              Buffers: shared hit=17355 read=16439
	              I/O Timings: shared read=1883.686
	              ->  Sort  (cost=22094.91..22109.37 rows=5784 width=148) (actual time=1995.078..1997.544 rows=36850 loops=1)
	                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
	                    Sort Method: quicksort  Memory: 7525kB
	                    Buffers: shared hit=17355 read=16439
	                    I/O Timings: shared read=1883.686
	                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=2.38..21733.47 rows=5784 width=148) (actual time=0.480..1951.464 rows=36850 loops=1)
	                          Index Cond: ((tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (token_hash = ANY ('{b732805ee5a45c7c9194545ca36236a1f904ca19fa11a21200e172ad247fe913,dd6b079f455bea52b8550b78cb5ae6c78651d3d1db5039b337354f1b53cbc8a0}'::text[])))
	                          Filter: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (entity_type <> ALL ('{auth:app_initialization,auth:password_reset,auth:session,auth:user_role,catalog:catalog_service,catalog:catalog_service_media,catalog:catalog_service_work_requirement,communication_channels:system_email_delivery,customer_accounts:customer_user_email_verification,customer_accounts:customer_user_password_reset,customer_accounts:customer_user_role,customer_accounts:customer_user_session,customers:customer_deal_company_link,customers:customer_deal_person_link,directory:tenant,example:example_item,forms:form_access_audit,forms:form_attachment,forms:form_submission_actor,forms:form_submission_revision,forms:forms_encryption_key,messages:message_access_token,messages:message_object,messages:message_recipient,sales_invoices_gl_posting:sales_invoice_gl_posting,sales_invoices_gl_posting:sales_invoice_line_revenue_account}'::text[])) AND (entity_type = ANY ('{customers:customer_person_profile,customers:customer_company_profile,customers:customer_comment,customers:customer_deal,customers:customer_activity,customers:customer_todo_link,attachments:attachment_documen
…(truncated)
```
</details>

<details><summary>auto_explain 1848 ms at 2026-12-01 21:42:59.704 UTC</summary>

```
	Query Text: select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23) and tenant_id is not distinct from $24 and "organization_id" in ($25) group by "entity_id" having count(distinct token_hash) >= $26
	GroupAggregate  (cost=6316.69..6415.95 rows=1604 width=37) (actual time=1841.858..1847.751 rows=415 loops=1)
	  Group Key: entity_id
	  Filter: (count(DISTINCT token_hash) >= '3'::bigint)
	  Rows Removed by Filter: 3331
	  Buffers: shared hit=13528 read=16588
	  I/O Timings: shared read=1766.758
	  ->  Sort  (cost=6316.69..6329.72 rows=5213 width=102) (actual time=1841.833..1843.721 rows=29870 loops=1)
	        Sort Key: entity_id, token_hash
	        Sort Method: quicksort  Memory: 4269kB
	        Buffers: shared hit=13528 read=16588
	        I/O Timings: shared read=1766.758
	        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..5994.84 rows=5213 width=102) (actual time=1.231..1817.304 rows=29870 loops=1)
	              Index Cond: ((entity_type = 'customers:customer_person_profile'::text) AND (field = ANY ('{search_text,display_name,primary_email,primary_phone,status,lifecycle_stage,source,first_name,last_name,preferred_name,job_title,department,seniority,timezone,linked_in_url,twitter_url,cf:buying_role,cf:preferred_pronouns,cf:newsletter_opt_in}'::text[])) AND (token_hash = ANY ('{ec4f2dbb3b140095550c9afbbb69b5d6fd9e814b9da82fad0b34e9fcbe56f1cb,5af2ce87460cec2056d0bdbe9fb8dda57462e3d4074d9aeea537c3638048e895,6d5505b361c5d2af573a07967b314175b76001c9b73fd62e1a04d974d0f872ac}'::text[])) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid))
	              Filter: (NOT (tenant_id IS DISTINCT FROM 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	              Buffers: shared hit=13525 read=16588
	              I/O Timings: shared read=1766.758
```
</details>

<details><summary>generic plan for queryid -6415956729649620497</summary>

```
Aggregate  (cost=3345.88..3345.89 rows=1 width=8)
  ->  Index Scan using entity_indexes_type_tenant_idx on entity_indexes ei  (cost=0.42..3337.92 rows=3185 width=0)
        Index Cond: ((entity_type = $1) AND (tenant_id = $2))
        Filter: (deleted_at IS NULL)
```
</details>

<details><summary>generic plan for queryid 7230366356365011178</summary>

```
GroupAggregate  (cost=293.46..294.38 rows=15 width=37)
  Group Key: entity_id
  Filter: (count(DISTINCT token_hash) >= $26)
  ->  Sort  (cost=293.46..293.57 rows=46 width=102)
        Sort Key: entity_id, token_hash
        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..292.19 rows=46 width=102)
              Index Cond: ((entity_type = $1) AND (field = ANY (ARRAY[$5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23])) AND (token_hash = ANY (ARRAY[$2, $3, $4])) AND (organization_id = $25))
              Filter: (NOT (tenant_id IS DISTINCT FROM $24))
```
</details>

<details><summary>generic plan for queryid 7783702588199545481</summary>

```
Finalize GroupAggregate  (cost=31280.79..31281.09 rows=3 width=24)
  Group Key: deal_id
  ->  Gather Merge  (cost=31280.79..31281.05 rows=2 width=24)
        Workers Planned: 1
        ->  Partial GroupAggregate  (cost=30280.78..30280.81 rows=2 width=24)
              Group Key: deal_id
              ->  Sort  (cost=30280.78..30280.78 rows=2 width=16)
                    Sort Key: deal_id
                    ->  Parallel Index Scan using customer_interactions_type_idx on customer_interactions  (cost=0.43..30280.77 rows=2 width=16)
                          Index Cond: ((tenant_id = $22) AND (organization_id = $21))
                          Filter: ((deleted_at IS NULL) AND (status <> ALL (ARRAY[$23, $24, $25])) AND (deal_id = ANY (ARRAY[$1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20])))
```
</details>

### Lock waits

_No data._

## 7. Findings

Build `e485d91c7a` (performance branch, `main` at `f7e65e5fe1`, and the head `56f4455b9d` of [#11434](https://github.com/open-mercato/open-mercato/pull/11434), which was not merged). The tier M snapshot was seeded on an older build; the app applied the newer migrations from `main` at startup (migration head `37868d0c05f7dd75`).

The smoke gate **passed**: 0 errors in 790 requests. Sample counts are small; findings are in `../2026-12-01-M-baseline-main-r1/report.md`.

- Deals map page p50 893 ms (20 samples); no-match list search p50 113 ms (4 samples, none slow).
- `heavy.calendar.month:page` p50 5.7 s and p95 10.5 s over 20 samples, much slower than in the baselines (p50 about 0.5 s). The 2-3 VU preview smoke run on the earlier build showed the same (6 s) and it did not reproduce at 1 VU; cause not established.

## 8. Limitations of this run

- Protocol VUs do not hold SSE connections (core k6 has no EventSource); only browser VUs do, so SSE fan-out is under-represented.
- App runtime metrics (pool, event loop, heap) are exported by the OTLP metric reader every 60 s (the telemetry package builds the reader without an interval), so short spikes are averaged. The pool gauges are point samples at export time and can read 0 while the pool is saturated in between; use `DB pool wait p95`, `Postgres backends` and app `timeout exceeded when trying to connect` errors for pool saturation.
- Seeded records have no action_logs history; the changelog tab is sparse for them.
- The generator reaches the SUT over the internet (RTT p50 73.91 ms before the run): every k6 sample includes that path and its jitter. Runs are comparable only from the same generator location and connection.
