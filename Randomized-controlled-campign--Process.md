
- [Ctrl Treatment assignment Process](#ctrl-treatment-assignment-process)
  - [Attaching to each member a label (each label represent a combination of measures):](#attaching-to-each-member-a-label-each-label-represent-a-combination-of-measures)
  - [calculating for each measure the ctrl / treat proportions to satisfy statistical metrics](#calculating-for-each-measure-the-ctrl--treat-proportions-to-satisfy-statistical-metrics)
  - [Assigning to  Ctrl/Treat for each measure](#assigning-to--ctrltreat-for-each-measure)
  
# Ctrl Treatment assignment Process 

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

## calculating for each measure the ctrl / treat proportions to satisfy statistical metrics

+ Diabetes  27123 = Treatment 90%   3200 = Ctrl 10%
+ Rasa  30000 = Treatment 88%   4000 = Ctrl 12%
+ .....
## Assigning to  Ctrl/Treat for each measure 

+ Filtering by measure and label 
+ + sampling according to the proportions we calculated for this measure 
+ + this population will not be sampled for the other measures 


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