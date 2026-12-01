---
title: Migration execution
description: Execute migration to cloud with structured guidance for both offline and online migration approaches, including stakeholder communication, environment preparation, data migration execution, validation, and post-migration support.
author: stephen-sumner
ms.author: pnp
ms.date: 11/20/2026
ms.topic: concept-article
ai-usage: ai-assisted
---

# Migration execution

*This article helps decision makers oversee migration execution and confirm that workloads transition successfully to Azure.*

Migration execution follows the procedures validated during preparation. Each workload moves to Azure using its approved migration approach. The organization must control business disruption and confirm that the workload operates successfully before closing the migration.

## 1. Cutover readiness

*What should we confirm before migration begins?* The preparation phase establishes workload readiness. Before execution, the organization should confirm that the approved conditions remain valid. You shouldn't execute the migration when critical readiness requirements remain unmet.

- **Migration window**: The schedule should reflect approved downtime limits and business constraints. Affected stakeholders need advance notice of expected service disruptions.

- **Support availability**: The migration window needs sufficient technical coverage and clear escalation paths. You need to establish the decision authority for continuing with the cutover or initiating the recovery process.

- **Production environment**: Required Azure resources and platform dependencies must be operational. You should review any changes to the workload for potential migration risks.

- **Change controls**: You should restrict changes that could disrupt migration or compromise data consistency. You need to have an approved process for any emergency changes.

## 2. Migration steps

*How should we migrate workloads to Azure?* The approved downtime requirements determine how each workload transitions to Azure. Execution should follow the procedures validated during preparation. Both approaches require monitoring against the approved migration window. Delays or failures that threaten the agreed downtime limits should trigger a cutover or recovery decision.

### 2.1 Migration with planned downtime

*What's the typical sequence for a migration with planned downtime?* A migration with planned downtime stops workload operations during the transition. This approach simplifies data consistency but requires enough time to complete migration and validation within the approved outage window.

1.	**Stop source operations**: Stop workload activity and complete outstanding transactions to prevent data changes during migration.

2.	**Transfer data**: Move the required workload data to Azure using the approved migration tools. Common options include Azure Migrate for supported server migrations and AzCopy for file or object data transfers. Database migrations can use supported database migration services or native tools.

3.	**Validate data**: Confirm that the transferred data meets the required completeness and consistency criteria. Teams commonly use checksums or hash comparisons to verify data integrity. Row counts and metadata comparisons provide additional validation.

4.	**Verify the Azure workload**: Activate the workload and verify that its required components and integrations operate correctly.

5.	**Execute cutover**: Transition production traffic to Azure after the required checks succeed. Teams might update DNS records or load balancer configurations to redirect traffic. Connectivity checks should confirm that traffic reaches the Azure workload.

6.	**Validate cutover**: Confirm that critical business functions operate correctly before restoring normal user access. Critical failures should trigger the approved recovery procedures.

### 2.2 Migration with near-zero downtime

*What's the typical sequence for a near-zero downtime migration?* A near-zero downtime migration keeps the source workload available during most of the transition. It requires ongoing synchronization to minimize the final service interruption.

1. **Transfer data**: Copy workload data to Azure without interrupting source operations. The transfer typically involves several activities:
    
    - **Initial synchronization**: Establish replication or another supported synchronization method. Database migrations often use native replication capabilities. Initial synchronization should complete successfully.
    
    - **Ongoing synchronization**: Replicate subsequent changes and monitor synchronization health. Excessive replication lag can increase cutover time and risk.
    
    - **File transfer**: Copy unstructured data to Azure using appropriate [Tools](/azure/storage/solution-integration/validated-partners/data-management/migration-tools-comparison). Subsequent synchronization captures changes after the initial transfer.
    
    - **Final synchronization**: Some workloads require a brief pause in write operations or read-only mode. Others support continuous writes through their migration technology. The final synchronization must meet the approved data consistency requirements.

2. **Validate data**: Confirm that the Azure target meets the required completeness and consistency criteria. Teams commonly use checksums or hash comparisons to verify data integrity.Row counts and metadata comparisons provide additional validation. Replication status should confirm that the target has received the required source changes.

3. **Verify the Azure workload**: Confirm that the Azure workload is ready to accept production traffic. Required components and integrations must operate correctly.

4. **Execute cutover**: Transition production traffic to Azure after the required checks succeed. Teams might update DNS records or load balancer configurations to redirect traffic. Connectivity checks should confirm that traffic reaches the Azure workload.

5. **Validate cutover**: Confirm that critical business functions operate correctly and that data remains consistent. Critical failures should trigger the approved recovery procedures.

## 3. Migration validation

*How should we determine migration success?* A completed cutover doesn't establish migration success. The workload must meet the acceptance criteria you established during preparation. Critical failures should prevent migration acceptance. Lower-risk issues can remain open when their impact and resolution plans are approved. Migration acceptance confirms that the workload operates successfully in Azure.

| Validation area        | What to confirm                                                 |
| ---------------------- | --------------------------------------------------------------- |
| Business functionality | Critical business processes and integrations operate correctly. |
| Data integrity         | Migrated data meets completeness and consistency requirements.  |
| Performance            | The workload meets its established performance requirements.    |
| Security and access    | Required controls are active and authorized access works.       |
| Operational health     | Monitoring and recovery capabilities operate correctly.         |

## 4. Stabilization and handoff

*When should the workload transition to normal operations?* After cutover, the workload needs a stabilization period to confirm reliable operation under production demand.

- **Enhanced support**: Additional monitoring and support should continue until the workload demonstrates stable operation. The duration should reflect workload criticality and outstanding risks.

- **Operational handoff**: Operational records and support procedures must reflect the Azure environment. Outstanding issues need accepted resolution plans.

- **Source environment**: The source environment should remain available for the approved fallback period when recovery requirements depend on it. Decommissioning requires confirmation that retention obligations and remaining dependencies have been addressed.

- **Migration closure**: The workload can transition to normal operations when it meets its acceptance criteria and no critical migration-related issues remain unresolved.

## Next step

Successful migration establishes the workload in Azure. Post-migration evaluation identifies opportunities to improve performance and reduce operating costs.

> [!div class="nextstepaction"]
> [Evaluation and decommissioning](./evaluation-decommission.md)