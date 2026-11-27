# ServiceNow Now Assist: ITSM Incident Summarizer & Resolution Generator

## 📌 Overview
An enterprise Generative AI workflow built within **ServiceNow ITSM** using **Now Assist**, **Flow Designer**, and **JavaScript**. This solution automates the summarization of lengthy incident work notes and generates context-aware resolution drafts, significantly reducing Mean Time to Resolution (MTTR) and agent handle time.

---

## 🎯 Business Problem
* **Information Overload:** Support engineers spend excessive time reading through long activity streams, multi-team handoffs, and troubleshooting logs during escalations.
* **Inconsistent Documentation:** Manually writing closure and resolution notes leads to delays and inconsistent Knowledge Base (KB) quality.

---

## 💡 Solution Architecture
1. **Trigger & Context Gathering:** Automated triggers via **Flow Designer** and **Business Rules** evaluate incident state transitions and work note volume.
2. **GenAI Processing (Now Assist):** Invokes Now Assist for ITSM skills to synthesize comments, work notes, and configuration item (CI) context into a structured summary.
3. **Agent Assist UI:** Surfaces one-click summary cards and editable resolution note drafts directly within **Service Operations Workspace**.
4. **Governance & Security:** Enforced via **ACLs** and role-based data masking to ensure sensitive information is excluded from prompt payloads.

---

## 🛠️ Tech Stack & ServiceNow Capabilities
* **Platform:** ServiceNow (ITSM, Service Operations Workspace)
* **AI & Automation:** Now Assist for ITSM, Generative AI Controller, Flow Designer
* **Scripting & Security:** JavaScript, Glide APIs, Business Rules, Script Includes, ACLs

---

## 📈 Key Outcomes & Impact
* **~35% Reduction** in average incident handle time during tier-2/tier-3 escalations.
* **Faster Onboarding & Handoffs:** Instant context summaries eliminated repetitive status checks across shift handoffs.
* **Improved Resolution Quality:** Standardized closure documentation, boosting downstream knowledge article creation.

---

## 🔒 Disclaimer
*Note: Due to enterprise client confidentiality and intellectual property policies, proprietary source code and production data are omitted from this repository. Architecture workflows and implementation patterns are documented for portfolio demonstration.*
