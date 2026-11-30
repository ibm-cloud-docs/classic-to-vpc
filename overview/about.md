---

copyright:
  years: 2026
lastupdated: "2026-11-30"

keywords: migration, migrate, migrating, migrate infrastructure, cloud migration, classic to vpc, IBM Cloud VPC, classic infrastructure migration

subcollection: classic-to-vpc

---

{{site.data.keyword.attribute-definition-list}}

# Migrating to IBM Cloud: A step-by-step guide for ibm cloud migration
{: #about-migration-infra}

A migration can range from moving a single virtual server instance to moving an entire application environment, pod, or full data center along with all its supporting components.
{: shortdesc}

Your decision to migrate can be driven by many factors, such as modernization, cost savings, consolidation, or closing a data center. You can also migrate to better align applications with cloud environments or to adopt new technologies like {{site.data.keyword.vpc_full}}.

The four-phase migration approach (assess, plan, migrate, and validate) applies to all infrastructure migration scenarios on {{site.data.keyword.cloud_notm}}. For a description of each phase, see [About migration](/docs/infrastructure-hub?topic=infrastructure-hub-about-migration-infra) in the Infrastructure Hub documentation.

## Planning your migration from classic infrastructure to VPC
{: #planning-classic-to-vpc}

To get started in the {{site.data.keyword.cloud_notm}} console, open [{{site.data.keyword.mh_full_notm}}](https://cloud.ibm.com/migration){: external}.
{: fast-path}

If you migrate from classic infrastructure to {{site.data.keyword.vpc_short}}, use the following topics in sequence to complete the assess, plan, and migrate phases.

### Discover your classic infrastructure
{: #discover-classic-infra-links}

Before you plan capacity or select target profiles, build a complete inventory of what you are migrating.

* [Discovery of classic infrastructure](/docs/classic-to-vpc?topic=classic-to-vpc-discover-classic-infrastructure). Read this topic for an overview of discovery, account planning, and application grouping.
* [Discovery of classic compute resources](/docs/classic-to-vpc?topic=classic-to-vpc-discover-classic-compute-resources). Use this topic to build an inventory of each virtual server, including vCPU, memory, operating system, storage, and network configuration.
* [Discovery of classic storage resources](/docs/classic-to-vpc?topic=classic-to-vpc-discover-classic-storage-resources). Use this topic to identify and size block, file, portable, and local storage.

### Meet prerequisites
{: #meet-prerequisites-links}

Complete these setup steps before you provision any {{site.data.keyword.vpc_short}} resources.

* [Prerequisites for migration](/docs/classic-to-vpc?topic=classic-to-vpc-key-migration-prerequisites). Use this topic to enable virtual routing and forwarding (VRF), set up the {{site.data.keyword.cloud_notm}} CLI, and request {{site.data.keyword.vpc_short}} quota increases.

### Set up your VPC environment and migrate
{: #setup-and-migrate-links}

After discovery and prerequisites are complete, provision your target environment and move your workloads.

* [Setting up your VPC environment](/docs/classic-to-vpc?topic=classic-to-vpc-vpc-creating-steps). Follow these step-by-step instructions to provision resource groups, a {{site.data.keyword.vpc_short}}, subnets, security groups, SSH keys, and virtual server instances.
* [Migration decisions for compute](/docs/classic-to-vpc?topic=classic-to-vpc-vpc-decisions-for-compute). Review this topic for profile selection, high availability and disaster recovery options, and deployable architectures.
* [Migrating from Classic virtual server instance to VPC virtual server instance](/docs/classic-to-vpc?topic=classic-to-vpc-migrate-classic-to-vpc). Use this topic to complete the end-to-end migration process, from pre-migration planning through cutover and post-migration optimization.

## Next steps
{: #next-steps}

* To compare VPC+ Cloud Migration, RackWare Management Module (RMM), and do-it-yourself (DIY) automation across classic-to-classic, classic-to-{{site.data.keyword.vpc_short}}, and on-premises-to-{{site.data.keyword.vpc_short}} scenarios, see [Migration solutions](/docs/infrastructure-hub?topic=infrastructure-hub-about-migration-infra#migration-solutions) in the Infrastructure Hub documentation.
* For tools that are specific to classic-to-{{site.data.keyword.vpc_short}} migration, such as ConvertIO (PrimaryIO) for VMware&reg; workloads, see [Migration solutions](/docs/classic-to-vpc?topic=classic-to-vpc-solutions) in this guide.
* Contact your {{site.data.keyword.cloud_notm}} Customer Success Manager (CSM) or {{site.data.keyword.cloud_notm}} Seller for planning, migration assistance, and other questions. If you don't have an assigned CSM or {{site.data.keyword.cloud_notm}} Seller, {{site.data.keyword.IBM_notm}} contacts the primary account contact by email.
