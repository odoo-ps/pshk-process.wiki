UPGRADE 15.1 -> 15.2
 
## Timesheet
* introduction of a lock date (to apply from settings if needed in odoo.com)
 
## Assets
* Assign easily a Disallowed Expenses Categories and rate to an account from the Disallowed Expenses Categories' list view. 
* An asset's original value is now increased by the non-deductible portion of the tax if any. 
* Asset models created from any account automatically use the concerned account as the default for the Fixed Asset Account. 
* When your asset is a vehicle, all the depreciation entries can be linked to the vehicles too. A "Vehicle split" filter is added on the Disallowed Expenses report.
* It is now possible to cancel an asset. UI cleaned by grouping several asset modification wizards in one single button.
 
## Journals
* Journal Audits : improved overall readability, removed repeating information, ignore empty journals, include Tax applied details (enterprise only).
* Journal Items on Non Trade accounts are now excluded from the Aged reports by default, with a filter to add them back in. Entries from Non Trade accounts will now appear in the Miscellaneous tab in the Reconciliation widget.

## Partner
* You can now assign the same Bank Account Number to different partners.

## Localization 
* Mexico: Updated Financial Reports so that they are calculated using Account Code prefixes instead, to make them more robust. Added Control Domains where possible using Account Types and Tags for debug and investigation purposes.

## Employee
* Employee : Users with Employee Officer right can now edit employee's tags.
 
## Recruitment
* Recruitment Interviewer : New interviewer feature. Add users to your job description or directly to your applicant record, without rights on Recruitment.

## Time Off
* My department filter will show members of the current department and all child departments.
 
## Appointment
* Assign users to slots to make sure only them are marked as available on those specific time frames.
* Bypass work hours restrictions and book meetings at any time made available on the appointment type.
* The booking calendar will always open on the month that has the first availability.

## Sales
* The Pay/Sign/See order buttons are always in the header of the email and not in the content.
