
# Features driven from KPI control 

+  last_pdc before assignment  
+  group of  measures (i.e  values {MAC},{MAC,MAD},....)
+  number of days between day of assignment and the last pdc before assignment  


```mermaid


sequenceDiagram
    Business->>DS: KPI's
    loop
    DS->>DS : objective related features for KPI measurements (ctrl/test)
    end

    loop
    DS->> Devs : features list + documantations

    Devs->> DS : feedback 

    DS->> Devs : features list + documantations(update)
    end
    


    Devs->> Ops : features list
```

# Features Driven from Business/Research

+  decision Model $\longrightarrow$ features $\longrightarrow$ proxy features 
+  Phenotype research driven by {objective research, KPI's,client request}

```mermaid


sequenceDiagram
    Timeline->>Timeline : Business/Ops request for analysis (decision model creation/ phenotype/ estimation analysis etc..) 
    
    loop
    Research->>DS: features logic and background 
    loop
    DS->>DS : feature script
    end
    DS->>Research: features for research use 
    end

    Timeline->>Timeline : Client Decide to deploy  the Decision model / phenotypes / Rule update etc

    loop
    Research->>Research : Design abstract model
    end   

    Research->> DS : features list for production
    DS->>Devs: Soft Implementation via PR(+ code review) 
    
    Timeline->>Timeline : Ready to deploy 


    loop
    Devs->> Devs : Optimization 
    end
    


```

