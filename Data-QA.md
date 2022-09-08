# Phase 1

## QA on Raw data  workflow (1 - Auto EDA)

+ NA's report  
+ visualize frequency distributions for all  features and compare with prior belief  ( on all dimensions )
+ + need to create prior beliefs document 

### EDA Report Creation  

```python

import numpy as np
import pandas as pd
from pandas_profiling import ProfileReport

# load data
Rx_df = pd.read_csv('C:/Users/haiml/Downloads/bquxjob_4674edff_18312e74ff6.csv')

# create report object 
profile_Rx = ProfileReport(Rx_df, title="Rx Report") 


#export to HTML 
profile_Rx.to_file("C:/Users/haiml/Downloads/Rx_report.html")

```
   
## QA on  features  data (1 -Auto EDA)

+ visualize frequency distributions for all  features and point out potential troubles with the Decision Model. ( on all dimensions )
+ + correlation between measures (i.e diabetesPCD VS rasaPDC)
+ + count  measures intersection i.e $#(Diabetes\cap{RASA})$

## Predictive Modeling for The Decision Model (4/5- days + Nehama Back and forth)


+ Labeling members with  adherence change 
+ Labeling with members with  MOP
+ Hypothesis Testing (moving from Tier gives Adherence)
+ correlations with new features not in the Model (such as change of RASA medication family)
+ Prepare  communication Documentation  to the CS
   
## Ctrl/Treatment partition Validation 

+ Detect unbalanced representation of members groups such as members with mixed measures 
+ Compute Prior Adherence change in each  one of the groups
+ Conducting Simulations to validate our Statistical Power :
+ + Treatment members will have PDC score : PDC ~ propensity + Medorion_impact(i.e 1%,2%,..)
+ + Ctrl members will have PDC score : PDC ~ propensity 



## Strategy Validation   

+ Relation Analysis between  the measures  
+ + 1/0 adherence change labeling  per measure RASA diabetes..
+ + Propensity Model Between Measures Only 
 
  

# Phase 2

## intervention analysis

```mermaid
graph TD
    A("intervention") -->B("Behavioral logic")
    B --> C("Target metric")
    C --> D("adherence")

```

### interventions 

+ sent 
+ open 
+ clicked 
+ went to lending page 


### Metrics :

+ mail order from 0 to  1
+ tier 3 change from 0 to 0
+ PDC change
+ how fast was the change in PDC from getting the mail  


# Phase 3

## Behavioral Graph 

+ TBD