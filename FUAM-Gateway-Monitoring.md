## Gateway Monitoring in FUAM

This report is designed to help users understand the behavior of On-Prem Data Gateways, identify potential bottlenecks, tracking query lifecycles.

#### Prerequisites for ad-hoc report 'FUAM_Gateway_Monitoring_From_Files_Report'
- Access to the storage, where the Gateway Service writes the log files
- 'Additional Logging' on the Gateway service is recommended, but not required to use this module of FUAM


#### Prerequisites for report 'FUAM_Gateway_Monitoring_From_Lakehouse_Report' with continous data ingestion

- The Powershell scripts from Edgar Cotte needs to be configured (https://github.com/ecotte/rt-gateway-log/tree/main/PowerShell%20Script)
- The data has to be stored in FUAM Lakehouse files


### Introduction

Typically, logs from the Gateway service are generated on Request base. A request (RequestId) is the unique identifier of an operation. Requests can be:
- DirectQuery queries
- Refreshes of semantic models/dataflows

This report focuses on those two type of requests, but also extracts System Counter information about the host and Gateway service.

### Report screenshot

![image](https://github.com/GT-Analytics/fuam-basic/blob/dev/assets/gateway_monitoring_assets/gwm_screenshot_1.png)
![image](https://github.com/GT-Analytics/fuam-basic/blob/dev/assets/gateway_monitoring_assets/gwm_screenshot_2.png)
![image](https://github.com/GT-Analytics/fuam-basic/blob/dev/assets/gateway_monitoring_assets/gwm_screenshot_3.png)
![image](https://github.com/GT-Analytics/fuam-basic/blob/dev/assets/gateway_monitoring_assets/gwm_screenshot_4.png)
![image](https://github.com/GT-Analytics/fuam-basic/blob/dev/assets/gateway_monitoring_assets/gwm_screenshot_5.png)

#### Query diagnostic
The query diagnostic drillthrough page provides deep insights about the lifecycle of a 'Request'. 

![image](https://github.com/GT-Analytics/fuam-basic/blob/dev/assets/gateway_monitoring_assets/gwm_screenshot_6.png)
![image](https://github.com/GT-Analytics/fuam-basic/blob/dev/assets/gateway_monitoring_assets/gwm_screenshot_7.png)


![image](https://github.com/GT-Analytics/fuam-basic/blob/dev/assets/gateway_monitoring_assets/gwm_screenshot_8.png)
![image](https://github.com/GT-Analytics/fuam-basic/blob/dev/assets/gateway_monitoring_assets/gwm_screenshot_9.png)
![image](https://github.com/GT-Analytics/fuam-basic/blob/dev/assets/gateway_monitoring_assets/gwm_screenshot_10.png)