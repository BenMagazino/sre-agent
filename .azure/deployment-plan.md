# Zava Learning Azure Deployment Plan

**Status:** Validated

## 1. Deployment Context

- **Mode:** MODIFY
- **Lab:** `labs/zava-learning`
- **Tenant:** `676dc211-220f-475f-b708-74d058ba39d0`
- **Subscription:** `DevTest`
- **Resource group:** `rg-sre-zava-learning-demo`
- **Primary region:** `southcentralus`
- **SRE Agent region:** `eastus2`
- **SRE Agent name:** `sre-zava-learning-demo`

## 2. Requirements

- Deploy the existing lab with Azure Developer CLI without using `srectl`.
- Configure Azure Key Vault with a private endpoint and private-only inbound access.
- Replace `@@Repo@@` with `https://github.com/BenMagazino/sre-agent`.
- Replace `@@RG@@` with `rg-sre-zava-learning-demo`.
- Configure the supplied PagerDuty and ServiceNow integrations without persisting credentials in source control.
- Account for App Gateway being stopped by MCAPS policy or runbooks.
- Test simulator scenario 8 independently of the quiz containers.
- Investigate quiz container build and deployment failures.
- Record deployment issues and fixes in an Excel workbook.

## 3. Workspace Analysis

- `azure.yaml` deploys three core Container Apps. Seven quiz lanes plus `gradebook-api` are created by
  Bicep and require `scripts/post-provision.ps1` to build their real images and update the apps.
- The existing AZD flow did not invoke `post-provision.ps1`, leaving quiz lanes on the Kubernetes
  quickstart placeholder and leaving no `quiz-service` repository in ACR.
- Scenario 8 (`disk`) uses VM health in its monitor loop, but the shared standalone preflight required
  the App Gateway endpoint for every scenario.
- The existing Key Vault enabled public access and local scripts depended on direct data-plane calls.
- `Standard_D2as_v6` is unavailable in South Central US for this subscription; `Standard_D2as_v7` is
  available and supports the required NVMe disk controller.

## 4. Architecture and Recipe

- **Recipe type:** Existing AZD/Bicep application recipe, modified in place.
- **Infrastructure:** Resource group, VNet with five subnets, NSGs, two Container Apps environments,
  Application Gateway v2, ACR, PostgreSQL Flexible Server, Key Vault, private endpoint/private DNS,
  Log Analytics, Application Insights, alerts, managed identities, and one reporting VM.
- **Application components:** learner portal, course API, assessment API, gradebook API, and seven
  independently faultable quiz lanes.
- **Security:** Key Vault public network access disabled, purge protection enabled, private endpoint on
  a dedicated subnet, private DNS linked to the VNet, and data-plane operations bridged through the
  reporting VM's system-assigned identity. Deployment passwords remain only in AZD secure environment
  configuration and Key Vault.
- **Regions:** South Central US for the primary stack, West US 3 for PostgreSQL due offer restrictions,
  and East US 2 for the SRE Agent.
- **Capacity checks:** South Central US network quotas are sufficient; regional compute quota is
  100 vCPUs; `Standard_D2as_v7` consumes 2 vCPUs; East US 2 supports `Microsoft.App/agents`.

## 5. Preparation and Deployment Steps

1. Inspect lab instructions, existing Azure configuration, infrastructure, simulator, and quiz container definitions.
2. Confirm Azure CLI and Azure Developer CLI context and permissions.
3. Make only required repository changes, including exact resource-group naming, Key Vault private
   networking, VM-mediated secret/database access, quiz image orchestration, and scenario 8 independence.
4. Validate application configuration, infrastructure, container builds, and simulator scenario 8.
5. Run `azure-validate` and capture validation proof.
6. Provision and deploy with the selected existing recipe.
7. Configure integrations and secrets securely.
8. Verify deployed resources, endpoints, Key Vault networking, and live RBAC assignments.
9. Produce the issue workbook.

### All validation checks pass

- [x] AZD installation and authentication
- [x] `azure.yaml` schema/environment validation
- [x] Subscription and location confirmation
- [x] Bicep build and subscription-scope validation
- [x] `azd provision --preview --no-prompt`
- [x] Application/package verification
- [x] Docker build-context verification
- [x] Azure Policy review
- [x] Static RBAC review

## 6. Verification

- Bicep compiles and validates against the target subscription.
- Key Vault reports `publicNetworkAccess=Disabled`, purge protection enabled, an approved private
  endpoint, and a linked `privatelink.vaultcore.azure.net` zone.
- All core, gradebook, and quiz Container Apps run images from the new ACR rather than placeholders.
- Scenario 8 standalone preflight succeeds without an App Gateway URL, locates the reporting VM,
  fills the data disk, detects the Azure Monitor alert, applies the development stand-in repair,
  proves recovery, and restores the disk to its clean baseline.
- The App Gateway is started if MCAPS automation has stopped it, then the public endpoint is probed.
- The SRE Agent exists as `sre-zava-learning-demo` in East US 2 with expected RBAC and supported
  configuration applied through its authenticated data-plane API without `srectl`.

## 7. Validation Proof

- **Validated:** 2026-08-29 13:23:41 -05:00
- `azd auth login --check-status`: authenticated as the requested MCAPS tenant user.
- `az bicep build --file infra/main.bicep --stdout`: passed; only the pre-existing secret-URI
  naming linter warnings remain.
- `az bicep build --file infra/modules/sre-agent.bicep --stdout`: passed.
- `az deployment sub validate ...`: `Succeeded` in subscription `DevTest`.
- `azd provision --preview --no-prompt`: passed and planned creation in
  `rg-sre-zava-learning-demo`, including the private Key Vault endpoint.
- `azd package --no-prompt`: packaged all three AZD-declared services successfully.
- Node dependency installs and syntax checks passed for all five source services, including
  `quiz-service` and `gradebook-api`.
- Scenario 8 isolation test passed: disk preflight locates the reporting VM without probing the
  App Gateway or quiz lanes.
- Policy assignments reviewed, including MCAPS deny/audit/deploy initiatives and the Azure Security
  Baseline; no conflict surfaced in subscription validation or the provisioning preview.
- Static RBAC review passed: app identity has ACR pull and vault read; VM identity has vault
  read/write; dedicated SRE identity has Reader, Monitoring Reader, Network Contributor,
  Container Apps Contributor, VM Contributor, and Managed Identity Operator as required.
- Local Docker CLI was unavailable for the two non-AZD images; their Dockerfiles and packages were
  validated locally, and ACR cloud builds are the deployment path and live validation gate.

## 8. Issues Encountered

The latest issue and remediation log is
`labs/zava-learning/Zava-Learning-Deployment-Issues-Updated.xlsx`.

## 9. Deployment Evidence

- The requested resource group was provisioned in `DevTest`; primary resources are in South Central
  US, PostgreSQL is in West US 3 because of offer availability, and the SRE Agent is in East US 2.
- All 11 Container Apps report `Running`. The seven quiz lanes use
  `acrzava33pidvpqfscno.azurecr.io/quiz-service:v1.0-33pidvpqfscno`, and the core/gradebook apps use
  their ACR-hosted images.
- The Application Gateway reports `Running`; all eight backends report `Healthy`, and each quiz lane
  returned HTTP 200 for `/quiz/BIO-101` on ports 8081 through 8087.
- PostgreSQL reports `Ready`; both application databases were seeded and the pool role was configured.
- Key Vault reports public access disabled, default network action `Deny`, an approved private endpoint,
  and the expected private DNS zone. The reporting VM resolves and reaches it privately.
- The dedicated SRE identity has Reader, Monitoring Reader, Network Contributor, Container Apps
  Contributor, Virtual Machine Contributor, and Managed Identity Operator at resource-group scope.
- The SRE Agent data plane contains 14 skills, four custom agents, two registered ServiceNow Python
  function tools, five indexed knowledge documents, three active weekly governance schedules, and
  connected PagerDuty and Microsoft Learn MCP connectors.
- Both custom tools use the current `PythonFunctionTool` schema, contain no unresolved deployment
  placeholders, and resolve from the `servicenow-change-management` skill. The idempotent configuration
  script applied all tools, structured skills, and custom agents through supported data-plane routes.
- The preview ARM `incidentFilters` route still returns the tenant-level Agent Extensions restriction,
  but the supported SRE Agent portal workflow successfully created `zava-learning-response`. The plan
  is `On`, matches all services and incident types with priorities P1/P2 and titles containing `Zava`,
  routes to `zava-incident-responder`, and uses Autonomous mode. PagerDuty's official remote MCP
  endpoint reports `Connected`, discovers 64 tools, and exposes the four selected incident operations.
  The retained user-scoped API key authenticates successfully; the unintended General key created
  during troubleshooting was removed.
- A sequential live run of all eight simulator scenarios (`nsg`, `appgw`, `app`, `perf`, `query`,
  `pool`, `secret`, and `disk`) completed without `--auto-fix`. Every fault created a correlated
  SRE incident thread, recovered through `zava-incident-responder`, and completed only after the
  agent resolved the PagerDuty incident. Recovery times ranged from 1m42s to 12m00s. Scenario 8
  remained isolated from the quiz containers and recovered the reporting-worker data disk from
  100% to 1% utilization.
- The initial disk incident threads omitted the four PagerDuty operations because the custom-agent
  manifest referenced connector-qualified names such as
  `pagerduty/pagerduty_manage_incidents`; the runtime registry resolves the bare name
  `pagerduty_manage_incidents`. The live agent was corrected through the Agent Canvas tool picker,
  stale qualified duplicates were removed, and both the agent and skill manifests now retain the
  confirmed bare-name bindings for repeatable deployment.
- The ServiceNow Admin website credentials are also API-capable after granting the release-required
  `snc_basic_auth_api_access` role. A read-only Table API request returned HTTP 200, and both
  `PythonFunctionTool` definitions were reapplied. Autonomous runs created Change Requests with RCA
  attachments, including CHG0030003, CHG0030005, CHG0030007, CHG0030009, and CHG0030010.
- The Microsoft Learn MCP connector reports `Connected` and discovers all three selected documentation
  tools. Knowledge refreshes now use the supported AgentMemory data-plane upload route and all five
  documents are indexed.
