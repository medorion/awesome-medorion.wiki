
- [Ctrl Treatment assignment Process](#ctrl-treatment-assignment-process)
  - [Stratified Grouping (Preventive)](#stratified-grouping-preventive)
  - [Stratified Grouping (Medications)](#stratified-grouping-medications)
  - [Attaching to each member a label (each label represent a combination of measures):](#attaching-to-each-member-a-label-each-label-represent-a-combination-of-measures)
    - [Algorithm](#algorithm)
  - [calculating for each measure the ctrl / treat proportions to satisfy statistical metrics](#calculating-for-each-measure-the-ctrl--treat-proportions-to-satisfy-statistical-metrics)
    - [Algorithm](#algorithm-1)
  - [Assigning to  Ctrl/Treat for each measure](#assigning-to--ctrltreat-for-each-measure)
    - [Algorithm](#algorithm-2)
  
# Ctrl Treatment assignment Process 

## Stratified Grouping (Preventive)

+ select columns to stratify : 
+ + last_pdc<_measure> before assignment  (medication pdc) -> e.g All population 30%{0.85} -> test 30%{0.85} ,ctrl 30%{0.85}
+ + ~last_pdc() before assignment  (preventive pdc 1/0) -> e.g All population 60%{1} -> test 60%{1} ,ctrl 60%{0}~
+ + group of  measures (i.e  values {MAC},{MAC,MAD},....)
+ + number of days between day of assignment and the last pdc before assignment  
+ + tenure (plan) (2 buckets :threshold )
+ + lis (5 buckets)
+ + latitude (nice to have) (40 buckets)
+ + longitude (nice to have) (40 buckets)
+ for each column that is not categorical (i.e numeric) transform to buckets e.g: tenure 20 ->[0,30),tenure 40 ->[30,50) etc..
+ group by  "columns to stratify" and sample out members to control via the desired sample size(e.g 0.1).


## Stratified Grouping (Medications)

+ select columns to stratify : 
+ + last_pdc before assignment  
+ + group of  measures (i.e  values {MAC},{MAC,MAD},....)
+ + number of days between day of assignment and the last pdc before assignment  
+ + allowable_days_remaining
+ + number of days between day of assignment and the last rx claim before assignment 
+ + tenure
+ + lis
+ + latitude
+ + longitude 
+ + new appearance in the system 
+ for each column that is not categorical (i.e numeric) transform to buckets e.g: tenure 20 ->[0,30),tenure 40 ->[30,50) etc..
+ group by  "columns to stratify" and sample out members to control via the desired sample size(e.g 0.1).

```python
df.groupby(['tenure_bucket','statins_adherne'], group_keys=False).apply(lambda x: x.sample(frac=0.1))

```

## Attaching to each member a label (each label represent a combination of measures):

+ belong to only measure A (1)
+ belong to measure A and D (2)
+ belong to measure B and D (3)
+ belong to measure A and C and Z (4)
+ ....




| ID      |   Relevant measure label  |
| ----------- | ----------- |
| Member1      |    2    |
| Member2      |    4  |
| Member3      |    1   |
| Member4      |    4    |
| Member5      |    2    |
| Member6      |    ....    |
| .....      |    ....    |


 ### Algorithm

 
```
algorithm labeling 
    input: gaps_dataframe = gaps_in_care, 
           list_of_measures = {MAH,MAC,MAD} 
    output: members Labels according to category 


    possible_categories_assign ←  list_of_measures (e.g (MAH,MAC,MAD,[MAH,MAC],[MAH,MAD],.....,[MAH,MAC,MAD]))

    for each member in gaps_dataframe do
        member_label ← possible_categories_assign(gaps_dataframe[member])
        gaps_dataframe[member,member_label] ←  member_label


    return gaps_dataframe

```



## calculating for each measure the ctrl / treat proportions to satisfy statistical metrics

+ Diabetes : 27123 = Treatment~90% ; 3200 = Ctrl~10%
+ Rasa : 30000 = Treatment~88% ; 4000 = Ctrl~12%
+ .....

 ### Algorithm


```
algorithm extracting ctrl size 
    input: gaps_dataframe = gaps_in_care, 
           list_of_measures = {MAH,MAC,MAD} ,
           medorion_impact = 0.02
    output: measures ctrl group proportions  

    
    measures ctrl group proportion ← {}
    for each measure in list_of_measures do
        measure_data_frame ← filter_by(gaps_dataframe,measure)
        measure_adherence ← mean(measure_data_frame[pdc])

        measure_ctrl_group_size ← calculate_ctrl_group_size(measure_data_frame,measure_adherence,medorion_impact)
        ## Python
        import statsmodels as sm

        effect_size = sm.stats.proportion.proportion_effectsize(measure_adherence + medorion_impact, measure_adherence)
        measure_ctrl_group_size = sm.stats.power.tt_ind_solve_power(effect_size = effect_size,
                                          alpha = 0.1,
                                          nobs1 = None,
                                          alternative = 'larger',
                                          power=0.8)
                                  
        ##  

        print(measure)
        if  measure_ctrl_group_size < 0.1*(number of members in measure_data_frame)
            
            measures ctrl group proportions[measure] ←  measure_ctrl_group_size/(number of members in measure_data_frame)
        else 
            
            print("warning: the ctrl group is to small be aware it may effect the power of the experiment ")
            measures ctrl group proportions[measure] ←  0.1

        return measures ctrl group proportions
```


## Assigning to  Ctrl/Treat for each measure 

+ Filtering by measure and label 
+ + sampling according to the proportions we calculated for this measure 


```mermaid
flowchart LR
    A([members in Diabetes who belong also to Statins and Rasa]) -->|"sampling 90%"|B1(Diabetes Treatment group)
    A-->|"sampling 10%"|B2(Diabetes Ctrl group)
    A1([members in Diabetes who Don't belong to any other measure]) -->|"sampling 90%"|B1
    A1 -->|"sampling 10%"|B2
    A2([members in Diabetes who belong also to Statins]) -->|"sampling 90%"|B1
    A2 -->|"sampling 10%"|B2
    A3([members in Diabetes who belong also to Rasa]) -->|"sampling 90%"|B1
    A3 -->|"sampling 10%"|B2
    subgraph Members
    A1
    A2
    A
    A3
    end
    subgraph Experiment Groups
    B1
    B2
    end
 

```

 ### Algorithm 


```
algorithm extracting ctrl size 
    input: gaps_dataframe = gaps_in_care, 
           list_of_measures = {MAH,MAC,MAD} ,
           measures ctrl group proportions,
           labels = (MAH,MAC,MAD,[MAH,MAC],[MAH,MAD],.....,[MAH,MAC,MAD])
           
    output: measure ctrl groups  

    measures ctrl groups ← {}

    for each measure in list_of_measures do
        for each label in labels do 
            
            measure_label_data_frame ← filter_by(gaps_dataframe,measure & label)
            measure_label_data_frame_ctrl ← sample_from(measure_label_data_frame, measures ctrl group proportions[measure])

            measures ctrl groups[measure] ←  measures ctrl groups[measure].append(measure_label_data_frame_ctrl)

    return measures ctrl groups


```
