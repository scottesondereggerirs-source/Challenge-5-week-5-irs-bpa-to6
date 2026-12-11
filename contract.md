# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in
- filing_status
- wages_amt
- taxable_interest_amt
- other_income_amt
- total_income
- agi_amt 
- deduction_amt
- deduction_missing
- total_tax_amt
- withholding_amt
- tax_to_agi
- deduction_to_agi

All twelve (12) fields are required


## Back on success

A success returns status code 200. The score is the first value under "predictions" and will be "yes" or "no". 

## Back on failure

These three failure conditions will all return "no score now": 
- Refused call (401 or 403);
- Bad request (400, poorly formed reques, syntax issue, etc. );
- Timeout (30 seconds; there's no status code, because the call raises a Timeout).