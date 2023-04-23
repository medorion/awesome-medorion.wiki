```mermaid


sequenceDiagram

    loop
    DS->>BS : Insight extraction
    BS->>DS: Insight feedback 
    end

    DS->> CS: Insight deliver(Data + Behavioral recommendation)

    loop
    CS->>client: Insight discussion  
    client->>CS: feedback
    CS->>DS: feedback
    DS->>CS: refinement 
    end
    
    CS->>OPS: models  update and implementation roadmap 
    DS->>DEVS:  features implementations in Production

    loop
    OPS->>OPS: Model and Phenotype implementation in Production (Rule updates)
    end

    OPS->>Business: Models Review and QA
    Business->>client: Presentation 

    BS->>BS: abstract model + catalog update

   
```


