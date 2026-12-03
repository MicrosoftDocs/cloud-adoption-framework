---
title: Region planning and expansion for an Azure landing zone
description: Learn how to establish an Azure regional baseline, approve more regions, govern workload region selection, and determine what platform resources you need in a new region.
#customer intent: As a decision maker, I want to know how to establish an Azure regional baseline, approve more regions, govern workload region selection, and determine what platform resources you need in a new region.
author: stephen-sumner
ms.author: ssumner
ms.reviewer: ssumner
ms.date: 12/03/2026
ms.topic: concept-article
ai-usage: ai-assisted
---

# Region planning and expansion for an Azure landing zone

*This article helps decision makers establish which Azure regions their organization should use and what platform resources to provide in each region.*

Multi-region planning establishes the geographic footprint of your Azure landing zone. An Azure landing zone includes a platform and workloads. The platform and workloads have different regional requirements.

- A multi-region **workload** operates across Azure regions to meet its requirements, such as geographic resilience. 

- A multi-region **platform** provides shared platform capabilities across multiple Azure regions to support workloads. These capabilities typically include networking, security, management, and identity resources in your platform landing zone.

Your organization should establish which Azure regions workloads can use before deciding where to add platform resources. Apply governance consistently across approved regions, but deploy platform resources only where workload requirements justify them. This approach allows your organization to expand its regional options without unnecessarily increasing infrastructure costs.

**Outcome**: Your organization has an initial regional baseline and a list of approved regions. It also has a standard process for workload region selection and an approach for determining platform resource requirements in each new region.

## Decision tree and architecture

# [Decision tree](#tab/decisiontree)

:::image type="complex" source="./images/regions-decision-tree.svg" alt-text="Diagram showing a region process decision tree." lightbox="./images/regions-decision-tree.svg" border="false":::
    Region planning decision flowchart with seven decisions. Each decision has a Yes branch leading to a recommended approach and a No branch continuing to the next decision. 1. Do you need help knowing how many regions to start with? Yes: Region baseline. Establish your region baseline. 2. Need help knowing when and how to approve more regions? Yes: Approved regions. Create a list of approved regions workloads could use. 3. Need a process for workload to select new regions to operate in? Yes: Workload region selection. Process for workload teams to select new regions. Platform landing zone updates: Existing governance extends to all regions. The following are common approach in new regions. 4. Can workloads meet requirements without a dependency on any platform resources? Governance is still inherited. Yes: Governance-only platform. No new platform resources. No connections needed. 5. Can workloads meet requirements by using existing platform resources in another region? Yes: Remote platform. No new platform resources. Cross-region dependencies. 6. Can workloads meet requirements with existing platform resources in another region? Yes: Minimal platform. Some new platform resources needed in the new region. 7. Do workloads need requirements with existing platform resources in another region? Yes: Full platform. Workloads need all approved platform resources.
:::image-end:::

*Regions in an Azure landing zone decision tree. Download a [PowerPoint file](https://arch-center.azureedge.net/cloud-adoption-framework-regions.pptx).* 

# [Conceptual multi-region architecture](#tab/architecture)

:::image type="complex" source="./images/regions-azure-landing-zone.svg" alt-text="Diagram showing an Azure landing zone showing how platform resources and governance support workloads across multiple Azure regions." lightbox="./images/regions-azure-landing-zone.svg" border="false":::
    Diagram of an Azure landing zone showing how centralized governance and platform resources support workloads across multiple Azure regions. Region 1 has a full platform deployment with local networking, management, security, and identity resources. Region 2 has a minimal platform deployment with local networking and management resources but uses Region 1 for security and identity. Region 3 uses Region 1 for all platform resources. Region N has no local platform resources and inherits centralized governance. Five workload landing zones illustrate different regional deployments. Workload 1 uses Region N. Workload 2 spans Regions 1 and 2. Workload 3 spans Regions 2 and 3. Workload 4 spans Regions 2, 3, and N. Workload 5 uses Region 3. The diagram illustrates that workloads can operate across different Azure regions without requiring a complete deployment of platform resources in every region.
:::image-end:::

*Conceptual multi-region Azure landing zone. Download a [PowerPoint file](https://arch-center.azureedge.net/cloud-adoption-framework-regions.pptx).* 

---
 
## 1. Region baseline

*How many regions should we start with?* Your regional baseline defines the initial set of Azure regions needed to support your anticipated workload portfolio. Start with the fewest Azure regions needed to meet anticipated workload requirements.

More regions can improve geographic resilience and provide access to different capacity pools. However, they can also increase operational complexity and infrastructure costs.

Your Azure landing zone governance must apply across every region. Each region only needs the platform resources required to support workloads that operate or recover there.

## 2. Approving new regions

*When should we approve other Azure regions?* Approved regions are Azure regions that your organization permits workload teams to consider for deployment.

Your organization should proactively evaluate and approve additional regions before workloads need them. Maintaining a list of approved regions gives workload teams more options and reduces deployment delays. Region approval doesn't require immediate infrastructure investment.

Your approved region list should reflect anticipated business needs. Establish a standard process for determining when to consider additional regions and which regions to approve. Region approval can come with restrictions on the classification or workload characteristics that will be supported in that region.

### 2.1 When to approve new regions

*When should we consider another region?* Organizations commonly consider additional Azure regions when business requirements change or existing regions can no longer meet their needs. Common triggers include:

- **Business growth and proximity**: Expansion into new markets or requirements to reduce customer latency.
- **Data residency and sovereignty**: New regulatory or customer requirements that restrict where workloads and data can reside.
- **Service availability**: Workloads need Azure services or AI models unavailable in approved regions.
- **Quota and capacity**: Regional constraints limit workload deployment or scaling.
- **Resilience and concentration risk**: New workload recovery requirements or geographic diversification needs.
- **Datacenter and connectivity changes**: Datacenter exits or network changes create new geographic requirements.
- **Cost and operating model**: Regional pricing or infrastructure consolidation opportunities justify reconsidering existing regions.

Proactive approval is appropriate when an anticipated requirement is sufficiently clear to justify evaluating another region before workloads need it.

### 2.2 How to evaluate new regions

*Which regions should we approve?* Region approval establishes whether an Azure region is an acceptable option for current or anticipated workloads. Evaluate candidate regions against consistent criteria. The following evaluation sequence helps eliminate unsuitable regions before considering operational investment.

1. **Business need**: Your organization should have a justified current or anticipated business requirement for the region. Existing approved regions might already meet that requirement without expanding the approved footprint.

2. **Compliance requirements**: The region must meet applicable regulatory and organizational requirements. Data residency or sovereignty obligations might restrict which regions your organization can approve.

3. **Workload requirements and region capabilities**: The region should support anticipated workload requirements. Your evaluation should consider Azure service availability and known capacity constraints. Availability zones and Azure region pairs might also influence regional suitability when resilience requirements apply. Service availability and capacity can change after approval. See [How to design for capacity resilience](/azure/well-architected/design-guides/capacity-resilience).

4. **Operational feasibility**: The organization should determine whether its platform personnel and operating model can support the new region. This assessment should identify which shared platform resources must be available and who will operate them.

5. **Investment**: Evaluate whether anticipated demand justifies the potential cost of regional expansion. Mandatory requirements can justify a region for a single workload. Shared demand across multiple workloads can strengthen the business case.

The approved region list should record the business justification and any restrictions on regional use. It should also identify the authority responsible for future changes.

## 3. Region selection

*How should we manage region selection?* Your organization should establish a standard process for selecting Azure regions across its Azure estate. This process should enforce approved regions, enable workload teams to select regions based on their requirements, and provide a way to request additional regions when necessary.

1. **Location controls**: Your platform team should use Azure Policy to restrict resource deployment to approved regions where supported. The policy baseline should account for global services and resources that require different location controls. See [Azure Policy's allowed locations](/azure/governance/policy/samples/built-in-policies?context=/azure/governance/policy/context/policy-context#general).

2.	**Workload region selection**: Workload teams should select from within the approved regions that best meet their requirements. They should evaluate service availability and latency alongside resilience requirements and regional costs. Teams should also review applicable quotas and investigate potential capacity constraints before deployment. See [Product Availability by Region](https://azure.microsoft.com/explore/global-infrastructure/products-by-region/table), [Pricing Calculator](https://azure.microsoft.com/pricing/calculator/), and [View Azure quotas](/azure/quotas/view-quotas).

3.	**New region request**: If no approved region meets the workload's requirements, workload teams should be able to request a new region. The request process should identify the unmet requirement and explain why existing approved regions are unsuitable. Decision makers should evaluate the request against the established region approval criteria and consider any additional platform investment.

## 4. Platform landing zone updates

*How should we update the platform landing zone?* Your platform landing zone provides shared governance and hosts platform resources. When a workload selects an approved region that your organization hasn't previously used, your platform team must determine what changes are necessary to support it.

Operating in a new Azure region extends your existing platform landing zone. It doesn't necessarily require a complete set of platform resources in the new region. Your platform team should determine which shared capabilities the workload, and predicted future workloads, requires and whether existing platform resources can provide them.

The objective is to extend your existing platform landing zone with only the changes necessary to support workloads in the new region.

### 4.1 Resource organization

*Should we change our resource organization?* Your platform landing zone includes resources and configurations with different location requirements. Some components operate globally. Others require a deployment region or store their metadata in a specific region. A new region therefore doesn't automatically require changes to your existing platform landing zone resource hierarchy. Your platform team should evaluate the following components:

- **Management groups**: Management groups provide a global resource hierarchy and aren't deployed to individual Azure regions. Retain your existing management group hierarchy unless the new region introduces a distinct governance boundary. For example, sovereignty requirements can create such a boundary. See [Sovereignty in an Azure landing zone](../sovereignty/azure-landing-zone-architecture-governance.md).

- **Azure Policy and RBAC**: Azure Policy and role-based access control (RBAC) assignments can apply across regions based on their assigned scope. Existing assignments should continue to apply when governance and access requirements remain the same. Introduce regional differences only when requirements differ.

- **Subscriptions**: Retain your existing subscription structure unless the region introduces requirements that justify additional subscriptions. Region alone doesn't require a separate subscription. Consider additional subscriptions for distinct ownership boundaries or subscription-level limits.

- **Resource groups**: The platform team should use resource groups as the default approach to organize regional platform resources within existing subscriptions when appropriate. To help minimize the effect of regional outages, teams should place platform resources in the same region as the region of the resource group. For more information, see [Resource group location alignment](/azure/azure-resource-manager/management/overview#resource-group-location-alignment). For example, you have a resource group created in the East US region that contains networking resources also created in the East US region. There's a separate resource group created in the Central US region that holds all Central US networking resources.

The objective is to extend your existing governance model rather than create a separate governance structure for each region.

### 4.2 Platform resources 

*What platform resources do we need in the ***new*** region?* Platform resources provide shared capabilities that workloads consume. These Azure resources typically reside in platform landing zone subscriptions under the Platform management group and support networking, security, management, and identity capabilities. Many platform resources operate in specific Azure regions. Examples include virtual network hubs, Azure Firewalls, Log Analytics workspaces, and Azure Automation accounts. Other platform capabilities can support workloads across regions without requiring a separate deployment in every region.

Your platform team should determine which capabilities workloads require in the new region and whether existing platform resources can provide them. Regional deployment decisions should account for connectivity and resilience requirements alongside data residency obligations.

The following platform profiles describe common approaches to providing these capabilities.

#### 4.2.1 Platform profiles

*What are common platform approaches when starting in a new region?* Platform profiles represent different approaches to providing shared platform resources in a region.

The appropriate profile depends on workload requirements and the multiregion capabilities available through your existing platform landing zone. No profile is inherently preferred. For a visualization of these platform profiles, see "Conceptual multiregion architecture" in [Decision tree and architecture](#decision-tree-and-architecture).

##### 4.2.1.1 Governance-only platform

A governance-only platform supports workloads that don't require new or existing shared platform resources in Azure, such as centralized connectivity, identity, security, or management infrastructure. Workloads must still follow established subscription distribution (vending) processes and comply with all organizational governance and operational standards.

- **When to choose**: Workloads can meet organizational requirements without consuming shared platform resources. Existing governance controls provide the necessary oversight.

- **Trade-offs**: Workloads must meet all organizational requirements without additional shared platform capabilities.

##### 4.2.1.2 Remote platform

A remote platform supports workloads through platform resources located in another region. For example, workloads might send monitoring data to an existing Log Analytics workspace rather than requiring a separate workspace in the new region.

- **When to choose**: Existing shared platform resources in another region can meet the workloads' requirements without requiring additional regional resources in the new region.

- **Trade-offs**: This approach introduces cross-region dependencies that you must evaluate carefully. This approach increases network latency and costs. This topology also makes workloads dependent on the availability of more than their own region.

##### 4.2.1.3 Minimal platform

A minimal platform deploys selected shared platform resources in the new region. Workloads continue to use existing platform resources in other regions for capabilities that don't need to operate locally. For example, workloads might require Azure Firewall in the new region but continue using monitoring services in another region.

- **When to choose**: This approach should be the default when workloads require regional platform resources. The platform team should deploy only the resources necessary to meet workload requirements rather than replicate existing platform infrastructure.

##### 4.2.1.4 Full platform

A full platform deploys the complete approved set of regional platform resources needed to provide your standard regional platform capabilities.

- **When to use**: The workloads planned for the region require the full set of approved platform resources. A single workload or multiple workloads can justify this approach.

- **Trade-offs**: This approach has the highest infrastructure costs and operational responsibilities.

#### 4.2.2 Platform requirements

*How should we determine in-region platform requirements?* Your platform team should select the platform profile based on the requirements of workloads that will use the region. The following resource categories help determine the appropriate platform profile.

##### 4.2.2.1 Networking

*When do we need new networking resources in the new region?*  Networking resources provide shared connectivity and traffic management capabilities.

- **When to use existing networking resources**: Existing networking infrastructure might support workloads in the new region without adding new platform resources. For example, existing ExpressRoute circuits or DNS resolvers in another region might provide the required connectivity and name resolution. This approach reduces infrastructure duplication but can introduce dependencies on other regions.

- **When to create new networking resources**: New networking resources might be necessary when workloads require local connectivity or traffic inspection. For example, a regional Azure Virtual WAN hub or virtual network hub might be necessary to meet connectivity and resilience requirements. Local DNS resolvers or forwarders might also be necessary when workloads must continue resolving names during an outage in another region. Adding these resources reduces cross-region dependencies but increases infrastructure costs.

**Private DNS zones**: Private DNS zones are global Azure resources, so adding a region typically doesn't require extra zones. However, workloads that use private endpoints for the same resource in multiple regions might need separate private DNS zones or controlled DNS record updates. The platform team should verify that DNS resolution supports regional connectivity and recovery requirements without disrupting existing workloads.

For more information, see [Azure VWAN](../ready/azure-best-practices/azure-virtual-network-manager.md) and [Private Link and DNS integration at scale](/azure/cloud-adoption-framework/ready/azure-best-practices/private-link-and-dns-integration-at-scale).

##### 4.2.2.2 Management resources

*When do we need management resources in the new region?*  Management resources provide shared monitoring and operational capabilities.

- **When to use existing management resources**: Workloads can use existing management services across regions when those services meet operational requirements. For example, workloads can send monitoring data to an existing Log Analytics workspace. Azure Monitor Logs also supports workspace replication across supported regions to improve resilience without requiring a separately managed workspace. Replication introduces additional costs and service limitations. See [Log Analytics workspace across regions](/azure/azure-monitor/logs/workspace-replication). 

- **When to create new management resources**: New management resources in the new region might be necessary when existing services can't meet operational requirements or there are data residency restrictions. Separate management resources reduce dependencies on other regions but increase management costs.

##### 4.2.2.3 Security resources

*When do we need new security resources in the new region?* Security resources provide shared protection and security monitoring capabilities.

- **When to use existing security resources**: Existing security resources in another region can support workloads in the new region when they meet security and operational requirements. For example, workloads can send security logs to an existing Microsoft Sentinel workspace. This approach avoids duplicating infrastructure but introduces cross-region dependencies and data residency concerns.

- **When to create new security resources**: New security resources might be necessary when workloads require regional security monitoring capabilities or when data residency requirements prevent centralized log collection. For example, your security team might deploy regional syslog collectors or a separate Microsoft Sentinel workspace.

##### 4.2.2.4 Identity resources

*When do we need new identity resources in the new region?* Identity resources provide shared directory and authentication services, such as Active Directory Domain Services (AD DS) and Microsoft Entra Domain Services.

- **When to use existing identity resources**: Workloads can use existing identity infrastructure in another region when connectivity and availability meet their requirements. This approach avoids extra infrastructure but creates dependencies on critical identity services in another region.

- **When to create new identity resources**:  New identity infrastructure in the new region might be necessary when workloads require local authentication or must remain operational during an outage in another region. For example, your platform team might deploy extra AD DS domain controllers in the new region.

## Next step

Learn how to use subscriptions when you plan a large-scale Azure adoption.

> [!div class="nextstepaction"]
> [Subscriptions](/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-subscriptions)