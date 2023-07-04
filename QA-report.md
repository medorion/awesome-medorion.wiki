# QA on Raw Data Process 
----------------------------------------------

## Rx Claims

### Alerts

+ Data elements that are constant or Unsupported that appear in Decision Model will damage it and need to be removed 
+ Correlated data elements within the same decision factor will cause disproportion in the Primary DFs assignment 
+ Missing data elements that appear in Decision Model damage it and need to be considered for removal

### Variables Statistical validations

|    | data elements          | statistical tests                                               |
|---:|:-----------------------|:----------------------------------------------------------------|
|  0 | member_id              | all values are also in md_members                               |
|  1 | org_code               |                                                                 |
|  2 | claim_id               | 100 percent unique values                                       |
|  3 | drug_ndc_code          |                                                                 |
|  4 | drug_name              | all values should be in the table drug_illness (if not, adjust drug_illness) |
|  5 | first_fill             |                                                                 |
|  6 | dosage                 |                                                                 |
|  7 | dosage_unit_of_measure |                                                                 |
|  8 | days_supply            | the mass of the values should be concentrated on 30,90          |
|  9 | mail_order_code        | should be almost entirely false                                 |
| 10 | prescription_fill_date | max value is no later than today, values are distributed mostly uniformly across the year (as function of number of members at that time of the year) |
| 11 | dispense_quantity      | the mass of the values should be concentrated on 30,90          |
| 12 | generic                | most values should be true                                      |
| 13 | formulary              | 90 percent and above values should be true                      |
| 14 | patient_co_pay         | poisson distribution, most values ~0                            |
| 15 | paid_date              | max value is no later than today, values are distributed mostly uniformly across the year (as function of number of members at that time of the year) |
| 16 | therapeutic_class_code |                                                                 |
| 17 | claim_status           |                                                                 |
| 18 | pharmacy_zip           |                                                                 |
| 19 | drug_tier              | max is 5, most values should be 1, next largest group is 3      |
| 20 | drug_cost              | the mass of the values should be concentrating on 50$ and below |
| 21 | snapshot_ts_utc        |                                                                 |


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
|  4 | zip_code                   | (maybe check it's a valid zip code?)                                                     |
|  5 | first_name          |    |
|  6 | last_name             |                                                                               |
|  7 | phone           |                                                                               |
| 8 | birthday           |        age between 65 -105                                                                      |
|  9 | snapshot_ts_utc           |                                                                               |
|  10 | gender           |                                                                               |
|  11 | lis           |     values in {0,1,2,3,4}, the mass of the values should be 0                                                                          |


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
|  4 | benefits_plan_code                             |                                                      |
|  5 | contracts_100day  (allowed_drug_days)         |  |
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

