# Deployment Communication Protocol – Sequence Diagram

```mermaid
sequenceDiagram

    participant DevLead
    participant Dev
    participant DeliveryLead
    participant QA
    participant QALead
    participant DeploymentChannel

    DevLead->>Dev: Release Sync Ceremony (after standup)
    DeliveryLead->>DeliveryLead: Create Deployment channel
    DevLead->>DeploymentChannel: Communicate included cards & sign-off deadline 

    QA->>QA: Card Validation

    alt QA found bug before deployment
        QA->>DeploymentChannel: Report Bug 
        
        alt Hotfix 
            DevLead->>DeploymentChannel: Hotfix development initiated
            Dev->>Dev: Fix Bug
            Dev->>DeploymentChannel: Hotfix ready to QA
            QA->>QA: Validate Hotfix
            QA->>DeploymentChannel: Bug resolved confirmation
        else Rollback / Out of Scope
            DevLead->>DeploymentChannel: Card Out of Scope
        end 
    end

    QALead->>DeploymentChannel: QA full approval
    DevLead->>DeploymentChannel: Deployment Start 
    DevLead->>DeploymentChannel: Deployment Complete 

    QA->>QA: Smoke Testing
    QA->>QA: Full Validation 
    QALead->>DeploymentChannel: QA Full Validation Complete

    Dev->>Dev: Post-Deployment Monitoring 
    DeliveryLead->>DeliveryLead: Close Release in Jira
```