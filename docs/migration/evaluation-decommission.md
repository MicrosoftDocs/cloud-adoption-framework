---
title: Migration evaluation and decommissioning
description: Comprehensive guide for post-migration workload optimization in Azure, covering performance fine-tuning, cost management, monitoring validation, backup verification, user feedback collection, operations team readiness, hybrid dependency management, and architecture reviews to ensure efficient, secure, and cost-effective cloud operations.
author: stephen-sumner
ms.author: pnp
ms.date: 11/20/2026
ms.topic: concept-article
ai-usage: ai-assisted
---

 # Migration evaluation and decommissioning

*This article helps decision makers evaluate migration outcomes, decommission source resources, and apply lessons learned to subsequent migration waves.*

Each migration wave concludes with an evaluation of its results and decommissioning of source resources that are no longer needed. The evaluation confirms that workloads meet their requirements and identifies improvements for subsequent waves. Decommissioning removes unnecessary source resources without disrupting remaining workloads. These activities repeat until the organization completes its migration roadmap.

## 1. Migration evaluation

*How should we evaluate migration outcomes?* You need to evaluate each wave after its workloads stabilize in Azure. The evaluation should confirm that workloads operate as expected and determine whether the wave achieved its intended business outcomes.

- **Required corrections**: Create resolution plans for issues that prevent workloads from meeting approved requirements. Workload teams must resolve critical issues before you consider the migration done. Transition lower-risk issues to normal operations when their impact and resolution plans are accepted.

- **Business outcomes**: The organization should compare actual results with the objectives established during migration planning. These might include meeting a datacenter exit deadline or reducing infrastructure costs. Significant differences should inform subsequent migration waves.

- **Operating costs**: You need to compare actual Azure spending with the estimates in the approved business case. Account for workload demand and shared platform expenses. The comparison should account for workload demand and shared platform expenses. [Cost Management](/azure/cost-management-billing/costs/overview-cost-management) can help identify unexpected costs.

- **Workload performance**: Workload teams should confirm that workloads continue to meet the performance and availability requirements established during assessment. Production measurements can reveal problems that weren't apparent during migration testing.

- **Security and compliance**: Workload teams should confirm that workloads meet organizational security requirements and applicable compliance obligations. [Microsoft Defender for Cloud](/azure/defender-for-cloud/review-security-recommendations) can help identify security issues that require attention.

- **Management capabilities**: Monitoring and recovery capabilities should function as expected under production conditions. Workload teams should confirm that operational procedures remain effective and that ongoing support arrangements meet workload requirements.

- **Optimization opportunities**: The evaluation might identify opportunities to reduce costs or improve workload efficiency. [Azure Advisor](/azure/advisor/advisor-overview) can help identify these opportunities. Optional improvements and modernization should become part of ongoing workload planning rather than extending the migration.

- **Lessons learned**: The organization should identify improvements to migration procedures and estimates based on actual results. For example, unexpected transfer times might require larger migration windows in subsequent waves. Significant findings should inform updates to the migration roadmap.

## 2. Migration decommissioning

*When should you decommission source environments?* Decommission source resources after the migrated workloads meet their acceptance criteria and no longer require the source environment for recovery. Decommission progressively as migration waves complete.

| Decommissioning criterion    | What to confirm                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------- |
| **Migration acceptance**     | The migrated workloads meet their approved requirements.                                          |
| **Fallback requirements**    | The approved fallback period has ended, and source resources are no longer required for recovery. |
| **Remaining dependencies**   | No active workloads or shared services depend on the resources scheduled for removal.             |
| **Data preservation**        | Required historical data is preserved according to retention obligations.                   |
| **Resource reclamation**     | Unnecessary infrastructure can be removed. Software licenses and contracts can be adjusted.       |
| **Documentation**            | Operational records and asset inventories can be updated to reflect the remaining environment.    |
| **Decommissioning approval** | Workload owners approve the removal of their source resources.                              |

- **Decommissioning approach**: You should only remove the source environment after the required checks are complete. Shared infrastructure might need to remain available for other workloads. Historical data with retention obligations should remain accessible through an approved archive or another compliant location.

- **Cost realization**: Decommissioning should eliminate unnecessary source expenses. The organization should track realized savings against the original business case. You need to document any remaining costs, such as contractual commitments.

- **Closure decision**: Migration can close when the required conditions are satisfied and no critical migration-related issues remain unresolved. Any remaining work should have clear ownership and an accepted plan.

## Next step

For workload migration scenarios, see: 

> [!div class="nextstepaction"]
> [Azure Migration and Modernization hub](/azure/migration/)
