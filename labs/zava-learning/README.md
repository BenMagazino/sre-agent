# Zava Learning — Azure SRE Agent lab

A templatized, end-to-end lab that simulates a **online learning platform**
("Zava Learning") and lets the **Azure SRE Agent** autonomously diagnose and remediate planted
faults — across the **network/edge** and the **application** tiers — while integrating with
**PagerDuty** (incident platform), **ServiceNow** (change management), and **GitHub** (code-fix PRs).

> The platform deploys healthy. Faults are injected on demand by the chaos scripts / demo simulator,
> so the SRE Agent has a real, observable problem to investigate.

---

## What gets deployed

| Resource | Purpose |
|---|---|
| VNet `vnet-zava-*` (10.20.0.0/16) | `appgw-subnet` (10.20.1.0/24) + `aca-infra-subnet` (10.20.2.0/23) |
| `nsg-aca-*` | NSG on the apps subnet — **carries the connectivity fault** when injected |
| Container Apps env `cae-zava-*` (internal) | Hosts the three services, VNet-integrated |
| `learner-portal` | Student web portal (App Gateway backend) |
| `course-api` | Course catalog API (internal) |
| `assessment-api` | Quiz/assessment API (internal) — quiz launch path |
| App Gateway `agw-zava-*` (+ public IP) | Public entry point; HTTP :80 → portal backend |
| ACR `acrzava*` | Service images |
| Managed identity `id-zava-*` | ACR pull + (reused by the SRE Agent) |
| Log Analytics + App Insights | Telemetry the agent reasons over |
| Action group + symptom-only alerts | `Zava-quiz-launch-failing`, `Zava-portal-5xx-elevated`; webhook → PagerDuty |

**Not** deployed by the main template: the **SRE Agent** itself — provisioned separately (see below).

Architecture detail: [`sre-config/knowledge-base/zava-learning-architecture.md`](sre-config/knowledge-base/zava-learning-architecture.md).

---

## Prerequisites

```powershell
pwsh ./scripts/check-environment.ps1
```

Azure CLI, Bicep, azd, PowerShell 7+, Python 3, Docker (for image builds), and `az login`.

---

## Deploy

### Option A — azd (recommended)

```powershell
azd up    # provisions, deploys the three core services, then builds/deploys the extra quiz lanes
```

### Option B — az CLI

```powershell
# 1. Provision everything except the SRE Agent
az deployment sub create `
  --location southcentralus `
  --template-file infra/main.bicep `
  --parameters environmentName=demo `
               resourceGroupName=rg-sre-zava-learning-demo `
               location=southcentralus dbLocation=westus3 `
               dbAdminPassword="<strong password>" `
               dbPoolPassword="<strong password>" `
               vmAdminPassword="<strong password>" `
               pagerDutyWebhookUrl="<optional PD integration URL>"

# 2. Build/push images, point apps at them, write the simulator config
pwsh ./scripts/post-provision.ps1 -ResourceGroup rg-zava-learning-demo
```

The public endpoint is the App Gateway public-IP FQDN (also written to `simulator/config.json`).
Key Vault is private-only: its public endpoint is disabled and the VNet contains a dedicated private
endpoint plus the `privatelink.vaultcore.azure.net` private DNS zone. Database seeding and secret
rotation run through the reporting VM so no workstation or public Key Vault data-plane path is needed.

---

## Provision the SRE Agent (separate step)

The lab leaves the SRE Agent to you so you control its identity/cost. Once the RG exists, deploy the
**agent resource + RBAC** — an empty shell with no behavior yet:

```powershell
pwsh ./scripts/deploy-sre-agent.ps1 `
  -ResourceGroup rg-zava-learning-demo `
  -IncidentPlatform PagerDuty `
  -GitHubRepository "<owner>/<repo>"
```

This deploys [`infra/modules/sre-agent.bicep`](infra/modules/sre-agent.bicep) — **only** the
`Microsoft.App/agents` resource and its role assignments. All agent *behavior* is applied in the next
step.

---

## Configure the SRE Agent

Bicep deploys the shell; this step gives the agent everything it needs to act:

- **4 custom agents** — `zava-incident-responder` (reactive incidents) + `zava-nsg-auditor`,
  `zava-rbac-auditor`, `zava-cost-analyst` (weekly read-only governance audits)
- **14 skills**, each with its structured `tools:` — triage, RCA, evidence, recommendations,
  PR delivery, ServiceNow change management, reporting, the three audits, and redaction
- **2 custom Python function tools** — `CreateServiceNowChangeRequest`, `UploadServiceNowAttachment`
- **Connectors** — App Insights, Log Analytics, Azure Monitor, Microsoft Learn (MCP), PagerDuty
- **Incident filter** `zava-learning-response` — symptom-keyed, autonomous, routed to the incident agent
- **Knowledge base** — architecture + the brand / report / audit / redaction standards
- **3 weekly audit scheduled tasks** — NSG, RBAC, cost

Every artifact is checked in under [`sre-config/`](sre-config/). Placeholders (`@@RG@@`, `@@REPO@@`,
`@@SERVICENOW_*@@`) are your values, substituted at apply time.

### Option A — automated (`scripts/configure-agent.mjs`)

```powershell
$env:AZURE_SUBSCRIPTION_ID = "<your-sub>"
node scripts/configure-agent.mjs    # idempotent; re-runnable
```

The script applies the connectors, tools, skills, agents, knowledge, and schedules using:

- **`azmcp`** — the public Azure MCP SRE tools (`npm i -g @azure/mcp@latest`) — applies connectors + knowledge.
- **Supported SRE Agent data-plane APIs** — applies the skills (with their structured tools), the four
  custom agents, and the Python function tools that `azmcp` cannot express.

No unreleased CLI is required. The script obtains an Entra token with Azure CLI and calls the same
authenticated data-plane routes used by the Azure portal. If the tenant rejects the preview ARM
`incidentFilters` route with an Agent Extensions restriction, create the response plan through the
supported portal workflow below; this does not prevent the portal from saving the plan.

### Option B — manual, via the Azure portal (use this today)

All of it is portal-configurable. In the SRE Agent blade for your agent, working from `sre-config/`:

1. **Connectors** → add App Insights, Log Analytics, Azure Monitor, the Microsoft Learn MCP endpoint
   (`https://learn.microsoft.com/api/mcp`), and PagerDuty.
2. **Knowledge** → add each file under `sre-config/knowledge-base/` and `sre-config/templates/`
   (architecture KB + the `zava-brand` / `zava-report-template` / `zava-audit-report` / `zava-redaction`
   standards) as a knowledge entry.
3. **Tools** → create the two Python function tools from `sre-config/tools/*/` (paste the function code; replace
   the `@@SERVICENOW_*@@` placeholders with your ServiceNow URL / user / pass).
4. **Skills** → create one skill per `sre-config/agent-config/skills/<name>/SKILL.md` — paste the body
   and attach the tools named in its `tools:` frontmatter.
5. **Custom agents** → create the 4 agents from `sre-config/agent-config/agents/<name>/<name>.yaml`,
   scoping each to its `allowedSkills` and setting autonomous mode.
6. **Incident filter / response plan** → add `zava-learning-response` for all owning services and
   incident types, priorities P1 and P2, title containing `Zava`, autonomous, and routed to
   `zava-incident-responder` — spec in `sre-config/agent-config/incident-filter.json`.
7. **Scheduled tasks** → create the 3 weekly audits from `sre-config/scheduled-tasks/*.yaml` (cron,
   agent, prompt).

Substitute your own values for every `@@…@@` placeholder as you paste.

---

## Integrations

- **PagerDuty (incident platform).** Create a PagerDuty service with the **"Microsoft Azure"**
  integration, copy its Integration URL, and pass it as `pagerDutyWebhookUrl`. Azure Monitor raises
  the PagerDuty incident; the agent acknowledges/annotates/resolves it through PagerDuty's official
  remote MCP server. Set `PAGERDUTY_API_TOKEN` to a PagerDuty User API key in `sre-config/.env`.
  During live response-plan validation, the portal-created plan successfully routed incidents to
  `zava-incident-responder`, and the responder diagnosed and mitigated the reporting-worker disk
  fault. The initial incident threads did not receive the four PagerDuty MCP operations because the
  custom-agent and skill manifests used connector-qualified names such as
  `pagerduty/pagerduty_manage_incidents`; runtime resolution requires the bare registered name
  `pagerduty_manage_incidents`. Rebinding the tools through Agent Canvas corrected the live agent, and
  the repository manifests now use the same bare names so future configuration runs preserve the fix.
- **ServiceNow (change management).** Two custom tools under `sre-config/tools/`
  (`CreateServiceNowChangeRequest`, `UploadServiceNowAttachment`) — credentials read from env
  (`SERVICENOW_URL/USER/PASS`), **never committed**. On ServiceNow releases that enforce restricted
  Basic authentication, grant the integration account the `snc_basic_auth_api_access` role.
- **GitHub (code fix).** The **`pr-delivery`** skill opens an IaC or application fix PR against the
  repo you pass to `deploy-sre-agent.ps1` (via `ExecutePythonCode` + the GitHub API — the runtime
  has no native GitHub-PR tool). The agent invokes it after live mitigation; the
  `servicenow-change-management` skill then records the Change Request referencing the PR.
- **Reporting (deliverables).** After remediation, the `rca-analysis`, `evidence-before-after`,
  `recommendations-next-steps`, and `zava-reporting` skills produce a branded RCA report, before/after
  visuals, and an executive deck / email / Teams card from the `zava-brand` + `zava-report-template`
  standards (deliverable-only — produced, not auto-sent).

---

## Run the demo

```powershell
python ./simulator/demo.py            # interactive menu
python ./simulator/demo.py --scenario nsg
python ./simulator/demo.py --status   # one-shot health probe
python ./simulator/demo.py --scenario nsg --auto-fix   # dry run without a live agent
```

The simulator narrates the business context, injects the fault, then live-monitors the platform's
health while polling for the **Azure Monitor alert**, the **PagerDuty incident**, and the **SRE Agent**
response — and reports recovery. PagerDuty / agent polling turns on when `agent_name` and
`pagerduty.api_token` are available: set them in `simulator/config.json`, or leave them blank and
the simulator falls back to env vars — `agent_name`←`ZAVA_AGENT`, and the PagerDuty token/service id
are auto-loaded from the gitignored `sre-config/.env` (`PAGERDUTY_API_TOKEN` / `PAGERDUTY_SERVICE_ID`),
so the secret can stay out of `config.json`. With `--auto-fix`, the synthetic journey is also the
detection signal and can drive stand-in remediation without PagerDuty credentials.

### Scenarios

| Key | Symptom (student-facing) | Injected fault | Built-in skills exercised |
|---|---|---|---|
| `nsg` | Quizzes won't launch | NSG priority-inversion DENY blocks App Gateway → apps | network_connectivity_troubleshoot, network_topology_mapper |
| `appgw` | Portal returns 502s | App Gateway health probe pointed at a bad path | application_gateway_troubleshoot |
| `app` | Quizzes won't launch | `assessment-api` scaled to zero replicas | app_insights_query, log_analytics_query |
| `perf` | Quizzes are slow | Bad release ships a slow quiz-service image (`:v1.1`) | app_insights_query, log_analytics_query |
| `query` | Quizzes are slow | question_bank index corruption → planner full-scans 3 million rows | log_analytics_query |
| `pool` | Quizzes fail under load | DB connection-pool exhaustion (clamped role) | log_analytics_query |
| `secret` | Quizzes fail completely | Key Vault DB credential rotated to an invalid value | log_analytics_query |
| `disk` | Nightly grade exports fail | Reporting-worker VM data disk fills up (no space left) | log_analytics_query |

### Live autonomous validation

On 2026-08-30, all eight scenarios were run sequentially without `--auto-fix`. Each run
created a PagerDuty incident, routed to an SRE Agent thread, recovered through the agent's
remediation, and completed only after the agent resolved the PagerDuty incident.

| Scenario | Recovery | PagerDuty incident | SRE Agent thread |
|---|---:|---|---|
| `nsg` | 9m03s | `Q3EDI1I03GPSLO` | `c836fe4e-4208-411d-adb4-470a233c0f2b` |
| `appgw` | 1m42s | `Q2ULTOS5TRGDBK` | `f25cf7d4-6b95-41aa-b368-96e0c56e49f8` |
| `app` | 5m27s | `Q24307VZBV3EYP` | `74239278-d102-4a4b-9484-ab6696f209d3` |
| `perf` | 3m42s | `Q2C63O34F6DEL7` | `85522b75-fc62-42cb-b3c6-749b2b251124` |
| `query` | 5m18s | `Q2HNSRBM6QNBG8` | `071019fc-a767-4cda-b3da-28abe5952465` |
| `pool` | 5m26s | `Q27EM7F6X1D2DD` | `ca6b298b-a70b-46ee-a40e-646cf1178bb3` |
| `secret` | 6m47s | `Q28WQRW1PN5SEE` | `2423b228-ca98-4320-8844-9ea1d2f9c03f` |
| `disk` | 12m00s | `Q3W16T08GVJHU1` | `f35d33c9-01a6-4659-8794-1d9fe271b7c1` |

The chaos scripts live in [`chaos/`](chaos/) (`break-*.ps1` / `fix-*.ps1`).

---

## Templatization

- `azd up` prompts for environment / region / subscription; all resource names derive from a token.
- Every secret (PagerDuty, ServiceNow) is a parameter or environment variable — **nothing is committed**.
- Symptom-only alert naming is enforced (see `AGENTS.md`): alerts never reveal the cause.

---

## Repo layout

```
azure.yaml                      azd service + infra config
infra/
  main.bicep                    subscription-scoped entry (creates RG, all non-agent resources)
  modules/                      monitoring, identity, network, aca, dns, appgw, alerts, sre-agent
src/                            learner-portal, course-api, assessment-api (Node/Express + Dockerfiles)
sre-config/
  agent-config/
    skills/                     17 skills (SKILL.md + structured tools:)
    agents/                     4 custom agents (incident responder + NSG/RBAC/cost auditors)
    connectors.json             data connectors (App Insights, Log Analytics, Monitor, Learn MCP)
    incident-filter.json        symptom-keyed response plan (zava-learning-response)
  tools/                        ServiceNow change-request + attachment Python function tools
  scheduled-tasks/              3 weekly audit tasks (NSG / RBAC / cost)
  knowledge-base/               architecture KB for the agent
  templates/                    brand + report + audit + redaction standards
chaos/                          break-*/fix-* fault scripts
scripts/                        check-environment, post-provision, deploy-sre-agent, configure-agent.mjs
simulator/                      story-driven demo simulator (demo.py)
docs/                           architecture deck (build_architecture_deck.py)
```
