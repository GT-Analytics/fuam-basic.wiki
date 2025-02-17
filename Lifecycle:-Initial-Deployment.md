
# Initial Deployment | FUAM Basic

**Before you start deploying the solution, please read the 'Important' section below.**


The deployment of FUAM Basic can be done with very little effort, since we tried to automize as much as possible. 
![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/FUAM_basic_deployment_process_cover_1.png)


The following steps need to be done:

### 1. Download Files

Download the two files 
- deployment_file.json : Contains all definitions for FUAM Artifacts and will be used by the Fabric Notebook
- deploy_fuam_basic.ipynb : Creates all artifacts within the Fabric FUAM workspace
to your local client.


### 2. Create and authorize Service Principal

Create a new service principal with client secret within Azure Entra ID, without any API permissions. Note: Enabling some of the Power BI API permissions might cause errors when executing pipelines later on.
Add the service principal to a group enabled for the following two admin settings:
- Service Principals can use Fabric APIs
- Service Principals can access read-only admin APIs


The following steps are also shown in the following video:
[![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/fuam_basic_video_cover.png)](https://youtu.be/H9YHHubOaGM)


### 3. Create Connections

Create the following two connections using Service Principal authorization:
| | Connection 1  | Connection 2 |
|-------------| ------------- | ------------- |
|Connection Name| pbi-service-api admin  | fabric-service-api admin  |
|Connection Type| Web v2  | Web v2  |
|Base Url| https://api.powerbi.com/v1.0/myorg/admin  | https://api.fabric.microsoft.com/v1/admin  |
|Token Audience Url| https://analysis.windows.net/powerbi/api| https://api.fabric.microsoft.com|
|Authentification|Service Principal| Service Principal|

Write down the Connection IDs for later usage.


### 4. Create Workspace and Config Lakehouse

- Create a new workspace "FUAM Basic" (Name Can be changed), which is backed by a P or F-capacity
- Create a new Lakehouse called **'FUAM_Config_Lakehouse'** (without schemas)
- Within the files section, create a subfolder named **'deployment'**
- Upload the file **'deployment_file.json'** to the new folder

![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/fuam_basic_add_deployment_file.png)


### 5. Import & Run Notebook

- Import the notebook **'Deploy_FUAM_Basic.ipynb'** into the workspace via the Fabric experience
- Open the notebook and adjust the following variables with the connection IDs
  - conn_pbi_service_api_admin
  - conn_fabric_service_api_admin
-  Press **'Run All'** to execute the deployment of the FUAM artifacts

In case of an error, you'll be able to run the notebook again. It has an update mechansim, which will handle an update

### 6. OPTIONAL Create Key Vault and Secrets
- Since the extraction of scanner api data is implemented in the notebook "01_Transfer_Incremental_Inventory_Unit" it can not use the created connections.
- By default the script uses the notebooks owner identity, when executed through a pipeline. In case you want to use a service principal instead, you need to create a Key Vault on Azure side to store the Service Principals credentials
- Creation of Key Vault
  - Create key vault and note down the name (e.g. fuamkv, This will be configured in the main pipeline, Also an existing Key Vault could be used)
  - Create 3 secrets with the following names: fuam-sp-tenant, fuam-sp-client, fuam-sp-secret
  - Fill the secrets with the respective values of the service principal
  - Authorize the owner of the notebook to be able to read the secrets (e.g. role Key Vault Secrets User)
  - In case you can not allow public access from all networks, you need to configure a managed private endpoint from the FUAM Workspace (https://learn.microsoft.com/en-us/fabric/security/security-managed-private-endpoints-create). This has an influence on the performance of notebooks, since starter pool can not be used anymore


### 7. Run extraction pipeline

- Go to workspace and do a browser refresh
- Open pipeline **'Load_Basic_Package_Sequentially_E2E'**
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