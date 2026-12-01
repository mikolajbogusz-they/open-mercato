# Compare 2026-11-30-S-baseline-r1 → 2026-11-30-S-baseline-r2

## Steps

| Step | VUs | Read p95 a | Read p95 b | Δ | Req/s a | Req/s b |
|---|---|---|---|---|---|---|
| baseline | 1 | 323 | 340 | +5.4% | 3.0 | 3.0 |

## Tags (all measured steps)

| Tag | p50 a | p50 b | Δ p50 | p95 a | p95 b | Δ p95 | n a | n b | Note |
|---|---|---|---|---|---|---|---|---|---|
| companies.list:assignable.staff | 130 | 127 | -2.6% | 166 | 159 | -4.0% | 50 | 50 | – |
| companies.list:definitions | 157 | 157 | +0.4% | 189 | 197 | +4.2% | 50 | 50 | – |
| companies.list:dictionary.lifecycle-stages | 161 | 157 | -2.4% | 196 | 188 | -4.0% | 50 | 50 | – |
| companies.list:dictionary.sources | 161 | 163 | +0.8% | 203 | 204 | +0.7% | 50 | 50 | – |
| companies.list:dictionary.statuses | 163 | 163 | +0.1% | 197 | 199 | +0.9% | 50 | 50 | – |
| companies.list:list | 164 | 153 | -6.8% | 208 | 206 | -0.7% | 100 | 100 | – |
| companies.list:perspectives | 120 | 118 | -1.6% | 140 | 147 | +5.5% | 50 | 50 | – |
| company.360:counts | 123 | 119 | -2.7% | 150 | 146 | -2.8% | 50 | 50 | – |
| company.360:detail | 269 | 264 | -1.8% | 333 | 326 | -2.2% | 50 | 50 | – |
| company.360:dictionary.lifecycle-stages | 155 | 154 | -0.8% | 207 | 172 | -17.1% | 50 | 50 | – |
| company.360:dictionary.sources | 158 | 155 | -2.0% | 210 | 176 | -16.5% | 50 | 50 | – |
| company.360:dictionary.statuses | 158 | 157 | -1.0% | 213 | 185 | -13.0% | 50 | 50 | – |
| company.360:people | 194 | 192 | -0.8% | 249 | 221 | -11.1% | 50 | 50 | – |
| company.360:planned | 140 | 144 | +2.8% | 184 | 183 | -0.6% | 50 | 50 | – |
| company.360:roles | 128 | 128 | +0.1% | 165 | 151 | -8.2% | 50 | 50 | – |
| company.360:tab.addresses | 174 | 171 | -2.0% | 203 | 268 | +31.9% | 50 | 50 | – |
| company.360:tab.changelog | 160 | 156 | -2.4% | 185 | 253 | +37.0% | 50 | 50 | – |
| company.360:tab.customer_accounts | 118 | 111 | -5.2% | 129 | 126 | -2.4% | 50 | 50 | – |
| company.360:tab.customer_groups | 172 | 172 | +0.2% | 203 | 268 | +31.6% | 50 | 50 | – |
| company.360:tab.deals | 281 | 275 | -2.5% | 309 | 322 | +3.9% | 50 | 50 | – |
| company.360:tab.eudr | 115 | 109 | -5.0% | 133 | 122 | -8.1% | 50 | 50 | – |
| company.360:tab.files | 159 | 152 | -3.9% | 186 | 244 | +31.3% | 50 | 50 | – |
| company.360:tab.tasks | 166 | 169 | +1.5% | 197 | 267 | +35.8% | 50 | 50 | – |
| company.360:tab.warranty_claims | 128 | 123 | -4.3% | 146 | 136 | -7.0% | 50 | 50 | – |
| company.360:timeline | 142 | 146 | +3.1% | 183 | 174 | -4.7% | 50 | 50 | – |
| company.360:timeline.page | 113 | 121 | +7.4% | 113 | 122 | +7.9% | 3 | 3 | – |
| dashboard:layout | 167 | 164 | -2.2% | 194 | 196 | +1.0% | 50 | 50 | – |
| dashboard:widget.customer-todos | 260 | 264 | +1.5% | 296 | 292 | -1.5% | 50 | 50 | – |
| dashboard:widget.new-customers | 195 | 187 | -4.5% | 212 | 214 | +0.6% | 50 | 50 | – |
| dashboard:widget.new-deals | 167 | 169 | +1.2% | 190 | 197 | +3.3% | 50 | 50 | – |
| dashboard:widget.next-interactions | 183 | 182 | -0.4% | 205 | 214 | +4.6% | 50 | 50 | – |
| deal.detail:comments | 211 | 218 | +3.1% | 267 | 252 | -5.5% | 50 | 50 | – |
| deal.detail:companies | 164 | 156 | -5.0% | 197 | 192 | -2.8% | 50 | 50 | – |
| deal.detail:detail | 317 | 319 | +0.7% | 365 | 378 | +3.6% | 50 | 50 | – |
| deal.detail:interactions | 92.4 | 89.1 | -3.5% | 105 | 104 | -0.7% | 50 | 50 | – |
| deal.detail:people | 166 | 161 | -3.0% | 205 | 195 | -5.2% | 50 | 50 | – |
| deal.detail:planned | 263 | 264 | +0.5% | 307 | 295 | -3.8% | 50 | 50 | – |
| deals.list:definitions | 148 | 148 | +0.3% | 181 | 185 | +2.2% | 50 | 50 | – |
| deals.list:list | 269 | 266 | -0.8% | 336 | 337 | +0.2% | 100 | 100 | – |
| deals.list:perspectives | 148 | 147 | -0.4% | 184 | 173 | -6.2% | 50 | 50 | – |
| deals.list:pipelines | 149 | 143 | -4.5% | 175 | 172 | -1.5% | 50 | 50 | – |
| deals.list:summary | 515 | 500 | -2.9% | 585 | 561 | -4.2% | 50 | 50 | – |
| deals.pipeline:aggregate | 114 | 110 | -3.6% | 130 | 123 | -5.3% | 50 | 50 | – |
| deals.pipeline:companies | 217 | 218 | +0.2% | 346 | 280 | -19.1% | 50 | 50 | – |
| deals.pipeline:dictionary.currency | 180 | 151 | -16.5% | 280 | 208 | -25.6% | 50 | 50 | – |
| deals.pipeline:lane | 173 | 173 | +0.2% | 210 | 248 | +17.8% | 400 | 400 | – |
| deals.pipeline:pipelines | 129 | 121 | -6.1% | 204 | 143 | -30.1% | 50 | 50 | – |
| deals.pipeline:stages | 105 | 101 | -3.4% | 114 | 115 | +0.8% | 50 | 50 | – |
| heavy.bulk.owner:post.100 | 102 | 97.8 | -3.7% | 123 | 113 | -8.0% | 50 | 50 | – |
| heavy.calendar.month:page | 295 | 334 | +13.3% | 459 | 476 | +3.7% | 250 | 250 | – |
| heavy.deals.map:page | 13.2 s | 12.9 s | -2.5% | 14.3 s | 14.0 s | -2.1% | 250 | 250 | – |
| heavy.deals.summary:needsAttention | 594 | 605 | +1.8% | 695 | 754 | +8.5% | 50 | 50 | – |
| heavy.deals.summary:stuck | 595 | 607 | +2.1% | 675 | 752 | +11.4% | 50 | 50 | – |
| heavy.deals.summary:summary | 657 | 665 | +1.2% | 735 | 808 | +9.9% | 50 | 50 | – |
| heavy.encrypted.sort:companies.name | 121 | 116 | -3.7% | 150 | 139 | -7.2% | 50 | 50 | – |
| heavy.encrypted.sort:deals.title | 3004 | 3206 | +6.7% | 3209 | 3525 | +9.8% | 50 | 50 | – |
| heavy.encrypted.sort:people.name | 5065 | 4874 | -3.8% | 5458 | 5174 | -5.2% | 50 | 50 | – |
| heavy.encrypted.sort:people.primaryEmail | 4811 | 4786 | -0.5% | 5092 | 5087 | -0.1% | 50 | 50 | – |
| login:login | 161 | 160 | -0.3% | 193 | 171 | -11.6% | 50 | 50 | – |
| people.list:assignable.staff | 165 | 157 | -4.6% | 207 | 199 | -4.2% | 50 | 50 | – |
| people.list:definitions | 155 | 153 | -0.9% | 198 | 178 | -9.9% | 50 | 50 | – |
| people.list:dictionary.lifecycle-stages | 161 | 159 | -1.0% | 227 | 201 | -11.6% | 50 | 50 | – |
| people.list:dictionary.sources | 165 | 159 | -3.6% | 226 | 215 | -4.9% | 50 | 50 | – |
| people.list:dictionary.statuses | 165 | 159 | -3.6% | 222 | 198 | -10.7% | 50 | 50 | – |
| people.list:list | 202 | 202 | -0.1% | 291 | 283 | -2.6% | 100 | 100 | – |
| people.list:perspectives | 118 | 125 | +5.3% | 168 | 153 | -8.6% | 50 | 50 | – |
| person.360:counts | 108 | 109 | +1.5% | 137 | 130 | -5.4% | 50 | 50 | – |
| person.360:detail | 216 | 209 | -3.0% | 268 | 263 | -1.9% | 50 | 50 | – |
| person.360:dictionary.lifecycle-stages | 158 | 154 | -2.8% | 179 | 176 | -1.3% | 50 | 50 | – |
| person.360:dictionary.sources | 160 | 159 | -0.4% | 187 | 180 | -4.0% | 50 | 50 | – |
| person.360:dictionary.statuses | 165 | 158 | -4.0% | 190 | 183 | -3.6% | 50 | 50 | – |
| person.360:planned | 122 | 121 | -0.8% | 180 | 146 | -18.9% | 50 | 50 | – |
| person.360:roles | 154 | 151 | -1.8% | 182 | 177 | -2.6% | 50 | 50 | – |
| person.360:tab.addresses | 181 | 183 | +1.0% | 214 | 216 | +1.1% | 50 | 50 | – |
| person.360:tab.changelog | 163 | 162 | -0.2% | 199 | 204 | +2.5% | 50 | 50 | – |
| person.360:tab.companies | 181 | 184 | +2.0% | 222 | 220 | -1.0% | 50 | 50 | – |
| person.360:tab.customer_accounts | 102 | 106 | +3.2% | 124 | 123 | -0.2% | 50 | 50 | – |
| person.360:tab.customer_groups | 125 | 121 | -3.2% | 147 | 161 | +10.1% | 50 | 50 | – |
| person.360:tab.deals | 192 | 193 | +0.5% | 306 | 317 | +3.7% | 50 | 50 | – |
| person.360:tab.files | 159 | 160 | +0.6% | 191 | 186 | -2.5% | 50 | 50 | – |
| person.360:tab.tasks | 170 | 172 | +0.7% | 204 | 216 | +5.9% | 50 | 50 | – |
| person.360:tab.warranty_claims | 118 | 117 | -0.7% | 139 | 145 | +4.7% | 50 | 50 | – |
| person.360:timeline | 127 | 123 | -2.9% | 181 | 161 | -11.1% | 50 | 50 | – |
| person.360:timeline.page | 105 | 106 | +0.6% | 114 | 116 | +1.7% | 2 | 2 | – |
| search.global:query | 460 | 468 | +1.7% | 1926 | 1840 | -4.5% | 50 | 50 | – |
| search.list:common | 253 | 286 | +13.0% | 859 | 632 | -26.4% | 50 | 50 | – |
| search.list:noHit | 16.0 s | 16.7 s | +4.1% | 17.6 s | 18.1 s | +3.1% | 50 | 50 | – |
| search.list:prefix | 277 | 261 | -6.0% | 409 | 386 | -5.7% | 50 | 50 | – |
| search.list:unique | 176 | 212 | +20.5% | 215 | 264 | +23.3% | 50 | 50 | – |
| shell:ai.actions | 145 | 140 | -3.2% | 183 | 176 | -3.6% | 400 | 400 | – |
| shell:feature.check | 128 | 126 | -1.7% | 172 | 165 | -4.1% | 400 | 400 | – |
| shell:messages.unread | 133 | 129 | -2.6% | 186 | 177 | -5.0% | 400 | 400 | – |
| shell:notifications | 143 | 140 | -1.9% | 199 | 184 | -7.4% | 400 | 400 | – |
| shell:notifications.unread | 143 | 139 | -2.4% | 191 | 184 | -3.6% | 400 | 400 | – |
| shell:organization.switcher | 134 | 130 | -2.3% | 191 | 178 | -6.6% | 400 | 400 | – |
| shell:progress.active | 150 | 147 | -1.7% | 201 | 192 | -4.3% | 400 | 400 | – |
| write.deal.comment:create | 114 | 114 | -0.1% | 125 | 128 | +2.2% | 50 | 50 | – |
| write.deal.comment:detail | 221 | 221 | -0.2% | 239 | 245 | +2.3% | 50 | 50 | – |
| write.deal.create:create | 133 | 132 | -0.8% | 153 | 142 | -7.4% | 50 | 50 | – |
| write.deal.stage:detail | 258 | 274 | +6.2% | 305 | 366 | +20.3% | 50 | 50 | – |
| write.deal.stage:update | 155 | 154 | -0.5% | 187 | 166 | -11.2% | 50 | 50 | – |
| write.interaction:create | 151 | 141 | -6.5% | 213 | 165 | -22.5% | 50 | 50 | – |
| write.interaction:timeline | 112 | 107 | -4.8% | 170 | 130 | -23.3% | 50 | 50 | – |
| write.person.create:address | 115 | 112 | -2.4% | 131 | 128 | -2.0% | 50 | 50 | – |
| write.person.create:create | 142 | 139 | -2.0% | 160 | 155 | -2.9% | 50 | 50 | – |
| write.person.edit:detail | 139 | 136 | -2.1% | 169 | 184 | +9.3% | 50 | 50 | – |
| write.person.edit:update | 219 | 216 | -1.5% | 268 | 268 | -0.2% | 50 | 50 | – |
| write.tag.assign:assign | 108 | 108 | -0.6% | 118 | 115 | -2.0% | 50 | 50 | – |
| write.task.complete:complete | 121 | 121 | -0.0% | 133 | 129 | -2.4% | 50 | 50 | – |
| write.task.complete:create | 126 | 128 | +1.6% | 141 | 141 | -0.3% | 47 | 47 | – |
| write.task.complete:tasks | 97.5 | 94.6 | -2.9% | 106 | 104 | -2.3% | 50 | 50 | – |

Saturation: a = none, b = none
