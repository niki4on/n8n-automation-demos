# n8n automation demos

Demo workflows (not client work). The first three were built and tested on a local n8n instance; the fourth was not run in a live n8n. Live page: https://niki4on.github.io/n8n-automation-demos/

- `workflow_lead_to_sheet.json`: website lead form to table row with auto-reply text
- `workflow_invoice_to_sheet.json`: invoice email text to table row
- `workflow_sales_report.json`: list of daily orders to a ready-to-send summary text

- `workflow_class_enrolment.json`: paid enrolment to a sheet row, welcome email text, reminder dates, classroom, no duplicate on a second instalment. Checking and date logic tested as plain code with made-up payments; the workflow file itself was NOT run in n8n and nothing is connected to real Stripe, Gmail, Sheets or Classroom.

The table step writes a CSV file as a stand-in for Google Sheets.
