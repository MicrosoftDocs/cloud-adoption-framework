---
title: Migration preparation
description: Comprehensive guidance for validating, securing, and automating workloads before migrating to Azure, including steps to resolve compatibility issues, test performance, and create reusable infrastructure for reliable cloud adoption and operational maturity.
author: stephen-sumner
ms.author: pnp
ms.date: 11/20/2026
ms.topic: concept-article
ai-usage: ai-assisted
---

# Migration preparation

*This article helps decision makers ensure workloads are ready for migration to Azure.*

Migration preparation turns the approved roadmap into tested migration procedures. Workload teams resolve compatibility issues and prepare the Azure environment. They then validate workload functionality and establish repeatable deployment and recovery procedures. These activities reduce migration risk before production cutover.

## 1. Compatibility remediation

*What changes must be completed before migration?* The migration assessment identifies compatibility issues and required changes. Workload teams should resolve issues that prevent the workload from operating on its approved Azure target.

- **Required changes**: Compatibility issues might involve unsupported software or application dependencies. Workload teams should distinguish changes required for migration from optional modernization. Changes that don't affect migration readiness can remain outside the migration scope.

- **Remediation approach**: Some changes can occur in the source environment. Others are better completed in Azure. The approach should minimize business disruption and avoid unnecessary changes to production systems.

- **Vendor dependencies**: Unsupported software might require vendor upgrades or alternative Azure services. Unresolved compatibility blockers should prevent the affected workload from proceeding to cutover.

## 2. Azure environment preparation

*What must be ready in Azure before workload migration?* The approved target architecture defines the Azure resources and platform capabilities needed to support the workload. Workload teams should prepare an environment that represents the intended production configuration. The prepared environment provides the foundation for workload validation.

- **Workload landing zone**: The workload needs an appropriate Azure subscription with the required governance and security controls. The existing Azure landing zone should provide the shared platform capabilities identified during assessment.

- **Workload resources**: Workload teams should deploy the resources needed to validate the proposed architecture. The environment should include the relevant workload components and their dependencies.

- **Platform integration**: Required connectivity and shared services should be available before testing. For example, missing network connectivity or identity dependencies can prevent otherwise compatible workloads from operating.

## 3. Workload validation

*Does the workload meet its requirements in Azure?* Workload teams should validate the proposed architecture against the requirements established during assessment. Testing should cover the business functions and technical characteristics needed for successful migration.

| Validation area         | What to confirm                                                                   |
| ----------------------- | --------------------------------------------------------------------------------- |
| Connectivity            | Workload components can communicate with required internal and external services. |
| Identity and access     | Users and services can authenticate and access required resources.                |
| Functionality           | Critical business processes and integrations operate correctly.                   |
| Performance             | The workload meets established performance and capacity requirements.             |
| Security and compliance | The environment satisfies applicable organizational requirements.                 |
| Recovery                | Backup and recovery capabilities meet the workload's recovery objectives.         |

- **Test coverage**: Validation should reflect realistic operating conditions, including peak demand where relevant. Workload teams should compare results with the requirements and baseline established during assessment.

- **Business acceptance**: Critical business functions should receive appropriate acceptance testing. Technical success alone doesn't establish that the workload meets business expectations.

- **Unresolved issues**: Your teams need to resolve issues that prevent the workload from meeting mandatory requirements before cutover. Lower-risk issues might be deferred when their impact and remediation plans are accepted.

## 4. Deployment and recovery procedures

*Can the workload migrate consistently and recover if cutover fails?* Workload teams should develop and validate the procedures needed to execute the approved migration approach. These procedures should meet the downtime and recovery requirements established in the roadmap.

- **Deployment automation**: Infrastructure as code helps reproduce tested configurations in production. Workload teams should use automation appropriate to their architecture and organizational standards.

- **Migration procedures**: Each workload needs documented procedures for transferring data and transitioning operations to Azure. These procedures should reflect the approved downtime method and data transfer approach.

- **Recovery procedures**: Workload teams should develop recovery procedures that satisfy the rollback criteria and fallback requirements established in the roadmap. The procedures should address data consistency and any limitations on returning to the source environment.

- **Procedure validation**: Migration rehearsals should validate the deployment and recovery procedures before production cutover. Critical workloads and complex migrations might require more extensive testing.

## 5. Migration readiness

*Is the workload ready to proceed to migration execution?* Preparation concludes with a readiness review against the approved roadmap and workload requirements.

| Readiness criterion   | Required evidence                                                      |
| --------------------- | ---------------------------------------------------------------------- |
| Compatibility         | Required changes are complete, and no unresolved blockers remain.      |
| Azure environment     | Required resources and platform dependencies are available.            |
| Workload validation   | Technical testing and business acceptance meet agreed criteria.        |
| Migration procedures  | Deployment and data transfer procedures are validated.           |
| Recovery              | Rollback procedures are documented and tested as appropriate.          |
| Operational readiness | Monitoring and support arrangements are ready for migration execution. |

Workloads that meet the criteria can proceed to execution. Workloads with unresolved blockers should remain in preparation until the issues are addressed.
Significant changes to migration effort or expected downtime might require adjustments to the roadmap. 

Material cost changes should also trigger a review of the approved business case.
Readiness approval confirms that the workload is prepared for migration. The final cutover decision occurs during execution after the production environment and migration window receive their final checks.

## Next step

The completed readiness checks confirm that workloads in the upcoming wave are prepared for migration. Migration execution follows the validated procedures to move workloads to Azure and confirm successful cutover.

> [!div class="nextstepaction"]
> [Migration execution](execution-cutover.md)