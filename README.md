# 🚀 OnboardingMate — AI-Powered Onboarding Assistant

OnboardingMate is an AI-driven onboarding assistant built with **Salesforce Agentforce**. It transforms employee onboarding into a guided, conversational experience by combining AI reasoning with structured workflow automation.

Instead of navigating multiple systems and documents, users can interact with a single intelligent assistant to track progress, complete tasks, ask questions, and resolve issues in real time.

Demo: https://www.youtube.com/watch?v=jHKekn8v61Y

---

## 🎯 Problem

Employee onboarding is often fragmented across multiple tools such as Google Workspace, Slack, Salesforce, and internal documentation. This results in unclear next steps, delays in onboarding completion, repetitive questions to HR teams, and limited visibility into onboarding progress.

---

## 💡 Solution

OnboardingMate provides a centralized, conversational interface that simplifies onboarding by guiding users step-by-step and interacting directly with backend systems.

The agent enables users to:
- Track onboarding progress  
- Receive next-step recommendations  
- Update task completion  
- Ask onboarding and policy questions  
- Report blockers and escalate issues  
- Start onboarding when no record exists  

---

## 🧠 Key Features

### Intelligent Progress Tracking  
Retrieves onboarding status from Salesforce, including progress, start date, manager, and blockers.

### Dynamic Task Guidance  
Identifies and recommends the next onboarding task with clear instructions and due dates.

### Conversational Updates  
Users can update progress naturally (e.g., “mark Slack setup complete”), and the agent updates records instantly.

### Knowledge-Based Support  
Answers onboarding-related questions using internal documentation and knowledge sources.

### Blocker Detection & Escalation  
Captures issues, evaluates urgency, and escalates when needed to prevent onboarding delays.

### Automated Onboarding Creation  
Creates onboarding records and generates tasks for new employees when none exist.

---

## ⚙️ How It Works

OnboardingMate is built using **Agentforce + Agent Script**, leveraging:

- **Topics** for workflow routing (status, tasks, escalation, etc.)  
- **Actions / Flows** for backend execution in Salesforce  
- **Variables** for maintaining state across conversations  
- **Knowledge (RAG)** for answering questions  

This hybrid approach combines deterministic workflow control with AI reasoning, enabling reliable and intelligent agent behavior.

---

## 🔄 Core Flows

The agent integrates with Salesforce using the following flows:

- `Get_Employee_Onboarding_Record` → Retrieves onboarding status  
- `Create_Employee_Onboarding_Record` → Initializes onboarding  
- `Next_Onboarding_Task` → Identifies next required step  
- `Block_onboarding_task` → Handles task blockers  

These flows ensure real-time interaction with onboarding data and processes.

---

## 🧩 Example Interaction

```
User: What should I do next?
Agent: Your next task is to set up Slack. Please install the app, upload your profile photo, and configure notifications.

User: Done
Agent: Great! Your next step is to configure Intercom access.
```

---

## 🌟 Business Impact

### Employees  
Clear guidance, faster onboarding completion, and immediate access to answers.

### HR & Managers  
Reduced manual support, improved visibility into onboarding progress, and faster issue resolution.

### Organization  
Standardized onboarding processes, scalable automation, and improved employee experience.

---

## 🤖 Why Agentforce?

Onboarding is conversational, stateful, and workflow-driven. Traditional automation and chatbots cannot effectively manage this complexity.

Agentforce enables:
- Structured, deterministic workflows  
- Persistent conversational context  
- Seamless backend integration  

This makes it ideal for enterprise onboarding automation.

---

## 🏗️ Architecture Overview

```
User → Agentforce (Agent Script)
        → Topics (Intent Routing)
        → Actions / Flows (Salesforce)
        → Knowledge (RAG)
        → Response
```

---

## 📌 Future Enhancements

- Integration with additional systems (Zoom, Jamf, etc.)  
- Personalized onboarding journeys by role  
- Manager dashboards for onboarding analytics  
- Proactive reminders and notifications  

---

## 🏁 Summary

OnboardingMate transforms onboarding from a fragmented, manual process into a guided, automated, and intelligent experience.

It does not just provide information—it takes action, tracks progress, and ensures onboarding is completed efficiently.

---

## 📣 Tags

`#Agentforce` `#Salesforce` `#AIAgents` `#Onboarding` `#Automation`
