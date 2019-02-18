#  Weight assigned to priortized objective
Objective|Weights
-|-
 User friendly|8  |
 Portable|   7|   
 Safety|    9|
 Wireless|   5 |

## Pugh chart
Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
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
Sl.no|Subsystem name
-|-
1.|user interface |
2.| Obstacle Identification |
3.| Alarm Detection |
4.| Sowing and Ploughing |
5.|Watering seed| 
## Clustering of sub-functions and functions into sub-systems in glass box
![](https://github.com/h-division-2018-2019-even/Repo-7/raw/master/12.PNG)
## FUNCTIONAL  TREE Vs COMPONENT HIERARCHY

![](https://github.com/h-division-2018-2019-even/Repo-7/blob/master/123.PNG)
 # SYSTEM INTERACTION DETAILS TABLE(FOR ALL SUBSYSTEMS)

1. Subsystem 1 User interface

|    |Movement|Obstacle indentification|Alaram detection|ploughing and seeding|watering seeds|
|----|-----------|--------|-------------|-------|-----
|Energy Interaction|   yes  |  yes |  yes    | | |
|Data Interaction|   yes  |   no  | no      | | |
|Material Interaction| no  |  no   | yes    | | |
|Spatial Interaction| yes  |  yes    | no    | | |

2. Subsystem 2 Movement

|    |User interface|Obstacle identification|Alaram detection|sowing and ploughing|watering|
|----|-----------|--------|-------------|----|---|
|Energy Interaction| yes    | yes   | yes     |---|--|
|Data Interaction|   yes  |    no | no      |---|--|
|Material Interaction| no  |  no   |  no   |---|---|
|Spatial Interaction| no  |   no   | no    |--|---|

3. Subsystem 3 Obstacle Identification

|    |User interface|Movement|Alaram detection|sowing and ploughing|watering|
|----|-----------|--------|-------------|---|--|
|Energy Interaction|   yes  | yes   |  yes    | | |
|Data Interaction|    no |   no  |   yes    | | |
|Material Interaction| no  | no    |    yes | | |
|Spatial Interaction| yes  |   yes   |  no   | | |






