---
title: "Hosted/Multi-tenant Ignition Cloud Edition Guidance"
description: "Considerations, roles, and risks for stakeholders planning hosted or multi-tenant Ignition Cloud Edition applications."
---

# Hosted/Multi-tenant Ignition Cloud Edition Guidance

> Considerations, roles, and risks for stakeholders planning hosted or multi-tenant Ignition Cloud Edition applications.

## Introduction

Inductive Automation is proud to permit the licensing use of hosted and multi-tenant applications at no additional cost to the licensee when using Ignition Cloud Edition. Hosting enables flexible resource sharing and "pay as you go" service models. Multi-tenancy can enable the broad delivery of custom Ignition applications as a service. This change enables new service provider roles with the potential to benefit the greater Ignition community. However, these models inherently introduce risk to stakeholders.

As a general-purpose software design tool, Ignition powers a variety of user-created applications. These range from low-impact information sharing tools to high-impact systems that interface with critical infrastructure in regulated spaces. Ignition systems share risk in safety, confidentiality, integrity, and availability of the larger process environment, including connected systems. Configuration, architecture, and operational requirements vary greatly by application. A blanket "one size fits all" approach to risk management is never appropriate for Ignition applications. The act of sharing resources inherently increases risk in the areas of security, privacy, and performance.

## Purpose

This guide is provided to orient stakeholders to considerations and risks associated with hosted or multi-tenant Ignition applications. This guide is a supplement, not a replacement, for project-specific quality assurance and security engineering backed by subject matter expertise.

## Definitions

**Ignition Application** (Application). A custom Ignition-based runtime application. Access may be shared for the benefit of third parties. This often refers to an Ignition Perspective project running in a modern web browser.

**Privileged Ignition Access** (Privileged Access). Privileged access within an Ignition system offers "Application Design" (Designer role), "Ignition Configuration" (Gateway config role)<mark>, Gateway API access (API keys), or Secrets Management access</mark>. Privileged access is limited to a single End User and designated trusted parties on a per-license basis.

**End User** (EU). An organization who uses Ignition Applications. EUs are often the Ignition licensee. EUs may or may not have Privileged Ignition Access. Multiple organizations with a business relationship may qualify as a single EU based on shared trust. The litmus test is based on a common Privileged Ignition Access level.

**Single Tenant**. An architecture pattern where each EU is allotted a dedicated Ignition Gateway. Ignition application design and configuration is limited to that single EU, but may be shared or delegated. A single tenant architecture may be maintained by the EU or hosted. The EU is often the licensee.

**Multi-tenant**. An architecture pattern where Ignition *application* usage is granted for multiple End Users with an Ignition Gateway. Privileged access is limited to a single licensee and trusted partners. Ignition multi-tenant privileged access is a poor security practice and is prohibited by license agreement.

**Hosting**. A model offering Ignition services or compute resources to EUs. Hosting is often associated with cloud services, shared resources, and a shared responsibility model. Hosted models can offer single tenancy or multi-tenancy for each Ignition Gateway.

**Ignition Service Provider** ("Host"). A stakeholder who manages Ignition-based infrastructure for the benefit of other parties. This often relies on Cloud Service Providers, but does not need to. <mark>Hosting multi-tenant applications requires Ignition Cloud Edition, which is available through the AWS Marketplace and Azure Marketplace.</mark> Hosts may offer other services such as application customization, validation, documentation, regulatory compliance, or technical capabilities.

**Ignition Management Model**. The model describes the management of Ignition systems. Reference options are: customer managed, hosted, and multi-tenant hosted. *Customer managed* most closely resembles an on-premises or "traditional" IT model, although it can include cloud computing. The *hosted* model is defined by a host managing Ignition-based infrastructure for the benefit of other parties. *Multi-tenant* adds the option of multiple EUs accessing common Ignition Applications and inherently limits Privileged Access.

**Shared Responsibility Model**. The notion that stakeholders share responsibility for different aspects in a hosted or multi-tenant environment. Cloud Service Providers offer reference guidance.

## Roles and Responsibilities

### End User

The End User is responsible for determining what is appropriate for their industry, application, and risk appetite. This typically includes the due diligence work that the organization would perform for any SaaS, PaaS, or IaaS offering. Due to the industrial nature of Ignition, this often includes EU stakeholders from both the Operational Technology (OT) and Information Technology (IT) groups. The typical business relationship between EUs and Inductive Automation (IA) is that of the EU as a licensee of Ignition, which may include a software support contract. IA recommends consultation with subject matter experts such as qualified System Integrators with appropriate domain expertise. See the ISA/IEC 62443-2-x series of standards under the "Asset Owner" role for generally accepted best practices for EUs.

### System Integrator

System Integrators (SIs) often offer design, implementation, and application support services to EUs, which often exceed the scope of Ignition. This is an optional role for Ignition applications. Business relationships may exist between SIs and EUs, often resulting in SIs maintaining Privileged Ignition Access. Inductive Automation maintains an Integrator Program that includes perks and software support for SIs, and facilitates contact for EUs. Inductive Automation is not involved in projects or applications, which are between EUs and SIs. See the ISA/IEC 62443-3-x series of standards for integration recommendations.

### Inductive Automation

The role of Inductive Automation (IA) is providing Ignition software. This includes regular software updates, documentation, training, and technical support. See the [Security and Trust portal](https://security.inductiveautomation.com) for more information on the IA Software Development Lifecycle (SDLC), which is certified to ISASecure and IEC 62443-4-1 standards. IA does not provide hosting services and does not have access to EU data, networks, or systems. IA offers documentation, software support, and training, and fosters collaboration within the Ignition community.

### Ignition Service Provider

Ignition Service Providers ("hosts") offer a variety of Ignition-related offerings from infrastructure to application services. They may externally certify systems and provide related services such as documentation, validation, technical capabilities, and automated configuration. Hosts often leverage separate service providers such as Cloud Service Providers (CSPs) for infrastructure, cybersecurity providers, or even third party capabilities such as voice notification, federated Identity Providers, or data archiving. It is the host's responsibility to determine their requirements based on their offering and ensure that their customers operate within acceptable bounds. This relationship is between the EU and the Host. Inductive Automation is not a party to Ignition-based services.

### Stakeholder Role Diagrams

These diagrams provide conceptual frameworks for Ignition Shared Responsibility Model applications. Stakeholder models are conceptually divided into "customer managed", "hosted", and "multi-tenant hosted" categories. Other arrangements are possible, with details to be agreed between stakeholders. Notional roles are color coded. Black text indicates roles and responsibilities. Blue text indicates an optional role, often highlighting a design choice. Red text indicates a function that is not allowed.

#### Shared Responsibility Model

Figure 1 offers possible roles and responsibilities between stakeholders of hosted or multi-tenant Ignition-based systems in the context of traditional SaaS/PaaS/IaaS (XaaS) models. Notably, the role of Inductive Automation is to provide Ignition software for customer use. Inductive Automation does not offer XaaS services, and does not have access to customer data, networks, or systems.

![Shared Responsibility Model comparing Customer Managed, IaaS, PaaS, and SaaS responsibilities for Inductive Automation, the End User, and the Ignition Service Provider](shared-responsibility-model.png)

*Figure 1: Shared Responsibility Model*

#### Shared Responsibility Model - Example Roles

Figure 2 is intended to communicate notional roles and responsibilities associated with stakeholder models. Bold text indicates key roles. Blue text highlights responsibilities with designation options. "Owns infrastructure" refers to the responsibilities listed, not necessarily physical ownership.

![Example roles for Customer Managed, Hosted, and Multi-Tenant Hosted models, with a legend of key, optional, and not allowed roles](shared-responsibility-model-example-roles.png)

*Figure 2: Example Roles for Shared Responsibility Model*

#### Ignition Management Model Resource View

Figures 3 and 4 are intended to communicate the use of shared versus dedicated resources. From an Ignition perspective, maintaining a dedicated Gateway per EU (Figure 3) constitutes single tenancy, even when hosted. Figure 4 shows multiple EUs accessing common Ignition applications on the same Gateway, which constitutes Ignition application multi-tenancy. Sharing resources between EUs adds risk compared to dedicating resources for each EU. Figure 3 Ignition architectures tend to be lower risk than Figure 4 Ignition architectures.

![Single-tenant architectures with a dedicated Ignition Gateway per End User, customer managed and hosted](single-tenant-resource-view.png)

*Figure 3: Ignition Management Model Resource View (Single Tenant)*

![Multi-tenant architectures where Ignition Gateways support multiple End Users, simple and complex hosted examples](multi-tenant-resource-view.png)

*Figure 4: Ignition Management Model Resource View (Multi-tenant)*

## Risk Factors

Hosted and multi-tenant applications inherently introduce additional risk factors. It is important to manage and clearly communicate risk factors when planning a hosted or multi-tenant application.

### Application Customization and Variety on a Shared Gateway

Increasing customization of Ignition applications increases overall risk for all users on a shared Gateway with multi-tenant applications. End Users accessing the same application for similar purposes tend to have aligned risk profiles. Hosting different types of applications on the same Ignition Gateway increases risk to multi-tenant EUs. Properly separating Gateways per EU, application type, or risk profile decreases overall risk.

### Differing Risk Tolerance

Stakeholders can be exposed to unwelcome risk based on practices by other connected parties. This can stem purely from differences in requirements, and is exacerbated by poor practices. Clear expectations and rules among stakeholders are needed with Shared Responsibility Models. Consider a notional example with "low-impact", "medium-impact", and "high-impact" systems:

* *Host* offers an Ignition Cloud Edition hosted system properly secured for "medium-impact".
* *EU1* connects a sensitive, well secured "high-impact" system to *Host*.
* *EU2's* system is "low-impact". *EU2* has accepted the risk associated with their lack of security controls and weak practices, including multiple uncontrolled third party connections, based on their risk profile.
* Clearly, *EU2* connecting to *Host* poses a problem for *EU1*. From the perspective of *EU1*, unknown third party connections are indirectly connected to their system, and the hosting service inadequately protects common connection points.

Separating Ignition-based environments by impact, requirements, risk appetite, or application type can help manage overall risk. Clear communication of intended usage and expectations is important for a common understanding among all stakeholders.

### Privileged Access

Ignition privileged access is defined as the Ignition Designer or Gateway Configuration roles<mark>, Gateway API access through API keys, and access to Secrets Management</mark>. Any privileged Ignition access grants full capabilities across the entire Ignition Gateway by design. <mark>API keys can modify configuration, tags, and projects through the Gateway API, so they should not be issued to tenant End Users. Privileged users can also obtain decrypted secret values, so secrets and Secret Providers should be managed only by the licensee and trusted parties.</mark> Ignition licensing does not permit privileged access from multiple EUs on the same Ignition Gateway. Ignition privileged access should be considered as a single security role by design, managed at a per-Gateway level. Privileged access may be granted to a trusted party by an EU, such as a System Integrator, partner, or host. Pay special attention to EUs who may be competitors on the same Gateway. Lower level privileged access, such as root level operating system permissions, should be approached with the same understanding. <mark>Since Ignition 8.3, Gateway configuration, project resources, and internally stored secrets are kept as files on disk, so file system access is equivalent to configuration access.</mark>

### Data Management

Data confidentiality, integrity, and availability are often important considerations for End Users. Consider data classification. Consider how data is being stored and managed. Co-mingling of EU data within common databases or services adds risk to stakeholders. Consider the entire data lifecycle, including planning, backups, access, management, and deletion.

### <mark>AI and Agent Access</mark>

<mark>Ignition 2027 adds Catalyst AI features, including agents, the Perspective AI Chat component, and an MCP server. Agents are defined Gateway-wide and can use external model providers. Consider what tenant data could be sent to third-party model providers and any data residency requirements. On a shared Gateway, use dedicated agents and MCP connections for each EU, with security levels matching that EU.</mark>

### End User Site Network Connections

Remote connections and third party network connections to End Users (or the Host) are a risk source to all connected parties. This includes permanent, temporary, and user-initiated connections. Untrusted connections are particularly problematic when levels of risk or information categorization vary greatly between connected parties. Consider connections from the perspective of each stakeholder. It is common for the host to articulate expectations and demonstrate proof of trustworthiness to each EU. This often comes in the form of documentation, third party certifications, questionnaires, and audits.

### OT Network Architecture Network Segmentation

Ignition Cloud Edition is not intended to be connected directly to devices or cyber-physical systems. It does not include device drivers for this reason. Consider segmented architectures and proper segmentation when connecting to devices, services, and databases. Multiple layers of segmentation are common from Edge to Cloud. Industry accepted standards and frameworks such as ISA/IEC 62443 provide best practices for network segmentation. Consider only connecting network segments that are needed.

### User Access Network Segmentation

Broad Ignition application access by users, especially privileged access and Internet connectivity, creates an attack surface. Protecting or minimizing this surface, such as via secure remote access or private networks, can help decrease risk. Cloud providers offer industry best practices such as "well architected frameworks". User access should be protected and separated from other Ignition network segments such as databases, OT devices, and Enterprise or web services. EUs should be separated from each other in a multi-tenant construct.

## <mark>Appendix A - Extra Considerations</mark>

Extra consideration is needed when using Ignition as a hosted or multi-tenant system. It is ultimately the End User's and Host's responsibility to determine needs for their use case.

It is best to include all stakeholders early and start with the [Ignition Security Hardening Guide](https://inductiveautomation.com/resources/article/ignition-security-hardening-guide). Cloud and multi-tenant projects often require additional skill sets and introduce risk. Here are some additional topics worth considering when planning a hosted or multi-tenant project.

### Planning

* What services are going to be provided?
* What is the intended environment and use?
* Are service level agreements <mark>(SLA)</mark> needed?
* Are separate environments used (for example, Dev, Test, Prod)?
    * See [Ignition 8 Deployment Best Practices](https://inductiveautomation.com/resources/article/ignition-8-deployment-best-practices).
* How do application changes work? Is there a workflow?
* Does the plan cover upgrading and patching Ignition servers?
    * <mark>Ignition 2027 moves to annual releases with Long Term Support (LTS) designations and five years of security updates per release. Upgrades to 2027 are only supported from 8.3, third-party modules need 2027-compatible versions, and downloads now come from releases.inductiveautomation.com, which may need to be allowed through firewalls. See the [8.3 to 2027 Upgrade Guide](https://docs.inductiveautomation.com/docs/2027/getting-started/installing-and-upgrading/ignition-8-upgrade-guide/83to2027-upgrade-guide).</mark>
    * <mark>On Ubuntu 24.04 and later, [Ignition Cloud Edition](https://docs.inductiveautomation.com/docs/2027/other-editions/ignition-cloud-edition) can restart automatically when `needrestart` patches a related package unless an exception is added. Plan maintenance windows accordingly.</mark>
* Does the plan cover testing?
* Does the plan cover data retention?
* Does the plan cover backups, disaster recovery, and business continuity?
* Does the plan cover project decommissioning?
* How does the user lifecycle work, including agreement, billing, connection, usage, modification, scaling, and decommissioning?
* Is multi-factor authentication needed?
* What are EU auditing requirements?
* Can existing IT or OT support the proposed architecture?
* Are security service providers, incident responders, or other stakeholders needed?

### Monitoring

* Establish a plan for monitoring your cloud environment.
* Is security monitoring provided?
* Is performance monitoring covered?
* Is this being handled by a cloud provider or other service provider?
* What are the in-house responsibilities?

### Architecture

#### <mark>Secure Data Sent to the Cloud</mark>

When sending data to the cloud, consider security options at all possible layers. Many industrial communication protocols fail to meet basic modern security standards. External security controls are often needed. It is a generally accepted best practice to connect OT devices to a local Gateway that supports secure connectivity. From there, data can be transmitted via a variety of methods that support strong encryption (Ignition's Gateway Network, OPC UA, MQTT, REST API endpoints). <mark>Ignition 2027 Gateways only accept Gateway Network connections from 8.3 or 2027 Gateways, so Edge or on-premises Gateways sending data to a 2027 host must run 8.3 or later.</mark> Note that some customers have preferences (or legal requirements) specifying geographic areas or designated networks. The generally accepted best practice is to secure the underlying network transport layer below the application communication layer when practical.

#### <mark>Plan for Scale and Availability</mark>

When developing a cloud Ignition architecture, ask the following questions:

* When do you plan to separate out the Front-End and Back-End?
    * <mark>Only Gateways that End Users access need Ignition Cloud Edition. Back-End Gateways that End Users do not access can use standard (perpetual) licenses.</mark>
* When do you plan on adding new I/O servers?
* When do you plan on adding new Front-End servers?
* What is your plan for high availability or redundancy?
    * <mark>Ignition 2027 adds a Redundancy Advisor, Core Historian redundancy and scheduled backups, and OPC UA redundancy. Ignition Cloud Edition can only fail over to another Cloud Edition Gateway, so consider placing redundant Gateways in separate Availability Zones.</mark>

### Customer Isolation

With multiple customers leveraging a single Gateway, it is important to isolate each End User's (EU) project(s), device(s), and data. While role-based access control (RBAC) is offered, more complete segmentation is often needed.

* Have a plan for the lifecycle of customer data and service instances, including creation, modification, maintenance, and removal. Favor automation.
    * <mark>In Ignition 2027, partial Gateway exports (`.gwex`) can be imported without disrupting the rest of the Gateway, so a template of per-customer resources can be imported for each new EU. The Enterprise Administration Module (EAM) can help manage many hosted Gateways.</mark>

#### Questions on Overall Segmentation

* How is data being segmented?
* How are tags being segmented?
* How are customers being isolated from each other?
* For connections via MQTT/Sparkplug, does each customer have an Access Control List (ACL) that contains data publishing and subscription access?
* <mark>Use a separate identity provider (IdP) for each EU's project for authentication and authorization. Ignition 2027 supports multiple IdPs per Gateway or per project, which users choose from at login.</mark>
    * Identity can be centrally managed, or configured to be delegated for EU management with a separate IdP per EU.
    * <mark>If the Gateway home page's Access permission is set to Authenticated, every EU who signs in can see the full IdP list, so choose IdP names and icons with care.</mark>
* What customer projects need to be separated?
* What network segmentation is needed?
    * Consider IEC 62443 "zones and conduits", the "Purdue Model", and cloud "well architected frameworks".
* What external security controls or services are needed?
* What common services are needed? Are separate credentials needed?
    * <mark>Consider separate credentials per EU for cloud service connections, such as the AWS Connector added in Ignition 2027.</mark>

#### Ideas on Separating Customer Projects

* If customer projects should be hidden from other End Users, they can be hidden from the launch page by selecting **Hide from Launch Page and Native Apps** in **Project Properties**. Links to projects will need to be provided to End Users (single domain or direct project links, subdomains, separate domains, and so on).
* Separate access outside Ignition with external technologies such as load balancers.
* Separate Tag Providers.
* Separate Alarm Journal profiles.
* Separate audit logs.
    * <mark>Fresh Ignition 2027 installs include a default Audit Profile set as the Gateway's audit profile, so define a separate audit profile for each EU's project. Ignition 2027 also adds a `previous_value` column to audit tables and changes the actor format, so review existing per-EU audit tables and reports when upgrading.</mark>
* Separate user sources.
* Separate customer data on a per user basis (for example, databases, schemas, tables). Minimize data intermingling.
