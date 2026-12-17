---

copyright:
  years: 2026
lastupdated: "2026-12-17"

keywords: Block storage for VPC, change IOPS, change autodelete, increase volume, change name, rename volume, delete volume, renaming volume, updating volume

subcollection: vpc

---

{{site.data.keyword.attribute-definition-list}}

# Managing {{site.data.keyword.block_storage_is_short}} volumes
{: #managing-block-storage}

Manage {{site.data.keyword.block_storage_is_short}} volumes in {{site.data.keyword.cloud_notm}} by detaching, transferring, renaming, tagging, expanding, adjusting IOPS, and deleting.
{: shortdesc}

The `sdp` profile is available to select customers. To request access, submit an [allowlisting request](https://forms.monday.com/forms/6f855ea28400d75ef31e540e39c1d31a?r=use1&SDSallowlist=){: external}.
{: preview}

## Before you begin
{: #managing-block-storage-prereqs}

Make sure that you have the required permissions to complete your task. If you need a specific {{site.data.keyword.iamshort}} (IAM) role for a task, the topic lists it. For more information about roles and actions, see [IAM roles and actions for {{site.data.keyword.block_storage_is_short}}](/docs/iam?topic=iam-iam-service-roles-actions#is.volume-roles).

### Log in to the {{site.data.keyword.cloud_notm}} console
{: #manage-bs-setup-ui}
{: ui}

Open the [{{site.data.keyword.cloud_notm}} console](/login){: external} in your browser. Enter your credentials to access your account.

Click the **Navigation menu** icon ![Navigation menu icon](../icons/icon_hamburger.svg "Menu") and select **Infrastructure** ![VPC icon](../icons/vpc.svg "Infrastructure").

### Setting up your CLI environment
{: #manage-bs-setup-cli}
{: cli}

Before you can use the CLI, you must install the {{site.data.keyword.cloud_notm}} CLI and the VPC CLI plug-in. For more information, see the [CLI prerequisites](/docs/vpc?topic=vpc-set-up-environment#cli-prerequisites-setup).
{: requirement}

1. Log in to the IBM Cloud.
   ```sh
   ibmcloud login --sso -a cloud.ibm.com
   ```
   {: pre}

   This command returns a URL and prompts for a passcode. Go to that URL in your browser and log in. If successful, you get a one-time passcode. Copy this passcode and paste it as a response on the prompt. After successful authentication, you are prompted to choose your account. If you have access to multiple accounts, select the account that you want to log in as. Respond to any remaining prompts to finish logging in.

### Setting up your API environment
{: #manage-bs-setup-api}
{: api}

Manage volumes and volume attachments programmatically by making requests to the [VPC REST APIs](/docs/apis/vpc).

### Setting up your Terraform environment
{: #manage-bs-setup-terraform}
{: terraform}

To use Terraform, download the Terraform CLI and configure the {{site.data.keyword.cloud_notm}} Provider plug-in. For more information, see [Getting started with Terraform](/docs/ibm-cloud-provider-for-terraform?topic=ibm-cloud-provider-for-terraform-getting-started).
{: requirement}

VPC infrastructure services use a specific regional endpoint, which targets to `us-south` by default. If your VPC is created in another region, make sure to target the appropriate region in the provider block in the `provider.tf` file.

See the following example of targeting a region other than the default `us-south`.

```terraform
provider "ibm" {
  region = "eu-de"
}
```
{: screen}

To create and manage volumes, the `ibm_is_volume` resource is used. You can change various attributes of a volume, for example its name, tags, capacity, IOPS. However, some changes force the creation of a new resource. Such changes are the ones that affect zone, resource group, resource controller, and encryption key attributes. For more information about the arguments and attributes, see [ibm_is_volume](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/resources/is_volume){: external}.

Instead of managing individual resources, you can use the [IBM Terraform Module for VPC (Volume submodule)](https://github.com/terraform-ibm-modules/terraform-ibm-vpc/tree/main/modules/volume){: external} to update volumes by changing module input variables and running `terraform apply` again.
{: tip}

## Managing volumes
{: #managing-block-storage-volumes}

Each volume management task has its own topic, and most topics include instructions for the console, CLI, API, and Terraform. Select the task that you want to complete.

[Viewing {{site.data.keyword.block_storage_is_short}} volumes](/docs/vpc?topic=vpc-viewing-block-storage)
:   View a list of all volumes or view details for an individual volume.

[Detaching and transferring {{site.data.keyword.block_storage_is_short}} volumes](/docs/vpc?topic=vpc-detaching-transferring-volumes)
:   Detach a volume from a server or transfer a volume to another server.

[Attaching a {{site.data.keyword.block_storage_is_short}} volume](/docs/vpc?topic=vpc-attaching-block-storage)
:   Attach a stand-alone volume to a server.

[Renaming a {{site.data.keyword.block_storage_is_short}} volume](/docs/vpc?topic=vpc-renaming-volumes)
:   Change the name of a volume to make it easier to identify.



[Managing tags for {{site.data.keyword.block_storage_is_short}} volumes](/docs/vpc?topic=vpc-managing-volume-tags)
:   Add user tags, user tags that are associated with a backup policy, and access management tags to a volume.

[Updating {{site.data.keyword.block_storage_is_short}} volume attachments and the auto-delete setting](/docs/vpc?topic=vpc-updating-volume-attachments)
:   Rename a volume attachment, and choose whether a volume is deleted when its instance is deleted.

[Updating allowed-use properties of {{site.data.keyword.block_storage_is_short}} boot volumes](/docs/vpc?topic=vpc-volumes-vpc-allowed-use)
:   Update the allowed-use properties of a boot volume to control whether the volume can be used to provision virtual server instances.

[Managing {{site.data.keyword.block_storage_is_short}} volume software attachments](/docs/vpc?topic=vpc-managing-volume-software-attachments)
:   Retrieve a volume software attachment and change its name.

[Expanding {{site.data.keyword.block_storage_is_short}} volume capacity](/docs/vpc?topic=vpc-expanding-block-storage-volumes)
:   Increase the storage capacity of a volume.

[Adjusting IOPS of a {{site.data.keyword.block_storage_is_short}} volume](/docs/vpc?topic=vpc-adjusting-volume-iops)
:   Increase or decrease the IOPS of a data volume to match your workload performance needs.

[Adjusting throughput limit of a {{site.data.keyword.block_storage_is_short}} volume](/docs/vpc?topic=vpc-adjusting-volume-throughput)
:   [Select availability]{: tag-green} Adjust the throughput limit of an `sdp` volume.


[Migrating block storage volume](/docs/vpc?topic=vpc-block-storage-vpc-volume-migration)
:   [Select availability]{: tag-green} Migrate a first-generation volume to use a volume profile from the allowlisted second generation.

[Monitoring {{site.data.keyword.cloud_notm}} block storage health and performance metrics](/docs/vpc?topic=vpc-block-storage-vpc-monitoring)
:   Monitor the health states, status, and metrics of your volumes.

[Deleting {{site.data.keyword.block_storage_is_short}} volumes and data eradication](/docs/vpc?topic=vpc-deleting-block-storage-volumes)
:   Delete a volume, and learn how your data is made inaccessible and how to sanitize it before you delete a volume.

## Next steps
{: #manage-volumes-next-steps}

For more information about creating boot and data volumes, see [Creating {{site.data.keyword.block_storage_is_short}} volumes](/docs/vpc?topic=vpc-creating-block-storage).

If you have problems with existing block storage volumes, see [troubleshooting block storage](/docs/vpc?group=tbs-block-storage).
