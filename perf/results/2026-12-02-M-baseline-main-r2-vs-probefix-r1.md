# Compare 2026-12-01-M-baseline-main-r2 → 2026-12-02-M-baseline-probefix-r1

## Steps

| Step | VUs | Read p95 a | Read p95 b | Δ | Req/s a | Req/s b |
|---|---|---|---|---|---|---|
| baseline | 1 | 436 | 403 | -7.5% | 3.6 | 3.7 |

## Tags (all measured steps)

| Tag | p50 a | p50 b | Δ p50 | p95 a | p95 b | Δ p95 | n a | n b | Note |
|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | 135 | 132 | -2.2% | 180 | 175 | -2.7% | 50 | 50 | – |
| companies.list:definitions | 160 | 158 | -1.1% | 212 | 193 | -9.0% | 50 | 50 | – |
| companies.list:dictionary.lifecycle-stages | 159 | 155 | -2.4% | 191 | 190 | -0.4% | 50 | 50 | – |
| companies.list:dictionary.sources | 166 | 160 | -3.9% | 205 | 190 | -7.0% | 50 | 50 | – |
| companies.list:dictionary.statuses | 168 | 160 | -4.5% | 194 | 199 | +2.7% | 50 | 50 | – |
| companies.list:list | 165 | 163 | -1.3% | 223 | 205 | -8.1% | 100 | 100 | – |
| companies.list:perspectives | 118 | 116 | -1.0% | 150 | 138 | -7.6% | 50 | 50 | – |
| company.360:counts | 131 | 125 | -4.5% | 157 | 152 | -3.0% | 50 | 50 | – |
| company.360:detail | 318 | 280 | -11.8% | 355 | 343 | -3.4% | 50 | 50 | – |
| company.360:dictionary.lifecycle-stages | 163 | 149 | -8.7% | 194 | 178 | -8.2% | 50 | 50 | – |
| company.360:dictionary.sources | 165 | 152 | -8.0% | 190 | 186 | -2.2% | 50 | 50 | – |
| company.360:dictionary.statuses | 165 | 154 | -7.0% | 196 | 184 | -6.0% | 50 | 50 | – |
| company.360:people | 244 | 204 | -16.2% | 278 | 252 | -9.4% | 50 | 50 | – |
| company.360:planned | 151 | 141 | -6.5% | 178 | 186 | +4.4% | 50 | 50 | – |
| company.360:roles | 134 | 136 | +1.4% | 179 | 184 | +2.8% | 50 | 50 | – |
| company.360:tab.addresses | 177 | 168 | -5.1% | 204 | 207 | +1.3% | 50 | 50 | – |
| company.360:tab.changelog | 162 | 157 | -3.3% | 194 | 190 | -2.3% | 50 | 50 | – |
| company.360:tab.customer_accounts | 117 | 113 | -3.4% | 134 | 133 | -0.4% | 50 | 50 | – |
| company.360:tab.customer_groups | 181 | 170 | -6.2% | 211 | 218 | +3.0% | 50 | 50 | – |
| company.360:tab.deals | 374 | 315 | -15.7% | 414 | 382 | -7.6% | 50 | 50 | – |
| company.360:tab.eudr | 116 | 111 | -4.0% | 136 | 135 | -0.8% | 50 | 50 | – |
| company.360:tab.files | 162 | 156 | -3.6% | 188 | 190 | +1.2% | 50 | 50 | – |
| company.360:tab.tasks | 172 | 159 | -7.3% | 211 | 214 | +1.5% | 50 | 50 | – |
| company.360:tab.warranty_claims | 132 | 125 | -4.6% | 153 | 147 | -3.6% | 50 | 50 | – |
| company.360:timeline | 155 | 143 | -7.8% | 184 | 188 | +2.3% | 50 | 50 | – |
| company.360:timeline.page | 122 | 520 | +327.9% | 122 | 520 | +327.9% | 1 | 1 | – |
| dashboard:layout | 175 | 168 | -3.7% | 201 | 200 | -0.7% | 50 | 50 | – |
| dashboard:widget.customer-todos | 303 | 272 | -10.3% | 353 | 304 | -13.8% | 50 | 50 | – |
| dashboard:widget.new-customers | 235 | 218 | -7.3% | 281 | 238 | -15.1% | 50 | 50 | – |
| dashboard:widget.new-deals | 198 | 187 | -5.8% | 234 | 230 | -1.7% | 50 | 50 | – |
| dashboard:widget.next-interactions | 223 | 210 | -5.5% | 252 | 233 | -7.5% | 50 | 50 | – |
| deal.detail:comments | 248 | 225 | -9.6% | 317 | 302 | -4.8% | 50 | 50 | – |
| deal.detail:companies | 168 | 155 | -7.8% | 191 | 190 | -0.2% | 50 | 50 | – |
| deal.detail:detail | 417 | 356 | -14.7% | 466 | 387 | -16.9% | 50 | 50 | – |
| deal.detail:interactions | 90.2 | 92.4 | +2.4% | 103 | 97.7 | -5.4% | 50 | 50 | – |
| deal.detail:people | 170 | 160 | -6.0% | 197 | 186 | -5.7% | 50 | 50 | – |
| deal.detail:planned | 366 | 314 | -14.1% | 403 | 344 | -14.6% | 50 | 50 | – |
| deals.list:definitions | 146 | 144 | -1.4% | 174 | 178 | +2.6% | 50 | 50 | – |
| deals.list:list | 409 | 346 | -15.3% | 481 | 471 | -1.9% | 100 | 100 | – |
| deals.list:perspectives | 146 | 147 | +0.5% | 175 | 178 | +1.5% | 50 | 50 | – |
| deals.list:pipelines | 147 | 144 | -2.2% | 172 | 179 | +4.2% | 50 | 50 | – |
| deals.list:summary | 817 | 772 | -5.6% | 910 | 861 | -5.4% | 50 | 50 | – |
| deals.pipeline:aggregate | 124 | 118 | -4.3% | 138 | 134 | -3.1% | 50 | 50 | – |
| deals.pipeline:companies | 278 | 265 | -4.4% | 360 | 349 | -3.1% | 50 | 50 | – |
| deals.pipeline:dictionary.currency | 170 | 182 | +7.1% | 237 | 246 | +3.8% | 50 | 50 | – |
| deals.pipeline:lane | 205 | 188 | -8.3% | 242 | 238 | -1.9% | 400 | 400 | – |
| deals.pipeline:pipelines | 138 | 127 | -7.7% | 178 | 189 | +6.3% | 50 | 50 | – |
| deals.pipeline:stages | 103 | 102 | -0.4% | 118 | 117 | -0.8% | 50 | 50 | – |
| heavy.bulk.owner:post.100 | 100 | 100 | +0.1% | 114 | 111 | -2.3% | 50 | 50 | – |
| heavy.calendar.month:page | 495 | 452 | -8.7% | 637 | 629 | -1.2% | 250 | 250 | – |
| heavy.deals.map:page | 885 | 795 | -10.2% | 1124 | 1020 | -9.3% | 250 | 250 | – |
| heavy.deals.summary:needsAttention | 850 | 820 | -3.6% | 1034 | 930 | -10.1% | 50 | 50 | – |
| heavy.deals.summary:stuck | 852 | 820 | -3.7% | 1033 | 964 | -6.7% | 50 | 50 | – |
| heavy.deals.summary:summary | 908 | 884 | -2.7% | 1095 | 966 | -11.8% | 50 | 50 | – |
| heavy.encrypted.sort:companies.name | 117 | 115 | -1.7% | 141 | 139 | -1.8% | 50 | 50 | – |
| heavy.encrypted.sort:deals.title | 6104 | 5822 | -4.6% | 6418 | 6108 | -4.8% | 50 | 50 | – |
| heavy.encrypted.sort:people.name | 10.5 s | 10.1 s | -3.7% | 10.9 s | 10.5 s | -4.1% | 50 | 50 | – |
| heavy.encrypted.sort:people.primaryEmail | 10.2 s | 9869 | -3.4% | 10.8 s | 10.3 s | -4.7% | 50 | 50 | – |
| login:login | 159 | 156 | -2.0% | 180 | 184 | +2.3% | 50 | 50 | – |
| people.list:assignable.staff | 172 | 156 | -9.2% | 215 | 205 | -4.7% | 50 | 50 | – |
| people.list:definitions | 161 | 149 | -7.3% | 205 | 194 | -5.5% | 50 | 50 | – |
| people.list:dictionary.lifecycle-stages | 161 | 154 | -4.4% | 227 | 205 | -9.6% | 50 | 50 | – |
| people.list:dictionary.sources | 168 | 156 | -6.8% | 223 | 214 | -3.7% | 50 | 50 | – |
| people.list:dictionary.statuses | 169 | 161 | -5.0% | 218 | 212 | -2.5% | 50 | 50 | – |
| people.list:list | 233 | 214 | -8.1% | 316 | 287 | -9.1% | 100 | 100 | – |
| people.list:perspectives | 142 | 125 | -12.1% | 176 | 261 | +48.7% | 50 | 50 | – |
| person.360:counts | 109 | 109 | -0.8% | 138 | 132 | -4.0% | 50 | 50 | – |
| person.360:detail | 224 | 208 | -7.2% | 299 | 247 | -17.5% | 50 | 50 | – |
| person.360:dictionary.lifecycle-stages | 158 | 152 | -4.0% | 180 | 173 | -4.0% | 50 | 50 | – |
| person.360:dictionary.sources | 160 | 153 | -4.0% | 185 | 174 | -6.2% | 50 | 50 | – |
| person.360:dictionary.statuses | 163 | 156 | -4.5% | 191 | 180 | -5.9% | 50 | 50 | – |
| person.360:planned | 126 | 124 | -1.8% | 171 | 173 | +1.2% | 50 | 50 | – |
| person.360:roles | 154 | 148 | -4.0% | 176 | 171 | -2.8% | 50 | 50 | – |
| person.360:tab.addresses | 192 | 179 | -7.1% | 228 | 206 | -9.6% | 50 | 50 | – |
| person.360:tab.changelog | 174 | 158 | -8.8% | 190 | 193 | +1.6% | 50 | 50 | – |
| person.360:tab.companies | 190 | 181 | -4.8% | 224 | 202 | -9.7% | 50 | 50 | – |
| person.360:tab.customer_accounts | 107 | 107 | +0.1% | 123 | 125 | +1.5% | 50 | 50 | – |
| person.360:tab.customer_groups | 123 | 124 | +0.8% | 145 | 145 | -0.3% | 50 | 50 | – |
| person.360:tab.deals | 192 | 190 | -1.4% | 413 | 345 | -16.4% | 50 | 50 | – |
| person.360:tab.files | 169 | 158 | -6.5% | 189 | 194 | +2.8% | 50 | 50 | – |
| person.360:tab.tasks | 178 | 168 | -5.3% | 220 | 203 | -7.9% | 50 | 50 | – |
| person.360:tab.warranty_claims | 121 | 122 | +0.4% | 149 | 137 | -7.7% | 50 | 50 | – |
| person.360:timeline | 130 | 123 | -5.6% | 176 | 171 | -2.6% | 50 | 50 | – |
| person.360:timeline.page | 119 | 119 | -0.1% | 127 | 124 | -3.0% | 2 | 2 | – |
| search.global:query | 1126 | 1241 | +10.2% | 6270 | 6285 | +0.2% | 50 | 50 | – |
| search.list:common | 1852 | 2018 | +9.0% | 18.4 s | 21.7 s | +18.0% | 50 | 50 | – |
| search.list:noHit | 105 | 106 | +1.0% | 117 | 207 | +76.6% | 50 | 50 | – |
| search.list:prefix | 1639 | 1825 | +11.3% | 2566 | 2813 | +9.6% | 50 | 50 | – |
| search.list:unique | 186 | 163 | -12.6% | 314 | 272 | -13.4% | 50 | 50 | – |
| shell:ai.actions | 148 | 144 | -2.9% | 182 | 179 | -1.8% | 400 | 400 | – |
| shell:feature.check | 130 | 126 | -3.1% | 169 | 161 | -4.8% | 400 | 400 | – |
| shell:messages.unread | 134 | 129 | -3.4% | 177 | 165 | -7.1% | 400 | 400 | – |
| shell:notifications | 145 | 140 | -3.1% | 184 | 177 | -4.0% | 400 | 400 | – |
| shell:notifications.unread | 144 | 139 | -3.4% | 195 | 184 | -5.5% | 400 | 400 | – |
| shell:organization.switcher | 134 | 130 | -3.2% | 186 | 166 | -10.4% | 400 | 400 | – |
| shell:progress.active | 151 | 146 | -3.5% | 193 | 184 | -4.5% | 400 | 400 | – |
| write.deal.comment:create | 129 | 129 | +0.2% | 149 | 157 | +5.3% | 50 | 50 | – |
| write.deal.comment:detail | 327 | 259 | -20.8% | 422 | 349 | -17.3% | 50 | 50 | – |
| write.deal.create:create | 151 | 148 | -2.4% | 165 | 170 | +2.7% | 50 | 50 | – |
| write.deal.stage:detail | 315 | 265 | -15.9% | 412 | 317 | -23.0% | 50 | 50 | – |
| write.deal.stage:update | 214 | 206 | -3.9% | 308 | 231 | -25.1% | 50 | 50 | – |
| write.interaction:create | 183 | 171 | -6.9% | 257 | 258 | +0.4% | 50 | 50 | – |
| write.interaction:timeline | 107 | 107 | -0.2% | 117 | 119 | +1.5% | 50 | 50 | – |
| write.person.create:address | 125 | 123 | -2.1% | 142 | 135 | -5.2% | 50 | 50 | – |
| write.person.create:create | 201 | 194 | -3.5% | 229 | 240 | +4.6% | 50 | 50 | – |
| write.person.edit:detail | 135 | 130 | -3.7% | 155 | 153 | -1.1% | 50 | 50 | – |
| write.person.edit:update | 368 | 357 | -3.0% | 508 | 482 | -5.0% | 50 | 50 | – |
| write.tag.assign:assign | 109 | 110 | +0.3% | 128 | 129 | +1.0% | 50 | 50 | – |
| write.task.complete:complete | 179 | 168 | -6.3% | 209 | 221 | +5.7% | 50 | 50 | – |
| write.task.complete:create | 185 | 177 | -4.5% | 223 | 222 | -0.2% | 47 | 47 | – |
| write.task.complete:tasks | 95.9 | 95.5 | -0.4% | 107 | 107 | -0.8% | 50 | 50 | – |

Saturation: a = none, b = none
