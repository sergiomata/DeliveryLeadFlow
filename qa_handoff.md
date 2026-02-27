```mermaid
sequenceDiagram
    Product->>Product: Define Product Requirements
    DeliveryLead->>Product: Create KickOff
    DevLead->>Dev: Create and assign subtasks
    DevLead->>DevLead: Create a Testable Requirements Document
    Dev->>Dev: Implement Feature
    Dev->>DevLead: Request Code Review
    DevLead-->>Dev: Approve / Request Fix

    Dev->>Dev: Deploy to QA Environment
    Dev->>Dev: Update Testable Requirements Document

    Dev->>QA: Move Ticket to "Ready for QA"
    Dev->>QA: Kickoff post implementation
    QA->>QA: QA Validation
    Dev->>Dev: Update test cases in Testable Requirements Document

    alt Issue Found
        QA->>Dev: Create Bug
        Dev->>Dev: Fix Bug
        DevLead->>Dev: Validate bug
        Dev->>QA: Re-submit
    else QA Passed
        QA->>QALead: Bug Validation
        QALead->>DeliveryLead: Inform Bug solved
    end
    DeliveryLead->>DevManager: Release Sync
    DeliveryLead->>QAManager: Release Sync

    DevManager-->>DeliveryLead: Dev Status Confirmation
    QAManager-->>DeliveryLead: QA Feature approval
```