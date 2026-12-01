# Perf report: 2026-11-30-S-smoke-smoke

## 1. Environment

| Item | Value |
|---|---|
| Run | 2026-11-30-S-smoke-smoke |
| Scenario / profile | smoke / smoke |
| Tier / dataset | S (anchor 2026-11-30, age 0 d, snapshot S-d8ac68e7-202611301926) |
| Git SHA | c6b7e7f81c2d13deb463cba3aafa3e6f116ca020 |
| Image | sha256:930e9106d7ba3e6e3817b5feeb493338e5aaadf48bb66deb28a7ca6f31a5132f |
| Migration head | 37868d0c05f7dd75 (latest Migration20261127212933_customers) |
| Env hash | 11266ab24421085f218aa3c8be05c237821987e0c195a38460881ca1735641a2 |
| Notable overrides | OM_INIT_SUPERADMIN_EMAIL=superadmin@perf.local, TENANT_DATA_ENCRYPTION=true, ENABLE_CRUD_API_CACHE=true, NODE_ENV=production, RATE_LIMIT_LOGIN_IP_POINTS=10000, TELEMETRY_SAMPLING_RATIO=0.01, DB_POOL_MAX=20, DB_POOL_MIN=2, NODE_OPTIONS=--max-old-space-size=4096, WORKER_DB_POOL_MAX=8, WORKER_NODE_OPTIONS=--max-old-space-size=2048, REDIS_MAXMEMORY=1gb, PG_MAX_CONNECTIONS=100, PG_SHARED_BUFFERS=2GB, PG_EFFECTIVE_CACHE_SIZE=6GB, PG_WORK_MEM=32MB, PG_MAINTENANCE_WORK_MEM=512MB |
| Hardware | vps-8c16g nproc=8 memBytes=16361058304 disk_sda=ssd kernel=Linux 7.0.0-44-generic dockerCpus=8 dockerMemBytes=16361058304 |
| Generator | laptop-kris-home-wifi, RTT p50 74.03 ms / p95 176.37 ms before the run, p50 73.4 ms / p95 158.54 ms after |
| k6 | k6 v1.8.2 (commit/682f083071, go1.26.4, linux/arm64) |
| Window | 2026-11-30T19:37:04.369Z → 2026-11-30T19:42:06.193Z |
| Modules | 77 static (10 env-gated not counted) |

## 2. Summary

> k6 exited with code 99 (a threshold or safety abort fired).

- Saturation point: step smoke (3 VUs): error rate 1.38% > 1.00%
- Worst endpoints by p95: `search.list:noHit` 32.7 s, `heavy.deals.map:page` 14.4 s, `people.list:perspectives` 10.5 s
- Error budget: 727 requests, 1.38% errors, 0.00% optimistic-lock conflicts
- Server-side p95 at the proxy (Caddy, excludes the generator network): run 5874 ms avg / 10.0 s ms peak; step smoke 5874 ms avg / 10.0 s ms peak
- Generator is remote (RTT p50 74.03 ms): k6 latencies include the network path; compare rounds on the server-side p95 above.
- **Network was noisy:** RTT p95 176.37 ms before the run; RTT p95 158.54 ms after the run. Treat k6 latencies of this run as unreliable; re-run if the server-side p95 does not explain the result.
- Previous comparable run: none

## 3. Latency per tag

Reference lines (non-failing): read p95 < 500 ms, errors < 1.00%. Warmup excluded. Source: k6 CSV output.

### Load steps

| Step | VUs | Requests | Req/s | Read p95 ms | Errors | Started |
|---|---|---|---|---|---|---|
| smoke | 3 | 727 | 2.4 | 2756 | 1.38% | 2026-11-30T19:37:05.000Z |

### All measured steps

| Tag | Group | Step | Count | p50 ms | p95 ms | p99 ms | Max ms | Errors | Conflicts | Ref |
|---|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | read | all | 4 | 174 | 227 | 232 | 233 | 0.00% | 0.00% | – |
| companies.list:definitions | read | all | 4 | 202 | 267 | 269 | 269 | 0.00% | 0.00% | – |
| companies.list:dictionary.lifecycle-stages | read | all | 4 | 187 | 224 | 226 | 226 | 0.00% | 0.00% | – |
| companies.list:dictionary.sources | read | all | 4 | 199 | 224 | 226 | 226 | 0.00% | 0.00% | – |
| companies.list:dictionary.statuses | read | all | 4 | 200 | 224 | 226 | 226 | 0.00% | 0.00% | – |
| companies.list:list | read | all | 8 | 207 | 329 | 333 | 334 | 0.00% | 0.00% | – |
| companies.list:perspectives | read | all | 4 | 166 | 173 | 173 | 173 | 0.00% | 0.00% | – |
| company.360:counts | read | all | 4 | 112 | 114 | 114 | 114 | 0.00% | 0.00% | – |
| company.360:detail | read | all | 4 | 322 | 334 | 335 | 335 | 0.00% | 0.00% | – |
| company.360:dictionary.lifecycle-stages | read | all | 4 | 160 | 172 | 174 | 174 | 0.00% | 0.00% | – |
| company.360:dictionary.sources | read | all | 4 | 163 | 174 | 174 | 174 | 0.00% | 0.00% | – |
| company.360:dictionary.statuses | read | all | 4 | 152 | 167 | 169 | 170 | 0.00% | 0.00% | – |
| company.360:people | read | all | 4 | 215 | 260 | 265 | 266 | 0.00% | 0.00% | – |
| company.360:planned | read | all | 4 | 138 | 201 | 207 | 209 | 0.00% | 0.00% | – |
| company.360:roles | read | all | 4 | 152 | 213 | 222 | 224 | 0.00% | 0.00% | – |
| company.360:tab.addresses | read | all | 4 | 175 | 207 | 212 | 213 | 0.00% | 0.00% | – |
| company.360:tab.changelog | read | all | 4 | 168 | 181 | 183 | 183 | 0.00% | 0.00% | – |
| company.360:tab.customer_accounts | read | all | 4 | 107 | 131 | 134 | 135 | 0.00% | 0.00% | – |
| company.360:tab.customer_groups | read | all | 4 | 173 | 191 | 193 | 193 | 0.00% | 0.00% | – |
| company.360:tab.deals | read | all | 4 | 288 | 306 | 307 | 307 | 0.00% | 0.00% | – |
| company.360:tab.eudr | read | all | 4 | 114 | 134 | 136 | 137 | 0.00% | 0.00% | – |
| company.360:tab.files | read | all | 4 | 156 | 175 | 177 | 178 | 0.00% | 0.00% | – |
| company.360:tab.tasks | read | all | 4 | 168 | 197 | 201 | 202 | 0.00% | 0.00% | – |
| company.360:tab.warranty_claims | read | all | 4 | 126 | 142 | 144 | 144 | 0.00% | 0.00% | – |
| company.360:timeline | read | all | 4 | 139 | 171 | 172 | 172 | 0.00% | 0.00% | – |
| dashboard:layout | read | all | 4 | 178 | 203 | 205 | 206 | 0.00% | 0.00% | – |
| dashboard:widget.customer-todos | read | all | 4 | 248 | 274 | 276 | 276 | 0.00% | 0.00% | – |
| dashboard:widget.new-customers | read | all | 4 | 186 | 232 | 234 | 234 | 0.00% | 0.00% | – |
| dashboard:widget.new-deals | read | all | 4 | 171 | 200 | 203 | 203 | 0.00% | 0.00% | – |
| dashboard:widget.next-interactions | read | all | 4 | 182 | 213 | 216 | 217 | 0.00% | 0.00% | – |
| deal.detail:comments | read | all | 4 | 198 | 218 | 221 | 221 | 0.00% | 0.00% | – |
| deal.detail:companies | read | all | 4 | 179 | 195 | 197 | 198 | 0.00% | 0.00% | – |
| deal.detail:detail | read | all | 4 | 306 | 311 | 311 | 312 | 0.00% | 0.00% | – |
| deal.detail:interactions | read | all | 4 | 97.0 | 109 | 110 | 110 | 0.00% | 0.00% | – |
| deal.detail:people | read | all | 4 | 161 | 193 | 197 | 198 | 0.00% | 0.00% | – |
| deal.detail:planned | read | all | 4 | 235 | 256 | 258 | 259 | 0.00% | 0.00% | – |
| deals.list:definitions | read | all | 4 | 173 | 215 | 220 | 222 | 0.00% | 0.00% | – |
| deals.list:list | read | all | 8 | 353 | 406 | 411 | 413 | 0.00% | 0.00% | – |
| deals.list:perspectives | read | all | 4 | 167 | 214 | 220 | 221 | 0.00% | 0.00% | – |
| deals.list:pipelines | read | all | 4 | 167 | 214 | 220 | 222 | 0.00% | 0.00% | – |
| deals.list:sort.asc | read | all | 1 | 3298 | 3298 | 3298 | 3298 | 0.00% | 0.00% | over ref |
| deals.list:sort.desc | read | all | 1 | 3026 | 3026 | 3026 | 3026 | 0.00% | 0.00% | over ref |
| deals.list:sortField.asc | read | all | 1 | 2971 | 2971 | 2971 | 2971 | 0.00% | 0.00% | over ref |
| deals.list:sortField.desc | read | all | 1 | 2962 | 2962 | 2962 | 2962 | 0.00% | 0.00% | over ref |
| deals.list:summary | read | all | 4 | 540 | 745 | 774 | 781 | 0.00% | 0.00% | over ref |
| deals.pipeline:aggregate | read | all | 4 | 123 | 142 | 145 | 145 | 0.00% | 0.00% | – |
| deals.pipeline:companies | read | all | 4 | 1240 | 2289 | 2308 | 2313 | 0.00% | 0.00% | over ref |
| deals.pipeline:dictionary.currency | read | all | 4 | 161 | 313 | 329 | 332 | 0.00% | 0.00% | – |
| deals.pipeline:lane | read | all | 32 | 195 | 287 | 301 | 307 | 0.00% | 0.00% | – |
| deals.pipeline:pipelines | read | all | 4 | 111 | 118 | 119 | 119 | 0.00% | 0.00% | – |
| deals.pipeline:stages | read | all | 4 | 116 | 136 | 138 | 139 | 0.00% | 0.00% | – |
| heavy.bulk.owner:post.100 | heavy | all | 4 | 894 | 1893 | 2024 | 2057 | 0.00% | 0.00% | – |
| heavy.calendar.month:page | heavy | all | 20 | 1253 | 3696 | 3825 | 3858 | 0.00% | 0.00% | – |
| heavy.deals.map:page | heavy | all | 20 | 13.5 s | 14.4 s | 14.6 s | 14.6 s | 10.00% | 0.00% | – |
| heavy.deals.summary:needsAttention | heavy | all | 4 | 5032 | 5307 | 5336 | 5344 | 0.00% | 0.00% | – |
| heavy.deals.summary:stuck | heavy | all | 4 | 2857 | 5030 | 5039 | 5041 | 0.00% | 0.00% | – |
| heavy.deals.summary:summary | heavy | all | 4 | 5032 | 5298 | 5335 | 5344 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:companies.name | heavy | all | 4 | 951 | 1822 | 1836 | 1839 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:deals.title | heavy | all | 4 | 3113 | 3149 | 3153 | 3154 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.name | heavy | all | 4 | 5048 | 5639 | 5706 | 5723 | 0.00% | 0.00% | – |
| heavy.encrypted.sort:people.primaryEmail | heavy | all | 4 | 4850 | 4914 | 4914 | 4914 | 0.00% | 0.00% | – |
| login:features | auth | all | 2 | 583 | 584 | 584 | 584 | 0.00% | 0.00% | – |
| login:login | auth | all | 5 | 689 | 713 | 713 | 713 | 0.00% | 0.00% | – |
| people.list:assignable.staff | read | all | 5 | 210 | 305 | 316 | 318 | 0.00% | 0.00% | – |
| people.list:definitions | read | all | 5 | 191 | 1410 | 1562 | 1600 | 0.00% | 0.00% | over ref |
| people.list:dictionary.lifecycle-stages | read | all | 5 | 247 | 284 | 285 | 286 | 0.00% | 0.00% | – |
| people.list:dictionary.sources | read | all | 5 | 279 | 529 | 565 | 574 | 0.00% | 0.00% | over ref |
| people.list:dictionary.statuses | read | all | 5 | 231 | 613 | 649 | 658 | 0.00% | 0.00% | over ref |
| people.list:list | read | all | 10 | 314 | 7581 | 10.0 s | 10.7 s | 10.00% | 0.00% | over ref |
| people.list:perspectives | read | all | 5 | 185 | 10.5 s | 12.5 s | 13.0 s | 20.00% | 0.00% | over ref |
| person.360:counts | read | all | 4 | 144 | 153 | 153 | 154 | 0.00% | 0.00% | – |
| person.360:detail | read | all | 4 | 295 | 2551 | 2866 | 2945 | 0.00% | 0.00% | over ref |
| person.360:dictionary.lifecycle-stages | read | all | 4 | 154 | 2362 | 2674 | 2752 | 0.00% | 0.00% | over ref |
| person.360:dictionary.sources | read | all | 4 | 146 | 2396 | 2712 | 2791 | 0.00% | 0.00% | over ref |
| person.360:dictionary.statuses | read | all | 4 | 192 | 2390 | 2695 | 2772 | 0.00% | 0.00% | over ref |
| person.360:planned | read | all | 4 | 184 | 2314 | 2609 | 2682 | 0.00% | 0.00% | over ref |
| person.360:roles | read | all | 4 | 158 | 2351 | 2660 | 2737 | 0.00% | 0.00% | over ref |
| person.360:tab.addresses | read | all | 4 | 216 | 2446 | 2761 | 2840 | 0.00% | 0.00% | over ref |
| person.360:tab.changelog | read | all | 4 | 202 | 2334 | 2634 | 2709 | 0.00% | 0.00% | over ref |
| person.360:tab.companies | read | all | 4 | 208 | 244 | 248 | 250 | 0.00% | 0.00% | – |
| person.360:tab.customer_accounts | read | all | 4 | 159 | 2218 | 2505 | 2577 | 0.00% | 0.00% | over ref |
| person.360:tab.customer_groups | read | all | 4 | 165 | 2326 | 2625 | 2699 | 0.00% | 0.00% | over ref |
| person.360:tab.deals | read | all | 4 | 275 | 2419 | 2713 | 2786 | 0.00% | 0.00% | over ref |
| person.360:tab.files | read | all | 4 | 191 | 287 | 299 | 303 | 0.00% | 0.00% | – |
| person.360:tab.tasks | read | all | 4 | 201 | 223 | 226 | 227 | 0.00% | 0.00% | – |
| person.360:tab.warranty_claims | read | all | 4 | 182 | 2286 | 2580 | 2653 | 0.00% | 0.00% | over ref |
| person.360:timeline | read | all | 4 | 196 | 247 | 250 | 251 | 0.00% | 0.00% | – |
| person.360:timeline.page | read | all | 1 | 120 | 120 | 120 | 120 | 0.00% | 0.00% | – |
| search.global:query | read | all | 4 | 966 | 3051 | 3279 | 3336 | 0.00% | 0.00% | over ref |
| search.list:common | read | all | 4 | 329 | 913 | 995 | 1016 | 0.00% | 0.00% | over ref |
| search.list:noHit | read | all | 4 | 15.7 s | 32.7 s | 35.1 s | 35.6 s | 0.00% | 0.00% | over ref |
| search.list:prefix | read | all | 4 | 389 | 940 | 1010 | 1028 | 0.00% | 0.00% | over ref |
| search.list:unique | read | all | 4 | 241 | 513 | 541 | 547 | 0.00% | 0.00% | over ref |
| shell:ai.actions | shell | all | 33 | 122 | 1519 | 4127 | 4428 | 0.00% | 0.00% | – |
| shell:feature.check | shell | all | 33 | 146 | 5533 | 12.0 s | 12.4 s | 6.06% | 0.00% | – |
| shell:messages.unread | shell | all | 33 | 177 | 6074 | 12.6 s | 12.6 s | 0.00% | 0.00% | – |
| shell:notifications | shell | all | 33 | 208 | 6223 | 12.9 s | 13.0 s | 0.00% | 0.00% | – |
| shell:notifications.unread | shell | all | 33 | 191 | 4928 | 10.0 s | 10.3 s | 6.06% | 0.00% | – |
| shell:organization.switcher | shell | all | 33 | 186 | 6224 | 12.9 s | 12.9 s | 0.00% | 0.00% | – |
| shell:progress.active | shell | all | 33 | 205 | 4592 | 9149 | 9426 | 6.06% | 0.00% | – |
| write.deal.comment:create | write | all | 4 | 123 | 128 | 129 | 129 | 0.00% | 0.00% | – |
| write.deal.comment:detail | write | all | 4 | 219 | 229 | 229 | 229 | 0.00% | 0.00% | – |
| write.deal.create:create | write | all | 4 | 149 | 161 | 162 | 162 | 0.00% | 0.00% | – |
| write.deal.stage:detail | write | all | 4 | 208 | 214 | 214 | 214 | 0.00% | 0.00% | – |
| write.deal.stage:update | write | all | 4 | 187 | 199 | 200 | 201 | 0.00% | 0.00% | – |
| write.interaction:create | write | all | 4 | 155 | 205 | 212 | 214 | 0.00% | 0.00% | – |
| write.interaction:timeline | write | all | 4 | 126 | 175 | 181 | 182 | 0.00% | 0.00% | – |
| write.person.create:address | write | all | 4 | 130 | 137 | 137 | 137 | 0.00% | 0.00% | – |
| write.person.create:create | write | all | 4 | 140 | 163 | 166 | 167 | 0.00% | 0.00% | – |
| write.person.edit:detail | write | all | 4 | 157 | 164 | 164 | 165 | 0.00% | 0.00% | – |
| write.person.edit:update | write | all | 4 | 299 | 368 | 376 | 378 | 0.00% | 0.00% | – |
| write.tag.assign:assign | write | all | 4 | 114 | 120 | 121 | 121 | 0.00% | 0.00% | – |
| write.task.complete:complete | write | all | 4 | 131 | 161 | 165 | 166 | 0.00% | 0.00% | – |
| write.task.complete:create | write | all | 4 | 140 | 158 | 161 | 162 | 0.00% | 0.00% | – |
| write.task.complete:tasks | write | all | 4 | 102 | 109 | 110 | 110 | 0.00% | 0.00% | – |

## 4. Journeys and Web Vitals

| Journey | Count | p50 ms | p95 ms | Max ms |
|---|---|---|---|---|
| person.360 | 4 | 960 | 5402 | 6175 |
| companies.list | 4 | 664 | 1912 | 2127 |
| company.360 | 4 | 802 | 810 | 811 |
| people.list | 5 | 13.5 s | 13.6 s | 13.7 s |
| deals.pipeline | 4 | 2438 | 3574 | 3624 |
| deals.list | 4 | 1076 | 2748 | 3042 |
| dashboard | 4 | 463 | 486 | 488 |
| search.global | 4 | 970 | 3054 | 3338 |
| write.interaction | 4 | 306 | 340 | 342 |
| write.person.edit | 4 | 453 | 534 | 547 |
| write.deal.stage | 4 | 395 | 416 | 419 |
| write.person.create | 4 | 278 | 284 | 285 |
| write.deal.create | 4 | 151 | 162 | 163 |
| write.task.complete | 4 | 385 | 404 | 407 |
| write.deal.comment | 4 | 343 | 354 | 354 |
| write.tag.assign | 4 | 116 | 121 | 122 |
| heavy.deals.summary | 4 | 5065 | 5311 | 5348 |
| search.list | 4 | 16.6 s | 35.1 s | 38.2 s |
| heavy.encrypted.sort | 4 | 14.0 s | 15.1 s | 15.2 s |
| heavy.calendar.month | 4 | 8234 | 8602 | 8658 |
| heavy.bulk.owner | 4 | 901 | 1897 | 2059 |
| heavy.deals.map | 4 | 17.5 s | 18.4 s | 18.6 s |

Reference: LCP < 2500 ms, INP < 200 ms, CLS < 0.1.

_No data._

## 5. Resources by window

| Metric | Series | Window | Avg | Peak |
|---|---|---|---|---|
| CPU cores | app | run | 0.55 | 0.82 |
| CPU cores | meilisearch | run | 0.10 | 0.25 |
| CPU cores | monitoring (sum) | run | 0.10 | 0.19 |
| CPU cores | postgres | run | 0.38 | 0.68 |
| CPU cores | redis | run | 0.01 | 0.02 |
| CPU cores | tls | run | 0.00 | 0.01 |
| CPU cores | worker | run | 0.12 | 0.37 |
| Working set | app | run | 2.4 GiB | 3.2 GiB |
| Working set | meilisearch | run | 450.9 MiB | 625.5 MiB |
| Working set | monitoring (sum) | run | 1.1 GiB | 1.1 GiB |
| Working set | postgres | run | 2.3 GiB | 2.4 GiB |
| Working set | redis | run | 13.2 MiB | 14.0 MiB |
| Working set | scheduler | run | 2.7 MiB | 2.7 MiB |
| Working set | tls | run | 42.8 MiB | 45.8 MiB |
| Working set | worker | run | 1.3 GiB | 2.0 GiB |
| DB pool used | om-app | run | 0 | 0 |
| DB pool used | om-worker | run | 0.2 | 1 |
| DB pool pending | om-app | run | 0 | 0 |
| DB pool pending | om-worker | run | 0 | 0 |
| DB pool wait p95 | om-app | run | 1067 ms | 4125 ms |
| DB pool wait p95 | om-worker | run | 1.0 ms | 1.0 ms |
| Event loop utilization | om-app | run | 62.3% | 90.3% |
| Event loop utilization | om-worker | run | 7.7% | 31.8% |
| Event loop delay p99 | om-app | run | 989 ms | 2456 ms |
| Event loop delay p99 | om-worker | run | 21.5 ms | 22.6 ms |
| V8 heap used | om-app | run | 1.6 GiB | 1.9 GiB |
| V8 heap used | om-worker | run | 616.5 MiB | 999.8 MiB |
| BullMQ active | total | run | 1 | 1 |
| Redis memory | total | run | 7.5 MiB | 7.8 MiB |
| Postgres backends | total | run | 13.3 | 22 |
| Postgres cache hit | total | run | 93.9% | 96.3% |
| Disk busy | total | run | 8.7% | 37.8% |
| CPU steal | total | run | 0.0% | 0.0% |
| Server-side p95 (Caddy) | total | run | 5874 ms | 10.0 s ms |

## 6. Database

- Cache hit ratio: 93.24%; temp files: 0 (0 B); deadlocks: 0; lock waits logged: 0; slow statements (> 500 ms) logged: 15
- Connections at capture: active=1 (max_connections 100)

### Top statements by total time

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -955798750865547464 | 2 | 31.6 s | 15.8 s | 2 | – | `select count(*) as "count" from (select $107 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."dele` |
| 1782381430238645309 | 2 | 16.4 s | 8220 | 2 | – | `select count(*) as "count" from (select $117 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."dele` |
| -7892184462973829065 | 2 | 14.6 s | 7309 | 0 | – | `select "b"."id" as "id", "b"."display_name" as "display_name", "b"."description" as "description", "b"."owner_user_id" as "owner_user_id", "b"."created_by_user_` |
| -1487919719801697460 | 2 | 13.5 s | 6749 | 0 | – | `select "b"."id" as "id", "b"."display_name" as "display_name", "b"."description" as "description", "b"."owner_user_id" as "owner_user_id", "b"."created_by_user_` |
| -744275930277322797 | 3 | 4545 | 1515 | 30 | – | `select "entity_type", "entity_id", "organization_id", count(*) as "match_count" from "search_tokens" where "token_hash" in ($1, $2) and ("search_tokens"."entity` |
| -671810252638409561 | 20 | 2564 | 128 | 284380 | – | `select "c0"."id", "c0"."entity_id" from "customer_addresses" as "c0" where "c0"."latitude" is not null and "c0"."longitude" is not null and "c0"."tenant_id" = $` |
| 7783702588199545481 | 24 | 2397 | 99.9 | 74 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -5380052300774415267 | 16 | 1676 | 105 | 1616 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| -6917138016680690405 | 4 | 1301 | 325 | 150010 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."display_name" as "display_name" from "customer_entitie` |
| -4256603657432147342 | 14 | 1097 | 78.4 | 3 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |

### Top statements by mean time (calls >= 5)

| queryid | Calls | Total ms | Mean ms | Rows | Calls/req | Statement |
|---|---|---|---|---|---|---|
| -671810252638409561 | 20 | 2564 | 128 | 284380 | – | `select "c0"."id", "c0"."entity_id" from "customer_addresses" as "c0" where "c0"."latitude" is not null and "c0"."longitude" is not null and "c0"."tenant_id" = $` |
| -285006527626508308 | 8 | 985 | 123 | 197954 | – | `select "b"."id" as "id", "b"."tenant_id" as "tenant_id", "b"."organization_id" as "organization_id", "b"."title" as "title" from "customer_deals" as "b" left jo` |
| -5380052300774415267 | 16 | 1676 | 105 | 1616 | – | `select "id", "entity_id", "deal_id", "interaction_type", "title", "body", "body_format", "status", "scheduled_at", "occurred_at", "priority", "author_user_id", ` |
| 7783702588199545481 | 24 | 2397 | 99.9 | 74 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15, $16, $1` |
| -4256603657432147342 | 14 | 1097 | 78.4 | 3 | – | `select "deal_id", count(*) as "count" from "customer_interactions" where "deal_id" in ($1) and "organization_id" = $2 and "tenant_id" = $3 and "deleted_at" is n` |
| -1181091310666066486 | 8 | 341 | 42.7 | 32222 | – | `SELECT pipeline_stage AS stage, UPPER(COALESCE(value_currency, $1)) AS currency, COALESCE(SUM(value_amount), $2) AS total, COUNT(*) AS count, owner_user_id FROM` |
| -6809823859587492790 | 16 | 563 | 35.2 | 395924 | – | `select distinct "deal_id" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "deleted_at" is null` |
| 894679385223753169 | 18 | 627 | 34.8 | 1800 | – | `select "b"."id" as "id", "b"."organization_id" as "organization_id", "b"."title" as "title", "b"."status" as "status", "b"."pipeline_id" as "pipeline_id", "b"."` |
| -4963962845502370987 | 16 | 547 | 34.2 | 131333 | – | `select "deal_id", max("transitioned_at") as "last_transition" from "customer_deal_stage_transitions" where "organization_id" = $1 and "tenant_id" = $2 and "dele` |
| 822779725083574839 | 20 | 644 | 32.2 | 274000 | – | `select "c0"."id", "c0"."deal_id" from "customer_deal_companies" as "c0" where "c0"."company_entity_id" in ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $1` |

### Plans

<details><summary>auto_explain 24.7 s ms at 2026-11-30 19:37:56.682 UTC</summary>

```
	Query Text: select count(*) as "count" from (select 1 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."deleted_at" is null and "b"."kind" = $3 and exists (select 1 as "one" from (select 1) as "om_count_seed" left join "entity_indexes" as "ei" on "ei"."entity_type" = $4 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $5 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where ((exists (select 1 as "one" from "search_tokens" as "st_0" where "st_0"."entity_type" = $6 and "st_0"."field" = $7 and "st_0"."entity_id" = "b"."id"::text and "st_0"."token_hash" in ($8, $9, $10, $11, $12) and "st_0"."tenant_id" is not distinct from $13 and "st_0"."organization_id" in ($14) group by "st_0"."entity_id", "st_0"."field" having count(distinct "st_0"."token_hash") >= $15) or exists (select 1 as "one" from "search_tokens" as "st_1" where "st_1"."entity_type" = $16 and "st_1"."field" = $17 and "st_1"."entity_id" = "person_profile"."id"::text and "st_1"."token_hash" in ($18, $19, $20, $21, $22) and "st_1"."tenant_id" is not distinct from $23 and "st_1"."organization_id" in ($24) group by "st_1"."entity_id", "st_1"."field" having count(distinct "st_1"."token_hash") >= $25)) or (exists (select 1 as "one" from "search_tokens" as "st_2" where "st_2"."entity_type" = $26 and "st_2"."field" = $27 and "st_2"."entity_id" = "b"."id"::text and "st_2"."token_hash" in ($28, $29, $30, $31, $32) and "st_2"."tenant_id" is not distinct from $33 and "st_2"."organization_id" in ($34) group by "st_2"."entity_id", "st_2"."field" having count(distinct "st_2"."token_hash") >= $35) or exists (select 1 as "one" from "search_tokens" as "st_3" where "st_3"."entity_type" = $36 and "st_3"."field" = $37 and "st_3"."entity_id" = "person_profile"."id"::text and "st_3"."token_hash" in ($38, $39, $40, $41, $42) and "st_3"."tenant_id" is not distinct from $43 and "st_3"."organization_id" in ($44) group by "st_3"."entity_id", "st_3"."field" having count(distinct "st_3"."token_hash") >= $45)) or (exists (select 1 as "one" from "search_tokens" as "st_4" where "st_4"."entity_type" = $46 and "st_4"."field" = $47 and "st_4"."entity_id" = "b"."id"::text and "st_4"."token_hash" in ($48, $49, $50, $51, $52) and "st_4"."tenant_id" is not distinct from $53 and "st_4"."organization_id" in ($54) group by "st_4"."entity_id", "st_4"."field" having count(distinct "st_4"."token_hash") >= $55) or exists (select 1 as "one" from "search_tokens" as "st_5" where "st_5"."entity_type" = $56 and "st_5"."field" = $57 and "st_5"."entity_id" = "person_profile"."id"::text and "st_5"."token_hash" in ($58, $59, $60, $61, $62) and "st_5"."tenant_id" is not distinct from $63 and "st_5"."organization_id" in ($64) group by "st_5"."entity_id", "st_5"."field" having count(distinct "st_5"."token_hash") >= $65)) or (exists (select 1 as "one" from "search_tokens" as "st_6" where "st_6"."entity_type" = $66 and "st_6"."field" = $67 and "st_6"."entity_id" = "b"."id"::text and "st_6"."token_hash" in ($68, $69, $70, $71, $72) and "st_6"."tenant_id" is not distinct from $73 and "st_6"."organization_id" in ($74) group by "st_6"."entity_id", "st_6"."field" having count(distinct "st_6"."token_hash") >= $75) or exists (select 1 as "one" from "search_tokens" as "st_7" where "st_7"."entity_type" = $76 and "st_7"."field" = $77 and "st_7"."entity_id" = "person_profile"."id"::text and "st_7"."token_hash" in ($78, $79, $80, $81, $82) and "st_7"."tenant_id" is not distinct from $83 and "st_7"."organization_id" in ($84) group by "st_7"."entity_id", "st_7"."field" having count(distinct "st_7"."token_hash") >= $85)) or (exists (select 1 as "one" from "search_tokens" as "st_8" where "st_8"."entity_type" = $86 and "st_8"."field" = $87 and "st_8"."entity_id" = "b"."id"::text and "st_8"."token_hash" in ($88, $89, $90, $91, $92) and "st_8"."tenant_id" is not distinct from $93 and "st_8"."organization_id" in ($94) group by "st_8"."entity_id", "st_8"."field" having count(distinct "st_8"."token_hash") >= $95) or exists (select 1 as "one" from "search_tokens" as "st_9" where "st_9"."entity_type" = $96 and "st_9"."field" = $97 and "st_9"."entity_id" = "person_profile"."id"::text and "st_9"."token_hash" in ($98, $99, $100, $101, $102) and "st_9"."tenant_id" is not distinct from $103 and "st_9"."organization_id" in ($104) group by "st_9"."entity_id", "st_9"."field" having count(distinct "st_9"."token_hash") >= $105)))) limit $106) as "om_count_probe"
	Aggregate  (cost=22825281.83..22825281.84 rows=1 width=8) (actual time=24666.936..24666.942 rows=1 loops=1)
	  Buffers: shared hit=4196233 read=383976 written=546
	  I/O Timings: shared read=17689.730 write=3.301
	  ->  Limit  (cost=0.29..22825156.82 rows=10001 width=4) (actual time=24666.900..24666.906 rows=0 loops=1)
	        Buffers: shared hit=4196233 read=383976 written=546
	        I/O Timings: shared read=17689.730 write=3.301
	        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..39029397.53 rows=17101 width=4) (actual time=23813.111..23813.116 rows=0 loops=1)
	              Index Cond: ((organization_id = 'a01cef22-eca5-41c4-9bea-fb0b10db0a8e'::uuid) AND (tenant_id = '1ec49bf2-fe58-4491-b71d-28cecce60893'::uuid) AND (kind = 'person'::text))
	              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
	              Rows Removed by Filter: 37500
	              Buffers: shared hit=4196233 read=383976 written=546
	              I/O Timings: shared read=17689.730 write=3.301
	              SubPlan 11
	                ->  Nested Loop Left Join  (cost=15.00..1141.03 rows=1 width=0) (actual time=0.634..0.634 rows=0 loops=37500)
	                      Buffers: shared hit=4192814 read=383961 written=546
	                      I/O Timings: shared read=17689.149 write=3.301
	                      InitPlan 1
	                        ->  GroupAggregate  (cost=2.81..2.83 rows=1 width=52) (actual time=0.006..0.006 rows=0 loops=37500)
	                              Filter: (count(DISTINCT st_0.token_hash) >= '5'::bigint)
	                              Buffers: shared hit=149996 read=4
	                              I/O Timings: shared read=0.524
	                              ->  Sort  (cost=2.81..2.82 rows=1 width=113) (actual time=0.006..0.006 rows=0 loops=37500)
	                                    Sort Key: st_0.token_hash
	                                    Sort Method: quicksort  Memory: 25kB
	                                    Buffers: shared hit=149996 read=4
	                                    I/O Timings: shared read=0.524
	                                    ->  Index Scan using search_tokens_entity_idx on search_tokens st_0  (cost=0.57..2.80 rows=1 width=113) (actual time=0.005..0.005 rows=0 loops=37500)
	                                          Index Cond: ((entity_type = 'customers:customer_entity'::text) AND (entity_id = (b.id)::text))
	                                          Filter: ((NOT (tenant_id IS DISTINCT FROM '1ec49bf2-fe58-4491-b71d-28cecce60893'::uuid)) AND (field = 'display_name'::text) AND (organization_id = 'a01cef22-eca5-41c4-9bea-fb0b10db0a8e'::uuid) AND (token_hash = ANY ('{d363ae6c8760efb9403fc9a4e0ad607dd5b833f290b282d72f5cd30486209ac9,35fa83f9c32940aab71471f84f14f78dc3cea3d61bb226cc51d5db106809efa3,10546c1368e410d9d7abbed1fada041a4aceaf045d9
…(truncated)
```
</details>

<details><summary>auto_explain 8593 ms at 2026-11-30 19:41:18.773 UTC</summary>

```
	Query Text: select count(*) as "count" from (select 1 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."deleted_at" is null and "b"."kind" = $3 and exists (select 1 as "one" from (select 1) as "om_count_seed" left join "entity_indexes" as "ei" on "ei"."entity_type" = $4 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $5 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where ((exists (select 1 as "one" from "search_tokens" as "st_0" where "st_0"."entity_type" = $6 and "st_0"."field" = $7 and "st_0"."entity_id" = "b"."id"::text and "st_0"."token_hash" in ($8, $9, $10, $11, $12, $13) and "st_0"."tenant_id" is not distinct from $14 and "st_0"."organization_id" in ($15) group by "st_0"."entity_id", "st_0"."field" having count(distinct "st_0"."token_hash") >= $16) or exists (select 1 as "one" from "search_tokens" as "st_1" where "st_1"."entity_type" = $17 and "st_1"."field" = $18 and "st_1"."entity_id" = "person_profile"."id"::text and "st_1"."token_hash" in ($19, $20, $21, $22, $23, $24) and "st_1"."tenant_id" is not distinct from $25 and "st_1"."organization_id" in ($26) group by "st_1"."entity_id", "st_1"."field" having count(distinct "st_1"."token_hash") >= $27)) or (exists (select 1 as "one" from "search_tokens" as "st_2" where "st_2"."entity_type" = $28 and "st_2"."field" = $29 and "st_2"."entity_id" = "b"."id"::text and "st_2"."token_hash" in ($30, $31, $32, $33, $34, $35) and "st_2"."tenant_id" is not distinct from $36 and "st_2"."organization_id" in ($37) group by "st_2"."entity_id", "st_2"."field" having count(distinct "st_2"."token_hash") >= $38) or exists (select 1 as "one" from "search_tokens" as "st_3" where "st_3"."entity_type" = $39 and "st_3"."field" = $40 and "st_3"."entity_id" = "person_profile"."id"::text and "st_3"."token_hash" in ($41, $42, $43, $44, $45, $46) and "st_3"."tenant_id" is not distinct from $47 and "st_3"."organization_id" in ($48) group by "st_3"."entity_id", "st_3"."field" having count(distinct "st_3"."token_hash") >= $49)) or (exists (select 1 as "one" from "search_tokens" as "st_4" where "st_4"."entity_type" = $50 and "st_4"."field" = $51 and "st_4"."entity_id" = "b"."id"::text and "st_4"."token_hash" in ($52, $53, $54, $55, $56, $57) and "st_4"."tenant_id" is not distinct from $58 and "st_4"."organization_id" in ($59) group by "st_4"."entity_id", "st_4"."field" having count(distinct "st_4"."token_hash") >= $60) or exists (select 1 as "one" from "search_tokens" as "st_5" where "st_5"."entity_type" = $61 and "st_5"."field" = $62 and "st_5"."entity_id" = "person_profile"."id"::text and "st_5"."token_hash" in ($63, $64, $65, $66, $67, $68) and "st_5"."tenant_id" is not distinct from $69 and "st_5"."organization_id" in ($70) group by "st_5"."entity_id", "st_5"."field" having count(distinct "st_5"."token_hash") >= $71)) or (exists (select 1 as "one" from "search_tokens" as "st_6" where "st_6"."entity_type" = $72 and "st_6"."field" = $73 and "st_6"."entity_id" = "b"."id"::text and "st_6"."token_hash" in ($74, $75, $76, $77, $78, $79) and "st_6"."tenant_id" is not distinct from $80 and "st_6"."organization_id" in ($81) group by "st_6"."entity_id", "st_6"."field" having count(distinct "st_6"."token_hash") >= $82) or exists (select 1 as "one" from "search_tokens" as "st_7" where "st_7"."entity_type" = $83 and "st_7"."field" = $84 and "st_7"."entity_id" = "person_profile"."id"::text and "st_7"."token_hash" in ($85, $86, $87, $88, $89, $90) and "st_7"."tenant_id" is not distinct from $91 and "st_7"."organization_id" in ($92) group by "st_7"."entity_id", "st_7"."field" having count(distinct "st_7"."token_hash") >= $93)) or (exists (select 1 as "one" from "search_tokens" as "st_8" where "st_8"."entity_type" = $94 and "st_8"."field" = $95 and "st_8"."entity_id" = "b"."id"::text and "st_8"."token_hash" in ($96, $97, $98, $99, $100, $101) and "st_8"."tenant_id" is not distinct from $102 and "st_8"."organization_id" in ($103) group by "st_8"."entity_id", "st_8"."field" having count(distinct "st_8"."token_hash") >= $104) or exists (select 1 as "one" from "search_tokens" as "st_9" where "st_9"."entity_type" = $105 and "st_9"."field" = $106 and "st_9"."entity_id" = "person_profile"."id"::text and "st_9"."token_hash" in ($107, $108, $109, $110, $111, $112) and "st_9"."tenant_id" is not distinct from $113 and "st_9"."organization_id" in ($114) group by "st_9"."entity_id", "st_9"."field" having count(distinct "st_9"."token_hash") >= $115)))) limit $116) as "om_count_probe"
	Aggregate  (cost=25373729.85..25373729.86 rows=1 width=8) (actual time=8592.484..8592.492 rows=1 loops=1)
	  Buffers: shared hit=4598791 read=316620 dirtied=44 written=1192
	  I/O Timings: shared read=1123.678 write=6.052
	  ->  Limit  (cost=0.29..25373604.83 rows=10001 width=4) (actual time=8592.448..8592.455 rows=0 loops=1)
	        Buffers: shared hit=4598791 read=316620 dirtied=44 written=1192
	        I/O Timings: shared read=1123.678 write=6.052
	        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..43409896.68 rows=17110 width=4) (actual time=7675.039..7675.045 rows=0 loops=1)
	              Index Cond: ((organization_id = 'a01cef22-eca5-41c4-9bea-fb0b10db0a8e'::uuid) AND (tenant_id = '1ec49bf2-fe58-4491-b71d-28cecce60893'::uuid) AND (kind = 'person'::text))
	              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
	              Rows Removed by Filter: 37503
	              Buffers: shared hit=4598791 read=316620 dirtied=44 written=1192
	              I/O Timings: shared read=1123.678 write=6.052
	              SubPlan 11
	                ->  Nested Loop Left Join  (cost=15.15..1268.44 rows=1 width=0) (actual time=0.204..0.204 rows=0 loops=37503)
	                      Buffers: shared hit=4595679 read=316287 dirtied=44 written=1192
	                      I/O Timings: shared read=1122.589 write=6.052
	                      InitPlan 1
	                        ->  GroupAggregate  (cost=2.81..2.83 rows=1 width=52) (actual time=0.005..0.005 rows=0 loops=37503)
	                              Filter: (count(DISTINCT st_0.token_hash) >= '6'::bigint)
	                              Buffers: shared hit=150022 read=61 dirtied=19
	                              I/O Timings: shared read=0.107
	                              ->  Sort  (cost=2.81..2.82 rows=1 width=113) (actual time=0.005..0.005 rows=0 loops=37503)
	                                    Sort Key: st_0.token_hash
	                                    Sort Method: quicksort  Memory: 25kB
	                                    Buffers: shared hit=150022 read=61 dirtied=19
	                                    I/O Timings: shared read=0.107
	                                    ->  Index Scan using search_tokens_entity_idx on search_tokens st_0  (cost=0.57..2.80 rows=1 width=113) (actual time=0.005..0.005 rows=0 loops=37503)
	                                          Index Cond: ((entity_type = 'customers:customer_entity'::text) AND (entity_id = (b.id)::text))
	                                          Filter: ((NOT (tenant_id IS DISTINCT FROM '1ec49bf2-fe58-4491-b71d-28cecce60893'::uuid)) AND (field = 'display_name'::text) AND (organization_id = 'a01cef22-eca5-41c4-9bea-fb0b10db0a8e'::uuid) AND (token_hash = ANY ('{0a8962c3e8cee0e67a368656dee7917dbe665135595b1387202
…(truncated)
```
</details>

<details><summary>auto_explain 7848 ms at 2026-11-30 19:39:00.226 UTC</summary>

```
	Query Text: select count(*) as "count" from (select 1 as "one" from "customer_entities" as "b" where "b"."organization_id" in ($1) and "b"."tenant_id" = $2 and "b"."deleted_at" is null and "b"."kind" = $3 and exists (select 1 as "one" from (select 1) as "om_count_seed" left join "entity_indexes" as "ei" on "ei"."entity_type" = $4 and "ei"."entity_id" = ("b"."id"::text) and "ei"."organization_id" = "b"."organization_id" and "ei"."organization_id" is not null and "ei"."tenant_id" = "b"."tenant_id" and "ei"."tenant_id" is not null and "ei"."deleted_at" is null left join "customer_people" as "person_profile" on "person_profile"."entity_id" = "b"."id" left join "entity_indexes" as "ei_person_profile" on "ei_person_profile"."entity_type" = $5 and "ei_person_profile"."entity_id" = ("person_profile"."id"::text) and "ei_person_profile"."organization_id" = "b"."organization_id" and "ei_person_profile"."organization_id" is not null and "ei_person_profile"."tenant_id" = "b"."tenant_id" and "ei_person_profile"."tenant_id" is not null and "ei_person_profile"."deleted_at" is null where ((exists (select 1 as "one" from "search_tokens" as "st_0" where "st_0"."entity_type" = $6 and "st_0"."field" = $7 and "st_0"."entity_id" = "b"."id"::text and "st_0"."token_hash" in ($8, $9, $10, $11, $12, $13) and "st_0"."tenant_id" is not distinct from $14 and "st_0"."organization_id" in ($15) group by "st_0"."entity_id", "st_0"."field" having count(distinct "st_0"."token_hash") >= $16) or exists (select 1 as "one" from "search_tokens" as "st_1" where "st_1"."entity_type" = $17 and "st_1"."field" = $18 and "st_1"."entity_id" = "person_profile"."id"::text and "st_1"."token_hash" in ($19, $20, $21, $22, $23, $24) and "st_1"."tenant_id" is not distinct from $25 and "st_1"."organization_id" in ($26) group by "st_1"."entity_id", "st_1"."field" having count(distinct "st_1"."token_hash") >= $27)) or (exists (select 1 as "one" from "search_tokens" as "st_2" where "st_2"."entity_type" = $28 and "st_2"."field" = $29 and "st_2"."entity_id" = "b"."id"::text and "st_2"."token_hash" in ($30, $31, $32, $33, $34, $35) and "st_2"."tenant_id" is not distinct from $36 and "st_2"."organization_id" in ($37) group by "st_2"."entity_id", "st_2"."field" having count(distinct "st_2"."token_hash") >= $38) or exists (select 1 as "one" from "search_tokens" as "st_3" where "st_3"."entity_type" = $39 and "st_3"."field" = $40 and "st_3"."entity_id" = "person_profile"."id"::text and "st_3"."token_hash" in ($41, $42, $43, $44, $45, $46) and "st_3"."tenant_id" is not distinct from $47 and "st_3"."organization_id" in ($48) group by "st_3"."entity_id", "st_3"."field" having count(distinct "st_3"."token_hash") >= $49)) or (exists (select 1 as "one" from "search_tokens" as "st_4" where "st_4"."entity_type" = $50 and "st_4"."field" = $51 and "st_4"."entity_id" = "b"."id"::text and "st_4"."token_hash" in ($52, $53, $54, $55, $56, $57) and "st_4"."tenant_id" is not distinct from $58 and "st_4"."organization_id" in ($59) group by "st_4"."entity_id", "st_4"."field" having count(distinct "st_4"."token_hash") >= $60) or exists (select 1 as "one" from "search_tokens" as "st_5" where "st_5"."entity_type" = $61 and "st_5"."field" = $62 and "st_5"."entity_id" = "person_profile"."id"::text and "st_5"."token_hash" in ($63, $64, $65, $66, $67, $68) and "st_5"."tenant_id" is not distinct from $69 and "st_5"."organization_id" in ($70) group by "st_5"."entity_id", "st_5"."field" having count(distinct "st_5"."token_hash") >= $71)) or (exists (select 1 as "one" from "search_tokens" as "st_6" where "st_6"."entity_type" = $72 and "st_6"."field" = $73 and "st_6"."entity_id" = "b"."id"::text and "st_6"."token_hash" in ($74, $75, $76, $77, $78, $79) and "st_6"."tenant_id" is not distinct from $80 and "st_6"."organization_id" in ($81) group by "st_6"."entity_id", "st_6"."field" having count(distinct "st_6"."token_hash") >= $82) or exists (select 1 as "one" from "search_tokens" as "st_7" where "st_7"."entity_type" = $83 and "st_7"."field" = $84 and "st_7"."entity_id" = "person_profile"."id"::text and "st_7"."token_hash" in ($85, $86, $87, $88, $89, $90) and "st_7"."tenant_id" is not distinct from $91 and "st_7"."organization_id" in ($92) group by "st_7"."entity_id", "st_7"."field" having count(distinct "st_7"."token_hash") >= $93)) or (exists (select 1 as "one" from "search_tokens" as "st_8" where "st_8"."entity_type" = $94 and "st_8"."field" = $95 and "st_8"."entity_id" = "b"."id"::text and "st_8"."token_hash" in ($96, $97, $98, $99, $100, $101) and "st_8"."tenant_id" is not distinct from $102 and "st_8"."organization_id" in ($103) group by "st_8"."entity_id", "st_8"."field" having count(distinct "st_8"."token_hash") >= $104) or exists (select 1 as "one" from "search_tokens" as "st_9" where "st_9"."entity_type" = $105 and "st_9"."field" = $106 and "st_9"."entity_id" = "person_profile"."id"::text and "st_9"."token_hash" in ($107, $108, $109, $110, $111, $112) and "st_9"."tenant_id" is not distinct from $113 and "st_9"."organization_id" in ($114) group by "st_9"."entity_id", "st_9"."field" having count(distinct "st_9"."token_hash") >= $115)))) limit $116) as "om_count_probe"
	Aggregate  (cost=25371179.67..25371179.68 rows=1 width=8) (actual time=7847.740..7847.748 rows=1 loops=1)
	  Buffers: shared hit=4563467 read=313931 written=4
	  I/O Timings: shared read=796.570 write=0.069
	  ->  Limit  (cost=0.29..25371054.65 rows=10001 width=4) (actual time=7847.701..7847.708 rows=0 loops=1)
	        Buffers: shared hit=4563467 read=313931 written=4
	        I/O Timings: shared read=796.570 write=0.069
	        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..43382702.09 rows=17101 width=4) (actual time=6937.008..6937.014 rows=0 loops=1)
	              Index Cond: ((organization_id = 'a01cef22-eca5-41c4-9bea-fb0b10db0a8e'::uuid) AND (tenant_id = '1ec49bf2-fe58-4491-b71d-28cecce60893'::uuid) AND (kind = 'person'::text))
	              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
	              Rows Removed by Filter: 37501
	              Buffers: shared hit=4563467 read=313931 written=4
	              I/O Timings: shared read=796.570 write=0.069
	              SubPlan 11
	                ->  Nested Loop Left Join  (cost=15.02..1268.31 rows=1 width=0) (actual time=0.184..0.184 rows=0 loops=37501)
	                      Buffers: shared hit=4560123 read=313838 written=4
	                      I/O Timings: shared read=795.921 write=0.069
	                      InitPlan 1
	                        ->  GroupAggregate  (cost=2.81..2.83 rows=1 width=52) (actual time=0.005..0.005 rows=0 loops=37501)
	                              Filter: (count(DISTINCT st_0.token_hash) >= '6'::bigint)
	                              Buffers: shared hit=150010 read=19
	                              I/O Timings: shared read=0.051
	                              ->  Sort  (cost=2.81..2.82 rows=1 width=113) (actual time=0.005..0.005 rows=0 loops=37501)
	                                    Sort Key: st_0.token_hash
	                                    Sort Method: quicksort  Memory: 25kB
	                                    Buffers: shared hit=150010 read=19
	                                    I/O Timings: shared read=0.051
	                                    ->  Index Scan using search_tokens_entity_idx on search_tokens st_0  (cost=0.57..2.80 rows=1 width=113) (actual time=0.005..0.005 rows=0 loops=37501)
	                                          Index Cond: ((entity_type = 'customers:customer_entity'::text) AND (entity_id = (b.id)::text))
	                                          Filter: ((NOT (tenant_id IS DISTINCT FROM '1ec49bf2-fe58-4491-b71d-28cecce60893'::uuid)) AND (field = 'display_name'::text) AND (organization_id = 'a01cef22-eca5-41c4-9bea-fb0b10db0a8e'::uuid) AND (token_hash = ANY ('{97175c9b60787e987cfd2a30f7db8109f62b3f35b6579e467a0a6ca76304a6df,5bb211c8ffda5d3095641bf523edc399c89998c85ae873950a01a7bd3e44a9a0,2f6
…(truncated)
```
</details>

<details><summary>generic plan for queryid -955798750865547464</summary>

```
Aggregate  (cost=48084.54..48084.55 rows=1 width=8)
  ->  Limit  (cost=0.29..48082.62 rows=153 width=32)
        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..480509.36 rows=1529 width=32)
              Index Cond: ((organization_id = $1) AND (tenant_id = $2) AND (kind = $3))
              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
              SubPlan 11
                ->  Nested Loop Left Join  (cost=75.58..156.73 rows=1 width=0)
                      InitPlan 1
                        ->  GroupAggregate  (cost=0.56..14.89 rows=1 width=80)
                              Filter: (count(DISTINCT st_0.token_hash) >= $15)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_0  (cost=0.56..14.87 rows=1 width=113)
                                    Index Cond: ((entity_type = $6) AND (field = $7) AND (token_hash = ANY (ARRAY[$8, $9, $10, $11, $12])) AND (organization_id = $14))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $13)) AND (entity_id = (b.id)::text))
                      InitPlan 3
                        ->  GroupAggregate  (cost=0.56..14.89 rows=1 width=80)
                              Filter: (count(DISTINCT st_2.token_hash) >= $35)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_2  (cost=0.56..14.87 rows=1 width=113)
                                    Index Cond: ((entity_type = $26) AND (field = $27) AND (token_hash = ANY (ARRAY[$28, $29, $30, $31, $32])) AND (organization_id = $34))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $33)) AND (entity_id = (b.id)::text))
                      InitPlan 5
                        ->  GroupAggregate  (cost=0.56..14.89 rows=1 width=80)
                              Filter: (count(DISTINCT st_4.token_hash) >= $55)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_4  (cost=0.56..14.87 rows=1 width=113)
                                    Index Cond: ((entity_type = $46) AND (field = $47) AND (token_hash = ANY (ARRAY[$48, $49, $50, $51, $52])) AND (organization_id = $54))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $53)) AND (entity_id = (b.id)::text))
                      InitPlan 7
                        ->  GroupAggregate  (cost=0.56..14.89 rows=1 width=80)
                              Filter: (count(DISTINCT st_6.token_hash) >= $75)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_6  (cost=0.56..14.87 rows=1 width=113)
                                    Index Cond: ((entity_type = $66) AND (field = $67) AND (token_hash = ANY (ARRAY[$68, $69, $70, $71, $72])) AND (organization_id = $74))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $73)) AND (entity_id = (b.id)::text))
                      InitPlan 9
                        ->  GroupAggregate  (cost=0.56..14.89 rows=1 width=80)
                              Filter: (count(DISTINCT st_8.token_hash) >= $95)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_8  (cost=0.56..14.87 rows=1 width=113)
                                    Index Cond: ((entity_type = $86) AND (field = $87) AND (token_hash = ANY (ARRAY[$88, $89, $90, $91, $92])) AND (organization_id = $94))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $93)) AND (entity_id = (b.id)::text))
                      ->  Nested Loop Left Join  (cost=0.71..79.63 rows=1 width=16)
                            Filter: ((InitPlan 1).col1 OR EXISTS(SubPlan 2) OR (InitPlan 3).col1 OR EXISTS(SubPlan 4) OR (InitPlan 5).col1 OR EXISTS(SubPlan 6) OR (InitPlan 7).col1 OR EXISTS(SubPlan 8) OR (InitPlan 9).col1 OR EXISTS(SubPlan 10))
                            ->  Nested Loop Left Join  (cost=0.42..2.67 rows=1 width=0)
                                  ->  Result  (cost=0.00..0.01 rows=1 width=0)
                                  ->  Index Scan using entity_indexes_type_entity_org_coalesced_unique on entity_indexes ei  (cost=0.42..2.65 rows=1 width=0)
                                        Index Cond: ((entity_type = $4) AND (entity_id = (b.id)::text))
                                        Filter: ((organization_id IS NOT NULL) AND (tenant_id IS NOT NULL) AND (deleted_at IS NULL) AND (organization_id = b.organization_id) AND (tenant_id = b.tenant_id))
                            ->  Index Scan using idx_customer_people_entity_id on customer_people person_profile  (cost=0.29..2.51 rows=1 width=16)
                                  Index Cond: (entity_id = b.id)
                            SubPlan 2
                              ->  GroupAggregate  (cost=0.56..14.89 rows=1 width=80)
                                    Filter: (count(DISTINCT st_1.token_hash) >= $25)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_1  (cost=0.56..14.87 rows=1 width=113)
                                          Index Cond: ((entity_type = $16) AND (field = $17) AND (token_hash = ANY (ARRAY[$18, $19, $20, $21, $22])) AND (organization_id = $24))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $23)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 4
                              ->  GroupAggregate  (cost=0.56..14.89 rows=1 width=80)
                                    Filter: (count(DISTINCT st_3.token_hash) >= $45)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_3  (cost=0.56..14.87 rows=1 width=113)
                                          Index Cond: ((entity_type = $36) AND (field = $37) AND (token_hash = ANY (ARRAY[$38, $39, $40, $41, $42])) AND (organization_id = $44))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $43)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 6
                              ->  GroupAggregate  (cost=0.56..14.89 rows=1 width=80)
                                    Filter: (count(DISTINCT st_5.token_hash) >= $65)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_5  (cost=0.56..14.87 rows=1 width=113)
                                          Index Cond: ((entity_type = $56) AND (field = $57) AND (token_hash = ANY (ARRAY[$58, $59, $60, $61, $62])) AND (organization_id = $64))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $63)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 8
                              ->  GroupAggregate  (cost=0.56..14.89 rows=1 width=80)
                                    Filter: (count(DISTINCT st_7.token_hash) >= $85)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_7  (cost=0.56..14.87 rows=1 width=113)
                                          Index Cond: ((entity_type = $76) AND (field = $77) AND (token_hash = ANY (ARRAY[$78, $79, $80, $81, $82])) AND (organization_id = $84))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $83)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 10
                              ->  GroupAggregate  (cost=0.56..14.89 rows=1 width=80)
                                    Filter: (count(DISTINCT st_9.token_hash) >= $105)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_9  (cost=0.56..14.87 rows=1 width=113)
                                          Index Cond: ((entity_type = $96) AND (field = $97) AND (token_hash = ANY (ARRAY[$98, $99, $100, $101, $102])) AND (organization_id = $104))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $103)) AND (entity_id = (person_profile.id)::text))
                      ->  Index Scan using entity_indexes_type_entity_org_coalesced_unique on entity_indexes ei_person_profile  (cost=0.42..2.65 rows=1 width=37)
                            Index Cond: ((entity_type = $5) AND (entity_id = (person_profile.id)::text))
                            Filter: ((organization_id IS NOT NULL) AND (tenant_id IS NOT NULL) AND (deleted_at IS NULL) AND (organization_id = b.organization_id) AND (tenant_id = b.tenant_id))
```
</details>

<details><summary>generic plan for queryid 1782381430238645309</summary>

```
Aggregate  (cost=56501.36..56501.37 rows=1 width=8)
  ->  Limit  (cost=0.29..56499.44 rows=153 width=32)
        ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..564622.55 rows=1529 width=32)
              Index Cond: ((organization_id = $1) AND (tenant_id = $2) AND (kind = $3))
              Filter: ((deleted_at IS NULL) AND EXISTS(SubPlan 11))
              SubPlan 11
                ->  Nested Loop Left Join  (cost=89.33..184.23 rows=1 width=0)
                      InitPlan 1
                        ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                              Filter: (count(DISTINCT st_0.token_hash) >= $16)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_0  (cost=0.56..17.62 rows=1 width=113)
                                    Index Cond: ((entity_type = $6) AND (field = $7) AND (token_hash = ANY (ARRAY[$8, $9, $10, $11, $12, $13])) AND (organization_id = $15))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $14)) AND (entity_id = (b.id)::text))
                      InitPlan 3
                        ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                              Filter: (count(DISTINCT st_2.token_hash) >= $38)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_2  (cost=0.56..17.62 rows=1 width=113)
                                    Index Cond: ((entity_type = $28) AND (field = $29) AND (token_hash = ANY (ARRAY[$30, $31, $32, $33, $34, $35])) AND (organization_id = $37))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $36)) AND (entity_id = (b.id)::text))
                      InitPlan 5
                        ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                              Filter: (count(DISTINCT st_4.token_hash) >= $60)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_4  (cost=0.56..17.62 rows=1 width=113)
                                    Index Cond: ((entity_type = $50) AND (field = $51) AND (token_hash = ANY (ARRAY[$52, $53, $54, $55, $56, $57])) AND (organization_id = $59))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $58)) AND (entity_id = (b.id)::text))
                      InitPlan 7
                        ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                              Filter: (count(DISTINCT st_6.token_hash) >= $82)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_6  (cost=0.56..17.62 rows=1 width=113)
                                    Index Cond: ((entity_type = $72) AND (field = $73) AND (token_hash = ANY (ARRAY[$74, $75, $76, $77, $78, $79])) AND (organization_id = $81))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $80)) AND (entity_id = (b.id)::text))
                      InitPlan 9
                        ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                              Filter: (count(DISTINCT st_8.token_hash) >= $104)
                              ->  Index Scan using search_tokens_lookup_idx on search_tokens st_8  (cost=0.56..17.62 rows=1 width=113)
                                    Index Cond: ((entity_type = $94) AND (field = $95) AND (token_hash = ANY (ARRAY[$96, $97, $98, $99, $100, $101])) AND (organization_id = $103))
                                    Filter: ((NOT (tenant_id IS DISTINCT FROM $102)) AND (entity_id = (b.id)::text))
                      ->  Nested Loop Left Join  (cost=0.71..93.38 rows=1 width=16)
                            Filter: ((InitPlan 1).col1 OR EXISTS(SubPlan 2) OR (InitPlan 3).col1 OR EXISTS(SubPlan 4) OR (InitPlan 5).col1 OR EXISTS(SubPlan 6) OR (InitPlan 7).col1 OR EXISTS(SubPlan 8) OR (InitPlan 9).col1 OR EXISTS(SubPlan 10))
                            ->  Nested Loop Left Join  (cost=0.42..2.67 rows=1 width=0)
                                  ->  Result  (cost=0.00..0.01 rows=1 width=0)
                                  ->  Index Scan using entity_indexes_type_entity_org_coalesced_unique on entity_indexes ei  (cost=0.42..2.65 rows=1 width=0)
                                        Index Cond: ((entity_type = $4) AND (entity_id = (b.id)::text))
                                        Filter: ((organization_id IS NOT NULL) AND (tenant_id IS NOT NULL) AND (deleted_at IS NULL) AND (organization_id = b.organization_id) AND (tenant_id = b.tenant_id))
                            ->  Index Scan using idx_customer_people_entity_id on customer_people person_profile  (cost=0.29..2.51 rows=1 width=16)
                                  Index Cond: (entity_id = b.id)
                            SubPlan 2
                              ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                    Filter: (count(DISTINCT st_1.token_hash) >= $27)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_1  (cost=0.56..17.62 rows=1 width=113)
                                          Index Cond: ((entity_type = $17) AND (field = $18) AND (token_hash = ANY (ARRAY[$19, $20, $21, $22, $23, $24])) AND (organization_id = $26))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $25)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 4
                              ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                    Filter: (count(DISTINCT st_3.token_hash) >= $49)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_3  (cost=0.56..17.62 rows=1 width=113)
                                          Index Cond: ((entity_type = $39) AND (field = $40) AND (token_hash = ANY (ARRAY[$41, $42, $43, $44, $45, $46])) AND (organization_id = $48))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $47)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 6
                              ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                    Filter: (count(DISTINCT st_5.token_hash) >= $71)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_5  (cost=0.56..17.62 rows=1 width=113)
                                          Index Cond: ((entity_type = $61) AND (field = $62) AND (token_hash = ANY (ARRAY[$63, $64, $65, $66, $67, $68])) AND (organization_id = $70))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $69)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 8
                              ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                    Filter: (count(DISTINCT st_7.token_hash) >= $93)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_7  (cost=0.56..17.62 rows=1 width=113)
                                          Index Cond: ((entity_type = $83) AND (field = $84) AND (token_hash = ANY (ARRAY[$85, $86, $87, $88, $89, $90])) AND (organization_id = $92))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $91)) AND (entity_id = (person_profile.id)::text))
                            SubPlan 10
                              ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                    Filter: (count(DISTINCT st_9.token_hash) >= $115)
                                    ->  Index Scan using search_tokens_lookup_idx on search_tokens st_9  (cost=0.56..17.62 rows=1 width=113)
                                          Index Cond: ((entity_type = $105) AND (field = $106) AND (token_hash = ANY (ARRAY[$107, $108, $109, $110, $111, $112])) AND (organization_id = $114))
                                          Filter: ((NOT (tenant_id IS DISTINCT FROM $113)) AND (entity_id = (person_profile.id)::text))
                      ->  Index Scan using entity_indexes_type_entity_org_coalesced_unique on entity_indexes ei_person_profile  (cost=0.42..2.65 rows=1 width=37)
                            Index Cond: ((entity_type = $5) AND (entity_id = (person_profile.id)::text))
                            Filter: ((organization_id IS NOT NULL) AND (tenant_id IS NOT NULL) AND (deleted_at IS NULL) AND (organization_id = b.organization_id) AND (tenant_id = b.tenant_id))
```
</details>

<details><summary>generic plan for queryid -7892184462973829065</summary>

```
Limit  (cost=7118.00..7118.77 rows=306 width=743)
  ->  Sort  (cost=7117.24..7124.87 rows=3055 width=743)
        Sort Key: b.id
        ->  Hash Left Join  (cost=2675.26..6940.40 rows=3055 width=743)
              Hash Cond: ((person_profile.id)::text = ei_person_profile.entity_id)
              ->  Hash Left Join  (cost=1975.47..6129.80 rows=3055 width=1537)
                    Hash Cond: ((b.id)::text = ei.entity_id)
                    ->  Hash Right Join  (cost=1275.68..5410.86 rows=3055 width=663)
                          Hash Cond: (person_profile.entity_id = b.id)
                          Filter: (EXISTS(SubPlan 1) OR EXISTS(SubPlan 2) OR EXISTS(SubPlan 3) OR EXISTS(SubPlan 4) OR EXISTS(SubPlan 5) OR EXISTS(SubPlan 6) OR EXISTS(SubPlan 7) OR EXISTS(SubPlan 8) OR EXISTS(SubPlan 9) OR EXISTS(SubPlan 10))
                          ->  Seq Scan on customer_people person_profile  (cost=0.00..3850.50 rows=41250 width=32)
                          ->  Hash  (cost=1237.45..1237.45 rows=3058 width=647)
                                ->  Index Scan using customer_entities_org_tenant_kind_idx on customer_entities b  (cost=0.29..1237.45 rows=3058 width=647)
                                      Index Cond: ((organization_id = $15) AND (tenant_id = $16) AND (kind = $17))
                                      Filter: (deleted_at IS NULL)
                          SubPlan 1
                            ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                  Filter: (count(DISTINCT st_10.token_hash) >= $28)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_10  (cost=0.56..17.62 rows=1 width=113)
                                        Index Cond: ((entity_type = $18) AND (field = $19) AND (token_hash = ANY (ARRAY[$20, $21, $22, $23, $24, $25])) AND (organization_id = $27))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $26)) AND (entity_id = (b.id)::text))
                          SubPlan 2
                            ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                  Filter: (count(DISTINCT st_11.token_hash) >= $39)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_11  (cost=0.56..17.62 rows=1 width=113)
                                        Index Cond: ((entity_type = $29) AND (field = $30) AND (token_hash = ANY (ARRAY[$31, $32, $33, $34, $35, $36])) AND (organization_id = $38))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $37)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 3
                            ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                  Filter: (count(DISTINCT st_12.token_hash) >= $50)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_12  (cost=0.56..17.62 rows=1 width=113)
                                        Index Cond: ((entity_type = $40) AND (field = $41) AND (token_hash = ANY (ARRAY[$42, $43, $44, $45, $46, $47])) AND (organization_id = $49))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $48)) AND (entity_id = (b.id)::text))
                          SubPlan 4
                            ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                  Filter: (count(DISTINCT st_13.token_hash) >= $61)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_13  (cost=0.56..17.62 rows=1 width=113)
                                        Index Cond: ((entity_type = $51) AND (field = $52) AND (token_hash = ANY (ARRAY[$53, $54, $55, $56, $57, $58])) AND (organization_id = $60))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $59)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 5
                            ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                  Filter: (count(DISTINCT st_14.token_hash) >= $72)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_14  (cost=0.56..17.62 rows=1 width=113)
                                        Index Cond: ((entity_type = $62) AND (field = $63) AND (token_hash = ANY (ARRAY[$64, $65, $66, $67, $68, $69])) AND (organization_id = $71))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $70)) AND (entity_id = (b.id)::text))
                          SubPlan 6
                            ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                  Filter: (count(DISTINCT st_15.token_hash) >= $83)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_15  (cost=0.56..17.62 rows=1 width=113)
                                        Index Cond: ((entity_type = $73) AND (field = $74) AND (token_hash = ANY (ARRAY[$75, $76, $77, $78, $79, $80])) AND (organization_id = $82))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $81)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 7
                            ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                  Filter: (count(DISTINCT st_16.token_hash) >= $94)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_16  (cost=0.56..17.62 rows=1 width=113)
                                        Index Cond: ((entity_type = $84) AND (field = $85) AND (token_hash = ANY (ARRAY[$86, $87, $88, $89, $90, $91])) AND (organization_id = $93))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $92)) AND (entity_id = (b.id)::text))
                          SubPlan 8
                            ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                  Filter: (count(DISTINCT st_17.token_hash) >= $105)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_17  (cost=0.56..17.62 rows=1 width=113)
                                        Index Cond: ((entity_type = $95) AND (field = $96) AND (token_hash = ANY (ARRAY[$97, $98, $99, $100, $101, $102])) AND (organization_id = $104))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $103)) AND (entity_id = (person_profile.id)::text))
                          SubPlan 9
                            ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                  Filter: (count(DISTINCT st_18.token_hash) >= $116)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_18  (cost=0.56..17.62 rows=1 width=113)
                                        Index Cond: ((entity_type = $106) AND (field = $107) AND (token_hash = ANY (ARRAY[$108, $109, $110, $111, $112, $113])) AND (organization_id = $115))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $114)) AND (entity_id = (b.id)::text))
                          SubPlan 10
                            ->  GroupAggregate  (cost=0.56..17.64 rows=1 width=80)
                                  Filter: (count(DISTINCT st_19.token_hash) >= $127)
                                  ->  Index Scan using search_tokens_lookup_idx on search_tokens st_19  (cost=0.56..17.62 rows=1 width=113)
                                        Index Cond: ((entity_type = $117) AND (field = $118) AND (token_hash = ANY (ARRAY[$119, $120, $121, $122, $123, $124])) AND (organization_id = $126))
                                        Filter: ((NOT (tenant_id IS DISTINCT FROM $125)) AND (entity_id = (person_profile.id)::text))
                    ->  Hash  (cost=696.52..696.52 rows=262 width=943)
                          ->  Bitmap Heap Scan on entity_indexes ei  (cost=407.85..696.52 rows=262 width=943)
                                Recheck Cond: ((entity_type = $13) AND (tenant_id IS NOT NULL) AND (tenant_id = $16) AND (organization_id IS NOT NULL) AND (organization_id = $15))
                                Filter: (deleted_at IS NULL)
                                ->  BitmapAnd  (cost=407.85..407.85 rows=262 width=0)
                                      ->  Bitmap Index Scan on entity_indexes_type_tenant_idx  (cost=0.00..16.02 rows=1072 width=0)
                                            Index Cond: ((entity_type = $13) AND (tenant_id IS NOT NULL) AND (tenant_id = $16))
                                      ->  Bitmap Index Scan on entity_indexes_org_idx  (cost=0.00..391.45 rows=34605 width=0)
                                            Index Cond: ((organization_id IS NOT NULL) AND (organization_id = $15))
              ->  Hash  (cost=696.52..696.52 rows=262 width=943)
                    ->  Bitmap Heap Scan on entity_indexes ei_person_profile  (cost=407.85..696.52 rows=262 width=943)
                          Recheck Cond: ((entity_type = $14) AND (tenant_id IS NOT NULL) AND (tenant_id = $16) AND (organization_id IS NOT NULL) AND (organization_id = $15))
                          Filter: (deleted_at IS NULL)
                          ->  BitmapAnd  (cost=407.85..407.85 rows=262 width=0)
                                ->  Bitmap Index Scan on entity_indexes_type_tenant_idx  (cost=0.00..16.02 rows=1072 width=0)
                                      Index Cond: ((entity_type = $14) AND (tenant_id IS NOT NULL) AND (tenant_id = $16))
                                ->  Bitmap Index Scan on entity_indexes_org_idx  (cost=0.00..391.45 rows=34605 width=0)
                                      Index Cond: ((organization_id IS NOT NULL) AND (organization_id = $15))
```
</details>

### Lock waits

_No data._

## 7. Findings

Candidates ranked by p95 (rank finally by latency share × traffic share during the round analysis):

1. `search.list:noHit` p95 32.7 s ms over 4 samples. Evidence, code location (`file:line`), mechanism and P1/P2/P3 recommendation: _to be filled in the round analysis._
2. `heavy.deals.map:page` p95 14.4 s ms over 20 samples. Evidence, code location (`file:line`), mechanism and P1/P2/P3 recommendation: _to be filled in the round analysis._
3. `people.list:perspectives` p95 10.5 s ms over 5 samples. Evidence, code location (`file:line`), mechanism and P1/P2/P3 recommendation: _to be filled in the round analysis._

## 8. Limitations of this run

- Protocol VUs do not hold SSE connections (core k6 has no EventSource); only browser VUs do, so SSE fan-out is under-represented.
- App runtime metrics (pool, event loop, heap) are exported by the OTLP metric reader every 60 s (the telemetry package builds the reader without an interval), so short spikes are averaged. The pool gauges are point samples at export time and can read 0 while the pool is saturated in between; use `DB pool wait p95`, `Postgres backends` and app `timeout exceeded when trying to connect` errors for pool saturation.
- Seeded records have no action_logs history; the changelog tab is sparse for them.
- The generator reaches the SUT over the internet (RTT p50 74.03 ms before the run): every k6 sample includes that path and its jitter. Runs are comparable only from the same generator location and connection.
