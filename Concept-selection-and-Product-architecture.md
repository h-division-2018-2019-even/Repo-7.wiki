#  Weight assigned to priortized objective
Objective|Weights
-|-
 User friendly|8  |
 Portable|   7|   
 Safety|    9|
 Wireless|   5 |

## Pugh chart
Objectives|Weight-age|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
-|-|-|-|-|-
User friendly|8 | ++ |0 |-  | Datum|
Portable| 7| + |- |+|Datum |
Safety| 9| + | -- | 0 | Datum |
wireless| 5|+  | 0|0 | Datum|
 (+)Score| | 37 | 0 |  7| 0|
 (-)Score |  | 26 |  0| 8| 0 |
Total |  | 37 | -26 | -1 | 0|

* Design 1 is selected

#  JUSTIFICATION OF  PUGH CHART
Design| Objective |Score given| Justification|
-|-|-|-
 1| User friendly|  ++ | because the bot is very easy to use and there are not much complication in user interface.  |
 1|Portable |  +| the bot is not more than 2*2 feet |
  1 |  Safety    | +  |because there are no harmful material used and in datum the plouger used is sharp along the end. |
   1|  Wireless| 0 | yes it is wireless.  |
2| User friendly|  0  |  smae as that of datum. |
 2|Portable |-  | comparitively large than datum because of the large wheels. |
  2 |  Safety    | --  |  because the driller is used the bot becomes a bit dangerous. |
   2|  Wireless| 0  |  yes it is wireless. |
3| User friendly| -  | a bit complicated to use because the linkage mechanisms are used.  |
 3|Portable | + | comparitively smaller becuse of small wheels and rollers used.  |
  3 |  Safety    |  0  | same as datum.  |
   3|  Wireless|  0| yes it is wireless.  |

## Selected Design
![](https://github.com/h-division-2018-2019-even/Repo-7/blob/master/IMG_20190214_130300.jpg)
# Identified list of Subsystems:
Sl.no|Subsystem name| |
-|-|-
1.|Seed sowing unit | Akash Chobari|
2.| Moving unit | Ankita patil|
3.|Digging and covering unit| Aditya Mutagi|
4.| Watering unit |Aashish Kushwaha|
  
## Clustering of sub-functions and functions into sub-systems in glass box
![](https://github.com/h-division-2018-2019-even/Repo-7/raw/master/12.PNG)
## FUNCTIONAL  TREE Vs COMPONENT HIERARCHY

![](https://github.com/h-division-2018-2019-even/Repo-7/blob/master/11.PNG)
 # SYSTEM INTERACTION DETAILS TABLE(FOR ALL SUBSYSTEMS)



|     |subsystem 1| | |   
-|-|-|- 
|    |subsystem 2|subsystem3|subsystem4|
|Energy Interaction|   yes  |  No | No |
|Data Interaction|   yes |  No | No |
|Material Interaction| No  |  No   |No |
|Spatial Interaction| yes  |  yes  |  Yes|


EXPLANATION:
subsystem 1 and 2 has to share energy for moving and seed sowing all the subsystems are connected.



2. 

|    ||subsystem 2||    
-|-|-|-  
|    |subsystem 1|subsystem 3| subsystem 4  |
|Energy Interaction| yes |  No  |  No |
|Data Interaction|   yes  |   No  |  No |
|Material Interaction| No  |  No   |  No |
|Spatial Interaction| yes  |   yes  |  yes  |


EXPLANATION:
subsystem 2 and 1 share energy to move and sow seeds,and all the four systems share energy interaction.



3. 

|    ||subsystem 3||    
-|-|-|-  
|    |subsystem 1|subsystem 2| subsystem 4|
|Energy Interaction|   No  | No   | No  |
|Data Interaction|    No |   No  |  No  |
|Material Interaction| No  | No    |   yes  |
|Spatial Interaction| yes  |   yes   |  yes |


EXPLANATION:
subsystem 3 share no energy or data because its independent and continous.

4. 

|    ||subsystem 4||    
-|-|-|-  
|    |subsystem 1|subsystem 2|subsystem 3|
|Energy Interaction|   No  | No  | No  |
|Data Interaction|  No |   No  | No |
|Material Interaction| No  | No    | No   |
|Spatial Interaction| yes |   yes   | yes  |


EXPLANATION:
subsystem 4 is indepentent of all system so there is no data and energy interaction.



