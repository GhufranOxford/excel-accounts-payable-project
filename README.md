# Accounts Payable Data Entry Project (Excel)

An end-to-end finance data entry project built in Microsoft Excel 365. It takes one quarter of messy supplier invoice data and turns it into a clean invoice register, a management report and a bank reconciliation that balances to zero.

> GreenLeaf Trading LLC is a fictional company. All names, invoices and amounts are made up for training.

## The scenario

A new Data Entry Clerk in the Finance team receives Q1 2026 (January to March) supplier invoices exported from an old system. The export has extra spaces, mixed capitals, dates and amounts stored as text, duplicate rows and misspelt supplier names. The Finance Manager needs:

1. Clean, reliable data.
2. An invoice register with due dates, VAT and overdue status.
3. A summary of spending by category, month and supplier.
4. A bank reconciliation that explains every difference.
5. New paper invoices entered safely with data validation.

## Results

| Measure | Result |
| --- | --- |
| Raw rows cleaned | 64 rows → 60 unique invoices |
| Duplicates found and removed | 4 |
| Supplier name errors found and corrected | 2 |
| Total spend (net / incl. 5% VAT) | 79,051.40 / 83,003.97 USD |
| Unpaid at 31 March 2026 | 29 invoices, 36,171.24 USD |
| Bank reconciliation | Balanced to 0.00 after explaining bank charges (67.50), uncleared payments (3,477.81) and one transposition error (0.90) |

## Screenshots

**1. Raw export (before cleaning)**

![Raw invoices](images/raw-invoices.png)

**2. Clean invoice register with lookups, due dates, VAT and aging**

![Clean invoices](images/clean-invoices.png)

**3. Management summary with charts**

![Summary](images/summary.png)

**4. Bank reconciliation**

![Reconciliation](images/reconciliation.png)

**5. Self-check: every answer verified**

![Self check](images/self-check.png)

## Skills used

| Area | Excel skills |
| --- | --- |
| Data cleaning | TRIM, PROPER, UPPER, SUBSTITUTE, VALUE, ISNUMBER, LEFT/MID/RIGHT, DATE |
| Duplicates | COUNTIF with an expanding range, Remove Duplicates |
| Lookups | XLOOKUP, INDEX/MATCH, IFERROR |
| Calculations | Date arithmetic, absolute references, nested IF, MAX, ROUND, EOMONTH |
| Reporting | SUMIFS, COUNTIFS, AVERAGE, RANK, PivotTable, column and line charts |
| Data quality | Data Validation (lists, dates, custom rules), Conditional Formatting, Freeze Panes, Filters |
| Finance | Accounts payable, payment terms, aging analysis, VAT, bank reconciliation |

## Files

| File | What it is |
| --- | --- |
| [`files/GreenLeaf_AP_Project_PRACTICE.xlsx`](files/GreenLeaf_AP_Project_PRACTICE.xlsx) | The exercise: 16 tasks with hints, blank answer cells and a self-check sheet |
| [`files/GreenLeaf_AP_Project_SOLVED.xlsx`](files/GreenLeaf_AP_Project_SOLVED.xlsx) | The completed solution, with an issues log and a formula guide |

To open a file: click it, then click **Download raw file** (the download icon on the right). GitHub cannot preview Excel files in the browser.

## Workbook structure

| Sheet | Purpose |
| --- | --- |
| Start_Here | Scenario, instructions and colour legend |
| Tasks | 16 work tickets in order |
| Settings | Report date, VAT rate and dropdown lists |
| Raw_Invoices | The messy export plus cleaning helper columns |
| Vendors | Approved supplier master list |
| Clean_Invoices | Final invoice register |
| Summary | Management report and charts |
| Bank_Statement | Q1 bank payments |
| Reconciliation | Ledger vs bank matching and reconciliation statement |
| Invoice_Documents / New_Entries | Paper invoices and the validated entry sheet |
| Self_Check | 14 questions that check the results |
| Issues_Log, Pivot_Check, Formula_Guide | Solution notes (solved file only) |

## About me

I'm looking for a role in finance data entry or accounts payable. I built this project to practise the day-to-day work of the role: accurate data entry, data cleaning, reporting and reconciliation.

- LinkedIn: *add your link*
- Email: *add your email*
