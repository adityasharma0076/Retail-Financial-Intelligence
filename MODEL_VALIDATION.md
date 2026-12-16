# Model Validation & Limitations

## Validation Results

| Validation | Result |
|---|---|
| Gross profit reconciliation | 10/10 passed |
| Cash flow reconciliation | 10/10 passed |
| Closing cash reconciliation | 10/10 passed |
| Q3 EBIT bridge | Passed |
| Scenario base-case reconciliation | Passed |

## Data Integrity

The project uses PDF text extraction followed by
manual transcription of selected financial figures.
Python assertions and reconciliation checks verify
selected accounting relationships.

These checks do not constitute independent verification
of every source figure or a financial audit.

## Methodological Limitations

- FY2025 contains 53 weeks, versus 52 in FY2024.
- Quarterly, annual and year-to-date periods overlap
  and should not be aggregated indiscriminately.
- Free cash flow is defined as operating cash flow
  less reported capital expenditure.
- Operating cash flow margin is a proxy because
  consolidated cash flow and continuing-operations
  revenue have different reporting scopes.
- H1 2025 capex is derived from nine-month capex
  minus Q3 capex.
- Inventory turnover uses available beginning and
  ending inventory balances.
- Consolidated results include financial services
  operations and are not purely retail metrics.
- Risk scores are illustrative monitoring rules,
  not default probabilities or credit ratings.
- Stress scenarios do not represent company forecasts.

## Conclusion

The implemented reconciliation checks passed within
their specified numerical tolerances. Source-level
verification and broader testing would be required
before production or investment use.