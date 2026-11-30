---

copyright:
  years: 2026
lastupdated: "2026-11-30"

keywords: internet access, IBM Cloud VPC, troubleshoot internet, floating IP, public gateway, network ACL, classic to vpc migration

subcollection: classic-to-vpc

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# Troubleshooting internet access for VPC applications
{: #troubleshoot-vpc-internet-access-issues}
{: troubleshoot}

Resolve issues with your VPC application accessing the public internet by checking floating IP, security groups, and network acls including ibm cloud.
{: shortdesc}

## What is happening?
{: #tsSymptoms-vpc-internet-access}

Your application fails to establish outbound connections to the public internet. DNS resolution is successful, but the connection fails.

## Why is it happening?
{: #tsCauses-vpc-internet-access}

- A floating IP address or public gateway is not configured.
- The security group blocks outbound traffic.
- The network access control list (ACL) blocks traffic.

## How do you fix it?
{: #tsResolve-vpc-internet-access}

1. [Associate a floating IP address](/docs/vpc?topic=vpc-vni-add-fip) for inbound and outbound access.
2. Attach a public gateway to the subnet for outbound-only access.
3. Verify that the security group allows outbound traffic.
4. Check network ACL rules, if configured.
