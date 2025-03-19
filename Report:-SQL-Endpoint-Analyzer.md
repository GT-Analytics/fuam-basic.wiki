## Analyzing SQL endpoints in FUAM

This report is designed to help users understand the behavior of SQL endpoints in Fabric, identify potential bottlenecks, and optimize their data querying processes.

This report connects via Import Mode to one single SQL endpoint at one time.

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

## How to configure report

![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/sqlea_assets/SQLEA_screenshot_0.png)

## Report screenshots

**Info:** Every report page have "Data Unit" and "Time Unit" filters on the filter pane. These values will show time/duration and data size related measures in the selected units.


![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/sqlea_assets/SQLEA_screenshot_1.png)

![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/sqlea_assets/SQLEA_screenshot_2.png)

![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/sqlea_assets/SQLEA_screenshot_3.png)

![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/sqlea_assets/SQLEA_screenshot_4.png)

![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/sqlea_assets/SQLEA_screenshot_5.png)



