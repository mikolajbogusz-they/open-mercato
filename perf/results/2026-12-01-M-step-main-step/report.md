# Perf report: 2026-12-01-M-step-main-step

## 1. Environment

| Item | Value |
|---|---|
| Run | 2026-12-01-M-step-main-step |
| Scenario / profile | step / step |
| Tier / dataset | M (anchor 2026-12-01, age 0 d, snapshot M-47fc68d2-202612011313) |
| Git SHA | e485d91c7ae7e07c7c9b691e1c00d30acb790918 |
| Image | sha256:64cf172388b7df29745ff8013bbe6b88601b8744474c55d7d0ede324b131a208 |
| Migration head | 37868d0c05f7dd75 (latest Migration20261127212933_customers) |
| Env hash | 11266ab24421085f218aa3c8be05c237821987e0c195a38460881ca1735641a2 |
| Notable overrides | OM_INIT_SUPERADMIN_EMAIL=superadmin@perf.local, TENANT_DATA_ENCRYPTION=true, ENABLE_CRUD_API_CACHE=true, NODE_ENV=production, RATE_LIMIT_LOGIN_IP_POINTS=10000, TELEMETRY_SAMPLING_RATIO=0.01, DB_POOL_MAX=20, DB_POOL_MIN=2, NODE_OPTIONS=--max-old-space-size=4096, WORKER_DB_POOL_MAX=8, WORKER_NODE_OPTIONS=--max-old-space-size=2048, REDIS_MAXMEMORY=1gb, PG_MAX_CONNECTIONS=100, PG_SHARED_BUFFERS=2GB, PG_EFFECTIVE_CACHE_SIZE=6GB, PG_WORK_MEM=32MB, PG_MAINTENANCE_WORK_MEM=512MB |
| Hardware | vps-8c16g nproc=8 memBytes=16361058304 disk_sda=ssd kernel=Linux 7.0.0-44-generic dockerCpus=8 dockerMemBytes=16361058304 |
| Generator | laptop-kris-home-wifi-tsexit, RTT p50 75.22 ms / p95 85.51 ms before the run, p50 68.84 ms / p95 75.07 ms after |
| k6 | k6 v1.8.2 (commit/682f083071, go1.26.4, linux/arm64) |
| Window | 2026-12-01T23:21:17.359Z → 2026-12-01T23:59:39.405Z |
| Modules | 77 static (10 env-gated not counted) |

## 2. Summary

> k6 exited with code 108.

- Saturation point: step 2 (30 VUs): read p95 1658 ms > 2x step 1 (583 ms)
- Worst endpoints by p95: `write.person.edit:update` 21.7 s, `write.person.create:create` 21.5 s, `heavy.deals.summary:summary` 18.7 s
- Error budget: 22528 requests, 0.92% errors, 0.01% optimistic-lock conflicts
- Server-side p95 at the proxy (Caddy, excludes the generator network): run 4588 ms avg / 10.0 s ms peak; step 1 2158 ms avg / 10.0 s ms peak; step 2 4385 ms avg / 10.0 s ms peak; step 3 7929 ms avg / 10.0 s ms peak
- Generator is remote (RTT p50 75.22 ms): k6 latencies include the network path; compare rounds on the server-side p95 above.
- **Network was noisy:** RTT p95 85.51 ms before the run; RTT p95 75.07 ms after the run. Treat k6 latencies of this run as unreliable; re-run if the server-side p95 does not explain the result.
- Previous comparable run: none

## 3. Latency per tag

Reference lines (non-failing): read p95 < 500 ms, errors < 1.00%. Warmup excluded. Source: k6 CSV output.

### Load steps

| Step | VUs | Requests | Req/s | Read p95 ms | Errors | Started |
|---|---|---|---|---|---|---|
| 1 | 13 | 3318 | 4.5 | 583 | 0.06% | 2026-12-01T23:24:22.000Z |
| 2 | 30 | 7546 | 10.4 | 1658 | 0.32% | 2026-12-01T23:36:20.000Z |
| 3 | 51 | 11664 | 16.9 | 9711 | 1.56% | 2026-12-01T23:48:21.000Z |

### All measured steps

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | read | all | 149 | 272 | 6674 | 9898 | 11.7 s | 1.34% | 0.00% | over ref |
| companies.list:definitions | read | all | 149 | 226 | 2576 | 8552 | 10.4 s | 0.67% | 0.00% | over ref |
| companies.list:dictionary.lifecycle-stages | read | all | 149 | 255 | 6910 | 10.7 s | 11.6 s | 0.67% | 0.00% | over ref |
| companies.list:dictionary.sources | read | all | 149 | 255 | 4614 | 10.0 s | 10.4 s | 0.67% | 0.00% | over ref |
| companies.list:dictionary.statuses | read | all | 149 | 267 | 4522 | 10.0 s | 10.3 s | 1.34% | 0.00% | over ref |
| companies.list:list | read | all | 294 | 314 | 9284 | 12.6 s | 19.2 s | 1.02% | 0.00% | over ref |
| companies.list:perspectives | read | all | 149 | 242 | 6800 | 11.1 s | 11.7 s | 1.34% | 0.00% | over ref |
| company.360:counts | read | all | 156 | 204 | 1914 | 10.0 s | 10.4 s | 1.28% | 0.00% | over ref |
| company.360:detail | read | all | 156 | 521 | 11.1 s | 17.2 s | 22.2 s | 1.28% | 0.00% | over ref |
| company.360:dictionary.lifecycle-stages | read | all | 156 | 239 | 3384 | 7604 | 15.8 s | 0.00% | 0.00% | over ref |
| company.360:dictionary.sources | read | all | 156 | 239 | 4828 | 7564 | 14.5 s | 0.64% | 0.00% | over ref |
| company.360:dictionary.statuses | read | all | 156 | 228 | 4849 | 7575 | 14.5 s | 0.64% | 0.00% | over ref |
| company.360:people | read | all | 156 | 288 | 2745 | 11.9 s | 14.5 s | 0.64% | 0.00% | over ref |
| company.360:planned | read | all | 156 | 232 | 5763 | 10.3 s | 12.7 s | 1.92% | 0.00% | over ref |
| company.360:roles | read | all | 156 | 216 | 2263 | 11.6 s | 13.6 s | 1.28% | 0.00% | over ref |
| company.360:tab.addresses | read | all | 33 | 168 | 1286 | 4440 | 5922 | 0.00% | 0.00% | over ref |
| company.360:tab.changelog | read | all | 42 | 158 | 1420 | 10.4 s | 10.7 s | 0.00% | 0.00% | over ref |
| company.360:tab.customer_accounts | read | all | 21 | 105 | 446 | 519 | 537 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | all | 36 | 166 | 4200 | 11.1 s | 11.1 s | 0.00% | 0.00% | over ref |
| company.360:tab.deals | read | all | 33 | 270 | 1972 | 4331 | 5235 | 0.00% | 0.00% | over ref |
| company.360:tab.eudr | read | all | 36 | 160 | 1345 | 4015 | 5331 | 0.00% | 0.00% | over ref |
| company.360:tab.files | read | all | 34 | 144 | 3170 | 8625 | 10.2 s | 0.00% | 0.00% | over ref |
| company.360:tab.tasks | read | all | 37 | 213 | 10.2 s | 11.0 s | 11.5 s | 0.00% | 0.00% | over ref |
| company.360:tab.warranty_claims | read | all | 40 | 126 | 2221 | 8236 | 10.7 s | 0.00% | 0.00% | over ref |
| company.360:timeline | read | all | 156 | 261 | 4889 | 10.3 s | 12.0 s | 0.64% | 0.00% | over ref |
| company.360:timeline.page | read | all | 14 | 214 | 1787 | 1875 | 1897 | 0.00% | 0.00% | over ref |
| dashboard:layout | read | all | 49 | 297 | 3688 | 8723 | 11.2 s | 0.00% | 0.00% | over ref |
| dashboard:widget.customer-todos | read | all | 49 | 429 | 4986 | 11.2 s | 12.4 s | 2.04% | 0.00% | over ref |
| dashboard:widget.new-customers | read | all | 49 | 321 | 3049 | 8300 | 10.5 s | 0.00% | 0.00% | over ref |
| dashboard:widget.new-deals | read | all | 49 | 290 | 2922 | 8483 | 10.8 s | 0.00% | 0.00% | over ref |
| dashboard:widget.next-interactions | read | all | 49 | 284 | 4731 | 10.5 s | 11.2 s | 4.08% | 0.00% | over ref |
| deal.detail:comments | read | all | 93 | 317 | 7941 | 12.2 s | 14.2 s | 1.08% | 0.00% | over ref |
| deal.detail:companies | read | all | 93 | 234 | 9172 | 12.1 s | 14.4 s | 1.08% | 0.00% | over ref |
| deal.detail:detail | read | all | 93 | 511 | 11.9 s | 16.6 s | 23.2 s | 3.23% | 0.00% | over ref |
| deal.detail:interactions | read | all | 89 | 108 | 1512 | 6423 | 11.2 s | 0.00% | 0.00% | over ref |
| deal.detail:people | read | all | 93 | 234 | 8611 | 11.4 s | 11.7 s | 1.08% | 0.00% | over ref |
| deal.detail:planned | read | all | 93 | 363 | 8422 | 11.8 s | 14.7 s | 3.23% | 0.00% | over ref |
| deals.list:definitions | read | all | 57 | 233 | 7508 | 12.6 s | 13.2 s | 1.75% | 0.00% | over ref |
| deals.list:list | read | all | 111 | 579 | 11.3 s | 19.8 s | 21.0 s | 0.90% | 0.00% | over ref |
| deals.list:perspectives | read | all | 57 | 279 | 10.2 s | 12.7 s | 13.1 s | 3.51% | 0.00% | over ref |
| deals.list:pipelines | read | all | 57 | 237 | 7800 | 13.0 s | 14.0 s | 0.00% | 0.00% | over ref |
| deals.list:summary | read | all | 56 | 1064 | 14.6 s | 23.1 s | 23.7 s | 3.57% | 0.00% | over ref |
| deals.pipeline:aggregate | read | all | 93 | 376 | 6003 | 10.9 s | 12.2 s | 1.08% | 0.00% | over ref |
| deals.pipeline:companies | read | all | 93 | 2220 | 7832 | 10.4 s | 14.7 s | 2.15% | 0.00% | over ref |
| deals.pipeline:dictionary.currency | read | all | 93 | 366 | 5265 | 6115 | 9931 | 1.08% | 0.00% | over ref |
| deals.pipeline:lane | read | all | 740 | 348 | 8647 | 13.2 s | 14.3 s | 2.30% | 0.00% | over ref |
| deals.pipeline:pipelines | read | all | 93 | 190 | 1894 | 9304 | 10.4 s | 1.08% | 0.00% | over ref |
| deals.pipeline:stages | read | all | 93 | 350 | 6244 | 11.1 s | 12.8 s | 1.08% | 0.00% | over ref |
| heavy.bulk.owner:post.100 | heavy | all | 22 | 397 | 8632 | 8835 | 8869 | 13.64% | 0.00% | – |
| heavy.calendar.month:page | heavy | all | 130 | 574 | 9342 | 15.2 s | 16.2 s | 1.54% | 0.00% | – |
| heavy.deals.map:page | heavy | all | 130 | 1002 | 7674 | 12.3 s | 13.0 s | 1.54% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | all | 51 | 2084 | 13.2 s | 18.2 s | 21.4 s | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | all | 51 | 2203 | 13.2 s | 18.1 s | 21.3 s | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | all | 51 | 2518 | 18.7 s | 25.5 s | 27.1 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | all | 11 | 4217 | 15.2 s | 16.4 s | 16.7 s | 9.09% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | all | 18 | 6315 | 18.3 s | 19.9 s | 20.2 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | all | 11 | 10.6 s | 15.5 s | 15.7 s | 15.7 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | all | 14 | 11.0 s | 16.2 s | 16.3 s | 16.4 s | 7.14% | 0.00% | – |
| login:features | auth | all | 40 | 150 | 3367 | 8187 | 10.5 s | 0.00% | 0.00% | – |
| login:login | auth | all | 110 | 238 | 8311 | 10.1 s | 11.1 s | 2.73% | 0.00% | – |
| people.list:assignable.staff | read | all | 368 | 319 | 5178 | 11.0 s | 13.7 s | 1.09% | 0.00% | over ref |
| people.list:definitions | read | all | 368 | 214 | 3186 | 10.1 s | 12.1 s | 0.82% | 0.00% | over ref |
| people.list:dictionary.lifecycle-stages | read | all | 368 | 282 | 4874 | 10.6 s | 14.4 s | 0.82% | 0.00% | over ref |
| people.list:dictionary.sources | read | all | 368 | 284 | 5244 | 10.6 s | 12.4 s | 0.54% | 0.00% | over ref |
| people.list:dictionary.statuses | read | all | 368 | 281 | 4392 | 10.1 s | 12.5 s | 1.36% | 0.00% | over ref |
| people.list:list | read | all | 727 | 407 | 11.0 s | 17.7 s | 23.9 s | 1.10% | 0.00% | over ref |
| people.list:perspectives | read | all | 368 | 271 | 4620 | 11.0 s | 14.2 s | 0.54% | 0.00% | over ref |
| person.360:counts | read | all | 366 | 179 | 4203 | 10.1 s | 11.4 s | 1.37% | 0.00% | over ref |
| person.360:detail | read | all | 366 | 381 | 11.0 s | 15.8 s | 17.8 s | 1.64% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | all | 366 | 232 | 4735 | 9579 | 11.6 s | 0.27% | 0.00% | over ref |
| person.360:dictionary.sources | read | all | 366 | 233 | 3548 | 9069 | 11.4 s | 0.27% | 0.00% | over ref |
| person.360:dictionary.statuses | read | all | 366 | 209 | 4601 | 10.6 s | 11.5 s | 0.55% | 0.00% | over ref |
| person.360:planned | read | all | 366 | 240 | 5761 | 10.7 s | 12.5 s | 0.55% | 0.00% | over ref |
| person.360:roles | read | all | 366 | 227 | 5172 | 10.8 s | 11.7 s | 0.55% | 0.00% | over ref |
| person.360:tab.addresses | read | all | 87 | 151 | 1553 | 2151 | 4055 | 0.00% | 0.00% | over ref |
| person.360:tab.changelog | read | all | 92 | 159 | 1904 | 5337 | 11.1 s | 0.00% | 0.00% | over ref |
| person.360:tab.companies | read | all | 92 | 142 | 1876 | 5152 | 13.0 s | 1.09% | 0.00% | over ref |
| person.360:tab.customer_accounts | read | all | 49 | 103 | 1159 | 6468 | 11.0 s | 0.00% | 0.00% | over ref |
| person.360:tab.customer_groups | read | all | 85 | 180 | 1659 | 5310 | 10.6 s | 0.00% | 0.00% | over ref |
| person.360:tab.deals | read | all | 80 | 277 | 2545 | 13.3 s | 14.4 s | 1.25% | 0.00% | over ref |
| person.360:tab.files | read | all | 83 | 115 | 1408 | 9269 | 12.4 s | 0.00% | 0.00% | over ref |
| person.360:tab.tasks | read | all | 77 | 171 | 3189 | 10.9 s | 12.4 s | 1.30% | 0.00% | over ref |
| person.360:tab.warranty_claims | read | all | 87 | 138 | 1259 | 2412 | 8719 | 0.00% | 0.00% | over ref |
| person.360:timeline | read | all | 366 | 229 | 6075 | 10.4 s | 11.7 s | 1.37% | 0.00% | over ref |
| person.360:timeline.page | read | all | 23 | 191 | 5866 | 12.8 s | 14.7 s | 4.35% | 0.00% | over ref |
| search.global:query | read | all | 17 | 2532 | 10.7 s | 11.7 s | 11.9 s | 0.00% | 0.00% | over ref |
| search.list:common | read | all | 3 | 11.6 s | 13.3 s | 13.5 s | 13.5 s | 0.00% | 0.00% | over ref |
| search.list:noHit | read | all | 4 | 143 | 6379 | 7256 | 7476 | 0.00% | 0.00% | over ref |
| search.list:prefix | read | all | 4 | 2239 | 10.2 s | 11.3 s | 11.6 s | 0.00% | 0.00% | over ref |
| search.list:unique | read | all | 5 | 7261 | 14.9 s | 16.1 s | 16.4 s | 0.00% | 0.00% | over ref |
| shell:ai.actions | shell | all | 1331 | 196 | 4602 | 10.4 s | 14.9 s | 0.53% | 0.00% | – |
| shell:feature.check | shell | all | 1331 | 194 | 7662 | 11.1 s | 15.3 s | 1.28% | 0.00% | – |
| shell:messages.unread | shell | all | 1331 | 222 | 7906 | 12.2 s | 16.6 s | 0.23% | 0.00% | – |
| shell:notifications | shell | all | 1331 | 260 | 8987 | 13.7 s | 19.7 s | 0.53% | 0.00% | – |
| shell:notifications.unread | shell | all | 1331 | 251 | 8907 | 13.7 s | 19.5 s | 0.53% | 0.00% | – |
| shell:organization.switcher | shell | all | 1331 | 232 | 8245 | 13.4 s | 19.7 s | 0.68% | 0.00% | – |
| shell:progress.active | shell | all | 1331 | 270 | 9408 | 15.2 s | 22.9 s | 0.75% | 0.00% | – |
| write.deal.comment:create | write | all | 21 | 480 | 2461 | 9845 | 11.7 s | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | all | 21 | 1355 | 16.0 s | 16.7 s | 16.9 s | 0.00% | 0.00% | – |
| write.deal.create:create | write | all | 16 | 265 | 8708 | 12.5 s | 13.5 s | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | all | 58 | 450 | 11.7 s | 15.1 s | 15.1 s | 1.72% | 0.00% | – |
| write.deal.stage:update | write | all | 57 | 360 | 15.7 s | 22.5 s | 26.4 s | 1.75% | 3.51% | – |
| write.interaction:create | write | all | 93 | 246 | 11.3 s | 16.9 s | 16.9 s | 3.23% | 0.00% | – |
| write.interaction:note | write | all | 59 | 1511 | 13.3 s | 21.3 s | 22.0 s | 5.08% | 0.00% | – |
| write.interaction:timeline | write | all | 90 | 149 | 2687 | 9786 | 14.2 s | 1.11% | 0.00% | – |
| write.person.create:address | write | all | 37 | 225 | 12.5 s | 16.1 s | 16.1 s | 0.00% | 0.00% | – |
| write.person.create:create | write | all | 38 | 274 | 21.5 s | 22.7 s | 23.3 s | 2.63% | 0.00% | – |
| write.person.edit:detail | write | all | 66 | 207 | 11.9 s | 19.1 s | 22.8 s | 0.00% | 0.00% | – |
| write.person.edit:update | write | all | 64 | 922 | 21.7 s | 23.3 s | 23.7 s | 7.81% | 0.00% | – |
| write.tag.assign:assign | write | all | 18 | 314 | 12.4 s | 18.1 s | 19.5 s | 0.00% | 0.00% | – |
| write.task.complete:complete | write | all | 8 | 294 | 9030 | 10.1 s | 10.4 s | 0.00% | 0.00% | – |
| write.task.complete:create | write | all | 7 | 281 | 6193 | 7413 | 7719 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | all | 8 | 485 | 2811 | 3396 | 3542 | 0.00% | 0.00% | – |

### By step

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| shell:feature.check | shell | 1 | 194 | 152 | 3710 | 7923 | 8764 | 0.52% | 0.00% | – |
| shell:organization.switcher | shell | 1 | 194 | 189 | 3776 | 7935 | 9175 | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | 1 | 194 | 202 | 3526 | 8021 | 9179 | 0.00% | 0.00% | – |
| shell:messages.unread | shell | 1 | 194 | 167 | 3508 | 7945 | 9175 | 0.00% | 0.00% | – |
| shell:progress.active | shell | 1 | 194 | 208 | 3556 | 8076 | 9239 | 0.00% | 0.00% | – |
| shell:notifications | shell | 1 | 194 | 204 | 3781 | 8040 | 9239 | 0.00% | 0.00% | – |
| shell:ai.actions | shell | 1 | 194 | 117 | 278 | 571 | 4013 | 0.00% | 0.00% | – |
| company.360:dictionary.statuses | read | 1 | 26 | 133 | 289 | 540 | 621 | 0.00% | 0.00% | – |
| company.360:dictionary.lifecycle-stages | read | 1 | 26 | 172 | 277 | 488 | 556 | 0.00% | 0.00% | – |
| company.360:dictionary.sources | read | 1 | 26 | 179 | 281 | 525 | 602 | 0.00% | 0.00% | – |
| company.360:people | read | 1 | 26 | 238 | 353 | 566 | 636 | 0.00% | 0.00% | – |
| company.360:roles | read | 1 | 26 | 155 | 266 | 342 | 367 | 0.00% | 0.00% | – |
| company.360:planned | read | 1 | 26 | 146 | 292 | 363 | 385 | 0.00% | 0.00% | – |
| company.360:counts | read | 1 | 26 | 117 | 207 | 313 | 348 | 0.00% | 0.00% | – |
| company.360:detail | read | 1 | 26 | 325 | 579 | 987 | 1123 | 0.00% | 0.00% | over ref |
| company.360:timeline | read | 1 | 26 | 135 | 295 | 353 | 366 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | 1 | 4 | 106 | 111 | 112 | 112 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | 1 | 5 | 109 | 114 | 115 | 115 | 0.00% | 0.00% | – |
| person.360:dictionary.statuses | read | 1 | 62 | 137 | 265 | 429 | 633 | 0.00% | 0.00% | – |
| person.360:dictionary.sources | read | 1 | 62 | 168 | 298 | 1897 | 3886 | 0.00% | 0.00% | – |
| person.360:detail | read | 1 | 62 | 269 | 501 | 2303 | 4011 | 0.00% | 0.00% | over ref |
| person.360:roles | read | 1 | 62 | 170 | 271 | 1924 | 3886 | 0.00% | 0.00% | – |
| person.360:dictionary.lifecycle-stages | read | 1 | 62 | 166 | 261 | 1913 | 3886 | 0.00% | 0.00% | – |
| person.360:planned | read | 1 | 62 | 166 | 280 | 1894 | 3907 | 0.00% | 0.00% | – |
| person.360:timeline | read | 1 | 62 | 147 | 288 | 1792 | 3890 | 0.00% | 0.00% | – |
| person.360:counts | read | 1 | 62 | 98.3 | 197 | 273 | 350 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | 1 | 9 | 120 | 135 | 141 | 142 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | 1 | 17 | 117 | 166 | 208 | 219 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | 1 | 11 | 125 | 383 | 543 | 583 | 0.00% | 0.00% | – |
| deals.pipeline:dictionary.currency | read | 1 | 11 | 140 | 502 | 616 | 644 | 0.00% | 0.00% | over ref |
| deals.pipeline:companies | read | 1 | 11 | 4140 | 4537 | 4653 | 4681 | 0.00% | 0.00% | over ref |
| deals.pipeline:stages | read | 1 | 11 | 106 | 5336 | 9429 | 10.5 s | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | 1 | 11 | 129 | 5343 | 9441 | 10.5 s | 0.00% | 0.00% | over ref |
| deals.pipeline:lane | read | 1 | 88 | 199 | 357 | 5711 | 5717 | 0.00% | 0.00% | – |
| people.list:definitions | read | 1 | 50 | 118 | 2457 | 9976 | 9989 | 0.00% | 0.00% | over ref |
| people.list:dictionary.statuses | read | 1 | 50 | 241 | 670 | 10.2 s | 10.3 s | 0.00% | 0.00% | over ref |
| people.list:dictionary.sources | read | 1 | 50 | 251 | 635 | 10.3 s | 10.5 s | 0.00% | 0.00% | over ref |
| people.list:dictionary.lifecycle-stages | read | 1 | 50 | 241 | 615 | 10.4 s | 10.5 s | 0.00% | 0.00% | over ref |
| people.list:list | read | 1 | 100 | 293 | 1003 | 10.6 s | 10.6 s | 0.00% | 0.00% | over ref |
| people.list:perspectives | read | 1 | 50 | 210 | 449 | 798 | 885 | 0.00% | 0.00% | – |
| people.list:assignable.staff | read | 1 | 50 | 235 | 461 | 10.4 s | 10.4 s | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | 1 | 5 | 119 | 139 | 141 | 142 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | 1 | 5 | 118 | 147 | 152 | 153 | 0.00% | 0.00% | – |
| write.interaction:create | write | 1 | 27 | 208 | 3736 | 4155 | 4283 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | 1 | 27 | 141 | 200 | 208 | 211 | 0.00% | 0.00% | – |
| write.deal.create:create | write | 1 | 4 | 179 | 2406 | 2718 | 2797 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | 1 | 11 | 159 | 257 | 298 | 309 | 0.00% | 0.00% | – |
| deal.detail:people | read | 1 | 11 | 170 | 307 | 342 | 351 | 0.00% | 0.00% | – |
| deal.detail:companies | read | 1 | 11 | 166 | 338 | 378 | 387 | 0.00% | 0.00% | – |
| deal.detail:comments | read | 1 | 11 | 222 | 427 | 507 | 527 | 0.00% | 0.00% | – |
| deal.detail:planned | read | 1 | 11 | 286 | 424 | 472 | 484 | 0.00% | 0.00% | – |
| deal.detail:detail | read | 1 | 11 | 365 | 639 | 683 | 694 | 0.00% | 0.00% | over ref |
| deal.detail:interactions | read | 1 | 11 | 96.9 | 163 | 191 | 199 | 0.00% | 0.00% | – |
| login:login | auth | 1 | 23 | 167 | 3669 | 7203 | 8165 | 0.00% | 0.00% | – |
| search.global:query | read | 1 | 3 | 4576 | 7932 | 8230 | 8305 | 0.00% | 0.00% | over ref |
| person.360:tab.changelog | read | 1 | 13 | 114 | 241 | 253 | 257 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | 1 | 15 | 123 | 296 | 297 | 297 | 0.00% | 0.00% | – |
| write.person.edit:update | write | 1 | 11 | 446 | 6245 | 8291 | 8802 | 9.09% | 0.00% | – |
| person.360:tab.files | read | 1 | 12 | 104 | 112 | 113 | 113 | 0.00% | 0.00% | – |
| deals.list:pipelines | read | 1 | 14 | 152 | 274 | 279 | 281 | 0.00% | 0.00% | – |
| deals.list:perspectives | read | 1 | 14 | 173 | 334 | 357 | 362 | 0.00% | 0.00% | – |
| deals.list:definitions | read | 1 | 14 | 161 | 278 | 310 | 318 | 0.00% | 0.00% | – |
| deals.list:list | read | 1 | 28 | 455 | 1391 | 2644 | 2967 | 0.00% | 0.00% | over ref |
| deals.list:summary | read | 1 | 14 | 841 | 1153 | 1230 | 1250 | 0.00% | 0.00% | over ref |
| company.360:tab.eudr | read | 1 | 6 | 110 | 289 | 335 | 346 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | 1 | 10 | 263 | 592 | 790 | 840 | 0.00% | 0.00% | over ref |
| heavy.deals.map:page | heavy | 1 | 15 | 1000 | 3223 | 6747 | 7627 | 0.00% | 0.00% | – |
| companies.list:definitions | read | 1 | 15 | 209 | 288 | 344 | 358 | 0.00% | 0.00% | – |
| companies.list:dictionary.statuses | read | 1 | 15 | 210 | 338 | 352 | 355 | 0.00% | 0.00% | – |
| companies.list:dictionary.sources | read | 1 | 15 | 211 | 442 | 529 | 551 | 0.00% | 0.00% | – |
| companies.list:dictionary.lifecycle-stages | read | 1 | 15 | 211 | 412 | 600 | 647 | 0.00% | 0.00% | – |
| companies.list:list | read | 1 | 30 | 230 | 2909 | 7515 | 8982 | 0.00% | 0.00% | over ref |
| companies.list:assignable.staff | read | 1 | 15 | 192 | 453 | 560 | 587 | 0.00% | 0.00% | – |
| companies.list:perspectives | read | 1 | 15 | 173 | 376 | 548 | 591 | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | 1 | 15 | 117 | 185 | 216 | 224 | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.100 | heavy | 1 | 2 | 112 | 117 | 117 | 118 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | 1 | 7 | 107 | 118 | 121 | 121 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | 1 | 3 | 5923 | 6264 | 6294 | 6301 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | 1 | 2 | 12.5 s | 14.2 s | 14.3 s | 14.4 s | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | 1 | 7 | 846 | 8770 | 11.4 s | 12.1 s | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | 1 | 7 | 835 | 8831 | 11.5 s | 12.1 s | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | 1 | 7 | 947 | 9136 | 11.7 s | 12.4 s | 0.00% | 0.00% | – |
| company.360:tab.files | read | 1 | 5 | 100.0 | 107 | 108 | 108 | 0.00% | 0.00% | – |
| person.360:tab.companies | read | 1 | 17 | 124 | 144 | 150 | 151 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | 1 | 12 | 118 | 280 | 351 | 368 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | 1 | 2 | 303 | 307 | 308 | 308 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | 1 | 2 | 129 | 132 | 132 | 132 | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | 1 | 8 | 188 | 326 | 347 | 353 | 0.00% | 0.00% | – |
| dashboard:layout | read | 1 | 5 | 269 | 306 | 307 | 308 | 0.00% | 0.00% | – |
| dashboard:widget.new-customers | read | 1 | 5 | 316 | 325 | 326 | 326 | 0.00% | 0.00% | – |
| dashboard:widget.new-deals | read | 1 | 5 | 255 | 325 | 333 | 334 | 0.00% | 0.00% | – |
| dashboard:widget.next-interactions | read | 1 | 5 | 198 | 358 | 366 | 368 | 0.00% | 0.00% | – |
| dashboard:widget.customer-todos | read | 1 | 5 | 404 | 497 | 510 | 514 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | 1 | 4 | 275 | 334 | 342 | 344 | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | 1 | 14 | 102 | 113 | 113 | 113 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | 1 | 4 | 230 | 349 | 365 | 369 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | 1 | 3 | 313 | 622 | 650 | 657 | 0.00% | 0.00% | – |
| write.task.complete:create | write | 1 | 2 | 231 | 235 | 235 | 235 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | 1 | 3 | 316 | 9360 | 10.2 s | 10.4 s | 0.00% | 0.00% | – |
| write.person.create:create | write | 1 | 7 | 226 | 417 | 445 | 452 | 0.00% | 0.00% | – |
| write.person.create:address | write | 1 | 7 | 135 | 310 | 339 | 346 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | 1 | 15 | 481 | 588 | 643 | 657 | 0.00% | 0.00% | – |
| company.360:tab.customer_accounts | read | 1 | 5 | 105 | 117 | 118 | 118 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | 1 | 3 | 10.4 s | 10.5 s | 10.5 s | 10.5 s | 0.00% | 0.00% | – |
| company.360:timeline.page | read | 1 | 2 | 243 | 364 | 375 | 377 | 0.00% | 0.00% | – |
| search.list:prefix | read | 1 | 1 | 2257 | 2257 | 2257 | 2257 | 0.00% | 0.00% | over ref |
| person.360:timeline.page | read | 1 | 1 | 191 | 191 | 191 | 191 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | 1 | 2 | 3937 | 3953 | 3954 | 3955 | 0.00% | 0.00% | – |
| search.list:noHit | read | 1 | 1 | 113 | 113 | 113 | 113 | 0.00% | 0.00% | – |
| login:login | auth | 2 | 39 | 237 | 3252 | 7367 | 8863 | 2.56% | 0.00% | – |
| shell:feature.check | shell | 2 | 445 | 148 | 4800 | 9060 | 9546 | 0.67% | 0.00% | – |
| shell:messages.unread | shell | 2 | 445 | 174 | 4903 | 9319 | 9709 | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | 2 | 445 | 202 | 5244 | 9457 | 10.8 s | 0.00% | 0.00% | – |
| shell:notifications | shell | 2 | 445 | 208 | 5335 | 9503 | 9951 | 0.00% | 0.00% | – |
| shell:progress.active | shell | 2 | 445 | 211 | 5833 | 9949 | 10.6 s | 0.45% | 0.00% | – |
| shell:organization.switcher | shell | 2 | 445 | 194 | 5158 | 9501 | 10.1 s | 0.22% | 0.00% | – |
| shell:ai.actions | shell | 2 | 445 | 124 | 925 | 2804 | 10.2 s | 0.00% | 0.00% | – |
| person.360:dictionary.statuses | read | 2 | 119 | 147 | 992 | 1390 | 1707 | 0.00% | 0.00% | over ref |
| person.360:detail | read | 2 | 119 | 290 | 2623 | 10.9 s | 11.7 s | 0.84% | 0.00% | over ref |
| person.360:dictionary.sources | read | 2 | 119 | 190 | 959 | 1681 | 3966 | 0.00% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | 2 | 119 | 180 | 1045 | 8523 | 10.5 s | 0.00% | 0.00% | over ref |
| person.360:roles | read | 2 | 119 | 175 | 983 | 3653 | 10.5 s | 0.00% | 0.00% | over ref |
| person.360:counts | read | 2 | 119 | 132 | 788 | 10.5 s | 11.4 s | 0.84% | 0.00% | over ref |
| person.360:timeline | read | 2 | 119 | 189 | 1087 | 10.8 s | 11.1 s | 0.84% | 0.00% | over ref |
| person.360:planned | read | 2 | 119 | 196 | 1313 | 10.4 s | 11.0 s | 0.00% | 0.00% | over ref |
| person.360:tab.companies | read | 2 | 25 | 137 | 323 | 648 | 750 | 0.00% | 0.00% | – |
| person.360:tab.changelog | read | 2 | 31 | 126 | 692 | 869 | 928 | 0.00% | 0.00% | over ref |
| person.360:tab.customer_accounts | read | 2 | 17 | 97.0 | 260 | 280 | 285 | 0.00% | 0.00% | – |
| login:features | auth | 2 | 15 | 130 | 1075 | 1334 | 1399 | 0.00% | 0.00% | – |
| write.person.create:create | write | 2 | 14 | 206 | 1408 | 1621 | 1674 | 0.00% | 0.00% | – |
| write.person.create:address | write | 2 | 14 | 126 | 379 | 508 | 540 | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | 2 | 20 | 928 | 10.3 s | 10.7 s | 10.8 s | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | 2 | 20 | 949 | 10.2 s | 10.5 s | 10.5 s | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | 2 | 20 | 1111 | 11.7 s | 13.0 s | 13.3 s | 0.00% | 0.00% | – |
| person.360:tab.customer_groups | read | 2 | 30 | 169 | 770 | 1066 | 1078 | 0.00% | 0.00% | over ref |
| person.360:tab.tasks | read | 2 | 27 | 115 | 302 | 2660 | 3489 | 0.00% | 0.00% | – |
| company.360:dictionary.statuses | read | 2 | 47 | 145 | 1301 | 3915 | 6025 | 0.00% | 0.00% | over ref |
| company.360:dictionary.sources | read | 2 | 47 | 167 | 1284 | 3961 | 6025 | 0.00% | 0.00% | over ref |
| company.360:roles | read | 2 | 47 | 164 | 953 | 1634 | 1755 | 0.00% | 0.00% | over ref |
| company.360:dictionary.lifecycle-stages | read | 2 | 47 | 178 | 1307 | 1905 | 2153 | 0.00% | 0.00% | over ref |
| company.360:people | read | 2 | 47 | 236 | 1377 | 1822 | 2154 | 0.00% | 0.00% | over ref |
| company.360:detail | read | 2 | 47 | 331 | 3824 | 6809 | 7613 | 0.00% | 0.00% | over ref |
| company.360:planned | read | 2 | 47 | 163 | 1356 | 4047 | 5791 | 0.00% | 0.00% | over ref |
| company.360:counts | read | 2 | 47 | 128 | 1084 | 3849 | 5955 | 0.00% | 0.00% | over ref |
| company.360:timeline | read | 2 | 47 | 151 | 1392 | 4202 | 6021 | 0.00% | 0.00% | over ref |
| company.360:tab.changelog | read | 2 | 11 | 109 | 490 | 667 | 711 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | 2 | 11 | 125 | 222 | 230 | 232 | 0.00% | 0.00% | – |
| search.global:query | read | 2 | 3 | 4196 | 6569 | 6779 | 6832 | 0.00% | 0.00% | over ref |
| write.interaction:create | write | 2 | 43 | 206 | 9555 | 12.2 s | 13.3 s | 2.33% | 0.00% | – |
| write.interaction:timeline | write | 2 | 42 | 110 | 624 | 3688 | 5415 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | 2 | 34 | 114 | 339 | 953 | 1234 | 0.00% | 0.00% | – |
| person.360:tab.addresses | read | 2 | 26 | 127 | 536 | 912 | 1015 | 0.00% | 0.00% | over ref |
| company.360:tab.addresses | read | 2 | 13 | 115 | 618 | 958 | 1043 | 0.00% | 0.00% | over ref |
| write.deal.stage:detail | write | 2 | 17 | 381 | 6007 | 8111 | 8637 | 0.00% | 0.00% | – |
| companies.list:list | read | 2 | 104 | 232 | 4028 | 10.4 s | 10.9 s | 0.96% | 0.00% | over ref |
| companies.list:definitions | read | 2 | 52 | 166 | 746 | 5518 | 10.4 s | 0.00% | 0.00% | over ref |
| companies.list:dictionary.sources | read | 2 | 52 | 204 | 954 | 7042 | 10.4 s | 0.00% | 0.00% | over ref |
| companies.list:dictionary.statuses | read | 2 | 52 | 204 | 993 | 7075 | 10.3 s | 1.92% | 0.00% | over ref |
| companies.list:dictionary.lifecycle-stages | read | 2 | 52 | 201 | 929 | 6839 | 9973 | 1.92% | 0.00% | over ref |
| companies.list:assignable.staff | read | 2 | 52 | 205 | 755 | 2535 | 3938 | 0.00% | 0.00% | over ref |
| companies.list:perspectives | read | 2 | 52 | 181 | 753 | 6776 | 9734 | 1.92% | 0.00% | over ref |
| write.person.edit:detail | write | 2 | 21 | 152 | 2236 | 3619 | 3965 | 0.00% | 0.00% | – |
| company.360:timeline.page | read | 2 | 1 | 252 | 252 | 252 | 252 | 0.00% | 0.00% | – |
| heavy.deals.map:page | heavy | 2 | 65 | 999 | 5043 | 8868 | 11.8 s | 0.00% | 0.00% | – |
| people.list:definitions | read | 2 | 128 | 144 | 1251 | 1374 | 9864 | 0.78% | 0.00% | over ref |
| people.list:dictionary.statuses | read | 2 | 128 | 238 | 1522 | 3340 | 9853 | 0.78% | 0.00% | over ref |
| people.list:dictionary.sources | read | 2 | 128 | 241 | 1568 | 8167 | 10.4 s | 0.78% | 0.00% | over ref |
| people.list:list | read | 2 | 256 | 297 | 4094 | 10.6 s | 12.0 s | 0.39% | 0.00% | over ref |
| people.list:dictionary.lifecycle-stages | read | 2 | 128 | 239 | 1486 | 1712 | 3908 | 0.00% | 0.00% | over ref |
| people.list:assignable.staff | read | 2 | 128 | 246 | 1353 | 1772 | 4197 | 0.00% | 0.00% | over ref |
| people.list:perspectives | read | 2 | 128 | 220 | 1381 | 1792 | 4273 | 0.00% | 0.00% | over ref |
| heavy.encrypted.sort:deals.title | heavy | 2 | 7 | 6141 | 6479 | 6524 | 6535 | 0.00% | 0.00% | – |
| deals.list:definitions | read | 2 | 14 | 227 | 11.0 s | 11.9 s | 12.1 s | 0.00% | 0.00% | over ref |
| deals.list:pipelines | read | 2 | 14 | 290 | 11.0 s | 12.0 s | 12.2 s | 0.00% | 0.00% | over ref |
| deals.list:perspectives | read | 2 | 14 | 273 | 10.9 s | 12.1 s | 12.4 s | 7.14% | 0.00% | over ref |
| deals.list:list | read | 2 | 28 | 501 | 8522 | 11.0 s | 11.2 s | 0.00% | 0.00% | over ref |
| deals.pipeline:pipelines | read | 2 | 33 | 117 | 414 | 804 | 970 | 0.00% | 0.00% | – |
| deals.pipeline:dictionary.currency | read | 2 | 33 | 264 | 637 | 1044 | 1235 | 0.00% | 0.00% | over ref |
| deals.list:summary | read | 2 | 14 | 1070 | 14.0 s | 14.4 s | 14.5 s | 0.00% | 0.00% | over ref |
| deals.pipeline:companies | read | 2 | 33 | 664 | 4432 | 4465 | 4480 | 0.00% | 0.00% | over ref |
| deals.pipeline:stages | read | 2 | 33 | 203 | 701 | 843 | 898 | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | 2 | 33 | 202 | 640 | 883 | 945 | 0.00% | 0.00% | over ref |
| deals.pipeline:lane | read | 2 | 264 | 238 | 3948 | 4275 | 10.3 s | 0.00% | 0.00% | over ref |
| company.360:tab.files | read | 2 | 10 | 124 | 586 | 778 | 825 | 0.00% | 0.00% | over ref |
| write.deal.stage:update | write | 2 | 17 | 238 | 4775 | 5664 | 5886 | 0.00% | 0.00% | – |
| write.deal.create:create | write | 2 | 4 | 172 | 191 | 193 | 194 | 0.00% | 0.00% | – |
| dashboard:layout | read | 2 | 19 | 200 | 1087 | 1519 | 1627 | 0.00% | 0.00% | over ref |
| dashboard:widget.new-deals | read | 2 | 19 | 201 | 825 | 1194 | 1287 | 0.00% | 0.00% | over ref |
| dashboard:widget.new-customers | read | 2 | 19 | 245 | 915 | 1359 | 1470 | 0.00% | 0.00% | over ref |
| dashboard:widget.next-interactions | read | 2 | 19 | 184 | 903 | 1333 | 1440 | 0.00% | 0.00% | over ref |
| dashboard:widget.customer-todos | read | 2 | 19 | 246 | 1190 | 1814 | 1970 | 0.00% | 0.00% | over ref |
| write.person.edit:update | write | 2 | 21 | 469 | 7955 | 8078 | 8109 | 9.52% | 0.00% | – |
| deal.detail:people | read | 2 | 33 | 187 | 5357 | 11.4 s | 11.7 s | 0.00% | 0.00% | over ref |
| deal.detail:companies | read | 2 | 33 | 182 | 5081 | 11.4 s | 11.7 s | 0.00% | 0.00% | over ref |
| deal.detail:comments | read | 2 | 33 | 240 | 1658 | 7909 | 10.7 s | 0.00% | 0.00% | over ref |
| deal.detail:planned | read | 2 | 33 | 329 | 1321 | 7147 | 9769 | 3.03% | 0.00% | over ref |
| deal.detail:detail | read | 2 | 33 | 421 | 5977 | 11.3 s | 12.0 s | 3.03% | 0.00% | over ref |
| deal.detail:interactions | read | 2 | 32 | 95.9 | 517 | 1158 | 1356 | 0.00% | 0.00% | over ref |
| company.360:tab.customer_accounts | read | 2 | 10 | 98.6 | 272 | 341 | 358 | 0.00% | 0.00% | – |
| person.360:tab.deals | read | 2 | 17 | 260 | 557 | 822 | 888 | 0.00% | 0.00% | over ref |
| company.360:tab.eudr | read | 2 | 9 | 106 | 157 | 158 | 159 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | 2 | 4 | 10.4 s | 15.5 s | 16.2 s | 16.4 s | 0.00% | 0.00% | – |
| person.360:timeline.page | read | 2 | 9 | 133 | 380 | 394 | 397 | 0.00% | 0.00% | – |
| person.360:tab.files | read | 2 | 31 | 108 | 383 | 747 | 888 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | 2 | 4 | 884 | 2918 | 3125 | 3177 | 0.00% | 0.00% | – |
| write.deal.comment:create | write | 2 | 4 | 197 | 579 | 623 | 634 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | 2 | 8 | 256 | 486 | 489 | 490 | 0.00% | 0.00% | – |
| write.interaction:note | write | 2 | 12 | 155 | 4893 | 7897 | 8648 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | 2 | 35 | 543 | 4923 | 7447 | 7950 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | 2 | 2 | 92.9 | 101 | 102 | 102 | 0.00% | 0.00% | – |
| write.task.complete:create | write | 2 | 2 | 267 | 279 | 280 | 281 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | 2 | 2 | 144 | 148 | 149 | 149 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | 2 | 11 | 129 | 259 | 272 | 276 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | 2 | 11 | 133 | 479 | 662 | 708 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | 2 | 1 | 10.3 s | 10.3 s | 10.3 s | 10.3 s | 0.00% | 0.00% | – |
| search.list:unique | read | 2 | 2 | 11.8 s | 16.0 s | 16.3 s | 16.4 s | 0.00% | 0.00% | over ref |
| heavy.encrypted.sort:companies.name | heavy | 2 | 4 | 4121 | 4301 | 4309 | 4311 | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.100 | heavy | 2 | 8 | 182 | 5118 | 5900 | 6096 | 0.00% | 0.00% | – |
| search.list:noHit | read | 2 | 2 | 143 | 163 | 165 | 165 | 0.00% | 0.00% | – |
| search.list:common | read | 2 | 1 | 2365 | 2365 | 2365 | 2365 | 0.00% | 0.00% | over ref |
| search.list:prefix | read | 2 | 2 | 2068 | 2206 | 2219 | 2222 | 0.00% | 0.00% | over ref |
| write.tag.assign:assign | write | 2 | 2 | 1544 | 2831 | 2945 | 2974 | 0.00% | 0.00% | – |
| shell:organization.switcher | shell | 3 | 692 | 719 | 9931 | 14.6 s | 19.7 s | 1.16% | 0.00% | – |
| shell:feature.check | shell | 3 | 692 | 614 | 8746 | 13.3 s | 15.3 s | 1.88% | 0.00% | – |
| shell:messages.unread | shell | 3 | 692 | 719 | 9698 | 13.6 s | 16.6 s | 0.43% | 0.00% | – |
| shell:notifications.unread | shell | 3 | 692 | 898 | 10.5 s | 15.9 s | 19.5 s | 1.01% | 0.00% | – |
| shell:notifications | shell | 3 | 692 | 953 | 10.6 s | 16.1 s | 19.7 s | 1.01% | 0.00% | – |
| login:login | auth | 3 | 48 | 1158 | 9503 | 10.6 s | 11.1 s | 4.17% | 0.00% | – |
| heavy.bulk.owner:post.100 | heavy | 3 | 12 | 2086 | 8780 | 8851 | 8869 | 25.00% | 0.00% | – |
| shell:progress.active | shell | 3 | 692 | 1158 | 11.3 s | 17.8 s | 22.9 s | 1.16% | 0.00% | – |
| shell:ai.actions | shell | 3 | 692 | 650 | 7505 | 10.9 s | 14.9 s | 1.01% | 0.00% | – |
| company.360:dictionary.statuses | read | 3 | 83 | 813 | 6866 | 9080 | 14.5 s | 1.20% | 0.00% | over ref |
| company.360:dictionary.lifecycle-stages | read | 3 | 83 | 783 | 6851 | 9335 | 15.8 s | 0.00% | 0.00% | over ref |
| company.360:dictionary.sources | read | 3 | 83 | 781 | 6855 | 9061 | 14.5 s | 1.20% | 0.00% | over ref |
| company.360:people | read | 3 | 83 | 783 | 5152 | 12.4 s | 14.5 s | 1.20% | 0.00% | over ref |
| company.360:roles | read | 3 | 83 | 669 | 5739 | 12.0 s | 13.6 s | 2.41% | 0.00% | over ref |
| company.360:counts | read | 3 | 83 | 560 | 5628 | 10.1 s | 10.4 s | 2.41% | 0.00% | over ref |
| company.360:planned | read | 3 | 83 | 890 | 9531 | 11.0 s | 12.7 s | 3.61% | 0.00% | over ref |
| company.360:timeline | read | 3 | 83 | 847 | 9415 | 11.4 s | 12.0 s | 1.20% | 0.00% | over ref |
| heavy.deals.summary:needsAttention | heavy | 3 | 24 | 3518 | 14.9 s | 20.0 s | 21.4 s | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | 3 | 24 | 3487 | 14.8 s | 19.8 s | 21.3 s | 0.00% | 0.00% | – |
| company.360:detail | read | 3 | 83 | 2636 | 14.7 s | 18.1 s | 22.2 s | 2.41% | 0.00% | over ref |
| write.deal.stage:detail | write | 3 | 37 | 2504 | 12.8 s | 15.1 s | 15.1 s | 2.70% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | 3 | 7 | 12.5 s | 15.8 s | 16.0 s | 16.1 s | 14.29% | 0.00% | – |
| company.360:tab.warranty_claims | read | 3 | 24 | 409 | 4105 | 9227 | 10.7 s | 0.00% | 0.00% | over ref |
| company.360:tab.changelog | read | 3 | 24 | 327 | 8688 | 10.5 s | 10.7 s | 0.00% | 0.00% | over ref |
| dashboard:widget.new-deals | read | 3 | 25 | 1225 | 5385 | 9656 | 10.8 s | 0.00% | 0.00% | over ref |
| dashboard:widget.new-customers | read | 3 | 25 | 1193 | 5341 | 9422 | 10.5 s | 0.00% | 0.00% | over ref |
| dashboard:layout | read | 3 | 25 | 1303 | 5603 | 9951 | 11.2 s | 0.00% | 0.00% | over ref |
| person.360:dictionary.statuses | read | 3 | 185 | 682 | 8153 | 11.3 s | 11.5 s | 1.08% | 0.00% | over ref |
| company.360:tab.customer_groups | read | 3 | 21 | 353 | 11.0 s | 11.1 s | 11.1 s | 0.00% | 0.00% | over ref |
| deals.list:pipelines | read | 3 | 29 | 714 | 6320 | 12.1 s | 14.0 s | 0.00% | 0.00% | over ref |
| deals.list:definitions | read | 3 | 29 | 720 | 5982 | 11.4 s | 13.2 s | 3.45% | 0.00% | over ref |
| write.person.edit:detail | write | 3 | 34 | 1782 | 15.6 s | 20.9 s | 22.8 s | 0.00% | 0.00% | – |
| dashboard:widget.next-interactions | read | 3 | 25 | 1265 | 8983 | 10.9 s | 11.2 s | 8.00% | 0.00% | over ref |
| person.360:roles | read | 3 | 185 | 629 | 7607 | 11.5 s | 11.7 s | 1.08% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | 3 | 185 | 709 | 7372 | 9810 | 11.6 s | 0.54% | 0.00% | over ref |
| login:features | auth | 3 | 25 | 179 | 4371 | 9059 | 10.5 s | 0.00% | 0.00% | – |
| dashboard:widget.customer-todos | read | 3 | 25 | 1421 | 9059 | 11.8 s | 12.4 s | 4.00% | 0.00% | over ref |
| person.360:planned | read | 3 | 185 | 778 | 8229 | 12.3 s | 12.5 s | 1.08% | 0.00% | over ref |
| person.360:dictionary.sources | read | 3 | 185 | 646 | 7429 | 9818 | 11.4 s | 0.54% | 0.00% | over ref |
| deals.list:perspectives | read | 3 | 29 | 1151 | 9300 | 12.4 s | 13.1 s | 3.45% | 0.00% | over ref |
| person.360:counts | read | 3 | 185 | 522 | 5558 | 10.1 s | 10.5 s | 2.16% | 0.00% | over ref |
| person.360:timeline | read | 3 | 185 | 674 | 8734 | 10.4 s | 11.7 s | 2.16% | 0.00% | over ref |
| person.360:detail | read | 3 | 185 | 1517 | 12.2 s | 16.6 s | 17.8 s | 2.70% | 0.00% | over ref |
| deals.list:list | read | 3 | 55 | 1893 | 13.7 s | 20.7 s | 21.0 s | 1.82% | 0.00% | over ref |
| write.deal.comment:detail | write | 3 | 15 | 2675 | 16.3 s | 16.7 s | 16.9 s | 0.00% | 0.00% | – |
| people.list:dictionary.statuses | read | 3 | 190 | 727 | 6573 | 10.4 s | 12.5 s | 2.11% | 0.00% | over ref |
| people.list:dictionary.sources | read | 3 | 190 | 776 | 7246 | 11.6 s | 12.4 s | 0.53% | 0.00% | over ref |
| person.360:tab.addresses | read | 3 | 44 | 525 | 1831 | 3103 | 4055 | 0.00% | 0.00% | over ref |
| heavy.deals.summary:summary | heavy | 3 | 24 | 7632 | 23.5 s | 26.4 s | 27.1 s | 0.00% | 0.00% | – |
| person.360:tab.companies | read | 3 | 50 | 240 | 2103 | 8765 | 13.0 s | 2.00% | 0.00% | over ref |
| people.list:definitions | read | 3 | 190 | 652 | 6186 | 10.6 s | 12.1 s | 1.05% | 0.00% | over ref |
| person.360:tab.changelog | read | 3 | 48 | 363 | 3498 | 8140 | 11.1 s | 0.00% | 0.00% | over ref |
| people.list:dictionary.lifecycle-stages | read | 3 | 190 | 616 | 7212 | 12.6 s | 14.4 s | 1.58% | 0.00% | over ref |
| person.360:tab.customer_groups | read | 3 | 40 | 584 | 4067 | 8163 | 10.6 s | 0.00% | 0.00% | over ref |
| people.list:assignable.staff | read | 3 | 190 | 623 | 8073 | 11.5 s | 13.7 s | 2.11% | 0.00% | over ref |
| people.list:perspectives | read | 3 | 190 | 600 | 6526 | 11.6 s | 14.2 s | 1.05% | 0.00% | over ref |
| deals.pipeline:pipelines | read | 3 | 49 | 595 | 3700 | 9815 | 10.4 s | 2.04% | 0.00% | over ref |
| people.list:list | read | 3 | 371 | 1633 | 14.2 s | 20.4 s | 23.9 s | 1.89% | 0.00% | over ref |
| write.deal.comment:create | write | 3 | 15 | 919 | 5230 | 10.4 s | 11.7 s | 0.00% | 0.00% | – |
| write.interaction:note | write | 3 | 47 | 2902 | 16.3 s | 21.5 s | 22.0 s | 6.38% | 0.00% | – |
| deals.pipeline:dictionary.currency | read | 3 | 49 | 819 | 5635 | 7940 | 9931 | 2.04% | 0.00% | over ref |
| write.deal.create:create | write | 3 | 8 | 1005 | 11.2 s | 13.0 s | 13.5 s | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | 3 | 49 | 2767 | 9899 | 12.4 s | 14.7 s | 4.08% | 0.00% | over ref |
| deals.list:summary | read | 3 | 28 | 5182 | 19.8 s | 23.4 s | 23.7 s | 7.14% | 0.00% | over ref |
| deals.pipeline:stages | read | 3 | 49 | 893 | 8854 | 11.9 s | 12.8 s | 2.04% | 0.00% | over ref |
| deals.pipeline:aggregate | read | 3 | 49 | 811 | 8693 | 11.5 s | 12.2 s | 2.04% | 0.00% | over ref |
| deals.pipeline:lane | read | 3 | 388 | 782 | 10.6 s | 14.3 s | 14.3 s | 4.38% | 0.00% | over ref |
| companies.list:list | read | 3 | 160 | 712 | 10.3 s | 13.1 s | 19.2 s | 1.25% | 0.00% | over ref |
| companies.list:dictionary.statuses | read | 3 | 82 | 577 | 7499 | 9822 | 10.3 s | 1.22% | 0.00% | over ref |
| companies.list:definitions | read | 3 | 82 | 498 | 4577 | 7720 | 9761 | 1.22% | 0.00% | over ref |
| companies.list:dictionary.sources | read | 3 | 82 | 589 | 7442 | 9821 | 10.3 s | 1.22% | 0.00% | over ref |
| companies.list:dictionary.lifecycle-stages | read | 3 | 82 | 584 | 8221 | 11.2 s | 11.6 s | 0.00% | 0.00% | over ref |
| companies.list:assignable.staff | read | 3 | 82 | 707 | 8608 | 10.5 s | 11.7 s | 2.44% | 0.00% | over ref |
| companies.list:perspectives | read | 3 | 82 | 654 | 8999 | 11.7 s | 11.7 s | 1.22% | 0.00% | over ref |
| write.interaction:create | write | 3 | 23 | 3300 | 16.8 s | 16.9 s | 16.9 s | 8.70% | 0.00% | – |
| write.interaction:timeline | write | 3 | 21 | 717 | 9241 | 13.2 s | 14.2 s | 4.76% | 0.00% | – |
| deal.detail:people | read | 3 | 49 | 812 | 8686 | 10.6 s | 11.4 s | 2.04% | 0.00% | over ref |
| deal.detail:companies | read | 3 | 49 | 950 | 9373 | 13.2 s | 14.4 s | 2.04% | 0.00% | over ref |
| deal.detail:comments | read | 3 | 49 | 1123 | 9222 | 13.2 s | 14.2 s | 2.04% | 0.00% | over ref |
| deal.detail:planned | read | 3 | 49 | 1073 | 8665 | 13.2 s | 14.7 s | 4.08% | 0.00% | over ref |
| deal.detail:detail | read | 3 | 49 | 2388 | 12.1 s | 19.8 s | 23.2 s | 4.08% | 0.00% | over ref |
| deal.detail:interactions | read | 3 | 46 | 458 | 3908 | 8769 | 11.2 s | 0.00% | 0.00% | over ref |
| write.deal.stage:update | write | 3 | 36 | 1014 | 18.2 s | 24.0 s | 26.4 s | 2.78% | 5.56% | – |
| person.360:tab.warranty_claims | read | 3 | 44 | 245 | 1370 | 5566 | 8719 | 0.00% | 0.00% | over ref |
| person.360:tab.tasks | read | 3 | 38 | 614 | 5539 | 11.7 s | 12.4 s | 2.63% | 0.00% | over ref |
| person.360:tab.deals | read | 3 | 48 | 395 | 4100 | 13.7 s | 14.4 s | 2.08% | 0.00% | over ref |
| company.360:timeline.page | read | 3 | 11 | 175 | 1812 | 1880 | 1897 | 0.00% | 0.00% | over ref |
| company.360:tab.files | read | 3 | 19 | 589 | 5856 | 9354 | 10.2 s | 0.00% | 0.00% | over ref |
| company.360:tab.addresses | read | 3 | 15 | 505 | 2680 | 5273 | 5922 | 0.00% | 0.00% | over ref |
| write.person.edit:update | write | 3 | 32 | 3620 | 22.6 s | 23.5 s | 23.7 s | 6.25% | 0.00% | – |
| heavy.deals.map:page | heavy | 3 | 50 | 1137 | 12.1 s | 12.7 s | 13.0 s | 4.00% | 0.00% | – |
| company.360:tab.deals | read | 3 | 15 | 731 | 3257 | 4840 | 5235 | 0.00% | 0.00% | over ref |
| company.360:tab.customer_accounts | read | 3 | 6 | 175 | 514 | 532 | 537 | 0.00% | 0.00% | over ref |
| company.360:tab.eudr | read | 3 | 21 | 528 | 1570 | 4579 | 5331 | 0.00% | 0.00% | over ref |
| person.360:tab.files | read | 3 | 40 | 361 | 4526 | 10.9 s | 12.4 s | 0.00% | 0.00% | over ref |
| company.360:tab.tasks | read | 3 | 21 | 289 | 10.2 s | 11.2 s | 11.5 s | 0.00% | 0.00% | over ref |
| person.360:tab.customer_accounts | read | 3 | 18 | 264 | 2997 | 9376 | 11.0 s | 0.00% | 0.00% | over ref |
| heavy.calendar.month:page | heavy | 3 | 80 | 796 | 10.4 s | 15.7 s | 16.2 s | 2.50% | 0.00% | – |
| person.360:timeline.page | read | 3 | 13 | 716 | 9597 | 13.7 s | 14.7 s | 7.69% | 0.00% | over ref |
| write.person.create:create | write | 3 | 17 | 626 | 22.0 s | 23.0 s | 23.3 s | 5.88% | 0.00% | – |
| write.person.create:address | write | 3 | 16 | 653 | 16.1 s | 16.1 s | 16.1 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | 3 | 8 | 12.6 s | 19.5 s | 20.1 s | 20.2 s | 0.00% | 0.00% | – |
| search.list:noHit | read | 3 | 1 | 7476 | 7476 | 7476 | 7476 | 0.00% | 0.00% | over ref |
| write.tag.assign:assign | write | 3 | 8 | 7097 | 16.6 s | 18.9 s | 19.5 s | 0.00% | 0.00% | – |
| search.list:unique | read | 3 | 3 | 2066 | 7892 | 8410 | 8539 | 0.00% | 0.00% | over ref |
| heavy.encrypted.sort:companies.name | heavy | 3 | 5 | 4355 | 16.1 s | 16.6 s | 16.7 s | 20.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | 3 | 8 | 11.1 s | 15.5 s | 15.7 s | 15.7 s | 0.00% | 0.00% | – |
| search.global:query | read | 3 | 11 | 2361 | 11.2 s | 11.8 s | 11.9 s | 0.00% | 0.00% | over ref |
| search.list:prefix | read | 3 | 1 | 11.6 s | 11.6 s | 11.6 s | 11.6 s | 0.00% | 0.00% | over ref |
| write.task.complete:tasks | write | 3 | 3 | 1452 | 3333 | 3501 | 3542 | 0.00% | 0.00% | – |
| write.task.complete:create | write | 3 | 3 | 2634 | 7210 | 7617 | 7719 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | 3 | 3 | 564 | 5954 | 6433 | 6553 | 0.00% | 0.00% | – |
| search.list:common | read | 3 | 2 | 12.6 s | 13.4 s | 13.5 s | 13.5 s | 0.00% | 0.00% | over ref |

## 4. Journeys and Web Vitals

| Journey | Count | p50 ms | p95 ms | Max ms |
|---|---|---|---|---|
| company.360 | 156 | 1041 | 18.5 s | 27.1 s |
| person.360 | 366 | 863 | 20.1 s | 38.2 s |
| write.interaction | 152 | 575 | 13.3 s | 30.5 s |
| write.deal.create | 16 | 266 | 8709 | 13.5 s |
| deals.pipeline | 92 | 8457 | 32.2 s | 41.0 s |
| search.global | 17 | 2534 | 10.7 s | 11.9 s |
| people.list | 359 | 3702 | 19.8 s | 32.0 s |
| write.person.edit | 64 | 2550 | 25.8 s | 37.1 s |
| heavy.deals.map | 26 | 2324 | 13.2 s | 25.4 s |
| deals.list | 55 | 5279 | 27.1 s | 39.1 s |
| companies.list | 145 | 3702 | 19.0 s | 30.3 s |
| heavy.bulk.owner | 22 | 401 | 8636 | 8873 |
| heavy.encrypted.sort | 54 | 10.4 s | 16.5 s | 20.3 s |
| heavy.deals.summary | 51 | 2521 | 18.7 s | 27.1 s |
| write.deal.comment | 21 | 1718 | 16.9 s | 18.9 s |
| write.tag.assign | 18 | 316 | 12.4 s | 19.5 s |
| dashboard | 49 | 808 | 12.0 s | 18.3 s |
| write.deal.stage | 58 | 3577 | 18.3 s | 33.5 s |
| write.task.complete | 15 | 497 | 12.8 s | 17.8 s |
| write.person.create | 38 | 470 | 27.7 s | 37.8 s |
| heavy.calendar.month | 27 | 2974 | 23.9 s | 42.7 s |
| search.list | 16 | 2313 | 14.2 s | 16.4 s |

Reference: LCP < 2500 ms, INP < 200 ms, CLS < 0.1.

_No data._

## 5. Resources by window

| Metric | Series | Window | Avg | Peak |
|---|---|---|---|---|
| CPU cores | app | run | 0.59 | 1.16 |
| CPU cores | app | step 1 | 0.36 | 0.71 |
| CPU cores | app | step 2 | 0.55 | 0.81 |
| CPU cores | app | step 3 | 0.94 | 1.16 |
| CPU cores | meilisearch | run | 0.15 | 0.58 |
| CPU cores | meilisearch | step 1 | 0.07 | 0.23 |
| CPU cores | meilisearch | step 2 | 0.15 | 0.45 |
| CPU cores | meilisearch | step 3 | 0.25 | 0.58 |
| CPU cores | monitoring (sum) | run | 0.10 | 0.19 |
| CPU cores | monitoring (sum) | step 1 | 0.10 | 0.14 |
| CPU cores | monitoring (sum) | step 2 | 0.09 | 0.14 |
| CPU cores | monitoring (sum) | step 3 | 0.10 | 0.13 |
| CPU cores | postgres | run | 0.36 | 0.98 |
| CPU cores | postgres | step 1 | 0.19 | 0.37 |
| CPU cores | postgres | step 2 | 0.37 | 0.59 |
| CPU cores | postgres | step 3 | 0.56 | 0.98 |
| CPU cores | redis | run | 0.01 | 0.03 |
| CPU cores | redis | step 1 | 0.01 | 0.02 |
| CPU cores | redis | step 2 | 0.01 | 0.02 |
| CPU cores | redis | step 3 | 0.02 | 0.03 |
| CPU cores | tls | run | 0.01 | 0.03 |
| CPU cores | tls | step 1 | 0.01 | 0.01 |
| CPU cores | tls | step 2 | 0.01 | 0.02 |
| CPU cores | tls | step 3 | 0.02 | 0.03 |
| CPU cores | worker | run | 0.11 | 0.58 |
| CPU cores | worker | step 1 | 0.06 | 0.29 |
| CPU cores | worker | step 2 | 0.12 | 0.52 |
| CPU cores | worker | step 3 | 0.15 | 0.46 |
| Working set | app | run | 1.7 GiB | 2.7 GiB |
| Working set | app | step 1 | 1.3 GiB | 1.5 GiB |
| Working set | app | step 2 | 2.0 GiB | 2.6 GiB |
| Working set | app | step 3 | 1.7 GiB | 2.7 GiB |
| Working set | meilisearch | run | 1.3 GiB | 1.5 GiB |
| Working set | meilisearch | step 1 | 1.2 GiB | 1.2 GiB |
| Working set | meilisearch | step 2 | 1.3 GiB | 1.4 GiB |
| Working set | meilisearch | step 3 | 1.4 GiB | 1.5 GiB |
| Working set | monitoring (sum) | run | 1.1 GiB | 1.1 GiB |
| Working set | monitoring (sum) | step 1 | 1.1 GiB | 1.1 GiB |
| Working set | monitoring (sum) | step 2 | 1.1 GiB | 1.1 GiB |
| Working set | monitoring (sum) | step 3 | 1.1 GiB | 1.1 GiB |
| Working set | postgres | run | 2.3 GiB | 2.5 GiB |
| Working set | postgres | step 1 | 2.3 GiB | 2.4 GiB |
| Working set | postgres | step 2 | 2.3 GiB | 2.5 GiB |
| Working set | postgres | step 3 | 2.3 GiB | 2.5 GiB |
| Working set | redis | run | 22.1 MiB | 33.0 MiB |
| Working set | redis | step 1 | 17.4 MiB | 21.6 MiB |
| Working set | redis | step 2 | 22.4 MiB | 25.6 MiB |
| Working set | redis | step 3 | 29.4 MiB | 33.0 MiB |
| Working set | scheduler | run | 1.4 MiB | 1.4 MiB |
| Working set | scheduler | step 1 | 1.4 MiB | 1.4 MiB |
| Working set | tls | run | 39.4 MiB | 50.3 MiB |
| Working set | tls | step 1 | 36.0 MiB | 40.0 MiB |
| Working set | tls | step 2 | 38.2 MiB | 42.8 MiB |
| Working set | tls | step 3 | 45.6 MiB | 50.3 MiB |
| Working set | worker | run | 552.7 MiB | 1.5 GiB |
| Working set | worker | step 1 | 503.8 MiB | 619.2 MiB |
| Working set | worker | step 2 | 533.1 MiB | 725.3 MiB |
| Working set | worker | step 3 | 513.0 MiB | 736.2 MiB |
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
| DB pool wait p95 | om-app | run | 197 ms | 569 ms |
| DB pool wait p95 | om-app | step 1 | 83.1 ms | 209 ms |
| DB pool wait p95 | om-app | step 2 | 226 ms | 450 ms |
| DB pool wait p95 | om-app | step 3 | 290 ms | 569 ms |
| DB pool wait p95 | om-worker | run | 3.7 ms | 12.2 ms |
| DB pool wait p95 | om-worker | step 1 | 5.6 ms | 12.2 ms |
| DB pool wait p95 | om-worker | step 2 | 4.2 ms | 7.6 ms |
| DB pool wait p95 | om-worker | step 3 | 1.0 ms | 1.0 ms |
| Event loop utilization | om-app | run | 47.4% | 100.0% |
| Event loop utilization | om-app | step 1 | 27.1% | 62.8% |
| Event loop utilization | om-app | step 2 | 45.7% | 97.8% |
| Event loop utilization | om-app | step 3 | 78.4% | 100.0% |
| Event loop utilization | om-worker | run | 5.5% | 61.2% |
| Event loop utilization | om-worker | step 1 | 3.6% | 35.2% |
| Event loop utilization | om-worker | step 2 | 11.3% | 61.2% |
| Event loop utilization | om-worker | step 3 | 2.2% | 4.1% |
| Event loop delay p99 | om-app | run | 51.9 ms | 104 ms |
| Event loop delay p99 | om-app | step 1 | 42.0 ms | 87.1 ms |
| Event loop delay p99 | om-app | step 2 | 48.9 ms | 82.9 ms |
| Event loop delay p99 | om-app | step 3 | 67.5 ms | 104 ms |
| Event loop delay p99 | om-worker | run | 21.3 ms | 23.2 ms |
| Event loop delay p99 | om-worker | step 1 | 21.3 ms | 22.9 ms |
| Event loop delay p99 | om-worker | step 2 | 21.4 ms | 23.2 ms |
| Event loop delay p99 | om-worker | step 3 | 21.1 ms | 21.7 ms |
| V8 heap used | om-app | run | 1.1 GiB | 1.6 GiB |
| V8 heap used | om-app | step 1 | 1.1 GiB | 1.5 GiB |
| V8 heap used | om-app | step 2 | 1.1 GiB | 1.6 GiB |
| V8 heap used | om-app | step 3 | 945.8 MiB | 1.2 GiB |
| V8 heap used | om-worker | run | 334.2 MiB | 550.3 MiB |
| V8 heap used | om-worker | step 1 | 384.7 MiB | 550.3 MiB |
| V8 heap used | om-worker | step 2 | 307.6 MiB | 499.5 MiB |
| V8 heap used | om-worker | step 3 | 274.4 MiB | 308.8 MiB |
| BullMQ waiting | total | run | 1 | 1 |
| BullMQ waiting | total | step 3 | 1 | 1 |
| BullMQ active | total | run | 1.5 | 2 |
| BullMQ active | total | step 1 | 2 | 2 |
| BullMQ active | total | step 2 | 1.5 | 2 |
| BullMQ active | total | step 3 | 1.5 | 2 |
| Redis memory | total | run | 14.0 MiB | 24.5 MiB |
| Redis memory | total | step 1 | 9.2 MiB | 10.7 MiB |
| Redis memory | total | step 2 | 13.9 MiB | 17.4 MiB |
| Redis memory | total | step 3 | 21.5 MiB | 24.5 MiB |
| Postgres backends | total | run | 19.5 | 30 |
| Postgres backends | total | step 1 | 15.2 | 27 |
| Postgres backends | total | step 2 | 20.5 | 29 |
| Postgres backends | total | step 3 | 24.4 | 30 |
| Postgres cache hit | total | run | 98.6% | 100.0% |
| Postgres cache hit | total | step 1 | 99.3% | 100.0% |
| Postgres cache hit | total | step 2 | 99.4% | 99.9% |
| Postgres cache hit | total | step 3 | 99.4% | 99.9% |
| Disk busy | total | run | 3.2% | 18.1% |
| Disk busy | total | step 1 | 1.9% | 8.0% |
| Disk busy | total | step 2 | 3.3% | 17.7% |
| Disk busy | total | step 3 | 4.2% | 18.1% |
| CPU steal | total | run | 0.0% | 0.0% |
| CPU steal | total | step 1 | 0.0% | 0.0% |
| CPU steal | total | step 2 | 0.0% | 0.0% |
| CPU steal | total | step 3 | 0.0% | 0.0% |
| Server-side p95 (Caddy) | total | run | 4588 ms | 10.0 s ms |
| Server-side p95 (Caddy) | total | step 1 | 2158 ms | 10.0 s ms |
| Server-side p95 (Caddy) | total | step 2 | 4385 ms | 10.0 s ms |
| Server-side p95 (Caddy) | total | step 3 | 7929 ms | 10.0 s ms |

## 6. Database

- Cache hit ratio: 99.06%; temp files: 0 (0 B); deadlocks: 0; lock waits logged: 0; slow statements (> 500 ms) logged: 26
- Connections at capture: active=1 (max_connections 100)

### Top statements by total time

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| 7783702588199545481 | 241 | 36.3 s | 151 | 723 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -4256603657432147342 | 203 | 27.2 s | 134 | 22 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -5380052300774415267 | 117 | 19.5 s | 166 | 11817 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -7650150044181167314 | 136 | 16.8 s | 123 | 4197183 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |
| -4963962845502370987 | 219 | 16.6 s | 75.7 | 3630422 | – | `select "deal_id", max("transitioned_at") as "last_transition" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "dele` |
| -6809823859587492790 | 219 | 15.9 s | 72.5 | 10901151 | – | `select distinct "deal_id" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "deleted_at" is null` |
| -7847573425669466750 | 93 | 13.4 s | 144 | 25 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| 3606374309584832073 | 723 | 12.6 s | 17.5 | 723 | – | `select count(*) as "count" from (select $6 as "one" from "customer_deals" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."deleted_a` |
| 5508349174260405501 | 723 | 11.8 s | 16.4 | 150 | – | `select "b"."id" as "id", "b"."title" as "title", "b"."description" as "description", "b"."status" as "status", "b"."pipeline_stage" as "pipeline_stage", "b"."pi` |
| -6415956729649620497 | 2404 | 10.1 s | 4.2 | 2404 | – | `select count(*) as "count" from "entity_indexes" as "ei" where "ei"."entity_type" = $1 and "ei"."tenant_id" = $2 and "ei"."deleted_at" is null` |

### Top statements by mean time (calls >= 5)

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -6917138016680690405 | 11 | 8867 | 806 | 825290 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| -7583346701877529958 | 14 | 6052 | 432 | 1050286 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."primary_email" as "primary_email" from "customer_entit` |
| -7870091678122996124 | 6 | 1935 | 322 | 20 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -285006527626508308 | 18 | 3264 | 181 | 895983 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."title" as "title" from "customer_deals" as "b" left jo` |
| -7970376996663189024 | 14 | 2533 | 181 | 14 | – | `select count(*) as "count" from "customer_interactions" as "b" where "b"."tenant_id" = $1 and "b"."deleted_at" is null` |
| -5380052300774415267 | 117 | 19.5 s | 166 | 11817 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -8872604358792476864 | 31 | 5136 | 166 | 3131 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| 8501156193404054013 | 7 | 1108 | 158 | 3 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4) and "organization_id" = $5 and "tenant_id" = $6 and "dele` |
| 7783702588199545481 | 241 | 36.3 s | 151 | 723 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -7847573425669466750 | 93 | 13.4 s | 144 | 25 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |

### Plans

<details><summary>auto_explain 6485 ms at 2026-12-01 23:42:58.163 UTC</summary>

```
	Query Text: select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity_type" in ($3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307) or ("search_tokens"."entity_type" not in ($308, $309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633, $634, $635, $636, $637, $638) and exists (select 1 from "custom_entities_storage" as om_search_source where om_search_source.entity_type = "search_tokens"."entity_type" and om_search_source.entity_id = ("search_tokens"."entity_id")::text and om_search_source.tenant_id = $639 and om_search_source.organization_id is not distinct from "search_tokens"."organization_id"))) and "tenant_id" = $640 and "entity_type" not in ($641, $642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654, $655, $656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666) and "organization_id" in ($667) and "entity_type" in ($668, $669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719, $720) group by "entity_type", "entity_id", "organization_id" having count(distinct token_hash) >= $721 order by count(distinct token_hash) desc limit $722
	Limit  (cost=22063.18..22063.21 rows=10 width=99) (actual time=6485.397..6485.402 rows=10 loops=1)
	  Buffers: shared hit=18422 read=52975 dirtied=3 written=2952
	  I/O Timings: shared read=6165.505 write=20.317
	  ->  Sort  (cost=22063.18..22067.94 rows=1902 width=99) (actual time=6485.395..6485.398 rows=10 loops=1)
	        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
	        Sort Method: top-N heapsort  Memory: 26kB
	        Buffers: shared hit=18422 read=52975 dirtied=3 written=2952
	        I/O Timings: shared read=6165.505 write=20.317
	        ->  GroupAggregate  (cost=21879.00..22022.08 rows=1902 width=99) (actual time=6461.523..6482.466 rows=24196 loops=1)
	              Group Key: search_tokens.entity_type, search_tokens.entity_id
	              Filter: (count(DISTINCT search_tokens.token_hash) >= '1'::bigint)
	              Buffers: shared hit=18419 read=52975 dirtied=3 written=2952
	              I/O Timings: shared read=6165.505 write=20.317
	              ->  Sort  (cost=21879.00..21893.35 rows=5740 width=148) (actual time=6461.502..6467.060 rows=75083 loops=1)
	                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
	                    Sort Method: quicksort  Memory: 15215kB
	                    Buffers: shared hit=18419 read=52975 dirtied=3 written=2952
	                    I/O Timings: shared read=6165.505 write=20.317
	                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=2.35..21520.63 rows=5740 width=148) (actual time=0.623..6361.679 rows=75083 loops=1)
	                          Index Cond: ((tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (token_hash = ANY ('{6c1ff09db3a73dc4a854f695d20d174a848d55f2d743bab2ee1f8fc75be454f3,3921f27b71c63787339bfe869833d9c216698a7faa9984c12860415d295f5184}'::text[])))
	                          Filter: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (entity_type <> ALL ('{auth:app_initialization,auth:password_reset,auth:session,auth:user_role,catalog:catalog_service,catalog:catalog_service_media,catalog:catalog_service_work_requirement,communication_channels:system_email_delivery,customer_accounts:customer_user_email_verification,customer_accounts:customer_user_password_reset,customer_accounts:customer_user_role,customer_accounts:customer_user_session,customers:customer_deal_company_link,customers:customer_deal_person_link,directory:tenant,example:example_item,forms:form_access_audit,forms:form_attachment,forms:form_submission_actor,forms:form_submission_revision,forms:forms_encryption_key,messages:message_access_token,messages:message_object,messages:message_recipient,sales_invoices_gl_posting:sales_invoice_gl_posting,sales_invoices_gl_posting:sales_invoice_line_revenue_account}'::text[])) AND (entity_type = ANY ('{customers:customer_person_profile,customers:customer_company_profile,customers:customer_comment,customers:customer_deal,custome
…(truncated)
```
</details>

<details><summary>auto_explain 5383 ms at 2026-12-01 23:51:35.989 UTC</summary>

```
	Query Text: select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entities" as "b" left join "entity_indexes" as "ei" on "ei"."entity_type" = $1 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $2 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where "b"."organization_id" in ($3) and "b"."tenant_id" = $4 and "b"."deleted_at" is null and "b"."kind" = $5
	Hash Left Join  (cost=48356.47..57281.62 rows=67444 width=115) (actual time=183.106..322.808 rows=75030 loops=1)
	  Hash Cond: ((person_profile.id)::text = ei_person_profile.entity_id)
	  Buffers: shared hit=47550
	  ->  Hash Left Join  (cost=8621.80..16964.54 rows=67444 width=131) (actual time=72.624..163.469 rows=75030 loops=1)
	        Hash Cond: ((b.id)::text = ei.entity_id)
	        Buffers: shared hit=13952
	        ->  Hash Right Join  (cost=8618.94..16540.12 rows=67444 width=131) (actual time=71.687..148.004 rows=75030 loops=1)
	              Hash Cond: (person_profile.entity_id = b.id)
	              Buffers: shared hit=13778
	              ->  Seq Scan on customer_people person_profile  (cost=0.00..7704.48 rows=82548 width=32) (actual time=0.015..13.557 rows=82530 loops=1)
	                    Buffers: shared hit=6879
	              ->  Hash  (cost=7775.89..7775.89 rows=67444 width=115) (actual time=64.999..65.001 rows=75030 loops=1)
	                    Buckets: 131072  Batches: 1  Memory Usage: 11731kB
	                    Buffers: shared hit=6899
	                    ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..7775.89 rows=67444 width=115) (actual time=0.017..44.398 rows=75030 loops=1)
	                          Index Cond: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (kind = 'person'::text))
	                          Filter: (deleted_at IS NULL)
	                          Buffers: shared hit=6899
	        ->  Hash  (cost=2.73..2.73 rows=11 width=69) (actual time=0.923..0.924 rows=136 loops=1)
	              Buckets: 1024  Batches: 1  Memory Usage: 22kB
	              Buffers: shared hit=174
	              ->  Index Only Scan using entity_indexes_customer_entity_doc_idx on entity_indexes ei  (cost=0.28..2.73 rows=11 width=69) (actual time=0.076..0.884 rows=136 loops=1)
	                    Index Cond: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	                    Heap Fetches: 136
	                    Buffers: shared hit=174
	  ->  Hash  (cost=38893.53..38893.53 rows=67291 width=69) (actual time=110.040..110.041 rows=75029 loops=1)
	        Buckets: 131072  Batches: 1  Memory Usage: 8425kB
	        Buffers: shared hit=33598
	        ->  Index Only Scan using entity_indexes_customer_person_profile_doc_idx on entity_indexes ei_person_profile  (cost=0.54..38893.53 rows=67291 width=69) (actual time=0.013..88.215 rows=75029 loops=1)
	              Index Cond: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	              Heap Fetches: 575
	              Buffers: shared hit=33598
```
</details>

<details><summary>auto_explain 4341 ms at 2026-12-01 23:34:56.139 UTC</summary>

```
	Query Text: select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2, $3) and ("search_tokens"."entity_type" in ($4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307, $308) or ("search_tokens"."entity_type" not in ($309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633, $634, $635, $636, $637, $638, $639) and exists (select 1 from "custom_entities_storage" as om_search_source where om_search_source.entity_type = "search_tokens"."entity_type" and om_search_source.entity_id = ("search_tokens"."entity_id")::text and om_search_source.tenant_id = $640 and om_search_source.organization_id is not distinct from "search_tokens"."organization_id"))) and "tenant_id" = $641 and "entity_type" not in ($642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654, $655, $656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666, $667) and "organization_id" in ($668) and "entity_type" in ($669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719, $720, $721, $722, $723, $724, $725, $726, $727, $728, $729, $730, $731, $732) group by "entity_type", "entity_id", "organization_id" having count(distinct token_hash) >= $733 order by count(distinct token_hash) desc limit $734
	Limit  (cost=33092.54..33092.56 rows=10 width=99) (actual time=4340.777..4340.782 rows=10 loops=1)
	  Buffers: shared hit=8931 read=37395 dirtied=5
	  I/O Timings: shared read=4169.103
	  ->  Sort  (cost=33092.54..33099.65 rows=2846 width=99) (actual time=4340.775..4340.777 rows=10 loops=1)
	        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
	        Sort Method: top-N heapsort  Memory: 26kB
	        Buffers: shared hit=8931 read=37395 dirtied=5
	        I/O Timings: shared read=4169.103
	        ->  GroupAggregate  (cost=32816.68..33031.04 rows=2846 width=99) (actual time=4328.779..4340.606 rows=1248 loops=1)
	              Group Key: search_tokens.entity_type, search_tokens.entity_id
	              Filter: (count(DISTINCT search_tokens.token_hash) >= '2'::bigint)
	              Rows Removed by Filter: 9949
	              Buffers: shared hit=8928 read=37395 dirtied=5
	              I/O Timings: shared read=4169.103
	              ->  Sort  (cost=32816.68..32838.21 rows=8612 width=148) (actual time=4328.753..4332.033 rows=54129 loops=1)
	                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
	                    Sort Method: quicksort  Memory: 10349kB
	                    Buffers: shared hit=8928 read=37395 dirtied=5
	                    I/O Timings: shared read=4169.103
	                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=2.38..32253.79 rows=8612 width=148) (actual time=0.477..4269.016 rows=54129 loops=1)
	                          Index Cond: ((tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (token_hash = ANY ('{663fe9d615bd268ecf2d5d99cbd5ba382f828f5ffebd1acad62642ea4b60e5eb,0d45f5fd462b8c70bffb10021ac1bcff3f58f29b1faf7568595095427d42812c,c4bc5921686b0edcfd0e44082ef908cee0f10feee8dc72b6e3f3038b91dfef1a}'::text[])))
	                          Filter: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (entity_type <> ALL ('{auth:app_initialization,auth:password_reset,auth:session,auth:user_role,catalog:catalog_service,catalog:catalog_service_media,catalog:catalog_service_work_requirement,communication_channels:system_email_delivery,customer_accounts:customer_user_email_verification,customer_accounts:customer_user_password_reset,customer_accounts:customer_user_role,customer_accounts:customer_user_session,customers:customer_deal_company_link,customers:customer_deal_person_link,directory:tenant,example:example_item,forms:form_access_audit,forms:form_attachment,forms:form_submission_actor,forms:form_submission_revision,forms:forms_encryption_key,messages:message_access_token,messages:message_object,messages:message_recipient,sales_invoices_gl_posting:sales_invoice_gl_posting,sales_invoices_gl_posting:sales_invoice_line_revenue_account}'::text[])) AND (entity_type = ANY ('{customers:customer_person_profile,customers:customer_co
…(truncated)
```
</details>

<details><summary>generic plan for queryid 7783702588199545481</summary>

```
Finalize GroupAggregate  (cost=31281.04..31281.34 rows=3 width=24)
  Group Key: deal_id
  ->  Gather Merge  (cost=31281.04..31281.30 rows=2 width=24)
        Workers Planned: 1
        ->  Partial GroupAggregate  (cost=30281.03..30281.06 rows=2 width=24)
              Group Key: deal_id
              ->  Sort  (cost=30281.03..30281.03 rows=2 width=16)
                    Sort Key: deal_id
                    ->  Parallel Index Scan using customer_interactions_type_idx on customer_interactions  (cost=0.43..30281.02 rows=2 width=16)
                          Index Cond: ((tenant_id = $22) AND (organization_id = $21))
                          Filter: ((deleted_at IS NULL) AND (status <> ALL (ARRAY[$23, $24, $25])) AND (deal_id = ANY (ARRAY[$1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20])))
```
</details>

<details><summary>generic plan for queryid -4256603657432147342</summary>

```
GroupAggregate  (cost=0.43..29507.65 rows=1 width=24)
  ->  Index Scan using customer_interactions_type_idx on customer_interactions  (cost=0.43..29507.63 rows=1 width=16)
        Index Cond: ((tenant_id = $3) AND (organization_id = $2))
        Filter: ((deleted_at IS NULL) AND (deal_id = $1) AND (status <> ALL (ARRAY[$4, $5, $6])))
```
</details>

<details><summary>generic plan for queryid -7650150044181167314</summary>

```
HashAggregate  (cost=11195.78..11232.70 rows=3692 width=16)
  Group Key: link.deal_id
  ->  Gather  (cost=1000.29..11186.55 rows=3692 width=16)
        Workers Planned: 2
        ->  Parallel Append  (cost=0.29..9817.35 rows=1539 width=16)
              ->  Nested Loop  (cost=0.29..4922.35 rows=850 width=16)
                    ->  Parallel Seq Scan on customer_addresses address  (cost=0.00..4280.57 rows=879 width=16)
                          Filter: ((latitude IS NOT NULL) AND (longitude IS NOT NULL) AND (tenant_id = $1) AND (organization_id = $2))
                    ->  Index Scan using customer_deal_companies_company_idx on customer_deal_companies link  (cost=0.29..0.70 rows=3 width=32)
                          Index Cond: (company_entity_id = address.entity_id)
              ->  Nested Loop  (cost=0.29..4887.30 rows=689 width=16)
                    ->  Parallel Seq Scan on customer_addresses address_1  (cost=0.00..4280.57 rows=879 width=16)
                          Filter: ((latitude IS NOT NULL) AND (longitude IS NOT NULL) AND (tenant_id = $3) AND (organization_id = $4))
                    ->  Index Scan using customer_deal_people_person_idx on customer_deal_people link_1  (cost=0.29..0.68 rows=1 width=32)
                          Index Cond: (person_entity_id = address_1.entity_id)
```
</details>

### Lock waits

_No data._

## 7. Findings

Tier M, one run (`main-step`), same build as the `main-r1` and `main-r2` baselines: `e485d91c7a` (performance branch, `main` at `f7e65e5fe1`, and the head `56f4455b9d` of [#11434](https://github.com/open-mercato/open-mercato/pull/11434), which was not merged). "Mechanism" marked *inferred* is not proven by a profile or an experiment. No issues were filed from this run.

### 1. P1: the app saturates at about 25 virtual users, and the run aborted in the third step

- **Evidence:**
  - Saturation rule hit at step 2 (profile target 25 VUs, 30 measured): read p95 1,658 ms against 583 ms at step 1 (2.8 times; the rule is 2 times). Throughput grew from 4.5 to 10.4 to 16.9 requests per second.
  - Step 3 (profile target 50 VUs) was cut short by the safety rule (k6 exit code 108): the error rate was 23.7% over 2 minutes at 38 min 21 s, with 42 VUs running. The 100 and 200 VU steps were not reached.
  - Over the three steps: 22,528 requests, 0.92% errors (0.06%, 0.32%, 1.56% per step, the last one before the abort), 0.01% optimistic-lock conflicts. Error status codes were not analyzed.
  - After the run the app and worker containers had 0 restarts and no out-of-memory kill; the app reported healthy.
- **Mechanism (inferred):** the single app process is the limit. App event loop utilization averaged 27.1% / 45.7% / 78.4% over the three steps with peaks of 62.8% / 97.8% / 100%, while the app used only 0.36 / 0.55 / 0.94 cores on average (peak 1.16) of 8 vCPUs. Postgres peaked at 0.98 cores and CPU steal was 0%. This matches one Node process serving all requests, as shipped; it was not confirmed by a profile.

### 2. P2: latency of ordinary pages degrades before errors appear

| p50 / p95 | Step 1 | Step 2 | Step 3 |
|---|---|---|---|
| `people.list:list` | 293 ms / 1.0 s | 297 ms / 4.1 s | 1.6 s / 14.2 s |
| `person.360:detail` | 269 ms / 501 ms | 290 ms / 2.6 s | 1.5 s / 12.2 s |
| `dashboard:layout` | 269 ms / 306 ms | 200 ms / 1.1 s | 1.3 s / 5.6 s |
| `heavy.deals.summary:summary` | 947 ms / 9.1 s | 1.1 s / 11.7 s | 7.6 s / 23.5 s |
| `heavy.deals.map:page` | 1.0 s / 3.2 s | 1.0 s / 5.0 s | 1.1 s / 12.1 s (4.0% errors) |
| `heavy.calendar.month:page` | 481 ms / 588 ms | 543 ms / 4.9 s | 796 ms / 10.4 s (2.5% errors) |

Writes were slowest in step 3: `write.person.edit:update` p95 22.6 s with 6.2% errors, `write.person.create:create` p95 22.0 s with 5.9% errors. Per-tag sample counts are small (1 to 371 per step), so single values such as the 7.5 s no-match search in step 3 (1 sample) are not reliable.

### 3. P2: the encrypted sorts stay at 10 to 12 s at every load level

`heavy.encrypted.sort:people.name` p50 12.5 s / 10.3 s / 11.1 s over steps 1 to 3 (2, 1 and 8 samples). It does not get worse under load, which agrees with it being a fixed per-request cost (finding 3 of the baselines).

### Run validity

- One run only; there is no repeat to compare against. The saturation step comes from three data points.
- The knee used for the later phases is the figure in this report, 30 VUs.
- "Network was noisy": RTT p95 before / after was 85.5 / 75.1 ms. Generator: laptop on Wi-Fi through a VPN exit node, a deviation from the README. Laptop CPU was not monitored; k6 reported 0 dropped iterations.

## 8. Limitations of this run

- Protocol VUs do not hold SSE connections (core k6 has no EventSource); only browser VUs do, so SSE fan-out is under-represented.
- App runtime metrics (pool, event loop, heap) are exported by the OTLP metric reader every 60 s (the telemetry package builds the reader without an interval), so short spikes are averaged. The pool gauges are point samples at export time and can read 0 while the pool is saturated in between; use `DB pool wait p95`, `Postgres backends` and app `timeout exceeded when trying to connect` errors for pool saturation.
- Seeded records have no action_logs history; the changelog tab is sparse for them.
- The generator reaches the SUT over the internet (RTT p50 75.22 ms before the run): every k6 sample includes that path and its jitter. Runs are comparable only from the same generator location and connection.
