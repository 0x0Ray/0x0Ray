# Threat Hunting & Detection Portfolio

A personal collection of threat hunts, detection queries, and MITRE ATT&CK–mapped investigations developed as part of my continued hands-on learning and participation in the **MyDFIR SOC Community**.

My background is primarily in **SOC governance and oversight, data security, incident management, vulnerability management, privileged access, and risk management**. I created this repository to complement that experience by strengthening and documenting my practical skills in threat hunting, detection development, investigation, and log analysis.

This repository also serves as a portfolio of my hands-on work, showing how I approach security problems, develop detection logic, investigate suspicious activity, and document findings.

## 📂 Repository Structure

- `/detection-queries/` → Reusable KQL/SPL queries and detection logic
- `/hunts/` → Write-ups of completed threat hunts and mini-challenges
- `/investigations/` → Completed case reports with queries, screenshots, findings, and supporting evidence

## 📑 Detection Query Template

Each detection entry includes:

- **Objective**: What the query is designed to identify
- **Suspicious Indicators**: Behaviours or results that may require further investigation
- **Query**: The KQL/SPL detection logic
- **MITRE ATT&CK Mapping**: Relevant techniques or sub-techniques, where applicable

## 🧩 Hunt Template

Each threat hunt follows a consistent structure:

- **Technique**: MITRE ATT&CK ID and technique name
- **Summary**: How the technique works and how it may be used by attackers
- **Detection Strategy**: Relevant log sources, telemetry, and suspicious indicators
- **KQL/SPL**: Queries used during the hunt
- **Triage & Investigation**: Steps taken to validate findings and determine whether escalation is required
- **Mitigation & Remediation**: Recommended actions to reduce risk or respond to confirmed activity

## 🧾 Investigations

My investigation reports may include:

- Feedback and lessons learned from the **MyDFIR SOC Community**
- Investigation methodology and thought process
- Supporting screenshots and evidence
- KQL/SPL queries used during analysis
- Findings and conclusions
- MITRE ATT&CK mapping where relevant
- Recommended remediation or follow-up actions

This section allows me to document not only the final outcome of an investigation, but also how my approach evolves through practice, feedback, and continuous learning.

## 🎯 Purpose

This repository is designed to demonstrate and develop my practical capabilities across:

- 💻 Detection development
- 🔍 Threat hunting
- 📝 SOC triage and investigation
- 🔎 Incident analysis
- 📊 SIEM and log analysis
- 🗂️ MITRE ATT&CK mapping
- 🤖 Security automation and AI-assisted analysis
- 🧩 Any other security related topics
