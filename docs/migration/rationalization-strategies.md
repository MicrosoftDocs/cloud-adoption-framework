---
title: Migration strategies
description: Select cloud migration strategies for your workloads. Choose between retire, rehost, replatform, refactor, rearchitect, rebuild, or replace based on business goals and technical requirements.
author: stephen-sumner
ms.author: pnp
ms.date: 11/20/2026
ms.topic: concept-article
ai-usage: ai-assisted
---

# Migration strategies

*This article helps decision makers choose a migration strategy for each workload.*

A migration strategy describes what happens to a workload on its way to Azure. The choice affects cost and timeline. It also determines how much value the organization gains from the move. Strategy selection happens in two steps. Rationalization first decides whether each workload moves at all. Strategy selection then decides how each remaining workload moves. The strategy at this stage is a working choice. Assessment confirms it or changes it with detailed data.

## 1. Workload rationalization

*Which workloads don't need to move at all?* Rationalization decides the disposition of each workload before the organization invests in detailed assessment. Every workload that the organization retires or replaces at this stage removes assessment effort and migration effort.

You need to propose a disposition for each workload from its business context. Each workload owner confirms the disposition. You should record the disposition in the inventory.

| Disposition | When to choose it | Tradeoff | Example success measure |
|---|---|---|---|
| Retire | The workload has low business value or duplicates another system. | Retirement needs data archiving and owner sign-off. | All obsolete workloads retired before the first wave |
| Retain | Regulation or a hard technical constraint keeps the workload in place. A workload with no driver to move also fits. | The workload keeps its current costs and needs hybrid management. | Retained workloads managed from Azure |
| Replace | A software as a service (SaaS) product meets the business need with little customization. | The organization gives up control in exchange for lower operational effort. | CRM moved to SaaS with no custom code |
| Migrate | The workload has ongoing value and no known blocker in Azure. | The workload continues to strategy selection and assessment. | Not applicable |

### Retire (decommission)

*When does retirement make sense?* Retirement removes workloads that no longer justify investment. Obsolete systems and duplicate systems are the usual candidates. Low usage is another signal. The workload owner confirms that no other system depends on the workload. Data with retention obligations moves to an archive before shutdown.

**Business driver**: Remove redundant or low-value workloads. **When to choose**: The workload has limited current or future business value. Migration cost outweighs business benefit.

### Retain (keep as is)

*When does a workload stay where it is?* A retain strategy keeps workloads in their current environment. Stable workloads with no near-term driver to move fit this strategy. Regulation sometimes requires it too. Retained workloads can still benefit from Azure. Each retained workload gets a review date because constraints change over time. 

[Azure Arc](/azure/azure-arc/overview) extends Azure management to servers that stay on-premises. [Azure Local](/azure/azure-local/overview) offers a modern on-premises platform that connects to Azure. 

**Business driver**: Workload is stable with no change needed. **When to choose**: The workload is stable and meets business needs. No near-term driver favors a move. Migration offers low return on investment.

### Replace (use SaaS alternative)

*When should we replace with a SaaS product?* A replace strategy swaps a custom or packaged workload for a SaaS product. It removes custom development and ongoing maintenance. It fits when a SaaS product meets the business need with little customization. 
Data migration and user training are cost factors to be aware of. Process changes also take time.

**Business driver**: Simpler operations through SaaS or AI services. **When to choose**: A mature SaaS alternative exists. Internal developers add more value elsewhere. The solution needs little customization.

## 2. Strategy selection

*How should we migrate workloads?* Workloads that you want to migrate follow one of five strategies. The strategies range from the fastest move with the least change to a full rebuild. More change brings more cloud value. It also takes more time and more skills.

Large portfolios often benefit from a default strategy to keep decisions moving. Many organizations set one default and ask workload owners to justify exceptions. The program driver usually decides the default.

| Strategy | What changes | When to choose it | Tradeoff |
|---|---|---|---|
| Rehost | The hosting location only | The workload is stable and compatible with Azure. A deadline leaves little time for change. | The fastest and lowest-risk path, but existing problems and costs move with the workload |
| Replatform | The hosting platform, with small code changes | The team wants to reduce patching and infrastructure work without a rewrite. | Lower operational effort, but the team must test the workload on the new platform |
| Refactor | The code, with the same architecture | Technical debt drives high maintenance costs. | Lower long-term cost, but it needs developer time during migration |
| Rearchitect | The architecture and the code | The current design limits scale or delivery speed. | The most cloud value among migration strategies, but it takes the most time |
| Rebuild | The whole solution | The legacy system is obsolete and modernization isn't feasible. | Full use of Azure capabilities, but it carries the risk of a new development project |

The migration strategy is a preliminary decision based on the workload's business objectives and known characteristics. It establishes the intended degree of change but doesn't finalize the Azure services or target architecture. Migration assessment validates the strategy against detailed workload requirements and identifies suitable Azure targets.

### Rehost (like-for-like migration)

*When is a like-for-like move the right choice?* A rehost migration moves a workload to Azure with minimal changes. On-premises servers become Azure virtual machines. Platform services in another cloud move to the equivalent Azure platform service.

**Business driver**: Minimal business disruption with no near-term modernization  **When to choose**: The workload is stable. The workload is compatible with Azure. A fixed date limits time for change. The team has little Azure experience.

Rehosting builds operating experience with Azure. That experience helps teams before they take on modernization. Rehosting doesn't fix existing performance or reliability problems. A workload with known problems carries them into Azure, so replatform or refactor often fits it better. A workload with a planned modernization in the next year or two it’s often best to fund the modernization as part of the migration.

| Source environment | Azure target | Rehosting examples | Guidance |
|--------------| --- | ----------|--------------------------------|
| On-premises | Azure IaaS | On-premises servers → Azure Virtual Machines | [Technology decision guides](/azure/architecture/guide/technology-choices/compute-decision-tree) |
|Other cloud IaaS | Azure IaaS | AWS EC2 → Azure Virtual Machines<br><br>Google Cloud Compute Engine → Azure Virtual Machines | [AWS to Azure service mapping](/azure/architecture/aws-professional/#primary-topics) <br> [Google Cloud to Azure service mapping](/azure/architecture/gcp-professional/services) |
| Other cloud PaaS | Azure PaaS | AWS Beanstalk → Azure App Service<br><br>Google Cloud App Engine → Azure App Service | [AWS to Azure service mapping](/azure/architecture/aws-professional/#primary-topics) <br> [Google Cloud to Azure service mapping](/azure/architecture/gcp-professional/services) |

### Replatform (modernize hosting environment)

*When should we move to a workload or component to a managed cloud service?* Replatforming moves workloads to a modern hosting environment with minimal code changes. This strategy is important when you want to reduce infrastructure management, improve scalability, and simplify operations without a full application rewrite.

**Business driver**: Less maintenance through PaaS with minimal code changes. **When to choose**: The workload gains simpler reliability and disaster recovery. The move reduces operating system and licensing overhead. The team can repackage the application with moderate effort.

Choose workloads where PaaS options reduce operational overhead, improve reliability, or simplify disaster recovery. You might need minimal code refactoring to take advantage of PaaS services.

| Source environment | Azure target | Replatforming examples | Guidance |
|---------------|--------------|--------------------------| ---------|
| On-premises | Azure PaaS | VMs → Azure App Service<br><br>SQL Server on a VM → Azure SQL Database | [Database migration guides](/data-migration/) |
| Other cloud IaaS | Azure PaaS | AWS EC2 → Azure App Service<br><br>MySQL on AWS EC2 → Azure SQL Database | [Other cloud to Azure migration](/azure/migration/migrate-to-azure) <br> [Database migration guides](/data-migration/) |
| Azure IaaS | Azure PaaS | Azure Virtual Machines → Azure App Service<br><br>SQL Server on Azure Virtual Machines → Azure SQL Database | [Database migration guides](/data-migration/) |

### Refactor (modernize code)

*When does the code itself need to change?* Refactoring improves the internal structure of code without adding features. Migration gives teams a natural moment to address technical debt. This strategy fits when maintenance costs are high and developers are available. Azure SDKs can also improve observability as part of the same effort.

**Business driver**: Lower technical debt or code optimized for the cloud. **When to choose**: The workload has high maintenance costs. The codebase contains significant technical debt. Azure services can improve performance or observability.

### Rearchitect (modernize architecture and code)

*When should we change the architecture?* Rearchitecting changes how workload components fit together. A monolithic application might split into services that scale independently. Workload teams make these architecture decisions with the [Azure Well-Architected Framework](/azure/well-architected/). The decision maker confirms that the business value justifies the extra time.

**Business driver**: Cloud-native capabilities through architecture change. **When to choose**: Scaling needs vary by component. The current design blocks new features. The architecture must support future innovation.

### Rebuild (build cloud-native)

*When should we rebuild cloud-native?* A rebuild creates a new cloud-native solution in place of the old one. Teams reimagine the solution with Azure capabilities such as PaaS services or AI. Some infrastructure services follow this path by default. Domain controllers are a common example. Teams deploy new domain controllers in Azure instead of migrating the existing servers.

**Business driver**: A new cloud-native solution. **When to choose**: The legacy system is too outdated to modernize. The business needs faster innovation. Operating costs in the current environment are too high.

## Next step

The proposed migration strategies provide the starting point for assessing workload feasibility. Migration assessment validates these strategies against workload requirements and identifies suitable Azure targets.

> [!div class="nextstepaction"]
> [Migration assessment](./business-case-assessment.md)