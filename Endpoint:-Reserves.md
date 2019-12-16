The `/reserves` endpoint requires at least one argument but takes up to three. It is very similar to the [`checks`](https://github.com/JECO/jeapi-docs/wiki/Endpoint:-Checks) endpoint in syntax. It returns reserve data based on the arguments provided.
```
/reserves/<from_date>/<to_date>/<claim_num>.json
```
To leave a field "blank", enter values like below:
* from_date = false
* to_date = false
* claim_num = all
```
/reserves/false/false/all.json
```
However, you may run this example above and find the server responds with an error:
```
{"error": ["At least one keyword argument is required."]}
```
So you'll need to provide at least one non-default argument. See examples for more.
### Dates
All dates must be in format `YYYYMMDD`. Dates are the claims' loss dates for this endpoint. 
### Examples
Retrieve the reserve data for a specific claim.
```
/reserves/false/false/012345.json
```
Getting all reserve data for claims after a certain date.
```
/reserves/20190101/false/all.json
```
Getting all reserve data for claims between two dates.
```
/reserves/20190101/20170615/all.json
```
### Fields
The following fields are returned for each row in the result set.
* claim_number
* incurred_expense
* incurred_indemnity
* incurred_medical
* incurred_total
* party_name
* ptd_def_atty
* ptd_expense
* ptd_indemnity
* ptd_loss
* ptd_medical
* ptd_recoveries
* ptd_total
* reserve_def_atty
* reserve_expense
* reserve_indemnity
* reserve_loss
* reserve_medical
* reserve_total