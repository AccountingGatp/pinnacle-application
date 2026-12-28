# Pinnacle Payroll Processing

Single-page browser app for preparing Pinnacle payroll journal entry CSVs for QBO.

## Run

Open `index.html` in a modern browser. An internet connection is needed to load PDF.js from its CDN. The payroll PDF is processed locally in the browser; it is not uploaded.

## Process a payroll

1. Select the client and upload its Pinnacle Payroll Allocation Report PDF.
2. Enter the period-end date from the Pinnacle invoice, the bank debit date and amount, and QBO closing date.
3. Confirm in QBO that no journal entry already exists for the client and pay date.
4. Select **Process Payroll**. Review all validation results and JE previews.
5. When all eight checks pass, download the Payroll JE CSV and Payment JE CSV.

Exports remain blocked if any validation fails. The app does not connect to or post to QBO. The duplicate confirmation is manual; this app cannot check QBO directly. It also tracks exports in the current browser.

## Clients and data

Client-specific account mappings can be edited or additional clients added in **Client and Account Mappings**. Verify new mappings against that client's chart of accounts before use. Mapping settings and export tracking are kept in browser local storage.

The CSV files are intended for QBO import and can also be opened in Excel. Employee-level payroll details are not included in the previews or exports.
