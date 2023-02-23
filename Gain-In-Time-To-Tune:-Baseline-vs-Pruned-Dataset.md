## Time to tune in seconds:  
### GPU: 
**Dataset:** Baseline - 16GB; Pruned - 9GB

| Dataset | XGB     |   | | MLP    |   | | LGBM    |   |   |
|---|---|---|---|---|---|---|---|---|---|
|**Split Strategy** -> |  by_target | by_task | with_intask | by_target | by_task | with_intask | by_target | by_task | with_intask | 
| Baseline     |   454 | 1440 | 1504 | 3150 | 2434 | 3000 | 4680 | 780 | 1574 |
| Pruned |  339 | 1169 | 1406 | 2464 | 1655 | 1968 | 3637 | 595 | 1175 | 
| **Time Gain (%)** | 25.33 | 18.82 | 6.52 | 21.78 | 32 | 34.4 | 22.29 | 23.72 | 25.35 |


### CPU: 
**Dataset:** Baseline - 11; Pruned - 6.8GB

| Dataset | XGB     |   | | MLP    |   | | LGBM    |   |   |
|---|---|---|---|---|---|---|---|---|---|
|**Split Strategy** -> |  by_target | by_task | within_task | by_target | by_task | with_intask | by_target | by_task | with_intask | 
| Baseline     |   428	| 1265	| 1490	| 2043	| 2623	| 3143	| 3946	| 636	| 1131 |
| Pruned | 354	| 780	| 905	| 1270	| 1672	| 2091	| 2435 |	387 |	489 |
| **Time Gain (%)** | 17.29	| 38.34	| 39.26	  | 37.84	| 36.26	| 33.47	| 38.29	| 39.15	| 56.76 |





      