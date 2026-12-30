# Network request management in ServiceNow

An employee needs a network device or service. This project shows how a single Service Catalog request moves through approval, creates work for Network Support and gives the employee a status to follow.

**[Watch the demonstration](7.%20Project%20Demonstration/Project%20Demonstration.mp4)** · [Read the project report](6.%20Project%20Documentation/Project%20Documentation.pdf) · [Review acceptance testing](5.%20Project%20Development%20Phase/UAT%20Report.pdf)

## Request lifecycle

```mermaid
flowchart LR
    A[Service Portal] --> B[Catalog request]
    B --> C[Approval]
    C -->|Approved| D[Network Support task]
    D --> E[Completion and closure]
```

The catalog form uses dynamic variables to collect request details. The workflow routes approvals and assigns fulfillment tasks. Notifications keep requesters informed, while reports give support teams a view of request status.

## Follow a requirement through the project

| Question | Evidence |
| --- | --- |
| What problem do employees face? | [Problem statement](1.%20Ideation_Phase/Define%20the%20Problem%20Statement.pdf) and [empathy map](1.%20Ideation_Phase/Empathy%20Map%20Canvas.pdf) |
| What should the system do? | [User stories and data flow](2.%20Requirement_Analysis/Data%20Flow%20Diagram%20and%20User%20Stories.pdf) |
| How do the components fit together? | [Solution architecture](3.Project%20Design%20Phase/Solution%20Architecture.pdf) |
| How was delivery organized? | [Project plan](4.Project%20Planning%20Phase/Project%20Planning.pdf) |
| How was the workflow evaluated? | [Performance testing](5.%20Project%20Development%20Phase/Performance%20Testing.pdf) and [UAT report](5.%20Project%20Development%20Phase/UAT%20Report.pdf) |

This repository contains project evidence and a recorded walkthrough. Recreating the workflow requires a ServiceNow instance. No importable update set is included.

**Jeelaga Ranjith Kumar** · B.Tech, Computer Science and Engineering (Data Science) · KKR & KSR Institute of Technology and Sciences
