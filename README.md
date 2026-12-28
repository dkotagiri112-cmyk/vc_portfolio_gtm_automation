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
## Day 4: Lead Scoring and Sales Shortlist
- Assigned priority tiers to qualified leads based on employee count.
- Added a rule-based score capped at 100 and sorted leads by descending score.
- Exported the ranked shortlist to a CSV for sales review.
- Verified scores of 100 and 50 for the two qualified leads.

The score represents review priority, not purchase probability.
## Day 5 – HubSpot CRM Integration
- Connected the n8n workflow to HubSpot using a securely stored service key with company permissions.
- Tested the CRM handoff with one fictional qualified company (Demo Realty).
- Created the company record and verified it in HubSpot.
- Updated the same record using its CRM ID and verified the updated description without creating another record.
- Resolved a missing API permission during integration testing.

Next step: automate record lookup and create-or-update logic to prevent duplicates across workflow runs.
Note: The Day 5 workflow is retained locally because it contains a test-specific CRM record ID. No credentials or private CRM identifiers are published.
