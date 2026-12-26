# vc_portfolio_gtm_automation
GTM automation for vc(venture capital)

build locally with n8n
test 100 employee passed 20 employees went to false brunch
## Day 2: CSV Batch Lead Qualification
- Imported four fictional leads from Excel (CSV).
- Mapped CSV fields and converted employee counts to numbers.
- Tested all three qualification conditions.
- Results: 1 qualified lead and 3 not qualified leads.

To reproduce, import the latest workflow JSON and update the file selector to your local CSV path.
## Day 3: Lead Data Quality
- Validated employee counts and routed invalid records separately.
- Normalized industry names and expansion signals.
- Removed duplicate records using account IDs.
- Added qualification and error reasons.
- Tested 7 input rows: 2 qualified, 3 not qualified, 1 invalid, and 1 duplicate removed.
