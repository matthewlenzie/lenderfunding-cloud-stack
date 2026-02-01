# Integration ROI Calculator - Documentation

## Purpose
This calculator helps lenders assess the return on investment from integrating with LenderFunding.co.uk, including implementation costs, ongoing expenses, and projected revenue.

## Calculator Structure

### Section 1: Implementation Costs

| Item | Description | One-Time Cost |
|------|-------------|---------------|
| Technical Integration | Developer time for API integration | £5,000 - £25,000 |
| Compliance Review | Legal/compliance assessment | £2,000 - £8,000 |
| Process Changes | Internal workflow modifications | £1,000 - £5,000 |
| Testing | QA and UAT activities | £1,000 - £3,000 |
| Training | Staff training and documentation | £500 - £2,000 |
| **Total Implementation** | | **£9,500 - £43,000** |

### Section 2: Ongoing Costs (Monthly)

| Item | Description | Monthly Cost |
|------|-------------|--------------|
| Technical Maintenance | API monitoring, updates | £200 - £500 |
| Compliance Monitoring | Ongoing review activities | £300 - £800 |
| Reporting/Reconciliation | Finance team time | £200 - £400 |
| Customer Support | Additional enquiry handling | £100 - £300 |
| **Total Monthly Ongoing** | | **£800 - £2,000** |

### Section 3: Revenue Projections

| Month | Declines | Conversion | Revenue | Cumulative |
|-------|----------|------------|---------|------------|
| 1 | 1,000 | 15% (ramp) | £12,600 | £12,600 |
| 2 | 1,000 | 18% | £15,120 | £27,720 |
| 3 | 1,000 | 21% | £17,640 | £45,360 |
| 4 | 1,000 | 22% | £18,480 | £63,840 |
| 5 | 1,000 | 22% | £18,480 | £82,320 |
| 6 | 1,000 | 22% | £18,480 | £100,800 |
| 7-12 | 1,000 | 22% | £18,480 | £211,680 |

*Assumes: 75% consent, £160 avg commission, 70% revenue share, conversion ramp-up in months 1-3*

### Section 4: ROI Calculation

**Input Parameters:**
```
Implementation Cost (I):        £15,000
Monthly Ongoing Cost (O):       £1,200
Monthly Net Revenue (R):        £18,480 - £1,200 = £17,280
```

**Payback Period:**
```
Payback = I / R
        = £15,000 / £17,280
        = 0.87 months
        ≈ 4 weeks
```

**First Year ROI:**
```
Year 1 Revenue:                 £211,680
Year 1 Ongoing Costs:          £14,400
Year 1 Net Revenue:            £197,280
Implementation Cost:           £15,000
Year 1 Net Profit:             £182,280

ROI = (Net Profit / Implementation Cost) × 100
    = (£182,280 / £15,000) × 100
    = 1,215%
```

**3-Year NPV Analysis:**
```
Discount Rate: 10%
Year 0: -£15,000 (implementation)
Year 1: £197,280 / 1.10 = £179,345
Year 2: £197,280 / 1.21 = £163,041
Year 3: £197,280 / 1.33 = £148,331

NPV = -£15,000 + £179,345 + £163,041 + £148,331
    = £475,717
```

## Detailed ROI Scenarios

### Scenario A: Small Lender

| Parameter | Value |
|-----------|-------|
| Monthly Declines | 200 |
| Implementation Cost | £8,000 |
| Monthly Ongoing | £600 |
| Monthly Gross Revenue | £3,528 |
| Monthly Net Revenue | £2,928 |
| Payback Period | 2.7 months |
| Year 1 ROI | 339% |

### Scenario B: Mid-Size Lender

| Parameter | Value |
|-----------|-------|
| Monthly Declines | 2,000 |
| Implementation Cost | £15,000 |
| Monthly Ongoing | £1,200 |
| Monthly Gross Revenue | £35,280 |
| Monthly Net Revenue | £34,080 |
| Payback Period | 0.44 months |
| Year 1 ROI | 2,626% |

### Scenario C: Large Lender

| Parameter | Value |
|-----------|-------|
| Monthly Declines | 15,000 |
| Implementation Cost | £40,000 |
| Monthly Ongoing | £3,500 |
| Monthly Gross Revenue | £264,600 |
| Monthly Net Revenue | £261,100 |
| Payback Period | 0.15 months |
| Year 1 ROI | 7,733% |

## Integration Cost Breakdown

### Technical Integration Options

| Option | Complexity | Cost Range | Timeline |
|--------|------------|------------|----------|
| **API Integration** | Medium | £10,000-25,000 | 2-4 weeks |
| REST API connection | | | |
| Real-time submission | | | |
| Webhook handling | | | |
| **Batch Integration** | Low | £5,000-12,000 | 1-2 weeks |
| File-based transfer | | | |
| Daily processing | | | |
| Manual reconciliation | | | |
| **Widget Embed** | Minimal | £2,000-5,000 | 3-5 days |
| JavaScript snippet | | | |
| Hosted by LenderFunding | | | |
| Styling customisation | | | |

### Cost Factors

**Increase Costs:**
- Legacy system complexity
- Multiple products/journeys
- Extensive custom requirements
- Formal change management
- Extended security review

**Decrease Costs:**
- Modern API-ready systems
- Single product focus
- Standard integration approach
- Agile delivery capability
- Existing partner integrations

## Formula Reference

### Google Sheets Formulas

```
// Implementation Costs
Total Implementation: =SUM(B5:B9)

// Monthly Net Revenue
Monthly Net: =Gross_Revenue - Monthly_Ongoing

// Payback Period (months)
Payback: =Implementation_Cost / Monthly_Net

// Year 1 ROI
ROI: =((Monthly_Net * 12) - Implementation_Cost) / Implementation_Cost * 100

// NPV Calculation
NPV: =NPV(Discount_Rate, Year1_Net, Year2_Net, Year3_Net) - Implementation_Cost

// IRR Calculation
IRR: =IRR(Cash_Flow_Array)
```

### Sensitivity Analysis Table

| Conversion Rate | 18% | 20% | 22% | 24% | 26% |
|-----------------|-----|-----|-----|-----|-----|
| **Payback (months)** | 1.2 | 0.98 | 0.87 | 0.78 | 0.71 |
| **Year 1 ROI** | 851% | 1,033% | 1,215% | 1,397% | 1,579% |

| Monthly Declines | 500 | 1,000 | 2,000 | 5,000 |
|------------------|-----|-------|-------|-------|
| **Payback (months)** | 3.0 | 0.87 | 0.40 | 0.15 |
| **Year 1 ROI** | 302% | 1,215% | 2,741% | 7,063% |

## Non-Financial Benefits

### Quantifiable Benefits

| Benefit | Metric | Value |
|---------|--------|-------|
| Customer Experience | NPS Improvement | +5-15 points |
| Customer Complaints | Reduction | 10-25% |
| Process Efficiency | Time per decline | -80% |
| Data Quality | Outcome visibility | +100% |

### Strategic Benefits

- **Customer Retention:** Declined customers helped, not lost
- **Brand Enhancement:** Seen as customer-centric
- **Competitive Position:** Feature parity with innovators
- **Regulatory Alignment:** Consumer Duty compliance
- **Market Intelligence:** Insights from conversion data

## Decision Framework

### Go/No-Go Criteria

| Factor | Threshold | Weight |
|--------|-----------|--------|
| Year 1 ROI | >100% | High |
| Payback Period | <6 months | High |
| NPV (3-year) | >£0 | Medium |
| Implementation Risk | Low-Medium | Medium |
| Strategic Fit | Good | Medium |

### Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Low conversion | Low | Medium | Phased rollout, monitoring |
| Integration issues | Low | Low | Sandbox testing, support |
| Compliance concerns | Low | High | Legal review, LF support |
| Customer complaints | Low | Low | Quality lender panel |
| Reputational risk | Low | Medium | Brand guidelines, monitoring |

## Quick ROI Estimate

```
┌─────────────────────────────────────────────────────┐
│           QUICK ROI ESTIMATE                        │
│           LenderFunding.co.uk                       │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Monthly Declines:     [    1,000  ]                │
│  Implementation Cost:  [  £15,000  ]                │
│                                                     │
│  ─────────────────────────────────────────          │
│                                                     │
│  Estimated Monthly Revenue:      £17,280            │
│  Estimated Payback:              4 weeks            │
│  Estimated Year 1 ROI:           1,215%             │
│  Estimated 3-Year Value:         £475,000+          │
│                                                     │
│  ─────────────────────────────────────────          │
│                                                     │
│  Typical integration: 24-48 hours                   │
│  No setup fees | No minimum volumes                 │
│                                                     │
├─────────────────────────────────────────────────────┤
│  Contact: partnerships@lenderfunding.co.uk          │
└─────────────────────────────────────────────────────┘
```

## Business Case Template

### Executive Summary
[One paragraph: opportunity, solution, ROI]

### Current State
- Monthly decline volume: [X]
- Current monetisation: [£0 / £X]
- Customer experience impact: [Describe]

### Proposed Solution
- Integration with LenderFunding.co.uk
- 70/30 revenue share model
- Plug-and-play API integration

### Financial Summary
| Metric | Year 1 | Year 2 | Year 3 |
|--------|--------|--------|--------|
| Revenue | £X | £X | £X |
| Costs | £X | £X | £X |
| Net Benefit | £X | £X | £X |

### Implementation
- Timeline: [X weeks]
- Resources: [List]
- Dependencies: [List]

### Recommendation
[Clear recommendation with rationale]

---

## Contact

Ready to build your business case? We provide:
- Custom ROI modelling
- Implementation scoping
- Technical architecture review
- Compliance support

🌐 lenderfunding.co.uk
📧 partnerships@lenderfunding.co.uk
📞 0800 XXX XXXX

---
*LenderFunding.co.uk - Typical payback: <30 days*
