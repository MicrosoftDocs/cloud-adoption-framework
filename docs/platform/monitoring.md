---
title: Azure platform monitoring
description: Learn how platform teams monitor shared services, establish health commitments, configure alerts, and model the health of platform capabilities.
#customer intent: As a member of the platform team, I want to monitor the shared services we provide, establish health commitments, and use alerts and health models to detect problems and assess their impact on dependent workloads.
ms.custom: platform engineering, platform monitoring
author: stephen-sumner
ms.author: pnp
ms.date: 12/09/2026
ms.topic: concept-article
ai-usage: ai-assisted
---

# Azure platform monitoring

*This article helps platform teams decide how to monitor shared platform services and assess their health.*

Platform landing zones provide shared services that workload landing zones depend on. Problems with these services can affect multiple workloads. Platform teams need to identify resource failures and determine whether those failures affect the services they provide.

**Outcome:** A monitoring approach that detects platform resource problems and determines whether shared services meet their commitments to workload teams.

## 1. Platform services and dependencies

*Which shared platform services and supporting resources do we need to monitor?*

Platform teams should identify the services they provide to workload teams and the resources that support those services. This inventory establishes the scope of platform monitoring and helps the platform team understand the impact of resource failures.

The following table shows common platform services and their supporting Azure resources.

| Platform service | Supporting resources | Purpose |
|---|---|---|
| Network connectivity | [Azure ExpressRoute](/azure/expressroute/monitor-expressroute), [Azure VPN Gateway](/azure/vpn-gateway/monitor-vpn-gateway), [Azure Firewall](/azure/firewall/monitor-firewall), [Azure DDoS Protection](/azure/ddos-protection/monitor-ddos-protection), [Azure Virtual Network](/azure/virtual-network/monitor-virtual-network), [Azure Virtual WAN](/azure/virtual-wan/monitor-virtual-wan) | Provides connectivity between workloads and required destinations. |
| Domain name resolution | [Azure Private DNS zones](/azure/dns/monitor-dns) and DNS resolution infrastructure | Enables workloads to resolve required names. |
| Identity services | Active Directory Domain Services (AD DS) virtual machines or [Microsoft Entra Domain Services](/entra/identity/domain-services/check-health) | Provides authentication and authorization for workloads that depend on domain services. |
| Secrets and key management | [Azure Key Vault](/azure/key-vault/general/monitor-key-vault) | Provides access to shared secrets and cryptographic keys where the platform operates these services. |
| Monitoring | Azure Monitor [Log Analytics workspaces](/azure/azure-monitor/logs/monitor-workspace) and [data collection](/azure/azure-monitor/data-collection/data-collection-monitor) infrastructure | Collects telemetry needed to monitor platform operations. |
| Security monitoring | [Microsoft Sentinel](/azure/sentinel/health-audit) and syslog collectors | Collects and analyzes security data across the platform landing zone and workload landing zones. |
| Shared compute and storage | [Azure Virtual Machines](/azure/virtual-machines/monitor-vm), [Azure Bastion](/azure/bastion/monitor-bastion), and [Azure Storage accounts](/azure/storage/blobs/monitor-blob-storage) | Supports platform-hosted services and management infrastructure. |

The platform team should include only the services and resources it operates. Not every platform landing zone provides every service in this table.

The inventory should also identify external dependencies and the workload landing zones that depend on each service. This information helps the platform team assess the potential impact of a failure.

## 2. Platform health commitments

*What level of service must the platform provide to workload teams?*

Platform teams establish commitments for the shared services they provide. These commitments define the expected service behavior and establish a basis for monitoring platform health.

For example, a network connectivity commitment might establish that workloads can reach required on-premises destinations securely, reliably, and within a fixed latency tolerance. A name resolution commitment might establish that workloads can resolve required private DNS names.

Each commitment should identify:

- **Expected service behavior:** What the service must provide to workload teams.

- **Measurable expectations:** How the platform team determines whether the service operates as expected.

- **Acceptable degradation:** Which conditions allow the service to continue operating with reduced capability.

- **Service dependencies:** Which resources and external services support the commitment.

Commitments should reflect the needs of dependent workloads and the capabilities of the platform architecture. They can be expressed in service-level objectives and inform operational response expectations.

The platform team should use these commitments to determine which resource conditions require alerts and how to model the health of its shared services.

## 3. Platform alerting

*Which resource conditions require alerts, and how should we respond?*

Resource-level alerts help platform teams detect problems that require investigation or corrective action. Alert selection should reflect the purpose of each resource and its contribution to a shared platform service.

### Common platform alerts

The following table identifies common platform resources and alerting considerations. These considerations reflect the types of signals used in baseline monitoring. They aren't prescribed alert rules or universal thresholds.

| Platform component | Alerting considerations |
|---|---|
| **[Azure ExpressRoute](/azure/expressroute/monitor-expressroute#alerts)** | Circuit availability, connection status, and bandwidth utilization. |
| **[Azure VPN Gateway](/azure/vpn-gateway/monitor-vpn-gateway#alerts)** | Tunnel bandwidth, tunnel ingress and egress, and BGP peer status. |
| **[Azure Firewall](/azure/firewall/monitor-firewall#alerts)** | Firewall health, throughput, and traffic processing failures. |
| **[Azure Virtual Network](/azure/virtual-network/monitor-virtual-network#alerts)** | Connectivity failures and changes that affect network access. |
| **[Azure Virtual WAN](/azure/virtual-wan/monitor-virtual-wan#alerts)** | Hub connectivity, tunnel availability, and routing conditions. |
| **[Azure Monitor Log Analytics workspace](/azure/azure-monitor/logs/log-analytics-workspace-health##view-log-analytics-workspace-health-and-set-up-health-status-alerts)** | Ingestion failures and unexpected reductions in telemetry volume. |
| **[Azure Private DNS zone](/azure/dns/monitor-dns#use-azure-monitor-alerts-to-notify-you-of-issues)** | Changes to DNS records and virtual network links. Use resolution checks where required to detect service failures. |
| **[Azure Key Vault](/azure/key-vault/general/alert)** | Service availability, failed requests, and throttling. |
| **[Azure Virtual Machine](/azure/azure-monitor/vm/monitor-virtual-machine-alerts)** | Availability, resource utilization, and disk performance. |
| **[Azure Bastion](/azure/bastion/monitor-bastion#use-azure-monitor-alerts-to-notify-you-of-issues)** | Communication status and resource utilization. |
| **[Azure Storage account](/azure/storage/blobs/monitor-blob-storage#alerts)** | Availability, transaction failures, latency, and capacity utilization. |
| **[Azure DDoS Protection](/azure/ddos-protection/alerts)** | Attack status on protected public IP addresses and virtual networks. |
| **[Microsoft Entra Domain Services](/entra/identity/domain-services/check-health#understand-monitors-and-alerts)** | Managed domain health. |
| **[Microsoft Sentinel](/azure/sentinel/health-audit)** | Data connector failures, analytics rule failures, and automation rule failures. |

The platform team should validate available monitoring signals for each resource type. Some conditions require [diagnostic logs](/azure/azure-monitor/data-collection/diagnostic-settings) or additional monitoring rather than native [metric alerts](/azure/azure-monitor/alerts/alerts-types#metric-alerts). Start with the [platform provided metrics](/azure/azure-monitor/reference/metrics-index) and [resource logs](/azure/azure-monitor/reference/logs-index) before creating custom telemetry signals.

### Alerting approach

Platform teams should apply the following practices:

- **Actionable conditions**: Alerts should identify resource failures or degradation that require an operational response. Avoid alerts that don't lead to meaningful action.

- **Alert thresholds**: Thresholds should reflect expected behavior and operational requirements. Platform teams should validate them against observed conditions.

- **Severity and ownership**: Alert severity should reflect the required response. Notifications should reach the team responsible for the affected resource.

- **Azure service incidents**: Platform teams should use [Azure Service Health](/azure/service-health/overview) for relevant service incidents and planned maintenance. [Azure Resource Health](/azure/service-health/resource-health-overview) can identify resource availability problems where supported.

- **Consistent deployment**: Platform teams should use repeatable deployment methods to maintain alert configurations across subscriptions and environments.

- **Alert effectiveness**: Platform teams should review false positives and missed incidents. They should adjust alerts as operational requirements change.

[Azure Monitor alerts](/azure/azure-monitor/alerts/alerts-overview) provide resource-level detection and notification capabilities. [Action groups](/azure/azure-monitor/alerts/action-groups) support notifications and automated responses.

## 4. Platform health modeling

*How do we determine whether shared platform services meet their commitments?*

Platform teams should establish health models for production platform services. Resource-level alerts identify problems, but they don't always indicate whether a shared service meets its commitments. For example, a redundant connection might fail without disrupting connectivity for dependent workloads.

Health models should represent the [platform services and dependencies](#1-platform-services-and-dependencies) you identified. The platform team should use its commitments to define service health and select signals that indicate whether each commitment is being met.

- **Health model scope**: Health modeling should focus on reliability and performance concerns. Commitments such as security or cost are best handled outside of a health model.

- **Health states**: Each model should define what healthy, degraded, and unhealthy mean for the service. A failed redundant connection might indicate degraded health. Loss of required connectivity might indicate unhealthy service.

- **Service dependencies**: Models should account for the resources that support each service. They should distinguish failures that reduce resilience from failures that disrupt service.

- **Health signals**: Models should use relevant metrics or logs to assess service health. Some commitments might require additional connectivity checks.

- **Health notifications**: Platform teams should monitor significant health changes and determine their effect on dependent workload landing zones.

[Azure Monitor health models](/azure/azure-monitor/health-models/overview) provide an Azure-native option for combining monitoring signals into a service health assessment. Health models complement resource-level alerts. Alerts identify conditions that require action. Health models help platform teams determine whether those conditions affect their commitments to workload teams.

## 5. Monitoring validation and maintenance

*How do we ensure our alerts and health models remain reliable?*

Platform monitoring should remain effective as shared services and their dependencies change. Platform teams should incorporate monitoring into their deployment and operational processes.

- **Alert validation**: Platform teams should test alert conditions and confirm that notifications reach the responsible teams.

- **Service health validation**: Health models should accurately represent service degradation and failures, including scenarios involving redundant components.

- **Telemetry availability**: Monitoring should detect interruptions in data collection. Missing telemetry shouldn't automatically indicate healthy operation.

- **Monitoring maintenance**: Platform teams should update alerts and health models when platform resources or service dependencies change.

- **Commitment reviews**: Platform teams should reassess monitoring requirements when they introduce new services or change their commitments to workload teams.

Monitoring validation should confirm that the platform team can detect resource problems and understand their effect on shared services.

## Next step

> [!div class="nextstepaction"]
> [Platform business continuity and disaster recovery](/azure/cloud-adoption-framework/ready/landing-zone/design-area/management-business-continuity-disaster-recovery)