---
title: Migration assessment
description: Learn how to conduct thorough workload assessments to gather architecture, requirements, and cloud readiness information for successful Azure migration.
author: stephen-sumner
ms.author: pnp
ms.date: 11/20/2026
ms.topic: concept-article
ai-usage: ai-assisted
---

# Migration assessment

*This article helps decision makers validate migration feasibility and costs before approving migration to Azure.*

Organizations need to validate the feasibility and value of their proposed migrations before committing to delivery. Incomplete assessments can lead to unexpected costs and technical problems that delay migration. This article explains how to evaluate workloads, confirm migration strategies, select Azure targets, and approve migrations based on validated evidence.

**Outcome**: An approved set of workloads with confirmed migration strategies and proposed Azure targets. Each approved migration has a validated business case and documented requirements that support migration roadmap planning.

## 1. Business case

*How should we determine whether the potential benefits justify further workload assessment?* A migration business case compares the expected benefits and costs of moving workloads to Azure against retaining the current environment. The initial business case establishes whether the proposed migration offers enough value to justify detailed assessment. It should reflect the business drivers established during migration readiness.

A three-to-five-year cost comparison is a useful starting point. The estimate should account for:

- **Current environment:** Existing operating costs and anticipated investments, such as hardware refreshes.
- **Azure environment:** Expected workload costs and shared platform expenses.
- **Migration investment:** Migration labor and tooling costs.
- **Transition costs:** Temporary expenses, including operating both environments during migration.
- **Business benefits**: Expected improvements that support migration objectives, such as meeting a datacenter exit deadline or reducing operational risk.

Cost savings aren't always the primary justification. A migration might increase operating costs but still be necessary to meet business or regulatory requirements.

[Azure Migrate](/azure/migrate/concepts-business-case-calculation) can generate an initial cost comparison from discovery data. Finance teams should validate the assumptions and account for costs that automated tools might not capture. Estimates should also reflect applicable Azure pricing benefits.

The initial business case determines whether further assessment is worthwhile. The organization should refine it after validating workload feasibility and proposed Azure targets.

## 2. Workload assessment

*How should we assess how feasible it is to migrate the workload to Azure?* Workload assessment evaluates whether workloads can migrate to Azure and identifies the changes required. Workload teams should assess each proposed migration approach against its business requirements and the strategy selected during rationalization. The depth of assessment should reflect workload criticality and migration complexity.

### 2.1 Assessment coverage

*What should we assess to determine whether our workloads can migrate?* Assessment coverage defines the technical and operational requirements that must be understood before confirming a migration strategy. Workload teams should use measured requirements rather than automatically reproducing existing infrastructure configurations in Azure.
The assessment should establish the following information:


| Assessment area | Required findings |
|---|---|
| **Components and dependencies** | Workload boundaries and dependencies that affect migration feasibility or sequencing. |
| **Performance and capacity** | Representative utilization measurements, peak demand, and anticipated growth. |
| **Infrastructure and software** | Compatibility of operating systems and application dependencies with Azure. |
| **Security and compliance** | Identity requirements and applicable security policies, including data residency obligations. |
| **Availability and recovery** | Required availability levels and recovery objectives. |
| **Connectivity** | Network requirements and integrations that must remain operational. |
| **Migration constraints** | Acceptable downtime and restrictions that affect migration execution. |

The assessment should distinguish changes required for migration from optional modernization. Teams should document technical blockers and the remediation needed to address them.

### 2.2 Assessment tooling

*Which tools should we use to assess our workloads?* Assessment tools help collect technical evidence and identify potential migration issues. The appropriate tools depend on the source environment and the type of workload. Automated findings should be validated against workload requirements and application knowledge.

| Assessment area | Tool options |
|---|---|
| On-premises servers and databases | [Azure Migrate](/azure/migrate/tutorial-discover-physical) or [Dr Migrate](https://marketplace.microsoft.com/marketplace/consulting-services/lab3solutions.drmigrate-standard-cons-deployment) |
| Virtual machines in AWS or Google Cloud | [Azure Migrate](/azure/migrate/tutorial-assess-physical) |
| Platform services in AWS | [AWS to Azure migration guidance](/azure/migration/migrate-from-aws) and [Cloudockit](https://marketplace.microsoft.com/product/aad.azuredockit?tab=Overview) |
| Platform services in Google Cloud | [Google Cloud to Azure migration guidance](/azure/migration/migrate-from-google-cloud) and [Cloudockit](https://marketplace.microsoft.com/product/aad.azuredockit?tab=Overview) |
| Application code in .NET or Java | [GitHub Copilot app modernization](/dotnet/core/porting/github-copilot-app-modernization/overview) |
| Application code in other languages | Partner tools such as [CAST Highlight](https://appsource.microsoft.com/product/web-apps/cast.cast_highlight?tab=Overview) or [CloudPilot](https://appsource.microsoft.com/product/web-apps/cloudatlasinc.36d534d9-ab47-4cd8-93d3-2be7df682782) |
|Databases | [Azure database migration guidance](/data-migration/) |

### 2.3 Migration strategy validation

How should we use assessment findings to confirm our migration strategies?
Migration strategy validation determines whether the approach selected during rationalization remains appropriate. Workload teams should compare assessment findings against the proposed strategy and identify any changes needed to make migration feasible.

The assessment should produce one of three outcomes:

| Approach | When it fits |
|---|---|
| **Retain the proposed strategy** | The workload can migrate as planned with acceptable effort and risk. |
| **Change the migration strategy** | Compatibility constraints or required changes make another approach more practical. |
| **Defer the workload** | Unresolved dependencies or technical constraints prevent migration within the planned timeframe. |

The confirmed strategy establishes how the workload should move to Azure. The next decision identifies the Azure services that can support that approach.

## 3. Azure architecture

*How should we select the Azure services that best meet our workload requirements?* An Azure target identifies the services and proposed architecture that will host a migrated workload. Workload teams should select targets based on validated requirements and the confirmed migration strategy. The proposed target should also align with organizational standards.

The proposed architecture should identify the intended Azure services and major dependencies. It needs enough detail to validate feasibility and estimate costs. Detailed configurations can be finalized during migration preparation.

The [Azure Well-Architected Framework](/azure/well-architected/) and [Azure technology decision guides](/azure/architecture/guide/technology-choices/technology-choices-overview) can support architecture decisions.

## 4. Migration approval

*How should we decide whether to approve our proposed migrations?* Migration approval determines which assessed workloads have sufficient business justification and technical feasibility to proceed to roadmap planning. Decision makers should update the initial business case using the confirmed migration strategies and proposed Azure targets.

Decision makers should review the following evidence before approving migration:

- **Business value:** Expected benefits remain aligned with organizational objectives.
- **Financial justification:** Updated costs and investment requirements support the business case.
- **Technical feasibility:** Proposed Azure targets meet workload requirements.
- **Migration readiness:** Required changes and dependencies are understood.
- **Risk acceptance:** Remaining risks have documented mitigation plans and accountable owners.

Decision makers should use this evidence to determine the appropriate outcome:

| Decision | When it fits |
|---|---|
| **Approve** | Expected benefits justify the investment, and remaining risks are acceptable. |
| **Revise** | Migration remains worthwhile, but the scope or strategy requires adjustment. |
| **Do not proceed** | Expected benefits don't justify the investment or critical constraints remain unresolved. |

Approval establishes the workloads authorized for migration planning and the investment assumptions that the roadmap must follow. Material changes to those assumptions should trigger another review. Approval doesn't authorize an individual cutover. Migration preparation must establish readiness before execution.

## Next step

Migration assessment establishes which workloads can proceed and identifies their migration requirements. The migration roadmap uses these findings to sequence workloads into waves and plan their migration.

> [!div class="nextstepaction"]
> [Migration roadmap](./roadmap-waves.md)