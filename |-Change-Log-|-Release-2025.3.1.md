# Release 2025.3.1 - FUAM Basic
## Enhancements:
### Redesigned deployment process
With the new process, it is easier to deploy or update FUAM Basic. Please download the newest deployment notebook before deployment/update.

### Redesigned and renamed engine level analyzer reports and its semantic models
- FUAM_Semantic_Model_Meta_Data_Analyzer_Report
- FUAM_Semantic_Model_Meta_Data_Analyzer_SM

- FUAM_SQL_Endpoint_Analyzer_SM
- FUAM_SQL_Endpoint_Analyzer_Report

### Reporting 
- Updated Home Report page
- Enhanced columns on filter pane
- Visual fixes
- Added description to each report page


----------------------

## New features:
### Additional parsing of complex data types

Added multiple tables to parse extra level for complex data types: 
 - capacities_users
 - tenant_settings_enabled_security_groups

### New column in active_items table
- Added a CreatorUserPrincipalName column to active items in order to identify owner of an item more efficiently

-----------------------

## Important

The following reports are deprecated:
- FUAM_Capacity_Refreshables_Report
- FUAM_Activities_Report

**Please use the FUAM_Basic_Overview_Report instead**

