# IQMAS | Intelligent Quality Management & Automation System

![IQMAS — Intelligent Quality Management & Automation System](iqmas-banner.jpg)

## 1. Project Overview

Imagine a defect being detected on an industrial production line.

Detecting the defect is only the beginning. A supervisor must make a decision, a quality engineer must investigate the problem, corrective actions must be assigned, deadlines must be monitored, and recurring defects must be identified before they become larger operational problems.

Managing these processes manually can lead to delayed decisions, communication gaps, missed deadlines, and repeated quality issues.

iLens is an intelligent industrial quality management and workflow automation layer designed to address these challenges by transforming inspection decisions into structured, automated, and traceable operational processes.

The system combines workflow automation, rule-based decision-making, REST API integration, and real-time notifications to support industrial quality management.

The automation layer consists of 4 main workflows containing 47 interconnected workflow nodes.

---

## 2. Project Objectives

- Automate industrial quality management processes.
- Streamline supervisor decision-making.
- Automate Corrective and Preventive Action (CAPA) case creation.
- Reduce repetitive manual operations.
- Prevent duplicate CAPA case processing.
- Identify recurring defects and systemic quality patterns.
- Classify quality issues according to severity and recurrence.
- Improve communication between operational teams.
- Monitor deadlines and SLA compliance.
- Automate reminders and management escalations.
- Centralize workflow error handling.
- Improve operational traceability.

---

## 3. Technology Stack

| Technology | Purpose |
| --- | --- |
| n8n | Workflow automation and orchestration |
| JavaScript | Custom business logic and data processing |
| REST API | Backend communication and system integration |
| JSON | Structured data exchange |
| Bearer Authentication | Authenticated API communication |
| Telegram Bot API | Notifications, reminders, and escalations |
| Webhooks | Event-driven workflow execution |
| Scheduled Triggers | Automated deadline monitoring |
| Mermaid | System architecture documentation |
| GitHub | Version control and project documentation |

---

## 4. System Architecture

The automation layer follows a modular architecture, where each workflow is responsible for a specific operational function.

```mermaid
flowchart TD
    A[Industrial Inspection System] --> B[Supervisor Decision Workflow]
    B <--> C[Backend REST API]
    B --> D[Telegram Notifications]
    B -. Integration Required .-> E[CAPA Intake Workflow]
    E <--> C
    E --> D
    F[SLA Monitoring Workflow] <--> C
    F --> D
    E -. Error Workflow Configuration .-> G[Error Handler]
    F -. Error Workflow Configuration .-> G
    G --> H[Administrator Notification]
    G --> I[Error Records]
    C --- J[External Quality Dashboard]
```

The architecture separates decision processing, CAPA management, deadline monitoring, and error handling into independent modules. Dashed connections represent integrations that require additional configuration.

---

## 5. Workflow Overview

| Workflow | Number of Nodes | Responsibility |
| --- | --- | --- |
| Supervisor Action | 9 | Supervisor decision automation |
| WF-1 CAPA Intake | 19 | CAPA creation and classification |
| WF-3 CAPA SLA Monitor | 12 | Deadline monitoring and escalation |
| WF-E CAPA Error Handler | 7 | Centralized error handling |
| **Total** | **47** | Industrial workflow automation |

---

## 6. Workflow 01 — Supervisor Decision Automation

**Purpose:** This workflow processes decisions made by industrial quality supervisors and communicates the results to the appropriate operational teams. It supports two main decision paths: rework approval and inspection escalation.

```mermaid
flowchart TD
    A[Supervisor Action Webhook] --> B[Configuration]
    B --> C[Supervisor Authentication]
    C --> D[Retrieve Inspection Details]
    D --> E{Rework Approved?}
    E -->|Yes| F[Approve Rework]
    E -->|No| G[Escalate Inspection]
    F --> H[Notify Quality Engineer]
    G --> I[Notify Quality Manager]
```

| Node | Responsibility |
| --- | --- |
| Supervisor Action Webhook | Receives incoming supervisor decisions |
| Config | Initializes configuration and extracts input data |
| Login Supervisor | Authenticates with the backend |
| Get Inspection Details | Retrieves inspection information |
| Route Decision | Evaluates the supervisor decision |
| Approve Rework | Executes the rework approval API request |
| Escalate | Executes the escalation API request |
| Telegram Quality Engineer | Sends rework notifications |
| Telegram Quality Manager | Sends escalation notifications |

**Input example**

```json
{
  "inspection_id": 1001,
  "action": "REWORK_APPROVED"
}
```

The workflow retrieves and communicates inspection ID, product category, image name, defect type, severity level, severity score, anomaly score, detection threshold, recommended action, and inspection status.

**Decision processing**

- *Rework approval:* authenticates with the backend, retrieves inspection details, executes the rework approval request, and notifies the quality engineer.
- *Inspection escalation:* executes the escalation API request, updates the inspection through the backend, and sends a notification to the quality manager.

**Business value:** faster communication of supervisor decisions, reduced manual notification requirements, improved coordination between quality teams, and structured decision processing.

The current routing condition sends actions other than `REWORK_APPROVED` to the escalation branch. Explicit input validation and webhook authentication are recommended before production deployment.

---

## 7. Workflow 02 — CAPA Intake & Management

**What is CAPA?** Corrective and Preventive Action (CAPA) is a structured quality management process used to investigate quality problems, address their root causes, and prevent similar problems from occurring again. This workflow automates CAPA case creation, recurrence analysis, classification, and assignment notifications.

```mermaid
flowchart TD
    A[CAPA Trigger] --> B[Configuration]
    B --> C[Build CAPA Context]
    C --> D[Authenticate Automation Account]
    D --> E[Create CAPA Case]
    E -->|Failure| F[Notify Administrator]
    E -->|Success| G{New Case?}
    G -->|No| H[Stop Processing]
    G -->|Yes| I[Analyze Defect Recurrence]
    I --> J{Classification}
    J --> K[Critical]
    J --> L[Elevated - Pattern]
    J --> M[Elevated - Severity]
    J --> N[Standard]
    K --> O[Update CAPA Classification]
    L --> O
    M --> O
    N --> O
    O --> P{Assignee Has Telegram ID?}
    P -->|Yes| Q[Assignment Notification]
    P -->|No| R[Fallback Notification]
    Q --> S{Manager Visibility Required?}
    S -->|Yes| T[Notify Quality Manager]
    S -->|No| U[End]
```

| Node | Responsibility |
| --- | --- |
| Trigger From Main Workflow | Receives CAPA input |
| Config | Initializes system configuration |
| Build CAPA Context | Extracts defect and inspection information |
| Login Automation Account | Authenticates API requests |
| Create CAPA Case | Creates a case through the backend |
| Telegram Admin | Reports case creation failures |
| Is New Case? | Prevents additional processing of existing cases |
| Check Recurrence | Retrieves historical defect information |
| Classify CAPA Level | Evaluates classification rules |
| Set Level: Critical / Elevated Pattern / Elevated Severity / Standard | Assigns the classification |
| Classify Case | Updates classification through the API |
| Has Telegram Chat ID? | Checks recipient availability |
| Telegram Assign Case | Sends assignment notification |
| Needs Manager Visibility? | Evaluates management notification requirements |
| Telegram Manager | Reports elevated cases |
| Telegram Fallback Group | Handles missing recipient information |

**Duplicate case prevention:** before continuing with classification and notifications, the workflow checks the backend response `$json.is_new`. If the case already exists, the new-case processing branch is stopped. Actual case uniqueness is enforced by the backend.

**Defect recurrence analysis** evaluates previous occurrences of the same defect, repeated defects within the same production batch, repeated defects on the same production line, previously closed CAPA cases involving the same defect, current defect severity, and supervisor escalation decisions.

**CAPA classification engine (rule-based)**

| Classification | Condition |
| --- | --- |
| CRITICAL | Same defect occurred after a previously closed CAPA within 90 days |
| ELEVATED | Same-batch defect count is at least 2 |
| ELEVATED | Same-line defect count is at least 3 within 7 days |
| ELEVATED | High, critical, or major severity |
| ELEVATED | Inspection was escalated |
| STANDARD | No elevated or critical conditions were identified |

The rules are evaluated in priority order. These thresholds represent configurable business rules rather than universally validated industrial standards.

**CAPA assignment** requests root cause, corrective action, preventive action, responsible person, and implementation deadline, and provides a link to the external CAPA dashboard.

**Business value:** structured corrective action management, reduced duplicate case processing, improved visibility of recurring defects, consistent classification rules, better coordination between quality engineers and managers, and improved accountability and operational traceability.

---

## 8. Workflow 03 — CAPA SLA Monitoring & Escalation

A corrective action is only effective when it is completed within an appropriate timeframe. The SLA monitoring workflow continuously evaluates open CAPA cases, identifies approaching deadlines, sends reminders, and escalates overdue cases.

```mermaid
flowchart TD
    A[Scheduled Trigger Every 30 Minutes] --> B[Configuration]
    B --> C[Authenticate Automation Account]
    C --> D[Retrieve Open CAPA Cases]
    D --> E[JavaScript SLA Evaluation]
    E --> F{SLA State}
    F -->|On Track| G[No Action]
    F -->|Due Soon| H[Send Reminder]
    F -->|Overdue| H
    F -->|Escalate| I[Notify Quality Manager]
    H --> J[Log Reminder]
    I --> K[Log Escalation]
```

| Node | Responsibility |
| --- | --- |
| Every 30 Minutes | Scheduled execution |
| Config | Defines SLA configuration |
| Login Automation Account | Authenticates backend requests |
| Get Open CAPA Cases | Retrieves active cases |
| Evaluate SLA | Calculates deadlines and escalation requirements |
| SLA State | Routes cases according to their SLA state |
| Telegram Reminder | Sends deadline reminders |
| Log Reminder | Records reminder information |
| Telegram Manager Escalation | Notifies management |
| Log Escalation | Records escalation information |
| Called From CAPA Intake | Supports external workflow invocation |
| Manual Test | Supports manual execution |

**SLA configuration**

| Parameter | Default value |
| --- | --- |
| Monitoring interval | 30 minutes |
| Due soon threshold | 4 hours |
| Reminder cooldown | 8 hours |
| Maximum reminders | 3 |
| Standard overdue escalation | 24 hours |
| Critical overdue escalation | 4 hours |

**Monitored CAPA statuses:** `PENDING_ACTION`, `PLAN_PENDING_APPROVAL`, `ACTION_IN_PROGRESS`, `REINSPECTION_REQUESTED`, `QA_REVIEW`.

The evaluation engine calculates remaining time before the deadline, total overdue duration, time since the last reminder, number of previous reminders, CAPA classification level, and current escalation level.

| SLA state | Description | Action |
| --- | --- | --- |
| ON_TRACK | No notification is currently required | No action |
| DUE_SOON | Deadline is approaching and reminder conditions are met | Send reminder |
| OVERDUE | Deadline has passed and another reminder is permitted | Send overdue reminder |
| ESCALATE | Escalation threshold or reminder limit has been reached | Notify manager |

```javascript
const hoursToDue =
  (new Date(stage_due_at).getTime() - Date.now()) / 3600000;
const hoursOverdue = -hoursToDue;
```

Reminders are rate-limited by a cooldown and a maximum count. Critical cases have a shorter overdue escalation threshold than standard cases, which supports risk-based prioritization.

**Business value:** automated deadline monitoring, reduced risk of forgotten corrective actions, consistent escalation policies, improved management visibility, and better prioritization of critical quality issues.

---

## 9. Workflow 04 — Centralized CAPA Error Handler

The centralized error handler normalizes workflow errors, notifies administrators, and records error information for troubleshooting.

```mermaid
flowchart TD
    A[Native Error Trigger] --> D[Format Error]
    B[External Workflow Call] --> C[Normalize Error]
    M[Manual Test] --> C
    C --> D
    D --> E[Telegram Administrator Alert]
    E --> F[Record Error]
```

| Node | Responsibility |
| --- | --- |
| Error Trigger | Receives native n8n workflow errors |
| Called From Other Workflows | Accepts external error events |
| Manual Test | Supports manual testing |
| Normalize Error | Standardizes error data |
| Format Error | Creates administrator notification content |
| Telegram Admin Channel | Sends error alerts |
| Record Error | Appends error records to workflow static data |

The handler processes workflow name, failed node, error message, execution URL, inspection identifier, CAPA identifier, error identifier, and error timestamp.

```json
{
  "error_id": "ERR-1",
  "workflow_name": "CAPA Intake",
  "failed_node": "Create CAPA Case",
  "message": "Example API request failure",
  "inspection_id": 1001,
  "capa_id": null,
  "occurred_at": "2026-01-01T10:00:00Z"
}
```

This is a synthetic example and does not contain production information. Workflow static data is not a replacement for a durable enterprise audit database; error persistence and notification delivery should be verified before production use.

---

## 10. API Integration

The workflows communicate with an external quality management backend through REST APIs.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/auth/login` | Authenticate users and automation accounts |
| GET | `/report/{inspection_id}` | Retrieve inspection details |
| POST | `/supervisor/inspections/{inspection_id}/approve-rework` | Approve rework |
| POST | `/supervisor/inspections/{inspection_id}/escalate` | Escalate inspection |
| POST | `/capa/cases` | Create CAPA case |
| GET | `/capa/recurrence` | Retrieve defect recurrence information |
| PATCH | `/capa/cases/{capa_id}/classification` | Update CAPA classification |
| GET | `/capa/cases` | Retrieve open CAPA cases |
| POST | `/capa/cases/{capa_id}/notifications` | Record notifications |

The workflows obtain an authentication token from the backend and use Bearer authentication on subsequent requests. The backend is expected to return either an `access_token` or `token` field.

Selected HTTP request nodes include automatic retry on failure (maximum of three attempts), a two-second delay between attempts, and configured request timeouts. Backend write operations should support idempotency to prevent unintended duplicate actions during retries.

---

## 11. Automated Notification System

Telegram is used as an operational communication channel between the automation system and responsible teams.

| Recipient | Notification type |
| --- | --- |
| Quality Engineer | Rework approval and CAPA assignment |
| Quality Manager | Escalated inspections and elevated CAPA cases |
| Responsible Person | Upcoming deadlines and overdue reminders |
| Administrator | Workflow and API failures |
| Fallback Group | Missing recipient configuration |

All actual Telegram credentials and personal recipient identifiers have been removed from this public repository.

---

## 12. Repository Structure

```
iLens/
│
├── README.md
├── iqmas-banner.jpg
├── iLens Supervisor Action.json
├── iLens WF-1 CAPA Intake.json
├── iLens WF-3 CAPA SLA Monitor.json
└── iLens WF-E CAPA Error Handler.json
```

Each JSON file represents an independent n8n workflow that can be imported and configured.

---

## 13. Installation & Configuration

**Prerequisites:** a compatible n8n instance, a backend implementing the required REST APIs, supervisor and automation service accounts, a Telegram bot, authorized notification recipients, and an optional external CAPA dashboard.

**Step 1 — Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

**Step 2 — Import workflows.** In n8n, create a new workflow and import the corresponding JSON file. Repeat for all four workflows.

**Step 3 — Configure backend integration.** Update the configuration nodes with the appropriate backend and dashboard addresses: `BACKEND_URL`, `DASHBOARD_URL`, `SUPERVISOR_USERNAME`, `SUPERVISOR_PASSWORD`, `SERVICE_USERNAME`, `SERVICE_PASSWORD`. Store actual credentials securely outside public version control.

**Step 4 — Configure Telegram.** Create a bot with BotFather, configure Telegram API credentials in n8n, assign them to the Telegram nodes, configure authorized recipient chat IDs, and test delivery.

**Step 5 — Configure error handling.** Select the CAPA Error Handler as the Error Workflow in the CAPA Intake and SLA Monitor workflow settings.

**Step 6 — Configure workflow integration.** For end-to-end orchestration, configure an Execute Workflow node to connect the Supervisor Action workflow to CAPA Intake and map the required inspection information, supervisor action, and notification metadata. The supplied Supervisor Action export does not currently contain this explicit workflow call.

**Step 7 — Test and activate.** Test each workflow independently with synthetic data. After validating authentication, API responses, notification delivery, and business logic, activate the required workflows.

---

## 14. Testing Strategy

| Test scenario | Expected result |
| --- | --- |
| Supervisor approves rework | Quality engineer notification |
| Supervisor escalates inspection | Quality manager notification |
| Existing CAPA case | Duplicate processing prevented |
| Repeated defect after closed CAPA | Critical classification |
| Repeated batch defect | Elevated classification |
| Isolated low-severity defect | Standard classification |
| Approaching deadline | Due-soon reminder |
| Overdue CAPA case | Overdue notification when permitted |
| Critical overdue case | Escalation when required |
| Recent reminder | Cooldown policy applied |
| CAPA creation failure | Administrator notification |
| Workflow execution failure | Error notification and recording |

These are proposed acceptance tests. Live execution of the sanitized public templates has not been independently verified.

---

## 15. Security & Privacy

The public version of this project has been sanitized to protect sensitive operational and personal information. Removed or replaced information includes personal Telegram chat identifiers, Telegram credential references, instance-specific identifiers, workflow identifiers, webhook identifiers, private backend configuration, pinned execution data, and instance-specific error workflow references.

**Recommended security practices**

- Store secrets using secure credential management.
- Never commit actual passwords or API tokens.
- Use HTTPS for backend communication.
- Authenticate incoming webhook requests.
- Validate incoming data.
- Apply least-privilege access control.
- Restrict notifications to authorized recipients.
- Sanitize error messages before external transmission.
- Review workflow execution retention policies.
- Test using non-production data.

The public workflows are inactive by default and require configuration before execution.

---

## 16. Key Engineering Concepts

Event-driven architecture, workflow orchestration, business process automation, rule-based decision engines, conditional branching, REST API integration, authentication and authorization, scheduled automation, deadline monitoring, risk-based prioritization, duplicate processing prevention, error normalization, exception handling, retry mechanisms, automated notification systems, modular system design, and secure configuration management.

---

## 17. Business Impact

**Operational efficiency:** automating repetitive processes can reduce the manual effort required to process inspection decisions, communicate assignments, and monitor corrective actions.

**Quality management:** structured CAPA classification helps identify recurring defects and prioritize significant quality issues.

**Accountability:** assignment notifications and deadline monitoring help establish clear operational responsibilities.

**Risk management:** severity-based classification and escalation policies help prioritize cases that require management attention.

**Traceability:** structured API requests, notification records, and error records support operational visibility.

These benefits represent intended outcomes. Quantitative performance improvements have not been measured in this repository.

---

## 18. Future Improvements

- Explicit end-to-end workflow orchestration.
- AI-assisted root cause analysis.
- Predictive quality analytics and intelligent CAPA recommendations.
- Advanced defect recurrence analytics.
- Automated management reports.
- Email and Microsoft Teams integration.
- Advanced notification delivery tracking.
- Persistent database-backed error logging.
- Automated integration testing.
- Enhanced webhook authentication.
- API pagination for large CAPA datasets.
- Real-time operational monitoring dashboards.
- Integration with ERP and MES systems.
- Multi-factory workflow configuration.

These features represent potential development directions and are not claimed as implemented functionality.

---

## 19. Project Scope & Limitations

This repository contains the workflow automation layer of the project. The following components are not included: the industrial defect detection model, the complete backend application, the frontend dashboard implementation, the production database, production credentials, and private operational data.

The workflows require external services and appropriate configuration to operate. Before production deployment, additional validation is recommended for webhook security, workflow chaining, API idempotency, notification delivery, error persistence, and data propagation between nodes.

---

## 20. Conclusion

iLens demonstrates how industrial quality management can move beyond isolated defect detection toward structured and automated operational decision-making. By combining supervisor decision processing, CAPA management, defect recurrence analysis, SLA monitoring, and centralized error handling, the project provides a modular foundation for intelligent industrial workflow automation.

The objective is not simply to automate individual tasks, but to create a more connected, traceable, and responsive quality management process.

**iLens — From Defect Detection to Intelligent Quality Action.**

---

## License

No license has been selected for this repository. The repository owner should select an appropriate license before granting reuse or redistribution permissions.
