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

#### Assumption 5: first_fill is not