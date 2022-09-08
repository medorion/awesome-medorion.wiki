Decision-Modeling
================

- [Decision-Modeling](#decision-modeling)
  - [The Process](#the-process)
  - [Decision model](#decision-model)
    - [Decision model structure (YMAL)](#decision-model-structure-ymal)
    - [Walk through](#walk-through)
    - [Example of a Decision model for Diabetes adherence Objective](#example-of-a-decision-model-for-diabetes-adherence-objective)







## The Process

```mermaid
sequenceDiagram
    loop
    ClinicalExpert ->>ClinicalExpert : Objective Clinical Research   
    end
    ClinicalExpert->> DS : Clinical Summary 
    Behavioral->>DS: Decision Model Documentation (Decision factors,concepts,weights)
    loop 
    DS->>DS: Concepts ->> Features ->> Terms Extraction
    end
    DS-->>Behavioral : Features validation
    Behavioral-->>DS : Features validation

    Operations ->>DS : Data 
    DS->> Customer success : report features description

    loop 
    DS->>DS: EBR models creation (fine tuning the weights)
    end
    DS->> Devs/Product : upload EBR table
    DS->> Customer success : report Decision Factors Stats and logic(i.e transperncy)

```

## Decision model 

The Decision Model  lay out  the  behavioral  barriers of compliance to a specific Objective, it structured as DecisionFactor->Concept->Feature->terms/rule/score

```mermaid
graph TD
    A(Decision Model) -->B(Decision Factor)
    B --> C(Concept 1)
    B --> C2(Concept 2)
    C --> D(Feature 1)
    C --> D2(Feature 2)
    D --> T(Term)
    D --> R(Rule)
    D --> S(Score)

```

### Decision model structure (YMAL)



```
Decision-Model : 
  Objective : 
  Decision-Factors : 
    Decision_Factor1 : 
      Underlying-Logic : 
      Concepts : 
        concept_1  :  
          features : 
            feature_1 : 
              terms : 
              rule : 
              score : 

```


### Walk through
Let's say We are dealing with The Objective of High Blood Pressure medications adherence, within this Objective one Decision Factor (i.e Barrier ) is being  "Self efficacy" which can be described  as someone who is struggling to manage a chronic illness but feels confident that they can get back on track and improve their health by working hard and following their doctor's recommendations. One concept that relate to it is "Long history of being with the chronic condition", it can be described by the feature of "Year of Hypertension since diagnosis (Years)" in order to build this feature there is a need to detect the diagnosis column in the Claims table and search for appearance of the relevant code with a date as old as at least 5 Years.



### Example of a Decision model for Diabetes adherence Objective

```
Decision-Model : 
  Objective : "Pharmacy Diabetes"
  Decision-Factors : 
    Reinforcement : 
      Underlying-Logic : 'Obstacle: Memory and time. People in this group are likely to be prevention focused and engaged in their health but could be busy/distracted, and may not remember / find time to get to the pharmacy / order prescriptions. This predictor can be categorized as unintentional nonadherence.'
      Concepts : 
        Prevention-history  :  
          features : 
            cholesterol-exam : 
              terms : 'CPT Codes ; HCPCS Codes' 
              rule : 'if code in [CPT : 82465 ; HCPCS : G8725,G8593,G8767] in the last 3 years'
              score : '+10'
            skin-check : 
              terms : 'CPT Codes'
              rule : 'if code in [CPT : 99381,99382,99383,99384,99385,99386,99387] in the last 3 years'
              score : '+10'
```