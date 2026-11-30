---

copyright:
  years: 2026
lastupdated: "2026-11-30"

keywords: SSH connection issues, IBM Cloud VPC, virtual server SSH, troubleshoot SSH, classic to vpc migration

subcollection: classic-to-vpc

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# Troubleshooting SSH connections to IBM Cloud virtual servers for VPC
{: #troubleshoot-vpc-ssh-issues}
{: troubleshoot}

Resolve issues connecting to your virtual servers for VPC using SSH by checking security groups, floating IP addresses, and SSH key configurations.
{: shortdesc}

## What is happening?
{: #tsSymptoms-vpc-ssh}

Your SSH session times out while you connect to the host, or authentication fails after connection.

## Why is it happening?
{: #tsCauses-vpc-ssh}

- The security group does not allow SSH traffic.
- A floating IP address not associated with the virtual server instance.
- The SSH key is not properly configured.

## How do you fix it?
{: #tsResolve-vpc-ssh}

1. Review the security groups and verify that SSH traffic is allowed (port 22). For more information, see [Security Groups](/docs/vpc?group=security-groups).
2. Associate a floating IP address with the virtual server instance when you use a public IP address. For more information, see [Creating network interfaces with floating IP addresses](/docs/vpc?topic=vpc-fip-working).
3. Reconfigure the SSH and reprovision the instance if necessary. For more information, see [SSH Keys](/docs/vpc?group=ssh-keys).
