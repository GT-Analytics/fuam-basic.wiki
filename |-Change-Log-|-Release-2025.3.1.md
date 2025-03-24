# Release 2025.3.1 - FUAM Basic

We have fixed and upgraded some parts within FUAM Basic ahead of our [session](https://www.fabricconf.com/#!/session/Deep%20Insights%20in%20Your%20Microsoft%20Fabric%20Landscape%20with%20FUAM/7323) at FabCon 2025.

🎉 We'll be making huge announcements about FUAM at FabCon. Stay tuned for updates. 🎉


## New features:

### Reporting
New SQL endpoint analyzer report helps you to deep-dive into historical query insights from a Warehouse or SQL analytics endpoint.

The new report feature 'Analysis path' helps you to navigate through the report pages with a dedicated scenario.

- FUAM_SQL_Endpoint_Analyzer_SM
- FUAM_SQL_Endpoint_Analyzer_Report

### Additional parsing of complex data types
Based on https://github.com/GT-Analytics/fuam-basic/issues/21

Added multiple tables to parse extra level for complex data types: 
 - capacities_users
 - tenant_settings_enabled_security_groups

### New column in active_items table
- Added a CreatorUserPrincipalName column to active items in order to identify owner of an item more efficiently

-----------------------

## Enhancements:

### Redesigned deployment process
With the new process, it is easier to deploy or update FUAM Basic. Please download the newest deployment notebook before deployment/update.

### Enhanced Azure Key Vault parameters
Based on the suggestion from https://github.com/GT-Analytics/fuam-basic/issues/22, now the main orchestration pipeline 'Load_Basic_Package_Sequentially_E2E' contains new parameters:
- optional_keyvault_name [String]
- optional_keyvault_sp_tenantId_secret_name [String]
- optional_keyvault_sp_clientId_secret_name [String]
- optional_keyvault_sp_secret_secret_name [String]

### Redesigned and renamed engine level analyzer reports and its semantic models

The report have been re-designed and support now the 'Analysis path' feature.

- FUAM_Semantic_Model_Meta_Data_Analyzer_Report
- FUAM_Semantic_Model_Meta_Data_Analyzer_SM

Please delete the old reports:
- FUAM_TMMDA_Report
- FUAM_TMMDA_SM

### Reporting 
- Updated 'Home' report page
- Enhanced filter pane with new/renamed columns
- Visual fixes
- Added description to each report page
- Enhanced 'Report Usage' report page
- Added user type mapping to visual on 'Users' report page
- Redesigned 'Refreshables' report page with bigger heatmap
- Added 'Activity Explorer' report page to find raw level activity logs


-----------------------

## Bug fixes:
- Fixed issue https://github.com/GT-Analytics/fuam-basic/issues/18
- Fixed issue https://github.com/GT-Analytics/fuam-basic/issues/17


## Deprecations

### Report deprecations
The following reports are deprecated:
- FUAM_Capacity_Refreshables_Report
- FUAM_Activities_Report

Please use the FUAM_Basic_Overview_Report instead.

### Other item  deprecations
FUAM_Environment is not needed any more. In case of update, please delete this item from your workspace.

