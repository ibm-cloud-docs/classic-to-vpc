---

copyright:
  years: 2026
lastupdated: "2026-11-30"

keywords: application performance, IBM Cloud VPC, slow virtual server, troubleshoot performance, classic to vpc migration

subcollection: classic-to-vpc

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# Troubleshooting slow application performance IBM Cloud virtual servers
{: #troubleshoot-vpc-performance-issues}
{: troubleshoot}

Resolve slow application performance issues on IBM Cloud virtual servers by identifying and addressing potential causes such as undersized instance.
{: shortdesc}

## What is happening?
{: #tsSymptoms-vpc-performance}

Your application is running slowly or taking longer to handle requests. CPU utilization or IO wait times might be high.

## Why is it happening?
{: #tsCauses-vpc-performance}

- The virtual server instance profile is undersized.
- Block storage IOPS or bandwidth is insufficient.
- Network bandwidth is constrained.

## How do you fix it?
{: #tsResolve-vpc-performance}

1. Upgrade to a larger virtual server instance profile.
2. Increase block storage [IOPS](/docs/vpc?topic=vpc-adjusting-volume-iops) or [bandwidth](/docs/vpc?topic=vpc-adjusting-volume-throughput).
3. Use a profile with higher network bandwidth.
