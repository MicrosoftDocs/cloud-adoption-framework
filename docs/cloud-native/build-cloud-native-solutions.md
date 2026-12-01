---
title: Build cloud-native solutions
description: Learn to build resilient cloud-native Azure solutions using best practices for development, testing, CI/CD, and monitoring to create production-ready applications at scale.
author: stephen-sumner
ms.author: pnp
ms.date: 08/01/2025
ms.topic: concept-article
---

# Build cloud-native solutions

After planning, build and configure the solution in a development environment. Follow best practices and ensure quality through testing. A cloud-native solution uses scalable, resilient, and observable architecture patterns to maximize the benefits of Azure services. Building in a nonproduction environment with strong testing and automation practices ensures quality and readiness for production deployment.

## Develop new cloud-native solutions

Cloud-native development requires a structured approach that integrates quality practices from the start. This guidance helps you build reliable, secure, and scalable solutions through proven development practices.

### Apply Well-Architected Framework principles during development

A cloud-native solution benefits from applying Well-Architected Framework (WAF) principles. The [Well-Architected Framework](/azure/well-architected/pillars) provides principles for effective cloud-native development. Integrate these five pillars to create robust applications that perform well in production.

### Develop solutions in a nonproduction environment

1. **Create development environments that mirror production configurations.** Set up nonproduction environments (development, test, QA) that closely mirror production. The closer your test environments are to production, the more confidence you have that things work upon release. This approach is especially important when adding new features to an existing workload.

2. **Use realistic datasets that represent production data volumes.** Test with data that matches the size and complexity of production workloads. Large datasets expose performance bottlenecks and scaling issues that small test datasets miss. Anonymize production data or generate synthetic data that preserves the statistical properties of real data.

3. **Implement cost controls for nonproduction environments.** Use Azure DevTest Labs or resource scheduling to automatically start and stop resources when not in use. Apply appropriate service tiers for development workloads and implement spending limits to prevent unexpected costs while maintaining testing effectiveness.

For more information, see [Configure test environment](/azure/well-architected/performance-efficiency/performance-test#configure-the-test-environment) in WAF.

### Implement changes using source control and CI/CD

1. **Store all code and configuration in a Git repository.** Track application code, infrastructure templates, deployment scripts, and configuration files in version control. This practice provides a complete history of changes and enables collaboration among team members.

2. **Break development work into small, frequent commits.** Complete feature development in small increments that can be merged and tested independently. This approach reduces integration conflicts and makes it easier to identify the source of issues when they occur.

3. **Automate builds and tests on every code change.** Configure CI/CD pipelines that automatically compile code, run tests, and deploy to nonproduction environments when changes are committed. Fast feedback loops help developers catch and fix issues quickly.

4. **Use feature flags to control the release of new functionality.** Implement feature toggles that allow you to deploy code to production while keeping new features disabled until they're ready for users. This strategy separates deployment from release and enables safer, more controlled rollouts.

### Implement monitoring during development

1. **Integrate Azure Monitor and Application Insights into your application code.** Add monitoring data collection to track key performance metrics, user interactions, and system health indicators. Configure these tools during development to ensure they work correctly before production deployment.

2. **Implement structured logging throughout your application.** Use consistent log formats and include contextual information like user IDs, request IDs, and business process identifiers. Structure your logs as JSON objects to enable powerful querying and analysis capabilities.

3. **Configure alerts for key metrics and failure conditions.** Set up proactive monitoring that notifies you when error rates increase, response times degrade, or business metrics fall outside expected ranges. Define alert thresholds based on your service level objectives and business requirements.

4. **Create dashboards that provide visibility into system performance.** Build monitoring dashboards that show the health of your application, infrastructure, and business processes. Include metrics that matter to both technical teams and business stakeholders to enable data-driven decisions.

For more information, see [Design a monitoring system](/azure/well-architected/operational-excellence/observability) and [Instrument an application](/azure/well-architected/operational-excellence/instrument-application) in WAF.

### Validate cloud-native solutions with testing

Comprehensive testing validates that your solution meets business requirements and performs reliably under real-world conditions. Each type of testing serves a specific purpose in ensuring solution quality.

1. **Execute end-to-end functional testing to verify business workflows.** Test complete user scenarios from authentication through transaction completion using realistic data and interactions. Validate that new features work correctly and that existing functionality remains intact after changes. Run regression tests to catch unintended side effects.

2. **Conduct user acceptance testing with business stakeholders.** Engage actual users or business representatives to validate that the solution meets their needs and expectations. Have them test key scenarios in a UAT environment and provide feedback on usability and functionality. Obtain formal approval from stakeholders before proceeding to production deployment.

3. **Perform load testing under realistic conditions to validate performance.** Use [Azure Load Testing](/azure/app-testing/load-testing/overview-what-is-azure-load-testing) to simulate expected user volumes and data throughput. Test at peak load levels and beyond to identify performance bottlenecks and scaling limits. Measure response times, throughput, and resource utilization to ensure your solution meets performance requirements.

4. **Execute security and compliance testing to identify vulnerabilities.** Run automated security scans on application code, container images, and infrastructure configurations. Use Microsoft Defender for Cloud to check for security misconfigurations and compliance violations. Address high-risk vulnerabilities before deployment and implement compensating controls for accepted risks.

5. **Resolve critical issues before production deployment.** Treat testing phases as quality gates that must be passed before proceeding. Fix performance issues that prevent meeting service level agreements, resolve security vulnerabilities that pose significant risk. Address functional defects that affect core business processes. Document known low-priority issues with plans for future resolution.

6. **Maintain automated unit and integration test suites.** Create comprehensive automated tests that validate individual components and their interactions with external dependencies. Run these tests as part of your CI/CD pipeline and after every bug fix to prevent regressions. A robust automated test suite enables confident continuous delivery in cloud-native environments.

## Create reusable infrastructure

Once your modernized solution passes all tests in the nonproduction environment, capture the infrastructure setup and configurations as code so you can easily replicate them in production and future environments. Reusable infrastructure means using infrastructure-as-code (IaC) templates and automation for consistency and speed.

1. **Create IaC templates for proven configurations.** Take the final architecture of your test environment (which mirrors what you want in production) and codify it. Use [Bicep](/azure/azure-resource-manager/bicep/overview), [Terraform](/azure/developer/terraform/overview), or [Azure Resource Manager templates](/azure/azure-resource-manager/templates/overview) to define your infrastructure. Parameterize these templates so you can reuse them for different stages, like dev, test, and production, with small tweaks like names or sizes. This setup ensures that the production environment you create matches what you tested. It avoids human error in manually clicking around the Azure portal to create resources. It also means if you ever need to recreate the environment, like for disaster recovery or deploying to new regions, you have the infrastructure deployment ready. For more information, see [CAF Manage - Manage code-based deployments](/azure/cloud-adoption-framework/manage/administer#manage-code-deployments).

2. **Store templates in version control.** Check your infrastructure code into a Git repository (alongside the application code or in a separate repo). Use [GitHub](https://docs.github.com/repositories) or [Azure DevOps](/azure/devops/repos/get-started/) to manage IaC assets with proper version control. Version control enables code reviews, supports team collaboration, and encourages template reuse across projects. This approach provides complete traceability for infrastructure changes and supports rollback capabilities when issues occur.

3. **Automate dependency installation and configuration.** Create scripts or pipeline tasks to deploy these templates and also handle any required configuration or seeding tasks. Use [Azure Pipelines](/azure/devops/pipelines/), [GitHub Actions](https://docs.github.com/actions) to run deployment jobs that take the IaC template and deploy to a target subscription or resource group.
Automate installing app dependencies, configuring settings, and [secrets management](/azure/key-vault/general/basic-concepts). The goal is one-click (or one-command) environment setup: from nothing to a fully running environment that matches what you tested.

4. **Test the IaC and automation end-to-end.** Use a separate Azure subscription or resource group as a sandbox and practice deploying your entire environment from scratch by using your templates and scripts. Test that your IaC templates, pipelines, and scripts can create the complete infrastructure stack from nothing. Test different deployment scenarios including initial deployment, configuration updates, and rollback procedures to confirm the automation works correctly.

For more information, see [Design a workload development supply chain](/azure/well-architected/operational-excellence/workload-supply-chain) and [Infrastructure as code](/azure/well-architected/operational-excellence/infrastructure-as-code-design) in WAF.

## Create deployment documentation

Even with automation, good documentation around deployments is crucial for audit, onboarding new team members, and future maintenance. Deployment documentation should cover configurations, procedures, and rollback steps in human-readable form.

1. **Document configuration settings and steps.** Record all environment-specific settings, connection strings, service endpoints, and security configurations in accessible documentation. Include step-by-step deployment instructions, prerequisite requirements, and post-deployment validation steps. This documentation enables consistent deployments and supports troubleshooting when issues occur. If a new engineer needs to deploy, they can read this document and follow along or understand the pipeline's output.

2. **Update rollback and recovery procedures.** After you complete your tests, formalize steps to revert changes when deployment issues occur. Include rollback triggers, data backup and restoration procedures, and recovery validation steps. Test rollback and recovery procedures regularly to ensure they work correctly when needed. This preparation reduces downtime.

3. **Collect all this documentation in a central location.** Use SharePoint, GitHub, or a wiki to store this information. Ensure the team and support personnel know where to find it. In a high-stress incident, having clear docs at hand is a lifesaver.

## Next step

> [!div class="nextstepaction"]
> [Deploy cloud-native solutions](./deploy-cloud-native-solutions.md)