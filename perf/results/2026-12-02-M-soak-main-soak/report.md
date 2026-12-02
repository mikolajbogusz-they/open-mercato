# Perf report: 2026-12-02-M-soak-main-soak

## 1. Environment

| Item | Value |
|---|---|
| Run | 2026-12-02-M-soak-main-soak |
| Scenario / profile | soak / soak |
| Tier / dataset | M (anchor 2026-12-01, age 1 d, snapshot M-47fc68d2-202612011313) |
| Git SHA | e485d91c7ae7e07c7c9b691e1c00d30acb790918 |
| Image | sha256:64cf172388b7df29745ff8013bbe6b88601b8744474c55d7d0ede324b131a208 |
| Migration head | 37868d0c05f7dd75 (latest Migration20261127212933_customers) |
| Env hash | 11266ab24421085f218aa3c8be05c237821987e0c195a38460881ca1735641a2 |
| Notable overrides | OM_INIT_SUPERADMIN_EMAIL=superadmin@perf.local, TENANT_DATA_ENCRYPTION=true, ENABLE_CRUD_API_CACHE=true, NODE_ENV=production, RATE_LIMIT_LOGIN_IP_POINTS=10000, TELEMETRY_SAMPLING_RATIO=0.01, DB_POOL_MAX=20, DB_POOL_MIN=2, NODE_OPTIONS=--max-old-space-size=4096, WORKER_DB_POOL_MAX=8, WORKER_NODE_OPTIONS=--max-old-space-size=2048, REDIS_MAXMEMORY=1gb, PG_MAX_CONNECTIONS=100, PG_SHARED_BUFFERS=2GB, PG_EFFECTIVE_CACHE_SIZE=6GB, PG_WORK_MEM=32MB, PG_MAINTENANCE_WORK_MEM=512MB |
| Hardware | vps-8c16g nproc=8 memBytes=16361058304 disk_sda=ssd kernel=Linux 7.0.0-44-generic dockerCpus=8 dockerMemBytes=16361058304 |
| Generator | laptop-kris-home-wifi-tsexit, RTT p50 74.95 ms / p95 84.55 ms before the run, p50 70.46 ms / p95 73.23 ms after |
| k6 | k6 v1.8.2 (commit/682f083071, go1.26.4, linux/arm64) |
| Window | 2026-12-02T01:35:22.931Z → 2026-12-02T05:44:04.741Z |
| Modules | 77 static (10 env-gated not counted) |

## 2. Summary

- Saturation point: not reached in this run
- Worst endpoints by p95: `search.list:common` 14.4 s, `heavy.encrypted.sort:deals.title` 13.2 s, `heavy.encrypted.sort:people.primaryEmail` 11.4 s
- Error budget: 100647 requests, 0.07% errors, 0.00% optimistic-lock conflicts
- Server-side p95 at the proxy (Caddy, excludes the generator network): run 2354 ms avg / 10.0 s ms peak; step 1 2360 ms avg / 10.0 s ms peak
- Generator is remote (RTT p50 74.95 ms): k6 latencies include the network path; compare rounds on the server-side p95 above.
- **Network was noisy:** RTT p95 84.55 ms before the run; RTT p95 73.23 ms after the run. Treat k6 latencies of this run as unreliable; re-run if the server-side p95 does not explain the result.
- Previous comparable run: none

## 3. Latency per tag

Reference lines (non-failing): read p95 < 500 ms, errors < 1.00%. Warmup excluded. Source: k6 CSV output.

### Load steps

| Step | VUs | Requests | Req/s | Read p95 ms | Errors | Started |
|---|---|---|---|---|---|---|
| 1 | 16 | 100647 | 6.9 | 637 | 0.07% | 2026-12-02T01:38:23.000Z |

### All measured steps

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | read | all | 622 | 156 | 534 | 864 | 9912 | 0.16% | 0.00% | over ref |
| companies.list:definitions | read | all | 622 | 140 | 531 | 787 | 11.4 s | 0.00% | 0.00% | over ref |
| companies.list:dictionary.lifecycle-stages | read | all | 622 | 163 | 558 | 909 | 11.5 s | 0.00% | 0.00% | over ref |
| companies.list:dictionary.sources | read | all | 622 | 166 | 578 | 871 | 11.5 s | 0.00% | 0.00% | over ref |
| companies.list:dictionary.statuses | read | all | 622 | 166 | 559 | 877 | 11.5 s | 0.00% | 0.00% | over ref |
| companies.list:list | read | all | 1244 | 201 | 1542 | 7875 | 16.3 s | 0.00% | 0.00% | over ref |
| companies.list:perspectives | read | all | 622 | 136 | 491 | 964 | 10.4 s | 0.00% | 0.00% | – |
| company.360:counts | read | all | 653 | 109 | 392 | 731 | 10.3 s | 0.00% | 0.00% | – |
| company.360:detail | read | all | 653 | 287 | 1360 | 7516 | 11.5 s | 0.00% | 0.00% | over ref |
| company.360:dictionary.lifecycle-stages | read | all | 653 | 157 | 609 | 895 | 10.3 s | 0.00% | 0.00% | over ref |
| company.360:dictionary.sources | read | all | 653 | 157 | 626 | 913 | 9813 | 0.00% | 0.00% | over ref |
| company.360:dictionary.statuses | read | all | 653 | 118 | 577 | 819 | 8673 | 0.00% | 0.00% | over ref |
| company.360:people | read | all | 653 | 219 | 735 | 5173 | 10.7 s | 0.00% | 0.00% | over ref |
| company.360:planned | read | all | 653 | 148 | 576 | 1055 | 10.7 s | 0.00% | 0.00% | over ref |
| company.360:roles | read | all | 653 | 145 | 553 | 2685 | 10.4 s | 0.00% | 0.00% | over ref |
| company.360:tab.addresses | read | all | 131 | 111 | 208 | 332 | 620 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | all | 141 | 105 | 218 | 445 | 3808 | 0.00% | 0.00% | – |
| company.360:tab.customer_accounts | read | all | 145 | 98.1 | 206 | 363 | 417 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | all | 152 | 108 | 264 | 341 | 428 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | all | 135 | 254 | 524 | 1012 | 3982 | 0.00% | 0.00% | over ref |
| company.360:tab.eudr | read | all | 137 | 105 | 185 | 306 | 500 | 0.00% | 0.00% | – |
| company.360:tab.files | read | all | 138 | 103 | 186 | 275 | 600 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | all | 150 | 109 | 315 | 489 | 514 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | all | 177 | 107 | 285 | 339 | 581 | 0.00% | 0.00% | – |
| company.360:timeline | read | all | 653 | 132 | 545 | 1005 | 11.0 s | 0.15% | 0.00% | over ref |
| company.360:timeline.page | read | all | 54 | 127 | 208 | 515 | 669 | 0.00% | 0.00% | – |
| dashboard:layout | read | all | 251 | 128 | 513 | 979 | 10.8 s | 0.00% | 0.00% | over ref |
| dashboard:widget.customer-todos | read | all | 251 | 237 | 697 | 4876 | 10.8 s | 0.00% | 0.00% | over ref |
| dashboard:widget.new-customers | read | all | 251 | 176 | 533 | 2442 | 10.4 s | 0.40% | 0.00% | over ref |
| dashboard:widget.new-deals | read | all | 251 | 157 | 557 | 2424 | 10.6 s | 0.00% | 0.00% | over ref |
| dashboard:widget.next-interactions | read | all | 251 | 173 | 562 | 4735 | 10.6 s | 0.00% | 0.00% | over ref |
| deal.detail:comments | read | all | 451 | 214 | 743 | 1133 | 10.4 s | 0.00% | 0.00% | over ref |
| deal.detail:companies | read | all | 451 | 154 | 614 | 1048 | 10.5 s | 0.00% | 0.00% | over ref |
| deal.detail:detail | read | all | 451 | 346 | 1333 | 2237 | 11.1 s | 0.00% | 0.00% | over ref |
| deal.detail:interactions | read | all | 451 | 94.3 | 246 | 436 | 11.1 s | 0.00% | 0.00% | – |
| deal.detail:people | read | all | 451 | 154 | 626 | 937 | 5991 | 0.00% | 0.00% | over ref |
| deal.detail:planned | read | all | 451 | 268 | 754 | 1162 | 7312 | 0.00% | 0.00% | over ref |
| deals.list:definitions | read | all | 219 | 154 | 692 | 1028 | 16.0 s | 0.00% | 0.00% | over ref |
| deals.list:list | read | all | 438 | 431 | 2417 | 10.4 s | 16.9 s | 0.00% | 0.00% | over ref |
| deals.list:perspectives | read | all | 219 | 163 | 723 | 1191 | 10.7 s | 0.00% | 0.00% | over ref |
| deals.list:pipelines | read | all | 219 | 154 | 565 | 985 | 16.0 s | 0.00% | 0.00% | over ref |
| deals.list:summary | read | all | 219 | 764 | 2123 | 11.8 s | 17.3 s | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | all | 451 | 119 | 343 | 791 | 10.5 s | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | all | 451 | 325 | 1218 | 4717 | 11.3 s | 0.00% | 0.00% | over ref |
| deals.pipeline:dictionary.currency | read | all | 451 | 268 | 809 | 1130 | 10.4 s | 0.00% | 0.00% | over ref |
| deals.pipeline:lane | read | all | 3608 | 190 | 381 | 729 | 10.4 s | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | all | 451 | 114 | 609 | 912 | 10.7 s | 0.00% | 0.00% | over ref |
| deals.pipeline:stages | read | all | 451 | 105 | 317 | 763 | 10.6 s | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.100 | heavy | all | 104 | 113 | 5499 | 8856 | 8990 | 2.88% | 0.00% | – |
| heavy.calendar.month:page | heavy | all | 775 | 464 | 751 | 9429 | 10.8 s | 0.00% | 0.00% | – |
| heavy.deals.map:page | heavy | all | 560 | 881 | 1428 | 7144 | 11.0 s | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | all | 264 | 880 | 5334 | 6996 | 13.3 s | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | all | 264 | 887 | 4958 | 6969 | 13.3 s | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | all | 264 | 955 | 6168 | 8028 | 18.3 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | all | 55 | 216 | 4721 | 12.8 s | 13.1 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | all | 68 | 6220 | 13.2 s | 20.2 s | 20.4 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | all | 44 | 10.8 s | 11.4 s | 17.1 s | 21.1 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | all | 64 | 10.5 s | 11.4 s | 17.1 s | 20.3 s | 0.00% | 0.00% | – |
| login:features | auth | all | 5 | 95.4 | 105 | 106 | 106 | 0.00% | 0.00% | – |
| login:login | auth | all | 496 | 171 | 3466 | 8558 | 10.6 s | 0.60% | 0.00% | – |
| people.list:assignable.staff | read | all | 1676 | 208 | 568 | 1151 | 10.6 s | 0.00% | 0.00% | over ref |
| people.list:definitions | read | all | 1676 | 110 | 549 | 937 | 16.8 s | 0.00% | 0.00% | over ref |
| people.list:dictionary.lifecycle-stages | read | all | 1676 | 226 | 588 | 1178 | 16.2 s | 0.00% | 0.00% | over ref |
| people.list:dictionary.sources | read | all | 1676 | 226 | 585 | 1155 | 16.2 s | 0.06% | 0.00% | over ref |
| people.list:dictionary.statuses | read | all | 1676 | 223 | 617 | 1311 | 16.3 s | 0.00% | 0.00% | over ref |
| people.list:list | read | all | 3352 | 280 | 1703 | 8820 | 19.6 s | 0.00% | 0.00% | over ref |
| people.list:perspectives | read | all | 1676 | 190 | 487 | 1111 | 10.6 s | 0.00% | 0.00% | – |
| person.360:counts | read | all | 1601 | 98.7 | 398 | 655 | 16.1 s | 0.00% | 0.00% | – |
| person.360:detail | read | all | 1601 | 229 | 1185 | 2416 | 17.2 s | 0.00% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | all | 1601 | 151 | 575 | 1034 | 15.4 s | 0.00% | 0.00% | over ref |
| person.360:dictionary.sources | read | all | 1601 | 151 | 568 | 1054 | 10.9 s | 0.00% | 0.00% | over ref |
| person.360:dictionary.statuses | read | all | 1601 | 118 | 604 | 1041 | 10.4 s | 0.00% | 0.00% | over ref |
| person.360:planned | read | all | 1601 | 155 | 578 | 1070 | 16.2 s | 0.00% | 0.00% | over ref |
| person.360:roles | read | all | 1601 | 152 | 566 | 971 | 16.2 s | 0.00% | 0.00% | over ref |
| person.360:tab.addresses | read | all | 351 | 114 | 335 | 617 | 6019 | 0.00% | 0.00% | – |
| person.360:tab.changelog | read | all | 330 | 105 | 219 | 307 | 609 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | all | 391 | 123 | 298 | 608 | 10.3 s | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | all | 343 | 99.7 | 212 | 458 | 3704 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | all | 342 | 111 | 319 | 506 | 669 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | all | 378 | 137 | 362 | 669 | 6103 | 0.00% | 0.00% | – |
| person.360:tab.files | read | all | 352 | 103 | 205 | 328 | 615 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | all | 379 | 109 | 271 | 534 | 10.3 s | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | all | 336 | 109 | 253 | 3279 | 5755 | 0.00% | 0.00% | – |
| person.360:timeline | read | all | 1601 | 150 | 521 | 918 | 16.2 s | 0.00% | 0.00% | over ref |
| person.360:timeline.page | read | all | 114 | 126 | 271 | 540 | 637 | 0.00% | 0.00% | – |
| search.global:query | read | all | 68 | 2291 | 6021 | 6879 | 7824 | 0.00% | 0.00% | over ref |
| search.list:common | read | all | 14 | 2188 | 14.4 s | 20.8 s | 22.5 s | 0.00% | 0.00% | over ref |
| search.list:noHit | read | all | 16 | 116 | 3712 | 6649 | 7383 | 0.00% | 0.00% | over ref |
| search.list:prefix | read | all | 25 | 1873 | 3386 | 5902 | 6691 | 0.00% | 0.00% | over ref |
| search.list:unique | read | all | 25 | 240 | 9024 | 10.5 s | 10.5 s | 0.00% | 0.00% | over ref |
| shell:ai.actions | shell | all | 5924 | 112 | 537 | 950 | 16.8 s | 0.00% | 0.00% | – |
| shell:feature.check | shell | all | 5924 | 140 | 4245 | 8615 | 14.0 s | 0.64% | 0.00% | – |
| shell:messages.unread | shell | all | 5924 | 156 | 4336 | 8842 | 15.0 s | 0.02% | 0.00% | – |
| shell:notifications | shell | all | 5924 | 197 | 4540 | 9067 | 21.1 s | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | all | 5924 | 192 | 4525 | 8999 | 16.0 s | 0.02% | 0.00% | – |
| shell:organization.switcher | shell | all | 5924 | 180 | 4451 | 8817 | 16.0 s | 0.00% | 0.00% | – |
| shell:progress.active | shell | all | 5924 | 200 | 4636 | 9134 | 20.8 s | 0.03% | 0.00% | – |
| write.deal.comment:create | write | all | 89 | 135 | 308 | 1202 | 5830 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | all | 89 | 276 | 3166 | 6112 | 8778 | 0.00% | 0.00% | – |
| write.deal.create:create | write | all | 76 | 178 | 4021 | 6077 | 6415 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | all | 238 | 285 | 3613 | 6963 | 18.3 s | 0.00% | 0.00% | – |
| write.deal.stage:update | write | all | 238 | 231 | 6845 | 9210 | 10.9 s | 1.68% | 0.42% | – |
| write.interaction:create | write | all | 577 | 192 | 6671 | 10.2 s | 16.7 s | 1.73% | 0.00% | – |
| write.interaction:timeline | write | all | 567 | 110 | 257 | 429 | 1473 | 0.00% | 0.00% | – |
| write.person.create:address | write | all | 165 | 125 | 217 | 1707 | 4283 | 0.00% | 0.00% | – |
| write.person.create:create | write | all | 168 | 207 | 2137 | 9344 | 19.4 s | 1.79% | 0.00% | – |
| write.person.edit:detail | write | all | 338 | 146 | 5191 | 10.7 s | 14.3 s | 0.00% | 0.00% | – |
| write.person.edit:update | write | all | 338 | 375 | 2041 | 11.9 s | 16.7 s | 0.30% | 0.30% | – |
| write.tag.assign:assign | write | all | 82 | 134 | 3173 | 5011 | 7105 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | all | 75 | 176 | 317 | 830 | 1374 | 0.00% | 0.00% | – |
| write.task.complete:create | write | all | 69 | 203 | 1237 | 4588 | 9879 | 1.45% | 0.00% | – |
| write.task.complete:tasks | write | all | 76 | 104 | 8105 | 9296 | 9400 | 0.00% | 0.00% | – |

## 4. Journeys and Web Vitals

| Journey | Count | p50 ms | p95 ms | Max ms |
|---|---|---|---|---|
| heavy.bulk.owner | 104 | 117 | 5503 | 8995 |
| person.360 | 1601 | 603 | 6182 | 25.6 s |
| write.deal.create | 76 | 179 | 4023 | 6416 |
| heavy.deals.summary | 264 | 961 | 6172 | 18.3 s |
| company.360 | 653 | 679 | 6504 | 17.5 s |
| companies.list | 622 | 697 | 8498 | 18.3 s |
| write.interaction | 577 | 326 | 6984 | 17.9 s |
| people.list | 1676 | 791 | 9025 | 22.0 s |
| search.global | 68 | 2293 | 6023 | 7825 |
| deals.list | 219 | 1448 | 10.9 s | 19.3 s |
| heavy.deals.map | 112 | 1691 | 7084 | 11.7 s |
| write.person.edit | 338 | 557 | 8562 | 25.5 s |
| heavy.encrypted.sort | 231 | 8805 | 11.4 s | 21.1 s |
| deals.pipeline | 451 | 1690 | 11.6 s | 18.2 s |
| write.deal.stage | 238 | 586 | 8469 | 18.5 s |
| dashboard | 251 | 455 | 5089 | 12.8 s |
| write.deal.comment | 89 | 428 | 4353 | 8973 |
| write.tag.assign | 82 | 135 | 3174 | 7106 |
| write.task.complete | 76 | 485 | 9241 | 18.9 s |
| write.person.create | 168 | 337 | 2832 | 19.4 s |
| heavy.calendar.month | 155 | 2428 | 11.9 s | 18.0 s |
| search.list | 80 | 910 | 7514 | 22.5 s |

Reference: LCP < 2500 ms, INP < 200 ms, CLS < 0.1.

_No data._

## 5. Resources by window

| Metric | Series | Window | Avg | Peak |
|---|---|---|---|---|
| CPU cores | app | run | 0.37 | 0.83 |
| CPU cores | meilisearch | run | 0.10 | 0.69 |
| CPU cores | monitoring (sum) | run | 0.09 | 0.17 |
| CPU cores | postgres | run | 0.27 | 0.58 |
| CPU cores | redis | run | 0.01 | 0.03 |
| CPU cores | tls | run | 0.01 | 0.01 |
| CPU cores | worker | run | 0.09 | 0.59 |
| Working set | app | run | 1.4 GiB | 2.5 GiB |
| Working set | meilisearch | run | 1.5 GiB | 1.6 GiB |
| Working set | monitoring (sum) | run | 1.1 GiB | 1.2 GiB |
| Working set | postgres | run | 2.3 GiB | 2.4 GiB |
| Working set | redis | run | 27.8 MiB | 33.7 MiB |
| Working set | scheduler | run | 3.1 MiB | 3.1 MiB |
| Working set | tls | run | 38.6 MiB | 44.5 MiB |
| Working set | worker | run | 534.7 MiB | 1.2 GiB |
| DB pool used | om-app | run | 0.0 | 1 |
| DB pool used | om-worker | run | 0.1 | 3 |
| DB pool pending | om-app | run | 0 | 0 |
| DB pool pending | om-worker | run | 0 | 0 |
| DB pool wait p95 | om-app | run | 177 ms | 10.0 s ms |
| DB pool wait p95 | om-worker | run | 6.2 ms | 33.4 ms |
| Event loop utilization | om-app | run | 28.8% | 100.0% |
| Event loop utilization | om-worker | run | 5.4% | 61.6% |
| Event loop delay p99 | om-app | run | 108 ms | 9471 ms |
| Event loop delay p99 | om-worker | run | 21.4 ms | 26.1 ms |
| V8 heap used | om-app | run | 877.6 MiB | 1.5 GiB |
| V8 heap used | om-worker | run | 297.1 MiB | 559.4 MiB |
| BullMQ waiting | total | run | 0.7 | 1 |
| BullMQ active | total | run | 1.3 | 2 |
| Redis memory | total | run | 19.6 MiB | 25.4 MiB |
| Postgres backends | total | run | 17.3 | 35 |
| Postgres cache hit | total | run | 99.2% | 100.0% |
| Disk busy | total | run | 2.3% | 41.5% |
| CPU steal | total | run | 0.0% | 0.0% |
| Server-side p95 (Caddy) | total | run | 2354 ms | 10.0 s ms |

## 6. Database

- Cache hit ratio: 99.31%; temp files: 0 (0 B); deadlocks: 0; lock waits logged: 0; slow statements (> 500 ms) logged: 103
- Connections at capture: active=1 (max_connections 100)

### Top statements by total time

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| 7783702588199545481 | 1042 | 154.1 s | 148 | 3126 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -4256603657432147342 | 917 | 124.2 s | 135 | 116 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -5380052300774415267 | 632 | 103.1 s | 163 | 63832 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -7965042535696492210 | 24 | 76.2 s | 3175 | 240 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| -7847573425669466750 | 453 | 66.6 s | 147 | 91 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -4963962845502370987 | 1011 | 66.3 s | 65.6 | 16768537 | – | `select "deal_id", max("transitioned_at") as "last_transition" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "dele` |
| -7650150044181167314 | 565 | 65.8 s | 116 | 17440125 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |
| 3606374309584832073 | 3504 | 65.0 s | 18.6 | 3504 | – | `select count(*) as "count" from (select $6 as "one" from "customer_deals" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."deleted_a` |
| -6809823859587492790 | 1011 | 60.2 s | 59.5 | 50352110 | – | `select distinct "deal_id" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "deleted_at" is null` |
| 8176153706851281212 | 26 | 54.9 s | 2113 | 83930 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |

### Top statements by mean time (calls >= 5)

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -7965042535696492210 | 24 | 76.2 s | 3175 | 240 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| 8176153706851281212 | 26 | 54.9 s | 2113 | 83930 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| 7490150353789644531 | 12 | 23.9 s | 1993 | 120 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2, $3) and ("search_tokens"."en` |
| 7230366356365011178 | 9 | 17.7 s | 1963 | 13791 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| -6917138016680690405 | 44 | 22.4 s | 508 | 3304577 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| -7583346701877529958 | 65 | 30.5 s | 470 | 4880376 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."primary_email" as "primary_email" from "customer_entit` |
| 2303088403183685969 | 28 | 5218 | 186 | 280 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, ` |
| -285006527626508308 | 68 | 12.2 s | 179 | 3386567 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."title" as "title" from "customer_deals" as "b" left jo` |
| -8872604358792476864 | 158 | 26.1 s | 165 | 15958 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -5380052300774415267 | 632 | 103.1 s | 163 | 63832 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |

### Plans

<details><summary>auto_explain 21.9 s ms at 2026-12-02 04:23:42.988 UTC</summary>

```
	Query Text: select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22) and tenant_id is not distinct from $23 and "organization_id" in ($24) group by "entity_id" having count(distinct token_hash) >= $25
	GroupAggregate  (cost=85563.47..86461.60 rows=9530 width=37) (actual time=21813.430..21873.413 rows=793 loops=1)
	  Group Key: entity_id
	  Filter: (count(DISTINCT token_hash) >= '2'::bigint)
	  Rows Removed by Filter: 74219
	  Buffers: shared hit=13754 read=186629 dirtied=249 written=2203
	  I/O Timings: shared read=21075.755 write=21.054
	  ->  Sort  (cost=85563.47..85743.73 rows=72102 width=102) (actual time=21813.372..21834.235 rows=199591 loops=1)
	        Sort Key: entity_id, token_hash
	        Sort Method: quicksort  Memory: 28851kB
	        Buffers: shared hit=13754 read=186629 dirtied=249 written=2203
	        I/O Timings: shared read=21075.755 write=21.054
	        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..79745.65 rows=72102 width=102) (actual time=0.955..21531.210 rows=199591 loops=1)
	              Index Cond: ((entity_type = 'customers:customer_person_profile'::text) AND (field = ANY ('{search_text,display_name,primary_email,primary_phone,status,lifecycle_stage,source,first_name,last_name,preferred_name,job_title,department,seniority,timezone,linked_in_url,twitter_url,cf:buying_role,cf:preferred_pronouns,cf:newsletter_opt_in}'::text[])) AND (token_hash = ANY ('{2f48b881ea7073f1c6f083b296a360bd4c9cf51edaacba1cd9c34d8ae3d994ec,9d8d7dcb8f6d4d71ffc8277e4a8a4326c93da239cace375d47c4a35830b3e88b}'::text[])) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid))
	              Filter: (NOT (tenant_id IS DISTINCT FROM 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	              Buffers: shared hit=13751 read=186629 dirtied=249 written=2203
	              I/O Timings: shared read=21075.755 write=21.054
```
</details>

<details><summary>auto_explain 6262 ms at 2026-12-02 04:46:32.462 UTC</summary>

```
	Query Text: select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity_type" in ($3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307) or ("search_tokens"."entity_type" not in ($308, $309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633, $634, $635, $636, $637, $638) and exists (select 1 from "custom_entities_storage" as om_search_source where om_search_source.entity_type = "search_tokens"."entity_type" and om_search_source.entity_id = ("search_tokens"."entity_id")::text and om_search_source.tenant_id = $639 and om_search_source.organization_id is not distinct from "search_tokens"."organization_id"))) and "tenant_id" = $640 and "entity_type" not in ($641, $642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654, $655, $656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666) and "organization_id" in ($667) and "entity_type" in ($668, $669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719, $720, $721, $722, $723, $724, $725, $726, $727, $728, $729, $730, $731) group by "entity_type", "entity_id", "organization_id" having count(distinct token_hash) >= $732 order by count(distinct token_hash) desc limit $733
	Limit  (cost=21792.76..21792.78 rows=10 width=99) (actual time=6261.517..6261.521 rows=10 loops=1)
	  Buffers: shared hit=18028 read=53699 dirtied=20
	  I/O Timings: shared read=5973.907
	  ->  Sort  (cost=21792.76..21797.46 rows=1881 width=99) (actual time=6261.515..6261.517 rows=10 loops=1)
	        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
	        Sort Method: top-N heapsort  Memory: 26kB
	        Buffers: shared hit=18028 read=53699 dirtied=20
	        I/O Timings: shared read=5973.907
	        ->  GroupAggregate  (cost=21610.67..21752.11 rows=1881 width=99) (actual time=6237.701..6258.626 rows=24197 loops=1)
	              Group Key: search_tokens.entity_type, search_tokens.entity_id
	              Filter: (count(DISTINCT search_tokens.token_hash) >= '1'::bigint)
	              Buffers: shared hit=18025 read=53699 dirtied=20
	              I/O Timings: shared read=5973.907
	              ->  Sort  (cost=21610.67..21624.85 rows=5672 width=148) (actual time=6237.679..6243.176 rows=75087 loops=1)
	                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
	                    Sort Method: quicksort  Memory: 15216kB
	                    Buffers: shared hit=18025 read=53699 dirtied=20
	                    I/O Timings: shared read=5973.907
	                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=2.38..21257.03 rows=5672 width=148) (actual time=0.495..6137.455 rows=75087 loops=1)
	                          Index Cond: ((tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (token_hash = ANY ('{6c1ff09db3a73dc4a854f695d20d174a848d55f2d743bab2ee1f8fc75be454f3,3921f27b71c63787339bfe869833d9c216698a7faa9984c12860415d295f5184}'::text[])))
	                          Filter: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (entity_type <> ALL ('{auth:app_initialization,auth:password_reset,auth:session,auth:user_role,catalog:catalog_service,catalog:catalog_service_media,catalog:catalog_service_work_requirement,communication_channels:system_email_delivery,customer_accounts:customer_user_email_verification,customer_accounts:customer_user_password_reset,customer_accounts:customer_user_role,customer_accounts:customer_user_session,customers:customer_deal_company_link,customers:customer_deal_person_link,directory:tenant,example:example_item,forms:form_access_audit,forms:form_attachment,forms:form_submission_actor,forms:form_submission_revision,forms:forms_encryption_key,messages:message_access_token,messages:message_object,messages:message_recipient,sales_invoices_gl_posting:sales_invoice_gl_posting,sales_invoices_gl_posting:sales_invoice_line_revenue_account}'::text[])) AND (entity_type = ANY ('{customers:customer_person_profile,customers:customer_company_profile,customers:customer_comment,customers:customer_deal,customers:customer_activity,customers:cus
…(truncated)
```
</details>

<details><summary>auto_explain 6215 ms at 2026-12-02 03:59:22.943 UTC</summary>

```
	Query Text: select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity_type" in ($3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307) or ("search_tokens"."entity_type" not in ($308, $309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633, $634, $635, $636, $637, $638) and exists (select 1 from "custom_entities_storage" as om_search_source where om_search_source.entity_type = "search_tokens"."entity_type" and om_search_source.entity_id = ("search_tokens"."entity_id")::text and om_search_source.tenant_id = $639 and om_search_source.organization_id is not distinct from "search_tokens"."organization_id"))) and "tenant_id" = $640 and "entity_type" not in ($641, $642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654, $655, $656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666) and "organization_id" in ($667) and "entity_type" in ($668, $669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719, $720, $721, $722, $723, $724, $725, $726, $727, $728, $729, $730, $731) group by "entity_type", "entity_id", "organization_id" having count(distinct token_hash) >= $732 order by count(distinct token_hash) desc limit $733
	Limit  (cost=21768.29..21768.32 rows=10 width=99) (actual time=6215.169..6215.174 rows=10 loops=1)
	  Buffers: shared hit=19380 read=52285 dirtied=79
	  I/O Timings: shared read=5922.836
	  ->  Sort  (cost=21768.29..21772.99 rows=1879 width=99) (actual time=6215.166..6215.169 rows=10 loops=1)
	        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
	        Sort Method: top-N heapsort  Memory: 26kB
	        Buffers: shared hit=19380 read=52285 dirtied=79
	        I/O Timings: shared read=5922.836
	        ->  GroupAggregate  (cost=21586.42..21727.69 rows=1879 width=99) (actual time=6191.828..6212.331 rows=24197 loops=1)
	              Group Key: search_tokens.entity_type, search_tokens.entity_id
	              Filter: (count(DISTINCT search_tokens.token_hash) >= '1'::bigint)
	              Buffers: shared hit=19377 read=52285 dirtied=79
	              I/O Timings: shared read=5922.836
	              ->  Sort  (cost=21586.42..21600.59 rows=5665 width=148) (actual time=6191.792..6197.181 rows=75087 loops=1)
	                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
	                    Sort Method: quicksort  Memory: 15216kB
	                    Buffers: shared hit=19377 read=52285 dirtied=79
	                    I/O Timings: shared read=5922.836
	                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=2.38..21233.27 rows=5665 width=148) (actual time=0.610..6094.821 rows=75087 loops=1)
	                          Index Cond: ((tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (token_hash = ANY ('{6c1ff09db3a73dc4a854f695d20d174a848d55f2d743bab2ee1f8fc75be454f3,3921f27b71c63787339bfe869833d9c216698a7faa9984c12860415d295f5184}'::text[])))
	                          Filter: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (entity_type <> ALL ('{auth:app_initialization,auth:password_reset,auth:session,auth:user_role,catalog:catalog_service,catalog:catalog_service_media,catalog:catalog_service_work_requirement,communication_channels:system_email_delivery,customer_accounts:customer_user_email_verification,customer_accounts:customer_user_password_reset,customer_accounts:customer_user_role,customer_accounts:customer_user_session,customers:customer_deal_company_link,customers:customer_deal_person_link,directory:tenant,example:example_item,forms:form_access_audit,forms:form_attachment,forms:form_submission_actor,forms:form_submission_revision,forms:forms_encryption_key,messages:message_access_token,messages:message_object,messages:message_recipient,sales_invoices_gl_posting:sales_invoice_gl_posting,sales_invoices_gl_posting:sales_invoice_line_revenue_account}'::text[])) AND (entity_type = ANY ('{customers:customer_person_profile,customers:customer_company_profile,customers:customer_comment,customers:customer_deal,customers:customer_activity,customers:cus
…(truncated)
```
</details>

<details><summary>generic plan for queryid 7783702588199545481</summary>

```
Finalize GroupAggregate  (cost=31298.04..31298.33 rows=3 width=24)
  Group Key: deal_id
  ->  Gather Merge  (cost=31298.04..31298.29 rows=2 width=24)
        Workers Planned: 2
        ->  Partial GroupAggregate  (cost=30298.01..30298.03 rows=1 width=24)
              Group Key: deal_id
              ->  Sort  (cost=30298.01..30298.02 rows=1 width=16)
                    Sort Key: deal_id
                    ->  Parallel Index Scan using customer_interactions_org_tenant_status_idx on customer_interactions  (cost=0.43..30298.00 rows=1 width=16)
                          Index Cond: ((organization_id = $21) AND (tenant_id = $22))
                          Filter: ((deleted_at IS NULL) AND (status <> ALL (ARRAY[$23, $24, $25])) AND (deal_id = ANY (ARRAY[$1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20])))
```
</details>

<details><summary>generic plan for queryid -4256603657432147342</summary>

```
GroupAggregate  (cost=0.43..29525.34 rows=1 width=24)
  ->  Index Scan using customer_interactions_type_idx on customer_interactions  (cost=0.43..29525.33 rows=1 width=16)
        Index Cond: ((tenant_id = $3) AND (organization_id = $2))
        Filter: ((deleted_at IS NULL) AND (deal_id = $1) AND (status <> ALL (ARRAY[$4, $5, $6])))
```
</details>

<details><summary>generic plan for queryid -7965042535696492210</summary>

```
Limit  (cost=14766.82..14766.84 rows=9 width=99)
  ->  Sort  (cost=14766.82..14767.05 rows=92 width=99)
        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
        ->  GroupAggregate  (cost=14756.89..14763.82 rows=92 width=99)
              Group Key: search_tokens.entity_type, search_tokens.entity_id
              Filter: (count(DISTINCT search_tokens.token_hash) >= $732)
              ->  Sort  (cost=14756.89..14757.58 rows=277 width=148)
                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=0.56..14745.65 rows=277 width=148)
                          Index Cond: ((tenant_id = $640) AND (token_hash = ANY (ARRAY[$1, $2])))
                          Filter: ((organization_id = $667) AND (entity_type <> ALL (ARRAY[$641, $642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654, $655, $656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666])) AND (entity_type = ANY (ARRAY[$668, $669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719, $720, $721, $722, $723, $724, $725, $726, $727, $728, $729, $730, $731])) AND ((entity_type = ANY (ARRAY[$3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307])) OR ((entity_type <> ALL (ARRAY[$308, $309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633, $634, $635, $636, $637, $638])) AND EXISTS(SubPlan 1))))
                          SubPlan 1
                            ->  Seq Scan on custom_entities_storage om_search_source  (cost=0.00..1.24 rows=1 width=0)
                                  Filter: ((NOT (organization_id IS DISTINCT FROM search_tokens.organization_id)) AND (entity_type = search_tokens.entity_type) AND (entity_id = search_tokens.entity_id) AND (tenant_id = $639))
```
</details>

### Lock waits

_No data._

## 7. Findings

Soak on tier M, main + #11434 build `e485d91c7a`, knee 30 (from the step run), so 0.5 × knee = 15 mixed VUs plus 1 login VU for 4 h 8 min. The run finished with exit code 0: no safety abort, 100,647 requests, 0.07% errors, no saturation flagged. The values below come from the report plus Prometheus range queries over the run window (30 min resolution).

1. **No leak, no degradation over 4 hours at about half the knee.** The app container working set rose from 1.28 GiB at the start to 1.41 GiB after 30 min and 1.55 GiB at 3 h, then moved between 1.48 and 1.55 GiB (peak 2.5 GiB in a single sample). The worker stayed between 0.46 and 0.64 GiB. The largest V8 heap-space series of the app stayed at 208–228 MiB in every sample and the worker's at 193–216 MiB (I assumed this series is the old space; I did not check the space label), so the working-set growth looks like allocator and cache warm-up rather than retained objects. Redis memory grew from 7 MiB to 25 MiB and was still rising slowly at the end (API response cache entries; a bounded cache is expected, but the run is too short to show where it levels off). BullMQ waiting stayed at 0.7 on average (peak 1), Postgres backends averaged 17 (peak 35 of 100), cache hit 99.2%, CPU steal 0%, and 0 temp files, deadlocks or lock waits. Event loop utilization of the app averaged 25–32% per 30 min window from the second window on; there was no upward drift.
2. **The tail latency is dominated by event loop stalls, even at half the knee.** Server-side p95 at Caddy averaged 2.35 s with a 10.0 s peak. Almost every endpoint, including cheap ones, has a max of 10–20 s, and the cheap shell calls (`shell:*`, 5,924 samples each) have p95 4.2–4.6 s and p99 8.6–9.1 s although their p50 is 112–200 ms. The app's event loop delay p99 peaked at 9.5 s (average 108 ms) and its utilization peaked at 100%. The encrypted sorts in the mix (`heavy.encrypted.sort:people.name` p50 10.8 s, `:people.primaryEmail` 10.5 s, `:deals.title` 6.2 s, 231 samples in total) load and sort rows in the Node process; while that happens the shared event loop serves nothing else. This matches the step and stress runs, where the same process saturated at about 25–30 VUs. Priority: P1 for the single-process limit, P2 for the sorts. The mix cannot separate the sorts from other heavy work, so the share of the stalls caused by the sorts alone is not quantified here (inferred from the matching 10 s durations, not measured).
3. **Writes show 0.3–1.8% errors under that stalling.** `write.person.create:create` 1.79%, `write.interaction:create` 1.73%, `write.deal.stage:update` 1.68% (0.42% optimistic-lock conflicts), `write.task.complete:create` 1.45%, `heavy.bulk.owner:post.100` 2.88%, `login:login` 0.60%, `shell:feature.check` 0.64%. I did not look at the failing responses' status codes in this round (the harness only reports counts), so the failure kind (timeout, 5xx, 409) is not established except for the conflicts.
4. **Search is the slowest read group and again shows the cold-index effect.** `search.list:common` p95 14.4 s (max 22.5 s, 14 samples), `search.global:query` p50 2.3 s, `search.list:prefix` p50 1.9 s, `search.list:unique` p95 9.0 s. Postgres logged 103 statements over 500 ms, and the top slow ones are `search_tokens` lookups (mean 2.0–3.2 s). The auto_explain plans show index scans on `search_tokens_lookup_idx` and `search_tokens_tenant_token_hash_idx` with `shared read=186,629` buffers (21 s I/O) and `read=53,699` (6 s I/O) for 75k–200k matching rows, so these are disk reads of a table that does not fit in memory, not plan problems (inferred from the buffer counts; the table size was not rechecked). `search.list:noHit` p50 was 116 ms (16 samples) but p95 3.7 s: the writes in this mix create `customer_entity` token rows, so the no-match path was fast, see the probe note `results/2026-12-02-M-no-match-token-probe.md`.
5. **Other expensive statements:** the three `customer_interactions` queries (deal counts and the deal interaction list, 124–154 s total each, 135–163 ms mean) and the two `customer_deal_stage_transitions` queries (60–66 s total each, returning 16.8 M and 50.4 M rows over the run, 1,011 calls). The plans show index scans on `customer_interactions_org_tenant_status_idx` / `customer_interactions_type_idx` with the deal filter applied as a row filter, i.e. the deal id is not in the index condition. P3: worth a look by the module owner; not a limit at this load.

Conclusion for the soak: at 15 mixed VUs the stack is stable for 4 hours (no memory leak, no queue growth, no connection growth), but the user-visible tail is bad because of the shared event loop. The result does not show how the stack behaves at the knee for 4 hours; the profile asks for half of it.

## 8. Limitations of this run

- Protocol VUs do not hold SSE connections (core k6 has no EventSource); only browser VUs do, so SSE fan-out is under-represented.
- App runtime metrics (pool, event loop, heap) are exported by the OTLP metric reader every 60 s (the telemetry package builds the reader without an interval), so short spikes are averaged. The pool gauges are point samples at export time and can read 0 while the pool is saturated in between; use `DB pool wait p95`, `Postgres backends` and app `timeout exceeded when trying to connect` errors for pool saturation.
- Seeded records have no action_logs history; the changelog tab is sparse for them.
- The generator reaches the SUT over the internet (RTT p50 74.95 ms before the run): every k6 sample includes that path and its jitter. Runs are comparable only from the same generator location and connection.
