---
title: Cloud Adoption Framework for Azure
description: Learn how the Microsoft Cloud Adoption Framework helps your organization prepare for Azure adoption, integrate existing systems, and adopt new technologies.
#customer intent: As a decision maker, I want to understand how the Cloud Adoption Framework helps prepare my organization to adopt Azure and new technologies.
author: stephen-sumner
ms.author: pnp
ms.date: 11/20/2026
ms.update-cycle: 1095-days
ms.topic: concept-article
ai-usage: ai-assisted
---

# What is the Cloud Adoption Framework?

Microsoft's Cloud Adoption Framework (CAF) is a decision-making framework that helps business and technology leaders make better and faster decisions for Azure. It brings together proven practices and insights from across Microsoft to explain available options and their tradeoffs.

The Cloud Adoption Framework provides two complementary areas of guidance. The Azure foundation covers the common capabilities and processes every organization needs to succeed in Azure. Adoption scenarios build on this foundation and help organizations pursue specific scenarios, such as AI, migration, and modernization.

:::image type="complex" source="./images/caf-overview.svg" alt-text="Diagram showing the Azure foundation and common adoption scenarios in Microsoft's Cloud Adoption Framework." lightbox="./images/caf-overview.svg" border="false":::
    The diagram illustrates Microsoft's Cloud Adoption Framework for Azure and shows how organizations establish a common Azure foundation to support different adoption scenarios. On the left, a customer icon represents an organization beginning its Azure adoption journey. An arrow points to the Foundation section, labeled "What every organization needs to succeed in Azure." The foundation contains six areas. Strategy defines how the organization navigates Azure adoption, and Planning prepares the organization to execute its adoption strategy. An arrow labeled "Informs" connects Strategy and Planning to the remaining foundational areas. Governance establishes how the organization governs Azure usage, Security addresses how the organization secures its Azure environment, and Management addresses how the organization manages and grows its Azure environment. These three areas appear in a horizontal row above Architecture, which spans their combined width and includes the subtitle "Azure landing zone." A downward arrow labeled "Common scenarios to build on your foundation" connects the Foundation section to the Common scenarios section, labeled "Distinct adoption paths that build on the shared Azure foundation." This section contains eight scenarios arranged in two rows of four. The first row includes Agents, AI, Azure VMware Solution, and Cloud-native. The second row includes Migration, Modernization, Sovereignty, and Unified data platform. These scenarios represent distinct adoption paths that organizations can pursue to achieve specific business objectives. The diagram emphasizes that organizations establish shared Azure capabilities and processes through the foundation, then build on that foundation to pursue different adoption scenarios. The Foundation section uses light blue shading, and the Common scenarios section uses light gray shading. Each area appears in a white rectangular box with a blue icon. Arrows illustrate the relationships between the customer, the foundation, and the adoption scenarios.
:::image-end:::

*Overview of the Cloud Adoption Framework. Download a [PowerPoint file](https://arch-center.azureedge.net/cloud-adoption-framework-overview.pptx) of this image.* 

## Foundation

*What should every organization do to be successful in Azure?* Organizations need a clear adoption strategy and a plan to execute it. They also need an Azure landing zone that supports their workloads and ongoing processes to govern, secure, and manage their Azure environment. The Cloud Adoption Framework provides guidance for each of these foundational areas.

| Azure adoption phases | Key decision |
|-------------|---------|-------|
| [**Strategy**](/azure/cloud-adoption-framework/strategy/) | How to navigate Azure adoption? | 
| [**Planning**](./plan/azure-adoption-planning.md) | How to prepare for Azure adoption? |
| [**Architecture (Ready)**](/azure/cloud-adoption-framework/ready/) | How to design an Azure landing zone? |
| [**Governance**](/azure/cloud-adoption-framework/govern/) | How to govern usage of Azure? |
| [**Security**](/azure/cloud-adoption-framework/secure/) | How to secure our estate on Azure? |
| [**Management**](/azure/cloud-adoption-framework/manage/) | How to manage and grow with Azure? | 

## Common scenarios

*How should we approach different common scenarios?* Organizations can build on their Azure foundation to pursue specific business objectives and adopt new technologies. The Cloud Adoption Framework provides guidance for common scenarios. Each scenario explains the key decisions, available approaches, and proven practices that leaders can use to guide their teams.

| Scenario | Purpose |
|--------------|-----------------|----------------------------------|
| [Agents](./ai-agents/executive-strategy.md) | How and when to adopt AI agents |
| [AI](./ai/strategy.md) | How to adopt AI (generative and nongenerative) workloads |
| [Azure VMware Solution](./azure-vmware-solution/strategy.md) | How to adopt Azure VMware Solution |
| [Cloud-native](./cloud-native/plan-cloud-native-solutions.md) | When and how to build cloud native workloads |
| [Migration](./migration/readiness-discovery-inventory.md) | How to migrate workloads to Azure |
| [Modernization](./modernize/prepare-organization-cloud-modernization.md) | When and how to modernize workloads |
| [Sovereignty](./sovereignty/executive-strategy.md) | How to meet sovereignty requirements | 
| [Unified data platform](./data/executive-strategy-unified-data-platform.md) | How to create a unified data platform for AI and analytics |
