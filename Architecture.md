# FUAM's Architecture

The architecture of FUAM is built on **Fabric items** like Pipelines, Notebooks, Lakehouses, Semantic models and Power BI reports.
We have built the component in a **modular structure**, which helps you to extend FUAM with your own modules. This architecture design helps to maintain the solution also with ease.

The **data ingestion** logic is orchastrated and parametizable, which allows to use the main orchestration pipeline for initial and incremental data loads.
**FUAM Lakehouse** is one of the core component in the architecture. All the data is transformed and persisted in a way, which open amazing capabilities analyzing the collected data in a semantic model with DirectLake mode.
![image](https://github.com/GT-Analytics/fuam-basic/blob/main/assets/FUAM_basic_architecture.png)


# Lakehouses

FUAM is designed with a 'minimalistic' but modular approach. FUAM aims to have a medallion architecture (Bronze, Silver, Gold lakehouses), however we would like to store centrally the target tables (gold layer) and the raw files (bronze layer).

|Lakehouse|Description|
|--|--|
|FUAM_Lakehouse|Main data storage. Stores all FUAM data into Delta parquet tables|
|FUAM_Staging_Lakehouse|Intermediate storage for processing. No long-term storage of data.|
|FUAM_Config_Lakehouse |Used for deployment of FUAM.|

# Modules (Pipelines)

FUAM is built with a modular approach. Each module contains the end-to-end data ingestion logic (from source to lakehouse table). Every module is orchestrated in a main orchestration pipeline (see more later), which makes scheduling much easier.


|Module| Description | Item name| Populated tables in FUAM_Lakehouse |
|--|--|--|--|
|Capacities|Collects capacities and its properties.|Load_Capacities_E2E|capacities, capacity_users|
|Workspaces|Collects existing workspaces. Personal workspaces are **not** in-scope.|Load_Workspaces_E2E|workspaces|
|Capacity Refreshables|Collects scheduled semantic model and its telemetry from historical refreshes.|Load_Capacity_Refreshables_E2E|capacity_refreshables, capacity_refreshable_days, capacity_refreshable_details, capacity_refreshable_summaries, capacity_refreshable_times|
|Activities|Collects activity logs from the tenant.|Load_Activities_E2E|activities, aggregated_activities_last_30days|
|Active Items|Collects data about active items on the tenant.|Load_Active_Items_E2E|active_items|
|Inventory|Collects meta data about the tenant via Scanner API.|Load_Inventory_E2E|dashboards, dataflows, datasource_instances, environments, eventhouses, eventstreams, kql_databases, lakehouses, notebooks, pipelines, reflexes, reports, semantic_models, warehouses, workspaces_scanned_users|
|Tenant Settings|Takes snapshots of current tenant settings |Load_Tenant_Settings_E2E|tenant_settings, tenant_settings_enabled_security_groups|
|Delegated Tenant Setting Overrides|Takes snapshots of current delegated capacity tenant setting overrides.|Load_Delegated_Tenant_Settings_Overrides_E2E|delegated_tenant_settings_overrides|
|Git Connections|Collects current configured git connections to workspaces.|Load_Git_Connections_E2E|git_connections|
|Calendar|The calendar generates rows (one row = one day) in the delta table. This is required to run this pipeline every day, since the table contains time intelligence helper columns like 'IsInLast14days', which are used later in the semantic model |Generate_Calendar_Table (Notebook)|calendar|