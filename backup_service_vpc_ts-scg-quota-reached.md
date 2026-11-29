---

copyright:
  years: 2024, 2026
lastupdated: "2026-11-29"

keywords: Backup for VPC, backup service, backup plan, backup policy, restore, restore volume, restore data, IBM Cloud VPC backup service, snapshot consistency group, backup job failed, backup troubleshooting, snapshot quota reached

subcollection: vpc

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# Why did my backup job fail with 'snapshot-consistency_group-quota-reached' event type?
{: #baas-ts-scg-quota-reached}
{: troubleshoot}
{: support}

{{site.data.keyword.vpc_short}} backup snapshots in a consistency group can't be created when the volume snapshot quota is reached. Delete snapshots and review retention.
{: shortdesc}

You receive an [event notification](/docs/vpc?topic=vpc-event-notifications-events#event-notifications-list) with the event type 'snapshot-consistency_group-quota-reached'.
{: tsSymptoms}

Your backup snapshots in the consistency group could not be created because you already have as many snapshots as you can. You can have 750 snapshots of first-generation storage volumes and 512 snapshots of second-generation storage volumes.
{: tsCauses}

Delete unnecessary snapshots. Review and update your retention policy in the backup plan to make sure that you keep only the snapshots that you need.
{: tsResolve}
