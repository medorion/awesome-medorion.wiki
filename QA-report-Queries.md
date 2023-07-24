### Rx Claims

#### Assumption 0: All member_id values are also in md_members

```sql
SELECT COUNT(*) AS count_valid
FROM rx_data r
LEFT JOIN md_members m ON r.member_id = m.member_id
WHERE m.member_id IS NULL
```

| count_valid |
|-------------|
| 0           |

#### Assumption 1: org_code is not validated statistically

#### Assumption 2: claim_id has 100 percent unique values 


```sql
SELECT COUNT(DISTINCT claim_id) AS unique_count
FROM rx_data
```

| unique_count |
|--------------|
| [total count] |

#### Assumption 3: drug_ndc_code is not validated statistically

#### Assumption 4: All drug_name values should be in the table drug_illness (if not, adjust drug_illness)

```sql
SELECT COUNT(*) AS count_valid
FROM rx_data r
LEFT JOIN drug_illness d ON r.drug_name = d.drug_name
WHERE d.drug_name IS NULL
```

| count_valid |
|-------------|
| 0           |

#### Assumption 5: first_fill is not validated statistically

#### Assumption 6: dosage is not validated statistically

#### Assumption 7: dosage_unit_of_measure is not validated statistically

#### Assumption 8: days_supply largest groups are 30 and 90

```sql
SELECT days_supply, COUNT(*) AS count
FROM rx_data
GROUP BY days_supply
ORDER BY count DESC
LIMIT 5
```

| days_supply | count |
|-------------|-------|
| 30          | [count] |
| 90          | [count] |
| ...         | ...   |

#### Assumption 9: mail_order_code should be almost entirely false

```sql
SELECT mail_order_code, COUNT(*) AS count
FROM rx_data
GROUP BY mail_order_code
```

| mail_order_code | count |
|-----------------|-------|
| false           | [count] |
| true            | [count] |

#### Assumption 10: prescription_fill_date max value is no later than today, values are distributed mostly uniformly across the year (as function of number of members at that time of the year)

```sql
SELECT MAX(prescription_fill_date) AS max_date
FROM rx_data
```

| max_date     |
|--------------|
| [maximum dateallowed] |

#### Assumption 11: dispense_quantity largest groups are 30 and 90

```sql
SELECT dispense_quantity, COUNT(*) AS count
FROM rx_data
GROUP BY dispense_quantity
ORDER BY count DESC
LIMIT 5
```

| dispense_quantity | count |
|-------------------|-------|
| 30                | [count] |
| 90                | [count] |
| ...               | ...   |

#### Assumption 12: generic most values should be true - it's okay if all are true

```sql
SELECT generic, COUNT(*) AS count
FROM rx_data
GROUP BY generic
```

| generic | count |
|---------|-------|
| true    | [count] |
| false   | [count] |

#### Assumption 13: formulary 90 percent and above values should be true

```sql
SELECT COUNT(IF(formulary = 'true', 1, NULL)) AS count_val_true,
       COUNT(IF(formulary = 'false', 1, NULL)) AS count_val_false,
       (COUNT(IF(formulary = 'true', 1, NULL)) / COUNT(*)) * 100 AS percentage_true
FROM rx_data
```

| count_val_true| count_val_false | percentage_true |
|-----------------|-----------------|-----------------|
| [count]         | [count]         | [percentage]    |

#### Assumption 14: patient_co_pay follows a Poisson distribution, with most values around 0, and never larger than the corresponding drug cost

```sql
SELECT COUNT(IF(patient_co_pay > drug_cost, 1, NULL)) AS count_invalid
FROM rx_data
```

| count_invalid |
|---------------|
| 0             |

#### Assumption 15: paid_date max value is no later than today, values are distributed mostly uniformly across the year (as function of number of members at that time of the year)

```sql
SELECT MAX(paid_date) AS max_date
FROM rx_data
```

| max_date     |
|--------------|
| [maximum date allowed] |

#### Assumption 16: therapeutic_class_code is not validated statistically

#### Assumption 17: claim_status is not validated statistically

#### Assumption 18: pharmacy_zip is not validated statistically

#### Assumption 19: drug_tier has a maximum of 5, with most values being 1 and the next largest group being 3

```sql
SELECT drug_tier, COUNT(*) AS count
FROM rx_data
GROUP BY drug_tier
ORDER BY count DESC
LIMIT 5
```

| drug_tier | count |
|-----------|-------|
| 1         | [count] |
| 3         | [count] |
| ...       | ...   |

#### Assumption 20: drug_cost follows a Poisson distribution, with values larger or equal to the copay

```sql
SELECT COUNT(IF(drug_cost < patient_co_pay, 1, NULL)) AS count_invalid
FROM rx_data
```

| count_invalid |
|---------------|
| 0             |

#### Assumption 21: snapshot_ts_utc is not validated statistically

### Gaps

#### Assumption 0: member_id is not validated statistically

#### Assumption 1: org_code is not validated statistically

#### Assumption 2: record_update_time is not validated statistically

#### Assumption 3: measure_id is not validated statistically

#### Assumption 4: compliant_date is not validated statistically

#### Assumption 5: compliance_value is between 0 and 1, and distribution changes due to new members and messages. Almost all values are non-null and in line with the number of members in md_members. For discrete measures (e.g., SUPD/SPC), the value should change a maximum of 1 time per year.

```sql
SELECT COUNT(IF(compliance_value < 0 OR compliance_value > 1, 1, NULL)) AS count_invalid,
       COUNT(IF(compliance_value IS NULL, 1, NULL)) AS count_null
FROM gaps_data
```

| count_invalid | count_null |
|---------------|------------|
| [count]       | [count]    |

#### Assumption 6: allowable_days_remaining is not validated statistically

#### Assumption 7: snapshot_ts_utc is not validated statistically

### MD Members

#### Assumption 0: member_id all unique values

```sql
SELECT COUNT(DISTINCT member_id) AS unique_count
FROM md_members
```

| unique_count |
|--------------|
| [total count] |

#### Assumption 1: org_code is not validated statistically

#### Assumption 2: app_code is not validated statistically

#### Assumption 3: birthday (age) most values in the range of 60-80

```sql
SELECT APPROX_QUANTILES(age, 100)[OFFSET(50)] AS median_age
FROM md_members
```

| median_age |
|------------|
| [median of age values] |

#### Assumption 4: gender should be somewhat 50-50

```sql
SELECT gender, COUNT(*) AS count
FROM md_members
GROUP BY gender
```

| gender | count |
|--------|-------|
| male   | [count] |
| female | [count] |

#### Assumption 5: first_name is not validated statistically

#### Assumption 6: last_name is not validated statistically

#### Assumption 7: city is not validated statistically

#### Assumption 8: county is not validated statistically

#### Assumption 9: state is not validated statistically

#### Assumption 10: zip_code all values should be in the table data_enrichment

```sql
SELECT COUNT(*) AS count_valid
FROM md_members m
LEFT JOIN data_enrichment d ON m.zip_code = d.zip_code
WHERE d.zip_code IS NULL
```

| count_valid |
|-------------|
| 0           |

#### Assumption 11: email all unique values

```sql
SELECT COUNT(DISTINCT email) AS unique_count
FROM md_members
```

| unique_count |
|--------------|
| [total count] |

#### Assumption 12: race largest group is white

```sql
SELECT race, COUNT(*) AS count
FROM md_members
GROUP BY race
ORDER BY count DESC
LIMIT 5
```

| race        | count |
|-------------|-------|
| white       | [count] |
| black       | [count] |
| ...         | ...   |

#### Assumption 13: lis max value is 4, the largest group is 0

```sql
SELECT lis, COUNT(*) AS count
FROM md_members
GROUP BY lis
ORDER BY count DESC
LIMIT 5
```

| lis  | count |
|------|-------|
| 0    | [count] |
| 1    | [count] |
| ...  | ...   |

#### Assumption 14: snapshot_ts_utc is not validated statistically

#### Assumption 15: disability most values are false

```sql
SELECT disability, COUNT(*) AS count
FROM md_members
GROUP BY disability
```

| disability | count |
|-------------|-------|
| true        | [count] |
| false       | [count] |

#### Assumption 16: join_ts_utc is not validated statistically

### Eligibility

#### Assumption 0: member_id is not validated statistically

#### Assumption 1: org_code is not validated statistically

#### Assumption 2: medical_coverage_begin minimum value is the beginning of the year that the contract with MedOrion started

```sql
SELECT MIN(medical_coverage_begin) AS min_date
FROM eligibility_data
```

| min_date    |
|-------------|
| [minimum coverage begin date] |

#### Assumption 3: medical_coverage_end maximum value is the end of the current year

```sql
SELECT MAX(medical_coverage_end) AS max_date
FROM eligibility_data
```

| max_date    |
|-------------|
| [maximum coverage end date] |

#### Assumption 4: medical_plan_code is not validated statistically

#### Assumption 5: benefits_plan_code is not validated statistically

#### Assumption 6: contracts_100day is not validated statistically

#### Assumption 7: h_contract is not validated statistically

#### Assumption 8: snapshot_ts_utc is not validated statistically

#### Assumption 9: new_in_plan most values should be null (after the initial list of members was loaded)

```sql
SELECT COUNT(*) AS count_valid
FROM eligibility_data
WHERE new_in_plan IS NOT NULL
```

| 
| count_valid_new_in_plan|
|-------------|
| [count] |