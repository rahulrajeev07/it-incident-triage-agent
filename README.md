# Enterprise IT Incident Triage Assistant (Microsoft Foundry)

An autonomous Tier-1 IT incident triage agent built on **Microsoft Foundry** for the **Microsoft Agent-a-Thon (Level 3: Architect)**.

## Overview
IT support teams spend significant time manually classifying incoming tickets and looking up standard operating procedures (SOPs). This agent automates Tier-1 triage by:
1. Classifying incoming incidents by severity (**P1 – Critical**, **P2 – High**, **P3 – Medium/Low**).
2. Identifying the affected enterprise service (e.g., Microsoft Teams, Entra ID, Exchange Online, Corporate VPN).
3. Grounding remediation steps in an internal IT SOP runbook using **File Search / Knowledge**.
4. Drafting stakeholder escalation updates on demand.

## Architecture
- **Platform:** Microsoft Foundry (`ai.azure.com`)
- **Model:** `gpt-4o-mini` / `gpt-5.4-mini` (Global Standard deployment)
- **Agent Runtime:** Foundry Agent Service
- **Grounding / Tools:** File Search (`knowledge/IT_Incident_Runbook_SOP.txt`)

## Setup & Reproduction Steps
1. Open the [Microsoft Foundry Portal](https://ai.azure.com) and create a new project.
2. Navigate to **Models** and deploy a chat model (`gpt-4o-mini` or `gpt-5.4-mini`) using **Global Standard**.
3. Go to **Build > Agents > New agent** and paste the contents of `system-prompt.txt` into the **Instructions** field.
4. Under **Knowledge**, upload `knowledge/IT_Incident_Runbook_SOP.txt` to enable File Search grounding.
5. Save the agent and test in the **Playground** using the sample prompt below.

## Sample Test Prompt
> *"Multiple users in our Bengaluru office cannot sign into Microsoft Teams desktop and are getting error 80090016."*

### Expected Output
- **Severity:** P1 (Critical)
- **Affected Service:** Microsoft Teams & Authentication (Entra ID)
- **3-Step Troubleshooting Checklist:** Grounded directly in `IT_Incident_Runbook_SOP.txt` with file citations.
