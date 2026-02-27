# QA Handoff – Sequence Diagram

```mermaid
sequenceDiagram

    participant Product
    participant DeliveryLead
    participant DevLead
    participant Dev
    participant QA
    participant QALead
    participant DevManager
    participant QAManager

    Product->>Product: Define Product Requirements
    DeliveryLead->>Product: Create KickOff

    DevLead->>Dev: Create and assign subtasks
    DevLead->>DevLead: Create Testable Requirements Document (TRD)

    Dev->>Dev: Implement Feature
    Dev->>DevLead: Request Code Review
    DevLead-->>Dev: Approve / Request Fix

    Dev->>Dev: Deploy to QA Environment
    Dev->>Dev: Update TRD

    Dev->>QA: Move Ticket to "Ready for QA"
    Dev->>QA: Kickoff Post-Implementation

    QA->>QA: QA Validation
    Dev->>Dev: Update Test Cases in TRD

    alt Issue Found
        QA->>Dev: Create Bug
        Dev->>Dev: Fix Bug
        DevLead->>Dev: Validate Bug
        Dev->>QA: Re-submit
    else QA Passed
        QA->>QALead: Validate Resolution
        QALead->>DeliveryLead: Inform Feature Approved
    end

    DeliveryLead->>DevManager: Release Sync
    DeliveryLead->>QAManager: Release Sync
```