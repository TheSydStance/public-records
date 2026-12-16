# Redaction log: Moxee ALPR records

Prepared by Syd Bell. The City of Moxee produced these records without redactions. The redactions described below were made before publication.

## Why

Washington law, ESSB 6002, Section 8(2), states: "Data elements that contain unique identifiers must be partially redacted in any public disclosure."

Victim-related material is redacted.

## What was blanked or blacked out

- Search audit logs (26 monthly files, November 2024 to December 2026, 4,514,969 rows): the ID, Name, License Plate, Reason, Case #, Filters, and Text Prompt columns are blanked in every row. Reason, Filters, Case #, and Text Prompt are free-text columns. They contained email addresses, phone numbers, victim-related material, and plate-like entries, so each of those columns is blanked in full.
- Org stream audit logs (36 monthly files, January 2024 to December 2026, 3,637 rows): the ID, User, Cameras, Download Reason, Client IP, and Session ID columns are blanked in every row. The Cameras column contained email-like values in six files.
- Users file (11 rows): User ID, First Name, Last Name, Email, Phone, and Role ID are blanked.
- Device health file (6 rows): Organization Name, Lat, Lng, Cases, and Work Orders are blanked.
- Organization Audit Assistance: the image in this set has the visible license plates blacked out.
- December 1, 2026 cover email: personal Gmail addresses are blacked out. Official city addresses are retained.

## Scanned PDFs

Twenty-eight scanned or partial-text PDFs, 315 pages in total, are included as individual PDFs: 18 as produced and 10 with black-box redactions, 55 boxes in total. The page count of each document is preserved.

- Submitted Reporting File: the complainant-name column is blacked out on all 24 incident-table pages. Form URL identifiers, a one-time registration code, vendor and entity identifiers, and token-bearing URLs are also blacked out.
- Flock Camera Information File: page 3 is a misfiled jail letter. That page is withheld and replaced with a placeholder page. Plate material in marketing screenshots, a bank account number, and a system token email are blacked out.
- Agreements and grant file: handwritten tax and business identifiers and a personal contact phone number are blacked out.
- Invoices and application: payment-link tokens, bank routing and MICR material, and a handwritten personal mobile phone number are blacked out.

One copy of a duplicate policy manual is included in this set.

## What was not redacted

Agency and organization names, search counts, dates, times, policy manuals, the statute, and official government email addresses are retained. Fields that were empty in the city's production remain empty.
