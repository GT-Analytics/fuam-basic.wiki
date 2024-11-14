The following changes have been done in version 1.1:

## Service Principal Usage for Inventory data
Since the extraction of the inventory data through the Scanner API is done in a notebook in order to enable a parallelisation of the extraction, in the last version the users identity was used in the Sempy Libary to extract the data. This lead to errors for users, who don't have Fabric admin permission. In order to enable an extraction via Service Principal, the possibility has been added to use a key vault to store the service principal authorization credentials. For this the user needs to create a key vault with the following secrets:

* fuam-sp-tenant
* fuam-sp-client
* fuam-sp-secret

The name of the key vault can be configured in the main pipeline. The executing user (the user who owns the pipeline) must have access to the secrets in the key vault. If no key vault is configured or one of the secrets is not found, still the executing users identity will be used for extraction.
![image](https://github.com/user-attachments/assets/6d3d12dc-9778-4948-a1bc-e3c9b73173c7)

## Active Items Throtteling
There has been an error in the active items pipeline for bigger tenants. This was caused by a high frequency of requests caused by the pagination. In order to resolve this, the Request intervall (ms) has been increased to 10.000

## Handling of extraction of more than 50.000 workspaces
Because the scanner API has a limit of 500 requests a 100 workspaces an hour, in case of the extraction of more than 50.000 workspaces the API could run into error 429. This error is handled now, so the script autmatically waits till the next request can be executed. The mechanism has been adapted from a script by [klinejordan](https://github.com/klinejordan/fabric-tenant-admin-notebooks/blob/main/Fabric%20Scanner%20API.ipynb) (Thanks to Frank Preusker for hinting at this solution)

## Capacity Refreshables Error Handling
The capacity refreshables API returns some duplicates in certain cases, which needs to be dropped. Additionaly end dates with value of 0001-01-01 need to be filtered out, because Delta Parquet is not able to store it. This value can be returned from the API in case a refresh has not been ran, yet.

