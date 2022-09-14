# QA on Raw Data Process 
----------------------------------------------

## Rx Claims

### Alerts

+ Data elements that are constant or Unsupported that  appear in Decision Model will damage it  and need to be removed 
+ Correlated  data elements within the same decision factor will cause disproportion in the Primary  DFs assignment 
+ Missing data elements that appear in Decision Model damage it  and need to be considered for removal

### Variables Statistical validations

|    | data elements          | statistical tests                                               |
|---:|:-----------------------|:----------------------------------------------------------------|
|  0 | member_id              |                                                                 |
|  1 | claim_id               | 100 percent unique values                                       |
|  2 | prescription_fill_date | in the range of 2018-2022                                       |
|  3 | drug_name              |                                                                 |
|  4 | dosage                 |                                                                 |
|  5 | days_supply            | the mass of the values  should be concentrating on 30,60,90     |
|  6 | first_fill             | in the range of 2018-2022                                       |
|  7 | mail_order_code        |                                                                 |
|  8 | drug_ndc_code          |                                                                 |
|  9 | dispense_quantity      | max is 360                                                      |
| 10 | generic                | most values should be true                                      |
| 11 | formulary              | 90 percent and above values should be true                      |
| 12 | patient_co_pay         | the mass of the values should be concentrating on 50$ and below |
| 13 | paid_date              | in the range of 2018-2022                                       |
| 14 | pharmacy_zip           |                                                                 |
| 15 | therapeutic_class_code |                                                                 |
| 16 | claim_status           | 90 percent and above values should be P                         |
| 17 | drug_tier              | all values should be below 5 with the mass concentrating on 1   |
| 18 | drug_cost              | the mass of the values should be concentrating on 50$ and below |
| 19 | org_code               |                                                                 |
| 20 | snapshot_ts_utc        |                                                                 |
| 21 | dosage_unit_of_measure |                                                                 |


## Gaps

### Alerts

+ Data elements that are constant or Unsupported that  appear in Decision Model will damage it  and need to be removed 
+ Correlated  data elements within the same decision factor will cause disproportion in the Primary  DFs assignment 
+ Missing data elements that appear in Decision Model damage it  and need to be considered for removal

### Variables Statistical validations


|    | data elements            | statistical tests                                                             |
|---:|:-------------------------|:------------------------------------------------------------------------------|
|  0 | member_id                |                                                                               |
|  1 | org_code                 |                                                                               |
|  2 | record_update_time       |                                                                               |
|  3 | measure_id               |                                                                               |
|  4 | compliant_date           | in the range of 2018-2022                                                     |
|  5 | compliance_value         | values between 0 to 1, the mass of the values  should be concentrating on 0.8 |
|  6 | allowable_days_remaining |                                                                               |
|  7 | snapshot_ts_utc          |                                                                               |

## MD members

### Alerts

+ Data elements that are constant or Unsupported that  appear in Decision Model will damage it  and need to be removed 
+ Correlated  data elements within the same decision factor will cause disproportion in the Primary  DFs assignment 
+ Missing data elements that appear in Decision Model damage it  and need to be considered for removal

### Variables Statistical validations

|    | data elements            | statistical tests                                                             |
|---:|:-------------------------|:------------------------------------------------------------------------------|
|  0 | member_id                |  No duplicates                                                                              |
|  1 | org_code                 |                                                                               |
|  2 | app_code                 |                                                                               |
|  3 | email                    | No duplicates                                                                              |
|  4 | zip_code                   | in the range of 2018-2022                                                     |
|  5 | first_name          | values between 0 to 1, the mass of the values  should be concentrating on 0.8 |
|  6 | last_name             |                                                                               |
|  7 | phone           |                                                                               |
|  7 | birthday           |        age between 65 -105                                                                      |
|  7 | snapshot_ts_utc           |                                                                               |
|  7 | gender           |                                                                               |




## MD members

### Alerts

+ Data elements that are constant or Unsupported that  appear in Decision Model will damage it  and need to be removed 
+ Correlated  data elements within the same decision factor will cause disproportion in the Primary  DFs assignment 
+ Missing data elements that appear in Decision Model damage it  and need to be considered for removal

### Variables Statistical validations

|    | data elements            | statistical tests                                                             |
|---:|:-------------------------|:------------------------------------------------------------------------------|
|  0 | member_id                |  No duplicates                                                                              |
|  1 | org_code                 |                                                                               |
|  2 | app_code                 |                                                                               |
|  3 | email                    | No duplicates                                                                              |
|  4 | zip_code                   | in the range of 2018-2022                                                     |
|  5 | first_name          | values between 0 to 1, the mass of the values  should be concentrating on 0.8 |
|  6 | last_name             |                                                                               |
|  7 | phone           |                                                                               |
| 8 | birthday           |        age between 65 -105                                                                      |
|  9 | snapshot_ts_utc           |                                                                               |
|  10 | gender           |                                                                               |
|  11 | lis           |     values in {NA,1,2,3,4}, the mass of the values  should NA                                                                          |


## Eligibility

### Alerts

+ Data elements that are constant or Unsupported that  appear in Decision Model will damage it  and need to be removed 
+ Correlated  data elements within the same decision factor will cause disproportion in the Primary  DFs assignment 
+ Missing data elements that appear in Decision Model damage it  and need to be considered for removal

### Variables Statistical validations

|    | data elements            | statistical tests                                                             |
|---:|:-------------------------|:------------------------------------------------------------------------------|
|  0 | member_id                |  No duplicates                                                                              |
|  1 | medical_coverage_begin               |       in the range of 2000-2022                                                                        |
|  2 | medical_coverage_end   |         in the range of 2000-2050                                                                       |
|  3 | medical_plan_code                                |                                                                               |
|  4 | benefits_plan_code                             | in the range of 2018-2022                                                     |
|  5 | contracts_100day  (allowed_drug_days)         | the mass of the values  should be concentrating on 30,60,90 |
|  6 | snapshot_ts_utc           |                                                                               |


## Features 

### Alerts

+ Data elements that are constant or Unsupported that  appear in Decision Model will damage it  and need to be removed 
+ Correlated  data elements within the same decision factor will cause disproportion in the Primary  DFs assignment 
+ Missing data elements that appear in Decision Model damage it  and need to be considered for removal

### Variables Statistical validations

|    | data elements            | statistical tests                                                             |
|---:|:-------------------------|:------------------------------------------------------------------------------|
|  0 | member_id                |  No duplicates                                                                              |
|  1 | has_Diabetes               |                                                                            |
|  2 | has_Asthma   |                                                                              |
|  3 | has_Obesity                                |                                                                               |
|  4 | has_COPD                           |                                                   |
|  5 | has_Hypertension         | |
|  6 | has_Kidney           |                                                                               |
|  7 | has_Liver   |                                                                              |
|  8 | has_Depression                                |                                                                               |
|  9 | has_COPD                           |                                                   |
|  10 | has_Statins         | |
|  11 | Tenure         | positive >0|
|  12 | last_PDC  | values between 0 to 1, the mass of the values  should be concentrating on 0.8|
|  13 | PDC_slope   | the mass of the values  should be concentrating around 0                                                                             |
|  14 | pharmacy distance                                |                                                                               |

