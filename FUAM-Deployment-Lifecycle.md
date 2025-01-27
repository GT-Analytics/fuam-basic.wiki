# Updating FUAM
(from Release 1.0.0 to 2025.1.1)

## BEFORE YOU UPDATE:
This upgrade will overwrite all the items, which have been delivered by FUAM Basic based on the Item name.

In case you made custom changes to the pipelines, notebooks, semantic models, reports, please **make a save copy of them** or **rename your customized items**

------------------------
### 1. Download Files

Download three files 
|Name           |Purpose                          |
|----------------|-------------------------------|
|deployment_file.json |Contains all definitions for FUAM Artifacts and will be used by the Fabric Notebook|
|deploy_fuam_basic.ipynb          |Creates all artifacts within the Fabric FUAM workspace to your local client|
|migrate_structure_from_first_release_to_2025.1.1.ipynb|will refactor the file structure in FUAM_Lakehouse, it deletes the silver tables, which have been moved to FUAM_Staging_Lakehouse and updates the activityIds to upper case|


### 2. Upload, Configure and Run the migration notebook
- Upload the **migrate_structure_from_first_release_to_2025.1.1** notebook via the Data Engineering experience to FUAM workspace
- Reattach the FUAM_Lakehouse to this notebook ('Remove all' then 'Add Lakehouse')
- Run the script one time

### 3. Upload deployment_file.json

- Create a new workspace "FUAM Basic" (Name Can be changed), which is backed by a P or F-capacity
- Navigate to the Lakehouse called "FUAM_Config_Lakehouse"
- Within the files section, navigate to the subfolder named "deployment"
- Upload and overwrite the file "deployment_file.json" to the "deployment" folder
![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/fuam_basic_add_deployment_file.png)


### 4. Import & Run Notebook

- Import and overwrite the notebook "deploy_fuam_basic.ipynb" into the workspace
- Open the notebook and adjust the following variables with the connection IDs
  - conn_pbi_service_api_admin
  - conn_fabric_service_api_admin
-  Press "Run All" to execute the deployment of the FUAM artifacts

In case of an error, you'll be able to run the notebook again. It has an update mechansim, which will handle an update

### 5. (OPTIONAL) Create Key Vault and Secrets
- Since the extraction of scanner api data is implemented in the notebook "01_Transfer_Incremental_Inventory_Unit" it can not use the created connections.
- By default the script uses the notebooks owner identity, when executed through a pipeline. In case you want to use a service principal instead, you need to create a Key Vault on Azure side to store the Service Principals credentials
- Creation of Key Vault
  - Create key vault and note down the name (e.g. fuamkv, This will be configured in the main pipeline, Also an existing Key Vault could be used)
  - Create 3 secrets with the following names: fuam-sp-tenant, fuam-sp-client, fuam-sp-secret
  - Fill the secrets with the respective values of the service principal
  - Authorize the owner of the notebook to be able to read the secrets (e.g. role Key Vault Secrets User)
  - In case you can not allow public access from all networks, you need to configure a managed private endpoint from the FUAM Workspace (https://learn.microsoft.com/en-us/fabric/security/security-managed-private-endpoints-create). This has an influence on the performance of notebooks, since starter pool can not be used anymore


### 6. Run the 'Generate_Static_Tables' notebook
- This notebook has to be executed only one time for this release. (It generates two static tables, which are improving the report experience)

### 7. Run extraction pipeline

- Go to workspace and do a browser refresh
- Open pipeline "Load_Basic_Package_Sequentially_E2E"
- Run or Schedule Pipeline
- Adjust parameters, if needed:
  -  has_tenant_domains: Use this, if domains are in use at your tenant
  -  extract_powerbi_artifacts_only : Set "true" if there are no Fabric items on your tenant
  -  activity_days_in_scope: Specify, how many days of activity data should be extracted
  -  display_data: Mainly used for debugging. Shows outputs in notebooks
  -  keyvault: Optional, in case you configured a key vault, enter the key vaults name. Otherwise just supply a dummy value. In that case the notebook will use the Notebooks owners identity
 
### 8. Refresh the semantic models
- In some cases it is necessary to refresh the semantic models one time after the deployment because of the Direct Lake usage before using the reports
- In case of an refresh error see "Remarks" section

### 9. (OPTIONAL) Remove unneeded semantic models:
- FUAM_Activities_SM
- FUAM_Capacity_Refreshables_SM

**Info:** All three out-of-the-box reports are connected now to the main semantic model


## Congrats!
You are using a much more mature version of FUAM Basic!

