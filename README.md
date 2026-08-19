# Microsoft Certified: Dynamics 365 Customer Service Functional Consultant Associate (MB-230)

[![Microsoft Certification](https://img.shields.io/badge/Microsoft%20Certified-Dynamics%20365%20Customer%20Service%20Functional%20Consultant-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/credentials/certifications/)
[![Exam Code](https://img.shields.io/badge/Exam%20Code-MB-230-brightgreen?style=for-the-badge&logo=github)](https://learn.microsoft.com/en-us/credentials/certifications/)
[![Passing Score](https://img.shields.io/badge/Passing%20Score-700%2F1000-blue?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/)
[![Practice Materials](https://img.shields.io/badge/Practice%20Materials-MB-230-orange?style=for-the-badge)](https://www.certsclub.com/microsoft/)

---

## 📖 Table of Contents
1. [Exam Overview](#-exam-overview)
2. [How to Prepare](#-how-to-prepare)
3. [Exam Blueprint & Skills Measured](#-exam-blueprint--skills-measured)
4. [Practice & Preparation Materials](#-practice--preparation-materials)
5. [10 Realistic Demo Practice Questions & Answers](#-10-realistic-demo-practice-questions--answers)
6. [Community Discussion & Study Group](#-community-discussion--study-group)
7. [Detailed Topic Documentation Index](#-detailed-topic-documentation-index)
8. [Official Microsoft Learning Resources](#-official-microsoft-learning-resources)

---

## 🎯 Exam Overview

Exam MB-230 validates functional expertise in configuring and optimizing Dynamics 365 Customer Service, omnichannel capabilities, case management, unified routing, SLAs, knowledge management, and customer service analytics.

### Quick Facts
| Attribute | Specification |
| :--- | :--- |
| **Exam Code** | **MB-230** |
| **Certification Name** | **Microsoft Certified: Dynamics 365 Customer Service Functional Consultant Associate (MB-230)** |
| **Passing Score** | 700 / 1000 (Scaled Score) |
| **Official Portal** | [Microsoft Learn Credentials](https://learn.microsoft.com/en-us/credentials/certifications/) |

---

## 🚀 How to Prepare

- 🔗 **Review the Exam MB-230 page for exam registration and other details:**  
  Visit the [Official Microsoft Exam Registration Page](https://learn.microsoft.com/en-us/credentials/certifications/) to review scheduling options via Pearson VUE.
  
- 📚 **Explore the Official Study Guide:**  
  Review the official Microsoft study guide for an itemized breakdown of testable objectives.

- 👥 **Connect with Microsoft Training Services Partners:**  
  Find authorized training partners worldwide at the [Microsoft Training Services Partner Directory](https://learn.microsoft.com/en-us/credentials/support/help#training-services-partners).

---

## 📊 Exam Blueprint & Skills Measured

| Domain / Skill Area | Weighting |
| :--- | :---: |
| **Manage cases and knowledge** | **25–30%** |
| **Manage queues, entitlements, and SLAs** | **20–25%** |
| **Implement scheduling** | **10–15%** |
| **Implement omnichannel and customer service operations** | **30–35%** |
| **Manage analytics and AI** | **10–15%** |

---

## 💡 Practice & Preparation Materials

For comprehensive practice tests, high-yield scenario questions, and full-length exam simulations, explore the dedicated practice resources for [MB-230](https://www.certsclub.com/microsoft/).

---

## 📝 10 Realistic Demo Practice Questions & Answers

### Question 1 (Domain: Unified Routing)
**Scenario / Question:** You need to route incoming support calls and chats to customer service representatives based on language proficiency (e.g., Spanish, German) and agent current workload capacity. Which Dynamics 365 routing mechanism should you configure?
- A) Unified Routing with Skill-Based and Capacity-Based Assignment Rules
- B) Basic Queue manual pick
- C) Round Robin without criteria
- D) Email auto-responder
- **Correct Answer:** **A**
- **Detailed Explanation:** Unified Routing uses machine learning and rule-based stages (classification, capacity profiles, skill matching) to match incoming work items with the best-suited agent.

---
### Question 2 (Domain: SLA Configuration)
**Scenario / Question:** In Dynamics 365 Customer Service, you need an SLA countdown timer to pause automatically whenever a case status is set to 'On Hold - Waiting on Customer'. What should you configure in Service Management?
- A) Configure 'SLA Pause and Resume' settings for Case Status Reasons
- B) Delete the SLA KPI instance
- C) Create a Business Rule
- D) Restart the Dataverse service
- **Correct Answer:** **A**
- **Detailed Explanation:** Configuring SLA Pause states on specific Case Status Reason values (e.g., Waiting on Customer) halts the KPI countdown until the status changes back to Active.

---
### Question 3 (Domain: Agent Productivity)
**Scenario / Question:** In the Customer Service workspace app, you want agents to execute multi-step repetitive tasks (such as searching a KB article, resolving a case, and sending an email template) with a single click. Which feature should you build?
- A) Macros
- B) Site Map item
- C) Canvas App gallery
- D) Ribbon button with no parameters
- **Correct Answer:** **A**
- **Detailed Explanation:** Macros in Customer Service workspace allow automating complex sequential actions (opening tabs, populating forms, running flows) with a single agent trigger.

---
### Question 4 (Domain: Case Management)
**Scenario / Question:** Multiple customers report the same widespread network outage. You need to link 50 individual customer cases to a master incident record so that resolving the master case automatically resolves all 50 child cases. Which feature should you use?
- A) Parent-Child Case Hierarchy
- B) Case Merging (combining into 1)
- C) Entitlement allocation
- D) Knowledge Article link
- **Correct Answer:** **A**
- **Detailed Explanation:** Parent-child case relationships allow linking related child cases to a parent incident and automatically cascading resolution actions to all child records.

---
### Question 5 (Domain: Omnichannel Voice)
**Scenario / Question:** Which cloud telephony platform natively powers the built-in First-Party Voice channel in Dynamics 365 Customer Service, providing call recording, transcription, and real-time sentiment analysis?
- A) Azure Communication Services (ACS)
- B) Skype Consumer
- C) Twilio third-party bridge
- D) Windows Media Services
- **Correct Answer:** **A**
- **Detailed Explanation:** The native Voice channel in Dynamics 365 Customer Service is built directly on Azure Communication Services (ACS).

---
### Question 6 (Domain: Knowledge Management)
**Scenario / Question:** When a customer service agent types a problem description into a case, where in the Customer Service workspace can they view AI-suggested relevant knowledge articles and click to link or email them directly to the customer?
- A) Productivity Pane / Smart Assist
- B) System Settings dialog
- C) Recycle Bin
- D) Navigation Bar
- **Correct Answer:** **A**
- **Detailed Explanation:** The Productivity Pane and Smart Assist deliver contextual AI suggestions, similar cases, and KB articles directly alongside active customer conversations.

---
### Question 7 (Domain: Entitlements)
**Scenario / Question:** A customer signs a contract for 100 hours of technical support. When a support case is resolved, 2.5 hours are spent. How does Dynamics 365 automatically decrement the balance?
- A) Set Entitlement Allocation Type to 'Number of Hours' and link the Case to the Entitlement with 2.5 Total Time spent on resolution
- B) Manual spreadsheet subtraction
- C) Delete the contract
- D) Re-issue license
- **Correct Answer:** **A**
- **Detailed Explanation:** Configuring hourly entitlements automatically deducts the case resolution duration (`Total Time`) from the customer's remaining entitlement balance.

---
### Question 8 (Domain: Copilot in Customer Service)
**Scenario / Question:** Which capability of Microsoft Copilot in Dynamics 365 Customer Service allows an agent joining an escalated active live chat to instantly read a bulleted recap of the conversation history so far?
- A) Live Conversation Summary
- B) Audio Translation
- C) Voice Mailbox
- D) Task Manager
- **Correct Answer:** **A**
- **Detailed Explanation:** Copilot generates an instant live conversation summary condensing chat/voice exchanges for transferring agents or supervisors.

---
### Question 9 (Domain: Customer Feedback)
**Scenario / Question:** You need to automatically send a customer satisfaction (CSAT) survey email when a case is resolved, and store the survey responses directly against the Contact and Case records in Dataverse. Which tool should you integrate?
- A) Dynamics 365 Customer Voice
- B) Google Forms link
- C) Paper mail survey
- D) Windows Notepad
- **Correct Answer:** **A**
- **Detailed Explanation:** Dynamics 365 Customer Voice connects with Customer Service to trigger automated feedback surveys upon case resolution and escrows responses directly into Dataverse.

---
### Question 10 (Domain: Routing Rules)
**Scenario / Question:** What is the primary function of Case Routing Rule Sets in Dynamics 365 Customer Service?
- A) Automatically assign newly created cases to specific queues or users based on case properties (e.g., Priority, Product, Origin)
- B) Encrypt database files
- C) Generate monthly invoices
- D) Run antivirus scans
- **Correct Answer:** **A**
- **Detailed Explanation:** Routing Rule Sets evaluate criteria on active cases to automatically dispatch records to designated queues or owner teams.

---

## 💬 Community Discussion & Study Group

Have questions regarding MB-230 concepts, study plans, or exam strategies?
- 💬 **Ask a question or start a topic:** [GitHub Discussions](https://github.com/MicrosoftLearnHub/MB-230---Microsoft-Dynamics-365-Customer-Service-Functional-Consultant/discussions)
- 🐛 **Report corrections or suggest updates:** [GitHub Issues](https://github.com/MicrosoftLearnHub/MB-230---Microsoft-Dynamics-365-Customer-Service-Functional-Consultant/issues)
- 🤝 **Contribute:** Open a Pull Request to share study notes, architecture diagrams, and review materials.

---

## 📂 Detailed Topic Documentation Index

- 📘 [01-case-and-knowledge-management.md](./docs/01-case-and-knowledge-management.md)
- 📘 [02-queues-entitlements-slas.md](./docs/02-queues-entitlements-slas.md)
- 📘 [03-unified-routing-and-omnichannel.md](./docs/03-unified-routing-and-omnichannel.md)
- 📘 [04-service-scheduling.md](./docs/04-service-scheduling.md)
- 📘 [05-customer-service-copilot-and-ai.md](./docs/05-customer-service-copilot-and-ai.md)
- 📘 [06-analytics-and-insights.md](./docs/06-analytics-and-insights.md)
- 📘 [07-official-resources-and-links.md](./docs/07-official-resources-and-links.md)

---

## 🌐 Official Microsoft Learning Resources

- 🌐 [Microsoft Learn Certification Directory](https://learn.microsoft.com/en-us/credentials/certifications/)
- 🌐 [Microsoft Learn Free Interactive Modules](https://learn.microsoft.com/en-us/training/)
- 🌐 [Find a Microsoft Training Services Partner](https://learn.microsoft.com/en-us/credentials/support/help#training-services-partners)

---

### 🛡️ Disclaimer
*This repository contains educational study notes, architecture summaries, and reference documentation compiled from publicly available official Microsoft Learn documentation. Microsoft, Azure, and Microsoft Entra are trademarks of the Microsoft group of companies.*
