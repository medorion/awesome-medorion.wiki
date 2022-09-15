- [Decision Model Creation](#decision-model-creation)




# Decision Model Creation 


```mermaid
sequenceDiagram
    
    TimeLine ->> TimeLine: before observing the data 
    loop
    DS->> DS : Clinical Research - Table creation 
    end
    Behavioral->>DS: Decision Model Documentation (Decision factors,concepts,weights)
    loop 
    DS->>DS: Features Engineering 
    end
    DS->>DS: Scripts ,Yamls
    DS->>Behavioral : Features validation
    Behavioral->>DS : Features validation

    TimeLine ->> TimeLine: getting the data  
    DS->>DS  : QA - validating completeness of the data and  correlations
    loop
    DS->>Behavioral : QA results -impact Decision Model 
    Behavioral->>DS : Updating the decision Model 
    DS->>Operations  : Communicating the changes 
    Operations->>DS : Feedback 
    end
    DS->> Customer success : Decision Model report 
    loop 
    DS->>DS: EBR models creation (fine tuning the weights)
    end
    DS->> Devs/Product : upload EBR table
    DS->> Customer success : report Decision Factors Stats and logic(i.e transperncy)

```
