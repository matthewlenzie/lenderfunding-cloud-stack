# Referral Income Calculator - Documentation

## Purpose
This calculator projects income from referring declined applications to specialist lenders via LenderFunding.co.uk, with detailed analysis by product type and customer segment.

## Calculator Structure

### Section 1: Volume Inputs by Product

| Cell | Field | Example Value |
|------|-------|---------------|
| B5 | Personal Loan Declines/Month | 500 |
| B6 | Mortgage Declines/Month | 200 |
| B7 | Motor Finance Declines/Month | 150 |
| B8 | Secured Loan Declines/Month | 100 |
| B9 | Business Loan Declines/Month | 50 |
| B10 | Total Monthly Declines | =SUM(B5:B9) |

### Section 2: Product-Specific Metrics

| Product | Consent Rate | Conversion Rate | Avg Commission |
|---------|--------------|-----------------|----------------|
| Personal Loans | 78% | 24% | £165 |
| Mortgages | 72% | 21% | £420 |
| Motor Finance | 82% | 28% | £145 |
| Secured Loans | 70% | 22% | £380 |
| Business Loans | 68% | 18% | £320 |

### Section 3: Revenue Calculation by Product

**Formula for Each Product:**
```
Revenue = Declines × Consent Rate × Conversion Rate × Commission × Revenue Share (70%)
```

**Personal Loans Example:**
```
= 500 × 0.78 × 0.24 × £165 × 0.70
= £10,810.80 per month
```

### Section 4: Summary Output

| Metric | Formula | Result |
|--------|---------|--------|
| Total Monthly Declines | Sum of all products | 1,000 |
| Total Monthly Referrals | Weighted by consent | 758 |
| Total Monthly Conversions | Weighted by conversion | 168 |
| Total Gross Commission | Sum by product | £31,245 |
| Your Monthly Revenue (70%) | Gross × 0.70 | £21,872 |
| Your Annual Revenue | Monthly × 12 | £262,460 |
| Blended Revenue per Decline | Monthly Rev / Declines | £21.87 |

## Detailed Calculation Tables

### Table A: Personal Loans

| Step | Calculation | Value |
|------|-------------|-------|
| Starting Declines | Input | 500 |
| With Consent (78%) | 500 × 0.78 | 390 |
| Converted (24%) | 390 × 0.24 | 94 |
| Gross Commission | 94 × £165 | £15,444 |
| Your Share (70%) | £15,444 × 0.70 | £10,811 |

### Table B: Mortgages

| Step | Calculation | Value |
|------|-------------|-------|
| Starting Declines | Input | 200 |
| With Consent (72%) | 200 × 0.72 | 144 |
| Converted (21%) | 144 × 0.21 | 30 |
| Gross Commission | 30 × £420 | £12,700 |
| Your Share (70%) | £12,700 × 0.70 | £8,890 |

### Table C: Motor Finance

| Step | Calculation | Value |
|------|-------------|-------|
| Starting Declines | Input | 150 |
| With Consent (82%) | 150 × 0.82 | 123 |
| Converted (28%) | 123 × 0.28 | 34 |
| Gross Commission | 34 × £145 | £4,998 |
| Your Share (70%) | £4,998 × 0.70 | £3,499 |

### Table D: Secured Loans

| Step | Calculation | Value |
|------|-------------|-------|
| Starting Declines | Input | 100 |
| With Consent (70%) | 100 × 0.70 | 70 |
| Converted (22%) | 70 × 0.22 | 15 |
| Gross Commission | 15 × £380 | £5,852 |
| Your Share (70%) | £5,852 × 0.70 | £4,096 |

### Table E: Business Loans

| Step | Calculation | Value |
|------|-------------|-------|
| Starting Declines | Input | 50 |
| With Consent (68%) | 50 × 0.68 | 34 |
| Converted (18%) | 34 × 0.18 | 6 |
| Gross Commission | 6 × £320 | £1,958 |
| Your Share (70%) | £1,958 × 0.70 | £1,371 |

## Comparison Analysis

### Revenue Share Comparison

| Model | Your Share | Monthly Revenue | Annual Revenue |
|-------|------------|-----------------|----------------|
| Traditional Network (35%) | 35% | £10,936 | £131,230 |
| Standard Platform (50%) | 50% | £15,623 | £187,471 |
| **LenderFunding.co.uk (70%)** | **70%** | **£21,872** | **£262,460** |

**Annual Advantage vs. Traditional:** £131,230
**Annual Advantage vs. Standard:** £74,989

### Growth Scenarios

| Scenario | Year 1 | Year 2 | Year 3 |
|----------|--------|--------|--------|
| Base (0% growth) | £262,460 | £262,460 | £262,460 |
| Moderate (10% growth) | £262,460 | £288,706 | £317,577 |
| Aggressive (20% growth) | £262,460 | £314,952 | £377,942 |

## Implementation Formulas

### Google Sheets Implementation

```
// Volume Section
B10: =SUM(B5:B9)

// Personal Loans Revenue
E5: =B5*C5*D5*F5*0.70

// Total Revenue
E10: =SUM(E5:E9)

// Metrics
Annual Revenue: =E10*12
Revenue per Decline: =E10/B10
Blended Conversion: =SUMPRODUCT(B5:B9,D5:D9)/B10
```

### Data Validation Rules

```
// Decline counts
Type: Whole number
Min: 0
Max: 100000

// Percentages
Type: Decimal
Min: 0
Max: 1
Format: Percentage

// Commission
Type: Currency
Min: 50
Max: 1000
```

## Visualisation Recommendations

### Chart 1: Revenue by Product (Pie Chart)
- Shows contribution of each product to total revenue
- Labels with percentage and £ amount

### Chart 2: Conversion Funnel (Funnel Chart)
- Declines → Consents → Conversions → Revenue
- Shows drop-off at each stage

### Chart 3: Monthly Trend (Line Chart)
- 12-month projection
- Include growth scenarios

### Chart 4: Revenue Share Comparison (Bar Chart)
- Your revenue under different models
- Highlight LenderFunding.co.uk advantage

## Optimisation Tips

### Improving Consent Rates
- Clear value proposition in decline message
- Immediate presentation at point of decline
- Trust signals (regulated, secure)
- Easy opt-out for reassurance

### Improving Conversion Rates
- Quality data capture
- Accurate decline reason coding
- Optimal lender matching
- Streamlined customer journey

### Increasing Commission
- Focus on higher-value products
- Negotiate volume bonuses
- Optimise lender panel composition

## Quick Reference Card

```
┌─────────────────────────────────────────────────────┐
│         REFERRAL INCOME QUICK CALCULATOR            │
│              LenderFunding.co.uk                    │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Your Monthly Declines:    [________] (A)           │
│  Average Commission:       £[_______] (B)           │
│  Expected Conversion:      [_______%] (C)           │
│                                                     │
│  ─────────────────────────────────────────          │
│                                                     │
│  Quick Estimate:                                    │
│  Monthly Revenue = A × B × C × 0.70 × 0.75          │
│                  = £ [_______________]              │
│                                                     │
│  (Assumes 75% consent rate, 70% rev share)          │
│                                                     │
├─────────────────────────────────────────────────────┤
│  Contact: partnerships@lenderfunding.co.uk          │
└─────────────────────────────────────────────────────┘
```

## Contact for Custom Modelling

For detailed projections using your actual decline data:

🌐 lenderfunding.co.uk
📧 partnerships@lenderfunding.co.uk
📞 0800 XXX XXXX

We can provide:
- Analysis of your historical decline patterns
- Product-specific conversion benchmarks
- Optimised lender panel recommendations
- Custom revenue projections

---
*LenderFunding.co.uk - 70/30 Revenue Share | 150+ Lending Partners*
