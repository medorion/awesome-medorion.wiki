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
+ + count  measures intersection i.e $Diabetes\cap{RASA)$

## Predictive Modeling for The Decision Model (4/5- days + Discussion)


+ Labeling members with  adherence change 
+ Labeling with members with  Mail ordering history 
+ Hypothesis formulation (moving from Tier cause adherence? change of RASA family cause adherence?)
+ Prepare  communication Documentation  to the CS
   
## Ctrl/Treatment partition Validation 

+ Detect unbalanced representation of members groups such as members with mixed measures 
+ Compute Prior Adherence change in each  one of the groups
+ Conducting Simulations to validate our Statistical Power :
+ + Treatment members will have adherence based on propensity + Medorion assumed Impact: $adherence ~ propensity + Medorion_impact(1%,2%,..)$
+ + Ctrl members will have adherence  : $adherence ~ propensity$ 



## Strategy Validation   

+ Relation Analysis between  the measures  
+ + measure1  adherence ~ measure2 adherence ..
 
  

# Phase 2

## intervention analysis

```mermaid
graph TD
    A("intervention") -->B("Behavioral logic")
    B --> C("Target metric")
    C --> D("adherence")

```

### interventions (Treatments on the treat group)

+ mail sent 
+ mail opened 
+ mail clicked 
+ went to lending page 


### Target  Metrics (KPI's) :

+ mail order changed  from 0 to  1
+ tier 3 changed   from 0 to 0
+ adherence changed  
+ How much time took for a PDC change from getting a message (comping to the time took for those in the ctrl group) 


# Phase 3

## Behavioral Graph 

+ TBD