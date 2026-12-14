# COMPLIANCE PLUS | PRODUCT UNDERSTANDING

> **Reference example** for the [understanding template](../understanding-docs/understanding-template.md). Source: the "Compliance Plus – Product Understanding Document" Google Doc, converted to Markdown. Only change: the open questions are numbered 1–8 (the original was numbered 9–16).

## Compliance Plus
**Product Understanding Document**

| | |
|---|---|
| **Project** | Compliance Plus / Compliance Live |
| **Document** | Initial Product & UX Understanding |

---

## What is Compliance Plus?
Compliance Plus is an management platform designed for adult social care providers to help them prepare for CQC inspections.

CQC stands for Care Quality Commission.

**In simple terms:** Compliance Plus helps care providers understand how prepared they are for a CQC inspection, identify what needs attention and improve their compliance readiness.

## 1. Project Overview
Compliance Plus aims to help adult social care providers understand, manage and improve their CQC compliance readiness. The product should automate the existing manual audit preparation process using AI, centralise evidence, assess compliance against CQC requirements and help organisations prepare for inspections.

**My understanding:** This is not just a compliance dashboard. It is an AI-powered compliance management and inspection preparation platform.

## 2. Problem Understanding
The recording highlights these challenges:
- **Time-consuming process:** manual audit preparation can take one to three days.
- **Scattered evidence:** information is spread across reading lists, staff records, complaints and other sources.
- **Manual assessment:** users manually review evidence, assign ratings and map it to requirements.
- **Difficult prioritisation:** organisations need to identify which areas require attention.
- **Inspection preparation:** evidence must be organised and staff prepared before an auditor visits.
- **Lack of practice:** staff may struggle to answer questions confidently during an actual inspection.

**Core problem statement:** Care providers need a centralised and intelligent platform that automates evidence collection and compliance assessment, identifies gaps and prepares their organisation for CQC inspections.

## 3. Understanding the CQC Assessment Framework
The shared Draft Adult Social Care Assessment Framework v9 defines five key questions and 24 assessment topics.

| Key question | Focus |
|---|---|
| SAFE | Protection from abuse and avoidable harm |
| EFFECTIVE | Quality of care and achieving good outcomes |
| CARING | Compassion, dignity and respect |
| RESPONSIVE | Meeting people's individual needs |
| WELL-LED | Leadership, management and governance |

Each topic includes an assessment question, scope and four CQC rating characteristics: Outstanding, Good, Requires improvement and Inadequate.

**Important:** The recording refers to 34 existing product items. These are different from the 24 framework topics and need to be mapped rather than assumed to have a one-to-one relationship.

## 4. Primary Users and Their Needs
**Organisation Owner / Care Provider – Primary User**
- Monitor organisational compliance readiness and scores.
- Collect, verify and organise evidence.
- Identify gaps before an inspection.
- Prepare staff and reports for an audit.

**Auditor / Inspector – Secondary User**
- Access organised compliance information.
- Review assessment scores and supporting evidence.
- Access relevant reports shared by the organisation.

The organisation owner is the primary user because maintaining a strong audit result and organisational reputation is important to the business.

## 5. Proposed Product Features

### 5.1 AI-Powered Evidence Collection and Assessment
Automatically collect relevant information from existing sources, such as reading lists, policy-reading records, staff information, complaints, audits and other organisational data. AI should identify the relevant assessment topic, analyse the evidence, assess whether it meets the standard and highlight gaps.

### 5.2 Manual Evidence Upload and Verification
Allow users to upload evidence when it is not available in the system. The recording mentions documents, photos and videos. Users should be able to review and verify uploads, select the relevant assessment heading or subheading, and assess the evidence quality and relevance.

### 5.3 Compliance Scoring and Status
Show assessment results across the five key questions and their subheadings. The recording gives an example of 34 existing items: 12 meet the standard, while 22 are partially met, not met, have no evidence or are awaiting review.

### 5.4 Action Recommendations
When a requirement does not meet the standard, identify what needs improvement. Highlight missing requirements, generate an action list and help users prioritise outstanding areas.

### 5.5 Mock Inspection Chatbot
Provide a chatbot that acts like a CQC auditor or inspector. It asks inspection-related questions, the user responds, and the system evaluates the answer and provides a Pass or Fail result. The purpose is to help staff practise, identify knowledge gaps and build confidence before an actual inspection.

### 5.6 Auditor Mode – Inspection Readiness and Evidence Sharing
Provide a dedicated view for inspection preparation. Users can review completion and assessment status, scores and supporting evidence, find evidence without searching across sections, view organised reports and share relevant information digitally. The recording mentions entering an auditor's email address to provide access.

## 6. Proposed User Journey
1. Organisation owner opens the dashboard and reviews overall compliance scores across the five key questions.
2. User opens an assessment topic and reviews its subheadings.
3. AI collects and analyses available evidence.
4. User uploads any missing external evidence and verifies the results.
5. System identifies gaps and recommends actions.
6. Staff practise through the Mock Inspection Chatbot.
7. Owner opens Auditor Mode to review organised scores and evidence.
8. Owner shares the required information with the auditor.

## 7. Initial UX Direction
- **Dashboard:** Overall compliance score/readiness; five key questions with assessment summaries; status and completion breakdown; priority areas and recommended actions.
- **Assessment Detail:** Assessment question and subheadings; current score and status; automatically collected evidence; manual upload; evidence verification; gaps and recommended actions.
- **Mock Inspection:** Start mock inspection; auditor-style questions; answer submission; Pass/Fail result and feedback.
- **Auditor Mode:** Organised assessment overview; scores and completion status; supporting evidence; reports and digital sharing.

*These are proposed UX structures based on the discussion, not confirmed final screens.*

## 8. Important UX Considerations
- Keep the dashboard clean and easy to understand.
- Make priority areas visible without overwhelming users with warning colours.
- Avoid subjective product labels that could be confused with official CQC ratings.
- Clearly show how AI assessed and mapped evidence.
- Allow users to verify AI-generated results.
- Keep evidence organised and easy to access.
- Make the Mock Inspection experience realistic and easy to practise.
- Ensure Auditor Mode provides a clear, organised view without unnecessary navigation.

## 9. Open Questions
1. How do the 34 existing product items map to the 24 CQC assessment topics?
2. How will AI determine whether evidence meets the standard?
3. Can users override or correct AI-generated assessments?
4. How will the compliance score be calculated?
5. What questions and evaluation criteria will the Mock Inspection Chatbot use?
6. Will Auditor Mode provide read-only access or allow additional interactions?
7. Can access be restricted to selected assessment areas and evidence?
8. What report formats will be supported?

## 10. Final Understanding
Compliance Plus should help care providers move from a slow, manual audit preparation process to an AI-assisted compliance management platform. The product should automatically collect and analyse evidence, assess it against CQC requirements, identify gaps, recommend actions and help staff practise for inspections through a Mock Inspection Chatbot.

It should also provide a dedicated Auditor Mode where organisations can access and share their compliance scores, reports and supporting evidence in an organised way.

**Proposed product direction**
> "Compliance Plus helps adult social care providers automate compliance assessment, manage evidence, improve readiness and prepare confidently for CQC inspections."
