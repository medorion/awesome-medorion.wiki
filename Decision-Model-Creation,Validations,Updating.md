- [Decision Model Creation Lifecycle](#decision-model-creation-lifecycle)
- [Data  QA  - Timeline: initial modeling(Data elements)](#data--qa----timeline-initial-modelingdata-elements)
  - [Raw data  - Ops](#raw-data----ops)
  - [Extract Features (Basic- Decision Model driven )](#extract-features-basic--decision-model-driven-)
- [EBR - TimlLine: initial modeling(weights fine-tuning)](#ebr---timeline-initial-modelingweights-fine-tuning)
- [EDA  - Timeline: initial modeling(Data elements)](#eda----timeline-initial-modelingdata-elements)
  - [Labeling (Primary)](#labeling-primary)
  - [Labeling (secondary)](#labeling-secondary)
  - [Labeling for Phenotypes  (ternary)](#labeling-for-phenotypes--ternary)
    - [Misc](#misc)
    - [Process DS (inner look)](#process-ds-inner-look)
  - [weweew](#weweew)




# Decision Model Creation Lifecycle 


```mermaid
sequenceDiagram
    
    Timeline ->> Timeline: pre data modeling 
    loop
    Data Science->> Data Science : Clinical Research - Table creation 
    end
    Behavioral->>DS: Decision Model Documentation (Decision factors,concepts,weights)
    loop 
    DS->>DS: Features Engineering 
    end
    DS->>DS: Scripts ,Yamls
    DS->>Behavioral : Features validation
    Behavioral->>DS : Features validation
    loop
    DS->>Behavioral :  weights validation 
    Behavioral->>DS :  weights validation 
    end

    Timeline ->> Timeline: initial modeling(Data elements)  
    DS->>DS  : QA - validating completeness of the data and  correlations
    loop
    DS->>Behavioral : QA results -impact Decision Model 
    Behavioral->>DS : Updating the decision Model 
    DS->>Operations : Communicating the changes 
    Operations->>DS : Feedback 
    end

    Timeline ->>Timeline: initial modeling(weights fine-tuning)
    DS->>DS :  Calculate  EBR  scores 
    loop
    DS ->> Customer success : Report Distributions,Decision Factors Stats and logic(i.e transperncy)
    Customer success ->> Behavioral : Feedback  
    Customer success ->> DS : weights update  
    end
    Timeline ->>Timeline: initial modeling(Model publication)
    DS->> Devs/Product : upload EBR table

    Timeline ->> Timeline: adjusted modeling
    Customer success ->> DS : Ads description 
    loop
    DS->> DS : feedback data  analysis 
    DS->>Operations : Potential Data Bugs
    DS->> Behavioral : feedback data  integration to the decision model 
    end
    DS->> Devs/Product : update EBR table + summery report

```


<!-- 1. skyview
   1.1 pre data - past - mostly ds bs interaction (research scripts Yaml's )
   1.2 getting the data (go deeper):
       1.2.1 ops Qa raw data (e.g na's in measure value , constant approve  column)
       1.2.2 DS QA features (e.g distance from pharmacy distribution make sense,correlations )
       1.2.3 updating the model    
    1.3 calculate EBR
       1.3.1 EBR transperncy report (go deeper )
    1.4 uploading to prod
    1.5 after upload 
       1.5.1 updating the model 
       1.5.2 EDA report for the CS 
 -->

# Data  QA  - Timeline: initial modeling(Data elements) 

## Raw data  - Ops

**create report   for each of the raw tables. Ops Qa level  (e.g na's in measure value , constant approve  column)**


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

+ Raw data prior assumption verification [QA report](https://github.com/medorion/awesome-medorion/wiki/QA-report)
+ - [x] Need to consult with Ops about prior assumptions 
+ - [x] Raw data report assumption
+ communicate results  mainly  alerts and values codings conflicts 
  


## Extract Features (Basic- Decision Model driven )

**create report   for each of the raw tables. Ops Qa level  (e.g na's in measure value , constant approve  column)**


+ Engineered features prior assumption verification [QA report](https://github.com/medorion/awesome-medorion/wiki/QA-report)
+ - [x] features Engineering    
+ - [ ] Engineered features report assumption ( also validate correlations)
+ communicate to both Ops and Behaviral  
+ Report Decision Model problems 


# EBR - Timeline: initial modeling(weights fine-tuning)

+ Acordining to the QA and up to date EDA update the Decision Model 
+ Run Gini test on initial model (synth data validation)
+ + communicate with Nehama
+ - [ ] Synth data distribution config 
+ - [x] Gini test infra 
+ update the decision Model (weights)
+ run few simulation for consistency 
+ Build EBR according to the Decision Model 
+ - [x] EBR infra 
+ + Communicate with Ops/CS create report for the CS for The (Distribution)
+ - [ ] create report  
+ Push EBR

# EDA  - Timeline: initial modeling(Data elements) 



## Labeling (Primary)

+ create labels of :   adherence
+ build classification trees   according to the labels 
+  - [ ] classification trees  infra   
+ use the trees to validate The decision Model and/or give additional features to endorse the decision model 
+ communicate to Nehama 
+  + condition on previous output decide to communicate to the CS

## Labeling (secondary)

+ create labels of : adherence ->  non-adherence

|  date   |member          |adherence                                               |
|---:|:-----------------------|:----------------------------------------------------------------|
|  0 | Jhon              |         1                                                        |
|  1 | Jhon               | 1                                    |
|  2 | Jhon | 1                                      |
|  3 | Jhon              |       0                                                          |
|  4 | Jhon                 |                        0                                         |
|  5 | Jhon            | 0    |
|  6 | Jhon             | 0                                      |
  
+  extract all info with regard to date 2 : pharmacy location before and after , copay's before and after , other medications
+  - [ ] labeling infra 
+  - [ ] feature extraction  infra 
  

+ create labels of :  non-adherence ->  adherence
  
|  date   |member          |adherence                                               |
|---:|:-----------------------|:----------------------------------------------------------------|
|  0 | Jhon              |        0                                                        |
|  1 | Jhon               | 0                                    |
|  2 | Jhon | 0                                      |
|  3 | Jhon              |       0                                                          |
|  4 | Jhon                 |                        0                                         |
|  5 | Jhon            | 1    |
|  6 | Jhon             | 1                                      |
  
+ extract all info with regard to date 5 : pharmacy location before and after , copay's before and after , other medications 
+  - [ ] labeling infra 
+  - [ ] feature extraction  infra 

+ build classification trees   according to the labels 
+  - [ ] classification trees  infra   
+ use the trees to validate The decision Model and/or give additional features to endorse the decision model 

## Labeling for Phenotypes  (ternary)

+ Mail order  : 1/0 
+  - [ ] labeling infra 
+  - [ ] feature extraction  infra 
+ zip level adherence  : group by zip code and average on adherence 
+ + If we will detect zip codes with high adherence rate but no supporting  features to explain it , it means that network features that are not visible  to us are effecting it  (i.e in network providers)
  




### Misc 

+ extract additional features(time series driven)
+ additional features creation : complex regime, high utilizers score etc ...  
+ use feedback  data to label  decision factors (went to side effects landing page will be labled with sided effect) 
+ Bias testing -  synth data creation 

### Process DS (inner look)


````mermaid
flowchart TB
    subgraph DATA
    a1[Daily ingestion of consumption]-->|Batch ETL|a2[(Database)]
    b1[Features]<-->|feat eng | a2
    end
    DATA --> |Ongoing Validiation|a5[Data Tests Alerts]
    DATA --> |Weekly inference job|a3[Predictions and visualizations]
    DATA --> a4[Ongoing Model development]
    a4 --> |Model versioning|a6[(Modeling Scripts storage)]
    a6 -->a3
    a3-->a7[(Prediction reports)]
    a7<-->|Ongoing Analysis|a8[BI analytics]
    a8-->a9[Decision model update]
    subgraph a5[Data Tests Alerts]
    op[Suggests test]-->rs[(test script for alert)]
    rs-->opbi[BI analytics]
    end
    subgraph a4[Ongoing Model development]
    res[research]-->exp[expermantaion]    
    end
    


````



## weweew

```mermaid
sequenceDiagram
    
    Timeline ->> Timeline: pre data modeling 
    loop
    DS->> DS : Clinical Research - Table creation 
    end
    Behavioral->>DS: Decision Barriers  Model Documentation (Decision factors,concepts,weights)
    loop 
    DS->>DS: Features Engineering 
    end
    DS->>DS: Scripts ,Yamls
    DS->>Behavioral : Features validation
    Behavioral->>DS : Features validation
    loop
    DS->>Behavioral :  weights validation 
    Behavioral->>DS :  weights validation 
    end

```