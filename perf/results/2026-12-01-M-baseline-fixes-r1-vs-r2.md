# Compare 2026-12-01-M-baseline-fixes-r1 → 2026-12-01-M-baseline-fixes-r2

## Steps

| Step | VUs | Read p95 a | Read p95 b | Δ | Req/s a | Req/s b |
|---|---|---|---|---|---|---|
| baseline | 1 | 466 | 414 | -11.2% | 3.6 | 3.8 |

## Tags (all measured steps)

| Tag | p50 a | p50 b | Δ p50 | p95 a | p95 b | Δ p95 | n a | n b | Note |
|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | 135 | 129 | -4.7% | 261 | 209 | -20.0% | 50 | 50 | – |
| companies.list:definitions | 168 | 158 | -5.4% | 205 | 198 | -3.1% | 50 | 50 | – |
| companies.list:dictionary.lifecycle-stages | 166 | 159 | -4.0% | 260 | 190 | -27.1% | 50 | 50 | – |
| companies.list:dictionary.sources | 171 | 165 | -3.6% | 243 | 188 | -22.3% | 50 | 50 | – |
| companies.list:dictionary.statuses | 171 | 163 | -4.7% | 201 | 198 | -1.5% | 50 | 50 | – |
| companies.list:list | 173 | 169 | -2.8% | 258 | 214 | -16.9% | 100 | 100 | – |
| companies.list:perspectives | 121 | 123 | +2.0% | 250 | 185 | -25.8% | 50 | 50 | – |
| company.360:counts | 132 | 124 | -5.8% | 183 | 169 | -7.9% | 50 | 50 | – |
| company.360:detail | 314 | 309 | -1.6% | 396 | 414 | +4.5% | 50 | 50 | – |
| company.360:dictionary.lifecycle-stages | 161 | 157 | -2.6% | 201 | 207 | +3.3% | 50 | 50 | – |
| company.360:dictionary.sources | 164 | 160 | -2.1% | 201 | 200 | -0.5% | 50 | 50 | – |
| company.360:dictionary.statuses | 166 | 160 | -3.2% | 203 | 212 | +4.5% | 50 | 50 | – |
| company.360:people | 244 | 239 | -2.0% | 330 | 312 | -5.4% | 50 | 50 | – |
| company.360:planned | 154 | 148 | -3.6% | 204 | 181 | -11.4% | 50 | 50 | – |
| company.360:roles | 140 | 133 | -5.1% | 192 | 179 | -6.9% | 50 | 50 | – |
| company.360:tab.addresses | 184 | 181 | -1.6% | 219 | 219 | +0.1% | 50 | 50 | – |
| company.360:tab.changelog | 166 | 163 | -1.8% | 199 | 206 | +3.4% | 50 | 50 | – |
| company.360:tab.customer_accounts | 121 | 115 | -4.9% | 159 | 141 | -10.9% | 50 | 50 | – |
| company.360:tab.customer_groups | 181 | 180 | -0.6% | 226 | 222 | -1.4% | 50 | 50 | – |
| company.360:tab.deals | 369 | 353 | -4.4% | 434 | 402 | -7.4% | 50 | 50 | – |
| company.360:tab.eudr | 118 | 113 | -4.3% | 148 | 139 | -6.0% | 50 | 50 | – |
| company.360:tab.files | 166 | 158 | -4.7% | 206 | 194 | -5.6% | 50 | 50 | – |
| company.360:tab.tasks | 178 | 174 | -2.6% | 220 | 219 | -0.5% | 50 | 50 | – |
| company.360:tab.warranty_claims | 132 | 129 | -2.2% | 169 | 153 | -9.3% | 50 | 50 | – |
| company.360:timeline | 156 | 149 | -4.7% | 203 | 185 | -8.8% | 50 | 50 | – |
| company.360:timeline.page | 130 | 131 | +0.5% | 130 | 131 | +0.5% | 1 | 1 | – |
| dashboard:layout | 179 | 171 | -4.4% | 277 | 195 | -29.6% | 50 | 50 | – |
| dashboard:widget.customer-todos | 318 | 287 | -9.7% | 363 | 317 | -12.6% | 50 | 50 | – |
| dashboard:widget.new-customers | 245 | 229 | -6.5% | 310 | 260 | -16.2% | 50 | 50 | – |
| dashboard:widget.new-deals | 206 | 196 | -4.5% | 262 | 225 | -14.1% | 50 | 50 | – |
| dashboard:widget.next-interactions | 230 | 214 | -6.8% | 307 | 239 | -22.2% | 50 | 50 | – |
| deal.detail:comments | 253 | 242 | -4.2% | 336 | 315 | -6.3% | 50 | 50 | – |
| deal.detail:companies | 170 | 165 | -3.0% | 217 | 195 | -10.3% | 50 | 50 | – |
| deal.detail:detail | 421 | 401 | -4.7% | 485 | 458 | -5.5% | 50 | 50 | – |
| deal.detail:interactions | 93.0 | 90.0 | -3.3% | 118 | 101 | -14.0% | 50 | 50 | – |
| deal.detail:people | 174 | 167 | -4.0% | 218 | 202 | -7.3% | 50 | 50 | – |
| deal.detail:planned | 374 | 345 | -7.9% | 412 | 398 | -3.4% | 50 | 50 | – |
| deals.list:definitions | 150 | 146 | -2.7% | 214 | 174 | -18.7% | 50 | 50 | – |
| deals.list:list | 398 | 369 | -7.3% | 493 | 449 | -9.0% | 100 | 100 | – |
| deals.list:perspectives | 150 | 148 | -1.5% | 199 | 175 | -11.9% | 50 | 50 | – |
| deals.list:pipelines | 151 | 145 | -4.0% | 210 | 168 | -20.2% | 50 | 50 | – |
| deals.list:summary | 827 | 793 | -4.1% | 902 | 892 | -1.1% | 50 | 50 | – |
| deals.pipeline:aggregate | 131 | 123 | -6.3% | 143 | 138 | -4.0% | 50 | 50 | – |
| deals.pipeline:companies | 278 | 236 | -15.0% | 475 | 350 | -26.3% | 50 | 50 | – |
| deals.pipeline:dictionary.currency | 180 | 163 | -9.6% | 266 | 222 | -16.4% | 50 | 50 | – |
| deals.pipeline:lane | 204 | 196 | -3.9% | 252 | 229 | -9.3% | 400 | 400 | – |
| deals.pipeline:pipelines | 128 | 125 | -2.6% | 197 | 171 | -13.2% | 50 | 50 | – |
| deals.pipeline:stages | 109 | 106 | -2.1% | 123 | 121 | -1.5% | 50 | 50 | – |
| heavy.bulk.owner:post.100 | 104 | 98.6 | -5.1% | 154 | 108 | -29.8% | 50 | 50 | – |
| heavy.calendar.month:page | 500 | 426 | -14.8% | 779 | 567 | -27.1% | 250 | 250 | – |
| heavy.deals.map:page | 853 | 805 | -5.6% | 1181 | 999 | -15.5% | 250 | 250 | – |
| heavy.deals.summary:needsAttention | 875 | 804 | -8.1% | 1055 | 949 | -10.0% | 50 | 50 | – |
| heavy.deals.summary:stuck | 874 | 824 | -5.7% | 1043 | 948 | -9.2% | 50 | 50 | – |
| heavy.deals.summary:summary | 934 | 865 | -7.3% | 1157 | 1013 | -12.5% | 50 | 50 | – |
| heavy.encrypted.sort:companies.name | 123 | 115 | -6.4% | 196 | 143 | -27.2% | 50 | 50 | – |
| heavy.encrypted.sort:deals.title | 6156 | 5958 | -3.2% | 6455 | 6400 | -0.8% | 50 | 50 | – |
| heavy.encrypted.sort:people.name | 10.6 s | 10.3 s | -2.4% | 11.1 s | 10.9 s | -2.2% | 50 | 50 | – |
| heavy.encrypted.sort:people.primaryEmail | 10.1 s | 10.0 s | -0.8% | 10.6 s | 10.5 s | -1.3% | 50 | 50 | – |
| login:login | 166 | 160 | -3.5% | 263 | 190 | -27.9% | 50 | 50 | – |
| people.list:assignable.staff | 177 | 166 | -6.0% | 409 | 209 | -48.9% | 50 | 50 | – |
| people.list:definitions | 161 | 157 | -2.2% | 249 | 203 | -18.5% | 50 | 50 | – |
| people.list:dictionary.lifecycle-stages | 167 | 165 | -1.4% | 306 | 210 | -31.5% | 50 | 50 | – |
| people.list:dictionary.sources | 170 | 166 | -2.8% | 287 | 208 | -27.4% | 50 | 50 | – |
| people.list:dictionary.statuses | 170 | 165 | -2.7% | 299 | 218 | -27.0% | 50 | 50 | – |
| people.list:list | 242 | 224 | -7.5% | 360 | 321 | -10.8% | 100 | 100 | – |
| people.list:perspectives | 138 | 131 | -4.7% | 400 | 182 | -54.5% | 50 | 50 | – |
| person.360:counts | 114 | 108 | -5.0% | 198 | 145 | -26.9% | 50 | 50 | – |
| person.360:detail | 220 | 221 | +0.3% | 324 | 266 | -17.8% | 50 | 50 | – |
| person.360:dictionary.lifecycle-stages | 163 | 156 | -4.0% | 191 | 184 | -3.6% | 50 | 50 | – |
| person.360:dictionary.sources | 164 | 160 | -2.1% | 196 | 187 | -4.7% | 50 | 50 | – |
| person.360:dictionary.statuses | 166 | 162 | -2.0% | 194 | 184 | -5.1% | 50 | 50 | – |
| person.360:planned | 124 | 121 | -3.1% | 216 | 174 | -19.5% | 50 | 50 | – |
| person.360:roles | 157 | 153 | -2.7% | 188 | 183 | -3.0% | 50 | 50 | – |
| person.360:tab.addresses | 194 | 187 | -3.2% | 242 | 227 | -6.2% | 50 | 50 | – |
| person.360:tab.changelog | 164 | 168 | +2.7% | 210 | 207 | -1.8% | 50 | 50 | – |
| person.360:tab.companies | 186 | 187 | +0.7% | 245 | 220 | -10.2% | 50 | 50 | – |
| person.360:tab.customer_accounts | 110 | 104 | -5.0% | 188 | 142 | -24.5% | 50 | 50 | – |
| person.360:tab.customer_groups | 132 | 122 | -7.7% | 215 | 163 | -24.4% | 50 | 50 | – |
| person.360:tab.deals | 200 | 202 | +1.1% | 455 | 395 | -13.0% | 50 | 50 | – |
| person.360:tab.files | 165 | 167 | +1.0% | 207 | 201 | -2.9% | 50 | 50 | – |
| person.360:tab.tasks | 182 | 177 | -3.0% | 230 | 214 | -7.0% | 50 | 50 | – |
| person.360:tab.warranty_claims | 125 | 118 | -5.8% | 215 | 156 | -27.7% | 50 | 50 | – |
| person.360:timeline | 132 | 129 | -2.5% | 259 | 170 | -34.3% | 50 | 50 | – |
| person.360:timeline.page | 235 | 108 | -54.2% | 346 | 115 | -66.8% | 2 | 2 | – |
| search.global:query | 1255 | 1265 | +0.8% | 5800 | 5517 | -4.9% | 50 | 50 | – |
| search.list:common | 1378 | 1618 | +17.4% | 17.8 s | 17.0 s | -4.3% | 50 | 50 | – |
| search.list:noHit | 108 | 104 | -3.9% | 197 | 121 | -38.3% | 50 | 50 | – |
| search.list:prefix | 1431 | 1629 | +13.8% | 2487 | 2444 | -1.7% | 50 | 50 | – |
| search.list:unique | 191 | 181 | -5.2% | 517 | 361 | -30.3% | 50 | 50 | – |
| shell:ai.actions | 151 | 145 | -4.0% | 214 | 185 | -13.7% | 400 | 400 | – |
| shell:feature.check | 130 | 128 | -1.8% | 202 | 168 | -16.8% | 400 | 400 | – |
| shell:messages.unread | 134 | 133 | -0.7% | 203 | 177 | -12.5% | 400 | 400 | – |
| shell:notifications | 146 | 144 | -1.8% | 216 | 187 | -13.5% | 400 | 400 | – |
| shell:notifications.unread | 146 | 143 | -1.8% | 216 | 185 | -14.5% | 400 | 400 | – |
| shell:organization.switcher | 136 | 133 | -2.2% | 206 | 184 | -10.6% | 400 | 400 | – |
| shell:progress.active | 154 | 151 | -2.4% | 244 | 194 | -20.6% | 400 | 400 | – |
| write.deal.comment:create | 119 | 113 | -4.9% | 140 | 124 | -11.2% | 50 | 50 | – |
| write.deal.comment:detail | 307 | 282 | -7.9% | 464 | 339 | -27.0% | 50 | 50 | – |
| write.deal.create:create | 135 | 131 | -2.6% | 201 | 147 | -26.7% | 50 | 50 | – |
| write.deal.stage:detail | 314 | 292 | -7.0% | 478 | 341 | -28.6% | 50 | 50 | – |
| write.deal.stage:update | 160 | 154 | -4.2% | 375 | 174 | -53.6% | 50 | 50 | – |
| write.interaction:create | 142 | 135 | -5.4% | 232 | 204 | -12.0% | 50 | 50 | – |
| write.interaction:timeline | 107 | 101 | -5.2% | 153 | 122 | -20.2% | 50 | 50 | – |
| write.person.create:address | 116 | 112 | -3.5% | 192 | 125 | -34.9% | 50 | 50 | – |
| write.person.create:create | 144 | 141 | -2.3% | 346 | 160 | -53.7% | 50 | 50 | – |
| write.person.edit:detail | 134 | 132 | -1.7% | 197 | 156 | -20.9% | 50 | 50 | – |
| write.person.edit:update | 225 | 221 | -2.0% | 355 | 270 | -24.0% | 50 | 50 | – |
| write.tag.assign:assign | 113 | 107 | -6.0% | 127 | 127 | -0.4% | 50 | 50 | – |
| write.task.complete:complete | 126 | 121 | -3.7% | 176 | 132 | -24.6% | 50 | 50 | – |
| write.task.complete:create | 135 | 126 | -6.6% | 217 | 141 | -35.0% | 47 | 47 | – |
| write.task.complete:tasks | 98.4 | 93.2 | -5.3% | 114 | 104 | -8.9% | 50 | 50 | – |

Saturation: a = none, b = none
