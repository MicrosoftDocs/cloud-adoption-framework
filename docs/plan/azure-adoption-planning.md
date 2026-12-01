---
title: Planning for Azure adoption
description: Learn how to plan for Azure adoption by establishing a cloud operating model, assigning responsibilities, managing finances, and developing organizational capabilities.
#customer intent: As a decision maker, I want to prepare my organization to adopt Azure by defining how we will manage cloud operations, assign accountability, fund adoption, and develop the capabilities needed for success.
author: stephen-sumner
ms.author: pnp
ms.date: 11/20/2026
ms.topic: concept-article
ai-usage: ai-assisted
---

# Planning for Azure adoption

*This article helps you prepare your organization for cloud adoption.*

Cloud adoption planning establishes the organizational capabilities needed to execute your cloud strategy. It defines how your organization will manage Azure, assign accountability, and fund cloud adoption.

**Outcome**: By the end of planning, your organization should have an agreed cloud operating model, documented accountability for cloud activities, and a financial management approach. It should also have a plan to close capability gaps before production adoption.

## 1. Operating model

*How should we structure our people to manage the Azure cloud environment?* A cloud operating model defines how your organization distributes management responsibilities and decision-making authority across its Azure environment. 

Shared management is the recommended model. It separates responsibility for the shared Azure platform from responsibility for individual workloads. This separation helps organizations maintain consistent standards and gives workload teams the independence needed to deliver business value.

- **Platform**: Under this model, a platform team manages the platform landing zone. The team implements organizational policies through platform controls and manages any shared platform resources. These resources can include centralized connectivity or security monitoring services.

- **Workloads**: Workload teams manage their own resources within the approved platform standards. They should make workload-specific decisions without requiring central approval for routine activities.

- **Other operating models**: Small organizations with a few workloads sometimes run everything from one central team. That approach is simpler at first, but it becomes a bottleneck as the number of workloads grows. Large or highly regulated organizations sometimes give business units their own platform teams. That approach gives more autonomy, but standards drift unless governance stays central.

## 2. Responsibilities 

*How should we assign Azure responsibilities?* Your operating model defines how teams work together. Accountability establishes who owns decisions and who must ensure that required activities happen. The following sections identify the responsibilities that your organization must account for.

### 2.1 Azure 

*Who should be accountable for Azure adoption?* Your organization should assign overall accountability for Azure adoption to someone with authority to align cloud investments with business objectives.

This individual should oversee progress against the cloud strategy and ensure that Azure investments deliver the intended business outcomes. They should also participate in decisions about Azure commercial arrangements, such as a Microsoft Customer Agreement or using a cloud solution provider.

Overall accountability shouldn't replace the operational accountability assigned to individual teams. It should provide a clear escalation point when decisions require organization-wide authority.

### 2.2 Financial management and FinOps

*How should we assign financial management responsibilities?* Azure uses consumption-based pricing, so financial management requires ongoing coordination between financial management and the teams that consume Azure resources. The following decisions establish the financial foundation for adoption.

#### 2.2.1 Financial planning

*What will Azure cost?* You need an agreed initial budget with documented assumptions and a process for updating forecasts. Estimates should distinguish known costs from uncertain consumption.

Platform and workload teams should provide estimates based on their planned resource requirements. Financial management should consolidate these estimates into an Azure budget and account for expected adoption growth. [Azure Pricing resources](https://azure.microsoft.com/pricing/) can help teams estimate service costs. Estimates should reflect expected consumption and applicable commercial pricing.

Moving from on-premises infrastructure to Azure can also change financial obligations. Your organization should account for the following:

- **Accounting and taxes**: Azure consumption generally shifts spending from capital expenditures to operating expenses. Financial management should review the accounting treatment and potential tax implications, including whether expenses qualify for immediate deductions rather than depreciation. The applicable treatment depends on local tax laws and accounting requirements.

- **Existing contracts**: Your organization should review infrastructure maintenance and support contracts for services moving to Azure. Contract changes should align with migration schedules to avoid unnecessary overlapping costs or premature termination fees.

Azure spending changes as workloads scale and consumption patterns evolve. Financial management should therefore review forecasts regularly and adjust budgets rather than depend entirely on annual allocations.

Azure spending changes as workloads scale and consumption patterns evolve. Financial planning should therefore include regular forecast updates rather than depend entirely on annual budget allocations.

#### 2.2.2 Billing access 

*How will we access the information needed to manage Azure spending?* Your organization should establish access to billing information and Azure consumption data before significant spending begins.

- **Finance access**: Finance should be able to review total Azure spending. Workload owners should be able to identify their consumption. The organization should have a reliable process for reconciling reported costs with invoices.

- **Azure platform team**: The Azure platform team should coordinate the technical access needed for cost reporting. Financial management should have visibility into total Azure spending. Workload owners should have access to costs within their areas of responsibility.

- **Finance tooling**: [Microsoft Cost Management](/azure/cost-management-billing/costs/overview-cost-management) provides cost analysis and budget monitoring capabilities. It also supports cost reporting and exports.

#### 2.2.3 Azure funding

*Who pays for Azure?* Your organization should decide how it will fund shared platform services and workload consumption. Three approaches are common:

- **Central funding**: A central budget funds Azure consumption. This approach simplifies initial adoption and works when the organization manages technology spending centrally. It can weaken accountability if consuming teams can't see their costs.

- **Distributed funding**: Business units or workload owners fund their own consumption. This approach connects spending to business decisions. It requires reliable cost attribution and established budget ownership.

- **Combined funding**: A central budget funds shared platform capabilities. Workload owners fund their own consumption. This approach supports common investments and workload-level accountability. It's a practical starting point for many organizations.

Your organization should choose a funding approach that reflects its existing financial structure. Shared platform costs require an explicit funding decision even under distributed funding. Otherwise, essential common services might lack an accountable budget owner.

#### 2.2.4 Cost allocation

*How should we allocate the costs?* Your organization should also decide how it will attribute Azure costs to consuming teams.

Cost allocation establishes which business unit or workload is responsible for spending. It should account for shared services and costs that you can't attribute directly to an individual workload. Two common approaches are available:

- **Showback**: Teams receive reports showing their Azure consumption without transferring costs to their budgets. This approach establishes visibility and encourages accountability without changing financial accounting processes.

- **Chargeback**: The organization assigns Azure costs to the budgets of consuming teams. This approach provides stronger financial accountability but requires reliable cost attribution and established accounting processes.

Showback is a practical starting point for organizations without established chargeback processes. Organizations can introduce chargeback once they can reliably attribute costs to consuming teams. 

For more information, see [Introduction to cost allocation](/azure/cost-management-billing/costs/cost-allocation-introduction).

#### 2.2.5 FinOps

*What process should we use to manage cloud spend?* Financial management doesn't end when you establish budgets and funding arrangements. Your organization should establish ongoing FinOps practices that connect Azure spending to business value. These practices should involve financial management and the teams responsible for consumption.

At a minimum, the organization should establish the following:

- **Financial reviews**: Regular reviews should compare actual spending with forecasts and investigate significant differences. Workload owners should participate in decisions that affect their consumption.

- **Cost optimization**: Teams should regularly identify opportunities to improve efficiency. Optimization should consider business value rather than focus exclusively on reducing spending.

- **Financial accountability**: Each area of Azure consumption should have an accountable owner. Owners should understand their spending and have a process for addressing unexpected consumption.

Organizations with established FinOps practices should extend them to Azure. Organizations without these practices should begin with cost visibility and regular reviews before introducing more advanced processes.

The [FinOps Framework](/cloud-computing/finops/framework/finops-framework) provides a structured approach to financial accountability and continuous improvement.

### 2.3 Operational processes

*What should our processes look like to support Azure and who should own them?* Your organization should establish accountability for the processes that govern and protect its Azure environment. It should also ensure that Azure services receive the operational support required by the business.

Existing organizational processes should extend to Azure where they meet cloud requirements. New processes are necessary when existing capabilities cannot address Azure-specific risks or operating requirements. The following functions require clear accountability.

#### 2.3.1 Governance

*What are the cloud governance responsibilities we must account for and who should be accountable?* Cloud governance establishes the organizational policies that control acceptable Azure usage and manage cloud-related risks.

- **Responsibilities**: Your organization should assign accountability for assessing cloud risks and defining governance policies. This function should also oversee compliance and maintain an exception approval process.

- **Ownership**: Existing governance functions can extend their scope to Azure. Organizations without established governance should assign this responsibility before production adoption.
The governance function should define organizational requirements. 

- **Implementation**: Governance ownership should remain distinct from technical enforcement. The Azure platform team should translate approved policies into technical controls where automation is possible. Workload teams remain responsible for compliance within their environments. This separation helps ensure that organizational requirements guide platform controls rather than allowing platform implementation choices to determine policy.

For help with this process, see [Governance](/azure/cloud-adoption-framework/govern/build-cloud-governance-team).

#### 2.3.2 Security

*What are the cloud security responsibilities we must account for and who should be accountable?* Your organization should assign accountability for protecting its Azure environment and responding to security threats.

- **Responsibilities**: Security responsibilities should cover organizational security standards and security operations. They should also establish how security incidents are handled across the Azure platform and workloads. Your security incident processes should identify who investigates incidents and who coordinates responses across teams.

- **Ownership**: Existing security functions should extend their processes to Azure where practical. Organizations without established security capabilities should identify the required functions and assign ownership before production adoption.

- **Implementation**: The security function should establish security requirements and oversee risk management. The Azure platform team should implement applicable platform security controls. Workload teams should remain accountable for security within their workloads.

For help with this process, see [Security](/azure/cloud-adoption-framework/secure/overview).

#### 2.3.3 Management

*What are the cloud management responsibilities we must account for and who should be accountable?* Your organization should assign accountability for the ongoing management of its Azure environment.

- **Responsibilities**: Management responsibilities should cover resource administration and operational monitoring. They should also include change management and business continuity. Operational accountability should include support coverage and escalation procedures. These arrangements should reflect the business importance of the services being supported.

- **Ownership**: Existing IT operations processes can extend to Azure where they support cloud operating requirements. Organizations without established operational processes should define minimum procedures before production adoption. 

- **Implementation**: Under shared management, the platform team should manage shared platform resources and their operational health. Workload teams should manage their own workloads. The organization should establish coordination procedures for incidents or changes that affect both.

For help with this process, see [Management](/azure/cloud-adoption-framework/manage/ready-cloud-operations).

### 2.4 Technology environments

*What are the technology responsibilities we must account for and who should be accountable?* Technology environments include the platforms and workloads that support your organization's technology services. Your organization should assign accountability for each technology environment and establish clear ownership of shared capabilities. The following sections cover the main responsibilities.

#### 2.4.1 Azure platform

*What are Azure platform responsibilities? How should we assign them?* The platform team should manage the common capabilities needed across the Azure environment through the platform landing zone. Its responsibilities should include the following areas.

- **Platform governance**: The platform team should translate approved organizational policies into Azure controls where automation is possible. It should manage the Azure resource hierarchy and enforce applicable standards by using tools like Azure Policy.

- **Centralized, shared platform resources**: The platform team should manage centralized resources that support multiple workloads. These resources can include shared networking services and centralized monitoring capabilities. Not every Azure environment requires the same shared services. The platform should provide capabilities based on organizational and workload requirements.

- **Workload landing zone distribution**: The platform team should provide a repeatable process for provisioning governed Azure subscriptions to workload teams. This process should apply approved standards automatically where possible. Teams should be able to deploy compliant resources without unnecessary central approvals.

- **Dependency management**: The platform team should establish a process for requesting shared capabilities and managing dependencies between platform and workload resources. This process should define how teams coordinate changes that affect shared services.

- **Exception process**: Some workloads require exceptions to platform standards. The organization should define who can approve exceptions and which risks require governance or security review. The platform team should implement approved exceptions and maintain their visibility.

Your organization should ensure that the platform team has sufficient authority to manage shared capabilities. It should not become an approval bottleneck for routine workload activities.

For more information, see What is an [Azure landing zone?](/azure/cloud-adoption-framework/ready/landing-zone)

#### 2.4.2 Azure workloads

*What are Azure workload responsibilities? How should we assign them?* Each Azure workload should have an accountable owner and a team responsible for its deployment and ongoing operation. Workload responsibilities should include the following areas:

- **Workload ownership**: Workload teams should manage their Azure resources within approved organizational standards. They should ensure that workloads meet operational requirements and remain compliant with applicable policies.

- **Workload autonomy**: Workload teams should make workload-specific decisions within approved budgets and standards. Routine compliant activities shouldn't require central approval.

- **Coordination**: Workload teams should use established processes to request shared platform capabilities and report dependencies. They should escalate requirements that can't be met within existing standards.

Your organization should verify that every workload has an accountable owner before production deployment. Shared management shouldn't create uncertainty about who responds when a workload experiences a problem.

#### 2.4.3 Enterprise integration

*What are enterprise integration responsibilities? How should we assign them?* Enterprise integration occurs when Azure workloads or resources connect to other enterprise systems. These systems include on-premises workloads and workloads in other clouds. They also include SaaS platforms such as Microsoft 365 or Microsoft Fabric.

Each system's team should remain responsible for securing its environment and establishing integration standards.

Azure platform and workload teams should follow those standards and remain responsible for their side of each integration. Both teams should coordinate changes that could affect connected systems and establish clear responsibilities for resolving integration failures.

## 3. Skilling

*What capabilities should we have to be successful in Azure?* Cloud adoption requires the knowledge and support capabilities needed to establish and operate Azure. Your organization should assess existing expertise against the responsibilities defined in its operating model.

### 3.1 Azure skills needed

*What Azure skills should we have?* The goal isn't to make every team an Azure expert. Each team should have sufficient expertise to fulfill its responsibilities and know where to get assistance.

- **Azure platform skills**: The platform team needs expertise in Azure administration and platform automation. It should understand the services required to manage the platform landing zone and support workload teams. The organization should identify gaps in its ability to establish and maintain these capabilities. The [Azure landing zone guidance](/azure/cloud-adoption-framework/ready/landing-zone) provides the architectural foundation for platform planning.

- **Azure workload skills**: Workload teams need the skills required to deploy and operate their workloads on Azure. Their expertise should reflect the services they plan to use. Teams should understand organizational standards and know how to get platform support. The [Azure Well-Architected Framework](/azure/well-architected/) and [Azure Architecture Center](/azure/architecture/) provide workload design guidance.

- **Azure financial management skills**: Financial management and FinOps practitioners need to understand consumption-based pricing and Azure cost reporting. They should be able to interpret spending trends and support forecasting. [Microsoft Cost Management](/azure/cost-management-billing/costs/overview-cost-management) provides reporting capabilities. [Azure Pricing](https://azure.microsoft.com//pricing/) provides pricing information and tooling.

The skills assessment should identify which capabilities already exist and which require development. Critical gaps should have an accountable owner and a plan for resolution.

### 3.2 Training 

*How should we acquire Azure skills?* Your organization should establish targeted learning plans for critical skill gaps. Training priorities should reflect planned Azure adoption and operational responsibilities rather than certification targets alone.

[Microsoft Learn training](/training/) provides learning resources. [Microsoft Credentials](/credentials/) can help validate knowledge and practical skills.

Hands-on experience should supplement formal training. You should have the platform team create [sandbox environments](/azure/cloud-adoption-framework/ready/considerations/sandbox-environments) for learning and experimentation without affecting production systems. Your organization should allocate time for continued learning and periodically reassess capability gaps as Azure adoption evolves.

## 4. Support

*When should we get external expertise?* Before production adoption, your organization should know who will support each critical Azure capability and how that support will be maintained.

Your organization should determine which capability gaps require external assistance.
Microsoft specialists or qualified partners can accelerate readiness when internal expertise is limited or adoption timelines are compressed.

External expertise is particularly useful when the organization needs to establish its initial Azure platform or address specialized requirements. Your organization should decide whether external assistance is temporary or part of its ongoing operating model.

- **Temporary assistance**: External specialists can help establish capabilities and transfer knowledge to internal teams. This approach works when the organization intends to manage Azure independently.

- **Ongoing managed services**: A qualified provider can operate selected Azure capabilities when the organization does not intend to maintain the required expertise internally. This approach requires clear service expectations and oversight.

Your organization should retain accountability for its Azure environment regardless of who performs the work. External engagements should define responsibilities and expected outcomes. Temporary engagements should include knowledge transfer and a transition plan. Ongoing arrangements should establish service levels and escalation procedures.

## Next step

> [!div class="nextstepaction"]
> [Architecture](../ready/landing-zone/index.md)
