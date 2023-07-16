# QA on Raw Data Process 
----------------------------------------------
Note that:
+ The size/number of member_id's in the features table has to be equal in size to md_member table
+ The below descriptions are relevant when data is filtered for the last snapshot and only one organization at a time

Also,
+ Data elements that are constant or Unsupported that appear in Decision Model will damage it and need to be removed 
+ Correlated data elements within the same decision factor will cause disproportion in the Primary DFs assignment 
+ Missing data elements that appear in Decision Model damage it and need to be considered for removal

## Rx Claims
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
|  8 | days_supply            | largest groups are 30,90                                        |
|  9 | mail_order_code        | should be almost entirely false                                 |
| 10 | prescription_fill_date | max value is no later than today, values are distributed mostly uniformly across the year (as function of number of members at that time of the year) |
| 11 | dispense_quantity      | largest groups are 30,90                                        |
| 12 | generic                | most values should be true - it's ok if all true                |
| 13 | formulary              | 90 percent and above values should be true                      |
| 14 | patient_co_pay         | poisson distribution, most values ~0. never larger than the corresponding drug cost |
| 15 | paid_date              | max value is no later than today, values are distributed mostly uniformly across the year (as function of number of members at that time of the year) |
| 16 | therapeutic_class_code |                                                                 |
| 17 | claim_status           |                                                                 |
| 18 | pharmacy_zip           |                                                                 |
| 19 | drug_tier              | max is 5, most values should be 1, next largest group is 3      |
| 20 | drug_cost              | poisson distribution, values are larger/equal to copay.         |
| 21 | snapshot_ts_utc        |                                                                 |


## Gaps
### Variables Statistical validations


|    | data elements            | statistical tests                                                             |
|---:|:-------------------------|:------------------------------------------------------------------------------|
|  0 | member_id                |                                                                               |
|  1 | org_code                 |                                                                               |
|  2 | record_update_time       |                                                                               |
|  3 | measure_id               |                                                                               |
|  4 | compliant_date           |                                                                               |
|  5 | compliance_value         | values between 0 and 1. distribution constantly changes due to new members and effect of messages. almost all values are non-null and in line with number of members in md_members. for discrete measures (e.g. SUPD/SPC) the value should change maximum 1 time per year |
|  6 | allowable_days_remaining |                                                                               |
|  7 | snapshot_ts_utc          |                                                                               |


## MD members
### Variables Statistical validations

|    | data elements            | statistical tests                                                             |
|---:|:-------------------------|:------------------------------------------------------------------------------|
|  0 | member_id                | all unique values                                                             |
|  1 | org_code                 |                                                                               |
|  2 | app_code                 |                                                                               |
|  3 | birthday (age)           | most values in range of 60-80                                                 |
|  4 | gender                   | should be somewhat 50-50                                                      |
|  5 | first_name               |                                                                               |
|  6 | last_name                |                                                                               |
|  7 | city                     |                                                                               |
|  8 | county                   |                                                                               |
|  9 | state                    |                                                                               |
| 10 | zip_code                 | all values should by in the table data_enrichment                             |
| 11 | email                    | all unique values                                                             |
| 12 | race                     | largest group is white                                                        |
| 13 | lis                      | max value is 4, the largest group is 0                                        |
| 14 | snapshot_ts_utc          |                                                                               |
| 15 | disability               | most values are false                                                         |
| 16 | join_ts_utc              |                                                                               |


## Eligibility
### Variables Statistical validations

|    | data elements            | statistical tests                                                             |
|---:|:-------------------------|:------------------------------------------------------------------------------|
|  0 | member_id                |                                                                               |
|  1 | org_code                 |                                                                               |
|  2 | medical_coverage_begin   | minimum value is the beginning of the year that contract with MedOrion started |
|  3 | medical_coverage_end     | maximum value is the end of the current year                                  |
|  4 | medical_plan_code        |                                                                               |
|  5 | benefits_plan_code       |                                                                               |
|  6 | contracts_100day         |                                                                               |
|  7 | h_contract               |                                                                               |
|  8 | snapshot_ts_utc          |                                                                               |
|  9 | new_in_plan              | most values should be null (after initial list of members was loaded)         |
| 10 | transportation_benefits  | most values should be null                                                    |
| 11 | current_year_benefit_phase | the combined size of group 3 and 4 should be smaller than groups 1 and 2    |                                                                   

## Chronic Conditions
### Variables Statistical validations

|    | data elements            | statistical tests                                                             |
|---:|:-------------------------|:------------------------------------------------------------------------------|
|  0 | member_id                |                                                                               |
|  1 | org_code                 |                                                                               |
|  2 | record_update_time       |                                                                               |
|  3 | has_heart_failure        |                                                                               |
|  4 | has_chronic_kidney_disease | should be highly correlated with diabetes                                   |
|  5 | has_cancer               |                                                                               |
|  6 | has_copd                 |                                                                               |
|  7 | has_depression           | 1-5 percent of the members should have true                                   |
|  8 | has_diabetes             | should be compatible with the number of members with supd measure             |
|  9 | has_ischemic_heart_disease |                                                                             |
| 10 | stroke_transient_ischemic_attack |                                                                       |
| 11 | snapshot_ts_utc          |                                                                               |   