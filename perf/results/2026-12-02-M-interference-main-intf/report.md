# Perf report: 2026-12-02-M-interference-main-intf

## 1. Environment

| Item | Value |
|---|---|
| Run | 2026-12-02-M-interference-main-intf |
| Scenario / profile | interference / interference |
| Tier / dataset | M (anchor 2026-12-01, age 1 d, snapshot M-47fc68d2-202612011313) |
| Git SHA | e485d91c7ae7e07c7c9b691e1c00d30acb790918 |
| Image | sha256:64cf172388b7df29745ff8013bbe6b88601b8744474c55d7d0ede324b131a208 |
| Migration head | 37868d0c05f7dd75 (latest Migration20261127212933_customers) |
| Env hash | 11266ab24421085f218aa3c8be05c237821987e0c195a38460881ca1735641a2 |
| Notable overrides | OM_INIT_SUPERADMIN_EMAIL=superadmin@perf.local, TENANT_DATA_ENCRYPTION=true, ENABLE_CRUD_API_CACHE=true, NODE_ENV=production, RATE_LIMIT_LOGIN_IP_POINTS=10000, TELEMETRY_SAMPLING_RATIO=0.01, DB_POOL_MAX=20, DB_POOL_MIN=2, NODE_OPTIONS=--max-old-space-size=4096, WORKER_DB_POOL_MAX=8, WORKER_NODE_OPTIONS=--max-old-space-size=2048, REDIS_MAXMEMORY=1gb, PG_MAX_CONNECTIONS=100, PG_SHARED_BUFFERS=2GB, PG_EFFECTIVE_CACHE_SIZE=6GB, PG_WORK_MEM=32MB, PG_MAINTENANCE_WORK_MEM=512MB |
| Hardware | vps-8c16g nproc=8 memBytes=16361058304 disk_sda=ssd kernel=Linux 7.0.0-44-generic dockerCpus=8 dockerMemBytes=16361058304 |
| Generator | laptop-kris-home-wifi-tsexit, RTT p50 74.44 ms / p95 80.76 ms before the run, p50 71.28 ms / p95 76.96 ms after |
| k6 | k6 v1.8.2 (commit/682f083071, go1.26.4, linux/arm64) |
| Window | 2026-12-02T00:02:25.899Z → 2026-12-02T00:37:11.112Z |
| Modules | 77 static (10 env-gated not counted) |

## 2. Summary

- Saturation point: step injection (19 VUs): read p95 923 ms > 2x step control (417 ms)
- Worst endpoints by p95: `heavy.encrypted.sort:people.name` 11.7 s, `heavy.encrypted.sort:people.primaryEmail` 11.1 s, `heavy.bulk.owner:poll` 9119 ms
- Error budget: 13780 requests, 0.03% errors, 0.00% optimistic-lock conflicts
- Server-side p95 at the proxy (Caddy, excludes the generator network): run 1357 ms avg / 8750 ms peak; step control 893 ms avg / 8395 ms peak; step injection 3493 ms avg / 8750 ms peak; step recovery 312 ms avg / 493 ms peak
- Generator is remote (RTT p50 74.44 ms): k6 latencies include the network path; compare rounds on the server-side p95 above.
- **Network was noisy:** RTT p95 80.76 ms before the run; RTT p95 76.96 ms after the run. Treat k6 latencies of this run as unreliable; re-run if the server-side p95 does not explain the result.
- Previous comparable run: none

## 3. Latency per tag

Reference lines (non-failing): read p95 < 500 ms, errors < 1.00%. Warmup excluded. Source: k6 CSV output.

### Load steps

| Step | VUs | Requests | Req/s | Read p95 ms | Errors | Started |
|---|---|---|---|---|---|---|
| control | 19 | 4766 | 6.4 | 417 | 0.00% | 2026-12-02T00:05:26.000Z |
| injection | 19 | 4409 | 7.2 | 923 | 0.09% | 2026-12-02T00:16:27.000Z |
| recovery | 16 | 4605 | 7.4 | 363 | 0.00% | 2026-12-02T00:26:26.000Z |

### All measured steps

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | read | all | 96 | 166 | 408 | 667 | 818 | 0.00% | 0.00% | – |
| companies.list:definitions | read | all | 96 | 126 | 446 | 732 | 750 | 0.00% | 0.00% | – |
| companies.list:dictionary.lifecycle-stages | read | all | 96 | 167 | 478 | 799 | 817 | 0.00% | 0.00% | – |
| companies.list:dictionary.sources | read | all | 96 | 169 | 462 | 777 | 821 | 0.00% | 0.00% | – |
| companies.list:dictionary.statuses | read | all | 96 | 168 | 468 | 753 | 858 | 0.00% | 0.00% | – |
| companies.list:list | read | all | 192 | 215 | 1275 | 7332 | 10.5 s | 0.00% | 0.00% | over ref |
| companies.list:perspectives | read | all | 96 | 144 | 402 | 543 | 717 | 0.00% | 0.00% | – |
| company.360:counts | read | all | 88 | 116 | 280 | 429 | 435 | 0.00% | 0.00% | – |
| company.360:detail | read | all | 88 | 316 | 763 | 1452 | 3841 | 0.00% | 0.00% | over ref |
| company.360:dictionary.lifecycle-stages | read | all | 88 | 163 | 339 | 834 | 3649 | 0.00% | 0.00% | – |
| company.360:dictionary.sources | read | all | 88 | 164 | 361 | 1060 | 3640 | 0.00% | 0.00% | – |
| company.360:dictionary.statuses | read | all | 88 | 133 | 363 | 1043 | 3626 | 0.00% | 0.00% | – |
| company.360:people | read | all | 88 | 227 | 402 | 1121 | 3732 | 0.00% | 0.00% | – |
| company.360:planned | read | all | 88 | 153 | 352 | 628 | 669 | 0.00% | 0.00% | – |
| company.360:roles | read | all | 88 | 152 | 321 | 1046 | 3612 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | all | 17 | 108 | 178 | 237 | 252 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | all | 19 | 103 | 222 | 245 | 250 | 0.00% | 0.00% | – |
| company.360:tab.customer_accounts | read | all | 21 | 95.4 | 228 | 246 | 250 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | all | 20 | 107 | 328 | 340 | 344 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | all | 26 | 265 | 3086 | 8867 | 10.5 s | 0.00% | 0.00% | over ref |
| company.360:tab.eudr | read | all | 24 | 101 | 182 | 234 | 248 | 0.00% | 0.00% | – |
| company.360:tab.files | read | all | 16 | 103 | 150 | 174 | 180 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | all | 16 | 110 | 194 | 243 | 256 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | all | 17 | 106 | 282 | 325 | 336 | 0.00% | 0.00% | – |
| company.360:timeline | read | all | 88 | 140 | 400 | 561 | 609 | 0.00% | 0.00% | – |
| company.360:timeline.page | read | all | 11 | 133 | 309 | 380 | 398 | 0.00% | 0.00% | – |
| dashboard:layout | read | all | 29 | 143 | 360 | 866 | 1056 | 0.00% | 0.00% | – |
| dashboard:widget.customer-todos | read | all | 29 | 236 | 490 | 1032 | 1243 | 0.00% | 0.00% | – |
| dashboard:widget.new-customers | read | all | 29 | 176 | 355 | 961 | 1178 | 0.00% | 0.00% | – |
| dashboard:widget.new-deals | read | all | 29 | 157 | 373 | 783 | 935 | 0.00% | 0.00% | – |
| dashboard:widget.next-interactions | read | all | 29 | 174 | 405 | 901 | 1081 | 0.00% | 0.00% | – |
| deal.detail:comments | read | all | 61 | 213 | 424 | 1005 | 1091 | 0.00% | 0.00% | – |
| deal.detail:companies | read | all | 61 | 155 | 336 | 933 | 1073 | 0.00% | 0.00% | – |
| deal.detail:detail | read | all | 61 | 361 | 634 | 1634 | 1894 | 0.00% | 0.00% | over ref |
| deal.detail:interactions | read | all | 61 | 95.9 | 274 | 320 | 321 | 0.00% | 0.00% | – |
| deal.detail:people | read | all | 61 | 155 | 325 | 823 | 844 | 0.00% | 0.00% | – |
| deal.detail:planned | read | all | 61 | 269 | 503 | 914 | 938 | 0.00% | 0.00% | over ref |
| deals.list:definitions | read | all | 29 | 155 | 263 | 704 | 869 | 0.00% | 0.00% | – |
| deals.list:list | read | all | 58 | 418 | 1822 | 6301 | 10.7 s | 0.00% | 0.00% | over ref |
| deals.list:perspectives | read | all | 29 | 158 | 291 | 956 | 1206 | 0.00% | 0.00% | – |
| deals.list:pipelines | read | all | 29 | 154 | 235 | 758 | 960 | 0.00% | 0.00% | – |
| deals.list:summary | read | all | 29 | 762 | 1167 | 2065 | 2413 | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | all | 61 | 117 | 342 | 507 | 698 | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | all | 61 | 381 | 4199 | 4364 | 4399 | 0.00% | 0.00% | over ref |
| deals.pipeline:dictionary.currency | read | all | 61 | 261 | 1017 | 2247 | 3892 | 0.00% | 0.00% | over ref |
| deals.pipeline:lane | read | all | 488 | 194 | 366 | 396 | 436 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | all | 61 | 112 | 634 | 2085 | 3870 | 0.00% | 0.00% | over ref |
| deals.pipeline:stages | read | all | 61 | 107 | 339 | 401 | 466 | 0.00% | 0.00% | – |
| heavy.bulk.owner:poll | heavy | all | 21 | 103 | 9119 | 10.4 s | 10.7 s | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.1000 | heavy | all | 2 | 298 | 315 | 317 | 317 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | all | 75 | 470 | 1849 | 2641 | 3893 | 0.00% | 0.00% | – |
| heavy.deals.map:page | heavy | all | 75 | 896 | 2490 | 4542 | 4586 | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | all | 16 | 937 | 1189 | 1254 | 1270 | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | all | 16 | 940 | 1141 | 1211 | 1228 | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | all | 16 | 999 | 1198 | 1255 | 1270 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | all | 4 | 3867 | 4226 | 4263 | 4272 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | all | 3 | 6221 | 6414 | 6431 | 6436 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | all | 4 | 11.0 s | 11.7 s | 11.8 s | 11.8 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | all | 4 | 10.8 s | 11.1 s | 11.2 s | 11.2 s | 0.00% | 0.00% | – |
| login:features | auth | all | 10 | 105 | 3159 | 5131 | 5624 | 0.00% | 0.00% | – |
| login:login | auth | all | 73 | 172 | 387 | 1679 | 3065 | 0.00% | 0.00% | – |
| people.list:assignable.staff | read | all | 219 | 210 | 448 | 1005 | 6895 | 0.00% | 0.00% | – |
| people.list:definitions | read | all | 219 | 111 | 378 | 743 | 921 | 0.00% | 0.00% | – |
| people.list:dictionary.lifecycle-stages | read | all | 219 | 226 | 502 | 962 | 6742 | 0.00% | 0.00% | over ref |
| people.list:dictionary.sources | read | all | 219 | 226 | 422 | 899 | 1068 | 0.00% | 0.00% | – |
| people.list:dictionary.statuses | read | all | 219 | 225 | 399 | 913 | 1069 | 0.00% | 0.00% | – |
| people.list:list | read | all | 438 | 277 | 1008 | 6434 | 11.2 s | 0.00% | 0.00% | over ref |
| people.list:perspectives | read | all | 219 | 189 | 349 | 913 | 6990 | 0.00% | 0.00% | – |
| person.360:counts | read | all | 228 | 105 | 312 | 502 | 656 | 0.00% | 0.00% | – |
| person.360:detail | read | all | 228 | 240 | 1146 | 3354 | 11.5 s | 0.00% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | all | 228 | 154 | 572 | 998 | 10.8 s | 0.00% | 0.00% | over ref |
| person.360:dictionary.sources | read | all | 228 | 158 | 638 | 976 | 10.8 s | 0.00% | 0.00% | over ref |
| person.360:dictionary.statuses | read | all | 228 | 133 | 653 | 940 | 10.7 s | 0.00% | 0.00% | over ref |
| person.360:planned | read | all | 228 | 164 | 451 | 662 | 10.7 s | 0.00% | 0.00% | – |
| person.360:roles | read | all | 228 | 157 | 554 | 948 | 10.9 s | 0.00% | 0.00% | over ref |
| person.360:tab.addresses | read | all | 40 | 119 | 284 | 288 | 290 | 0.00% | 0.00% | – |
| person.360:tab.changelog | read | all | 49 | 107 | 244 | 669 | 1030 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | all | 43 | 121 | 269 | 318 | 335 | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | all | 52 | 101 | 182 | 254 | 280 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | all | 58 | 114 | 220 | 274 | 318 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | all | 55 | 122 | 345 | 392 | 411 | 0.00% | 0.00% | – |
| person.360:tab.files | read | all | 59 | 103 | 275 | 604 | 1032 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | all | 49 | 111 | 185 | 291 | 353 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | all | 51 | 109 | 233 | 387 | 457 | 0.00% | 0.00% | – |
| person.360:timeline | read | all | 228 | 156 | 433 | 846 | 3761 | 0.00% | 0.00% | – |
| person.360:timeline.page | read | all | 21 | 128 | 281 | 507 | 563 | 0.00% | 0.00% | – |
| search.global:query | read | all | 11 | 2453 | 4149 | 4634 | 4756 | 0.00% | 0.00% | over ref |
| search.list:common | read | all | 5 | 1408 | 2996 | 3183 | 3229 | 0.00% | 0.00% | over ref |
| search.list:noHit | read | all | 3 | 124 | 2196 | 2380 | 2426 | 0.00% | 0.00% | over ref |
| search.list:prefix | read | all | 7 | 2034 | 5225 | 5753 | 5885 | 0.00% | 0.00% | over ref |
| search.list:unique | read | all | 4 | 221 | 281 | 289 | 291 | 0.00% | 0.00% | – |
| shell:ai.actions | shell | all | 811 | 112 | 409 | 843 | 9284 | 0.00% | 0.00% | – |
| shell:feature.check | shell | all | 811 | 136 | 2275 | 6997 | 9919 | 0.25% | 0.00% | – |
| shell:messages.unread | shell | all | 811 | 152 | 2373 | 7106 | 10.3 s | 0.00% | 0.00% | – |
| shell:notifications | shell | all | 811 | 193 | 2524 | 7678 | 10.4 s | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | all | 811 | 191 | 2497 | 7675 | 10.4 s | 0.00% | 0.00% | – |
| shell:organization.switcher | shell | all | 811 | 174 | 2380 | 7793 | 10.5 s | 0.00% | 0.00% | – |
| shell:progress.active | shell | all | 811 | 196 | 2577 | 7710 | 10.5 s | 0.00% | 0.00% | – |
| write.deal.comment:create | write | all | 17 | 134 | 259 | 260 | 260 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | all | 17 | 273 | 456 | 572 | 600 | 0.00% | 0.00% | – |
| write.deal.create:create | write | all | 14 | 171 | 1300 | 1990 | 2162 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | all | 33 | 270 | 3826 | 8486 | 9660 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | all | 33 | 222 | 6852 | 10.4 s | 10.8 s | 3.03% | 0.00% | – |
| write.interaction:create | write | all | 86 | 193 | 3328 | 7908 | 8123 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | all | 86 | 106 | 200 | 269 | 352 | 0.00% | 0.00% | – |
| write.person.create:address | write | all | 28 | 125 | 318 | 532 | 585 | 0.00% | 0.00% | – |
| write.person.create:create | write | all | 28 | 214 | 6762 | 8192 | 8716 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | all | 42 | 135 | 539 | 2908 | 3415 | 0.00% | 0.00% | – |
| write.person.edit:update | write | all | 42 | 372 | 2268 | 7038 | 8484 | 2.38% | 0.00% | – |
| write.tag.assign:assign | write | all | 14 | 116 | 487 | 613 | 644 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | all | 13 | 184 | 265 | 267 | 268 | 0.00% | 0.00% | – |
| write.task.complete:create | write | all | 10 | 195 | 515 | 680 | 722 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | all | 13 | 96.1 | 167 | 190 | 196 | 0.00% | 0.00% | – |

### By step

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| login:login | auth | control | 30 | 168 | 327 | 389 | 408 | 0.00% | 0.00% | – |
| shell:feature.check | shell | control | 284 | 137 | 320 | 3000 | 3645 | 0.00% | 0.00% | – |
| shell:messages.unread | shell | control | 284 | 157 | 325 | 3462 | 3625 | 0.00% | 0.00% | – |
| shell:notifications | shell | control | 284 | 195 | 374 | 3512 | 3606 | 0.00% | 0.00% | – |
| shell:progress.active | shell | control | 284 | 197 | 397 | 3516 | 3790 | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | control | 284 | 192 | 374 | 3509 | 3765 | 0.00% | 0.00% | – |
| shell:organization.switcher | shell | control | 284 | 173 | 349 | 3009 | 3594 | 0.00% | 0.00% | – |
| shell:ai.actions | shell | control | 284 | 111 | 264 | 412 | 3728 | 0.00% | 0.00% | – |
| person.360:dictionary.statuses | read | control | 78 | 122 | 321 | 1203 | 3830 | 0.00% | 0.00% | – |
| person.360:dictionary.lifecycle-stages | read | control | 78 | 159 | 329 | 1222 | 3815 | 0.00% | 0.00% | – |
| person.360:dictionary.sources | read | control | 78 | 162 | 316 | 1225 | 3865 | 0.00% | 0.00% | – |
| person.360:roles | read | control | 78 | 161 | 311 | 1217 | 3865 | 0.00% | 0.00% | – |
| person.360:planned | read | control | 78 | 164 | 370 | 456 | 463 | 0.00% | 0.00% | – |
| person.360:detail | read | control | 78 | 235 | 854 | 3984 | 4084 | 0.00% | 0.00% | over ref |
| person.360:counts | read | control | 78 | 98.5 | 286 | 322 | 373 | 0.00% | 0.00% | – |
| person.360:timeline | read | control | 78 | 156 | 419 | 1225 | 3761 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | control | 24 | 108 | 185 | 226 | 238 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | control | 21 | 243 | 338 | 368 | 375 | 0.00% | 0.00% | – |
| deals.list:pipelines | read | control | 14 | 153 | 217 | 235 | 239 | 0.00% | 0.00% | – |
| deals.list:definitions | read | control | 14 | 153 | 206 | 214 | 215 | 0.00% | 0.00% | – |
| deals.list:perspectives | read | control | 14 | 157 | 251 | 256 | 257 | 0.00% | 0.00% | – |
| deals.list:list | read | control | 28 | 414 | 522 | 548 | 555 | 0.00% | 0.00% | over ref |
| deals.list:summary | read | control | 14 | 774 | 1011 | 1131 | 1161 | 0.00% | 0.00% | over ref |
| companies.list:definitions | read | control | 29 | 135 | 227 | 234 | 234 | 0.00% | 0.00% | – |
| companies.list:dictionary.statuses | read | control | 29 | 181 | 263 | 289 | 293 | 0.00% | 0.00% | – |
| companies.list:list | read | control | 58 | 218 | 360 | 1412 | 2321 | 0.00% | 0.00% | – |
| companies.list:dictionary.lifecycle-stages | read | control | 29 | 187 | 296 | 358 | 377 | 0.00% | 0.00% | – |
| companies.list:dictionary.sources | read | control | 29 | 181 | 235 | 274 | 289 | 0.00% | 0.00% | – |
| companies.list:perspectives | read | control | 29 | 143 | 246 | 400 | 457 | 0.00% | 0.00% | – |
| companies.list:assignable.staff | read | control | 29 | 169 | 262 | 389 | 435 | 0.00% | 0.00% | – |
| people.list:definitions | read | control | 85 | 114 | 252 | 311 | 361 | 0.00% | 0.00% | – |
| people.list:perspectives | read | control | 85 | 199 | 310 | 338 | 410 | 0.00% | 0.00% | – |
| people.list:dictionary.lifecycle-stages | read | control | 85 | 225 | 325 | 371 | 378 | 0.00% | 0.00% | – |
| people.list:dictionary.sources | read | control | 85 | 230 | 325 | 367 | 404 | 0.00% | 0.00% | – |
| people.list:dictionary.statuses | read | control | 85 | 225 | 320 | 364 | 370 | 0.00% | 0.00% | – |
| people.list:list | read | control | 170 | 280 | 477 | 761 | 3177 | 0.00% | 0.00% | – |
| people.list:assignable.staff | read | control | 85 | 216 | 321 | 352 | 361 | 0.00% | 0.00% | – |
| person.360:tab.files | read | control | 19 | 103 | 182 | 256 | 274 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | control | 21 | 113 | 153 | 166 | 169 | 0.00% | 0.00% | – |
| login:features | auth | control | 7 | 103 | 143 | 146 | 146 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | control | 15 | 110 | 210 | 240 | 248 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | control | 19 | 111 | 200 | 238 | 247 | 0.00% | 0.00% | – |
| deals.pipeline:dictionary.currency | read | control | 19 | 228 | 543 | 654 | 681 | 0.00% | 0.00% | over ref |
| company.360:dictionary.statuses | read | control | 33 | 137 | 356 | 2614 | 3626 | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | control | 19 | 518 | 4228 | 4318 | 4341 | 0.00% | 0.00% | over ref |
| company.360:dictionary.sources | read | control | 33 | 171 | 359 | 2615 | 3640 | 0.00% | 0.00% | – |
| company.360:dictionary.lifecycle-stages | read | control | 33 | 167 | 336 | 2595 | 3649 | 0.00% | 0.00% | – |
| company.360:roles | read | control | 33 | 157 | 371 | 2609 | 3612 | 0.00% | 0.00% | – |
| company.360:people | read | control | 33 | 232 | 409 | 2681 | 3732 | 0.00% | 0.00% | – |
| deals.pipeline:stages | read | control | 19 | 120 | 348 | 356 | 358 | 0.00% | 0.00% | – |
| company.360:counts | read | control | 33 | 115 | 289 | 399 | 435 | 0.00% | 0.00% | – |
| deals.pipeline:aggregate | read | control | 19 | 135 | 346 | 374 | 381 | 0.00% | 0.00% | – |
| company.360:planned | read | control | 33 | 154 | 424 | 594 | 622 | 0.00% | 0.00% | – |
| company.360:timeline | read | control | 33 | 139 | 381 | 468 | 497 | 0.00% | 0.00% | – |
| company.360:detail | read | control | 33 | 317 | 803 | 2885 | 3841 | 0.00% | 0.00% | over ref |
| deals.pipeline:lane | read | control | 152 | 209 | 349 | 365 | 366 | 0.00% | 0.00% | – |
| person.360:timeline.page | read | control | 8 | 131 | 251 | 275 | 281 | 0.00% | 0.00% | – |
| company.360:timeline.page | read | control | 6 | 160 | 212 | 218 | 219 | 0.00% | 0.00% | – |
| company.360:tab.customer_accounts | read | control | 9 | 98.6 | 204 | 223 | 228 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | control | 6 | 123 | 227 | 246 | 250 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | control | 11 | 109 | 140 | 159 | 163 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | control | 5 | 107 | 178 | 190 | 193 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | control | 9 | 117 | 337 | 342 | 344 | 0.00% | 0.00% | – |
| write.deal.create:create | write | control | 6 | 300 | 724 | 813 | 835 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | control | 17 | 147 | 1118 | 2956 | 3415 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | control | 12 | 268 | 2070 | 3560 | 3932 | 0.00% | 0.00% | over ref |
| deal.detail:people | read | control | 19 | 159 | 292 | 318 | 325 | 0.00% | 0.00% | – |
| deal.detail:detail | read | control | 19 | 365 | 554 | 618 | 634 | 0.00% | 0.00% | over ref |
| deal.detail:comments | read | control | 19 | 218 | 372 | 380 | 382 | 0.00% | 0.00% | – |
| deal.detail:planned | read | control | 19 | 274 | 412 | 485 | 503 | 0.00% | 0.00% | – |
| deal.detail:companies | read | control | 19 | 163 | 328 | 334 | 336 | 0.00% | 0.00% | – |
| deal.detail:interactions | read | control | 19 | 95.9 | 204 | 292 | 314 | 0.00% | 0.00% | – |
| company.360:tab.files | read | control | 5 | 104 | 165 | 177 | 180 | 0.00% | 0.00% | – |
| person.360:tab.changelog | read | control | 17 | 102 | 139 | 151 | 153 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | control | 7 | 118 | 231 | 251 | 256 | 0.00% | 0.00% | – |
| write.person.create:create | write | control | 9 | 208 | 435 | 515 | 535 | 0.00% | 0.00% | – |
| write.person.create:address | write | control | 9 | 122 | 132 | 133 | 133 | 0.00% | 0.00% | – |
| write.person.edit:update | write | control | 17 | 406 | 854 | 2035 | 2330 | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | control | 5 | 117 | 346 | 391 | 403 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | control | 5 | 109 | 233 | 248 | 252 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | control | 7 | 86.1 | 106 | 106 | 106 | 0.00% | 0.00% | – |
| write.task.complete:create | write | control | 6 | 190 | 259 | 262 | 263 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | control | 7 | 156 | 266 | 267 | 268 | 0.00% | 0.00% | – |
| write.interaction:create | write | control | 31 | 187 | 244 | 2069 | 2845 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | control | 31 | 106 | 168 | 208 | 225 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | control | 9 | 270 | 518 | 622 | 648 | 0.00% | 0.00% | – |
| company.360:tab.eudr | read | control | 8 | 107 | 133 | 141 | 143 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | control | 5 | 265 | 364 | 382 | 386 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | control | 5 | 146 | 260 | 260 | 260 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | control | 9 | 214 | 889 | 1208 | 1288 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | control | 14 | 136 | 278 | 291 | 294 | 0.00% | 0.00% | – |
| dashboard:layout | read | control | 7 | 146 | 229 | 244 | 248 | 0.00% | 0.00% | – |
| dashboard:widget.new-customers | read | control | 7 | 168 | 255 | 271 | 275 | 0.00% | 0.00% | – |
| dashboard:widget.new-deals | read | control | 7 | 157 | 236 | 253 | 257 | 0.00% | 0.00% | – |
| dashboard:widget.next-interactions | read | control | 7 | 179 | 260 | 277 | 282 | 0.00% | 0.00% | – |
| dashboard:widget.customer-todos | read | control | 7 | 271 | 345 | 364 | 369 | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | control | 14 | 106 | 171 | 180 | 182 | 0.00% | 0.00% | – |
| search.global:query | read | control | 3 | 2453 | 3433 | 3520 | 3542 | 0.00% | 0.00% | over ref |
| search.list:prefix | read | control | 1 | 2034 | 2034 | 2034 | 2034 | 0.00% | 0.00% | over ref |
| search.list:unique | read | control | 1 | 166 | 166 | 166 | 166 | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.1000 | heavy | control | 1 | 279 | 279 | 279 | 279 | 0.00% | 0.00% | – |
| write.interaction:create | write | injection | 26 | 217 | 6997 | 8060 | 8123 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | injection | 26 | 102 | 179 | 309 | 352 | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | control | 1 | 1100 | 1100 | 1100 | 1100 | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | control | 1 | 1162 | 1162 | 1162 | 1162 | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | control | 1 | 1162 | 1162 | 1162 | 1162 | 0.00% | 0.00% | – |
| shell:messages.unread | shell | injection | 250 | 168 | 5161 | 8822 | 10.3 s | 0.00% | 0.00% | – |
| shell:notifications | shell | injection | 250 | 198 | 5469 | 9149 | 10.4 s | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | injection | 250 | 197 | 5454 | 9014 | 10.4 s | 0.00% | 0.00% | – |
| shell:progress.active | shell | injection | 250 | 202 | 5427 | 9198 | 10.5 s | 0.00% | 0.00% | – |
| shell:feature.check | shell | injection | 250 | 146 | 5158 | 8757 | 9919 | 0.80% | 0.00% | – |
| shell:organization.switcher | shell | injection | 250 | 185 | 5319 | 8735 | 10.5 s | 0.00% | 0.00% | – |
| shell:ai.actions | shell | injection | 250 | 118 | 765 | 931 | 9284 | 0.00% | 0.00% | – |
| people.list:definitions | read | injection | 65 | 149 | 727 | 841 | 921 | 0.00% | 0.00% | over ref |
| people.list:dictionary.statuses | read | injection | 65 | 241 | 885 | 991 | 1069 | 0.00% | 0.00% | over ref |
| people.list:dictionary.sources | read | injection | 65 | 240 | 885 | 977 | 1068 | 0.00% | 0.00% | over ref |
| people.list:dictionary.lifecycle-stages | read | injection | 65 | 249 | 939 | 3088 | 6742 | 0.00% | 0.00% | over ref |
| people.list:list | read | injection | 130 | 294 | 4901 | 9869 | 11.2 s | 0.00% | 0.00% | over ref |
| people.list:assignable.staff | read | injection | 65 | 231 | 893 | 3150 | 6895 | 0.00% | 0.00% | over ref |
| people.list:perspectives | read | injection | 65 | 212 | 839 | 3127 | 6990 | 0.00% | 0.00% | over ref |
| heavy.bulk.owner:poll | heavy | control | 10 | 106 | 9694 | 10.5 s | 10.7 s | 0.00% | 0.00% | – |
| person.360:dictionary.statuses | read | injection | 75 | 148 | 832 | 3482 | 10.7 s | 0.00% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | injection | 75 | 164 | 872 | 3555 | 10.8 s | 0.00% | 0.00% | over ref |
| person.360:dictionary.sources | read | injection | 75 | 188 | 840 | 3542 | 10.8 s | 0.00% | 0.00% | over ref |
| person.360:roles | read | injection | 75 | 169 | 851 | 3561 | 10.9 s | 0.00% | 0.00% | over ref |
| person.360:detail | read | injection | 75 | 274 | 1536 | 4262 | 11.5 s | 0.00% | 0.00% | over ref |
| person.360:planned | read | injection | 75 | 177 | 652 | 3301 | 10.7 s | 0.00% | 0.00% | over ref |
| person.360:timeline | read | injection | 75 | 173 | 518 | 927 | 937 | 0.00% | 0.00% | over ref |
| person.360:counts | read | injection | 75 | 123 | 415 | 600 | 656 | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | injection | 9 | 106 | 228 | 270 | 280 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | injection | 25 | 111 | 303 | 424 | 457 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | injection | 14 | 285 | 7276 | 9183 | 9660 | 0.00% | 0.00% | – |
| person.360:tab.files | read | injection | 20 | 111 | 332 | 892 | 1032 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | injection | 16 | 128 | 287 | 289 | 290 | 0.00% | 0.00% | – |
| login:login | auth | injection | 22 | 194 | 1132 | 2661 | 3065 | 0.00% | 0.00% | – |
| login:features | auth | injection | 3 | 107 | 5073 | 5514 | 5624 | 0.00% | 0.00% | – |
| heavy.deals.map:page | heavy | injection | 75 | 896 | 2490 | 4542 | 4586 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | injection | 4 | 11.0 s | 11.7 s | 11.8 s | 11.8 s | 0.00% | 0.00% | – |
| dashboard:layout | read | injection | 8 | 143 | 780 | 1001 | 1056 | 0.00% | 0.00% | over ref |
| dashboard:widget.new-deals | read | injection | 8 | 144 | 691 | 887 | 935 | 0.00% | 0.00% | over ref |
| dashboard:widget.new-customers | read | injection | 8 | 179 | 866 | 1116 | 1178 | 0.00% | 0.00% | over ref |
| deals.list:definitions | read | injection | 5 | 181 | 733 | 842 | 869 | 0.00% | 0.00% | over ref |
| deals.list:pipelines | read | injection | 5 | 182 | 808 | 930 | 960 | 0.00% | 0.00% | over ref |
| dashboard:widget.customer-todos | read | injection | 8 | 226 | 908 | 1176 | 1243 | 0.00% | 0.00% | over ref |
| dashboard:widget.next-interactions | read | injection | 8 | 162 | 783 | 1021 | 1081 | 0.00% | 0.00% | over ref |
| person.360:tab.changelog | read | injection | 19 | 110 | 354 | 894 | 1030 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | injection | 75 | 470 | 1849 | 2641 | 3893 | 0.00% | 0.00% | – |
| deals.list:perspectives | read | injection | 5 | 167 | 1004 | 1165 | 1206 | 0.00% | 0.00% | over ref |
| companies.list:definitions | read | injection | 37 | 142 | 613 | 743 | 750 | 0.00% | 0.00% | over ref |
| deals.list:list | read | injection | 10 | 1036 | 7220 | 9975 | 10.7 s | 0.00% | 0.00% | over ref |
| companies.list:dictionary.sources | read | injection | 37 | 194 | 719 | 805 | 821 | 0.00% | 0.00% | over ref |
| companies.list:dictionary.statuses | read | injection | 37 | 191 | 720 | 818 | 858 | 0.00% | 0.00% | over ref |
| companies.list:list | read | injection | 74 | 228 | 4433 | 9351 | 10.5 s | 0.00% | 0.00% | over ref |
| companies.list:dictionary.lifecycle-stages | read | injection | 37 | 187 | 749 | 810 | 817 | 0.00% | 0.00% | over ref |
| companies.list:assignable.staff | read | injection | 37 | 182 | 624 | 761 | 818 | 0.00% | 0.00% | over ref |
| companies.list:perspectives | read | injection | 37 | 160 | 515 | 651 | 717 | 0.00% | 0.00% | over ref |
| write.deal.stage:update | write | injection | 14 | 228 | 9959 | 10.7 s | 10.8 s | 7.14% | 0.00% | – |
| person.360:tab.customer_groups | read | injection | 21 | 128 | 242 | 303 | 318 | 0.00% | 0.00% | – |
| deals.list:summary | read | injection | 5 | 901 | 2165 | 2363 | 2413 | 0.00% | 0.00% | over ref |
| write.person.edit:detail | write | injection | 9 | 130 | 1459 | 2035 | 2178 | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | injection | 14 | 929 | 1169 | 1250 | 1270 | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | injection | 14 | 938 | 1153 | 1213 | 1228 | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | injection | 14 | 993 | 1199 | 1256 | 1270 | 0.00% | 0.00% | – |
| write.person.create:create | write | injection | 11 | 235 | 7745 | 8522 | 8716 | 0.00% | 0.00% | – |
| write.person.create:address | write | injection | 11 | 124 | 486 | 565 | 585 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | injection | 16 | 125 | 267 | 270 | 270 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | injection | 12 | 117 | 287 | 325 | 335 | 0.00% | 0.00% | – |
| write.person.edit:update | write | injection | 9 | 359 | 7073 | 8202 | 8484 | 11.11% | 0.00% | – |
| company.360:dictionary.statuses | read | injection | 24 | 125 | 558 | 641 | 657 | 0.00% | 0.00% | over ref |
| company.360:dictionary.sources | read | injection | 24 | 160 | 445 | 624 | 674 | 0.00% | 0.00% | – |
| company.360:dictionary.lifecycle-stages | read | injection | 24 | 164 | 375 | 408 | 413 | 0.00% | 0.00% | – |
| company.360:people | read | injection | 24 | 227 | 483 | 677 | 731 | 0.00% | 0.00% | – |
| company.360:roles | read | injection | 24 | 150 | 530 | 640 | 662 | 0.00% | 0.00% | over ref |
| company.360:planned | read | injection | 24 | 156 | 468 | 628 | 669 | 0.00% | 0.00% | – |
| company.360:detail | read | injection | 24 | 324 | 1037 | 1093 | 1095 | 0.00% | 0.00% | over ref |
| company.360:timeline | read | injection | 24 | 156 | 537 | 596 | 609 | 0.00% | 0.00% | over ref |
| company.360:counts | read | injection | 24 | 128 | 279 | 396 | 428 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | injection | 3 | 106 | 113 | 114 | 114 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | injection | 5 | 266 | 322 | 333 | 336 | 0.00% | 0.00% | – |
| search.list:unique | read | injection | 2 | 259 | 287 | 290 | 291 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | injection | 12 | 127 | 244 | 331 | 353 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | injection | 4 | 10.8 s | 11.1 s | 11.2 s | 11.2 s | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | injection | 18 | 117 | 776 | 871 | 895 | 0.00% | 0.00% | over ref |
| deals.pipeline:dictionary.currency | read | injection | 18 | 323 | 1137 | 1147 | 1150 | 0.00% | 0.00% | over ref |
| deals.pipeline:companies | read | injection | 18 | 406 | 1679 | 3526 | 3988 | 0.00% | 0.00% | over ref |
| deals.pipeline:stages | read | injection | 18 | 110 | 358 | 444 | 466 | 0.00% | 0.00% | – |
| deals.pipeline:aggregate | read | injection | 18 | 120 | 409 | 640 | 698 | 0.00% | 0.00% | – |
| deals.pipeline:lane | read | injection | 144 | 190 | 369 | 394 | 394 | 0.00% | 0.00% | – |
| person.360:timeline.page | read | injection | 6 | 119 | 134 | 136 | 137 | 0.00% | 0.00% | – |
| search.global:query | read | injection | 5 | 2645 | 4344 | 4673 | 4756 | 0.00% | 0.00% | over ref |
| deal.detail:people | read | injection | 18 | 155 | 814 | 838 | 844 | 0.00% | 0.00% | over ref |
| deal.detail:companies | read | injection | 18 | 168 | 874 | 1033 | 1073 | 0.00% | 0.00% | over ref |
| deal.detail:comments | read | injection | 18 | 220 | 968 | 1067 | 1091 | 0.00% | 0.00% | over ref |
| deal.detail:planned | read | injection | 18 | 300 | 904 | 931 | 938 | 0.00% | 0.00% | over ref |
| deal.detail:detail | read | injection | 18 | 396 | 1526 | 1820 | 1894 | 0.00% | 0.00% | over ref |
| deal.detail:interactions | read | injection | 18 | 97.6 | 320 | 321 | 321 | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | injection | 6 | 130 | 539 | 623 | 644 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | injection | 4 | 3867 | 4226 | 4263 | 4272 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | injection | 3 | 283 | 569 | 594 | 600 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | injection | 3 | 138 | 189 | 193 | 194 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | injection | 7 | 109 | 173 | 193 | 198 | 0.00% | 0.00% | – |
| company.360:tab.files | read | injection | 3 | 102 | 105 | 105 | 105 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | injection | 6 | 124 | 155 | 158 | 159 | 0.00% | 0.00% | – |
| company.360:timeline.page | read | injection | 2 | 258 | 384 | 395 | 398 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | injection | 5 | 106 | 117 | 118 | 119 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | injection | 6 | 289 | 7987 | 10.0 s | 10.5 s | 0.00% | 0.00% | over ref |
| heavy.encrypted.sort:deals.title | heavy | injection | 3 | 6221 | 6414 | 6431 | 6436 | 0.00% | 0.00% | – |
| company.360:tab.customer_accounts | read | injection | 6 | 119 | 225 | 245 | 250 | 0.00% | 0.00% | – |
| search.list:noHit | read | injection | 2 | 1267 | 2310 | 2403 | 2426 | 0.00% | 0.00% | over ref |
| write.deal.create:create | write | injection | 7 | 160 | 1565 | 2043 | 2162 | 0.00% | 0.00% | – |
| company.360:tab.eudr | read | injection | 7 | 105 | 213 | 241 | 248 | 0.00% | 0.00% | – |
| search.list:common | read | injection | 2 | 739 | 894 | 907 | 911 | 0.00% | 0.00% | over ref |
| write.task.complete:tasks | write | injection | 4 | 100.0 | 181 | 193 | 196 | 0.00% | 0.00% | – |
| write.task.complete:create | write | injection | 4 | 201 | 645 | 706 | 722 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | injection | 4 | 187 | 192 | 192 | 192 | 0.00% | 0.00% | – |
| search.list:prefix | read | injection | 3 | 2136 | 3531 | 3655 | 3686 | 0.00% | 0.00% | over ref |
| heavy.bulk.owner:post.1000 | heavy | injection | 1 | 317 | 317 | 317 | 317 | 0.00% | 0.00% | – |
| heavy.bulk.owner:poll | heavy | injection | 11 | 100 | 4638 | 8223 | 9119 | 0.00% | 0.00% | – |
| shell:feature.check | shell | recovery | 277 | 133 | 216 | 1401 | 2860 | 0.00% | 0.00% | – |
| shell:organization.switcher | shell | recovery | 277 | 162 | 291 | 1408 | 2922 | 0.00% | 0.00% | – |
| shell:messages.unread | shell | recovery | 277 | 142 | 257 | 1423 | 2887 | 0.00% | 0.00% | – |
| login:login | auth | recovery | 21 | 162 | 321 | 362 | 373 | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | recovery | 277 | 186 | 299 | 1453 | 2902 | 0.00% | 0.00% | – |
| shell:notifications | shell | recovery | 277 | 190 | 314 | 1458 | 2922 | 0.00% | 0.00% | – |
| shell:progress.active | shell | recovery | 277 | 192 | 323 | 1458 | 2922 | 0.00% | 0.00% | – |
| shell:ai.actions | shell | recovery | 277 | 109 | 222 | 308 | 3877 | 0.00% | 0.00% | – |
| person.360:dictionary.statuses | read | recovery | 75 | 130 | 253 | 292 | 347 | 0.00% | 0.00% | – |
| person.360:dictionary.lifecycle-stages | read | recovery | 75 | 144 | 260 | 378 | 398 | 0.00% | 0.00% | – |
| person.360:dictionary.sources | read | recovery | 75 | 147 | 282 | 326 | 404 | 0.00% | 0.00% | – |
| person.360:roles | read | recovery | 75 | 146 | 233 | 334 | 437 | 0.00% | 0.00% | – |
| person.360:planned | read | recovery | 75 | 145 | 294 | 350 | 410 | 0.00% | 0.00% | – |
| person.360:counts | read | recovery | 75 | 99.4 | 213 | 230 | 242 | 0.00% | 0.00% | – |
| person.360:detail | read | recovery | 75 | 216 | 477 | 569 | 632 | 0.00% | 0.00% | – |
| person.360:timeline | read | recovery | 75 | 149 | 261 | 314 | 333 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | recovery | 13 | 111 | 157 | 187 | 195 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | recovery | 16 | 103 | 203 | 220 | 224 | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | recovery | 1 | 1109 | 1109 | 1109 | 1109 | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | recovery | 1 | 1113 | 1113 | 1113 | 1113 | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | recovery | 1 | 1173 | 1173 | 1173 | 1173 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | recovery | 18 | 113 | 369 | 403 | 411 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | recovery | 9 | 117 | 248 | 277 | 284 | 0.00% | 0.00% | – |
| deals.list:pipelines | read | recovery | 10 | 145 | 227 | 228 | 228 | 0.00% | 0.00% | – |
| person.360:tab.files | read | recovery | 20 | 96.5 | 170 | 181 | 184 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | recovery | 17 | 117 | 186 | 214 | 221 | 0.00% | 0.00% | – |
| deals.list:perspectives | read | recovery | 10 | 148 | 277 | 307 | 314 | 0.00% | 0.00% | – |
| deals.list:definitions | read | recovery | 10 | 146 | 261 | 276 | 280 | 0.00% | 0.00% | – |
| deals.list:list | read | recovery | 20 | 423 | 551 | 557 | 558 | 0.00% | 0.00% | over ref |
| deals.list:summary | read | recovery | 10 | 702 | 870 | 882 | 885 | 0.00% | 0.00% | over ref |
| write.deal.comment:detail | write | recovery | 9 | 273 | 382 | 413 | 420 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | recovery | 9 | 129 | 221 | 224 | 224 | 0.00% | 0.00% | – |
| company.360:dictionary.statuses | read | recovery | 31 | 137 | 215 | 234 | 241 | 0.00% | 0.00% | – |
| company.360:dictionary.lifecycle-stages | read | recovery | 31 | 156 | 246 | 320 | 347 | 0.00% | 0.00% | – |
| company.360:dictionary.sources | read | recovery | 31 | 157 | 238 | 252 | 257 | 0.00% | 0.00% | – |
| company.360:roles | read | recovery | 31 | 148 | 257 | 269 | 270 | 0.00% | 0.00% | – |
| company.360:people | read | recovery | 31 | 219 | 305 | 329 | 335 | 0.00% | 0.00% | – |
| company.360:planned | read | recovery | 31 | 150 | 301 | 338 | 353 | 0.00% | 0.00% | – |
| company.360:detail | read | recovery | 31 | 299 | 529 | 561 | 572 | 0.00% | 0.00% | over ref |
| company.360:counts | read | recovery | 31 | 111 | 226 | 321 | 354 | 0.00% | 0.00% | – |
| company.360:timeline | read | recovery | 31 | 132 | 306 | 343 | 356 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | recovery | 8 | 102 | 179 | 211 | 219 | 0.00% | 0.00% | – |
| company.360:tab.customer_accounts | read | recovery | 6 | 91.5 | 100 | 102 | 102 | 0.00% | 0.00% | – |
| write.person.create:create | write | recovery | 8 | 207 | 369 | 391 | 397 | 0.00% | 0.00% | – |
| write.person.create:address | write | recovery | 8 | 132 | 157 | 159 | 159 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | recovery | 6 | 106 | 116 | 116 | 117 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | recovery | 8 | 259 | 295 | 295 | 295 | 0.00% | 0.00% | – |
| write.interaction:create | write | recovery | 29 | 185 | 307 | 636 | 762 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | recovery | 29 | 103 | 210 | 243 | 254 | 0.00% | 0.00% | – |
| people.list:definitions | read | recovery | 69 | 103 | 222 | 246 | 250 | 0.00% | 0.00% | – |
| people.list:list | read | recovery | 138 | 268 | 366 | 461 | 535 | 0.00% | 0.00% | – |
| people.list:dictionary.lifecycle-stages | read | recovery | 69 | 221 | 294 | 346 | 349 | 0.00% | 0.00% | – |
| people.list:dictionary.sources | read | recovery | 69 | 219 | 294 | 318 | 346 | 0.00% | 0.00% | – |
| people.list:perspectives | read | recovery | 69 | 176 | 276 | 306 | 307 | 0.00% | 0.00% | – |
| people.list:assignable.staff | read | recovery | 69 | 194 | 299 | 354 | 356 | 0.00% | 0.00% | – |
| people.list:dictionary.statuses | read | recovery | 69 | 217 | 264 | 313 | 346 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | recovery | 15 | 101 | 189 | 214 | 220 | 0.00% | 0.00% | – |
| companies.list:dictionary.sources | read | recovery | 30 | 154 | 285 | 321 | 334 | 0.00% | 0.00% | – |
| companies.list:dictionary.statuses | read | recovery | 30 | 146 | 281 | 349 | 376 | 0.00% | 0.00% | – |
| companies.list:definitions | read | recovery | 30 | 115 | 328 | 331 | 332 | 0.00% | 0.00% | – |
| companies.list:list | read | recovery | 60 | 198 | 467 | 1113 | 1900 | 0.00% | 0.00% | – |
| companies.list:dictionary.lifecycle-stages | read | recovery | 30 | 152 | 318 | 348 | 348 | 0.00% | 0.00% | – |
| companies.list:assignable.staff | read | recovery | 30 | 146 | 265 | 310 | 321 | 0.00% | 0.00% | – |
| companies.list:perspectives | read | recovery | 30 | 131 | 223 | 229 | 229 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | recovery | 24 | 111 | 325 | 3060 | 3870 | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | recovery | 24 | 333 | 4154 | 4344 | 4399 | 0.00% | 0.00% | over ref |
| deals.pipeline:dictionary.currency | read | recovery | 24 | 256 | 525 | 3122 | 3892 | 0.00% | 0.00% | over ref |
| deals.pipeline:stages | read | recovery | 24 | 104 | 170 | 177 | 180 | 0.00% | 0.00% | – |
| deals.pipeline:aggregate | read | recovery | 24 | 110 | 184 | 242 | 259 | 0.00% | 0.00% | – |
| deals.pipeline:lane | read | recovery | 192 | 190 | 375 | 416 | 436 | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | recovery | 29 | 101 | 178 | 215 | 228 | 0.00% | 0.00% | – |
| deal.detail:people | read | recovery | 24 | 143 | 260 | 281 | 285 | 0.00% | 0.00% | – |
| deal.detail:companies | read | recovery | 24 | 138 | 205 | 240 | 250 | 0.00% | 0.00% | – |
| deal.detail:comments | read | recovery | 24 | 196 | 294 | 394 | 424 | 0.00% | 0.00% | – |
| deal.detail:planned | read | recovery | 24 | 256 | 337 | 448 | 479 | 0.00% | 0.00% | – |
| deal.detail:detail | read | recovery | 24 | 323 | 458 | 521 | 538 | 0.00% | 0.00% | – |
| deal.detail:interactions | read | recovery | 24 | 96.4 | 148 | 244 | 272 | 0.00% | 0.00% | – |
| dashboard:layout | read | recovery | 14 | 139 | 349 | 372 | 377 | 0.00% | 0.00% | – |
| dashboard:widget.new-customers | read | recovery | 14 | 176 | 327 | 386 | 401 | 0.00% | 0.00% | – |
| dashboard:widget.new-deals | read | recovery | 14 | 157 | 361 | 385 | 391 | 0.00% | 0.00% | – |
| dashboard:widget.next-interactions | read | recovery | 14 | 175 | 384 | 427 | 438 | 0.00% | 0.00% | – |
| dashboard:widget.customer-todos | read | recovery | 14 | 230 | 489 | 490 | 491 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | recovery | 16 | 134 | 268 | 416 | 453 | 0.00% | 0.00% | – |
| person.360:tab.changelog | read | recovery | 13 | 109 | 164 | 207 | 218 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | recovery | 10 | 267 | 1500 | 2206 | 2383 | 0.00% | 0.00% | – |
| company.360:tab.files | read | recovery | 8 | 104 | 138 | 139 | 139 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | recovery | 7 | 102 | 109 | 110 | 110 | 0.00% | 0.00% | – |
| company.360:timeline.page | read | recovery | 3 | 125 | 149 | 151 | 151 | 0.00% | 0.00% | – |
| company.360:tab.eudr | read | recovery | 9 | 97.7 | 156 | 183 | 189 | 0.00% | 0.00% | – |
| search.global:query | read | recovery | 3 | 1709 | 2478 | 2546 | 2563 | 0.00% | 0.00% | over ref |
| write.person.edit:update | write | recovery | 16 | 359 | 709 | 1011 | 1087 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | recovery | 10 | 302 | 2899 | 3225 | 3307 | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | recovery | 3 | 111 | 112 | 112 | 112 | 0.00% | 0.00% | – |
| search.list:unique | read | recovery | 1 | 216 | 216 | 216 | 216 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | recovery | 6 | 108 | 110 | 110 | 110 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | recovery | 4 | 102 | 107 | 107 | 107 | 0.00% | 0.00% | – |
| search.list:prefix | read | recovery | 3 | 1729 | 5469 | 5802 | 5885 | 0.00% | 0.00% | over ref |
| search.list:noHit | read | recovery | 1 | 124 | 124 | 124 | 124 | 0.00% | 0.00% | – |
| person.360:timeline.page | read | recovery | 7 | 134 | 447 | 540 | 563 | 0.00% | 0.00% | – |
| write.deal.create:create | write | recovery | 1 | 171 | 171 | 171 | 171 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | recovery | 2 | 122 | 145 | 147 | 148 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | recovery | 2 | 207 | 241 | 244 | 245 | 0.00% | 0.00% | – |
| search.list:common | read | recovery | 3 | 2061 | 3113 | 3206 | 3229 | 0.00% | 0.00% | over ref |

## 4. Journeys and Web Vitals

| Journey | Count | p50 ms | p95 ms | Max ms |
|---|---|---|---|---|
| person.360 | 228 | 629 | 4428 | 13.1 s |
| deals.list | 29 | 1430 | 8155 | 11.5 s |
| company.360 | 88 | 706 | 4162 | 11.0 s |
| people.list | 219 | 778 | 6679 | 12.2 s |
| companies.list | 96 | 709 | 4606 | 21.0 s |
| write.deal.create | 14 | 172 | 1301 | 2164 |
| deals.pipeline | 61 | 1817 | 6299 | 16.0 s |
| write.person.create | 28 | 342 | 7072 | 9302 |
| write.person.edit | 42 | 557 | 3768 | 8611 |
| write.tag.assign | 14 | 118 | 488 | 646 |
| write.task.complete | 13 | 443 | 780 | 1016 |
| write.interaction | 86 | 308 | 3624 | 8288 |
| write.deal.comment | 17 | 420 | 666 | 735 |
| write.deal.stage | 33 | 548 | 10.5 s | 13.0 s |
| dashboard | 29 | 462 | 779 | 10.1 s |
| search.global | 11 | 2455 | 4151 | 4758 |
| search.list | 19 | 1713 | 3910 | 5887 |
| heavy.deals.summary | 16 | 1002 | 1201 | 1273 |
| heavy.deals.map | 15 | 1849 | 3244 | 5304 |
| heavy.encrypted.sort | 15 | 10.1 s | 11.4 s | 11.8 s |
| heavy.calendar.month | 15 | 3759 | 4924 | 6246 |
| heavy.bulk.owner | 2 | 68.0 s | 70.1 s | 70.3 s |

Reference: LCP < 2500 ms, INP < 200 ms, CLS < 0.1.

_No data._

## 5. Resources by window

| Metric | Series | Window | Avg | Peak |
|---|---|---|---|---|
| CPU cores | app | run | 0.35 | 0.65 |
| CPU cores | app | step control | 0.34 | 0.60 |
| CPU cores | app | step injection | 0.48 | 0.65 |
| CPU cores | app | step recovery | 0.27 | 0.39 |
| CPU cores | meilisearch | run | 0.11 | 0.99 |
| CPU cores | meilisearch | step control | 0.10 | 0.98 |
| CPU cores | meilisearch | step injection | 0.25 | 0.99 |
| CPU cores | meilisearch | step recovery | 0.06 | 0.14 |
| CPU cores | monitoring (sum) | run | 0.10 | 0.23 |
| CPU cores | monitoring (sum) | step control | 0.10 | 0.13 |
| CPU cores | monitoring (sum) | step injection | 0.10 | 0.14 |
| CPU cores | monitoring (sum) | step recovery | 0.09 | 0.13 |
| CPU cores | postgres | run | 0.26 | 0.64 |
| CPU cores | postgres | step control | 0.21 | 0.59 |
| CPU cores | postgres | step injection | 0.39 | 0.64 |
| CPU cores | postgres | step recovery | 0.22 | 0.32 |
| CPU cores | redis | run | 0.01 | 0.05 |
| CPU cores | redis | step control | 0.01 | 0.04 |
| CPU cores | redis | step injection | 0.02 | 0.05 |
| CPU cores | redis | step recovery | 0.01 | 0.01 |
| CPU cores | tls | run | 0.01 | 0.01 |
| CPU cores | tls | step control | 0.01 | 0.01 |
| CPU cores | tls | step injection | 0.01 | 0.01 |
| CPU cores | tls | step recovery | 0.01 | 0.01 |
| CPU cores | worker | run | 0.10 | 1.03 |
| CPU cores | worker | step control | 0.08 | 1.03 |
| CPU cores | worker | step injection | 0.23 | 1.03 |
| CPU cores | worker | step recovery | 0.03 | 0.08 |
| Working set | app | run | 1.5 GiB | 3.0 GiB |
| Working set | app | step control | 1.4 GiB | 2.9 GiB |
| Working set | app | step injection | 1.4 GiB | 1.5 GiB |
| Working set | app | step recovery | 1.4 GiB | 1.5 GiB |
| Working set | meilisearch | run | 1.0 GiB | 1.4 GiB |
| Working set | meilisearch | step control | 660.4 MiB | 1.4 GiB |
| Working set | meilisearch | step injection | 1.4 GiB | 1.4 GiB |
| Working set | meilisearch | step recovery | 1.4 GiB | 1.4 GiB |
| Working set | monitoring (sum) | run | 1.1 GiB | 1.1 GiB |
| Working set | monitoring (sum) | step control | 1.1 GiB | 1.1 GiB |
| Working set | monitoring (sum) | step injection | 1.1 GiB | 1.1 GiB |
| Working set | monitoring (sum) | step recovery | 1.1 GiB | 1.1 GiB |
| Working set | postgres | run | 2.3 GiB | 2.4 GiB |
| Working set | postgres | step control | 2.3 GiB | 2.4 GiB |
| Working set | postgres | step injection | 2.3 GiB | 2.4 GiB |
| Working set | postgres | step recovery | 2.3 GiB | 2.3 GiB |
| Working set | redis | run | 20.0 MiB | 24.8 MiB |
| Working set | redis | step control | 18.4 MiB | 23.9 MiB |
| Working set | redis | step injection | 21.0 MiB | 23.9 MiB |
| Working set | redis | step recovery | 22.7 MiB | 24.8 MiB |
| Working set | scheduler | run | 2.9 MiB | 2.9 MiB |
| Working set | scheduler | step control | 2.9 MiB | 2.9 MiB |
| Working set | tls | run | 37.6 MiB | 41.0 MiB |
| Working set | tls | step control | 36.9 MiB | 39.6 MiB |
| Working set | tls | step injection | 38.6 MiB | 41.0 MiB |
| Working set | tls | step recovery | 37.5 MiB | 39.1 MiB |
| Working set | worker | run | 577.0 MiB | 1.2 GiB |
| Working set | worker | step control | 531.8 MiB | 1.2 GiB |
| Working set | worker | step injection | 613.6 MiB | 1.2 GiB |
| Working set | worker | step recovery | 531.8 MiB | 588.9 MiB |
| DB pool used | om-app | run | 0 | 0 |
| DB pool used | om-app | step control | 0 | 0 |
| DB pool used | om-app | step injection | 0 | 0 |
| DB pool used | om-app | step recovery | 0 | 0 |
| DB pool used | om-worker | run | 0.1 | 2 |
| DB pool used | om-worker | step control | 0.0 | 2 |
| DB pool used | om-worker | step injection | 0.3 | 2 |
| DB pool used | om-worker | step recovery | 0 | 0 |
| DB pool pending | om-app | run | 0 | 0 |
| DB pool pending | om-app | step control | 0 | 0 |
| DB pool pending | om-app | step injection | 0 | 0 |
| DB pool pending | om-app | step recovery | 0 | 0 |
| DB pool pending | om-worker | run | 0 | 0 |
| DB pool pending | om-worker | step control | 0 | 0 |
| DB pool pending | om-worker | step injection | 0 | 0 |
| DB pool pending | om-worker | step recovery | 0 | 0 |
| DB pool wait p95 | om-app | run | 113 ms | 450 ms |
| DB pool wait p95 | om-app | step control | 79.3 ms | 250 ms |
| DB pool wait p95 | om-app | step injection | 165 ms | 450 ms |
| DB pool wait p95 | om-app | step recovery | 101 ms | 421 ms |
| DB pool wait p95 | om-worker | run | 7.2 ms | 14.4 ms |
| DB pool wait p95 | om-worker | step control | 7.6 ms | 12.0 ms |
| DB pool wait p95 | om-worker | step injection | 5.6 ms | 9.8 ms |
| DB pool wait p95 | om-worker | step recovery | 8.0 ms | 14.4 ms |
| Event loop utilization | om-app | run | 28.4% | 92.9% |
| Event loop utilization | om-app | step control | 24.5% | 84.5% |
| Event loop utilization | om-app | step injection | 43.8% | 92.9% |
| Event loop utilization | om-app | step recovery | 25.4% | 56.9% |
| Event loop utilization | om-worker | run | 5.9% | 86.8% |
| Event loop utilization | om-worker | step control | 2.7% | 85.4% |
| Event loop utilization | om-worker | step injection | 17.6% | 86.8% |
| Event loop utilization | om-worker | step recovery | 0.8% | 1.4% |
| Event loop delay p99 | om-app | run | 312 ms | 9605 ms |
| Event loop delay p99 | om-app | step control | 37.3 ms | 110 ms |
| Event loop delay p99 | om-app | step injection | 977 ms | 9605 ms |
| Event loop delay p99 | om-app | step recovery | 35.2 ms | 53.9 ms |
| Event loop delay p99 | om-worker | run | 21.3 ms | 23.6 ms |
| Event loop delay p99 | om-worker | step control | 21.2 ms | 22.9 ms |
| Event loop delay p99 | om-worker | step injection | 21.5 ms | 23.6 ms |
| Event loop delay p99 | om-worker | step recovery | 21.2 ms | 21.3 ms |
| V8 heap used | om-app | run | 1023.4 MiB | 1.8 GiB |
| V8 heap used | om-app | step control | 1.2 GiB | 1.8 GiB |
| V8 heap used | om-app | step injection | 850.5 MiB | 950.8 MiB |
| V8 heap used | om-app | step recovery | 850.6 MiB | 958.2 MiB |
| V8 heap used | om-worker | run | 364.9 MiB | 839.8 MiB |
| V8 heap used | om-worker | step control | 403.3 MiB | 839.8 MiB |
| V8 heap used | om-worker | step injection | 374.3 MiB | 839.8 MiB |
| V8 heap used | om-worker | step recovery | 284.6 MiB | 311.6 MiB |
| BullMQ waiting | total | run | 1 | 1 |
| BullMQ waiting | total | step control | 1 | 1 |
| BullMQ waiting | total | step injection | 1 | 1 |
| BullMQ active | total | run | 1.6 | 2 |
| BullMQ active | total | step control | 1.8 | 2 |
| BullMQ active | total | step injection | 1.5 | 2 |
| BullMQ active | total | step recovery | 2 | 2 |
| Redis memory | total | run | 12.2 MiB | 17.1 MiB |
| Redis memory | total | step control | 10.0 MiB | 11.9 MiB |
| Redis memory | total | step injection | 13.5 MiB | 15.5 MiB |
| Redis memory | total | step recovery | 15.0 MiB | 17.1 MiB |
| Postgres backends | total | run | 18.0 | 30 |
| Postgres backends | total | step control | 18.3 | 28 |
| Postgres backends | total | step injection | 20.2 | 30 |
| Postgres backends | total | step recovery | 17.1 | 27 |
| Postgres cache hit | total | run | 98.3% | 99.9% |
| Postgres cache hit | total | step control | 99.3% | 99.9% |
| Postgres cache hit | total | step injection | 99.0% | 99.9% |
| Postgres cache hit | total | step recovery | 98.4% | 99.9% |
| Disk busy | total | run | 3.4% | 12.5% |
| Disk busy | total | step control | 2.3% | 12.3% |
| Disk busy | total | step injection | 5.3% | 12.5% |
| Disk busy | total | step recovery | 3.3% | 8.4% |
| CPU steal | total | run | 0.0% | 0.0% |
| CPU steal | total | step control | 0.0% | 0.0% |
| CPU steal | total | step injection | 0.0% | 0.0% |
| CPU steal | total | step recovery | 0.0% | 0.0% |
| Server-side p95 (Caddy) | total | run | 1357 ms | 8750 ms |
| Server-side p95 (Caddy) | total | step control | 893 ms | 8395 ms |
| Server-side p95 (Caddy) | total | step injection | 3493 ms | 8750 ms |
| Server-side p95 (Caddy) | total | step recovery | 312 ms | 493 ms |

## 6. Database

- Cache hit ratio: 98.48%; temp files: 1 (30.2 MiB); deadlocks: 0; lock waits logged: 0; slow statements (> 500 ms) logged: 28
- Connections at capture: active=1 (max_connections 100)

### Top statements by total time

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -4256603657432147342 | 140 | 18.8 s | 135 | 24 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| 8176153706851281212 | 10 | 16.6 s | 1663 | 27824 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| 7783702588199545481 | 103 | 15.2 s | 147 | 309 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| 7490150353789644531 | 4 | 11.8 s | 2951 | 40 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2, $3) and ("search_tokens"."en` |
| -6415956729649620497 | 2096 | 10.3 s | 4.9 | 2096 | – | `select count(*) as "count" from "entity_indexes" as "ei" where "ei"."entity_type" = $1 and "ei"."tenant_id" = $2 and "ei"."deleted_at" is null` |
| -5380052300774415267 | 60 | 10.1 s | 168 | 6060 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -7847573425669466750 | 65 | 9444 | 145 | 9 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -7650150044181167314 | 75 | 9129 | 122 | 2314805 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |
| -7965042535696492210 | 4 | 9082 | 2270 | 40 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| 3606374309584832073 | 488 | 8972 | 18.4 | 488 | – | `select count(*) as "count" from (select $6 as "one" from "customer_deals" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."deleted_a` |

### Top statements by mean time (calls >= 5)

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| 8176153706851281212 | 10 | 16.6 s | 1663 | 27824 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |
| -7970376996663189024 | 10 | 1776 | 178 | 10 | – | `select count(*) as "count" from "customer_interactions" as "b" where "b"."tenant_id" = $1 and "b"."deleted_at" is null` |
| -5380052300774415267 | 60 | 10.1 s | 168 | 6060 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -8872604358792476864 | 15 | 2508 | 167 | 1515 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| 7783702588199545481 | 103 | 15.2 s | 147 | 309 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -7847573425669466750 | 65 | 9444 | 145 | 9 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -4256603657432147342 | 140 | 18.8 s | 135 | 24 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -1770154612079267431 | 9 | 1184 | 132 | 3 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2) and "organization_id" = $3 and "tenant_id" = $4 and "deleted_at" ` |
| -7172621435182306150 | 18 | 2218 | 123 | 450000 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| -7650150044181167314 | 75 | 9129 | 122 | 2314805 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |

### Plans

<details><summary>auto_explain 4555 ms at 2026-12-02 00:19:43.425 UTC</summary>

```
	Query Text: select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2, $3) and ("search_tokens"."entity_type" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307, $308) or ("search_tokens"."entity_type" not in ($309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633, $634, $635, $636, $637, $638, $639) and exists (select 1 from "custom_entities_storage" as om_search_source where om_search_source.entity_type = "search_tokens"."entity_type" and om_search_source.entity_id = ("search_tokens"."entity_id")::text and om_search_source.tenant_id = $640 and om_search_source.organization_id is not distinct from "search_tokens"."organization_id"))) and "tenant_id" = $641 and "entity_type" not in ($642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654, $655, $656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666, $667) and "organization_id" in ($668) and "entity_type" in ($669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719, $720, $721, $722, $723, $724, $725, $726, $727, $728, $729, $730, $731, $732) group by "entity_type", "entity_id", "organization_id" having count(distinct token_hash) >= $733 order by count(distinct token_hash) desc limit $734
	Limit  (cost=32992.28..32992.30 rows=10 width=100) (actual time=4554.660..4554.664 rows=10 loops=1)
	  Buffers: shared hit=8886 read=37472 dirtied=18 written=464
	  I/O Timings: shared read=4349.458 write=3.199
	  ->  Sort  (cost=32992.28..32999.37 rows=2836 width=100) (actual time=4554.658..4554.660 rows=10 loops=1)
	        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
	        Sort Method: top-N heapsort  Memory: 26kB
	        Buffers: shared hit=8886 read=37472 dirtied=18 written=464
	        I/O Timings: shared read=4349.458 write=3.199
	        ->  GroupAggregate  (cost=32717.34..32930.99 rows=2836 width=100) (actual time=4539.501..4554.443 rows=1248 loops=1)
	              Group Key: search_tokens.entity_type, search_tokens.entity_id
	              Filter: (count(DISTINCT search_tokens.token_hash) >= '2'::bigint)
	              Rows Removed by Filter: 9950
	              Buffers: shared hit=8883 read=37472 dirtied=18 written=464
	              I/O Timings: shared read=4349.458 write=3.199
	              ->  Sort  (cost=32717.34..32738.80 rows=8584 width=149) (actual time=4539.471..4543.418 rows=54131 loops=1)
	                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
	                    Sort Method: quicksort  Memory: 10349kB
	                    Buffers: shared hit=8883 read=37472 dirtied=18 written=464
	                    I/O Timings: shared read=4349.458 write=3.199
	                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=2.38..32156.49 rows=8584 width=149) (actual time=0.617..4471.771 rows=54131 loops=1)
	                          Index Cond: ((tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (token_hash = ANY ('{663fe9d615bd268ecf2d5d99cbd5ba382f828f5ffebd1acad62642ea4b60e5eb,0d45f5fd462b8c70bffb10021ac1bcff3f58f29b1faf7568595095427d42812c,c4bc5921686b0edcfd0e44082ef908cee0f10feee8dc72b6e3f3038b91dfef1a}'::text[])))
	                          Filter: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (entity_type <> ALL ('{auth:app_initialization,auth:password_reset,auth:session,auth:user_role,catalog:catalog_service,catalog:catalog_service_media,catalog:catalog_service_work_requirement,communication_channels:system_email_delivery,customer_accounts:customer_user_email_verification,customer_accounts:customer_user_password_reset,customer_accounts:customer_user_role,customer_accounts:customer_user_session,customers:customer_deal_company_link,customers:customer_deal_person_link,directory:tenant,example:example_item,forms:form_access_audit,forms:form_attachment,forms:form_submission_actor,forms:form_submission_revision,forms:forms_encryption_key,messages:message_access_token,messages:message_object,messages:message_recipient,sales_invoices_gl_posting:sales_invoice_gl_posting,sales_invoices_gl_posting:sales_invoice_line_revenu
…(truncated)
```
</details>

<details><summary>auto_explain 3291 ms at 2026-12-02 00:11:28.348 UTC</summary>

```
	Query Text: select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity_type" in ($3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307) or ("search_tokens"."entity_type" not in ($308, $309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633, $634, $635, $636, $637, $638) and exists (select 1 from "custom_entities_storage" as om_search_source where om_search_source.entity_type = "search_tokens"."entity_type" and om_search_source.entity_id = ("search_tokens"."entity_id")::text and om_search_source.tenant_id = $639 and om_search_source.organization_id is not distinct from "search_tokens"."organization_id"))) and "tenant_id" = $640 and "entity_type" not in ($641, $642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654, $655, $656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666) and "organization_id" in ($667) and "entity_type" in ($668, $669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719, $720, $721, $722, $723, $724, $725, $726, $727, $728, $729, $730, $731) group by "entity_type", "entity_id", "organization_id" having count(distinct token_hash) >= $732 order by count(distinct token_hash) desc limit $733
	Limit  (cost=21985.42..21985.44 rows=10 width=100) (actual time=3291.456..3291.461 rows=10 loops=1)
	  Buffers: shared hit=15940 read=27004
	  I/O Timings: shared read=3143.392
	  ->  Sort  (cost=21985.42..21990.16 rows=1896 width=100) (actual time=3291.454..3291.457 rows=10 loops=1)
	        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
	        Sort Method: top-N heapsort  Memory: 26kB
	        Buffers: shared hit=15940 read=27004
	        I/O Timings: shared read=3143.392
	        ->  GroupAggregate  (cost=21801.84..21944.44 rows=1896 width=100) (actual time=3279.443..3290.142 rows=10410 loops=1)
	              Group Key: search_tokens.entity_type, search_tokens.entity_id
	              Filter: (count(DISTINCT search_tokens.token_hash) >= '1'::bigint)
	              Buffers: shared hit=15937 read=27004
	              I/O Timings: shared read=3143.392
	              ->  Sort  (cost=21801.84..21816.15 rows=5721 width=149) (actual time=3279.402..3282.040 rows=45968 loops=1)
	                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
	                    Sort Method: quicksort  Memory: 9100kB
	                    Buffers: shared hit=15937 read=27004
	                    I/O Timings: shared read=3143.392
	                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=2.38..21444.79 rows=5721 width=149) (actual time=0.597..3217.982 rows=45968 loops=1)
	                          Index Cond: ((tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (token_hash = ANY ('{e6d3efc6abfd85ceacedc20ecbb866e564fe16742930c48f8618bff70c5028e6,cf33187ccf7d9dd7f50dadc713eb71cc1e811c9b19922ca9f44b57ece59c60d2}'::text[])))
	                          Filter: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (entity_type <> ALL ('{auth:app_initialization,auth:password_reset,auth:session,auth:user_role,catalog:catalog_service,catalog:catalog_service_media,catalog:catalog_service_work_requirement,communication_channels:system_email_delivery,customer_accounts:customer_user_email_verification,customer_accounts:customer_user_password_reset,customer_accounts:customer_user_role,customer_accounts:customer_user_session,customers:customer_deal_company_link,customers:customer_deal_person_link,directory:tenant,example:example_item,forms:form_access_audit,forms:form_attachment,forms:form_submission_actor,forms:form_submission_revision,forms:forms_encryption_key,messages:message_access_token,messages:message_object,messages:message_recipient,sales_invoices_gl_posting:sales_invoice_gl_posting,sales_invoices_gl_posting:sales_invoice_line_revenue_account}'::text[])) AND (entity_type = ANY ('{customers:customer_person_profile,customers:customer_company_profile,customers:customer_comment,customers:customer_deal,customers:customer_activity,customers:customer_todo_link,attachments:attachment_doc
…(truncated)
```
</details>

<details><summary>auto_explain 3180 ms at 2026-12-02 00:26:08.270 UTC</summary>

```
	Query Text: select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3) and "field" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22) and tenant_id is not distinct from $23 and "organization_id" in ($24) group by "entity_id" having count(distinct token_hash) >= $25
	GroupAggregate  (cost=4314.20..4382.89 rows=1121 width=37) (actual time=3133.414..3143.427 rows=3789 loops=1)
	  Group Key: entity_id
	  Filter: (count(DISTINCT token_hash) >= '2'::bigint)
	  Rows Removed by Filter: 3685
	  Buffers: shared hit=27477 read=25772
	  I/O Timings: shared read=2962.178
	  ->  Sort  (cost=4314.20..4323.08 rows=3554 width=102) (actual time=3133.395..3136.535 rows=53041 loops=1)
	        Sort Key: entity_id, token_hash
	        Sort Method: quicksort  Memory: 7752kB
	        Buffers: shared hit=27477 read=25772
	        I/O Timings: shared read=2962.178
	        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..4104.60 rows=3554 width=102) (actual time=0.331..3083.101 rows=53041 loops=1)
	              Index Cond: ((entity_type = 'customers:customer_person_profile'::text) AND (field = ANY ('{search_text,display_name,primary_email,primary_phone,status,lifecycle_stage,source,first_name,last_name,preferred_name,job_title,department,seniority,timezone,linked_in_url,twitter_url,cf:buying_role,cf:preferred_pronouns,cf:newsletter_opt_in}'::text[])) AND (token_hash = ANY ('{663fe9d615bd268ecf2d5d99cbd5ba382f828f5ffebd1acad62642ea4b60e5eb,67168ee2f6da3bfb3e35b14770d3db8338624f3410afb1df6bd54633c6aeb71b}'::text[])) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid))
	              Filter: (NOT (tenant_id IS DISTINCT FROM 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	              Buffers: shared hit=27474 read=25772
	              I/O Timings: shared read=2962.178
```
</details>

<details><summary>generic plan for queryid -4256603657432147342</summary>

```
GroupAggregate  (cost=0.43..29509.39 rows=1 width=24)
  ->  Index Scan using customer_interactions_type_idx on customer_interactions  (cost=0.43..29509.38 rows=1 width=16)
        Index Cond: ((tenant_id = $3) AND (organization_id = $2))
        Filter: ((deleted_at IS NULL) AND (deal_id = $1) AND (status <> ALL (ARRAY[$4, $5, $6])))
```
</details>

<details><summary>generic plan for queryid 8176153706851281212</summary>

```
GroupAggregate  (cost=219.90..220.62 rows=12 width=37)
  Group Key: entity_id
  Filter: (count(DISTINCT token_hash) >= $25)
  ->  Sort  (cost=219.90..219.99 rows=36 width=102)
        Sort Key: entity_id, token_hash
        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..218.97 rows=36 width=102)
              Index Cond: ((entity_type = $1) AND (field = ANY (ARRAY[$4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22])) AND (token_hash = ANY (ARRAY[$2, $3])) AND (organization_id = $24))
              Filter: (NOT (tenant_id IS DISTINCT FROM $23))
```
</details>

<details><summary>generic plan for queryid 7783702588199545481</summary>

```
Finalize GroupAggregate  (cost=31282.95..31283.25 rows=3 width=24)
  Group Key: deal_id
  ->  Gather Merge  (cost=31282.95..31283.21 rows=2 width=24)
        Workers Planned: 1
        ->  Partial GroupAggregate  (cost=30282.94..30282.98 rows=2 width=24)
              Group Key: deal_id
              ->  Sort  (cost=30282.94..30282.95 rows=2 width=16)
                    Sort Key: deal_id
                    ->  Parallel Index Scan using customer_interactions_type_idx on customer_interactions  (cost=0.43..30282.93 rows=2 width=16)
                          Index Cond: ((tenant_id = $22) AND (organization_id = $21))
                          Filter: ((deleted_at IS NULL) AND (status <> ALL (ARRAY[$23, $24, $25])) AND (deal_id = ANY (ARRAY[$1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20])))
```
</details>

### Lock waits

_No data._

## 7. Findings

Tier M, one run (`main-intf`, knee 30 VUs from the step test, so 15 background VUs), same build as the baselines and the step test: `e485d91c7a` (performance branch, `main` at `f7e65e5fe1`, and the head `56f4455b9d` of [#11434](https://github.com/open-mercato/open-mercato/pull/11434), which was not merged). The run has a 10 minute control window, a 10 minute injection window (3 VUs running the heavy journeys at the profile's injector rate of 6 per minute: deals summary, deals map, encrypted sort, calendar month) and a 10 minute recovery window. Two bulk jobs (1,000 owner updates each) ran, one in the control window and one in the injection window. "Mechanism" marked *inferred* is not proven by a profile or an experiment. No issues were filed from this run.

### Result against the Phase 7 criteria

| | Control | Injection | Recovery |
|---|---|---|---|
| Read p95 | 417 ms | 923 ms (2.2 times control) | 363 ms |
| Errors | 0.00% | 0.09% | 0.00% |
| Requests per second | 6.4 | 7.2 | 7.4 |
| Server-side p95 at the proxy (average) | 893 ms | 3,493 ms | 312 ms |

- Overall: 13,780 requests, 0.03% errors (4 requests: `shell:feature.check` 2, `write.person.edit:update` 1, `write.deal.stage:update` 1; status codes were not analyzed), 0 dropped iterations.
- **Bulk completion time:** each 1,000-record owner update finished in about 71 s as measured by k6 (70.9 s and 71.6 s from the post to the end of polling), the same with and without the injected load.
- **Queue backlog:** none. BullMQ waiting stayed at 1 in every window (active 1.5 to 2).
- **Recovery:** read p95 returned to 363 ms in the recovery window, below the control value.

### 1. P2: heavy journeys at a low rate double read p95 and make some list calls slow

- **Evidence:** three VUs running the heavy journeys raised read p95 from 417 ms to 923 ms. The tail of ordinary calls grew much more than the median: `people.list:list` p50 280 ms to 294 ms but p95 477 ms to 4.9 s; `person.360:detail` p95 854 ms to 1.5 s (control to injection, 78 and 75 samples). The injected journeys themselves: deals map p50 896 ms / p95 2.5 s, calendar month p50 470 ms / p95 1.8 s, deals summary p50 993 ms / p95 1.2 s (14 samples), encrypted sort by `people.name` p50 11.0 s (4 samples).
- **Mechanism (inferred):** one app process serves every request, so a few CPU-heavy requests delay all others (the step test found the same limit, finding 1 of its report). App event loop utilization averaged 24.5% in the control window and 43.8% in the injection window (peaks 84.5% and 92.9%); app CPU was 0.34 and 0.48 cores on average.

### 2. P3: the worker uses one full core during bulk jobs

Worker CPU peaked at 1.03 cores in the control and injection windows (average 0.08 and 0.23) and peaked at 0.08 in the recovery window. Bulk jobs did not delay the queue or the read traffic measurably in this run; with larger or concurrent bulk jobs the one-process worker would be the limit (*inferred*).

### Run validity

- One run only; no repeat to compare against. Per-journey sample counts in the injection window are small (1 to 75).
- The control window includes the first page loads after a restore (p99 around 3 to 4 s on several shell calls, probably cold caches, *inferred*).
- "Network was noisy": RTT p95 before / after was 80.8 / 77.0 ms. Generator: laptop on Wi-Fi through a VPN exit node, a deviation from the README. Laptop load was not monitored.

## 8. Limitations of this run

- Protocol VUs do not hold SSE connections (core k6 has no EventSource); only browser VUs do, so SSE fan-out is under-represented.
- App runtime metrics (pool, event loop, heap) are exported by the OTLP metric reader every 60 s (the telemetry package builds the reader without an interval), so short spikes are averaged. The pool gauges are point samples at export time and can read 0 while the pool is saturated in between; use `DB pool wait p95`, `Postgres backends` and app `timeout exceeded when trying to connect` errors for pool saturation.
- Seeded records have no action_logs history; the changelog tab is sparse for them.
- The generator reaches the SUT over the internet (RTT p50 74.44 ms before the run): every k6 sample includes that path and its jitter. Runs are comparable only from the same generator location and connection.
