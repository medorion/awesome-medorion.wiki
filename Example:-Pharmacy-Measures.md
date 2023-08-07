- [Measure](#measure)
  - [Decision Factors](#decision-factors)
    - [Decision Factor](#decision-factor)
- [SUPD](#supd)
  - [Decision Factors](#decision-factors-1)
    - [Side Effects {number of features: 8, max points: 85}](#side-effects-number-of-features-8-max-points-85)
    - [Feeling Fine {number of features: 6, max points:55}](#feeling-fine-number-of-features-6-max-points55)
    - [Cost Barrier   {number of features: 9, max points:105}](#cost-barrier---number-of-features-9-max-points105)
    - [Logistics/Self-efficacy    {number of features: 11, max points:90+}](#logisticsself-efficacy----number-of-features-11-max-points90)
    - [Treatment necessity     {number of features: 9, max points:65}](#treatment-necessity-----number-of-features-9-max-points65)
    - [Reinforcement     {number of features: 9, max points:75}](#reinforcement-----number-of-features-9-max-points75)
    - [Knowledge {number of features: 1, max points:50}](#knowledge-number-of-features-1-max-points50)
- [SPC](#spc)
  - [Decision Factors](#decision-factors-2)
    - [Side Effects {number of features: 9, max points: 95}](#side-effects-number-of-features-9-max-points-95)
    - [Feeling Fine {number of features: 8, max points:85}](#feeling-fine-number-of-features-8-max-points85)
    - [Cost Barrier   {number of features: 9, max points:105}](#cost-barrier---number-of-features-9-max-points105-1)
    - [Logistics/Self-efficacy    {number of features: 11, max points:90+}](#logisticsself-efficacy----number-of-features-11-max-points90-1)
    - [Treatment necessity     {number of features: 9, max points:65}](#treatment-necessity-----number-of-features-9-max-points65-1)
    - [Reinforcement     {number of features: 9, max points:75}](#reinforcement-----number-of-features-9-max-points75-1)
    - [Knowledge {number of features: 1, max points:50}](#knowledge-number-of-features-1-max-points50-1)
- [Diabetes](#diabetes)
  - [Decision Factors](#decision-factors-3)
    - [Side Effects {number of features: 6, max points: 65}](#side-effects-number-of-features-6-max-points-65)
    - [Feeling Fine {number of features: 10, max points:85}](#feeling-fine-number-of-features-10-max-points85)
    - [Cost Barrier   {number of features: 9, max points:105}](#cost-barrier---number-of-features-9-max-points105-2)
    - [Logistics/Self-efficacy    {number of features: 12, max points:90+}](#logisticsself-efficacy----number-of-features-12-max-points90)
    - [Reinforcement     {number of features: 9, max points:70}](#reinforcement-----number-of-features-9-max-points70)
- [Rasa](#rasa)
  - [Decision Factors](#decision-factors-4)
    - [Side Effects {number of features: 5, max points: 50}](#side-effects-number-of-features-5-max-points-50)
    - [Feeling Fine {number of features: 10, max points:85}](#feeling-fine-number-of-features-10-max-points85-1)
    - [Cost Barrier   {number of features: 9, max points:105}](#cost-barrier---number-of-features-9-max-points105-3)
    - [Logistics/Self-efficacy    {number of features: 12, max points:90+}](#logisticsself-efficacy----number-of-features-12-max-points90-1)
    - [Reinforcement     {number of features: 9, max points:70}](#reinforcement-----number-of-features-9-max-points70-1)
- [Statins](#statins)
  - [Decision Factors](#decision-factors-5)
    - [Side Effects {number of features: 5, max points: 50}](#side-effects-number-of-features-5-max-points-50-1)
    - [Feeling Fine {number of features: 10, max points:85}](#feeling-fine-number-of-features-10-max-points85-2)
    - [Cost Barrier   {number of features: 9, max points:105}](#cost-barrier---number-of-features-9-max-points105-4)
    - [Logistics/Self-efficacy    {number of features: 12, max points:90+}](#logisticsself-efficacy----number-of-features-12-max-points90-2)
    - [Reinforcement     {number of features: 9, max points:70}](#reinforcement-----number-of-features-9-max-points70-2)

# Measure

## Decision Factors

### Decision Factor

+ feature 1
+ feature 2 

```mermaid
graph TD;

  A("feature 1")-->B("Decision Factor")
  C("feature 1")-->B

```

# SUPD

## Decision Factors

### Side Effects {number of features: 8, max points: 85}

 + "Diabetes Statins PDC (SUPD) " == 0 (+10)
 +  + '"Diabetes Statins PDC (SUPD) " == 0 & "Diabetes Medication PDC" > 0.8' (+15)
 +  "statins Dosage"  == high  |  "statins Dosage"  == Medium (+15)
 +  "Unique Drugs In use other then Diabetes  & Statin" (1:+5,2+: +10)
 +  +  "Drugs In use" $\cap$ {liver ,kidney,thyroid} $\neq{\emptyset}$ (+10)
 +  +  "overweight drugs" (+10)
 +  "age > 75" (+5)
 +  "gender == female" (+10)

```mermaid
graph TD;
    A("Diabetes Statins PDC (SUPD)")-->C("Diabetes Statins PDC (SUPD) & Diabetes Medication PDC");
    C-->|+15|B(("Side Effects"));
    A-->|+10|B;
    D("statins Dosage")-->|+15|B;
    E("Unique Drugs In use other then Diabetes  & Statin")-->E1("Drugs In use are for  {liver ,kidney,thyroid}");
    E-->E2("overweight drugs");
    E-->|+10|B;
    E1-->|+10|B;
    E2-->|+10|B;
    F("Age")-->|+5|B;
    G("Gender")-->|+10|B;

```

### Feeling Fine {number of features: 6, max points:55}
+ "Diabetes Statins PDC (SUPD) " == 0 (+10)
+ "Age between 65 to 70" (+15)
+ "below the 25% percentile in pharmacy visits compare to the population" (+10)
+ "no overweight medication" (+5)
+ + "no other medication other then diabetes" (+10)
+ "no smoking medication" (+5)
+ + "no other medication other then diabetes" (+10)

  
```mermaid
graph TD;
    A("Diabetes Statins PDC (SUPD)")-->|+10|B(("Feeling Fine"));
    E("no overweight medication")-->E1("no other medication other then diabetes");
    E2("no smoking medication")-->E1;
    E-->|+5|B;
    E1-->|+10|B;
    E2-->|+5|B;
    F("Age between 65 to 70")-->|+15|B;
    G("below the 25% percentile in pharmacy visits compare to the population")-->|+10|B;
```


### Cost Barrier   {number of features: 9, max points:105}

+ "Diabetes Statins PDC (SUPD) " == 0 (+10)
+ "Rx Costs above 50$" (+25)
+ "Low Income" (+25)
+ "Home ownership == 0" (+10)
+ "gender == female" (+5)
+ "high Deductible Amount" (+5)
+ "high plan medication copay " (+5)
+ "High cost statin prescription" (+10)
+ "Non-Formulary" (+10)



```mermaid
graph TD;
    A("Diabetes Statins PDC (SUPD)")-->|+10|B(("Cost Barrier"));
    E("Rx Costs above 50$")-->|+25|B;
    E1("Low Income")-->|+25|B;
    E2("Home ownership")-->|+10|B;
    E3("Gender")-->|+5|B
    F("high Deductible Amount")-->|+5|B;
    G("Non-Formulary")-->|+10|B;
    G1("copay's")-->|+5|B;
    G2("High cost statin prescription")-->|+5|B;
```



### Logistics/Self-efficacy    {number of features: 11, max points:90+}


+ "Diabetes Statins PDC (SUPD) " == 0 (+10)
+ "Education" =< High school (+15)
+ "Income" below 30%  percentile (+10)
+ "Age" > 70 (+10)
+ "didn't order via mail" (+5)
+ + "Distance from Pharmacy > 5 mile" (+15)
+ +  + "Population density low(Rural)"  (+5)  
+ "Depression/anti-anxiety  Medication" (+5)
+ "Diabetes complex Regime(Metformin +Insulin/sulfonylureas)" (+5)
+ "Taking drugs 3 times a day" (+10)
+ "Seasonal pattern in Drugs Refill (e.g weekends/Parts of the Day/near holidays)" (?)

```mermaid
graph TD;
  A("Diabetes Statins PDC (SUPD)")-->|+10|B("Logistics/Self-efficacy");
  C("Education")-->|+15|B;
  D("Income")-->|+10|B;
  E("Age")-->|+10|B;
  F("Distance from Pharmacy")-->|+15|B;
  G("Population density low(Rural)")-->|+5|B;
  F-->G;
  H-->F;
  H("order via mail")-->|+5|B;
  I("depression/anti-anxiety  Medication")-->|+5|B;
  J("Diabetes complex Regime")-->|+5|B;
  K(""Taking drugs 3 times a day"")-->|+10|B;
  L("Seasonal pattern in Drugs Refill ")-->|?|B;

  
```

###  Treatment necessity     {number of features: 9, max points:65}

+ "Diabetes Statins PDC (SUPD) " == 0 (+10)
+ "Age" < 70 (+10)
+ "gender == female" (+5)
+ "Race!=White" (+5)
+ "Not married" (+5)
+ "below the 25% percentile in pharmacy visits compare to the population" (+10)
+ "Education Level =< high school" (+5)
+ "Unique Drugs In use other then Diabetes  & Statin" (0:+10,1:+5)
+ + "Low 'PDC'  in  other drugs (e.g Vicodin)" (+5)

```mermaid
graph TD;
  A("Diabetes Statins PDC (SUPD)")-->|+10|B("Treatment necessity");
  C("Education")-->|+5|B;
  D("Age")-->|+10|B;
  E("gender")-->|+5|B;
  F("marriage status")-->|+5|B;
  G("pharmacy visits")-->|+10|B;
  H("Unique Drugs In use other then Diabetes  & Statin")-->|+10|B;
  I("other medication adherence (not just the measured one's)")-->|+5|B;
  H-->I;

  
```


### Reinforcement     {number of features: 9, max points:75}

+ "Diabetes Statins PDC (SUPD) " == 1 (+25)
+ "Diabetes Medication PDC >== 0.8" (+15)
+ "Mail order==True" (+5)
+ "90 days refill in the past==True" (+5)
+ "Education Level > high school" (+5)
+ "above the 66% percentile in income compare to the population" (+5)
+ "No Depression/anti-anxiety  Medication" (+5)
+ + "Only diabetes" (+10)
+ "No Pain relief  Medication" (+5)
+ + "Only diabetes" (+10)





```mermaid
graph TD;
  A("Diabetes Statins PDC (SUPD)")-->|+25|B("Reinforcement");
  C("Diabetes Medication PDC")-->|+15|B;
  D("Mail order")-->|+50|B;
  E("90 days refill in the pas")-->|+5|B;
  F("Education")-->|+5|B;
  H("Only diabetes")-->|+10|B;
  I("No Depression/anti-anxiety  Medication")-->|+5|B;
  I-->H;
  J-->H;
  J("No Pain relief  Medication")-->|+5|B;

  
```


### Knowledge {number of features: 1, max points:50}

+ "Diabetes Statins PDC (SUPD) " == Nan (+50)

```mermaid
graph TD;
  A("Diabetes Statins PDC (SUPD)")-->|+50|B("Knowledge");


  
```


# SPC

## Decision Factors

### Side Effects {number of features: 9, max points: 95}

 + "Statins PDC (SPC) " == 0 (+10)
 +  + '"Statins PDC (SPC) " == 0 & "Rasa/Aspirin PDC" > 0.8' (+15)
 +  "statins Dosage"  == high   (+15)
 +  "Pain Relief medication" (+5)
 +  "gender == female" (+10)
 +  "Unique Drugs In use other then Rasa & Statin" (1:+5,2+: +10)
 +  +  "Drugs In use" $\cap$ {liver ,kidney,thyroid} $\neq{\emptyset}$ (+10)
 +  +  "overweight drugs/diet supplements" (+10)
 +  +  "Diabetes" (+10)

```mermaid
graph TD;
    A("Statins PDC (SPC)")-->C("Statins PDC (SPC) & Rasa/Aspirin PDC");
    C-->|+15|B(("Side Effects"));
    A-->|+10|B;
    D("statins Dosage")-->|+15|B;
    E("Unique Drugs In use other then Rasa & Statin")-->E1("Drugs In use are for  {liver ,kidney,thyroid}");
    E-->E2("overweight drugs/diet supplements");
    E-->|+10|B;
    E1-->|+10|B;
    E2-->|+10|B;
    F("Diabetes")-->|+10|B;
    G("Gender")-->|+10|B;

```

### Feeling Fine {number of features: 8, max points:85}
+ "Statins PDC (SPC)" == 0 (+10)
+ "Age between 65 to 70" (+15)
+ "Gender==Male" (+5)
+ "below the 25% percentile in pharmacy visits compare to the population" (+10)
+ "no overweight medication" (+5)
+ + "no other medication other then Rasa" (+10)
+ "no smoking medication" (+5)
+ + "no other medication other then Rasa" (+10)
+ "no pain relief  medication" (+5)
+ + "no other medication other then Rasa" (+10)

  
```mermaid
graph TD;
    A("Statins PDC (SPC)")-->|+10|B(("Feeling Fine"));
    E("no overweight medication")-->E1("no other medication other then Rasa");
    E2("no smoking medication")-->E1;
    E3("no pain relief  medication")-->E1
    E-->|+5|B;
    E1-->|+10|B;
    E2-->|+5|B;
    E3-->|+5|B;
    F("Gender")-->|+5|B;
    G("below the 25% percentile in pharmacy visits compare to the population")-->|+10|B;
    R("Age")-->|15|B
```


### Cost Barrier   {number of features: 9, max points:105}

+ "Statins PDC (SPC)" == 0  (+10)
+ "Rx Costs above 50$" (+25)
+ "Low Income" (+25)
+ "Home ownership == 0" (+10)
+ "gender == female" (+5)
+ "high Deductible Amount" (+5)
+ "high plan medication copay " (+5)
+ "High cost statin prescription" (+10)
+ "Non-Formulary" (+10)



```mermaid
graph TD;
    A("Statins PDC (SPC)")-->|+10|B(("Cost Barrier"));
    E("Rx Costs above 50$")-->|+25|B;
    E1("Low Income")-->|+25|B;
    E2("Home ownership")-->|+10|B;
    E3("Gender")-->|+5|B
    F("high Deductible Amount")-->|+5|B;
    G("Non-Formulary")-->|+10|B;
    G1("copay's")-->|+5|B;
    G2("High cost statin prescription")-->|+5|B;
```



### Logistics/Self-efficacy    {number of features: 11, max points:90+}


+ "Statins PDC (SPC)" == 0 (+10)
+ "Education" =< High school (+15)
+ "Income" below 30%  percentile (+10)
+ "Age" < 65  (+5)
+ "not married" (+5)
+ "didn't order via mail" (+5)
+ + "Distance from Pharmacy > 5 mile" (+15)
+ +  + "Population density low(Rural)"  (+5)  
+ "Depression/anti-anxiety  Medication" (+5)
+ "No other Drugs then Rasa" (+10)
+ "Seasonal pattern in Drugs Refill (e.g weekends/Parts of the Day/near holidays)" (?)

```mermaid
graph TD;
  A("Statins PDC (SPC)")-->|+10|B("Logistics/Self-efficacy");
  C("Education")-->|+15|B;
  D("Income")-->|+10|B;
  E("Age")-->|+5|B;
  F("Distance from Pharmacy")-->|+15|B;
  G("Population density low(Rural)")-->|+5|B;
  F-->G;
  H-->F;
  H("order via mail")-->|+5|B;
  I("depression/anti-anxiety  Medication")-->|+5|B;
  J("No other Drugs then Rasa")-->|+10|B;
  L("Seasonal pattern in Drugs Refill ")-->|?|B;

  
```

###  Treatment necessity     {number of features: 9, max points:65}

+ "Statins PDC (SPC)" == 0 (+10)
+ "Age" < 70 (+10)
+ "gender == female" (+5)
+ "Race!=White" (+5)
+ "Not married" (+5)
+ "below the 25% percentile in pharmacy visits compare to the population" (+10)
+ "Education Level =< high school" (+5)
+ "Unique Drugs In use other then rasa  & Statin" (0:+10,1:+5)
+ + "Low 'PDC'  in  other drugs (e.g Vicodin)" (+5)

```mermaid
graph TD;
  A("Statins PDC (SPC)")-->|+10|B("Treatment necessity");
  C("Education")-->|+5|B;
  D("Age")-->|+10|B;
  E("gender")-->|+5|B;
  F("marriage status")-->|+5|B;
  G("pharmacy visits")-->|+10|B;
  H("Unique Drugs In use other then rasa  & Statin")-->|+10|B;
  I("other medication adherence (not just the measured one's)")-->|+5|B;
  H-->I;

  
```


### Reinforcement     {number of features: 9, max points:75}

+ "Statins PDC (SPC)" == 1 (+25)
+ "rasa Medication PDC >== 0.8" (+15)
+ "Mail order==True" (+5)
+ "90 days refill in the past==True" (+5)
+ "Education Level > high school" (+5)
+ "above the 66% percentile in income compare to the population" (+5)
+ "No more then 1 extra drug to rasa" (+5)
+ + "No Depression/anti-anxiety  Medication"(+5)
+ + "Only Rasa" (+10)


```mermaid
graph TD;
  A("Statins PDC (SPC)")-->|+25|B("Reinforcement");
  C("Rasa Medication PDC")-->|+15|B;
  D("Mail order")-->|+5|B;
  E("90 days refill in the pas")-->|+5|B;
  F("Education")-->|+5|B;
  H("Only rasa")-->|+10|B;
  I("No more then 1 extra drug to rasa")-->|+5|B;
  I-->H;
  I-->J;
  J("No Depression/anti-anxiety  Medication")-->|+5|B;

  
```


### Knowledge {number of features: 1, max points:50}

+ "Statins PDC (SPC)" == Nan (+50)

```mermaid
graph TD;
  A("Statins PDC (SPC)")-->|+50|B("Knowledge");


  
```

# Diabetes 

## Decision Factors

### Side Effects {number of features: 6, max points: 65}

 +  "Diabetes Medication PDC" < .8 (+10)
 +  "Second line treatment (e.g Sulfonylureas /insulin)" (+10)
 +  "Insulin Dosage"  > 8 units   (+15)
 +  "gender == female" (+10)
 +  "Unique Drugs In use other then diabetes" (1:+5,2+: +10)
 +  +  "overweight drugs/diet supplements" (+10)

```mermaid
graph TD;
    A("Diabetes Medication PDC")-->|+10|B(("Side Effects"));
    D("Insulin Dosage")-->|+15|B;
    D1("Second line treatment (e.g Sulfonylureas /insulin)")-->B;
    E("Unique Drugs In use other then diabetes")-->E2("overweight drugs/diet supplements");
    E-->|+10|B;
    E2-->|+10|B;
    G("Gender")-->|+10|B;

```

### Feeling Fine {number of features: 10, max points:85}
+ "Diabetes Medication PDC" < .8 (+10)
+ "Age between 65 to 70" (+15)
+ "Gender==Male" (+5)
+ "below the 25% percentile in pharmacy visits compare to the population" (+10)
+ "no overweight medication" (+5)
+ + "no other medication other then Diabetes" (+10)
+ "no smoking medication" (+5)
+ + "no other medication other then Diabetes (+10)
+ "no pain relief  medication" (+5)
+ + "no other medication other then Diabetes" (+10)

  
```mermaid
graph TD;
    A("Diabetes Medication PDC")-->|+10|B(("Feeling Fine"));
    E("no overweight medication")-->E1("no other medication other then Diabetes");
    E2("no smoking medication")-->E1;
    E3("no pain relief  medication")-->E1
    E-->|+5|B;
    E1-->|+10|B;
    E2-->|+5|B;
    E3-->|+5|B;
    F("Gender")-->|+5|B;
    G("below the 25% percentile in pharmacy visits compare to the population")-->|+10|B;
    R("Age")-->|15|B
```


### Cost Barrier   {number of features: 9, max points:105}

+ "Diabetes Medication PDC" < .8  (+10)
+ "Rx Costs above 50$" (+25)
+ "Low Income" (+25)
+ "Home ownership == 0" (+10)
+ "gender == female" (+5)
+ "high Deductible Amount" (+5)
+ "high plan medication copay " (+5)
+ "High cost statin prescription" (+10)
+ "Non-Formulary" (+10)



```mermaid
graph TD;
    A("Diabetes Medication PDC")-->|+10|B(("Cost Barrier"));
    E("Rx Costs above 50$")-->|+25|B;
    E1("Low Income")-->|+25|B;
    E2("Home ownership")-->|+10|B;
    E3("Gender")-->|+5|B
    F("high Deductible Amount")-->|+5|B;
    G("Non-Formulary")-->|+10|B;
    G1("copay's")-->|+5|B;
    G2("High cost statin prescription")-->|+5|B;
```



### Logistics/Self-efficacy    {number of features: 12, max points:90+}


+ "Diabetes Medication PDC" < .8 (+10)
+ "Education" =< High school (+15)
+ "Income" below 30%  percentile (+10)
+ "Age" < 65  (+5)
+ "not married" (+5)
+ "didn't order via mail" (+5)
+ + "Distance from Pharmacy > 5 mile" (+15)
+ +  + "Population density low(Rural)"  (+5)  
+ "Depression/anti-anxiety  Medication" (+5)
+ "Seasonal pattern in Drugs Refill (e.g weekends/Parts of the Day/near holidays)" (?)
+ "second line treatment"  (+10)
+ + "third line treatment" (+10)

```mermaid
graph TD;
  A("Diabetes Medication PDC")-->|+10|B("Logistics/Self-efficacy");
  C("Education")-->|+15|B;
  D("Income")-->|+10|B;
  E("Age")-->|+5|B;
  F("Distance from Pharmacy")-->|+15|B;
  G("Population density low(Rural)")-->|+5|B;
  F-->G;
  H-->F;
  H("order via mail")-->|+5|B;
  I("depression/anti-anxiety  Medication")-->|+5|B;
  J("second line treatment")-->|+10|B;
  J1("third line treatment")-->|+10|B;
  J-->J1;
  L("Seasonal pattern in Drugs Refill ")-->|?|B;

  
```


### Reinforcement     {number of features: 9, max points:70}

+ "Diabetes Medication PDC" >= .8 (+25)
+ "other Medication PDC >== 0.8" (+15)
+ "Mail order==True" (+5)
+ "90 days refill in the past==True" (+5)
+ "Education Level > high school" (+5)
+ "above the 66% percentile in income compare to the population" (+5)
+ "No more then 1 extra drug refill  to rasa" (+5)
+ + "No Depression/anti-anxiety  Medication"(+5)
+ Age<70 (+10)


```mermaid
graph TD;
  A("Diabetes Medication PDC")-->|+25|B("Reinforcement");
  C("other Medication PDC")-->|+15|B;
  D("Mail order")-->|+5|B;
  E("90 days refill in the pas")-->|+5|B;
  F("Education")-->|+5|B;
  H("age")-->|+10|B;
  I("No more then 1 extra drug refill to diabetes")-->|+5|B;
  I-->J;
  J("No Depression/anti-anxiety  Medication")-->|+5|B;

  
```








# Rasa 

## Decision Factors

### Side Effects {number of features: 5, max points: 50}

 +  "Rasa Medication PDC" < .8 (+10)
 +  "gender == male" (+10)
 +  "Unique Drugs In use other then Rasa " (1:+5,2+: +10)
 +  +  "diabetes/kidney drugs" (+10)
 +  "dosage"== High (+10)

```mermaid
graph TD;
    A("Rasa Medication PDC")-->|+10|B(("Side Effects"));
    E("Unique Drugs In use other then Rasa ")-->E2("diabetes/kidney drugs");
    E-->|+10|B;
    E2-->|+10|B;
    G("Gender")-->|+10|B;
    F("dosage")-->|+10|B

```

### Feeling Fine {number of features: 10, max points:85}
+ "Rasa Medication PDC" < .8 (+10)
+ "Age between 65 to 70" (+15)
+ "Gender==Male" (+5)
+ "below the 25% percentile in pharmacy visits compare to the population" (+10)
+ "no overweight medication" (+5)
+ + "no other medication other then Rasa" (+10)
+ "no smoking medication" (+5)
+ + "no other medication other then Rasa" (+10)
+ "no pain relief  medication" (+5)
+ + "no other medication other then Rasa" (+10)

  
```mermaid
graph TD;
    A("Rasa Medication PDC")-->|+10|B(("Feeling Fine"));
    E("no overweight medication")-->E1("no other medication other then Rasa");
    E2("no smoking medication")-->E1;
    E3("no pain relief  medication")-->E1
    E-->|+5|B;
    E1-->|+10|B;
    E2-->|+5|B;
    E3-->|+5|B;
    F("Gender")-->|+5|B;
    G("below the 25% percentile in pharmacy visits compare to the population")-->|+10|B;
    R("Age")-->|15|B
```


### Cost Barrier   {number of features: 9, max points:105}

+ "Rasa Medication PDC" < .8  (+10)
+ "Rx Costs above 50$" (+25)
+ "Low Income" (+25)
+ "Home ownership == 0" (+10)
+ "gender == female" (+5)
+ "high Deductible Amount" (+5)
+ "high plan medication copay " (+5)
+ "High cost statin prescription" (+10)
+ "Non-Formulary" (+10)



```mermaid
graph TD;
    A("Rasa Medication PDC")-->|+10|B(("Cost Barrier"));
    E("Rx Costs above 50$")-->|+25|B;
    E1("Low Income")-->|+25|B;
    E2("Home ownership")-->|+10|B;
    E3("Gender")-->|+5|B
    F("high Deductible Amount")-->|+5|B;
    G("Non-Formulary")-->|+10|B;
    G1("copay's")-->|+5|B;
    G2("High cost statin prescription")-->|+5|B;
```



### Logistics/Self-efficacy    {number of features: 12, max points:90+}


+ "Rasa Medication PDC" < .8 (+10)
+ "Education" =< High school (+15)
+ "Income" below 30%  percentile (+10)
+ "Age" < 65  (+5)
+ "not married" (+5)
+ "didn't order via mail" (+5)
+ + "Distance from Pharmacy > 5 mile" (+15)
+ +  + "Population density low(Rural)"  (+5)  
+ "Depression/anti-anxiety  Medication" (+5)
+ "Seasonal pattern in Drugs Refill (e.g weekends/Parts of the Day/near holidays)" (?)


```mermaid
graph TD;
  A("Rasa Medication PDC")-->|+10|B("Logistics/Self-efficacy");
  C("Education")-->|+15|B;
  D("Income")-->|+10|B;
  E("Age")-->|+5|B;
  F("Distance from Pharmacy")-->|+15|B;
  G("Population density low(Rural)")-->|+5|B;
  F-->G;
  H-->F;
  H("order via mail")-->|+5|B;
  I("depression/anti-anxiety  Medication")-->|+5|B;
  J("second line treatment")-->|+10|B;
  J1("third line treatment")-->|+10|B;
  J-->J1;
  L("Seasonal pattern in Drugs Refill ")-->|?|B;

  
```


### Reinforcement     {number of features: 9, max points:70}

+ "Rasa Medication PDC" >= .8 (+25)
+ "other Medication PDC >== 0.8" (+15)
+ "Mail order==True" (+5)
+ "90 days refill in the past==True" (+5)
+ "Education Level > high school" (+5)
+ "above the 66% percentile in income compare to the population" (+5)
+ "No more then 1 extra drug refill  to rasa" (+5)
+ + "No Depression/anti-anxiety  Medication"(+5)
+ Age<70 (+10)


```mermaid
graph TD;
  A("Rasa Medication PDC")-->|+25|B("Reinforcement");
  C("other Medication PDC")-->|+15|B;
  D("Mail order")-->|+5|B;
  E("90 days refill in the pas")-->|+5|B;
  F("Education")-->|+5|B;
  H("age")-->|+10|B;
  I("No more then 1 extra drug refill to diabetes")-->|+5|B;
  I-->J;
  J("No Depression/anti-anxiety  Medication")-->|+5|B;

  
```


# Statins 

## Decision Factors

### Side Effects {number of features: 5, max points: 50}

 +  "Statin  Medication PDC" < .8 (+10)
 +  "Unique Drugs In use other then Rasa " (1:+5,2+: +10)
 +  +  "kidney ,liver or thyroid drugs" (+10)
 +  +  "Diet supplements Overwhight medications" (+5)
 +  "dosage"== Medium/High (+10)
 +  "gender" == Female
  

```mermaid
graph TD;
    A("Statin Medication PDC")-->|+10|B(("Side Effects"));
    E("Unique Drugs In use other then Rasa ")-->E2("kidney ,liver or thyroid drugs");
    E-->E3("Diet supplements Overwhight medications");
    E-->|+10|B;
    E2-->|+10|B;
    E3-->|+5|B;
    F("dosage")-->|+10|B;
    F1("gender")-->|+10|B;

```

### Feeling Fine {number of features: 10, max points:85}
+ "Statin Medication PDC" < .8 (+10)
+ "Age between 65 to 70" (+15)
+ "Gender==Male" (+5)
+ "below the 25% percentile in pharmacy visits compare to the population" (+10)
+ "no overweight medication" (+5)
+ + "no other medication other then Rasa" (+10)
+ "no smoking medication" (+5)
+ + "no other medication other then Rasa" (+10)
+ "no pain relief  medication" (+5)
+ + "no other medication other then Rasa" (+10)

  
```mermaid
graph TD;
    A("Statin Medication PDC")-->|+10|B(("Feeling Fine"));
    E("no overweight medication")-->E1("no other medication other then Rasa");
    E2("no smoking medication")-->E1;
    E3("no pain relief  medication")-->E1
    E-->|+5|B;
    E1-->|+10|B;
    E2-->|+5|B;
    E3-->|+5|B;
    F("Gender")-->|+5|B;
    G("below the 25% percentile in pharmacy visits compare to the population")-->|+10|B;
    R("Age")-->|15|B
```


### Cost Barrier   {number of features: 9, max points:105}

+ "Statin Medication PDC" < .8  (+10)
+ "Rx Costs above 50$" (+25)
+ "Low Income" (+25)
+ "Home ownership == 0" (+10)
+ "gender == female" (+5)
+ "high Deductible Amount" (+5)
+ "high plan medication copay " (+5)
+ "High cost statin prescription" (+10)
+ "Non-Formulary" (+10)



```mermaid
graph TD;
    A("Statin Medication PDC")-->|+10|B(("Cost Barrier"));
    E("Rx Costs above 50$")-->|+25|B;
    E1("Low Income")-->|+25|B;
    E2("Home ownership")-->|+10|B;
    E3("Gender")-->|+5|B
    F("high Deductible Amount")-->|+5|B;
    G("Non-Formulary")-->|+10|B;
    G1("copay's")-->|+5|B;
    G2("High cost statin prescription")-->|+5|B;
```



### Logistics/Self-efficacy    {number of features: 12, max points:90+}


+ "Statin Medication PDC" < .8 (+10)
+ "Education" =< High school (+15)
+ "Income" below 30%  percentile (+10)
+ "Age" < 65  (+5)
+ "not married" (+5)
+ "didn't order via mail" (+5)
+ + "Distance from Pharmacy > 5 mile" (+15)
+ +  + "Population density low(Rural)"  (+5)  
+ "Depression/anti-anxiety  Medication" (+5)
+ "Seasonal pattern in Drugs Refill (e.g weekends/Parts of the Day/near holidays)" (?)


```mermaid
graph TD;
  A("Statin Medication PDC")-->|+10|B("Logistics/Self-efficacy");
  C("Education")-->|+15|B;
  D("Income")-->|+10|B;
  E("Age")-->|+5|B;
  F("Distance from Pharmacy")-->|+15|B;
  G("Population density low(Rural)")-->|+5|B;
  F-->G;
  H-->F;
  H("order via mail")-->|+5|B;
  I("depression/anti-anxiety  Medication")-->|+5|B;
  J("second line treatment")-->|+10|B;
  J1("third line treatment")-->|+10|B;
  J-->J1;
  L("Seasonal pattern in Drugs Refill ")-->|?|B;

  
```


### Reinforcement     {number of features: 9, max points:70}

+ "Statin Medication PDC" >= .8 (+25)
+ "other Medication PDC >== 0.8" (+15)
+ "Mail order==True" (+5)
+ "90 days refill in the past==True" (+5)
+ "Education Level > high school" (+5)
+ "above the 66% percentile in income compare to the population" (+5)
+ "No more then 1 extra drug refill  to rasa" (+5)
+ + "No Depression/anti-anxiety  Medication"(+5)
+ Age<70 (+10)


```mermaid
graph TD;
  A("Statin Medication PDC")-->|+25|B("Reinforcement");
  C("other Medication PDC")-->|+15|B;
  D("Mail order")-->|+5|B;
  E("90 days refill in the pas")-->|+5|B;
  F("Education")-->|+5|B;
  H("age")-->|+10|B;
  I("No more then 1 extra drug refill to diabetes")-->|+5|B;
  I-->J;
  J("No Depression/anti-anxiety  Medication")-->|+5|B;

  
```