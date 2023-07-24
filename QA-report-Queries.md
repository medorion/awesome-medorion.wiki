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
|-----------------|-----------------|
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
SELECT drug_tier, COUNT(*) AS