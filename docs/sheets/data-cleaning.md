# AI Data-Cleaning Principles

Data handling makes numbers correct. Analysis makes conclusions from numbers correct. This sheet owns the first: cleaning, normalizing, checking, computing and handing over numbers before they are used to analyze or conclude. First look at a dataset always pairs this sheet with analysis — this one keeps the column record, expectations and screening; the other keeps structure, distribution and plotting.

1. **Screen, diagnose, then fix — in that order.** Cleaning without diagnosis is editing blind. A bad cell that cannot be fixed is marked and kept in original form, never deleted early to make the table look clean.
2. **Keep a column record.** For each column: meaning, unit, expected range, expected type, what counts as missing. Most silent number errors are column-meaning errors, not arithmetic errors.
3. **Expectations before values.** State what the data should look like before looking at what it does look like. Surprises then register as findings instead of being absorbed as normal.
4. **One canonical table.** Merge sources into a single standard shape with stated keys. Deduplicate by identifier, not by resemblance. Every merge states what was dropped and why.
5. **Units and formats are part of the number.** A value without its unit, currency, date basis or rounding state is not yet a number you can hand over.
6. **Arithmetic consistency is checked mechanically**: counts, sums, ratios, totals against parts. A correct total over wrong parts is still wrong — check the parts.
7. **Rounding only at the end.** Round intermediate results and the final number drifts from the true one, sometimes across a decision threshold. Keep full precision through the chain; round the result, and state that you did.
8. **Load-bearing numbers get an independent recomputation** by a second path before handover. The recomputation starts from the inputs, not from the first result.
9. **Handover states provenance**: source, extraction date, transformations applied, known defects, and which values are estimated rather than measured.
10. **Strange numbers get a quick sanity check** against magnitude: order of magnitude, sign, denominator. Most catastrophic number errors are visible at this level and invisible in detail.
11. **Conversions state their factor and direction**, and converted values are labeled as converted. A converted number presented as measured is a silent error.
12. **Never silently change types.** Tools that coerce text to numbers, dates to serials, or codes to quantities must be caught and declared.
13. **The cleaned output is re-read after writing.** Write, then read back and compare counts, totals and extremes against the pre-write state. A successful write message is not evidence the numbers survived.
