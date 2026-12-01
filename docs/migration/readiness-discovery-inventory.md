---
title: Migration readiness and discovery
description: Discover how to create a comprehensive workload inventory and prioritize assets for cloud migration. Learn to use Azure Migrate and other tools to assess your infrastructure, applications, and business requirements for successful Azure adoption.
author: stephen-sumner
ms.author: pnp
ms.date: 11/20/2026
ms.topic: concept-article
ai-usage: ai-assisted
---

# Migration readiness and discovery

*This article helps decision makers establish the organizational foundations for migration and identify the workloads that need migration decisions.*

Migration planning works best when a few foundations already exist. The cloud strategy explains why the organization moves to Azure. Clear scope and ownership keep decisions moving. A team with the right skills turns the plan into results. This article covers these readiness decisions in order.

## 1. Prerequisites

*What needs to be in place before migration planning starts?* Migration readiness establishes the conditions for successful migration planning. The organization needs to define its objectives and scope, prepare its Azure environment, and establish the capabilities needed to deliver the migration.

- **Migration drivers**: *Why are we migrating to Azure?* Migration drivers establish the business objectives and deadlines. Common drivers include datacenter exits and infrastructure modernization. Organizations might also migrate to reduce costs or enable new capabilities, such as AI. Each driver should have a measurable outcome, such as a datacenter exit date or a target cost reduction. Fixed deadlines influence which migration strategies are practical and how much modernization can occur before migration.

- **Migration scope**: *Which parts of our environment should the migration include?* Migration scope establishes the boundaries of the program. A datacenter exit might cover an entire facility. A selective migration might cover a business unit or technology portfolio. The scope should identify included environments and explicit exclusions. Workload rationalization later can refine which workloads ultimately migrate. Contract expirations and regulatory restrictions can affect migration decisions. Known constraints should be recorded early so they inform strategy selection and assessment.

- **Technical foundations**: *What Azure capabilities must be ready for migration?* An Azure landing zone  provides a governed environment for migrating workloads. The organization should establish its governance, security, and management processes before workloads arrive.

## 2. Roles and responsibilities

*Who is responsible for migration decisions and delivery?* Migration requires clear accountability across business and technical teams. Organizations should assign responsibilities based on their internal capabilities and available capacity. External partners can supplement internal teams, but the organization should retain accountability for migration outcomes.

- **Migration leads:** Owns the overall migration scope and priorities. Migration leadership coordinates delivery across teams and manages progress against business objectives.

- **Workload owners:** Own decisions about their workloads. Business owners validate requirements and approve business impacts. Technical owners provide application knowledge and support migration planning.

- **Platform teams:** Prepare the Azure environment to support migrated workloads with governance and shared platform resources.

- **Migration delivery teams:** Plan and execute migrations. These teams can include internal staff or external partners. Large migrations might create an internal migration factory to execute repeatable migration waves.

- **Operations teams:** Prepare to support migrated workloads. They establish operational readiness and coordinate the transition to ongoing support.

## 3. Skills

*What skills are needed to support migration?*  The organization should identify skill gaps based on the expected migration strategies. Common areas include Azure networking and migration tooling. [Microsoft Learn](/training/browse)

Microsoft and its partners can provide expertise when internal skills or capacity are insufficient. External assistance should include knowledge transfer when the organization needs long-term operational independence. See [Microsoft or a Microsoft partner](https://azure.microsoft.com/solutions/frontier-accelerate).

## 4. Workload discovery

*What workloads do we have within the migration scope?* Discovery establishes an inventory of workloads and their business context. The inventory should provide enough information to support rationalization and preliminary migration strategy selection. Detailed technical assessment occurs later.

### 4.1 Workload inventory

*What should we know about each workload?* The inventory should identify workloads rather than just individual servers. Workload owners should validate the inventory and identify missing components. The inventory should establish the following information for each workload:

- **Workload components:** Major infrastructure and application components.
- **Ownership:** Business and technical owners.
- **Business value:** Business purpose and future relevance.
- **Business criticality:** Criticality classification.
- **Data classification:** Sensitive data and compliance obligations.
- **Constraints:** Known deadlines and migration restrictions.
- **Dependencies:** Known connections to other workloads or shared services.

### 4.2 Discovery tooling

*How should we discover workloads and their components?* Automated discovery tools help identify infrastructure and reduce gaps in manual inventories. Tool selection depends on the source environment. Automated discovery might not identify every workload or business dependency. Workload owners should validate the results. The inventory should remain current as strategy selection and assessment refine the findings.

| Source environment | Discovery option | Consideration |
|---|---|---|
| On-premises servers and databases | [Azure Migrate appliance](/azure/migrate/migrate-appliance) | Azure Migrate finds servers and databases at no extra cost. |
| Virtual machines in AWS or Google Cloud | [Azure Migrate](/azure/migrate/tutorial-discover-physical) | Azure Migrate treats cloud virtual machines as physical servers. |
| Platform services in AWS or Google Cloud | Provider tools such as AWS Resource Explorer or Google Cloud Asset Inventory | Azure Migrate doesn't discover platform services. |
| Environments that block discovery agents | [Azure Migrate import template](https://go.microsoft.com/fwlink/?linkid=2109031) | Manual entry fills the gap, but workload owners need to validate it. |

## Next steps

The completed readiness decisions and workload inventory provide the foundation for determining which workloads should migrate and selecting their proposed migration strategies.

> [!div class="nextstepaction"]
> [Migration rationalization and strategies](./rationalization-strategies.md)