# payraise-pk-salary-negotiation-coach
# 💰 PayRaise PK — AI Salary Negotiation Coach
### Built for Pakistani Professionals | Powered by Amazon PartyRock (AWS Bedrock)

---

## 📌 Problem Statement

Salary negotiation is one of the most high-stakes conversations a professional can have — yet most people go into it unprepared, underprepared, or simply too anxious to speak up.

For **Pakistani professionals**, the challenge is even more specific:
- Generic AI tools give **Western-centric advice** that ignores Pakistani workplace hierarchy
- Most resources don't reference **PKR salary benchmarks** or local platforms like Rozee.pk
- Pakistani workplace culture requires a **relationship-first communication style** — aggressive Western tactics can backfire badly
- There is no tool built specifically for the **desi work environment**

**PayRaise PK** solves this gap — a culturally-aware, AI-powered salary negotiation coach built specifically for the Pakistani job market.

---

## 🎯 What Does This App Do?

PayRaise PK generates two powerful outputs from just three simple inputs:

| Input | Example |
|---|---|
| 💼 Current Salary | 85,000 PKR/month |
| 👤 Job Role | Senior Graphic Designer |
| 📋 Negotiation Situation | Annual review after 1.5 years, no raise yet |

### Output 1 — 📜 Personalized Negotiation Script
- Word-for-word opening statement
- 4-5 key value points to emphasize
- Specific PKR salary target with market justification
- Full realistic dialogue (6+ exchanges)
- Objection handling for 4 common Pakistani manager responses

### Output 2 — 🎯 Backup Strategy Plan
- Exact words to say if they say NO
- Week 1 → Month 6 follow-up timeline
- 8 non-salary benefits to negotiate (Pakistani context)
- Career development plan for next negotiation
- Signs it's time to look elsewhere + how to job search discreetly in Pakistan

---

## 🇵🇰 Why Pakistani Context Matters

| Generic AI Tool | PayRaise PK |
|---|---|
| "Ask for 15-20% raise" | Realistic PKR ranges by industry and city |
| Generic corporate scripts | Scripts respecting Pakistani hierarchy and relationship-based communication |
| Western negotiation tactics | Advice calibrated for family businesses, startups, and multinationals IN Pakistan |
| One generic answer | Fully personalized based on your exact role and situation |
| No local references | References Rozee.pk, Mustakbil, LinkedIn Pakistan salary data |

---

## 🏗️ App Architecture

```
┌─────────────────────────────────────────┐
│           PayRaise PK App               │
├─────────────────────────────────────────┤
│  INPUT WIDGETS (3)                      │
│  ├── Current Salary (Text Input)        │
│  ├── Job Role (Text Input)              │
│  └── Negotiation Situation (Text Input) │
├─────────────────────────────────────────┤
│  OUTPUT WIDGETS (2)                     │
│  ├── Negotiation Script (AI Text)       │
│  └── Backup Strategy Plan (AI Text)    │
└─────────────────────────────────────────┘
```

### Prompt Engineering Highlights:
- **Negotiation Script Prompt:** Instructs AI to act as a 15+ year HR expert in Pakistani corporate sector, generating culturally-aware scripts with real PKR market benchmarks
- **Backup Strategy Prompt:** Instructs AI to act as a career coach specializing in Pakistani job market, generating empathetic and actionable fallback plans

---

## 🔧 Technical Learnings & Debugging

### Bug Found & Fixed: PartyRock Variable Syntax

During development, a critical bug was identified and resolved:

```
❌ WRONG (auto-generated):  [Current Salary]
✅ CORRECT (PartyRock syntax): {Current Salary}
```

**Root Cause:** PartyRock's auto-generator uses square bracket `[ ]` syntax, but the platform requires curly brace `{ }` syntax for variable references. Additionally, variables must be inserted via PartyRock's UI chip mechanism — not typed manually.

**Impact:** Both output widgets were producing generic placeholder responses instead of personalized outputs. After fixing the syntax AND using the proper chip insertion method, both widgets correctly injected real user inputs into prompts.

**Lesson Learned:** Always verify variable reference syntax in AI app builders — auto-generated prompts are a starting point, not a final product.

---

## 📊 Testing Results

App was tested with 3 different personas to verify personalization:

| Test | Salary | Role | Situation | Result |
|---|---|---|---|---|
| 1 | 60,000 PKR | Junior Graphic Designer | First 6-month review | ✅ Unique output |
| 2 | 250,000 PKR | Senior Software Engineer | Competing job offer | ✅ Unique output |
| 3 | 120,000 PKR | Marketing Manager | Promotion after 2 years | ✅ Unique output |

Each test produced completely different scripts, salary targets, objection responses, and backup plans — confirming proper personalization.

---

## 🆚 App vs Regular Chatbot Comparison

| Aspect | ChatGPT / Regular Chatbot | PayRaise PK |
|---|---|---|
| **Setup time** | Must explain full context every time | Just fill 3 fields |
| **Output consistency** | Varies with every prompt | Always same professional structure |
| **Local context** | Generic, often Western | Pre-loaded Pakistani market knowledge |
| **Skill required** | Good prompting skills needed | Zero prompting knowledge needed |
| **Reusability** | Rewrite prompt every time | Reuse anytime, just change inputs |
| **Cultural awareness** | Generic corporate tone | Relationship-first, hierarchy-aware |

---

## 🔗 Live App

👉 **[Try PayRaise PK on PartyRock](https://partyrock.aws/u/anamjafar/gpjxc3c7Q/PayRaise-PK-Salary-Negotiation-Coach)**

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| **Amazon PartyRock** | No-code AI app builder |
| **AWS Bedrock** | Foundation model powering outputs |
| **Claude (Anthropic)** | Underlying AI model for text generation |


---

##  Author

**Anam Jafar** — Udacity AI/ML Scholarship Program
Project: Build Your First AI Productivity App
Platform: Amazon PartyRock (AWS Bedrock)



