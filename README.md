# CyberNex Software Development Management System (CSDMS)

**A Scrum-planned system design for managing client projects, vendors, payments and reporting, with the Project Request & Approval workflow modelled in UML.**

CSDMS is a university team project for a fictional company, CyberNex Solutions, which manages client projects and vendor coordination through fragmented manual processes. The proposed system brings those workflows into one platform. This repository presents the **planning and design work**: the development methodology, the sprint plan and a UML model of the core approval workflow.

> **Scope note:** This is a systems analysis and design case study. No CSDMS application was built or deployed, and no source code is included.

## Highlights

| Enterprise concept | Where it appears in this project |
|---|---|
| **Approval workflow** | Client request, Project Manager review, approve or reject outcome |
| **Role-based access control (RBAC)** | Role-based access planned in Sprint 2 and applied to client, PM and admin actions |
| **Status tracking** | Approved requests become project records with the status *In Progress* |
| **Event-driven notifications** | A separate Notification Service informs the PM and the client |
| **Audit trails** | Planned for payment and vendor-fee management |
| **Incremental delivery** | Ten two-week Scrum sprints, with reviews and retrospectives |

## 1. Problem

CyberNex manages client projects, vendors, teams and payments using disconnected, manual processes. This leads to lost requests, unclear project status, slow approvals and no single view of vendor payments or performance.

CSDMS proposes one system that covers the full project lifecycle, from a client's first request to reporting.

## 2. Proposed system scope

| Area | Functions |
|---|---|
| Clients and projects | Client management, project requests and approval, project status tracking |
| Security | Login and role-based access control |
| Vendors | Registration, verification and management |
| Teams | Team assignment, meetings and scheduling |
| Finance | Payments, vendor fees and payment audit trails |
| Communication | Notifications and client feedback |
| Management | Reporting and an administrative KPI dashboard |

## 3. Development approach: Scrum

Scrum fits because CSDMS has several distinct functional areas that can be built, reviewed and refined one at a time. Foundations such as login and RBAC come first, and more complex areas such as vendor workflows, payments and reporting come after.

| Scrum element | Role in this project |
|---|---|
| **Product Owner** | Prioritizes the backlog by business value |
| **Scrum Master** | Keeps the team following the process and removes obstacles |
| **Development Team** | Builds and delivers the increments |
| **Product Backlog** | The full prioritized list of CSDMS features |
| **Sprint Backlog** | The features selected for the current sprint |
| **Increment** | The working result at the end of each sprint |

Each sprint includes planning, execution, a review with stakeholders, and a retrospective.

### Five-month, ten-sprint plan

| Sprint | Planned focus |
|---|---|
| 1 | Setup and Product Backlog |
| 2 | Client project requests, login and RBAC |
| 3 | Vendor registration and verification |
| 4 | Team assignment and scheduling |
| 5 | Payment and vendor-fee management |
| 6 | Client feedback and reporting |
| 7 | Integration of modules |
| 8 | Testing and refinement |
| 9 | User acceptance testing (UAT) and bug fixes |
| 10 | Final prototype polish and deployment preparation |

Reviews and retrospectives let the team find workflow gaps early instead of waiting until the end of the project.

![CyberNex CSDMS Scrum Gantt chart showing ten two-week sprints over five months](assets/csdms_scrum_gantt.png)

## 4. Workflow modelled: Project Request & Approval

This is the core business process of the system. A client asks for a project, a Project Manager decides, and the system records the result and tells everyone.

**Participants**

| Participant | Role in the workflow |
|---|---|
| Client | Logs in and submits a project request with its details |
| CSDMS system | Receives the request and coordinates the workflow |
| Project Manager (PM) | Reviews the request and approves or rejects it |
| Notification Service | Delivers notifications to the PM and the client |

### How it works, step by step

1. **The client logs in.** The system confirms access.
2. **The client submits a project request** with its details.
3. **CSDMS notifies the Project Manager** through the Notification Service, so the PM does not have to check for new requests manually.
4. **The PM reviews the request** and returns a decision: approve or reject.
5. **The system takes one of two paths:**
   - **Approved:** CSDMS creates a project record with the status **In Progress** and sends an approval notification to the client.
   - **Rejected:** CSDMS sends a rejection notification to the client and **creates no project record**.

The rejected path creates no record because a rejected request never becomes a project. Keeping the request and the project as separate things stops rejected requests from polluting active project data and reports.

### Sequence diagram

```mermaid
sequenceDiagram
    actor C as Client
    participant S as CSDMS System
    actor PM as Project Manager
    participant N as Notification Service

    C->>S: Log in
    S-->>C: Access confirmed
    C->>S: Submit project request (details)
    S->>N: Notify Project Manager of new request
    N-->>PM: New request notification
    PM->>S: Review request and return decision
    alt Approved
        S->>S: Create project record (status: In Progress)
        S->>N: Send approval notification
        N-->>C: Request approved
    else Rejected
        S->>N: Send rejection notification
        N-->>C: Request rejected
        Note over S: No project record created
    end
```

The `alt` fragment is UML's way of showing mutually exclusive paths: exactly one branch runs, depending on the PM's decision. A sequence diagram suits this workflow because the order of messages and the responsibility of each participant matter, and both are visible in one picture before any code is written.

![CSDMS Project Request and Approval sequence diagram](assets/csdms_project_request_approval_sequence.png)

## 5. My contributions

This was a team project. These sections of the submitted coursework were my individual work:

| Contribution | What I did |
|---|---|
| **Scrum methodology** | Explained Scrum, its roles and artefacts. Justified why an iterative approach fits CSDMS. Applied Scrum activities to the ten-sprint plan. Discussed how frequent reviews surface workflow gaps and refine reporting requirements. |
| **Agile principles** | Explained *self-organising teams* (developers choose tasks in Sprint Planning based on their strengths) and *regular reflection and adjustment* (retrospectives catch issues early and guide the next sprint). |
| **UML sequence diagram** | Modelled the Project Request & Approval workflow, including the four participants and the approve/reject alternatives using an `alt` fragment. |

The overall CSDMS scope and sprint plan are team work and are not presented as something I built alone.

## 6. What this project demonstrates

- Translating a business scenario into a defined system scope and a staged delivery plan.
- Applying Scrum to an incremental schedule and explaining Agile principles in a project context.
- Modelling a multi-actor business process, including alternative outcomes and notification behaviour.
- Understanding of approval flows, role-based access, status tracking and audit requirements, which are core parts of enterprise systems.

## 7. Limitations

The materials here are the coursework write-up, the Scrum Gantt chart and the sequence diagram. There is no application source code, no automated test results, no deployed URL and no running system. This is a design case study, not a finished product.

The workflow is a design model. Before implementation, these would still need to be specified and tested:

- Input validation for request details
- Authorization rules (who can approve, who can view what)
- Request status handling, such as resubmission or withdrawn requests
- What happens if a notification fails to send
- Audit logging of decisions

## 8. Roadmap: from design to implementation

- [ ] Add a state diagram for request and project statuses
- [ ] Define the REST API for requests, approvals and projects
- [ ] Implement the approval workflow as a small service (PostgreSQL, role-based access, status transitions)
- [ ] Add a notification module with failure handling
- [ ] Add an audit log of every approval decision
- [ ] Write automated tests for the approve and reject paths and for role permissions

## 9. Questions this project prepares me to answer

1. What is Scrum, and why was it chosen for CSDMS?
2. Who are the Scrum roles, and what are the backlog and increment?
3. What do self-organising teams and continuous improvement mean in practice?
4. Why is a sequence diagram useful for the request-and-approval workflow?
5. What does the UML `alt` fragment represent, and what happens in each branch?
6. Why does the rejected path not create a project record?
7. Which deliverables were my individual work, and which belong to the wider team?

---

CSDMS is university coursework in systems analysis, Scrum planning and UML design.
