Just a very brief page summarizing a view obtained results.

This was the finally used strategy:

![](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/blob/master/media/assemblyStrategy.png)

which gave us the following results.

**Important**: keep in mind that we assembled 1 Mbp overlapping regions and therefore except many duplicated predicted proteins. So the absolute number of predicted proteins is less telling than the number of globally similar ones from the reference obtained.

The gene prediction on ATH chromosome 4 resulted with Augustus in 4341 proteins.
BUSCO on chroomosome 4 from ATH lead to 1181 missing BUSCOs.


| assembly                          	| augustus predicted genes # 	|  globally similar to reference #  	| BUSCO missing 	| Mummer % bp mapped from Ref 	| Mummer % identity of 1-1 matches 	|
|------------------------------------	|----------------------------	|-----------------------------------	|---------------	|-----------------------------	|----------------------------------	|
| PB  miniasm raw                   	| 3588                       	| 213                               	| 1437          	| 89.6 %                      	| 87.95 %                          	|
| PB  miniasm racon                 	| 4723                       	| 2460                              	| 1272          	| 94.6 %                      	| 97.8 %                           	|
| PB  miniasm quiver                	| 4960                       	| 3600                              	| 1193          	| 94.6 %                      	| 98.78 %                          	|
| PB  canu raw                      	| 5086                       	| 3420                              	| 1239          	| 96.82%                      	| 98.64 %                          	|
| ONT  miniasm raw                  	| 4317                       	| 192                               	| 1438          	| 80.6 %                      	| 85.9 %                           	|
| ONT  miniasm racon                	| 5462                       	| 2028                              	| 1366          	| 94 %                        	| 96.3 %                           	|
| ONT  canu raw  ( not fragmented!) 	| 3609                       	| 997                               	| 1386          	| 94 %                        	| 95.4 %                           	|

Importantly,  the Canu raw of ONT did not work for the fragments which we generated and only produces results when the entire genome was assembled and then subset to the chromosome 4. Therefore it is the **only one with no overlapping regions**.

Obviously there were time wise restrictions during this course, but the following strategy is recommended for a general *de novo* assembly strategy:

![](https://github.com/aechchiki/LongReadsWorkshop_PlantGenomeAssembly/blob/master/media/assemblyStrategy_optimal.png)