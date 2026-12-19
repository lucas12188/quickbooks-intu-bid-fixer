# PDF bank statement reconciliation worksheet

Use this before importing **one bank account’s missing months** into QuickBooks or Xero. Work on a local copy. The included figures and transaction descriptions are fictional; the CSV files are review worksheets, **not bank-import files**. The worksheet does not upload files, execute code or collect any data.

## The trap: a zero difference can hide two missing rows

For Fictional Checking (USD), October 2025 has five rows. Compare an import that missed both the **+$30.00 refund** and the **−$30.00 fee**:

| October control | Original statement | Correct extraction | Extraction with two missing rows |
|---|---:|---:|---:|
| Opening balance | $1,000.00 | $1,000.00 | $1,000.00 |
| Money in | $280.00 | $280.00 | $250.00 |
| Money out (positive total) | $110.00 | $110.00 | $80.00 |
| Transaction count | 5 | 5 | 3 |
| Closing = Opening + In − Out | $1,170.00 | $1,170.00 | $1,170.00 |
| Closing difference from statement | — | $0.00 | $0.00 |

The wrong extraction still balances because the missing amounts cancel. It understates both money in and money out by $30.00. The source count and the two gross totals flag the error. If the PDF does not print those controls, compare its transaction lines to the extraction page by page; do not use the extracted count as an independent check.

## Run the worksheet month by month

1. **Decide whether to convert.** Ask the bank for CSV, OFX or QBO for the missing dates first. Those are usually better inputs if the destination accepts them. Do not mix different accounts, currencies, account types or overlapping statement periods. Check the register for dates already imported.
2. **Enter independent source controls.** Enter the printed opening and closing balances, gross deposits and withdrawals, and transaction count when shown. Where a gross total or count is not printed, tally it separately from the PDF, mark the control unavailable until checked, and do not populate it from the export.
3. **Enter extracted controls.** Sum positive amounts under money in and absolute negative amounts under money out, then count rows. For this example: calculated closing = printed opening + extracted money in − extracted money out. Compare the calculated closing, each gross amount and the count against the source separately. Repeat per statement even if you intend to export one batch.
4. **Check adjacent statements.** An October close of $1,170.00 should carry into November’s $1,170.00 opening; November’s $1,090.00 close carries into December. Investigate gaps, date overlaps and unexplained discontinuities; never add a fabricated balancing entry to force a match.
5. **Review transactions.** Confirm both example rows with the same absolute value, dates, signs, transfers, page breaks and duplicates. Equal totals and counts still cannot prove line-level accuracy. Don’t include opening or closing balance summary lines as imported transactions.

| Month | Source opening | Source money in | Source money out | Source rows | Source closing |
|---|---:|---:|---:|---:|---:|
| October 2025 | $1,000.00 | $280.00 | $110.00 | 5 | $1,170.00 |
| November 2025 | $1,170.00 | $125.00 | $205.00 | 2 | $1,090.00 |
| December 2025 | $1,090.00 | $200.00 | $90.00 | 2 | $1,200.00 |

The arithmetic is for a deposit account in USD. For credit cards, follow the statement’s convention for charges, payments and the amount owed (liability), rather than treating the card balance as cash.

## Test the import without affecting real books

- **QuickBooks Desktop:** Test a small .QBO (Web Connect) trial in a backup or test company first. [Intuit says Desktop Web Connect import requires sign-in](https://quickbooks.intuit.com/learn-support/en-us/help-article/bank-connectivity/fix-web-connect-import-errors/L8o5eQjO4_US_en_US). A converted file does not restore Web Connect on an unsupported installation. Confirm bank-account selection and the review list before accepting anything.
- **QuickBooks Online:** [Try direct PDF/image upload where available](https://quickbooks.intuit.com/learn-support/en-us/help-article/import-transactions/manually-upload-transactions-quickbooks-online/L0rE9OXBz_US_en_US). Check the target account and exclude transactions that already came in through the bank feed.
- **Xero:** Use the [CSV bank statement import instructions](https://central.xero.com/0/article/Import-a-CSV-bank-statement) and the destination’s template. Verify date order and the signed amount mapping; the display may vary by region. The example CSVs below are not formatted for Xero import.
- **Optional tool:** [OFXReady’s batch calculator and five-row export](https://ofxready.com/convert-multiple-bank-statements-to-qbo?utm_source=github&utm_medium=referral&utm_campaign=reconciliation_worksheet) let you estimate cost and try the file format. A five-row export does not prove that the full PDF set is complete. Check what happens to any statement sent to an online service and confirm you have permission before sending client documents.

## Files

- **[example-only-transactions.csv](./example-only-transactions.csv):** All nine made-up rows; **in_defective_extraction=no** identifies the two dropped records. Filter to October, then compare with and without those rows.
- **[example-only-monthly-controls.csv](./example-only-monthly-controls.csv):** Worked monthly checks, including the balanced-but-incomplete October case.
- **[blank-monthly-check-worksheet.csv](./blank-monthly-check-worksheet.csv):** Blank local worksheet. Copy its empty row for each statement and add the source and extracted controls independently. Record unchecked controls and explanations in the review notes; no formulas or scripts are included.
