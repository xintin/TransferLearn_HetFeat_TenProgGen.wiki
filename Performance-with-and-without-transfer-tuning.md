| Target Hardware | Neural Network | Time-to-Tune (Sec) |  | Mean Inference Time (ms) |  | Gain in Time-to_tune | 
|-----------------|----------------|--------------------|--|--------------------------|--|---|
| |  | w/o Transfer Tuning | w/ Transfer Tuning |w/o Transfer Tuning | w/ Transfer Tuning |  |
| GPU | ResNet_50 | 817	| 226	| 3.79	| 3.78 | 72% | 
| | MobileNet_v3 	| 1092	| 136	| 1.72	| 1.75 | 87% | 
|| Incpetion_v3 	| 2510	| 191	| 28.72	 | 28.73 | 91% |
|-----------------|----------------|--------------------|--|--------------------------|--|---|
| CPU | ResNet_50 	| 128	| 86 | 11.93	| 12.12	| 32% | 
||MobileNet_v3 	| 236	| 71 | 5.48	| 5.57	| 69% | 
||Incpetion_v3 	| 614	| 61 | 75.27	| 73.8	| 90% |
