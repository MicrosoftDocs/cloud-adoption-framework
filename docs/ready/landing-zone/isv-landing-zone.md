---
title: Azure landing zone guidance for independent software vendors (ISVs)
description: Platform team guidance for ISVs and SaaS providers to choose Microsoft Entra tenants, management groups and an implementation approach for an Azure landing zone.
#Customer intent: As an ISV platform engineer, I want to adapt the Azure landing zone to my SaaS deployment model.
author: stephen-sumner
ms.author: jodowns
ms.date: 12/01/2026
ms.topic: concept-article
ms.custom: internal
ai-usage: ai-assisted
---

# Azure landing zone guidance for independent software vendors (ISVs)

For many organizations, the [Azure landing zone](./index.md) conceptual architecture represents the destination of their cloud adoption journey. It describes how to build an Azure environment with multiple subscriptions. Azure landing zone accounts for scale, security, governance, networking, and identity, and is based on feedback and lessons learned from many customers.

As an independent software vendor (ISV) building and operating your solution on Azure, you might need to adapt that foundation to your deployment model and operating model.

This article helps you assess those adaptations. It covers the common deployment models ISVs use and explains why they might justify different Azure landing zone decisions from other Azure users. It then discusses Microsoft Entra tenant choices and management group structures for shared platform services and software as a service (SaaS) solutions.

## Apply Azure landing zone guidance to your ISV

Azure landing zone guidance addresses your overall Azure environment rather than the architecture of an individual workload. Use the following resources to distinguish platform decisions from workload decisions:

* [Azure landing zone](index.md): Provides guidance for your overall Azure environment.
* [Azure Well-Architected Framework - Software as a service (SaaS) Workload](/azure/well-architected/saas/): Provides guidance for designing and implementing a SaaS workload on Azure.
* [Architecting multitenant solutions on Azure](/azure/architecture/guide/multitenant/overview): Provides specific architectural guidance for **multitenant** solutions on Azure.
* [Azure Well-Architected Framework](/azure/architecture/framework/): Provides architectural guidance applicable to all workloads.

The Azure landing zone guidance helps you choose a direction for your overall Azure environment. But as an ISV, SaaS provider, or startup, your specific implementation needs might differ from standard Azure customer scenarios. Consider how the following situations apply to your organization:

* You operate your own [control plane](/azure/architecture/guide/multitenant/considerations/control-planes), which uses automation scripts or software to deploy and configure Azure resources for your SaaS solutions and to manage deployments across your SaaS environment.
* You're a small ISV or startup and need to balance the initial cost of shared platform services against your requirements. You might not want to initially use services like Azure Firewall and Azure DDoS Protection.
* You're a large SaaS ISV and plan to split your SaaS application across multiple subscriptions for scale. You also want to group the subscriptions so they correspond to your development, test, staging, and production environments.
* Your organization's operating model separates the roles of your corporate IT team and your SaaS product teams. Your organization's corporate IT team might manage resources like Microsoft Office 365 and Microsoft Teams, and your SaaS product team might be responsible for building and operating your SaaS product (including its central platform and identity components).
* You build software that customers deploy into their own subscriptions.

> [!NOTE]
> Sometimes, ISVs want to start with just a single Azure subscription that includes platform shared services *and* workload resources. Although this approach is technically possible, it presents challenges later on when you need to move resources between subscriptions and find that not all [resource types can be moved](../enterprise-scale/transition.md#move-resources-in-azure).

## ISV deployment models

ISV solutions often fit into one of three deployment models: pure SaaS, customer-deployed, or dual-deployment SaaS. This section describes each model's different considerations for an Azure landing zone.

### Pure SaaS

In the pure SaaS model, your software is deployed fully only in your Azure subscriptions. End customers consume your software without deploying it in their own Azure subscriptions. In the following diagram, users are using a pure SaaS application provided by an ISV:

:::image type="complex" source="./media/isv-landing-zone/isv-pure-saas-deployment.svg" alt-text="Diagram that shows users accessing a pure SaaS application in the ISV's Azure subscription." border="false":::
    The diagram has two components: Users on the left and a SaaS application on the right. A shaded boundary labeled ISV's Azure subscription(s) encloses the application. Users remain outside that boundary. A single arrow points from Users toward the SaaS application inside the ISV's subscription boundary.
:::image-end:::

Examples of pure SaaS software include email-as-a-service, Kafka-as-a-service, cloud-data-warehouse-as-a-service, and many [SaaS listings in Microsoft Marketplace](https://marketplace.microsoft.com/search/products?page=1&product=saas).

If you're a small SaaS ISV, you might not need to use multiple Azure subscriptions to deploy your resources right away. But as you scale, Azure's subscription limits can affect your ability to scale within a single subscription. Review the [Azure landing zone design principles](../landing-zone/design-principles.md), particularly subscription democratization, and familiarize yourself with the [architectural approaches for multitenancy](/azure/architecture/guide/multitenant/approaches/overview) to plan for your future growth.

ISVs building pure SaaS solutions should consider the following questions:

* Should all the Azure resources that make up our SaaS solution be in one Azure subscription, or partitioned across multiple Azure subscriptions?
* Should we host each customer in their own dedicated Azure subscription, or can we create resources within one or a few shared subscriptions?
* How can we apply the [Deployment Stamp (scale unit) pattern](/azure/architecture/guide/multitenant/approaches/overview) to all of our solution's tiers?
* How can we use [Azure resource organization in multitenant solutions](/azure/architecture/guide/multitenant/approaches/resource-organization) to keep us from facing scale challenges and Azure subscription limits?

### Customer-deployed

In the customer-deployed model, your end customers purchase software from you and then deploy it into their own Azure subscriptions. They might initiate the deployment from the Microsoft Marketplace, or do it manually by following instructions and using scripts you provide.

In the following diagram, an ISV provides a software package or [Microsoft Marketplace](https://marketplace.microsoft.com) catalog product, and users deploy that resource into their own Azure subscriptions alongside their other workloads:

:::image type="complex" source="./media/isv-landing-zone/isv-customer-deployed-deployment.svg" alt-text="Diagram that shows a customer deploying ISV software into their own Azure subscription for users to access." border="false":::
    The diagram separates the customer's Azure subscriptions on the left from two software sources on the right. The customer's boundary contains an ISV application labeled deployed by customer. Customer's other workload 1 and Customer's other workload 2 appear below the application within the same boundary. Users sit outside the customer's Azure subscription boundary, with an arrow pointing toward the ISV application. The upper-right boundary represents the ISV's Azure subscriptions and contains Software packages. Below it, a separate Azure Marketplace boundary contains Marketplace catalog. An arrow labeled Deploy points left from Software packages to the ISV application. A second Deploy arrow points from Marketplace catalog to the same application.
:::image-end:::

The *Customer's other workload* element in the diagram can represent either a customer's own workload or another ISV product the customer has deployed within their Azure subscription. Customers frequently deploy multiple products from different ISVs into their Azure subscriptions. They combine these individual products to create solutions. For example, a customer might deploy a database product from one ISV, a network virtual appliance from another ISV, and a web application from a third ISV.

Examples of customer-deployed ISV products include the many [virtual machine images](https://marketplace.microsoft.com/search/products?page=1&product=virtual-machines) (such as network and storage virtual appliances) and [Azure applications](https://marketplace.microsoft.com/search/products?page=1&product=azure-applications) in the Microsoft Marketplace.

For some customer-deployed solutions, an organization might provide management of and updates for the solution deployed within their end-customer Azure subscriptions by using [Azure Lighthouse](/azure/lighthouse/overview) or [Azure Managed Applications](/azure/azure-resource-manager/managed-applications/overview). ISVs, Solution Integrators (SIs), and Managed Service Providers (MSPs) all can use this strategy when it meets their particular needs.

Customer-deployed ISV solutions are considered a standard workload from the perspective of an Azure landing zone. Consider the [Azure landing zone guidance](index.md) as you design your product to work with the [Azure landing zone design principles](../landing-zone/design-principles.md) your Azure customers adopt.

It's especially important for you to have a good understanding of the Azure landing zone concepts as you migrate your existing customers' workloads to Azure.

ISVs building customer-deployed solutions should consider the following questions:

* Should a customer deploy our solution into its own dedicated subscription or into an existing subscription that contains related workloads?
* How should customers establish network connectivity between existing workloads (inside and outside of Azure) and our solution?
* Does our solution support authentication mechanisms from Microsoft Entra ID or require other protocols like LDAP or Kerberos?
* How do we reduce or eliminate Azure Policy violations, like those caused by conflicts between our solution templates and a customer's Azure policies?

Customer Azure policies that commonly cause Azure Policy violations include examples like "All subnets must have a network security group" and "No public IP addresses can be attached to network interfaces in internal ("Corp") workload landing zones". Keep the potential for these conflict-causing policies in mind as you plan your deployment.

### Dual deployment SaaS

Some SaaS solutions interact with or use resources that are deployed in customers' Azure subscriptions. This deployment model is sometimes called *dual deployment SaaS* or *SaaS hybrid*. In the following diagram, an ISV provides a hosted SaaS solution that interacts with resources deployed into an end customer's Azure subscription:

:::image type="complex" source="./media/isv-landing-zone/isv-dual-deployment.svg" alt-text="Diagram that shows the dual deployment SaaS model." border="false":::
    The diagram shows the ISV's Azure subscriptions on the left and the customer's Azure subscriptions on the right. The ISV's shaded boundary contains a SaaS application. Users sit outside that boundary, with an arrow pointing toward the application. The customer's shaded boundary contains ISV components labeled deployed by customer. Customer's other workload 1 and Customer's other workload 2 appear beneath those components. A connection labeled Interactions runs between the SaaS application and the customer-deployed ISV components. Arrowheads at both ends show interactions in both directions across the subscription boundaries.
:::image-end:::

A real-world example of *dual deployment SaaS* is Microsoft Power BI, a SaaS service that can optionally use a Power BI on-premises data gateway deployed on a virtual machine in a customer's Azure subscription.

Other examples of *dual deployment SaaS* scenarios include:

* Your organization builds Virtual Desktop Manager, a product that provides a SaaS console interface to control Azure Virtual Desktop resources in each customer's Azure subscription.
* Your organization provides a SaaS console for data analytics, and dynamically creates and deletes compute node virtual machines in each customer's Azure subscription.

As a dual deployment ISV, you should refer to the Azure landing zone for guidance in two areas: structuring your own Azure environment to host your SaaS service, and ensuring proper interaction between your deployments in customers' Azure subscriptions and your customers' Azure environment.

ISVs building dual deployment SaaS solutions should consider the following questions:

* Have we reviewed all considerations for building both pure SaaS and customer-deployed solutions?
* Which components of our solution should be hosted in our Azure subscriptions, and which components should be customer-deployed?
* How can we ensure secure provisioning and interactions with resources deployed in our customers' Azure subscriptions?

## Azure landing zone design principles and implementations

[Azure's landing zone design principles](../landing-zone/design-principles.md) recommend aligning with Azure-native platform capabilities such as Log Analytics, Azure Monitor, and Azure Firewall. The Azure landing zone guidance also provides specific [Azure landing zone implementation options](./implementation-options.md).

As an ISV, you might decide to implement your own Azure landing zone environment. You might need to use your own automation to deploy Azure resources across subscriptions. Or you might want to continue using tools you already employ for logging, monitoring, and other platform-layer services.

If you do implement your own Azure landing zone environment, we recommend that you use Azure landing zone guidance and sample implementations for reference, and align your approach with proven Azure landing zone designs.

<a name='azure-ad-tenants'></a>

## Microsoft Entra tenants

Each Azure landing zone and its management group hierarchy is rooted in a single Microsoft Entra tenant. This means that the first decision you need to make is which Microsoft Entra tenant to use as the source of identities for managing your Azure resources. Identities in the Microsoft Entra ID include users, groups, and service principals.

> [!TIP]
> The Microsoft Entra tenant you select for your Azure landing zone doesn't affect your application-level authentication. You can still use other identity providers like Microsoft Entra External ID regardless of which tenant you choose for the Azure landing zone.

The [guidance for Azure landing zone and Microsoft Entra tenants](./design-area/azure-ad-define.md) strongly recommends using a single Microsoft Entra tenant, and this approach is correct for most situations. The following diagram shows a single corporate tenant, `contoso.com`, for both corporate and SaaS landing zones.

:::image type="complex" source="./media/isv-landing-zone/isv-entra-tenant-single.svg" alt-text="Diagram that shows a single Microsoft Entra tenant for corporate and SaaS landing zones." border="false":::
    The diagram shows one Microsoft Entra tenant above a combined set of landing zones. A shaded box encloses the tenant, labeled Corporate with the domain contoso.com. A dashed vertical line extends downward from the tenant to the label Landing zones Corporate and SaaS. Both types of landing zones connect to the same tenant.
:::image-end:::

For some SaaS ISVs, one team manages corporate resources, like their own email and document management, and a separate team operates the SaaS solution. This separation can be for operational reasons or to comply with regulatory requirements. Perhaps your corporate IT team isn't allowed to manage any SaaS-related subscriptions and resources, so they can't be administrators of the Microsoft Entra tenant. If this scenario applies to you, consider using two separate Microsoft Entra tenants: one tenant for corporate IT resources like Office 365, and one tenant for Azure resources that comprise your SaaS solution.

Each Microsoft Entra tenant must have its own domain name. If your organization uses two tenants, you might choose a name like `contoso.com` for your corporate Microsoft Entra tenant and `contoso-saas-ops.com` for your SaaS Microsoft Entra tenant. The following diagram shows this separation between corporate and SaaS operations.

:::image type="complex" source="./media/isv-landing-zone/isv-entra-tenant-multiple.svg" alt-text="Diagram that shows separate corporate and SaaS operations Microsoft Entra tenants." border="false":::
    The diagram shows two Microsoft Entra tenants side by side in a shaded area. The Corporate tenant is on the left with the domain contoso.com. The SaaS Ops tenant is on the right with the domain contoso-saas-ops.com. Separate dashed lines extend downward from the tenants. The Corporate tenant connects to Landing zones Corporate. The SaaS Ops tenant connects to Landing zones SaaS. No line connects the two tenants or their landing zones.
:::image-end:::

> [!WARNING]
> When you use multiple Microsoft Entra tenants, your management overhead increases. If you use Microsoft Entra ID P1 or P2 features like Privileged Identity Management, you have to purchase individual licenses for each Microsoft Entra tenant. It's best to only use multiple Microsoft Entra tenants if your situation truly requires it.

Avoid using separate Microsoft Entra tenants for pre-production and production environments. Rather than creating two tenants like `contoso-saas-ops-preprod.com` and `contoso-saas-ops-prod.com` with separate Azure subscriptions under each, you should create one Microsoft Entra tenant. You can use management groups and Azure RBAC to govern the access to subscriptions and resources under this single tenant.

For more information on the using multiple Microsoft Entra tenants, see [Azure landing zone in multiple Microsoft Entra tenants](../landing-zone/design-area/multi-tenant/overview.md) and [resource isolation with multiple tenants](/entra/architecture/secure-multiple-tenants).

## Management groups

[The Azure landing zone reference architecture](index.md#azure-landing-zone-architecture) recommends using a specific management group hierarchy. However, ISVs can have different requirements than other organizations. This section describes some ways your ISV organization might choose to adopt different practices than what the landing zone conceptual architecture recommends.

### Top-level management group

Your management group hierarchy is nested under the Azure-created **Tenant root group** management group. You don't use the **Tenant root group** directly.

A standard organization that has a centralized corporate IT team managing their platform and shared services (like logging, networking, identity, and security) usually creates one top-level management group under the Azure-created **Tenant root group** and deploys the rest of their management groups below it. This top-level management group is usually named after the organization itself (such as *Contoso*).

As a SaaS ISV, you might have one SaaS product or you might have a few separate SaaS products or lines of business. While [you should generally use a single Microsoft Entra tenant](#microsoft-entra-tenants) to manage Azure resources across all of your products, in some scenarios you might choose to deploy multiple management group hierarchies.

Consider how independent your products are from each other, and ask yourself:

* Do our products all use the same platforms for DevOps, identity, security, connectivity, and logging?
* Are those shared services operated by a single central team?

If you answered *yes* to both questions, consider a single top-level **SaaS Product** management group under the **Tenant root group**. The following diagram shows this shared hierarchy with **Platform** and **Workload landing zones** child management groups.

:::image type="complex" source="./media/isv-landing-zone/isv-top-level-management-group-single.svg" alt-text="Diagram that shows a single top-level SaaS product management group." border="false":::
    The diagram shows a top-down hierarchy with one product-level management group. Microsoft Entra tenant connects to Tenant root group, which connects to Contoso-SaaS-product. A shaded band highlights Contoso-SaaS-product. The hierarchy branches to Platform on the left and Workload landing zones on the right. Both child management groups connect directly to the same product-level parent.
:::image-end:::

If you instead answered *no*, and each of your SaaS products is managed and operated by separate platform teams, consider creating a separate top-level management group for each product, like the two top-level management groups **SaaS Product-01** and **SaaS Product-02**.

> [!TIP]
> It's uncommon for one ISV to have more than just a few top-level management groups. Often, several products can be combined together due to similarities in how they're managed and operated.

This management approach is similar to the [testing approach for Azure landing zones](../enterprise-scale/testing-approach.md#example-scenarios-and-outcomes). However, rather than creating *Contoso* and *Contoso-Canary* under the **Tenant root group**, in this approach the example company would create the product-specific *Contoso-SaaS-Product-01*, *Contoso-SaaS-Product-02*, and *Contoso-SaaS-Product-03* top-level management groups under it instead. This scenario is illustrated in the following diagram:

:::image type="complex" source="./media/isv-landing-zone/isv-top-level-management-group-multiple.svg" alt-text="Diagram that shows separate top-level management groups for three SaaS products." border="false":::
    The diagram shows one Microsoft Entra tenant and three parallel product hierarchies. Tenant root group sits below the tenant and branches to Contoso-SaaS-product-01 and Contoso-SaaS-product-02, plus Contoso-SaaS-product-03. A shaded band highlights all three product-level management groups at the same depth. Each product group branches to its own Platform and Workload landing zones child management groups. The child labels use matching suffixes: 01 for the first product and 02 for the second, with 03 for the third. The three product branches connect only through Tenant root group.
:::image-end:::

### Platform management group

In the [Azure landing zone resource organization hierarchy](./design-area/resource-org-management-groups.md#management-groups-alz), the **Platform** management group contains all Azure subscriptions that host components and shared services used by workloads in the workload landing zones. Examples of components deployed into the platform and shared services subscriptions include centralized logging infrastructure (such as Log Analytics workspaces), DevOps, security, automation tooling, central networking resources (such as hub-VNet and DDos Protection plans), and an ISV's control plane services.

The **Platform** management group typically contains separate child groups for platform functions. **Management** and **Security** each have a dedicated group. **Identity** and **Connectivity** also have dedicated groups. This structure separates roles and policies for each function.

In your organization, you might have a single team that manages all shared platform components like identity, networking, and management. If so, and if you have no plans to separate that management across multiple teams, then consider using a single **Platform** management group. The following diagram shows this simplified option with one shared platform subscription.

:::image type="complex" source="./media/isv-landing-zone/isv-platform-management-group-single.svg" alt-text="Diagram that shows a single shared platform subscription." border="false":::
    The diagram shows a product hierarchy with one platform subscription. Microsoft Entra tenant connects downward through Tenant root group to Contoso-SaaS-product. The product group branches to Platform (shared services) on the left and Workload landing zones on the right. A shaded area highlights the Platform branch and its single subscription, labeled platfrom-01. The subscription connects directly below Platform without an intermediate management group.
:::image-end:::

For separate teams that manage different parts of your centralized platform, consider child management groups under the **Platform** management group. This structure allows you to assign separate policies for each part of your centralized platform.

The following diagram shows this separated option. **Management and DevOps**, **Security**, **Identity**, and **Connectivity** have dedicated child management groups and subscriptions.

:::image type="complex" source="./media/isv-landing-zone/isv-platform-management-group-multiple.svg" alt-text="Diagram that shows separate management groups for four platform functions." border="false":::
    The diagram shows a product hierarchy with four separate platform branches. Microsoft Entra tenant connects through Tenant root group to Contoso-SaaS-product. The product group branches to Platform and Workload landing zones. A shaded area encloses Platform and its descendants. Platform branches to four child management groups at the same level. Management DevOps connects to subscription mgt-sub1. Security connects to sec-sub1. Identity connects to id-sub1. Connectivity connects to cnt-sub1. Workload landing zones remains outside the highlighted Platform area.
:::image-end:::

### Workload landing zones management group

The **Workload landing zones** management group contains the Azure subscriptions that host your SaaS solution's actual subsystems and workloads.

This management group contains one or more child management groups. Each of the child management groups under **Workload anding zones** represents a workload or subsystem *archetype*, with consistent policy and access requirements that should apply to all subscriptions. Reasons for using multiple archetypes include:

* **Compliance:** If a subsystem of your SaaS product needs to be PCI-DSS compliant, consider creating a **PCI DSS** archetype child management group under **Workload landing zones**. All Azure subscriptions that contain resources within the scope of PCI-DSS compliance should be placed within that management group.
* **Tiers:** Consider creating separate workload landing zone archetypes for tiers with very different deployment models, such as *dedicated* tier customers and *free* tier customers. Each of the child management groups contains different Azure Policy settings. For example, the policies in the free tier might restrict deployments to only enable specific virtual machine SKUs, and the policies in the dedicated tier might require resources to be deployed into specific regions.

### Environment-specific management groups

SaaS ISVs often organize their cloud environments by modeling their software development lifecycle environments in a sequence. This commonly requires deployment first to a *Development* environment, then to a *Test* environment, then to a *Staging* environment, and finally to a *Production* environment.

One common difference between the environments is their Azure RBAC rules, like who can access each group of subscriptions. For example, the DevOps, SaaSOps, development, and test teams might all have different levels of access to different environments.

> [!IMPORTANT]
> Most Azure customers have hundreds of applications and use separate Azure subscriptions for each workload team. If each application had its own development, test, staging, and production management groups, there would be a large number of management groups with near-identical policies. For most customers, the [Enterprise-Scale Landing Zone FAQ](../enterprise-scale/faq.md#how-do-we-handle-devtestproduction-workload-landing-zones-in-azure-landing-zone-architecture) advises against using separate management groups for each environment. It recommends using separate subscriptions within a single management group instead.
>
> However, SaaS ISVs can have different requirements than most other Azure customers, and might have good reason to use environment-specific management groups in some situations.

The following diagram shows the standard option without environment-specific management groups. Subscriptions for each environment sit directly under the **Regular stamps** management group.

:::image type="complex" source="./media/isv-landing-zone/isv-landing-zones-management-group-environment-no.svg" alt-text="Diagram that shows landing zones without environment-specific management groups." lightbox="./media/isv-landing-zone/isv-landing-zones-management-group-environment-no.svg" border="false":::
    The diagram shows a product hierarchy with subscriptions directly below a workload archetype. Microsoft Entra tenant connects through Tenant root group to Contoso-SaaS-product. The product group branches to Platform (shared services) and Workload landing zones (workload archetypes). A shaded area highlights Workload landing zones and its descendants. The Workload landing zones group branches to Regular stamps in the center, with faded PCI-DSS subsystem and Isolated stamps branches on either side. Regular stamps connects directly to test-01 and test-N subscriptions. The stg-01 and stg-N subscriptions connect at the same level, alongside prod-01 and prod-N. There are no environment-specific management groups between Regular stamps and these subscriptions.
:::image-end:::

SaaS ISVs sometimes need to group multiple subscriptions that represent *shards* or *partitions* of the same subsystem, application, or workload. You might need to apply policies or role assignments to groups of subscriptions in a noticeably different way than in the archetype management group. In this case, consider creating child management groups that correspond to each environment under the archetype management group.

The next diagram shows the option for SaaS ISVs that need environment-specific management groups under **Regular stamps**. Each environment-specific management group contains multiple subscriptions with common policies and role assignments. This structure supports growth across subscriptions within each environment.

:::image type="complex" source="./media/isv-landing-zone/isv-landing-zones-management-group-environment-yes.svg" alt-text="Diagram that shows Workload landing zones with environment-specific management groups." lightbox="./media/isv-landing-zone/isv-landing-zones-management-group-environment-yes.svg" border="false":::
    The diagram shows a product hierarchy with environment-specific management groups inside the Workload landing zones branch. Microsoft Entra tenant connects through Tenant root group to Contoso-SaaS-product. The product group branches to Platform and Workload landing zones. A shaded area encloses Workload landing zones and its descendants. Regular stamps sits between faded PCI-DSS subsystem and Isolated stamps branches. An annotation identifies those workload archetypes as examples with separate policy requirements.

    Regular stamps branches to Testing and Staging management groups, plus Production. A dashed outline encloses those three groups. Testing contains test-01 and test-N subscriptions. Staging contains stg-01 and stg-N. Production contains prod-01 and prod-N. An annotation points to the environment groups and limits their use to ISVs that need many subscriptions for the same subsystem with specific policies and role-based access control per environment. A warning states that these groups aren't recommended for regular customers.
:::image-end:::

### Decommissioned and Sandboxes management groups

The Azure landing zone [resource organization guidance](./design-area/resource-org-management-groups.md#management-groups-alz) recommends including **Decommissioned** and **Sandboxes** management groups directly below your top-level management group.

The **Decommissioned** management group is a holding place for Azure subscriptions that are being disabled and will eventually be deleted. You can move a subscription that's no longer in use into this management group to track it until all the resources in the subscription are permanently deleted.

The **Sandboxes** management group usually contains [Azure subscriptions that are used for exploration purposes](../considerations/sandbox-environments.md) and have loose or no policies applied to them. For example, you might provide individual developers with their own subscriptions for development and testing. You can avoid applying the normal policies and governance to these subscriptions by placing them in the **Sandboxes** management group. This increases the developers' agility and enables them to easily experiment with Azure.

> [!IMPORTANT]
> Subscriptions in the **Sandboxes** management group should not have [direct connectivity to the landing zone subscriptions](../considerations/sandbox-environments.md#networking). Avoid connecting sandbox subscriptions to production workloads or to any non-production environments that mirror production environments.

For comparison, the following diagram shows a simplified hierarchy without **Decommissioned** or **Sandboxes** management groups. This option omits dedicated groups for subscription retirement and experimentation.

:::image type="complex" source="./media/isv-landing-zone/isv-no-decommissioned-management-group.svg" alt-text="Diagram that shows a hierarchy without Decommissioned or Sandboxes management groups." border="false":::
    The diagram shows a top-down hierarchy with two branches below a product management group. Microsoft Entra tenant connects to Tenant root group, which connects to Contoso-SaaS-product. The product group branches to Platform on the left and Workload landing zones on the right. No Decommissioned or Sandboxes branches appear.
:::image-end:::

The next diagram shows the recommended structure with dedicated **Decommissioned** and **Sandboxes** management groups. Both groups sit alongside **Platform** and **Landing Zones** under the top-level SaaS product management group.

:::image type="complex" source="./media/isv-landing-zone/isv-decommissioned-management-group.svg" alt-text="Diagram that shows dedicated Decommissioned and Sandbox management groups." border="false":::
    The diagram shows a product hierarchy with four sibling management groups. Microsoft Entra tenant connects through Tenant root group to Contoso-SaaS-product. The product group branches to Platform and Workload landing zones on the left. Decommissioned and Sandbox sit at the same level on the right. A shaded area highlights the Decommissioned and Sandbox branches and their subscriptions. Decommissioned contains decom-01 and decom-N subscriptions. Sandbox contains sndb-01 and snbx-N subscriptions. Both highlighted groups connect directly to Contoso-SaaS-product.
:::image-end:::

### Example ISV Azure landing zone

This section includes two example Azure landing zone structures for a SaaS ISV. Compare the minimal and comprehensive examples to see how the preceding choices combine.

#### Minimal example

The following diagram shows an example SaaS ISV platform landing zone hierarchy with the following characteristics:

- The ISV keeps all their platform components in a single Azure subscription, instead of [splitting them into multiple platform management groups](#platform-management-group).
- There is only one [workload landing zone management group](#workload-landing-zones-management-group).
- The workload landing zone includes [environment-specific management groups](#workload-landing-zones-management-group) for organizing subscriptions and assigning different policies and roles.
- The ISV didn't include the management groups for [decommissioned and sandbox subscriptions](#decommissioned-and-sandboxes-management-groups).

:::image type="complex" source="./media/isv-landing-zone/isv-landing-zone-example-1.svg" alt-text="Diagram that shows a minimal ISV landing zone hierarchy." lightbox="./media/isv-landing-zone/isv-landing-zone-example-1.svg" border="false":::
    The diagram shows one product hierarchy with Platform and Workload landing zones branches. Microsoft Entra tenant connects through Tenant root group to Contoso-SaaS-product. Platform (shared services) contains subscription Platform-01. Workload landing zones (workload archetypes) contains workload landing zone-01, labeled Regular stamps, with Azure Policy.

    Regular stamps branches to Testing and Staging management groups, plus Production. A dashed shaded area encloses the three environment groups. Each group has Azure Policy. Testing contains test-01 and Staging contains stg-01. Production contains prod-01 and prod-N. An annotation points to the environment groups and limits their use to ISVs that need many subscriptions for the same subsystem with specific policies and role-based access control per environment. A warning states that these groups aren't recommended for regular customers.
:::image-end:::

#### Comprehensive example

The following diagram shows an example SaaS ISV Azure landing zone hierarchy with the following characteristics:

- The Azure landing zone has complete platform-level separation between a few different SaaS products (**Contoso SaaS Product 01** and **Contoso SaaS Product 02**), each with their own platform.
- The ISV [splits platform components into separate management groups and subscriptions](#platform-management-group). **Management and DevOps** and **Security** have dedicated groups. **Identity** and **Connectivity** also have dedicated groups.
- There are two [workload landing zone management groups](#workload-landing-zones-management-group) (**Regular stamps** and **PCI-DSS**).
- The workload landing zone includes [environment-specific management groups](#workload-landing-zones-management-group) for organizing the subscriptions and assigning different policies and roles.
- The ISV included the management groups for [decommissioned and sandbox subscriptions](#decommissioned-and-sandboxes-management-groups).

:::image type="complex" source="./media/isv-landing-zone/isv-landing-zone-example-2.svg" alt-text="Diagram that shows a comprehensive ISV landing zone hierarchy." lightbox="./media/isv-landing-zone/isv-landing-zone-example-2.svg" border="false":::
    The diagram shows two product hierarchies under one Microsoft Entra tenant and Tenant root group. Contoso-SaaS-product expands into Platform and Landing zones, plus Decommissioned and Sandboxes. Platform branches to Management DevOps with subscription mgt-sub1 and Security with sec-sub1. Identity has id-sub1 and Connectivity has cnt-sub1. The second product, Contoso-SaaS-product-02, connects to a box labeled Separate platform landing zone and workload landing zones, with an ellipsis below. Workload landing zones contains workload landing zone-01, labeled Regular stamps, and Workload landing zone-02, labeled PCI-DSS. Both have Azure Policy. An ellipsis below PCI-DSS omits its details. Regular stamps branches to Testing with test-01 and Staging with stg-01, plus Production with prod-01 and prod-N. Each environment group has Azure Policy. A dashed shaded area encloses those groups. An annotation points to that area and limits environment-specific groups to ISVs that need many subscriptions for the same subsystem with specific policies and role-based access control per environment. A warning states that these groups aren't recommended for regular customers.
:::image-end:::

## Next steps

* If you're building a multitenant solution, learn more about [architecting multitenant solutions on Azure](/azure/architecture/guide/multitenant/overview).
* Learn [what is an Azure landing zone](index.md).
* Learn about [Azure landing zone design areas](design-areas.md).
