# Perf report: 2026-12-02-M-stress-main-stress-gentle

## 1. Environment

| Item | Value |
|---|---|
| Run | 2026-12-02-M-stress-main-stress-gentle |
| Scenario / profile | stress / stress |
| Tier / dataset | M (anchor 2026-12-01, age 1 d, snapshot M-47fc68d2-202612011313) |
| Git SHA | e485d91c7ae7e07c7c9b691e1c00d30acb790918 |
| Image | sha256:64cf172388b7df29745ff8013bbe6b88601b8744474c55d7d0ede324b131a208 |
| Migration head | 37868d0c05f7dd75 (latest Migration20261127212933_customers) |
| Env hash | 11266ab24421085f218aa3c8be05c237821987e0c195a38460881ca1735641a2 |
| Notable overrides | OM_INIT_SUPERADMIN_EMAIL=superadmin@perf.local, TENANT_DATA_ENCRYPTION=true, ENABLE_CRUD_API_CACHE=true, NODE_ENV=production, RATE_LIMIT_LOGIN_IP_POINTS=10000, TELEMETRY_SAMPLING_RATIO=0.01, DB_POOL_MAX=20, DB_POOL_MIN=2, NODE_OPTIONS=--max-old-space-size=4096, WORKER_DB_POOL_MAX=8, WORKER_NODE_OPTIONS=--max-old-space-size=2048, REDIS_MAXMEMORY=1gb, PG_MAX_CONNECTIONS=100, PG_SHARED_BUFFERS=2GB, PG_EFFECTIVE_CACHE_SIZE=6GB, PG_WORK_MEM=32MB, PG_MAINTENANCE_WORK_MEM=512MB |
| Hardware | vps-8c16g nproc=8 memBytes=16361058304 disk_sda=ssd kernel=Linux 7.0.0-44-generic dockerCpus=8 dockerMemBytes=16361058304 |
| Generator | laptop-kris-home-wifi-tsexit, RTT p50 75.3 ms / p95 85.32 ms before the run, p50 69.43 ms / p95 225.44 ms after |
| k6 | k6 v1.8.2 (commit/682f083071, go1.26.4, linux/arm64) |
| Window | 2026-12-02T00:49:10.910Z → 2026-12-02T01:07:55.644Z |
| Modules | 77 static (10 env-gated not counted) |

## 2. Summary

> k6 exited with code 108.

- Saturation point: step 2 (37 VUs): throughput grew 23% for 61% more VUs
- Worst endpoints by p95: `heavy.deals.summary:summary` 27.7 s, `deals.list:summary` 26.9 s, `write.person.create:create` 23.9 s
- Error budget: 9533 requests, 1.63% errors, 0.00% optimistic-lock conflicts
- Server-side p95 at the proxy (Caddy, excludes the generator network): run 5087 ms avg / 10.0 s ms peak; step 1 5349 ms avg / 10.0 s ms peak; step 2 4734 ms avg / 8517 ms peak; step 3 8608 ms avg / 10.0 s ms peak
- Generator is remote (RTT p50 75.3 ms): k6 latencies include the network path; compare rounds on the server-side p95 above.
- **Network was noisy:** RTT p95 85.32 ms before the run; RTT p95 225.44 ms after the run; RTT p95 doubled during the run (85.32 → 225.44 ms). Treat k6 latencies of this run as unreliable; re-run if the server-side p95 does not explain the result.
- Previous comparable run: `2026-12-02-M-stress-main-stress`; 30 tags regressed by more than 10% at p95 (see `perf/bin/perf compare`)

## 3. Latency per tag

Reference lines (non-failing): read p95 < 500 ms, errors < 1.00%. Warmup excluded. Source: k6 CSV output.

### Load steps

| Step | VUs | Requests | Req/s | Read p95 ms | Errors | Started |
|---|---|---|---|---|---|---|
| 1 | 23 | 3058 | 7.7 | 4472 | 0.10% | 2026-12-02T00:52:11.000Z |
| 2 | 37 | 3888 | 9.4 | 1535 | 0.49% | 2026-12-02T00:58:14.000Z |
| 3 | 40 | 2587 | 11.8 | 10.4 s | 5.14% | 2026-12-02T01:04:12.000Z |

### All measured steps

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | read | all | 56 | 215 | 3499 | 8166 | 10.1 s | 1.79% | 0.00% | over ref |
| companies.list:definitions | read | all | 57 | 231 | 9819 | 10.7 s | 11.7 s | 5.26% | 0.00% | over ref |
| companies.list:dictionary.lifecycle-stages | read | all | 57 | 306 | 9617 | 10.7 s | 11.1 s | 5.26% | 0.00% | over ref |
| companies.list:dictionary.sources | read | all | 57 | 245 | 9783 | 10.5 s | 11.2 s | 7.02% | 0.00% | over ref |
| companies.list:dictionary.statuses | read | all | 57 | 241 | 9804 | 10.6 s | 11.4 s | 7.02% | 0.00% | over ref |
| companies.list:list | read | all | 110 | 290 | 9131 | 12.1 s | 19.1 s | 2.73% | 0.00% | over ref |
| companies.list:perspectives | read | all | 56 | 215 | 4753 | 8664 | 11.4 s | 0.00% | 0.00% | over ref |
| company.360:counts | read | all | 68 | 191 | 4616 | 10.3 s | 10.7 s | 1.47% | 0.00% | over ref |
| company.360:detail | read | all | 68 | 426 | 9682 | 21.9 s | 22.9 s | 2.94% | 0.00% | over ref |
| company.360:dictionary.lifecycle-stages | read | all | 68 | 245 | 4509 | 10.6 s | 11.2 s | 0.00% | 0.00% | over ref |
| company.360:dictionary.sources | read | all | 68 | 244 | 4578 | 10.1 s | 10.3 s | 1.47% | 0.00% | over ref |
| company.360:dictionary.statuses | read | all | 68 | 211 | 2732 | 6972 | 10.3 s | 1.47% | 0.00% | over ref |
| company.360:people | read | all | 68 | 316 | 6283 | 10.8 s | 11.5 s | 1.47% | 0.00% | over ref |
| company.360:planned | read | all | 68 | 216 | 6389 | 11.3 s | 11.6 s | 1.47% | 0.00% | over ref |
| company.360:roles | read | all | 68 | 208 | 4504 | 10.6 s | 11.3 s | 1.47% | 0.00% | over ref |
| company.360:tab.addresses | read | all | 13 | 153 | 1086 | 1283 | 1333 | 0.00% | 0.00% | over ref |
| company.360:tab.changelog | read | all | 21 | 156 | 1021 | 10.9 s | 13.4 s | 0.00% | 0.00% | over ref |
| company.360:tab.customer_accounts | read | all | 7 | 113 | 321 | 383 | 399 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | all | 16 | 117 | 3392 | 9809 | 11.4 s | 0.00% | 0.00% | over ref |
| company.360:tab.deals | read | all | 16 | 286 | 11.1 s | 13.6 s | 14.2 s | 6.25% | 0.00% | over ref |
| company.360:tab.eudr | read | all | 15 | 140 | 11.7 s | 13.1 s | 13.4 s | 6.67% | 0.00% | over ref |
| company.360:tab.files | read | all | 14 | 136 | 4389 | 9192 | 10.4 s | 0.00% | 0.00% | over ref |
| company.360:tab.tasks | read | all | 18 | 144 | 1463 | 3801 | 4385 | 0.00% | 0.00% | over ref |
| company.360:tab.warranty_claims | read | all | 16 | 121 | 3587 | 9112 | 10.5 s | 0.00% | 0.00% | over ref |
| company.360:timeline | read | all | 68 | 235 | 5376 | 10.5 s | 11.2 s | 1.47% | 0.00% | over ref |
| company.360:timeline.page | read | all | 3 | 611 | 1184 | 1235 | 1248 | 0.00% | 0.00% | over ref |
| dashboard:layout | read | all | 18 | 367 | 10.1 s | 10.7 s | 10.8 s | 11.11% | 0.00% | over ref |
| dashboard:widget.customer-todos | read | all | 18 | 676 | 12.9 s | 18.2 s | 19.5 s | 5.56% | 0.00% | over ref |
| dashboard:widget.new-customers | read | all | 18 | 358 | 10.1 s | 10.8 s | 10.9 s | 5.56% | 0.00% | over ref |
| dashboard:widget.new-deals | read | all | 18 | 343 | 9903 | 10.4 s | 10.5 s | 11.11% | 0.00% | over ref |
| dashboard:widget.next-interactions | read | all | 18 | 441 | 11.7 s | 17.8 s | 19.3 s | 11.11% | 0.00% | over ref |
| deal.detail:comments | read | all | 39 | 344 | 2253 | 7831 | 10.7 s | 0.00% | 0.00% | over ref |
| deal.detail:companies | read | all | 39 | 267 | 2039 | 7248 | 9853 | 2.56% | 0.00% | over ref |
| deal.detail:detail | read | all | 40 | 573 | 9580 | 18.7 s | 22.9 s | 2.50% | 0.00% | over ref |
| deal.detail:interactions | read | all | 39 | 111 | 936 | 1263 | 1449 | 0.00% | 0.00% | over ref |
| deal.detail:people | read | all | 39 | 285 | 4318 | 10.8 s | 11.4 s | 2.56% | 0.00% | over ref |
| deal.detail:planned | read | all | 40 | 400 | 9384 | 10.0 s | 10.1 s | 7.50% | 0.00% | over ref |
| deals.list:definitions | read | all | 23 | 186 | 1262 | 1485 | 1542 | 0.00% | 0.00% | over ref |
| deals.list:list | read | all | 45 | 446 | 5483 | 8216 | 10.2 s | 0.00% | 0.00% | over ref |
| deals.list:perspectives | read | all | 23 | 248 | 3060 | 4733 | 5166 | 0.00% | 0.00% | over ref |
| deals.list:pipelines | read | all | 23 | 194 | 1328 | 1785 | 1904 | 0.00% | 0.00% | over ref |
| deals.list:summary | read | all | 23 | 1328 | 26.9 s | 28.9 s | 29.0 s | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | all | 42 | 377 | 6792 | 10.7 s | 11.3 s | 2.38% | 0.00% | over ref |
| deals.pipeline:companies | read | all | 42 | 4104 | 5081 | 5946 | 6235 | 0.00% | 0.00% | over ref |
| deals.pipeline:dictionary.currency | read | all | 42 | 226 | 3685 | 4697 | 4706 | 0.00% | 0.00% | over ref |
| deals.pipeline:lane | read | all | 334 | 309 | 1996 | 12.3 s | 13.7 s | 0.60% | 0.00% | over ref |
| deals.pipeline:pipelines | read | all | 42 | 135 | 2106 | 2844 | 2940 | 0.00% | 0.00% | over ref |
| deals.pipeline:stages | read | all | 42 | 381 | 6763 | 10.7 s | 11.3 s | 2.38% | 0.00% | over ref |
| heavy.bulk.owner:post.100 | heavy | all | 7 | 535 | 3364 | 3606 | 3667 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | all | 23 | 505 | 9832 | 11.1 s | 11.3 s | 8.70% | 0.00% | – |
| heavy.deals.map:page | heavy | all | 51 | 1044 | 15.4 s | 17.8 s | 20.3 s | 1.96% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | all | 24 | 2436 | 13.3 s | 15.8 s | 16.5 s | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | all | 24 | 2337 | 13.3 s | 15.8 s | 16.5 s | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | all | 24 | 4989 | 27.7 s | 36.0 s | 38.0 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | all | 7 | 4026 | 13.4 s | 13.7 s | 13.8 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | all | 7 | 6273 | 9245 | 9420 | 9464 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | all | 5 | 10.9 s | 14.3 s | 14.8 s | 15.0 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | all | 9 | 14.6 s | 22.3 s | 23.5 s | 23.8 s | 0.00% | 0.00% | – |
| login:features | auth | all | 29 | 139 | 6277 | 9386 | 10.6 s | 3.45% | 0.00% | – |
| login:login | auth | all | 63 | 194 | 13.8 s | 18.0 s | 19.2 s | 6.35% | 0.00% | – |
| people.list:assignable.staff | read | all | 151 | 301 | 3195 | 8546 | 19.5 s | 0.00% | 0.00% | over ref |
| people.list:definitions | read | all | 151 | 237 | 6382 | 10.5 s | 11.0 s | 1.99% | 0.00% | over ref |
| people.list:dictionary.lifecycle-stages | read | all | 151 | 297 | 6545 | 10.4 s | 14.3 s | 1.32% | 0.00% | over ref |
| people.list:dictionary.sources | read | all | 151 | 286 | 6524 | 10.4 s | 13.5 s | 1.32% | 0.00% | over ref |
| people.list:dictionary.statuses | read | all | 152 | 281 | 7895 | 10.2 s | 14.8 s | 3.95% | 0.00% | over ref |
| people.list:list | read | all | 299 | 384 | 10.5 s | 19.1 s | 24.8 s | 2.01% | 0.00% | over ref |
| people.list:perspectives | read | all | 151 | 257 | 3288 | 9418 | 19.7 s | 0.00% | 0.00% | over ref |
| person.360:counts | read | all | 159 | 151 | 1507 | 4555 | 10.7 s | 0.00% | 0.00% | over ref |
| person.360:detail | read | all | 159 | 379 | 7846 | 12.7 s | 22.3 s | 1.26% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | all | 159 | 208 | 4567 | 10.2 s | 10.3 s | 1.26% | 0.00% | over ref |
| person.360:dictionary.sources | read | all | 159 | 208 | 4564 | 10.3 s | 10.8 s | 0.63% | 0.00% | over ref |
| person.360:dictionary.statuses | read | all | 159 | 201 | 4597 | 10.3 s | 10.3 s | 1.26% | 0.00% | over ref |
| person.360:planned | read | all | 159 | 205 | 3774 | 8292 | 11.5 s | 0.00% | 0.00% | over ref |
| person.360:roles | read | all | 159 | 205 | 4522 | 10.0 s | 10.3 s | 1.26% | 0.00% | over ref |
| person.360:tab.addresses | read | all | 37 | 127 | 650 | 6196 | 9270 | 2.70% | 0.00% | over ref |
| person.360:tab.changelog | read | all | 34 | 124 | 890 | 4159 | 5668 | 0.00% | 0.00% | over ref |
| person.360:tab.companies | read | all | 41 | 132 | 5948 | 12.0 s | 13.8 s | 2.44% | 0.00% | over ref |
| person.360:tab.customer_accounts | read | all | 27 | 141 | 872 | 3986 | 5056 | 7.41% | 0.00% | over ref |
| person.360:tab.customer_groups | read | all | 44 | 121 | 1528 | 3543 | 4609 | 0.00% | 0.00% | over ref |
| person.360:tab.deals | read | all | 34 | 243 | 703 | 846 | 905 | 0.00% | 0.00% | over ref |
| person.360:tab.files | read | all | 38 | 119 | 1002 | 1300 | 1431 | 0.00% | 0.00% | over ref |
| person.360:tab.tasks | read | all | 31 | 123 | 902 | 3497 | 4448 | 0.00% | 0.00% | over ref |
| person.360:tab.warranty_claims | read | all | 32 | 148 | 1332 | 4368 | 5516 | 0.00% | 0.00% | over ref |
| person.360:timeline | read | all | 159 | 209 | 3102 | 5498 | 11.2 s | 0.00% | 0.00% | over ref |
| person.360:timeline.page | read | all | 9 | 148 | 1099 | 1372 | 1441 | 0.00% | 0.00% | over ref |
| search.global:query | read | all | 7 | 2813 | 6095 | 6578 | 6699 | 0.00% | 0.00% | over ref |
| search.list:common | read | all | 1 | 2184 | 2184 | 2184 | 2184 | 0.00% | 0.00% | over ref |
| search.list:prefix | read | all | 1 | 2112 | 2112 | 2112 | 2112 | 0.00% | 0.00% | over ref |
| search.list:unique | read | all | 1 | 180 | 180 | 180 | 180 | 0.00% | 0.00% | – |
| shell:ai.actions | shell | all | 560 | 193 | 6152 | 10.8 s | 13.6 s | 3.04% | 0.00% | – |
| shell:feature.check | shell | all | 562 | 185 | 8386 | 16.3 s | 19.3 s | 1.60% | 0.00% | – |
| shell:messages.unread | shell | all | 562 | 207 | 8669 | 16.5 s | 19.4 s | 0.71% | 0.00% | – |
| shell:notifications | shell | all | 561 | 251 | 9953 | 18.6 s | 23.3 s | 1.25% | 0.00% | – |
| shell:notifications.unread | shell | all | 560 | 243 | 9510 | 17.8 s | 23.3 s | 0.54% | 0.00% | – |
| shell:organization.switcher | shell | all | 562 | 222 | 9236 | 18.6 s | 23.4 s | 1.07% | 0.00% | – |
| shell:progress.active | shell | all | 559 | 256 | 10.1 s | 18.0 s | 23.6 s | 0.72% | 0.00% | – |
| write.deal.comment:create | write | all | 8 | 622 | 1679 | 1869 | 1917 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | all | 9 | 2459 | 10.0 s | 13.0 s | 13.7 s | 11.11% | 0.00% | – |
| write.deal.create:create | write | all | 8 | 461 | 13.3 s | 13.7 s | 13.8 s | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | all | 25 | 290 | 11.1 s | 14.0 s | 14.6 s | 8.00% | 0.00% | – |
| write.deal.stage:update | write | all | 23 | 2844 | 20.4 s | 25.1 s | 26.3 s | 21.74% | 0.00% | – |
| write.interaction:create | write | all | 51 | 219 | 9405 | 18.8 s | 20.4 s | 3.92% | 0.00% | – |
| write.interaction:note | write | all | 25 | 224 | 16.8 s | 19.5 s | 20.3 s | 8.00% | 0.00% | – |
| write.interaction:timeline | write | all | 49 | 107 | 1017 | 6335 | 10.4 s | 2.04% | 0.00% | – |
| write.person.create:address | write | all | 16 | 210 | 978 | 1313 | 1396 | 0.00% | 0.00% | – |
| write.person.create:create | write | all | 17 | 368 | 23.9 s | 26.4 s | 27.0 s | 5.88% | 0.00% | – |
| write.person.edit:detail | write | all | 31 | 335 | 8234 | 13.7 s | 14.9 s | 3.23% | 0.00% | – |
| write.person.edit:update | write | all | 30 | 757 | 14.0 s | 20.8 s | 22.9 s | 10.00% | 0.00% | – |
| write.tag.assign:assign | write | all | 11 | 117 | 7667 | 10.7 s | 11.4 s | 0.00% | 0.00% | – |
| write.task.complete:complete | write | all | 3 | 398 | 1240 | 1315 | 1334 | 0.00% | 0.00% | – |
| write.task.complete:create | write | all | 2 | 182 | 186 | 186 | 186 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | all | 3 | 137 | 1034 | 1114 | 1134 | 0.00% | 0.00% | – |

### By step

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| login:login | auth | 1 | 22 | 162 | 7688 | 8904 | 9136 | 4.55% | 0.00% | – |
| shell:organization.switcher | shell | 1 | 181 | 226 | 5639 | 7187 | 8954 | 0.00% | 0.00% | – |
| shell:feature.check | shell | 1 | 181 | 184 | 4923 | 7215 | 8722 | 0.00% | 0.00% | – |
| shell:messages.unread | shell | 1 | 181 | 213 | 5343 | 7234 | 8671 | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | 1 | 181 | 250 | 5504 | 7392 | 8896 | 0.00% | 0.00% | – |
| shell:progress.active | shell | 1 | 181 | 279 | 5798 | 7442 | 8982 | 0.00% | 0.00% | – |
| shell:notifications | shell | 1 | 181 | 254 | 5748 | 7381 | 8806 | 0.00% | 0.00% | – |
| shell:ai.actions | shell | 1 | 181 | 187 | 1587 | 5973 | 6244 | 0.00% | 0.00% | – |
| company.360:dictionary.statuses | read | 1 | 20 | 207 | 883 | 1043 | 1083 | 0.00% | 0.00% | over ref |
| company.360:dictionary.sources | read | 1 | 20 | 231 | 6483 | 9508 | 10.3 s | 0.00% | 0.00% | over ref |
| company.360:dictionary.lifecycle-stages | read | 1 | 20 | 224 | 6569 | 9530 | 10.3 s | 0.00% | 0.00% | over ref |
| company.360:roles | read | 1 | 20 | 225 | 6885 | 10.5 s | 11.3 s | 0.00% | 0.00% | over ref |
| company.360:people | read | 1 | 20 | 304 | 6839 | 9707 | 10.4 s | 0.00% | 0.00% | over ref |
| company.360:planned | read | 1 | 20 | 187 | 6939 | 10.7 s | 11.6 s | 0.00% | 0.00% | over ref |
| company.360:detail | read | 1 | 20 | 431 | 8580 | 11.2 s | 11.8 s | 0.00% | 0.00% | over ref |
| company.360:counts | read | 1 | 20 | 160 | 1270 | 3787 | 4416 | 0.00% | 0.00% | over ref |
| company.360:timeline | read | 1 | 20 | 169 | 1707 | 4111 | 4712 | 0.00% | 0.00% | over ref |
| company.360:tab.customer_groups | read | 1 | 7 | 108 | 536 | 682 | 718 | 0.00% | 0.00% | over ref |
| company.360:tab.warranty_claims | read | 1 | 5 | 114 | 128 | 129 | 129 | 0.00% | 0.00% | – |
| login:features | auth | 1 | 10 | 110 | 256 | 302 | 314 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | 1 | 10 | 179 | 3043 | 3771 | 3953 | 0.00% | 0.00% | – |
| people.list:definitions | read | 1 | 51 | 199 | 2431 | 6505 | 6639 | 0.00% | 0.00% | over ref |
| people.list:dictionary.statuses | read | 1 | 51 | 279 | 2551 | 6560 | 6603 | 0.00% | 0.00% | over ref |
| people.list:dictionary.sources | read | 1 | 51 | 285 | 2572 | 6524 | 6528 | 0.00% | 0.00% | over ref |
| people.list:list | read | 1 | 102 | 405 | 6923 | 10.7 s | 11.4 s | 0.00% | 0.00% | over ref |
| people.list:dictionary.lifecycle-stages | read | 1 | 51 | 314 | 2578 | 6545 | 6580 | 0.00% | 0.00% | over ref |
| people.list:perspectives | read | 1 | 51 | 273 | 943 | 3818 | 6602 | 0.00% | 0.00% | over ref |
| people.list:assignable.staff | read | 1 | 51 | 294 | 1043 | 3822 | 6567 | 0.00% | 0.00% | over ref |
| deals.pipeline:pipelines | read | 1 | 14 | 144 | 375 | 540 | 581 | 0.00% | 0.00% | – |
| deals.pipeline:dictionary.currency | read | 1 | 14 | 171 | 451 | 693 | 753 | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | 1 | 14 | 4281 | 4693 | 5020 | 5101 | 0.00% | 0.00% | over ref |
| heavy.bulk.owner:post.100 | heavy | 1 | 3 | 413 | 3342 | 3602 | 3667 | 0.00% | 0.00% | – |
| deals.pipeline:stages | read | 1 | 14 | 170 | 3058 | 6197 | 6981 | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | 1 | 14 | 177 | 2921 | 6198 | 7017 | 0.00% | 0.00% | over ref |
| deals.pipeline:lane | read | 1 | 112 | 269 | 851 | 968 | 976 | 0.00% | 0.00% | over ref |
| company.360:tab.eudr | read | 1 | 5 | 112 | 363 | 411 | 423 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | 1 | 4 | 319 | 388 | 391 | 392 | 0.00% | 0.00% | – |
| write.person.create:create | write | 1 | 6 | 361 | 8463 | 9138 | 9307 | 0.00% | 0.00% | – |
| write.person.create:address | write | 1 | 6 | 210 | 697 | 811 | 839 | 0.00% | 0.00% | – |
| person.360:dictionary.lifecycle-stages | read | 1 | 49 | 208 | 6490 | 8499 | 10.3 s | 0.00% | 0.00% | over ref |
| person.360:dictionary.statuses | read | 1 | 49 | 189 | 6381 | 8507 | 10.3 s | 0.00% | 0.00% | over ref |
| person.360:roles | read | 1 | 49 | 205 | 6492 | 8540 | 10.3 s | 0.00% | 0.00% | over ref |
| person.360:dictionary.sources | read | 1 | 49 | 204 | 6503 | 8502 | 10.3 s | 0.00% | 0.00% | over ref |
| person.360:detail | read | 1 | 49 | 404 | 7819 | 9785 | 11.6 s | 0.00% | 0.00% | over ref |
| person.360:planned | read | 1 | 49 | 226 | 3064 | 8684 | 10.6 s | 0.00% | 0.00% | over ref |
| person.360:counts | read | 1 | 49 | 134 | 1047 | 2602 | 4024 | 0.00% | 0.00% | over ref |
| person.360:timeline | read | 1 | 49 | 198 | 1371 | 2994 | 4307 | 0.00% | 0.00% | over ref |
| person.360:tab.customer_accounts | read | 1 | 8 | 125 | 353 | 412 | 427 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | 1 | 14 | 148 | 684 | 888 | 939 | 0.00% | 0.00% | over ref |
| heavy.deals.summary:stuck | heavy | 1 | 5 | 1325 | 15.9 s | 16.4 s | 16.5 s | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | 1 | 5 | 1331 | 15.9 s | 16.4 s | 16.5 s | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | 1 | 5 | 4773 | 17.3 s | 17.8 s | 18.0 s | 0.00% | 0.00% | – |
| deal.detail:people | read | 1 | 14 | 228 | 852 | 866 | 870 | 0.00% | 0.00% | over ref |
| deal.detail:companies | read | 1 | 14 | 243 | 945 | 1077 | 1110 | 0.00% | 0.00% | over ref |
| deal.detail:comments | read | 1 | 14 | 310 | 995 | 1119 | 1150 | 0.00% | 0.00% | over ref |
| deal.detail:planned | read | 1 | 14 | 375 | 931 | 973 | 983 | 0.00% | 0.00% | over ref |
| deal.detail:detail | read | 1 | 14 | 504 | 1870 | 1932 | 1947 | 0.00% | 0.00% | over ref |
| deal.detail:interactions | read | 1 | 14 | 98.3 | 227 | 291 | 307 | 0.00% | 0.00% | – |
| companies.list:definitions | read | 1 | 19 | 178 | 785 | 809 | 815 | 0.00% | 0.00% | over ref |
| companies.list:dictionary.statuses | read | 1 | 19 | 222 | 837 | 1049 | 1102 | 0.00% | 0.00% | over ref |
| companies.list:dictionary.lifecycle-stages | read | 1 | 19 | 314 | 1336 | 5454 | 6484 | 0.00% | 0.00% | over ref |
| companies.list:dictionary.sources | read | 1 | 19 | 240 | 863 | 1080 | 1134 | 0.00% | 0.00% | over ref |
| search.global:query | read | 1 | 2 | 867 | 1308 | 1348 | 1357 | 0.00% | 0.00% | over ref |
| companies.list:list | read | 1 | 38 | 348 | 4240 | 6365 | 7013 | 0.00% | 0.00% | over ref |
| companies.list:perspectives | read | 1 | 19 | 219 | 4717 | 6064 | 6401 | 0.00% | 0.00% | over ref |
| companies.list:assignable.staff | read | 1 | 19 | 213 | 4408 | 6157 | 6594 | 0.00% | 0.00% | over ref |
| write.person.edit:update | write | 1 | 10 | 1425 | 12.9 s | 15.1 s | 15.7 s | 10.00% | 0.00% | – |
| write.deal.stage:detail | write | 1 | 6 | 2850 | 7755 | 8321 | 8463 | 0.00% | 0.00% | – |
| write.interaction:create | write | 1 | 17 | 222 | 2898 | 3639 | 3824 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | 1 | 17 | 107 | 235 | 256 | 262 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | 1 | 6 | 321 | 7866 | 9136 | 9453 | 16.67% | 0.00% | – |
| company.360:tab.customer_accounts | read | 1 | 4 | 130 | 360 | 391 | 399 | 0.00% | 0.00% | – |
| heavy.deals.map:page | heavy | 1 | 10 | 813 | 977 | 1034 | 1048 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | 1 | 13 | 119 | 2193 | 4126 | 4609 | 0.00% | 0.00% | over ref |
| person.360:tab.companies | read | 1 | 12 | 126 | 476 | 507 | 514 | 0.00% | 0.00% | – |
| person.360:timeline.page | read | 1 | 2 | 305 | 453 | 466 | 469 | 0.00% | 0.00% | – |
| deals.list:pipelines | read | 1 | 7 | 355 | 618 | 627 | 629 | 0.00% | 0.00% | over ref |
| deals.list:perspectives | read | 1 | 7 | 393 | 1111 | 1246 | 1280 | 0.00% | 0.00% | over ref |
| deals.list:definitions | read | 1 | 7 | 384 | 928 | 1024 | 1048 | 0.00% | 0.00% | over ref |
| person.360:tab.tasks | read | 1 | 9 | 155 | 2853 | 4129 | 4448 | 0.00% | 0.00% | over ref |
| deals.list:list | read | 1 | 14 | 568 | 6113 | 9389 | 10.2 s | 0.00% | 0.00% | over ref |
| company.360:tab.changelog | read | 1 | 4 | 175 | 275 | 286 | 289 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | 1 | 4 | 343 | 504 | 509 | 510 | 0.00% | 0.00% | over ref |
| deals.list:summary | read | 1 | 7 | 1361 | 7631 | 9562 | 10.0 s | 0.00% | 0.00% | over ref |
| person.360:tab.changelog | read | 1 | 10 | 105 | 632 | 749 | 779 | 0.00% | 0.00% | over ref |
| write.deal.create:create | write | 1 | 1 | 5199 | 5199 | 5199 | 5199 | 0.00% | 0.00% | – |
| person.360:tab.files | read | 1 | 14 | 109 | 201 | 205 | 206 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | 1 | 9 | 120 | 300 | 346 | 358 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | 1 | 4 | 6262 | 8365 | 8660 | 8734 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | 1 | 2 | 11.3 s | 11.7 s | 11.7 s | 11.7 s | 0.00% | 0.00% | – |
| company.360:tab.files | read | 1 | 3 | 177 | 511 | 541 | 549 | 0.00% | 0.00% | over ref |
| person.360:tab.deals | read | 1 | 9 | 198 | 770 | 878 | 905 | 0.00% | 0.00% | over ref |
| write.interaction:note | write | 1 | 5 | 162 | 6992 | 8346 | 8685 | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | 1 | 5 | 1790 | 9919 | 11.1 s | 11.4 s | 0.00% | 0.00% | – |
| dashboard:layout | read | 1 | 7 | 294 | 734 | 767 | 776 | 0.00% | 0.00% | over ref |
| dashboard:widget.new-customers | read | 1 | 7 | 293 | 627 | 633 | 635 | 0.00% | 0.00% | over ref |
| dashboard:widget.new-deals | read | 1 | 7 | 235 | 578 | 590 | 593 | 0.00% | 0.00% | over ref |
| dashboard:widget.next-interactions | read | 1 | 7 | 239 | 643 | 667 | 673 | 0.00% | 0.00% | over ref |
| dashboard:widget.customer-todos | read | 1 | 7 | 511 | 2872 | 3556 | 3726 | 0.00% | 0.00% | over ref |
| write.deal.comment:detail | write | 1 | 2 | 304 | 341 | 345 | 345 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | 1 | 2 | 160 | 185 | 187 | 188 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | 1 | 4 | 112 | 134 | 135 | 136 | 0.00% | 0.00% | – |
| search.list:unique | read | 1 | 1 | 180 | 180 | 180 | 180 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | 1 | 10 | 423 | 565 | 570 | 571 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | 1 | 1 | 10.5 s | 10.5 s | 10.5 s | 10.5 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | 1 | 3 | 4051 | 11.6 s | 12.3 s | 12.4 s | 0.00% | 0.00% | – |
| shell:notifications | shell | 2 | 227 | 204 | 4224 | 8408 | 9634 | 0.00% | 0.00% | – |
| shell:organization.switcher | shell | 2 | 227 | 187 | 4261 | 8189 | 9610 | 0.00% | 0.00% | – |
| shell:feature.check | shell | 2 | 227 | 146 | 3980 | 8160 | 9535 | 0.00% | 0.00% | – |
| shell:messages.unread | shell | 2 | 227 | 161 | 4044 | 8249 | 9926 | 0.00% | 0.00% | – |
| shell:ai.actions | shell | 2 | 227 | 126 | 1152 | 10.0 s | 10.0 s | 0.00% | 0.00% | – |
| login:login | auth | 2 | 18 | 165 | 4376 | 5410 | 5669 | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | 2 | 227 | 198 | 4156 | 8373 | 9509 | 0.00% | 0.00% | – |
| shell:progress.active | shell | 2 | 227 | 204 | 4295 | 8472 | 9753 | 0.00% | 0.00% | – |
| people.list:definitions | read | 2 | 65 | 201 | 5287 | 10.0 s | 10.2 s | 3.08% | 0.00% | over ref |
| people.list:dictionary.statuses | read | 2 | 65 | 254 | 5427 | 10.0 s | 10.4 s | 3.08% | 0.00% | over ref |
| people.list:dictionary.sources | read | 2 | 65 | 258 | 5407 | 10.4 s | 10.4 s | 0.00% | 0.00% | over ref |
| heavy.encrypted.sort:deals.title | heavy | 2 | 1 | 9464 | 9464 | 9464 | 9464 | 0.00% | 0.00% | – |
| people.list:dictionary.lifecycle-stages | read | 2 | 65 | 254 | 5520 | 10.4 s | 10.4 s | 0.00% | 0.00% | over ref |
| people.list:assignable.staff | read | 2 | 65 | 265 | 841 | 3052 | 6633 | 0.00% | 0.00% | over ref |
| heavy.deals.summary:stuck | heavy | 2 | 12 | 1238 | 11.9 s | 12.6 s | 12.8 s | 0.00% | 0.00% | – |
| people.list:list | read | 2 | 130 | 321 | 8646 | 11.6 s | 12.7 s | 1.54% | 0.00% | over ref |
| heavy.deals.summary:needsAttention | heavy | 2 | 12 | 1273 | 12.0 s | 12.7 s | 12.9 s | 0.00% | 0.00% | – |
| person.360:dictionary.statuses | read | 2 | 68 | 169 | 1226 | 2219 | 3494 | 0.00% | 0.00% | over ref |
| people.list:perspectives | read | 2 | 65 | 212 | 672 | 1031 | 1125 | 0.00% | 0.00% | over ref |
| person.360:dictionary.sources | read | 2 | 68 | 178 | 1111 | 2486 | 4154 | 0.00% | 0.00% | over ref |
| deals.list:definitions | read | 2 | 11 | 151 | 989 | 1226 | 1286 | 0.00% | 0.00% | over ref |
| deals.list:pipelines | read | 2 | 11 | 151 | 995 | 1288 | 1362 | 0.00% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | 2 | 68 | 180 | 1140 | 2352 | 3900 | 0.00% | 0.00% | over ref |
| person.360:roles | read | 2 | 68 | 179 | 1103 | 2336 | 3964 | 0.00% | 0.00% | over ref |
| deals.list:perspectives | read | 2 | 11 | 175 | 1223 | 1718 | 1841 | 0.00% | 0.00% | over ref |
| person.360:counts | read | 2 | 68 | 130 | 568 | 789 | 838 | 0.00% | 0.00% | over ref |
| person.360:planned | read | 2 | 68 | 182 | 1015 | 2169 | 3931 | 0.00% | 0.00% | over ref |
| deals.list:list | read | 2 | 22 | 457 | 3917 | 5010 | 5282 | 0.00% | 0.00% | over ref |
| person.360:detail | read | 2 | 68 | 294 | 2081 | 3166 | 3956 | 0.00% | 0.00% | over ref |
| login:features | auth | 2 | 6 | 119 | 684 | 829 | 866 | 0.00% | 0.00% | – |
| person.360:timeline | read | 2 | 68 | 186 | 773 | 1073 | 1279 | 0.00% | 0.00% | over ref |
| person.360:tab.customer_accounts | read | 2 | 11 | 101 | 282 | 331 | 344 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | 2 | 10 | 127 | 356 | 405 | 417 | 0.00% | 0.00% | – |
| companies.list:definitions | read | 2 | 25 | 178 | 8082 | 9922 | 9961 | 4.00% | 0.00% | over ref |
| companies.list:dictionary.sources | read | 2 | 25 | 207 | 8060 | 9839 | 9857 | 8.00% | 0.00% | over ref |
| companies.list:dictionary.statuses | read | 2 | 25 | 213 | 8086 | 9812 | 9816 | 8.00% | 0.00% | over ref |
| companies.list:list | read | 2 | 50 | 260 | 9131 | 14.6 s | 19.1 s | 4.00% | 0.00% | over ref |
| person.360:tab.changelog | read | 2 | 17 | 125 | 256 | 273 | 277 | 0.00% | 0.00% | – |
| companies.list:dictionary.lifecycle-stages | read | 2 | 25 | 212 | 8068 | 10.2 s | 10.4 s | 4.00% | 0.00% | over ref |
| heavy.deals.summary:summary | heavy | 2 | 12 | 1203 | 13.0 s | 13.6 s | 13.7 s | 0.00% | 0.00% | – |
| companies.list:assignable.staff | read | 2 | 25 | 207 | 960 | 1010 | 1024 | 0.00% | 0.00% | over ref |
| companies.list:perspectives | read | 2 | 25 | 208 | 1002 | 1073 | 1085 | 0.00% | 0.00% | over ref |
| deals.list:summary | read | 2 | 11 | 761 | 2802 | 3433 | 3591 | 0.00% | 0.00% | over ref |
| person.360:tab.deals | read | 2 | 15 | 268 | 661 | 713 | 726 | 0.00% | 0.00% | over ref |
| write.deal.create:create | write | 2 | 4 | 339 | 10.5 s | 11.9 s | 12.2 s | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | 2 | 16 | 112 | 269 | 338 | 355 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | 2 | 20 | 110 | 367 | 626 | 690 | 0.00% | 0.00% | – |
| company.360:dictionary.sources | read | 2 | 27 | 162 | 612 | 704 | 724 | 0.00% | 0.00% | over ref |
| company.360:dictionary.statuses | read | 2 | 27 | 149 | 566 | 667 | 698 | 0.00% | 0.00% | over ref |
| company.360:dictionary.lifecycle-stages | read | 2 | 27 | 167 | 584 | 702 | 732 | 0.00% | 0.00% | over ref |
| company.360:roles | read | 2 | 27 | 151 | 575 | 828 | 902 | 0.00% | 0.00% | over ref |
| company.360:people | read | 2 | 27 | 235 | 735 | 865 | 904 | 0.00% | 0.00% | over ref |
| write.task.complete:tasks | write | 2 | 3 | 137 | 1034 | 1114 | 1134 | 0.00% | 0.00% | – |
| company.360:detail | read | 2 | 27 | 304 | 1327 | 1639 | 1708 | 0.00% | 0.00% | over ref |
| company.360:counts | read | 2 | 27 | 135 | 670 | 3016 | 3810 | 0.00% | 0.00% | over ref |
| company.360:planned | read | 2 | 27 | 161 | 852 | 3087 | 3848 | 0.00% | 0.00% | over ref |
| company.360:timeline | read | 2 | 27 | 159 | 871 | 3333 | 4172 | 0.00% | 0.00% | over ref |
| company.360:tab.files | read | 2 | 5 | 99.4 | 193 | 212 | 216 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | 2 | 6 | 111 | 144 | 152 | 153 | 0.00% | 0.00% | – |
| write.task.complete:create | write | 2 | 2 | 182 | 186 | 186 | 186 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | 2 | 3 | 398 | 1240 | 1315 | 1334 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | 2 | 17 | 114 | 435 | 672 | 731 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | 2 | 15 | 126 | 273 | 407 | 440 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | 2 | 14 | 102 | 204 | 241 | 250 | 0.00% | 0.00% | – |
| deals.pipeline:dictionary.currency | read | 2 | 14 | 179 | 1964 | 4158 | 4706 | 0.00% | 0.00% | over ref |
| deals.pipeline:companies | read | 2 | 14 | 4009 | 4582 | 4665 | 4686 | 0.00% | 0.00% | over ref |
| deals.pipeline:stages | read | 2 | 14 | 215 | 3796 | 8543 | 9729 | 7.14% | 0.00% | over ref |
| deals.pipeline:aggregate | read | 2 | 14 | 235 | 3819 | 8566 | 9753 | 7.14% | 0.00% | over ref |
| deals.pipeline:lane | read | 2 | 110 | 288 | 908 | 1052 | 1056 | 0.00% | 0.00% | over ref |
| write.interaction:note | write | 2 | 5 | 282 | 577 | 632 | 646 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | 2 | 9 | 128 | 253 | 282 | 289 | 0.00% | 0.00% | – |
| write.interaction:create | write | 2 | 25 | 188 | 8803 | 9422 | 9438 | 8.00% | 0.00% | – |
| company.360:tab.deals | read | 2 | 9 | 285 | 376 | 404 | 412 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | 2 | 23 | 104 | 239 | 287 | 300 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | 2 | 5 | 109 | 186 | 201 | 205 | 0.00% | 0.00% | – |
| deal.detail:people | read | 2 | 14 | 182 | 1716 | 1885 | 1927 | 0.00% | 0.00% | over ref |
| deal.detail:companies | read | 2 | 14 | 185 | 1667 | 1879 | 1932 | 0.00% | 0.00% | over ref |
| deal.detail:comments | read | 2 | 14 | 245 | 1719 | 2069 | 2156 | 0.00% | 0.00% | over ref |
| deal.detail:planned | read | 2 | 14 | 330 | 1551 | 1601 | 1613 | 0.00% | 0.00% | over ref |
| deal.detail:detail | read | 2 | 14 | 398 | 2760 | 3138 | 3233 | 0.00% | 0.00% | over ref |
| deal.detail:interactions | read | 2 | 14 | 139 | 241 | 312 | 330 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | 2 | 10 | 144 | 640 | 738 | 762 | 0.00% | 0.00% | over ref |
| person.360:tab.files | read | 2 | 15 | 104 | 224 | 273 | 285 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | 2 | 16 | 265 | 6904 | 10.1 s | 10.9 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | 2 | 2 | 12.3 s | 13.8 s | 13.9 s | 13.9 s | 0.00% | 0.00% | – |
| write.person.edit:update | write | 2 | 16 | 372 | 10.3 s | 11.5 s | 11.8 s | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | 2 | 6 | 116 | 121 | 121 | 121 | 0.00% | 0.00% | – |
| heavy.deals.map:page | heavy | 2 | 20 | 990 | 3693 | 4023 | 4105 | 0.00% | 0.00% | – |
| write.person.create:create | write | 2 | 9 | 278 | 7023 | 9390 | 9982 | 0.00% | 0.00% | – |
| write.person.create:address | write | 2 | 9 | 148 | 515 | 582 | 599 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | 2 | 5 | 153 | 594 | 674 | 694 | 0.00% | 0.00% | over ref |
| company.360:tab.eudr | read | 2 | 4 | 105 | 227 | 243 | 246 | 0.00% | 0.00% | – |
| dashboard:layout | read | 2 | 3 | 123 | 1522 | 1646 | 1677 | 0.00% | 0.00% | over ref |
| dashboard:widget.new-customers | read | 2 | 3 | 164 | 1252 | 1348 | 1373 | 0.00% | 0.00% | over ref |
| dashboard:widget.new-deals | read | 2 | 3 | 139 | 1128 | 1216 | 1238 | 0.00% | 0.00% | over ref |
| dashboard:widget.next-interactions | read | 2 | 3 | 158 | 1028 | 1105 | 1125 | 0.00% | 0.00% | over ref |
| dashboard:widget.customer-todos | read | 2 | 3 | 238 | 1320 | 1416 | 1440 | 0.00% | 0.00% | over ref |
| person.360:timeline.page | read | 2 | 4 | 135 | 147 | 148 | 148 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | 2 | 9 | 266 | 2183 | 2802 | 2956 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | 2 | 9 | 902 | 4940 | 5437 | 5562 | 11.11% | 0.00% | – |
| write.deal.comment:detail | write | 2 | 4 | 3292 | 4509 | 4564 | 4577 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | 2 | 4 | 657 | 1187 | 1228 | 1238 | 0.00% | 0.00% | – |
| company.360:timeline.page | read | 2 | 2 | 360 | 586 | 606 | 611 | 0.00% | 0.00% | over ref |
| company.360:tab.customer_accounts | read | 2 | 1 | 113 | 113 | 113 | 113 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | 2 | 10 | 532 | 687 | 731 | 742 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | 2 | 3 | 3826 | 3923 | 3932 | 3934 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | 2 | 2 | 10.7 s | 10.7 s | 10.7 s | 10.7 s | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.100 | heavy | 2 | 2 | 320 | 514 | 531 | 535 | 0.00% | 0.00% | – |
| search.global:query | read | 2 | 3 | 4684 | 6498 | 6659 | 6699 | 0.00% | 0.00% | over ref |
| search.list:common | read | 2 | 1 | 2184 | 2184 | 2184 | 2184 | 0.00% | 0.00% | over ref |
| login:login | auth | 3 | 23 | 1586 | 17.0 s | 18.8 s | 19.2 s | 13.04% | 0.00% | – |
| shell:feature.check | shell | 3 | 154 | 826 | 14.4 s | 18.7 s | 19.3 s | 5.84% | 0.00% | – |
| shell:messages.unread | shell | 3 | 154 | 895 | 15.8 s | 18.8 s | 19.4 s | 2.60% | 0.00% | – |
| shell:organization.switcher | shell | 3 | 154 | 1145 | 17.3 s | 19.7 s | 23.4 s | 3.90% | 0.00% | – |
| shell:notifications | shell | 3 | 153 | 1148 | 17.1 s | 19.6 s | 23.3 s | 4.58% | 0.00% | – |
| shell:progress.active | shell | 3 | 151 | 1474 | 17.5 s | 20.7 s | 23.6 s | 2.65% | 0.00% | – |
| shell:notifications.unread | shell | 3 | 152 | 1096 | 16.9 s | 20.4 s | 23.3 s | 1.97% | 0.00% | – |
| shell:ai.actions | shell | 3 | 152 | 837 | 10.7 s | 10.9 s | 13.6 s | 11.18% | 0.00% | – |
| people.list:definitions | read | 3 | 35 | 503 | 10.2 s | 10.9 s | 11.0 s | 2.86% | 0.00% | over ref |
| people.list:list | read | 3 | 67 | 1909 | 18.8 s | 23.5 s | 24.8 s | 5.97% | 0.00% | over ref |
| people.list:dictionary.sources | read | 3 | 35 | 961 | 9882 | 12.3 s | 13.5 s | 5.71% | 0.00% | over ref |
| people.list:perspectives | read | 3 | 35 | 1095 | 8563 | 16.9 s | 19.7 s | 0.00% | 0.00% | over ref |
| people.list:assignable.staff | read | 3 | 35 | 1032 | 6930 | 16.4 s | 19.5 s | 0.00% | 0.00% | over ref |
| people.list:dictionary.lifecycle-stages | read | 3 | 35 | 982 | 9792 | 12.8 s | 14.3 s | 5.71% | 0.00% | over ref |
| people.list:dictionary.statuses | read | 3 | 36 | 1004 | 10.0 s | 13.1 s | 14.8 s | 11.11% | 0.00% | over ref |
| company.360:dictionary.statuses | read | 3 | 21 | 1162 | 5323 | 9322 | 10.3 s | 4.76% | 0.00% | over ref |
| company.360:dictionary.sources | read | 3 | 21 | 1129 | 5436 | 9158 | 10.1 s | 4.76% | 0.00% | over ref |
| company.360:dictionary.lifecycle-stages | read | 3 | 21 | 1180 | 5447 | 10.0 s | 11.2 s | 0.00% | 0.00% | over ref |
| company.360:detail | read | 3 | 21 | 2616 | 21.5 s | 22.6 s | 22.9 s | 9.52% | 0.00% | over ref |
| company.360:roles | read | 3 | 21 | 995 | 4512 | 9126 | 10.3 s | 4.76% | 0.00% | over ref |
| company.360:planned | read | 3 | 21 | 802 | 10.2 s | 11.0 s | 11.1 s | 4.76% | 0.00% | over ref |
| company.360:people | read | 3 | 21 | 1292 | 9876 | 11.1 s | 11.5 s | 4.76% | 0.00% | over ref |
| company.360:timeline | read | 3 | 21 | 894 | 10.1 s | 11.0 s | 11.2 s | 4.76% | 0.00% | over ref |
| company.360:counts | read | 3 | 21 | 621 | 10.1 s | 10.6 s | 10.7 s | 4.76% | 0.00% | over ref |
| company.360:tab.customer_accounts | read | 3 | 2 | 100 | 107 | 107 | 107 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | 3 | 6 | 1047 | 8191 | 10.0 s | 10.5 s | 0.00% | 0.00% | over ref |
| person.360:dictionary.statuses | read | 3 | 42 | 325 | 5354 | 10.3 s | 10.3 s | 4.76% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | 3 | 42 | 366 | 5310 | 10.2 s | 10.3 s | 4.76% | 0.00% | over ref |
| person.360:dictionary.sources | read | 3 | 42 | 337 | 5369 | 10.6 s | 10.8 s | 2.38% | 0.00% | over ref |
| person.360:detail | read | 3 | 42 | 740 | 12.5 s | 18.4 s | 22.3 s | 4.76% | 0.00% | over ref |
| person.360:roles | read | 3 | 42 | 384 | 5377 | 10.0 s | 10.1 s | 4.76% | 0.00% | over ref |
| person.360:planned | read | 3 | 42 | 468 | 4067 | 8969 | 11.5 s | 0.00% | 0.00% | over ref |
| person.360:timeline | read | 3 | 42 | 448 | 5305 | 8920 | 11.2 s | 0.00% | 0.00% | over ref |
| person.360:counts | read | 3 | 42 | 312 | 3906 | 8491 | 10.7 s | 0.00% | 0.00% | over ref |
| person.360:tab.companies | read | 3 | 14 | 582 | 10.9 s | 13.2 s | 13.8 s | 7.14% | 0.00% | over ref |
| person.360:tab.customer_groups | read | 3 | 11 | 152 | 1840 | 2071 | 2129 | 0.00% | 0.00% | over ref |
| login:features | auth | 3 | 13 | 2115 | 8013 | 10.1 s | 10.6 s | 7.69% | 0.00% | – |
| write.interaction:note | write | 3 | 15 | 3169 | 17.9 s | 19.8 s | 20.3 s | 13.33% | 0.00% | – |
| write.interaction:create | write | 3 | 9 | 229 | 19.2 s | 20.2 s | 20.4 s | 0.00% | 0.00% | – |
| person.360:tab.files | read | 3 | 9 | 246 | 1290 | 1403 | 1431 | 0.00% | 0.00% | over ref |
| person.360:tab.deals | read | 3 | 10 | 218 | 506 | 654 | 691 | 0.00% | 0.00% | over ref |
| write.interaction:timeline | write | 3 | 9 | 128 | 7013 | 9725 | 10.4 s | 11.11% | 0.00% | – |
| write.deal.stage:detail | write | 3 | 10 | 640 | 13.4 s | 14.4 s | 14.6 s | 20.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | 3 | 2 | 6277 | 6323 | 6327 | 6328 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | 3 | 14 | 837 | 2788 | 2910 | 2940 | 0.00% | 0.00% | over ref |
| deals.pipeline:companies | read | 3 | 14 | 3718 | 5776 | 6144 | 6235 | 0.00% | 0.00% | over ref |
| deals.pipeline:dictionary.currency | read | 3 | 14 | 1205 | 4049 | 4557 | 4684 | 0.00% | 0.00% | over ref |
| heavy.deals.summary:stuck | heavy | 3 | 7 | 4566 | 9100 | 9402 | 9477 | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | 3 | 7 | 4630 | 9100 | 9403 | 9479 | 0.00% | 0.00% | – |
| deals.pipeline:aggregate | read | 3 | 14 | 583 | 5599 | 10.2 s | 11.3 s | 0.00% | 0.00% | over ref |
| deals.pipeline:stages | read | 3 | 14 | 603 | 5672 | 10.2 s | 11.3 s | 0.00% | 0.00% | over ref |
| heavy.deals.map:page | heavy | 3 | 21 | 3263 | 15.4 s | 19.3 s | 20.3 s | 4.76% | 0.00% | – |
| deals.pipeline:lane | read | 3 | 112 | 723 | 6781 | 13.6 s | 13.7 s | 1.79% | 0.00% | over ref |
| person.360:tab.warranty_claims | read | 3 | 8 | 422 | 4220 | 5257 | 5516 | 0.00% | 0.00% | over ref |
| company.360:tab.tasks | read | 3 | 4 | 811 | 3869 | 4282 | 4385 | 0.00% | 0.00% | over ref |
| person.360:tab.addresses | read | 3 | 11 | 160 | 4950 | 8406 | 9270 | 9.09% | 0.00% | over ref |
| heavy.encrypted.sort:companies.name | heavy | 3 | 1 | 13.8 s | 13.8 s | 13.8 s | 13.8 s | 0.00% | 0.00% | – |
| company.360:tab.eudr | read | 3 | 6 | 5575 | 12.8 s | 13.3 s | 13.4 s | 16.67% | 0.00% | over ref |
| company.360:tab.changelog | read | 3 | 8 | 179 | 9071 | 12.5 s | 13.4 s | 0.00% | 0.00% | over ref |
| company.360:tab.deals | read | 3 | 3 | 10.1 s | 13.8 s | 14.1 s | 14.2 s | 33.33% | 0.00% | over ref |
| heavy.encrypted.sort:people.primaryEmail | heavy | 3 | 6 | 17.6 s | 22.9 s | 23.6 s | 23.8 s | 0.00% | 0.00% | – |
| companies.list:list | read | 3 | 22 | 500 | 11.0 s | 12.0 s | 12.2 s | 4.55% | 0.00% | over ref |
| heavy.calendar.month:page | heavy | 3 | 3 | 10.3 s | 11.2 s | 11.3 s | 11.3 s | 66.67% | 0.00% | – |
| companies.list:definitions | read | 3 | 13 | 1533 | 10.6 s | 11.5 s | 11.7 s | 15.38% | 0.00% | over ref |
| companies.list:dictionary.statuses | read | 3 | 13 | 2089 | 10.5 s | 11.2 s | 11.4 s | 15.38% | 0.00% | over ref |
| companies.list:dictionary.sources | read | 3 | 13 | 2255 | 10.4 s | 11.1 s | 11.2 s | 15.38% | 0.00% | over ref |
| companies.list:dictionary.lifecycle-stages | read | 3 | 13 | 2246 | 10.2 s | 10.9 s | 11.1 s | 15.38% | 0.00% | over ref |
| companies.list:assignable.staff | read | 3 | 12 | 1147 | 6342 | 9339 | 10.1 s | 8.33% | 0.00% | over ref |
| person.360:tab.customer_accounts | read | 3 | 8 | 342 | 3616 | 4768 | 5056 | 25.00% | 0.00% | over ref |
| companies.list:perspectives | read | 3 | 12 | 1052 | 8126 | 10.8 s | 11.4 s | 0.00% | 0.00% | over ref |
| person.360:tab.changelog | read | 3 | 7 | 325 | 4297 | 5393 | 5668 | 0.00% | 0.00% | over ref |
| heavy.deals.summary:summary | heavy | 3 | 7 | 10.8 s | 35.4 s | 37.5 s | 38.0 s | 0.00% | 0.00% | – |
| deal.detail:planned | read | 3 | 12 | 581 | 10.0 s | 10.0 s | 10.1 s | 25.00% | 0.00% | over ref |
| deal.detail:people | read | 3 | 11 | 364 | 10.7 s | 11.2 s | 11.4 s | 9.09% | 0.00% | over ref |
| write.deal.create:create | write | 3 | 3 | 428 | 12.5 s | 13.6 s | 13.8 s | 0.00% | 0.00% | – |
| deal.detail:companies | read | 3 | 11 | 362 | 6425 | 9168 | 9853 | 9.09% | 0.00% | over ref |
| deal.detail:comments | read | 3 | 11 | 468 | 6921 | 9955 | 10.7 s | 0.00% | 0.00% | over ref |
| write.deal.comment:detail | write | 3 | 3 | 4311 | 12.7 s | 13.5 s | 13.7 s | 33.33% | 0.00% | – |
| write.person.edit:detail | write | 3 | 5 | 2714 | 12.6 s | 14.4 s | 14.9 s | 20.00% | 0.00% | – |
| write.deal.stage:update | write | 3 | 8 | 10.5 s | 24.5 s | 25.9 s | 26.3 s | 37.50% | 0.00% | – |
| deal.detail:detail | read | 3 | 12 | 1098 | 17.0 s | 21.7 s | 22.9 s | 8.33% | 0.00% | over ref |
| company.360:tab.addresses | read | 3 | 3 | 921 | 1291 | 1324 | 1333 | 0.00% | 0.00% | over ref |
| deal.detail:interactions | read | 3 | 11 | 161 | 1204 | 1400 | 1449 | 0.00% | 0.00% | over ref |
| write.deal.comment:create | write | 3 | 2 | 1373 | 1862 | 1906 | 1917 | 0.00% | 0.00% | – |
| dashboard:widget.new-customers | read | 3 | 8 | 538 | 10.6 s | 10.9 s | 10.9 s | 12.50% | 0.00% | over ref |
| dashboard:layout | read | 3 | 8 | 551 | 10.5 s | 10.8 s | 10.8 s | 25.00% | 0.00% | over ref |
| dashboard:widget.new-deals | read | 3 | 8 | 463 | 10.3 s | 10.5 s | 10.5 s | 25.00% | 0.00% | over ref |
| dashboard:widget.customer-todos | read | 3 | 8 | 2638 | 16.8 s | 19.0 s | 19.5 s | 12.50% | 0.00% | over ref |
| dashboard:widget.next-interactions | read | 3 | 8 | 505 | 16.2 s | 18.7 s | 19.3 s | 25.00% | 0.00% | over ref |
| company.360:tab.customer_groups | read | 3 | 4 | 429 | 9805 | 11.1 s | 11.4 s | 0.00% | 0.00% | over ref |
| heavy.bulk.owner:post.100 | heavy | 3 | 2 | 1746 | 2566 | 2638 | 2657 | 0.00% | 0.00% | – |
| search.list:prefix | read | 3 | 1 | 2112 | 2112 | 2112 | 2112 | 0.00% | 0.00% | over ref |
| search.global:query | read | 3 | 2 | 1554 | 2687 | 2788 | 2813 | 0.00% | 0.00% | over ref |
| deals.list:definitions | read | 3 | 5 | 865 | 1408 | 1515 | 1542 | 0.00% | 0.00% | over ref |
| deals.list:pipelines | read | 3 | 5 | 924 | 1729 | 1869 | 1904 | 0.00% | 0.00% | over ref |
| deals.list:list | read | 3 | 9 | 440 | 5621 | 5668 | 5679 | 0.00% | 0.00% | over ref |
| deals.list:perspectives | read | 3 | 5 | 1162 | 4772 | 5087 | 5166 | 0.00% | 0.00% | over ref |
| company.360:tab.files | read | 3 | 6 | 180 | 8083 | 9931 | 10.4 s | 0.00% | 0.00% | over ref |
| person.360:timeline.page | read | 3 | 3 | 586 | 1355 | 1423 | 1441 | 0.00% | 0.00% | over ref |
| company.360:timeline.page | read | 3 | 1 | 1248 | 1248 | 1248 | 1248 | 0.00% | 0.00% | over ref |
| deals.list:summary | read | 3 | 5 | 10.5 s | 28.9 s | 28.9 s | 29.0 s | 0.00% | 0.00% | over ref |
| write.person.edit:update | write | 3 | 4 | 11.6 s | 21.2 s | 22.5 s | 22.9 s | 50.00% | 0.00% | – |
| person.360:tab.tasks | read | 3 | 6 | 158 | 1090 | 1240 | 1277 | 0.00% | 0.00% | over ref |
| write.person.create:create | write | 3 | 2 | 25.1 s | 26.8 s | 26.9 s | 27.0 s | 50.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | 3 | 1 | 15.0 s | 15.0 s | 15.0 s | 15.0 s | 0.00% | 0.00% | – |
| write.person.create:address | write | 3 | 1 | 1396 | 1396 | 1396 | 1396 | 0.00% | 0.00% | – |

## 4. Journeys and Web Vitals

| Journey | Count | p50 ms | p95 ms | Max ms |
|---|---|---|---|---|
| company.360 | 68 | 1001 | 19.9 s | 25.1 s |
| heavy.bulk.owner | 7 | 539 | 3368 | 3671 |
| write.person.create | 17 | 623 | 24.2 s | 28.4 s |
| person.360 | 159 | 864 | 17.1 s | 30.3 s |
| heavy.deals.summary | 24 | 4994 | 27.7 s | 38.0 s |
| people.list | 147 | 3701 | 22.2 s | 26.0 s |
| deals.pipeline | 39 | 6780 | 27.6 s | 34.9 s |
| search.global | 7 | 2814 | 6096 | 6701 |
| write.person.edit | 31 | 4336 | 16.2 s | 26.4 s |
| write.interaction | 76 | 337 | 17.5 s | 21.9 s |
| write.deal.stage | 25 | 5829 | 20.8 s | 26.6 s |
| heavy.deals.map | 11 | 4869 | 23.3 s | 23.6 s |
| companies.list | 54 | 4337 | 19.2 s | 27.7 s |
| deals.list | 22 | 2248 | 28.8 s | 35.2 s |
| write.deal.create | 8 | 463 | 13.3 s | 13.8 s |
| heavy.encrypted.sort | 28 | 10.5 s | 20.1 s | 23.8 s |
| write.tag.assign | 11 | 119 | 7669 | 11.4 s |
| dashboard | 17 | 2152 | 20.5 s | 22.6 s |
| write.deal.comment | 9 | 3363 | 10.7 s | 13.7 s |
| search.list | 3 | 2115 | 2179 | 2186 |
| heavy.calendar.month | 6 | 2728 | 15.0 s | 16.2 s |
| write.task.complete | 3 | 723 | 2295 | 2470 |

Reference: LCP < 2500 ms, INP < 200 ms, CLS < 0.1.

_No data._

## 5. Resources by window

| Metric | Series | Window | Avg | Peak |
|---|---|---|---|---|
| CPU cores | app | run | 0.61 | 1.12 |
| CPU cores | app | step 1 | 0.60 | 0.77 |
| CPU cores | app | step 2 | 0.60 | 0.86 |
| CPU cores | app | step 3 | 0.90 | 1.12 |
| CPU cores | meilisearch | run | 0.12 | 0.36 |
| CPU cores | meilisearch | step 1 | 0.11 | 0.31 |
| CPU cores | meilisearch | step 2 | 0.12 | 0.31 |
| CPU cores | meilisearch | step 3 | 0.18 | 0.36 |
| CPU cores | monitoring (sum) | run | 0.10 | 0.17 |
| CPU cores | monitoring (sum) | step 1 | 0.10 | 0.14 |
| CPU cores | monitoring (sum) | step 2 | 0.10 | 0.13 |
| CPU cores | monitoring (sum) | step 3 | 0.09 | 0.12 |
| CPU cores | postgres | run | 0.33 | 0.66 |
| CPU cores | postgres | step 1 | 0.29 | 0.43 |
| CPU cores | postgres | step 2 | 0.37 | 0.53 |
| CPU cores | postgres | step 3 | 0.43 | 0.66 |
| CPU cores | redis | run | 0.01 | 0.02 |
| CPU cores | redis | step 1 | 0.01 | 0.02 |
| CPU cores | redis | step 2 | 0.01 | 0.02 |
| CPU cores | redis | step 3 | 0.02 | 0.02 |
| CPU cores | tls | run | 0.01 | 0.02 |
| CPU cores | tls | step 1 | 0.01 | 0.01 |
| CPU cores | tls | step 2 | 0.01 | 0.02 |
| CPU cores | tls | step 3 | 0.02 | 0.02 |
| CPU cores | worker | run | 0.11 | 0.65 |
| CPU cores | worker | step 1 | 0.10 | 0.25 |
| CPU cores | worker | step 2 | 0.07 | 0.27 |
| CPU cores | worker | step 3 | 0.13 | 0.27 |
| Working set | app | run | 1.6 GiB | 2.5 GiB |
| Working set | app | step 1 | 1.5 GiB | 2.4 GiB |
| Working set | app | step 2 | 1.4 GiB | 1.5 GiB |
| Working set | app | step 3 | 1.5 GiB | 1.7 GiB |
| Working set | meilisearch | run | 1.1 GiB | 1.4 GiB |
| Working set | meilisearch | step 1 | 1.1 GiB | 1.2 GiB |
| Working set | meilisearch | step 2 | 1.3 GiB | 1.3 GiB |
| Working set | meilisearch | step 3 | 1.4 GiB | 1.4 GiB |
| Working set | monitoring (sum) | run | 1.2 GiB | 1.3 GiB |
| Working set | monitoring (sum) | step 1 | 1.2 GiB | 1.2 GiB |
| Working set | monitoring (sum) | step 2 | 1.2 GiB | 1.3 GiB |
| Working set | monitoring (sum) | step 3 | 1.2 GiB | 1.2 GiB |
| Working set | postgres | run | 2.3 GiB | 2.5 GiB |
| Working set | postgres | step 1 | 2.3 GiB | 2.4 GiB |
| Working set | postgres | step 2 | 2.3 GiB | 2.5 GiB |
| Working set | postgres | step 3 | 2.4 GiB | 2.5 GiB |
| Working set | redis | run | 19.6 MiB | 26.4 MiB |
| Working set | redis | step 1 | 17.1 MiB | 19.0 MiB |
| Working set | redis | step 2 | 22.0 MiB | 23.9 MiB |
| Working set | redis | step 3 | 24.6 MiB | 26.4 MiB |
| Working set | scheduler | run | 2.5 MiB | 2.5 MiB |
| Working set | scheduler | step 1 | 2.5 MiB | 2.5 MiB |
| Working set | tls | run | 40.0 MiB | 47.5 MiB |
| Working set | tls | step 1 | 39.1 MiB | 41.6 MiB |
| Working set | tls | step 2 | 39.4 MiB | 41.8 MiB |
| Working set | tls | step 3 | 42.3 MiB | 47.5 MiB |
| Working set | worker | run | 601.5 MiB | 1.5 GiB |
| Working set | worker | step 1 | 498.5 MiB | 663.2 MiB |
| Working set | worker | step 2 | 544.1 MiB | 610.9 MiB |
| Working set | worker | step 3 | 495.1 MiB | 638.4 MiB |
| DB pool used | om-app | run | 0 | 0 |
| DB pool used | om-app | step 1 | 0 | 0 |
| DB pool used | om-app | step 2 | 0 | 0 |
| DB pool used | om-app | step 3 | 0 | 0 |
| DB pool used | om-worker | run | 0 | 0 |
| DB pool used | om-worker | step 1 | 0 | 0 |
| DB pool used | om-worker | step 2 | 0 | 0 |
| DB pool used | om-worker | step 3 | 0 | 0 |
| DB pool pending | om-app | run | 0 | 0 |
| DB pool pending | om-app | step 1 | 0 | 0 |
| DB pool pending | om-app | step 2 | 0 | 0 |
| DB pool pending | om-app | step 3 | 0 | 0 |
| DB pool pending | om-worker | run | 0 | 0 |
| DB pool pending | om-worker | step 1 | 0 | 0 |
| DB pool pending | om-worker | step 2 | 0 | 0 |
| DB pool pending | om-worker | step 3 | 0 | 0 |
| DB pool wait p95 | om-app | run | 1017 ms | 8500 ms |
| DB pool wait p95 | om-app | step 1 | 188 ms | 394 ms |
| DB pool wait p95 | om-app | step 2 | 2069 ms | 8500 ms |
| DB pool wait p95 | om-app | step 3 | 947 ms | 2875 ms |
| DB pool wait p95 | om-worker | run | 5.1 ms | 10.0 ms |
| DB pool wait p95 | om-worker | step 1 | 5.1 ms | 10.0 ms |
| DB pool wait p95 | om-worker | step 2 | 4.7 ms | 8.8 ms |
| DB pool wait p95 | om-worker | step 3 | 2.4 ms | 6.4 ms |
| Event loop utilization | om-app | run | 52.4% | 100.0% |
| Event loop utilization | om-app | step 1 | 46.6% | 64.2% |
| Event loop utilization | om-app | step 2 | 51.0% | 81.0% |
| Event loop utilization | om-app | step 3 | 84.0% | 100.0% |
| Event loop utilization | om-worker | run | 1.7% | 3.5% |
| Event loop utilization | om-worker | step 1 | 2.2% | 3.5% |
| Event loop utilization | om-worker | step 2 | 1.4% | 3.0% |
| Event loop utilization | om-worker | step 3 | 1.4% | 3.0% |
| Event loop delay p99 | om-app | run | 62.8 ms | 137 ms |
| Event loop delay p99 | om-app | step 1 | 56.7 ms | 86.2 ms |
| Event loop delay p99 | om-app | step 2 | 58.1 ms | 94.5 ms |
| Event loop delay p99 | om-app | step 3 | 93.3 ms | 137 ms |
| Event loop delay p99 | om-worker | run | 21.1 ms | 21.3 ms |
| Event loop delay p99 | om-worker | step 1 | 21.2 ms | 21.3 ms |
| Event loop delay p99 | om-worker | step 2 | 21.1 ms | 21.2 ms |
| Event loop delay p99 | om-worker | step 3 | 20.8 ms | 21.2 ms |
| V8 heap used | om-app | run | 1.2 GiB | 1.9 GiB |
| V8 heap used | om-app | step 1 | 1.5 GiB | 1.9 GiB |
| V8 heap used | om-app | step 2 | 868.2 MiB | 954.6 MiB |
| V8 heap used | om-app | step 3 | 1.0 GiB | 1.3 GiB |
| V8 heap used | om-worker | run | 399.3 MiB | 605.4 MiB |
| V8 heap used | om-worker | step 1 | 524.9 MiB | 605.4 MiB |
| V8 heap used | om-worker | step 2 | 279.5 MiB | 300.9 MiB |
| V8 heap used | om-worker | step 3 | 267.6 MiB | 276.6 MiB |
| BullMQ active | total | run | 1 | 1 |
| BullMQ active | total | step 2 | 1 | 1 |
| Redis memory | total | run | 11.7 MiB | 18.2 MiB |
| Redis memory | total | step 1 | 10.0 MiB | 12.9 MiB |
| Redis memory | total | step 2 | 13.8 MiB | 14.6 MiB |
| Redis memory | total | step 3 | 16.0 MiB | 18.2 MiB |
| Postgres backends | total | run | 19.7 | 29 |
| Postgres backends | total | step 1 | 19.8 | 29 |
| Postgres backends | total | step 2 | 20.9 | 29 |
| Postgres backends | total | step 3 | 20.5 | 28 |
| Postgres cache hit | total | run | 98.0% | 100.0% |
| Postgres cache hit | total | step 1 | 99.4% | 100.0% |
| Postgres cache hit | total | step 2 | 99.1% | 100.0% |
| Postgres cache hit | total | step 3 | 99.0% | 99.9% |
| Disk busy | total | run | 3.3% | 23.7% |
| Disk busy | total | step 1 | 1.7% | 4.7% |
| Disk busy | total | step 2 | 4.1% | 23.7% |
| Disk busy | total | step 3 | 4.0% | 15.2% |
| CPU steal | total | run | 0.0% | 0.0% |
| CPU steal | total | step 1 | 0.0% | 0.0% |
| CPU steal | total | step 2 | 0.0% | 0.0% |
| CPU steal | total | step 3 | 0.0% | 0.0% |
| Server-side p95 (Caddy) | total | run | 5087 ms | 10.0 s ms |
| Server-side p95 (Caddy) | total | step 1 | 5349 ms | 10.0 s ms |
| Server-side p95 (Caddy) | total | step 2 | 4734 ms | 8517 ms |
| Server-side p95 (Caddy) | total | step 3 | 8608 ms | 10.0 s ms |

## 6. Database

- Cache hit ratio: 98.61%; temp files: 0 (0 B); deadlocks: 0; lock waits logged: 0; slow statements (> 500 ms) logged: 18
- Connections at capture: active=1 (max_connections 100)

### Top statements by total time

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -7583346701877529958 | 10 | 16.4 s | 1644 | 750148 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."primary_email" as "primary_email" from "customer_entit` |
| 7783702588199545481 | 105 | 15.8 s | 150 | 315 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -6809823859587492790 | 101 | 12.6 s | 124 | 5027148 | – | `select distinct "deal_id" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "deleted_at" is null` |
| -4256603657432147342 | 88 | 11.9 s | 136 | 9 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -8313960107125704983 | 2 | 8331 | 4166 | 20 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| -4963962845502370987 | 101 | 7987 | 79.1 | 1675028 | – | `select "deal_id", max("transitioned_at") as "last_transition" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "dele` |
| -6415956729649620497 | 1204 | 7330 | 6.1 | 1204 | – | `select count(*) as "count" from "entity_indexes" as "ei" where "ei"."entity_type" = $1 and "ei"."tenant_id" = $2 and "ei"."deleted_at" is null` |
| -7650150044181167314 | 55 | 6692 | 122 | 1697395 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |
| 3606374309584832073 | 338 | 6376 | 18.9 | 338 | – | `select count(*) as "count" from (select $6 as "one" from "customer_deals" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."deleted_a` |
| -7847573425669466750 | 40 | 5923 | 148 | 10 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |

### Top statements by mean time (calls >= 5)

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -7583346701877529958 | 10 | 16.4 s | 1644 | 750148 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."primary_email" as "primary_email" from "customer_entit` |
| -6917138016680690405 | 6 | 3009 | 502 | 450058 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| -7970376996663189024 | 6 | 1212 | 202 | 6 | – | `select count(*) as "count" from "customer_interactions" as "b" where "b"."tenant_id" = $1 and "b"."deleted_at" is null` |
| -285006527626508308 | 7 | 1361 | 194 | 348407 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."title" as "title" from "customer_deals" as "b" left jo` |
| -8872604358792476864 | 9 | 1506 | 167 | 909 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -5380052300774415267 | 32 | 5290 | 165 | 3232 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| 7783702588199545481 | 105 | 15.8 s | 150 | 315 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -7847573425669466750 | 40 | 5923 | 148 | 10 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -4256603657432147342 | 88 | 11.9 s | 136 | 9 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -1770154612079267431 | 6 | 792 | 132 | 3 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2) and "organization_id" = $3 and "tenant_id" = $4 and "deleted_at" ` |

### Plans

<details><summary>auto_explain 9516 ms at 2026-12-02 01:05:38.570 UTC</summary>

```
	Query Text: select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."primary_email" as "primary_email" from "customer_entities" as "b" left join "entity_indexes" as "ei" on "ei"."entity_type" = $1 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $2 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where "b"."organization_id" in ($3) and "b"."tenant_id" = $4 and "b"."deleted_at" is null and "b"."kind" = $5
	Hash Left Join  (cost=48241.82..57183.07 rows=68386 width=150) (actual time=177.656..309.509 rows=75017 loops=1)
	  Hash Cond: ((person_profile.id)::text = ei_person_profile.entity_id)
	  Buffers: shared hit=47411
	  ->  Hash Left Join  (cost=8691.35..17038.81 rows=68386 width=166) (actual time=71.911..157.755 rows=75017 loops=1)
	        Hash Cond: ((b.id)::text = ei.entity_id)
	        Buffers: shared hit=13896
	        ->  Hash Right Join  (cost=8688.53..16608.56 rows=68386 width=166) (actual time=71.215..143.358 rows=75017 loops=1)
	              Hash Cond: (person_profile.entity_id = b.id)
	              Buffers: shared hit=13775
	              ->  Seq Scan on customer_people person_profile  (cost=0.00..7703.36 rows=82536 width=32) (actual time=0.020..11.904 rows=82517 loops=1)
	                    Buffers: shared hit=6878
	              ->  Hash  (cost=7833.70..7833.70 rows=68386 width=150) (actual time=64.587..64.589 rows=75017 loops=1)
	                    Buckets: 131072  Batches: 1  Memory Usage: 14694kB
	                    Buffers: shared hit=6897
	                    ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..7833.70 rows=68386 width=150) (actual time=0.018..43.566 rows=75017 loops=1)
	                          Index Cond: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (kind = 'person'::text))
	                          Filter: (deleted_at IS NULL)
	                          Buffers: shared hit=6897
	        ->  Hash  (cost=2.70..2.70 rows=10 width=69) (actual time=0.685..0.686 rows=93 loops=1)
	              Buckets: 1024  Batches: 1  Memory Usage: 18kB
	              Buffers: shared hit=121
	              ->  Index Only Scan using entity_indexes_customer_entity_doc_idx on entity_indexes ei  (cost=0.28..2.70 rows=10 width=69) (actual time=0.069..0.660 rows=93 loops=1)
	                    Index Cond: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	                    Heap Fetches: 93
	                    Buffers: shared hit=121
	  ->  Hash  (cost=38696.47..38696.47 rows=68320 width=69) (actual time=105.270..105.271 rows=75017 loops=1)
	        Buckets: 131072  Batches: 1  Memory Usage: 8424kB
	        Buffers: shared hit=33515
	        ->  Index Only Scan using entity_indexes_customer_person_profile_doc_idx on entity_indexes ei_person_profile  (cost=0.54..38696.47 rows=68320 width=69) (actual time=0.023..84.380 rows=75017 loops=1)
	              Index Cond: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	              Heap Fetches: 445
	              Buffers: shared hit=33515
```
</details>

<details><summary>auto_explain 6481 ms at 2026-12-02 01:03:31.502 UTC</summary>

```
	Query Text: select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity_type" in ($3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307) or ("search_tokens"."entity_type" not in ($308, $309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633, $634, $635, $636, $637, $638) and exists (select 1 from "custom_entities_storage" as om_search_source where om_search_source.entity_type = "search_tokens"."entity_type" and om_search_source.entity_id = ("search_tokens"."entity_id")::text and om_search_source.tenant_id = $639 and om_search_source.organization_id is not distinct from "search_tokens"."organization_id"))) and "tenant_id" = $640 and "entity_type" not in ($641, $642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654, $655, $656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666) and "organization_id" in ($667) and "entity_type" in ($668, $669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719, $720) group by "entity_type", "entity_id", "organization_id" having count(distinct token_hash) >= $721 order by count(distinct token_hash) desc limit $722
	Limit  (cost=21123.51..21123.54 rows=10 width=99) (actual time=6480.536..6480.542 rows=10 loops=1)
	  Buffers: shared hit=17142 read=54242 dirtied=8 written=9936
	  I/O Timings: shared read=6138.357 write=70.131
	  ->  Sort  (cost=21123.51..21128.04 rows=1809 width=99) (actual time=6480.534..6480.537 rows=10 loops=1)
	        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
	        Sort Method: top-N heapsort  Memory: 26kB
	        Buffers: shared hit=17142 read=54242 dirtied=8 written=9936
	        I/O Timings: shared read=6138.357 write=70.131
	        ->  GroupAggregate  (cost=20948.36..21084.42 rows=1809 width=99) (actual time=6457.323..6477.780 rows=24195 loops=1)
	              Group Key: search_tokens.entity_type, search_tokens.entity_id
	              Filter: (count(DISTINCT search_tokens.token_hash) >= '1'::bigint)
	              Buffers: shared hit=17139 read=54242 dirtied=8 written=9936
	              I/O Timings: shared read=6138.357 write=70.131
	              ->  Sort  (cost=20948.36..20962.01 rows=5459 width=148) (actual time=6457.302..6462.699 rows=75079 loops=1)
	                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
	                    Sort Method: quicksort  Memory: 15214kB
	                    Buffers: shared hit=17139 read=54242 dirtied=8 written=9936
	                    I/O Timings: shared read=6138.357 write=70.131
	                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=2.35..20609.51 rows=5459 width=148) (actual time=0.559..6361.852 rows=75079 loops=1)
	                          Index Cond: ((tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (token_hash = ANY ('{6c1ff09db3a73dc4a854f695d20d174a848d55f2d743bab2ee1f8fc75be454f3,3921f27b71c63787339bfe869833d9c216698a7faa9984c12860415d295f5184}'::text[])))
	                          Filter: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (entity_type <> ALL ('{auth:app_initialization,auth:password_reset,auth:session,auth:user_role,catalog:catalog_service,catalog:catalog_service_media,catalog:catalog_service_work_requirement,communication_channels:system_email_delivery,customer_accounts:customer_user_email_verification,customer_accounts:customer_user_password_reset,customer_accounts:customer_user_role,customer_accounts:customer_user_session,customers:customer_deal_company_link,customers:customer_deal_person_link,directory:tenant,example:example_item,forms:form_access_audit,forms:form_attachment,forms:form_submission_actor,forms:form_submission_revision,forms:forms_encryption_key,messages:message_access_token,messages:message_object,messages:message_recipient,sales_invoices_gl_posting:sales_invoice_gl_posting,sales_invoices_gl_posting:sales_invoice_line_revenue_account}'::text[])) AND (entity_type = ANY ('{customers:customer_person_profile,customers:customer_company_profile,customers:customer_comment,customers:customer_deal,custome
…(truncated)
```
</details>

<details><summary>auto_explain 5121 ms at 2026-12-02 00:58:20.982 UTC</summary>

```
	Query Text: select distinct "deal_id" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "deleted_at" is null
	HashAggregate  (cost=6511.97..6989.92 rows=47795 width=16) (actual time=44.820..53.834 rows=49771 loops=1)
	  Group Key: deal_id
	  Batches: 1  Memory Usage: 3601kB
	  Buffers: shared hit=3831
	  ->  Seq Scan on customer_deal_stage_transitions  (cost=0.00..6186.40 rows=130225 width=16) (actual time=1.593..22.031 rows=142751 loops=1)
	        Filter: ((deleted_at IS NULL) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	        Rows Removed by Filter: 14286
	        Buffers: shared hit=3831
```
</details>

<details><summary>generic plan for queryid -7583346701877529958</summary>

```
Hash Left Join  (cost=3255.67..13574.86 rows=6115 width=150)
  Hash Cond: ((person_profile.id)::text = ei_person_profile.entity_id)
  ->  Nested Loop Left Join  (cost=1628.19..11909.01 rows=6115 width=166)
        ->  Hash Left Join  (cost=1627.77..4133.98 rows=6115 width=150)
              Hash Cond: ((b.id)::text = ei.entity_id)
              ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..2468.12 rows=6115 width=150)
                    Index Cond: ((organization_id = $3) AND (tenant_id = $4) AND (kind = $5))
                    Filter: (deleted_at IS NULL)
              ->  Hash  (cost=1618.44..1618.44 rows=723 width=69)
                    ->  Bitmap Heap Scan on entity_indexes ei  (cost=826.81..1618.44 rows=723 width=69)
                          Recheck Cond: ((entity_type = $1) AND (tenant_id IS NOT NULL) AND (tenant_id = $4) AND (organization_id IS NOT NULL) AND (organization_id = $3))
                          Filter: (deleted_at IS NULL)
                          ->  BitmapAnd  (cost=826.81..826.81 rows=723 width=0)
                                ->  Bitmap Index Scan on entity_indexes_type_tenant_idx  (cost=0.00..42.51 rows=2927 width=0)
                                      Index Cond: ((entity_type = $1) AND (tenant_id IS NOT NULL) AND (tenant_id = $4))
                                ->  Bitmap Index Scan on entity_indexes_org_idx  (cost=0.00..783.69 rows=69417 width=0)
                                      Index Cond: ((organization_id IS NOT NULL) AND (organization_id = $3))
        ->  Index Scan using idx_customer_people_entity_id on customer_people person_profile  (cost=0.42..1.27 rows=1 width=32)
              Index Cond: (entity_id = b.id)
  ->  Hash  (cost=1618.44..1618.44 rows=723 width=69)
        ->  Bitmap Heap Scan on entity_indexes ei_person_profile  (cost=826.81..1618.44 rows=723 width=69)
              Recheck Cond: ((entity_type = $2) AND (tenant_id IS NOT NULL) AND (tenant_id = $4) AND (organization_id IS NOT NULL) AND (organization_id = $3))
              Filter: (deleted_at IS NULL)
              ->  BitmapAnd  (cost=826.81..826.81 rows=723 width=0)
                    ->  Bitmap Index Scan on entity_indexes_type_tenant_idx  (cost=0.00..42.51 rows=2927 width=0)
                          Index Cond: ((entity_type = $2) AND (tenant_id IS NOT NULL) AND (tenant_id = $4))
                    ->  Bitmap Index Scan on entity_indexes_org_idx  (cost=0.00..783.69 rows=69417 width=0)
                          Index Cond: ((organization_id IS NOT NULL) AND (organization_id = $3))
```
</details>

<details><summary>generic plan for queryid 7783702588199545481</summary>

```
Finalize GroupAggregate  (cost=31280.23..31280.53 rows=3 width=24)
  Group Key: deal_id
  ->  Gather Merge  (cost=31280.23..31280.49 rows=2 width=24)
        Workers Planned: 1
        ->  Partial GroupAggregate  (cost=30280.22..30280.26 rows=2 width=24)
              Group Key: deal_id
              ->  Sort  (cost=30280.22..30280.23 rows=2 width=16)
                    Sort Key: deal_id
                    ->  Parallel Index Scan using customer_interactions_type_idx on customer_interactions  (cost=0.43..30280.21 rows=2 width=16)
                          Index Cond: ((tenant_id = $22) AND (organization_id = $21))
                          Filter: ((deleted_at IS NULL) AND (status <> ALL (ARRAY[$23, $24, $25])) AND (deal_id = ANY (ARRAY[$1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20])))
```
</details>

<details><summary>generic plan for queryid -6809823859587492790</summary>

```
HashAggregate  (cost=2493.30..2646.79 rows=15349 width=16)
  Group Key: deal_id
  ->  Index Scan using customer_deal_stage_transitions_org_tenant_idx on customer_deal_stage_transitions  (cost=0.29..2449.67 rows=17452 width=16)
        Index Cond: ((organization_id = $1) AND (tenant_id = $2))
        Filter: (deleted_at IS NULL)
```
</details>

### Lock waits

_No data._

## 7. Findings

Tier M, one run (`main-stress-gentle`), build `e485d91c7a` (performance branch, `main` at `f7e65e5fe1`, and the head `56f4455b9d` of [#11434](https://github.com/open-mercato/open-mercato/pull/11434), which was not merged). **This run does not use the measured knee.** The stress profile multiplies the knee by 1.5, 2 and 3. The first stress run (`../2026-12-02-M-stress-main-stress`, knee 30) aborted in its first step at 45 VUs, so this run lowered the knee input to 13 to keep the steps near 20, 26 and 39 VUs. It is a deliberate deviation from the procedure, not a repeat. "Mechanism" marked *inferred* is not proven by a profile or an experiment. No issues were filed from this run.

### 1. P1: the run still aborted, in step 3 at about 39 VUs

- **Evidence:**
  - Step 1 (23 VUs measured): 3,058 requests, 0.10% errors, read p95 4.5 s. Step 2 (37 VUs measured): 3,888 requests, 0.49% errors, read p95 1.5 s. Step 3 (40 VUs measured): 2,587 requests, 5.14% errors, read p95 10.4 s.
  - The safety rule stopped the run at 18 min 44 s (k6 exit code 108): error rate 20.5% over 2 minutes during step 3. The 10 minute recovery window at 25 VUs was not reached, so the recovery criterion of Phase 8 was not evaluated by either stress run.
  - Saturation rule: step 2 raised throughput by 23% for 61% more VUs.
  - Together with the step test (abort at 42 to 50 VUs) and the first stress run (abort at 45 VUs), the failure threshold sits at about 40 VUs in all three runs.
- **Mechanism (inferred):** the single app process, as in the step test report.

### Run validity

- One run only, with a lowered knee input as described above.
- "Network was noisy": RTT p95 before / after was 85.3 / 225.4 ms. The path got much worse by the end of the run, so part of the step 3 error rate may come from the generator side. Generator: laptop on Wi-Fi through a VPN exit node, a deviation from the README. Laptop load was not monitored.

## 8. Limitations of this run

- Protocol VUs do not hold SSE connections (core k6 has no EventSource); only browser VUs do, so SSE fan-out is under-represented.
- App runtime metrics (pool, event loop, heap) are exported by the OTLP metric reader every 60 s (the telemetry package builds the reader without an interval), so short spikes are averaged. The pool gauges are point samples at export time and can read 0 while the pool is saturated in between; use `DB pool wait p95`, `Postgres backends` and app `timeout exceeded when trying to connect` errors for pool saturation.
- Seeded records have no action_logs history; the changelog tab is sparse for them.
- The generator reaches the SUT over the internet (RTT p50 75.3 ms before the run): every k6 sample includes that path and its jitter. Runs are comparable only from the same generator location and connection.
