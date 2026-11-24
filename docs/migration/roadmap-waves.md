---
title: Migration roadmap
description: Learn how to create migration plans that define workload sequencing, data transfer paths, and rollback strategies for successful Azure cloud migrations.
author: stephen-sumner
ms.author: pnp
ms.date: 11/20/2026
ms.topic: concept-article
ai-usage: ai-assisted
---

 # Migration roadmap

*This article helps decision makers organize approved workloads into migration waves and establish a realistic migration schedule.*

The migration roadmap turns assessment findings into an executable plan. It groups dependent workloads, prioritizes migration waves, and establishes the requirements for moving each wave to Azure. The roadmap should reflect business deadlines and available delivery capacity.

## 1. Migration groups

*How should we migrate workloads with dependencies on each other?* Migration groups identify workloads and components that must migrate together to maintain business operations. Your dependency map from the workload assessment provides the starting point. The confirmed groups become the building blocks for migration waves.

- **Grouping decisions**: Workload teams should confirm which components must move together and which dependencies can remain connected during migration. Supporting resources, such as DNS and shared services, must also be accounted for.

- **Migration constraints**: Each group should identify dependencies or restrictions that affect when it can migrate. Uncertain dependencies might require further validation before groups are separated.

## 2. Migration waves

*How should we prioritize and sequence migration?* Migration waves group dependency groups into manageable delivery periods. The initial sequence should reflect business deadlines and expected value, balanced against migration complexity.

- **Migration priority**: Fixed business deadlines take precedence. Otherwise, high-value workloads with lower migration effort are good early candidates, such as lower-risk and representative workloads. High-value workloads, such as critical workloads, with higher complexity should generally follow successful earlier migrations unless business deadlines require otherwise.. Low-value workloads with high migration effort warrant reconsideration.

- **Wave capacity**: The number of dependency groups in each wave should reflect available delivery capacity and complexity. Early waves should remain manageable. Later waves can grow as the process becomes more predictable.

## 3. Downtime

*How should we treat downtime?* The acceptable downtime determines the migration approach and influences cost and complexity. Workload owners should confirm downtime requirements before detailed cutover planning.

- **Migration with downtime**: This approach is simpler than attempting near-zero downtime. It doesn't need continuous synchronization between environments. It fits when the workload can tolerate a planned outage.

- **Near-zero downtime migration**: This approach keeps the workload available through continuous replication. It costs more in tooling and testing effort. Business owners choose the method based on downtime tolerance. Workload teams confirm that the architecture and bandwidth support it.

## 4. Data path

*How should data get from the source environment to Azure?* The data path is the route that data takes from the source environment to Azure. Different workloads can use different transfer methods. The organization doesn't need one approach for every migration wave. Each wave needs a data path for every dependency group. The path matters because it determines transfer speed and security. It also limits which downtime methods work. 

| Data path | When it fits | Advantages | Disadvantages |
|---|---|---|---|
| [ExpressRoute](/azure/expressroute/expressroute-introduction) | The organization already has a circuit or plans one for hybrid operations. | Private and predictable throughput | Long lead time and ongoing cost |
| [VPN](/azure/vpn-gateway/vpn-gateway-about-vpngateways) | The organization needs a private tunnel and has no ExpressRoute circuit. | Quick setup over existing internet connections | Lower and less predictable throughput than ExpressRoute |
| Public internet with encryption | Data volume is moderate and security policy allows encrypted transfer over the internet. | No extra network setup | Migration traffic competes with other internet traffic. |
| [Azure Data Box](/azure/databox/data-box-overview) | Data volume is large and bandwidth is low. | Offline transfer that doesn't use the network | Shipping time adds days, and changes after the copy still need an online sync. |

Workload teams should validate whether the proposed transfer method can meet the migration window. Large datasets might require an initial transfer followed by synchronization of changes.

## 5. Failure plan

*How should we prepare for a failed migration?* Each migration wave needs a recovery approach that limits business disruption if cutover fails. The plan should establish the conditions for recovery and the requirements that workload teams must satisfy.

- **Rollback criteria**: The plan should identify conditions that require reversing a migration, such as failure of a critical business process. Each cutover needs clear decision authority.

- **Rollback feasibility**: Some migrations can't return to the source environment without extra effort or data loss. The plan should establish whether rollback is required and what recovery limitations the business can accept.

- **Fallback period**: The plan should establish how long the source environment remains available after migration. The period should reflect business validation needs and the cost of operating both environments.

## 6. Roadmap approval

*How should we approach the migration roadmap?* The roadmap should establish the approved migration scope and schedule. It should also confirm that major risks and dependencies are addressed.

- **Roadmap review**: Each wave should identify its workloads and planned migration window. Downtime requirements and recovery expectations should be agreed upon before detailed preparation begins.

- **Financial alignment**: The roadmap should remain consistent with the approved business case. Material changes to migration duration or expected costs should trigger a review of the investment decision.

- **Plan management**: A shared plan should track wave status and dependencies. [Azure DevOps](/azure/devops/boards/) can support this process. Near-term waves need more detail than later waves, which can be refined as migration progresses.

Roadmap approval authorizes detailed migration preparation. Individual cutovers still require readiness validation before execution.

## Next step

The approved roadmap establishes the migration sequence and schedule. Migration preparation ensures that workloads in the upcoming wave have the required Azure resources and validated procedures before execution.

> [!div class="nextstepaction"]
> [Migration preparation and compatibility](./preparation-compatibility.md)