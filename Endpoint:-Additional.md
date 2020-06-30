The `/additional` endpoint requires a single argument of claim number. It returns data for additional fields based on the claim number provided.
```
/additional/<claim_num>.json
```
### Example
```
/additional/012345.json
```
### Fields
The following fields are returned for each row in the result set.
* claim_number
* claim_type
* deductible_amount
* denied_status
* insured_address_1
* insured_address_2
* insured_city
* insured_country
* insured_county
* insured_state
* insured_zip_code
* loss_causation
* loss_cause_code
* other_claim_number
* policy_begin_date
* policy_end_date
* policy_number