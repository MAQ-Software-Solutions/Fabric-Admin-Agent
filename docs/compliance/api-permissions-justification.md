# Fabric Admin Agent Workload - Requested API Permissions for Backend

During the one-click "Deploy Fabric Resources" and "Deploy Azure Resources" setup steps, the backend programmatically provisions a complex, closed-loop analytics data estate (Lakehouse, Eventhouse, Pipelines, Semantic Models, and Connections) directly into the customer's workspace. Post-deployment, it orchestrates automated execution of those data pipelines and manages Azure infrastructure.

If we remove these scopes, the automated one-click deployment will fail, forcing the customer's Fabric administrators to manually create and configure dozens of artifacts, connections, and Azure resources.

Below is the detailed justification mapping each requested permission scope to the exact workload feature that strictly requires it.

## 1. Microsoft Fabric / Power BI Permissions

These scopes are required for the backend API to dynamically provision and operate the workload's analytics engine within the customer's tenant.

*   **`Fabric.Extend` (Extend Fabric with new item types)**
    *   **Justification:** Required natively by the Fabric Extensibility Toolkit to register and render our React SPA seamlessly within the Microsoft Fabric portal iFrame.
*   **`Item.ReadWrite.All` (Make API calls that require read and write permissions on all Fabric items) & `KQLDatabase.ReadWrite.All` (Read and write KQL databases)**
    *   **Justification:** Required during the "Deploy Fabric Resources" step. The backend programmatically deploys the `FabricAdminAgent` Lakehouse, the `FabricAdminAgentLogs` Eventhouse/KQL DB, 13 PySpark Notebooks (e.g., `FabricAdminAgent_Throttling`, `FabricAdminAgent_UsageRecommendation`), and 4 Data Pipelines.
*   **`Item.Execute.All` (Make API calls that require execute permissions on all Fabric items)**
    *   **Justification:** Required for the backend to programmatically trigger the `Initialize Tables` notebook run, which populates required schema and config data into the Lakehouse and KQL DB (also created during deployment) during the "Deploy Fabric Resources" step.
*   **`Connection.ReadWrite.All` (Make API calls that require read and write permissions on all Fabric connections)**
    *   **Justification:** Required by our backend deployment service. During setup, the backend calls the `/v1/connections` to automatically create and bind five necessary cloud connections: the PBI Admin Web V2 connection, the PBI Semantic Model refresh connection, the KQL database connection, the Lakehouse SQL connection, and the SQL Analytics Endpoint refresh connection. Without this, users would have to manually wire connections to all deployed pipelines.
*   **`Workspace.Read.All` (View all workspaces)**
    *   **Justification:** Required by the Backend API to dynamically read workspace metadata (`GET /v1/workspaces/{workspaceId}`) via the OBO token. When a user triggers a capacity scale-up action from the UI, the backend must use this read permission to resolve the exact Fabric Capacity ID currently assigned to that specific workspace before the Azure ARM scaling operation can be initiated.
*   **`Workspace.ReadWrite.All` (Read and write all workspaces) and `Capacity.ReadWrite.All` (Read and write all capacities)**
    *   **Justification:** Required when a user approves an "AI Powered Capacity Allocation" finding. Our backend uses the OBO token to execute a POST request to reassign a noisy-neighbor workspace from a degraded capacity to a healthy target capacity. Fabric APIs strictly require Workspace Write and Capacity Write permissions to execute a workspace capacity reassignment.
*   **`Report.ReadWrite.All` (Read and write reports) & `Dataset.ReadWrite.All` (Read and write all datasets)**
    *   **Justification:** Required to deploy the `FabricAdminAgent_CapacityMonitoringAgentReport` and `FabricAdminAgent_CapacityMonitoringAgentDataset`. The backend and pipelines also use this to execute transactional semantic model refreshes (`PBISemanticModelRefresh` activity) so the embedded UI reports display the latest capacity metrics.

## 2. Azure Control Plane & External Permissions

These scopes facilitate the On-Behalf-Of (OBO) flow to manage the Azure resources that power the workload's automation and state.

*   **`user_impersonation` (Access Azure Resource Manager as organization users)**
    *   **Justification:** Required for the "Deploy Azure Resources" action. The backend provisions the Azure Key Vault, Azure Automation Account, and Runbooks directly into the customer's Azure subscription, allowing all data and automation to remain inside the customer tenant.
*   **`user_impersonation` (Access Azure Data Explorer)**
    *   **Justification:** Required for the backend .NET API to securely query the Customer KQL Database (`FabricAdminAgentLogs`) and write user configurations (like throttling thresholds, schedule definitions, and alerts) into the KQL configuration tables via parameterized management commands.
*   **`user_impersonation` (Access Azure Storage)**
    *   **Justification:** Required for the backend to authenticate and read from our Table Storage Config Store, which securely holds the mapping of the customer's specific tenant identifier to their deployed KQL DB cluster URI.
*   **`User.Read` (Sign in and read user profile)**
    *   **Justification:** The absolute minimum base scope required for the frontend React SPA to authenticate the user and retrieve the initial Entra ID token to pass to the backend for the OBO exchange.
*   **`Mail.Send` (Send mail as a user)**
    *   **Justification:** Required to send automated alerts when any user takes action on any finding (e.g., "Throttling Risk" or "Idle Capacity") to the designated capacity administrators configured in the workload UI.