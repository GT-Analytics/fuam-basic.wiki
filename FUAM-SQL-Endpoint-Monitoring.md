## Analyzing SQL analytics endpoints in FUAM

This report is designed to help users understand the behavior of their SQL Analytics Endpoints, identify potential bottlenecks, and optimize their data querying processes.

Link: https://learn.microsoft.com/en-us/fabric/data-warehouse/sql-analytics-endpoint-performance


## Analytical Pathways in FUAM
In FUAM Basic and Plus, Analytical Pathways are predefined diagnostic steps, which help Users in common troubleshooting scenarios, which saves time and increase transparency.

### Recommended scenario

The "How is the SQL analytics endpoint of a Lakehouse/Warehouse used?" Analytical Pathway is scenario, where you can monitor the endpoints in case, when those are utilizing an unexpected high CU utilization.

![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/analytical_pathway_assets/ap_high_cu_sql_analytics_endpoint.png)

### Use case
Let's assume, you have identified a Lakehouse/Warehouse (with the operation name "SQL Endpoint Query", which have a high CU utilization within the **Fabric Capacity Metric App**.

![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/analytical_pathway_assets/ap_high_cu_sql_analytics_endpoint_situation_1.png)

Link to Fabric Operations: https://learn.microsoft.com/en-us/fabric/enterprise/fabric-operations#data-warehouse

Step 1) Navigate to the workspace where the Warehouse/Lakehouse is located

Step 2) Click on the three dots next to the Warehouse/Lakehouse item

Step 3) Click on **Copy SQL connection string** and again on **Copy**

Step 4) Navigate to the **FUAM_SQL_Endpoint_Monitoring_SM** semantic model **Settings** within your **FUAM Workspace**
 
Step 5) Replace the parameter **sqlEndpointUrl** to the copied value

Step 6) Replace the parameter **databaseName** to the Warehouse/Lakehouse item name

Step 7) Apply the parameters

Step 8) Create a new connection to the sql analytics endpoint of the Warehouse/Lakehouse if needed

Step 9) Once the connection is created, **map** and **apply** the right connection under the "Gateways and cloud connections" section (on the semantantic model Settings UI of **FUAM_SQL_Endpoint_Monitoring_SM**)

Step 10) Refresh the **FUAM_SQL_Endpoint_Monitoring_SM** semantantic model

Step 11) Open the **FUAM_SQL_Endpoint_Monitoring_Report**

Step 12) Explore the report to get insights about the queries

## Report screenshots

**Info:** Every report page have a "Time Units" slicers. This slicers will show time/duration related measures in the right time units.

![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/sqlea_assets/SQLEA_completed_requests.png)

![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/sqlea_assets/SQLEA_frequently_run_queries.png)

![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/sqlea_assets/SQLEA_long_running_queries.png)

![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/sqlea_assets/SQLEA_direct_queries.png)



