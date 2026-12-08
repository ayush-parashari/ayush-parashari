<div align="center">
  <img src="./assets/header-banner.svg" width="100%" alt="Ayush Parashari — Azure Cloud & DevOps Engineer" />
</div>

<!-- Dual Animated Typing SVGs -->
<div align="center">
  <a href="https://github.com/ayush-parashari">
    <img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=24&pause=1000&color=00D2FF&center=true&vCenter=true&width=750&lines=Azure+Cloud+%26+DevOps+Engineer;Enterprise+AI+Landing+Zone+Architect;DevSecOps+%26+Zero-Trust+IaC+Specialist" alt="Role Titles" />
  </a>
  <br />
  <a href="https://github.com/ayush-parashari">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&pause=1000&color=A78BFA&center=true&vCenter=true&width=820&lines=Multi-Subscription+AI+Landing+Zones+%7C+Azure+OpenAI+%26+AI+Foundry;WAF+%2B+Private+Endpoints+%7C+Azure+Pipelines+Slot+Swaps+%7C+FTU+FinOps" alt="Architectural Focus" />
  </a>
</div>

<!-- Executive Impact Metric Badges -->
<div align="center">
  <img src="https://img.shields.io/badge/Architecture-4_Subscription_AI_LZ-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/Security-Zero_Trust_%2B_WAF-10B981?style=for-the-badge&logo=cloudflare&logoColor=white" />
  <img src="https://img.shields.io/badge/CI%2FCD-Zero_Downtime_Slot_Swap-8B5CF6?style=for-the-badge&logo=azuredevops&logoColor=white" />
  <img src="https://img.shields.io/badge/FinOps-FTU_Chargeback_Engine-F59E0B?style=for-the-badge&logo=powerbi&logoColor=white" />
</div>

<br />

<!-- Quick Navigation & Contact -->
<div align="center">
  <a href="#-featured-enterprise-repositories--architecture-projects"><b>Repositories</b></a> •
  <a href="#-executive-summary--architectural-pillars"><b>Architectural Pillars</b></a> •
  <a href="#-deep-dive-azure-ai-landing-zone-hld"><b>HLD Deep-Dive</b></a> •
  <a href="#-enterprise-toolchain"><b>Toolchain</b></a> •
  <a href="#-live-github-metrics"><b>GitHub Stats</b></a>
  <br /><br />
  <a href="mailto:parashariayushbly@gmail.com"><img src="https://img.shields.io/badge/Email-parashariayushbly%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/ayush-parashari"><img src="https://img.shields.io/badge/LinkedIn-ayush--parashari-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <img src="https://komarev.com/ghpvc/?username=ayush-parashari&label=Profile%20Views&color=00D2FF&style=flat-square" alt="Profile Views" />
</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />

## 🚀 Featured Enterprise Repositories & Architecture Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🏗️ <a href="https://github.com/ayush-parashari/azure-ai-landing-zone-iac">azure-ai-landing-zone-iac</a></h3>
      <p><b>Modular Terraform IaC for Azure AI Landing Zone</b></p>
      <ul>
        <li>4-subscription topology: <code>Connectivity</code>, <code>AI Apps</code>, <code>AI Hub</code>, <code>AI Services</code></li>
        <li>Automated <b>Subscription Vending</b> (Spoke VNets, UDRs, RBAC, Defender for Cloud)</li>
        <li>Environment isolation across <code>dev</code>, <code>uat</code>, and <code>prod</code></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ <a href="https://github.com/ayush-parashari/azure-devops-cicd-pipelines">azure-devops-cicd-pipelines</a></h3>
      <p><b>Reusable Azure Pipelines & DevSecOps Templates</b></p>
      <ul>
        <li>Multi-stage YAML: <code>validate</code> → <code>security-scan</code> → <code>cost-estimation</code> → <code>apply</code></li>
        <li>Zero-downtime <b>Deployment Slots</b> (<code>Stage</code> → <code>Production</code> + <code>Last Good</code> rollback)</li>
        <li>Automated Terraform drift detection & health-check scripts</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧭 <a href="https://github.com/ayush-parashari/azure-ai-foundry-migration-blueprint">azure-ai-foundry-migration-blueprint</a></h3>
      <p><b>Enterprise AI Foundry & RAG Migration Framework</b></p>
      <ul>
        <li>Workload decision matrix (Container Apps vs App Service vs Functions)</li>
        <li>Wave-based migration plan & pre/during/post-migration checklists</li>
        <li>Production cutover runbooks & Private Endpoint validation scripts</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📊 <a href="https://github.com/ayush-parashari/azure-ftu-finops-observability">azure-ftu-finops-observability</a></h3>
      <p><b>Fair Tenant Usage (FTU) FinOps & Observability</b></p>
      <ul>
        <li>Event Hubs → Function App → Cosmos DB → Power BI chargeback pipeline</li>
        <li>Azure OpenAI PTU/TPM utilization auditing & rightsizing scripts</li>
        <li>Custom Azure Policy definitions enforcing Private Endpoints</li>
      </ul>
    </td>
  </tr>
</table>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />

## 🏛️ Executive Summary & Architectural Pillars

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4>1. Multi-Subscription AI Landing Zone</h4>
      <p>Designing isolated, well-governed Azure subscriptions (<b>Connectivity</b>, <b>AI Apps</b>, <b>AI Hub</b>, <b>AI Services</b>) unified by a <b>Subscription Vending Framework</b> for consistent Spoke VNet placement, UDRs, RBAC, and Defender for Cloud.</p>
    </td>
    <td width="50%" valign="top">
      <h4>2. Zero-Trust Networking & Security</h4>
      <p>Enforcing defense-in-depth with <b>Application Gateway + WAF</b> ingress, <b>Private Endpoints</b>, <b>Managed Identities</b>, <b>Azure Key Vault</b>, <b>Azure Firewall</b>, <b>Bastion</b>, and <b>DDoS Protection</b>.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>3. CI/CD & Deployment Slot Automation</h4>
      <p>Building automated <b>Azure Pipelines</b> with <code>Stage</code>, <code>Production</code>, and <code>Last Good</code> deployment slots, integrated with <b>Azure DNS</b>, <b>Azure AD (Entra ID)</b>, and <b>Azure Monitor</b>.</p>
    </td>
    <td width="50%" valign="top">
      <h4>4. FTU FinOps & Platform Observability</h4>
      <p>Streaming API Management & App telemetry via <b>Event Hubs</b> and <b>App Insights</b> into <b>Cosmos DB</b> and <b>Power BI</b> for <b>Fair Tenant Usage (FTU)</b> chargebacks and anomaly detection.</p>
    </td>
  </tr>
</table>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />

## 🔬 Deep-Dive: Azure AI Landing Zone HLD

### 1. Multi-Subscription Topology & End-to-End User Journey

```mermaid
flowchart LR
    Users["Users / Enterprise Clients"] --> AppGW["Application Gateway + WAF (Connectivity Sub)"]
    AppGW --> AIApps["AI Apps LZ (App Services / Container Apps / ACR)"]
    AIApps -->|Private Endpoints| AIServices["AI Services LZ (Azure OpenAI / AI Foundry / Cognitive)"]
    AIApps -->|RAG Knowledge| Data["AI Search / Cosmos DB / Azure Storage"]
    AIApps -->|APIM + Telemetry| AIHub["AI Hub LZ (APIM / Event Hubs / Cosmos DB / Power BI)"]
    AIApps -->|VNet Peering| Platform["Platform Hub (Firewall / Bastion / DNS / DDoS)"]
    AIHub -->|VNet Peering| Platform
```

### 2. Zero-Trust Security & Governance Matrix

| Layer | Azure Services & Controls | Purpose |
| :--- | :--- | :--- |
| **Ingress & Perimeter** | Application Gateway (WAF), Azure DDoS Protection | Zone-redundant ingress filtering & exploit protection |
| **Network Isolation** | VNet Peering, Private Endpoints, NSGs, Azure Firewall | Zero-trust east-west & north-south traffic control |
| **Identity & Secrets** | Managed Identity, Azure AD (Entra ID), Azure Key Vault | Passwordless service-to-service auth & secret rotation |
| **Subscription Vending** | Azure Policy, RBAC, Defender for Cloud, UDRs | Standardized, compliant spoke subscription provisioning |

### 3. CI/CD Deployment Slots & Observability Workflow

```mermaid
flowchart LR
    Repo["GitHub / Azure Repos"] --> Pipeline["Azure Pipelines (Validate & Scan)"]
    Pipeline --> Stage["Stage Slot (App Service / Container App)"]
    Stage -->|Health Check Pass| Prod["Production Slot"]
    Prod -->|Rollback Target| LastGood["Last Good Slot"]
    Prod --> Monitor["Azure Monitor & Log Analytics"]
```

### 4. FTU (Fair Tenant Usage) FinOps & Chargeback

- **API Management (OpenAI Endpoints)** meters token consumption across tenant applications.
- **Event Hubs + Function Apps / Logic Apps** stream and process usage telemetry in real time.
- **Azure Cosmos DB + Power BI** store and visualize FTU chargebacks, quotas, and cost governance.

### 5. Azure Virtual Network Manager (AVNM) — Hub & Spoke Topology

```mermaid
flowchart LR
    OnPrem["Cross-Premises Network (VMs)"] -->|IPsec VPN| VPNGW["VPN Gateway (Hub VNet)"]
    Bastion["Azure Bastion (Hub VNet)"] -->|Diagnostics| Monitor["Azure Monitor"]
    Firewall["Azure Firewall (Hub VNet)"] -->|Diagnostics| Monitor
    VPNGW -->|Diagnostics| Monitor
    Prod1["Production Spoke VNet 1"] -->|Forced Tunnel| Firewall
    Prod2["Production Spoke VNet 2"] -->|Forced Tunnel| Firewall
    NonProd1["Nonproduction Spoke VNet 1"] -->|Connected / Peered| VPNGW
    NonProd2["Nonproduction Spoke VNet 2"] -->|Connected / Peered| VPNGW
    NonProd1 <-->|Direct Mesh Peering| NonProd2
```

- **Centralized Governance:** Azure Virtual Network Manager (AVNM) orchestrates hub-and-spoke connectivity and security admin rules across Production and Non-Production spokes.
- **Forced Tunneling:** Production spoke subnets route egress traffic through **Azure Firewall** in the Hub VNet.
- **Diagnostics:** **Azure Bastion**, **Azure Firewall**, and **VPN Gateway** stream diagnostics to **Azure Monitor**.

### 6. Event-Driven CI/CD & Slack ChatOps Automation

```mermaid
flowchart LR
    Dev["Developer"] -->|1. Push Code| GH["GitHub Repository"]
    GH -->|2. Webhook Trigger| AzDo["Azure Pipeline (azure-pipelines.yml)"]
    AzDo -->|3. Retrieve Secret| VG["Variable Group (slack-secrets)"]
    AzDo -->|4. POST JSON Payload| Hook["Slack Incoming Webhook"]
    Hook -->|5. Deliver Notification| Slack["Slack Channel (#project-work)"]
```

- **Real-Time Visibility:** Event-driven **Azure Pipelines** (`azure-pipelines.yml`) securely retrieve `SLACK_WEBHOOK_URL` from **Variable Groups** and post build/validation status to Slack.

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />

## 🛠️ Enterprise Toolchain

| Domain | Technologies |
| :--- | :--- |
| **Cloud & AI Platform** | ![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![AI Foundry](https://img.shields.io/badge/Azure_AI_Foundry-0078D4?style=flat-square) |
| **IaC & DevSecOps** | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Azure Pipelines](https://img.shields.io/badge/Azure_Pipelines-2560E0?style=flat-square&logo=azuredevops&logoColor=white) ![Docker](https://img.shields.io/badge/Container_Apps-2496ED?style=flat-square&logo=docker&logoColor=white) |
| **Data & Observability** | ![Cosmos DB](https://img.shields.io/badge/Cosmos_DB-0078D4?style=flat-square) ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Azure Monitor](https://img.shields.io/badge/Azure_Monitor-0078D4?style=flat-square) |
| **Automation** | ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />

## 📈 Live GitHub Metrics

<div align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=ayush-parashari&theme=tokyonight&no-frame=true&no-bg=true&row=1&column=6" alt="GitHub Trophies" />
  <br /><br />
  <img src="https://github-readme-stats.vercel.app/api?username=ayush-parashari&show_icons=true&theme=tokyonight&bg_color=0A1120&hide_border=true" height="165" alt="GitHub Stats" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=ayush-parashari&theme=tokyonight&background=0A1120&hide_border=true" height="165" alt="GitHub Streak" />
  <br /><br />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ayush-parashari&layout=compact&theme=tokyonight&bg_color=0A1120&hide_border=true" height="165" alt="Top Languages" />
  <br /><br />
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=ayush-parashari&theme=tokyo-night&bg_color=0A1120&hide_border=true" width="95%" alt="Activity Graph" />
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:8B5CF6,50:0078D4,100:0A1120&height=120&section=footer" width="100%" alt="Footer" />
</div>
