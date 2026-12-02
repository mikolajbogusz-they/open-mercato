# Perf report: 2026-12-02-M-stress-main-stress

## 1. Environment

| Item | Value |
|---|---|
| Run | 2026-12-02-M-stress-main-stress |
| Scenario / profile | stress / stress |
| Tier / dataset | M (anchor 2026-12-01, age 1 d, snapshot M-47fc68d2-202612011313) |
| Git SHA | e485d91c7ae7e07c7c9b691e1c00d30acb790918 |
| Image | sha256:64cf172388b7df29745ff8013bbe6b88601b8744474c55d7d0ede324b131a208 |
| Migration head | 37868d0c05f7dd75 (latest Migration20261127212933_customers) |
| Env hash | 11266ab24421085f218aa3c8be05c237821987e0c195a38460881ca1735641a2 |
| Notable overrides | OM_INIT_SUPERADMIN_EMAIL=superadmin@perf.local, TENANT_DATA_ENCRYPTION=true, ENABLE_CRUD_API_CACHE=true, NODE_ENV=production, RATE_LIMIT_LOGIN_IP_POINTS=10000, TELEMETRY_SAMPLING_RATIO=0.01, DB_POOL_MAX=20, DB_POOL_MIN=2, NODE_OPTIONS=--max-old-space-size=4096, WORKER_DB_POOL_MAX=8, WORKER_NODE_OPTIONS=--max-old-space-size=2048, REDIS_MAXMEMORY=1gb, PG_MAX_CONNECTIONS=100, PG_SHARED_BUFFERS=2GB, PG_EFFECTIVE_CACHE_SIZE=6GB, PG_WORK_MEM=32MB, PG_MAINTENANCE_WORK_MEM=512MB |
| Hardware | vps-8c16g nproc=8 memBytes=16361058304 disk_sda=ssd kernel=Linux 7.0.0-44-generic dockerCpus=8 dockerMemBytes=16361058304 |
| Generator | laptop-kris-home-wifi-tsexit, RTT p50 73.61 ms / p95 77.36 ms before the run, p50 74.29 ms / p95 179.01 ms after |
| k6 | k6 v1.8.2 (commit/682f083071, go1.26.4, linux/arm64) |
| Window | 2026-12-02T00:40:40.091Z → 2026-12-02T00:46:34.502Z |
| Modules | 77 static (10 env-gated not counted) |

## 2. Summary

> k6 exited with code 108.

- Saturation point: step 1 (46 VUs): error rate 6.01% > 1.00%
- Worst endpoints by p95: `heavy.deals.summary:summary` 27.2 s, `company.360:detail` 22.0 s, `write.interaction:create` 21.5 s
- Error budget: 2331 requests, 6.01% errors, 0.00% optimistic-lock conflicts
- Server-side p95 at the proxy (Caddy, excludes the generator network): run 3838 ms avg / 10.0 s ms peak; step 1 6710 ms avg / 10.0 s ms peak
- Generator is remote (RTT p50 73.61 ms): k6 latencies include the network path; compare rounds on the server-side p95 above.
- **Network was noisy:** RTT p95 77.36 ms before the run; RTT p95 179.01 ms after the run; RTT p95 doubled during the run (77.36 → 179.01 ms). Treat k6 latencies of this run as unreliable; re-run if the server-side p95 does not explain the result.
- Previous comparable run: none

## 3. Latency per tag

Reference lines (non-failing): read p95 < 500 ms, errors < 1.00%. Warmup excluded. Source: k6 CSV output.

### Load steps

| Step | VUs | Requests | Req/s | Read p95 ms | Errors | Started |
|---|---|---|---|---|---|---|
| 1 | 46 | 2331 | 11.4 | 10.7 s | 6.01% | 2026-12-02T00:43:40.000Z |

### All measured steps

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | read | all | 16 | 294 | 5148 | 6226 | 6496 | 0.00% | 0.00% | over ref |
| companies.list:definitions | read | all | 16 | 252 | 5975 | 7245 | 7562 | 0.00% | 0.00% | over ref |
| companies.list:dictionary.lifecycle-stages | read | all | 16 | 278 | 5592 | 7703 | 8231 | 0.00% | 0.00% | over ref |
| companies.list:dictionary.sources | read | all | 16 | 259 | 6383 | 7886 | 8261 | 0.00% | 0.00% | over ref |
| companies.list:dictionary.statuses | read | all | 16 | 283 | 6277 | 7610 | 7943 | 0.00% | 0.00% | over ref |
| companies.list:list | read | all | 32 | 2829 | 11.3 s | 11.7 s | 11.7 s | 3.13% | 0.00% | over ref |
| companies.list:perspectives | read | all | 16 | 323 | 5048 | 5927 | 6146 | 0.00% | 0.00% | over ref |
| company.360:counts | read | all | 14 | 399 | 3037 | 4269 | 4577 | 0.00% | 0.00% | over ref |
| company.360:detail | read | all | 16 | 1445 | 22.0 s | 22.0 s | 22.0 s | 18.75% | 0.00% | over ref |
| company.360:dictionary.lifecycle-stages | read | all | 16 | 464 | 10.3 s | 10.7 s | 10.8 s | 12.50% | 0.00% | over ref |
| company.360:dictionary.sources | read | all | 16 | 476 | 10.3 s | 10.7 s | 10.8 s | 12.50% | 0.00% | over ref |
| company.360:dictionary.statuses | read | all | 16 | 451 | 10.1 s | 10.3 s | 10.3 s | 18.75% | 0.00% | over ref |
| company.360:people | read | all | 15 | 521 | 10.2 s | 10.7 s | 10.9 s | 6.67% | 0.00% | over ref |
| company.360:planned | read | all | 15 | 421 | 6887 | 10.7 s | 11.7 s | 6.67% | 0.00% | over ref |
| company.360:roles | read | all | 15 | 441 | 3335 | 4377 | 4638 | 0.00% | 0.00% | over ref |
| company.360:tab.addresses | read | all | 4 | 278 | 3829 | 4311 | 4431 | 0.00% | 0.00% | over ref |
| company.360:tab.changelog | read | all | 4 | 377 | 677 | 712 | 721 | 0.00% | 0.00% | over ref |
| company.360:tab.customer_accounts | read | all | 1 | 126 | 126 | 126 | 126 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | all | 6 | 436 | 568 | 571 | 571 | 0.00% | 0.00% | over ref |
| company.360:tab.deals | read | all | 2 | 2693 | 4184 | 4316 | 4349 | 0.00% | 0.00% | over ref |
| company.360:tab.eudr | read | all | 1 | 413 | 413 | 413 | 413 | 0.00% | 0.00% | – |
| company.360:tab.files | read | all | 4 | 116 | 1007 | 1131 | 1162 | 0.00% | 0.00% | over ref |
| company.360:tab.warranty_claims | read | all | 4 | 889 | 3930 | 4309 | 4403 | 0.00% | 0.00% | over ref |
| company.360:timeline | read | all | 15 | 627 | 11.7 s | 11.7 s | 11.7 s | 13.33% | 0.00% | over ref |
| dashboard:layout | read | all | 6 | 438 | 1573 | 1785 | 1838 | 0.00% | 0.00% | over ref |
| dashboard:widget.customer-todos | read | all | 6 | 474 | 1553 | 1754 | 1805 | 0.00% | 0.00% | over ref |
| dashboard:widget.new-customers | read | all | 6 | 410 | 1308 | 1469 | 1510 | 0.00% | 0.00% | over ref |
| dashboard:widget.new-deals | read | all | 6 | 354 | 1126 | 1266 | 1301 | 0.00% | 0.00% | over ref |
| dashboard:widget.next-interactions | read | all | 6 | 307 | 1172 | 1347 | 1391 | 0.00% | 0.00% | over ref |
| deal.detail:comments | read | all | 9 | 552 | 9924 | 10.1 s | 10.2 s | 22.22% | 0.00% | over ref |
| deal.detail:companies | read | all | 9 | 449 | 9934 | 10.1 s | 10.2 s | 22.22% | 0.00% | over ref |
| deal.detail:detail | read | all | 10 | 2276 | 10.5 s | 10.5 s | 10.5 s | 40.00% | 0.00% | over ref |
| deal.detail:interactions | read | all | 6 | 177 | 507 | 537 | 545 | 0.00% | 0.00% | over ref |
| deal.detail:people | read | all | 9 | 471 | 10.7 s | 10.8 s | 10.8 s | 11.11% | 0.00% | over ref |
| deal.detail:planned | read | all | 10 | 1242 | 10.4 s | 10.4 s | 10.4 s | 40.00% | 0.00% | over ref |
| deals.list:definitions | read | all | 3 | 5439 | 9830 | 10.2 s | 10.3 s | 33.33% | 0.00% | over ref |
| deals.list:list | read | all | 5 | 10.7 s | 13.6 s | 13.7 s | 13.7 s | 40.00% | 0.00% | over ref |
| deals.list:perspectives | read | all | 3 | 5573 | 9670 | 10.0 s | 10.1 s | 33.33% | 0.00% | over ref |
| deals.list:pipelines | read | all | 3 | 5740 | 9959 | 10.3 s | 10.4 s | 33.33% | 0.00% | over ref |
| deals.list:summary | read | all | 3 | 8744 | 10.3 s | 10.4 s | 10.4 s | 33.33% | 0.00% | over ref |
| deals.pipeline:aggregate | read | all | 12 | 2061 | 10.8 s | 11.1 s | 11.1 s | 8.33% | 0.00% | over ref |
| deals.pipeline:companies | read | all | 12 | 5610 | 11.8 s | 12.8 s | 13.1 s | 16.67% | 0.00% | over ref |
| deals.pipeline:dictionary.currency | read | all | 12 | 1240 | 11.3 s | 12.0 s | 12.1 s | 8.33% | 0.00% | over ref |
| deals.pipeline:lane | read | all | 85 | 1933 | 10.7 s | 11.3 s | 11.3 s | 5.88% | 0.00% | over ref |
| deals.pipeline:pipelines | read | all | 12 | 2865 | 10.5 s | 10.8 s | 10.9 s | 8.33% | 0.00% | over ref |
| deals.pipeline:stages | read | all | 12 | 2338 | 10.8 s | 11.2 s | 11.2 s | 8.33% | 0.00% | over ref |
| heavy.bulk.owner:post.100 | heavy | all | 1 | 557 | 557 | 557 | 557 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | all | 12 | 501 | 11.4 s | 18.9 s | 20.8 s | 8.33% | 0.00% | – |
| heavy.deals.map:page | heavy | all | 15 | 2217 | 14.9 s | 21.0 s | 22.5 s | 0.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | all | 10 | 3382 | 7337 | 8107 | 8299 | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | all | 10 | 3495 | 7198 | 7835 | 7995 | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | all | 10 | 3760 | 27.2 s | 27.3 s | 27.3 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | all | 1 | 18.4 s | 18.4 s | 18.4 s | 18.4 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | all | 1 | 13.9 s | 13.9 s | 13.9 s | 13.9 s | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | all | 2 | 11.4 s | 12.1 s | 12.2 s | 12.2 s | 0.00% | 0.00% | – |
| login:features | auth | all | 35 | 637 | 9905 | 10.2 s | 10.2 s | 0.00% | 0.00% | – |
| login:login | auth | all | 41 | 954 | 6083 | 8807 | 9477 | 0.00% | 0.00% | – |
| people.list:assignable.staff | read | all | 34 | 1443 | 7969 | 10.7 s | 10.7 s | 5.88% | 0.00% | over ref |
| people.list:definitions | read | all | 34 | 1091 | 8565 | 13.0 s | 14.3 s | 0.00% | 0.00% | over ref |
| people.list:dictionary.lifecycle-stages | read | all | 33 | 1747 | 9102 | 11.1 s | 11.4 s | 3.03% | 0.00% | over ref |
| people.list:dictionary.sources | read | all | 34 | 1639 | 8948 | 10.9 s | 11.4 s | 5.88% | 0.00% | over ref |
| people.list:dictionary.statuses | read | all | 34 | 1415 | 8999 | 12.8 s | 13.9 s | 0.00% | 0.00% | over ref |
| people.list:list | read | all | 65 | 3031 | 14.4 s | 16.6 s | 18.1 s | 4.62% | 0.00% | over ref |
| people.list:perspectives | read | all | 34 | 1347 | 7831 | 10.6 s | 10.6 s | 5.88% | 0.00% | over ref |
| person.360:counts | read | all | 35 | 942 | 6401 | 7785 | 7834 | 0.00% | 0.00% | over ref |
| person.360:detail | read | all | 36 | 6071 | 16.0 s | 19.2 s | 19.5 s | 5.56% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | all | 35 | 1833 | 10.4 s | 10.6 s | 10.6 s | 5.71% | 0.00% | over ref |
| person.360:dictionary.sources | read | all | 35 | 1856 | 10.4 s | 11.0 s | 11.2 s | 5.71% | 0.00% | over ref |
| person.360:dictionary.statuses | read | all | 36 | 1860 | 10.4 s | 10.6 s | 10.8 s | 11.11% | 0.00% | over ref |
| person.360:planned | read | all | 35 | 1671 | 8844 | 8982 | 9038 | 0.00% | 0.00% | over ref |
| person.360:roles | read | all | 35 | 1667 | 8860 | 10.4 s | 10.5 s | 5.71% | 0.00% | over ref |
| person.360:tab.addresses | read | all | 6 | 249 | 5594 | 6699 | 6975 | 0.00% | 0.00% | over ref |
| person.360:tab.changelog | read | all | 6 | 215 | 1210 | 1317 | 1344 | 0.00% | 0.00% | over ref |
| person.360:tab.companies | read | all | 10 | 994 | 8402 | 9260 | 9475 | 0.00% | 0.00% | over ref |
| person.360:tab.customer_accounts | read | all | 2 | 2590 | 4688 | 4874 | 4921 | 0.00% | 0.00% | over ref |
| person.360:tab.customer_groups | read | all | 8 | 256 | 3329 | 4284 | 4523 | 0.00% | 0.00% | over ref |
| person.360:tab.deals | read | all | 8 | 1124 | 5450 | 6037 | 6184 | 0.00% | 0.00% | over ref |
| person.360:tab.files | read | all | 12 | 1054 | 3586 | 4541 | 4780 | 0.00% | 0.00% | over ref |
| person.360:tab.tasks | read | all | 7 | 235 | 5154 | 6395 | 6705 | 0.00% | 0.00% | over ref |
| person.360:tab.warranty_claims | read | all | 11 | 1033 | 6025 | 6731 | 6907 | 0.00% | 0.00% | over ref |
| person.360:timeline | read | all | 35 | 1277 | 10.4 s | 13.1 s | 13.2 s | 0.00% | 0.00% | over ref |
| person.360:timeline.page | read | all | 2 | 3951 | 6835 | 7091 | 7155 | 0.00% | 0.00% | over ref |
| search.global:query | read | all | 1 | 1348 | 1348 | 1348 | 1348 | 0.00% | 0.00% | over ref |
| search.list:common | read | all | 1 | 2531 | 2531 | 2531 | 2531 | 0.00% | 0.00% | over ref |
| shell:ai.actions | shell | all | 135 | 1032 | 10.8 s | 11.8 s | 14.0 s | 8.89% | 0.00% | – |
| shell:feature.check | shell | all | 141 | 1050 | 9964 | 12.0 s | 14.7 s | 5.67% | 0.00% | – |
| shell:messages.unread | shell | all | 141 | 1150 | 11.3 s | 16.0 s | 20.8 s | 4.96% | 0.00% | – |
| shell:notifications | shell | all | 141 | 1563 | 12.6 s | 17.2 s | 20.7 s | 7.80% | 0.00% | – |
| shell:notifications.unread | shell | all | 139 | 1449 | 11.6 s | 17.2 s | 20.8 s | 5.76% | 0.00% | – |
| shell:organization.switcher | shell | all | 139 | 1159 | 10.7 s | 15.1 s | 16.4 s | 4.32% | 0.00% | – |
| shell:progress.active | shell | all | 139 | 1853 | 12.6 s | 18.5 s | 20.7 s | 7.91% | 0.00% | – |
| write.deal.comment:create | write | all | 2 | 132 | 144 | 145 | 145 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | all | 2 | 270 | 270 | 270 | 270 | 0.00% | 0.00% | – |
| write.deal.create:create | write | all | 2 | 10.2 s | 19.2 s | 20.0 s | 20.2 s | 50.00% | 0.00% | – |
| write.deal.stage:detail | write | all | 5 | 16.6 s | 18.3 s | 18.3 s | 18.3 s | 60.00% | 0.00% | – |
| write.deal.stage:update | write | all | 2 | 8806 | 14.7 s | 15.2 s | 15.3 s | 50.00% | 0.00% | – |
| write.interaction:create | write | all | 10 | 8788 | 21.5 s | 21.8 s | 21.9 s | 20.00% | 0.00% | – |
| write.interaction:note | write | all | 8 | 4052 | 14.9 s | 16.7 s | 17.2 s | 0.00% | 0.00% | – |
| write.interaction:timeline | write | all | 8 | 3166 | 9111 | 9927 | 10.1 s | 12.50% | 0.00% | – |
| write.person.create:address | write | all | 1 | 1992 | 1992 | 1992 | 1992 | 0.00% | 0.00% | – |
| write.person.create:create | write | all | 1 | 13.9 s | 13.9 s | 13.9 s | 13.9 s | 0.00% | 0.00% | – |
| write.person.edit:detail | write | all | 8 | 4373 | 14.7 s | 16.0 s | 16.4 s | 0.00% | 0.00% | – |
| write.person.edit:update | write | all | 7 | 3280 | 21.2 s | 22.5 s | 22.8 s | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | all | 1 | 17.0 s | 17.0 s | 17.0 s | 17.0 s | 100.00% | 0.00% | – |

## 4. Journeys and Web Vitals

| Journey | Count | p50 ms | p95 ms | Max ms |
|---|---|---|---|---|
| heavy.deals.summary | 10 | 3764 | 27.2 s | 27.3 s |
| heavy.encrypted.sort | 4 | 13.0 s | 17.7 s | 18.4 s |
| write.interaction | 18 | 6618 | 28.4 s | 29.1 s |
| company.360 | 13 | 5550 | 10.1 s | 11.6 s |
| heavy.bulk.owner | 1 | 560 | 560 | 560 |
| dashboard | 6 | 807 | 6189 | 7843 |
| person.360 | 35 | 9219 | 28.8 s | 32.1 s |
| companies.list | 16 | 10.8 s | 14.4 s | 20.1 s |
| heavy.deals.map | 3 | 19.3 s | 24.2 s | 24.8 s |
| people.list | 31 | 11.3 s | 29.9 s | 38.0 s |
| write.deal.comment | 2 | 406 | 420 | 421 |
| write.deal.create | 2 | 10.2 s | 19.2 s | 20.2 s |
| write.person.edit | 7 | 12.7 s | 21.6 s | 23.4 s |
| deals.pipeline | 9 | 21.3 s | 37.3 s | 42.5 s |
| search.global | 1 | 1349 | 1349 | 1349 |
| write.person.create | 1 | 15.9 s | 15.9 s | 15.9 s |
| heavy.calendar.month | 3 | 4737 | 22.5 s | 24.5 s |
| write.deal.stage | 5 | 16.6 s | 30.6 s | 33.6 s |
| deals.list | 2 | 23.7 s | 27.8 s | 28.2 s |
| search.list | 1 | 2534 | 2534 | 2534 |
| write.tag.assign | 1 | 17.0 s | 17.0 s | 17.0 s |

Reference: LCP < 2500 ms, INP < 200 ms, CLS < 0.1.

_No data._

## 5. Resources by window

| Metric | Series | Window | Avg | Peak |
|---|---|---|---|---|
| CPU cores | app | run | 0.55 | 1.00 |
| CPU cores | meilisearch | run | 0.10 | 0.30 |
| CPU cores | monitoring (sum) | run | 0.10 | 0.19 |
| CPU cores | postgres | run | 0.32 | 0.72 |
| CPU cores | redis | run | 0.01 | 0.02 |
| CPU cores | tls | run | 0.01 | 0.02 |
| CPU cores | worker | run | 0.12 | 0.43 |
| Working set | app | run | 2.5 GiB | 2.9 GiB |
| Working set | meilisearch | run | 917.9 MiB | 1.1 GiB |
| Working set | monitoring (sum) | run | 1.1 GiB | 1.2 GiB |
| Working set | postgres | run | 2.3 GiB | 2.4 GiB |
| Working set | redis | run | 16.6 MiB | 21.0 MiB |
| Working set | scheduler | run | 3.0 MiB | 3.0 MiB |
| Working set | tls | run | 39.7 MiB | 47.5 MiB |
| Working set | worker | run | 771.5 MiB | 1.2 GiB |
| DB pool used | om-app | run | 0 | 0 |
| DB pool used | om-worker | run | 0.2 | 1 |
| DB pool pending | om-app | run | 0 | 0 |
| DB pool pending | om-worker | run | 0 | 0 |
| DB pool wait p95 | om-app | run | 324 ms | 428 ms |
| DB pool wait p95 | om-worker | run | 5.1 ms | 10.1 ms |
| Event loop utilization | om-app | run | 34.8% | 83.6% |
| Event loop utilization | om-worker | run | 11.2% | 55.5% |
| Event loop delay p99 | om-app | run | 56.5 ms | 84.7 ms |
| Event loop delay p99 | om-worker | run | 21.7 ms | 23.0 ms |
| V8 heap used | om-app | run | 1.6 GiB | 1.8 GiB |
| V8 heap used | om-worker | run | 542.0 MiB | 661.4 MiB |
| BullMQ active | total | run | 1.7 | 2 |
| Redis memory | total | run | 8.4 MiB | 10.6 MiB |
| Postgres backends | total | run | 19.8 | 33 |
| Postgres cache hit | total | run | 95.6% | 99.9% |
| Disk busy | total | run | 3.9% | 10.1% |
| CPU steal | total | run | 0.0% | 0.0% |
| Server-side p95 (Caddy) | total | run | 3838 ms | 10.0 s ms |

## 6. Database

- Cache hit ratio: 96.93%; temp files: 0 (0 B); deadlocks: 0; lock waits logged: 0; slow statements (> 500 ms) logged: 11
- Connections at capture: active=1 (max_connections 100)

### Top statements by total time

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -6415956729649620497 | 600 | 4714 | 7.9 | 600 | – | `select count(*) as "count" from "entity_indexes" as "ei" where "ei"."entity_type" = $1 and "ei"."tenant_id" = $2 and "ei"."deleted_at" is null` |
| 7783702588199545481 | 28 | 4232 | 151 | 84 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -5380052300774415267 | 25 | 4175 | 167 | 2525 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -4963962845502370987 | 36 | 3025 | 84.0 | 597122 | – | `select "deal_id", max("transitioned_at") as "last_transition" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "dele` |
| -6809823859587492790 | 36 | 2657 | 73.8 | 1791772 | – | `select distinct "deal_id" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "deleted_at" is null` |
| -7870091678122996124 | 6 | 2559 | 427 | 27 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -4256603657432147342 | 17 | 2436 | 143 | 3 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -7650150044181167314 | 20 | 2357 | 118 | 617230 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |
| -7965042535696492210 | 1 | 2232 | 2232 | 10 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| 7230366356365011178 | 1 | 2093 | 2093 | 454 | – | `select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $` |

### Top statements by mean time (calls >= 5)

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -7870091678122996124 | 6 | 2559 | 427 | 27 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -8872604358792476864 | 7 | 1183 | 169 | 707 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -5380052300774415267 | 25 | 4175 | 167 | 2525 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| 7783702588199545481 | 28 | 4232 | 151 | 84 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -7847573425669466750 | 7 | 1057 | 151 | 2 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -4256603657432147342 | 17 | 2436 | 143 | 3 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -7172621435182306150 | 11 | 1556 | 141 | 275000 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| -7650150044181167314 | 20 | 2357 | 118 | 617230 | – | `SELECT link.deal_id FROM customer_deal_companies AS link INNER JOIN customer_addresses AS address ON address.entity_id = link.company_entity_id WHERE address.la` |
| 52256173893601506 | 8 | 678 | 84.8 | 160 | – | `select "c0".* from "customer_interactions" as "c0" where "c0"."tenant_id" = $1 and "c0"."interaction_type" = $2 and "c0"."organization_id" in ($3) order by "c0"` |
| -4963962845502370987 | 36 | 3025 | 84.0 | 597122 | – | `select "deal_id", max("transitioned_at") as "last_transition" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "dele` |

### Plans

<details><summary>auto_explain 2232 ms at 2026-12-02 00:41:47.354 UTC</summary>

```
	Query Text: select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity_type" in ($3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23, $24, $25, $26, $27, $28, $29, $30, $31, $32, $33, $34, $35, $36, $37, $38, $39, $40, $41, $42, $43, $44, $45, $46, $47, $48, $49, $50, $51, $52, $53, $54, $55, $56, $57, $58, $59, $60, $61, $62, $63, $64, $65, $66, $67, $68, $69, $70, $71, $72, $73, $74, $75, $76, $77, $78, $79, $80, $81, $82, $83, $84, $85, $86, $87, $88, $89, $90, $91, $92, $93, $94, $95, $96, $97, $98, $99, $100, $101, $102, $103, $104, $105, $106, $107, $108, $109, $110, $111, $112, $113, $114, $115, $116, $117, $118, $119, $120, $121, $122, $123, $124, $125, $126, $127, $128, $129, $130, $131, $132, $133, $134, $135, $136, $137, $138, $139, $140, $141, $142, $143, $144, $145, $146, $147, $148, $149, $150, $151, $152, $153, $154, $155, $156, $157, $158, $159, $160, $161, $162, $163, $164, $165, $166, $167, $168, $169, $170, $171, $172, $173, $174, $175, $176, $177, $178, $179, $180, $181, $182, $183, $184, $185, $186, $187, $188, $189, $190, $191, $192, $193, $194, $195, $196, $197, $198, $199, $200, $201, $202, $203, $204, $205, $206, $207, $208, $209, $210, $211, $212, $213, $214, $215, $216, $217, $218, $219, $220, $221, $222, $223, $224, $225, $226, $227, $228, $229, $230, $231, $232, $233, $234, $235, $236, $237, $238, $239, $240, $241, $242, $243, $244, $245, $246, $247, $248, $249, $250, $251, $252, $253, $254, $255, $256, $257, $258, $259, $260, $261, $262, $263, $264, $265, $266, $267, $268, $269, $270, $271, $272, $273, $274, $275, $276, $277, $278, $279, $280, $281, $282, $283, $284, $285, $286, $287, $288, $289, $290, $291, $292, $293, $294, $295, $296, $297, $298, $299, $300, $301, $302, $303, $304, $305, $306, $307) or ("search_tokens"."entity_type" not in ($308, $309, $310, $311, $312, $313, $314, $315, $316, $317, $318, $319, $320, $321, $322, $323, $324, $325, $326, $327, $328, $329, $330, $331, $332, $333, $334, $335, $336, $337, $338, $339, $340, $341, $342, $343, $344, $345, $346, $347, $348, $349, $350, $351, $352, $353, $354, $355, $356, $357, $358, $359, $360, $361, $362, $363, $364, $365, $366, $367, $368, $369, $370, $371, $372, $373, $374, $375, $376, $377, $378, $379, $380, $381, $382, $383, $384, $385, $386, $387, $388, $389, $390, $391, $392, $393, $394, $395, $396, $397, $398, $399, $400, $401, $402, $403, $404, $405, $406, $407, $408, $409, $410, $411, $412, $413, $414, $415, $416, $417, $418, $419, $420, $421, $422, $423, $424, $425, $426, $427, $428, $429, $430, $431, $432, $433, $434, $435, $436, $437, $438, $439, $440, $441, $442, $443, $444, $445, $446, $447, $448, $449, $450, $451, $452, $453, $454, $455, $456, $457, $458, $459, $460, $461, $462, $463, $464, $465, $466, $467, $468, $469, $470, $471, $472, $473, $474, $475, $476, $477, $478, $479, $480, $481, $482, $483, $484, $485, $486, $487, $488, $489, $490, $491, $492, $493, $494, $495, $496, $497, $498, $499, $500, $501, $502, $503, $504, $505, $506, $507, $508, $509, $510, $511, $512, $513, $514, $515, $516, $517, $518, $519, $520, $521, $522, $523, $524, $525, $526, $527, $528, $529, $530, $531, $532, $533, $534, $535, $536, $537, $538, $539, $540, $541, $542, $543, $544, $545, $546, $547, $548, $549, $550, $551, $552, $553, $554, $555, $556, $557, $558, $559, $560, $561, $562, $563, $564, $565, $566, $567, $568, $569, $570, $571, $572, $573, $574, $575, $576, $577, $578, $579, $580, $581, $582, $583, $584, $585, $586, $587, $588, $589, $590, $591, $592, $593, $594, $595, $596, $597, $598, $599, $600, $601, $602, $603, $604, $605, $606, $607, $608, $609, $610, $611, $612, $613, $614, $615, $616, $617, $618, $619, $620, $621, $622, $623, $624, $625, $626, $627, $628, $629, $630, $631, $632, $633, $634, $635, $636, $637, $638) and exists (select 1 from "custom_entities_storage" as om_search_source where om_search_source.entity_type = "search_tokens"."entity_type" and om_search_source.entity_id = ("search_tokens"."entity_id")::text and om_search_source.tenant_id = $639 and om_search_source.organization_id is not distinct from "search_tokens"."organization_id"))) and "tenant_id" = $640 and "entity_type" not in ($641, $642, $643, $644, $645, $646, $647, $648, $649, $650, $651, $652, $653, $654, $655, $656, $657, $658, $659, $660, $661, $662, $663, $664, $665, $666) and "organization_id" in ($667) and "entity_type" in ($668, $669, $670, $671, $672, $673, $674, $675, $676, $677, $678, $679, $680, $681, $682, $683, $684, $685, $686, $687, $688, $689, $690, $691, $692, $693, $694, $695, $696, $697, $698, $699, $700, $701, $702, $703, $704, $705, $706, $707, $708, $709, $710, $711, $712, $713, $714, $715, $716, $717, $718, $719, $720, $721, $722, $723, $724, $725, $726, $727, $728, $729, $730, $731) group by "entity_type", "entity_id", "organization_id" having count(distinct token_hash) >= $732 order by count(distinct token_hash) desc limit $733
	Limit  (cost=21983.35..21983.37 rows=10 width=99) (actual time=2231.815..2231.820 rows=10 loops=1)
	  Buffers: shared hit=16592 read=17774
	  I/O Timings: shared read=2131.178
	  ->  Sort  (cost=21983.35..21988.08 rows=1893 width=99) (actual time=2231.812..2231.815 rows=10 loops=1)
	        Sort Key: (count(DISTINCT search_tokens.token_hash)) DESC
	        Sort Method: top-N heapsort  Memory: 26kB
	        Buffers: shared hit=16592 read=17774
	        I/O Timings: shared read=2131.178
	        ->  GroupAggregate  (cost=21800.08..21942.44 rows=1893 width=99) (actual time=2222.666..2231.141 rows=5609 loops=1)
	              Group Key: search_tokens.entity_type, search_tokens.entity_id
	              Filter: (count(DISTINCT search_tokens.token_hash) >= '1'::bigint)
	              Buffers: shared hit=16589 read=17774
	              I/O Timings: shared read=2131.178
	              ->  Sort  (cost=21800.08..21814.35 rows=5710 width=148) (actual time=2222.650..2224.981 rows=37534 loops=1)
	                    Sort Key: search_tokens.entity_type, search_tokens.entity_id, search_tokens.token_hash
	                    Sort Method: quicksort  Memory: 7637kB
	                    Buffers: shared hit=16589 read=17774
	                    I/O Timings: shared read=2131.178
	                    ->  Index Scan using search_tokens_tenant_token_hash_idx on search_tokens  (cost=2.38..21443.79 rows=5710 width=148) (actual time=0.328..2180.342 rows=37534 loops=1)
	                          Index Cond: ((tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid) AND (token_hash = ANY ('{2e6265247e89b12d6ec6a78251197d103b78eef4b8575d0c24c5f13b2508e057,3a824045895b1e9c2314530baff6b0409bb23209f2cec5cf7540a50373a97953}'::text[])))
	                          Filter: ((organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid) AND (entity_type <> ALL ('{auth:app_initialization,auth:password_reset,auth:session,auth:user_role,catalog:catalog_service,catalog:catalog_service_media,catalog:catalog_service_work_requirement,communication_channels:system_email_delivery,customer_accounts:customer_user_email_verification,customer_accounts:customer_user_password_reset,customer_accounts:customer_user_role,customer_accounts:customer_user_session,customers:customer_deal_company_link,customers:customer_deal_person_link,directory:tenant,example:example_item,forms:form_access_audit,forms:form_attachment,forms:form_submission_actor,forms:form_submission_revision,forms:forms_encryption_key,messages:message_access_token,messages:message_object,messages:message_recipient,sales_invoices_gl_posting:sales_invoice_gl_posting,sales_invoices_gl_posting:sales_invoice_line_revenue_account}'::text[])) AND (entity_type = ANY ('{customers:customer_person_profile,customers:customer_company_profile,customers:customer_comment,customers:customer_deal,customers:customer_activity,customers:customer_todo_link,attachments:attachment_documen
…(truncated)
```
</details>

<details><summary>auto_explain 2093 ms at 2026-12-02 00:46:07.045 UTC</summary>

```
	Query Text: select "entity_id" from "search_tokens" where "entity_type" = $1 and "token_hash" in ($2, $3, $4) and "field" in ($5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20, $21, $22, $23) and tenant_id is not distinct from $24 and "organization_id" in ($25) group by "entity_id" having count(distinct token_hash) >= $26
	GroupAggregate  (cost=6229.99..6328.39 rows=1591 width=37) (actual time=2087.192..2093.192 rows=454 loops=1)
	  Group Key: entity_id
	  Filter: (count(DISTINCT token_hash) >= '3'::bigint)
	  Rows Removed by Filter: 3301
	  Buffers: shared hit=12907 read=17310 dirtied=4
	  I/O Timings: shared read=2007.521
	  ->  Sort  (cost=6229.99..6242.90 rows=5165 width=102) (actual time=2087.132..2089.067 rows=30014 loops=1)
	        Sort Key: entity_id, token_hash
	        Sort Method: quicksort  Memory: 4286kB
	        Buffers: shared hit=12907 read=17310 dirtied=4
	        I/O Timings: shared read=2007.521
	        ->  Index Scan using search_tokens_lookup_idx on search_tokens  (cost=0.56..5911.45 rows=5165 width=102) (actual time=1.352..2061.682 rows=30014 loops=1)
	              Index Cond: ((entity_type = 'customers:customer_person_profile'::text) AND (field = ANY ('{search_text,display_name,primary_email,primary_phone,status,lifecycle_stage,source,first_name,last_name,preferred_name,job_title,department,seniority,timezone,linked_in_url,twitter_url,cf:buying_role,cf:preferred_pronouns,cf:newsletter_opt_in}'::text[])) AND (token_hash = ANY ('{a1a3c4e4cda797a3159422c3fb0878a48164c5ce96e2c2a6ec9ed4cac81f4f13,2ddda49d6c87a5b72afe5fcb981f681b576ed4e4101cd150d7db2db665b5a034,2df7ce89f97d57f47e96673da38673dfc23ebb816cd09dc0e66232d892595d68}'::text[])) AND (organization_id = 'f55cc426-9c73-4478-bad3-bf68339284fd'::uuid))
	              Filter: (NOT (tenant_id IS DISTINCT FROM 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	              Buffers: shared hit=12907 read=17310 dirtied=4
	              I/O Timings: shared read=2007.521
```
</details>

<details><summary>auto_explain 1814 ms at 2026-12-02 00:40:43.177 UTC</summary>

```
	Query Text: select count(*) as "count" from "entity_indexes" as "ei" where "ei"."entity_type" = $1 and "ei"."tenant_id" = $2 and "ei"."deleted_at" is null
	Aggregate  (cost=41674.70..41674.71 rows=1 width=8) (actual time=1813.909..1813.911 rows=1 loops=1)
	  Buffers: shared hit=1314 read=17426
	  I/O Timings: shared read=1566.441
	  ->  Bitmap Heap Scan on entity_indexes ei  (cost=1005.55..41426.34 rows=99346 width=0) (actual time=391.651..1808.285 rows=101623 loops=1)
	        Recheck Cond: (entity_type = 'customers:customer_comment'::text)
	        Filter: ((deleted_at IS NULL) AND (tenant_id = 'b3132640-3bb4-4a1f-be26-22bbc0eaa525'::uuid))
	        Rows Removed by Filter: 10292
	        Heap Blocks: exact=18629
	        Buffers: shared hit=1314 read=17426
	        I/O Timings: shared read=1566.441
	        ->  Bitmap Index Scan on entity_indexes_type_idx  (cost=0.00..980.71 rows=110319 width=0) (actual time=12.438..12.439 rows=111915 loops=1)
	              Index Cond: (entity_type = 'customers:customer_comment'::text)
	              Buffers: shared read=111
	              I/O Timings: shared read=6.690
```
</details>

<details><summary>generic plan for queryid -6415956729649620497</summary>

```
Aggregate  (cost=3339.59..3339.60 rows=1 width=8)
  ->  Index Scan using entity_indexes_type_tenant_idx on entity_indexes ei  (cost=0.42..3331.63 rows=3186 width=0)
        Index Cond: ((entity_type = $1) AND (tenant_id = $2))
        Filter: (deleted_at IS NULL)
```
</details>

<details><summary>generic plan for queryid 7783702588199545481</summary>

```
Finalize GroupAggregate  (cost=31281.16..31281.45 rows=3 width=24)
  Group Key: deal_id
  ->  Gather Merge  (cost=31281.16..31281.41 rows=2 width=24)
        Workers Planned: 2
        ->  Partial GroupAggregate  (cost=30281.14..30281.16 rows=1 width=24)
              Group Key: deal_id
              ->  Sort  (cost=30281.14..30281.14 rows=1 width=16)
                    Sort Key: deal_id
                    ->  Parallel Index Scan using customer_interactions_org_tenant_status_idx on customer_interactions  (cost=0.43..30281.13 rows=1 width=16)
                          Index Cond: ((organization_id = $21) AND (tenant_id = $22))
                          Filter: ((deleted_at IS NULL) AND (status <> ALL (ARRAY[$23, $24, $25])) AND (deal_id = ANY (ARRAY[$1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $17, $18, $19, $20])))
```
</details>

<details><summary>generic plan for queryid -4963962845502370987</summary>

```
HashAggregate  (cost=2536.32..2728.37 rows=5121 width=24)
  Group Key: deal_id
  Filter: (max(transitioned_at) < $3)
  ->  Index Scan using customer_deal_stage_transitions_org_tenant_idx on customer_deal_stage_transitions  (cost=0.29..2449.08 rows=17447 width=24)
        Index Cond: ((organization_id = $1) AND (tenant_id = $2))
        Filter: (deleted_at IS NULL)
```
</details>

### Lock waits

_No data._

## 7. Findings

Tier M, one run (`main-stress`, knee 30 VUs from the step test, so the first step is 1.5 times the knee: 45 VUs), build `e485d91c7a` (performance branch, `main` at `f7e65e5fe1`, and the head `56f4455b9d` of [#11434](https://github.com/open-mercato/open-mercato/pull/11434), which was not merged). "Mechanism" marked *inferred* is not proven by a profile or an experiment. No issues were filed from this run.

### 1. P1: at 1.5 times the knee the app fails requests within minutes, and the run aborted in the first step

- **Evidence:**
  - Step 1 (profile target 45 VUs, 46 measured) was cut short by the safety rule (k6 exit code 108): the error rate was 26.7% over 2 minutes at 5 min 54 s. Over the 2 min 54 s of that step: 2,331 requests, 6.01% errors, read p95 10.7 s.
  - The steps at 2 and 3 times the knee (60 and 90 VUs) and the 10 minute recovery window at 25 VUs were not reached, so the recovery criterion of Phase 8 could not be evaluated by this run.
  - Errors were spread over all request types, most visibly the calls every page makes (`shell:ai.actions` 8.9%, `shell:notifications` 7.8%, `shell:progress.active` 7.9%, `shell:feature.check` 5.7%). Error status codes were not analyzed.
  - After the run the app and worker containers had 0 restarts and no out-of-memory kill; the app reported healthy.
- **Mechanism (inferred):** same limit as in the step test: one app process serving all requests. The error figures are consistent with requests queueing behind the single event loop until they time out; the app averaged 0.55 cores (peak 1.00) and event loop utilization averaged 34.8% (peak 83.6%) over the whole run, which includes the idle login and warmup phases. Not confirmed by a profile.
- The step test aborted the same way at its third step (about 42 to 50 VUs, 23.7% errors), so the failure threshold sits between 30 and 42 VUs in both runs.

### Run validity

- One run only. A gentler stress run (label `main-stress-gentle`, knee input lowered to 13 so that the steps stay below 45 VUs) followed this one; see `../2026-12-02-M-stress-main-stress-gentle/report.md`. It aborted as well, at about 39 VUs.
- "Network was noisy": RTT p95 before / after was 77.4 / 179.0 ms, so the path got worse during or just after the run. Part of the error rate may come from the generator side; the server-side p95 at the proxy (3.8 s average, 10.0 s peak) shows the SUT was slow too. Generator: laptop on Wi-Fi through a VPN exit node, a deviation from the README. Laptop load was not monitored.

## 8. Limitations of this run

- Protocol VUs do not hold SSE connections (core k6 has no EventSource); only browser VUs do, so SSE fan-out is under-represented.
- App runtime metrics (pool, event loop, heap) are exported by the OTLP metric reader every 60 s (the telemetry package builds the reader without an interval), so short spikes are averaged. The pool gauges are point samples at export time and can read 0 while the pool is saturated in between; use `DB pool wait p95`, `Postgres backends` and app `timeout exceeded when trying to connect` errors for pool saturation.
- Seeded records have no action_logs history; the changelog tab is sparse for them.
- The generator reaches the SUT over the internet (RTT p50 73.61 ms before the run): every k6 sample includes that path and its jitter. Runs are comparable only from the same generator location and connection.
