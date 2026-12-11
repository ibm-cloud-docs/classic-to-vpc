---

copyright:
  years: 2025, 2026
lastupdated: "2026-12-11"

keywords: migration solutions, classic to vpc migration, VPC+ Cloud Migration, RackWare RMM, DIY migration, third-party migration tools

subcollection: classic-to-vpc

---

{{site.data.keyword.attribute-definition-list}}

# Migrating to IBM Cloud VPC: Solutions and strategies
{: #solutions}

Discover migration solutions that move your workloads to {{site.data.keyword.vpc_full}} (VPC), based on your environment and modernization goals.
{: shortdesc}

For a side-by-side comparison of VPC+ Cloud Migration, RackWare Management Module (RMM), and do-it-yourself (DIY) automation, see [Migration solutions](/docs/infrastructure-hub?topic=infrastructure-hub-about-migration-infra#migration-solutions) in the Infrastructure Hub documentation.

To get started in the {{site.data.keyword.cloud_notm}} console, open [{{site.data.keyword.mh_full_notm}}](https://cloud.ibm.com/migration){: external}.
{: fast-path}

## VPC+ Cloud Migration
{: #vpc-cloud-migration}

{{site.data.keyword.vpc-plus-migration}} is a third-party, software-based migration-as-a-service (MaaS) solution provided by Wanclouds to migrate components from {{site.data.keyword.cloud}} classic infrastructure to {{site.data.keyword.vpc_short}}. The tool discovers your classic resources, creates equivalent resources in {{site.data.keyword.vpc_short}}, and enables you to manage your VPC environment in the tool.

You can migrate the following classic infrastructure elements by using {{site.data.keyword.vpc-plus-migration}}:

* Subnets
* Virtual server instances
* Dedicated hosts
* Storage volumes (primary and secondary)
* Security groups
* Load balancers
* Access control list (ACL) firewall configurations
* Virtual private network (VPN) configurations
* Secure Shell (SSH) keys
* Public gateways



For full feature details, supported migration motions, and a getting started guide, see [Getting started with VPC+ Cloud Migration](/docs/wanclouds-vpc-plus?topic=wanclouds-vpc-plus-getting-started-tutorial).

## ConvertIO workload migration (PrimaryIO)
{: #convertio-workload-migration}

ConvertIO, provided by PrimaryIO, is a migration tool that focuses on VMware&reg; workload migration to {{site.data.keyword.cloud_notm}}. It is suitable if you want a managed, low-disruption path to move virtual machine (VM)-based workloads to {{site.data.keyword.vpc_short}} without the need to manually rebuild target instances.

ConvertIO provides the following key benefits for migration to {{site.data.keyword.cloud_notm}}:

* Complete VM migration managed by PrimaryIO
* Zero-rebuild target VMs
* Reduced migration effort and timelines
* Predictable outcomes
* Scalable and repeatable processes
* Tight integration with {{site.data.keyword.cloud_notm}} infrastructure

For more information, see [ConvertIO in the {{site.data.keyword.cloud_notm}} catalog](https://cloud.ibm.com/catalog?search=primaryio#search_results){: external}.

This tool is specific to classic-to-VPC VMware workload migrations and is not included in the Infrastructure Hub cross-scenario comparison table.
{: note}

## RackWare RMM
{: #rackware-rmm}

RackWare Management Module (RMM) is a third-party automated migration solution that supports classic-to-classic, classic-to-VPC, on-premises-to-VPC, and cloud-to-VPC migration motions.

For full details on supported migration motions, architecture diagrams, limitations, and step-by-step guides, see [RackWare RMM](/docs/infrastructure-hub?topic=infrastructure-hub-about-migration-infra#rackware-migration) in the Infrastructure Hub documentation.

## Infobell IT - VPC migration service
{: #infobellit-migration}

As an {{site.data.keyword.cloud_notm}}-certified partner, Infobell IT provides a fully managed migration-as-a-service (MaaS) solution that is designed to accelerate and simplify the transition from {{site.data.keyword.cloud_notm}} classic infrastructure to {{site.data.keyword.vpc_short}}. Infobell IT uses automation, {{site.data.keyword.IBM_notm}}-certified architects, and a scalable factory delivery model to help you upgrade your infrastructure with minimal downtime, reduced operational risk, and project visibility.

For more information, see [Infobell IT VPC Migration Service in the {{site.data.keyword.cloud_notm}} catalog](https://cloud.ibm.com/catalog/content/infobellit-migration-service){: external}.

## DIY migration
{: #diy-migration}

If you prefer to manage your migration without a third-party migration solution, you can use a do-it-yourself (DIY) approach. DIY migration covers discovery, planning, provisioning, data migration, and cutover by using {{site.data.keyword.cloud_notm}} native capabilities and open source or third-party tools.

The [{{site.data.keyword.mh_full_notm}}](https://cloud.ibm.com/migration){: external} is a centralized platform for managing migrations of container workloads and database services from classic infrastructure to {{site.data.keyword.vpc_short}}. It guides and tracks the migration of those workloads only, so you still need to complete the other migration tasks. You can use {{site.data.keyword.mh_full_notm}} with a DIY migration or in combination with other migration solutions.
