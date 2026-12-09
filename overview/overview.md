---

copyright:
  years: 2026
lastupdated: "2026-11-30"

keywords: VSI, classic infrastructure, migration, classic to vpc migration, virtual server migration, IBM Cloud VPC, lift and shift

subcollection: classic-to-vpc

---

{{site.data.keyword.attribute-definition-list}}

# Migrating from classic to IBM Cloud VPC: A step-by-step guide
{: #overview}

Learn how to migrate virtual server instances from classic infrastructure to IBM Cloud Virtual Private Cloud (VPC) with our comprehensive guide.
{: shortdesc}

## Approaches to migration
{: #migration-approaches}

You can approach migration in the following ways:

Lift-and-Shift
:   Move the application or workload to the cloud with minimal changes, essentially lifting it from its current environment and shifting it to the new one.

Rebuild
:   Rebuild the application or workload in the target cloud environment, which allows for necessary updates, optimizations, and customizations during the rebuild process.

Replatform
:   Modify the application or workload to take advantage of cloud environment services, while still maintaining the original architecture.

Rearchitect
:   Redesign the application or workload for the cloud by using microservices, containers, and serverless architectures to improve scalability, agility, and efficiency.

The choice of approach depends on various factors, including migration objectives, available time, required effort, and associated costs.

### Recommended approach
{: #recommended-approach}

To begin migrating your classic virtual server instances, rebuild your system on {{site.data.keyword.vpc_short}}. With this approach, you can move to the latest supported operating system and apply updated security fixes. It also allows you to adjust your continuous delivery pipelines to redeploy the application on new {{site.data.keyword.vpc_short}} instances.

![Migration path decision tree](../images/ImageDecisionTree.jpg "Decision tree showing three migration paths based on OS state: newer OS leads to choosing a stock image and cloud-init deployment; near end-of-support OS leads to upgrading the OS and capturing a custom image in VPC; legacy OS with complex deployment leads to preparing for VPC, converting an image template to a custom image, and verifying boot"){: caption="Migration path decision tree by OS state" caption-side="bottom"}

## Next steps
{: #overview-next-steps}

* Review the [prerequisites](/docs/classic-to-vpc?topic=classic-to-vpc-key-migration-prerequisites) before you begin your migration.
* Explore the [migration solutions](/docs/classic-to-vpc?topic=classic-to-vpc-solutions) available to help you migrate your resources.
