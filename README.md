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
## Day 6 – CRM Upsert and 100-Lead Validation Test

- Implemented HubSpot company upsert using a unique source account ID, eliminating the hardcoded CRM record ID.
- Added a non-empty account ID check before CRM synchronization.
- Verified create and update behavior with two fictional companies, then reran the same records without creating duplicates.
- Tested the lead qualification pipeline using 100 fictional records, including inconsistent formatting, missing or invalid employee counts, and duplicate account IDs.

| Test outcome | Expected | Observed |
| Input records | 100 | 100 |
| Invalid records | 20 | 20 |
| Duplicates removed | 10 | 10 |
| Qualified leads | 30 | 30 |
| Not qualified leads | 40 | 40 |

- Exported qualified, not qualified, and invalid records as separate CSV files for sales review and reporting.
- Synced 30 qualified fictional companies to HubSpot and reran the same batch. The replay returned existing-record updates rather than new records.

**Safety:** The exported workflow has the CRM write node disabled by default. Configure your own HubSpot credential and unique company property before enabling it. This is a rule-based prototype using fictional data; no real outreach was performed.
## Power BI Dashboard
Built an interactive Power BI report visualising 30 qualified leads, priority breakdown (10 high, 20 standard), and a ranked sales shortlist. ![Power BI qualified leads dashboard](Qualified-leads-dashboard.png)
