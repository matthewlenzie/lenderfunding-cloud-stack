# Decline Revenue Calculator - Documentation

## Purpose
This calculator helps lenders estimate the potential revenue from monetising declined loan applications through the LenderFunding.co.uk platform.

## Calculator Structure

### Input Section

| Cell | Field | Description | Default Value |
|------|-------|-------------|---------------|
| B3 | Monthly Declines | Number of loan applications declined per month | 1,000 |
| B4 | Average Loan Amount | Average amount requested on declined applications | £10,000 |
| B5 | Customer Consent Rate | Percentage of customers who consent to referral | 75% |
| B6 | Click-Through Rate | Percentage who engage with referral offers | 45% |
| B7 | Conversion Rate | Percentage of referrals resulting in funded loans | 22% |
| B8 | Average Commission | Commission per funded loan (£) | £180 |
| B9 | Revenue Share | Your percentage of commission (LenderFunding: 70%) | 70% |

### Calculation Section

| Cell | Calculation | Formula |
|------|-------------|---------|
| B12 | Referrals Sent | =B3*B5 |
| B13 | Customer Engagements | =B12*B6 |
| B14 | Funded Loans | =B13*B7 |
| B15 | Gross Commission | =B14*B8 |
| B16 | Your Revenue | =B15*B9 |

### Output Section

| Metric | Formula | Description |
|--------|---------|-------------|
| Monthly Revenue | =B16 | Your monthly income from decline monetisation |
| Annual Revenue | =B16*12 | Projected annual income |
| Revenue per Decline | =B16/B3 | Average revenue generated per declined application |
| Effective Conversion | =B14/B3 | Overall conversion from decline to funded loan |

### Scenario Comparison

| Scenario | Declines | Consent | Conversion | Monthly Revenue |
|----------|----------|---------|------------|-----------------|
| Conservative | 1,000 | 65% | 18% | £14,742 |
| Base Case | 1,000 | 75% | 22% | £20,790 |
| Optimistic | 1,000 | 85% | 28% | £30,013 |

## Sample Formula Implementation

### Google Sheets Formulas

```
Cell B12: =B3*B5
Cell B13: =B12*B6
Cell B14: =B13*B7
Cell B15: =B14*B8
Cell B16: =B15*B9

Monthly Revenue: =B16
Annual Revenue: =B16*12
Revenue per Decline: =IFERROR(B16/B3,0)
Effective Conversion: =IFERROR(B14/B3,0)
```

### Conditional Formatting
- Green highlight for revenue above £15,000/month
- Amber for £8,000-£15,000/month
- Red for below £8,000/month

## Industry Benchmarks

### By Product Type

| Product | Avg. Conversion | Avg. Commission | Rev per Decline |
|---------|-----------------|-----------------|-----------------|
| Personal Loans | 22-28% | £150-250 | £18-35 |
| Mortgages | 18-25% | £300-500 | £25-55 |
| Motor Finance | 25-35% | £120-200 | £15-30 |
| Secured Loans | 20-28% | £250-450 | £28-50 |
| Business Loans | 15-22% | £200-400 | £20-40 |

### By Decline Reason

| Decline Reason | Typical Conversion | Notes |
|----------------|-------------------|-------|
| Affordability | 25-35% | Often place with specialist lenders |
| Credit History | 20-28% | Credit repair lenders available |
| Employment | 22-30% | Self-employed specialists |
| Age/Term | 18-25% | Later life lending options |
| Property Type | 20-28% | Non-standard property specialists |
| Loan Size | 15-22% | May need product change |

## Implementation Notes

### Data Validation
- Decline count: Whole numbers only, minimum 0
- Percentages: 0-100% range
- Commission: £50-£1,000 range
- Revenue share: 50-80% (standard 70%)

### Sensitivity Analysis
Include data table showing how revenue changes with:
- Consent rate variations (±10%)
- Conversion rate variations (±5%)
- Commission variations (±£50)

### Charts
1. Monthly Revenue Projection (12-month trend)
2. Waterfall Chart (Declines → Consents → Engagements → Funded → Revenue)
3. Scenario Comparison Bar Chart

## Quick Start Template

Copy this structure to create your calculator:

```
DECLINE REVENUE CALCULATOR
LenderFunding.co.uk

INPUTS
-----------------------------------------
Monthly Declines:          [    1,000  ]
Average Loan Amount:       [  £10,000  ]
Consent Rate:              [      75%  ]
Click-Through Rate:        [      45%  ]
Conversion Rate:           [      22%  ]
Average Commission:        [     £180  ]
Your Revenue Share:        [      70%  ]

CALCULATIONS
-----------------------------------------
Referrals Sent:                      750
Customer Engagements:                338
Funded Loans:                         74
Gross Commission:                £13,365
Your Revenue:                     £9,356

RESULTS
-----------------------------------------
Monthly Revenue:                  £9,356
Annual Revenue:                 £112,266
Revenue per Decline:               £9.36
Overall Conversion:                7.4%

Compare with industry average:     £15-35
```

## Contact

For personalised projections based on your specific decline data, contact:
- Website: lenderfunding.co.uk
- Email: partnerships@lenderfunding.co.uk
- Phone: 0800 XXX XXXX

---
*LenderFunding.co.uk - 70/30 Revenue Share | Plug-and-Play Integration*
