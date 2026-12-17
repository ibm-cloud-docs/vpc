---

copyright:
  years: 2026
lastupdated: "2026-12-17"

keywords: Block storage for VPC, delete volume, data eradication, sanitize data, NIST 800-88, data deletion

subcollection: vpc

---

{{site.data.keyword.attribute-definition-list}}

# Deleting {{site.data.keyword.block_storage_is_short}} volumes and data eradication
{: #deleting-block-storage-volumes}

Delete a block storage volume by using the console, CLI, API, or Terraform, and learn how your data is eradicated.
{: shortdesc}

To delete a volume, you need the Editor role or higher on {{site.data.keyword.block_storage_is_short}}. For more information, see [IAM roles and actions for {{site.data.keyword.block_storage_is_short}}](/docs/iam?topic=iam-iam-service-roles-actions#is.volume-roles).

## How data is eradicated when you delete a {{site.data.keyword.block_storage_is_short}} volume
{: #block-storage-data-eradication}

When you delete a block storage volume, that data immediately becomes inaccessible. All pointers to the data on the physical disk are removed. If you later create a volume in the same or another account, a new set of pointers is assigned. The account can't access any data that was on the physical storage because those pointers are deleted. When new data is written to the disk, any inaccessible data from the deleted volume is overwritten.

## Sanitizing your data before you delete a volume
{: #sanitize-block-storage-data-before-delete}

When you delete a block storage volume, IBM guarantees that your data is inaccessible on the physical disk and is eventually eradicated. If you have other compliance requirements such as NIST 800-88 Guidelines for Media Sanitization, you must perform data sanitization procedures before you delete your volumes. For more information, see the [NIST 800-88 Guidelines for Media Sanitization](https://csrc.nist.gov/pubs/sp/800/88/r1/final){: external}.

Sanitizing the volume before deletion can ensure that residual data on the physical disk can't be discovered or reconstructed. This statement applies even if the physical media is obtained outside of IBM's control.

## Deleting a {{site.data.keyword.block_storage_is_short}} data volume in the console
{: #delete-block-storage-vol-ui}
{: ui}
{: help}
{: support}

Deleting a block storage volume completely removes its data. The volume cannot be restored.

You cannot delete an active block storage volume. To delete a volume, first [detach it](/docs/vpc?topic=vpc-detaching-transferring-volumes&interface=ui#detach-block-storage-vol-ui) from the virtual server instance. If you took snapshots of the volume, all snapshots must be in a `stable` state.

To delete a volume, complete the following steps.

1. Go to the list of all block storage volumes. In the [{{site.data.keyword.cloud_notm}} console](/login){: external}, click the **Navigation menu** icon ![Navigation menu icon](../icons/icon_hamburger.svg "Menu") **> Infrastructure** ![VPC icon](../icons/vpc.svg "Infrastructure") **> Storage > Block Storage volumes**.
1. Locate the volume that you want to delete and then click the **Actions** icon ![Actions icon](../icons/action-menu-icon.svg "Actions") to open a list of options.
1. From the options menu, click **Delete**.
1. Confirm the deletion.

## Deleting a {{site.data.keyword.block_storage_is_short}} volume from the CLI
{: #delete-block-storage-vol-cli}
{: cli}
{: help}
{: support}

Before you begin, [set up your CLI environment](/docs/vpc?topic=vpc-managing-block-storage&interface=cli#manage-bs-setup-cli).

Use the `volume-delete` command and specify the volume ID to delete a block storage volume.

You cannot delete an active block storage volume. You must first [detach it from the virtual server](/docs/vpc?topic=vpc-detaching-transferring-volumes&interface=cli#detach-block-storage-vsi-cli).
{: note}

```sh
ibmcloud is volume-delete (VOLUME_NAME | VOLUME_ID) [-f, --force]
```
{: pre}

See the following example.

```sh
ibmcloud is volume-delete demovolume1
```
{: pre}

```sh
This will delete volume demovolume1 and cannot be undone. Continue [y/N] ?> y
Deleting volume demovolume1 under account Test Account as user test.user@ibm.com...
OK
Volume demovolume1 is deleted.
```
{: screen}

## Deleting a {{site.data.keyword.block_storage_is_short}} volume with the API
{: #delete-block-storage-vol-api}
{: api}
{: help}
{: support}

Make a `DELETE /volumes/{id}` call.

```sh
curl -X DELETE "$vpc_api_endpoint/v1/volumes/$volume_id?version=2022-04-22&generation=2" \
-H "Authorization: Bearer $iam_token"
```
{: pre}

To verify that the volume is deleted, list the volumes by making a `GET /volumes` call.

## Deleting a {{site.data.keyword.block_storage_is_short}} volume with Terraform
{: #delete-block-storage-vol-terraform}
{: terraform}
{: help}
{: support}

Before you begin, [set up your Terraform environment](/docs/vpc?topic=vpc-managing-block-storage&interface=terraform#manage-bs-setup-terraform).

The preferred way to delete a block volume that is managed by Terraform is to remove its `ibm_is_volume` resource block from your configuration and run `terraform apply`. Terraform detects the missing resource and destroys it, keeping your configuration and state in sync.

1. Open your Terraform configuration file and delete the `ibm_is_volume` resource block for the volume.
2. Run `terraform apply` to apply the change.

   ```sh
   terraform apply
   ```
   {: pre}

   Terraform displays a plan that shows the resource is marked for destruction. Confirm the plan to proceed.

If you want to destroy a specific volume without editing your configuration, you can use `terraform destroy --target` instead. The following example targets a single resource by its Terraform address:

```sh
terraform destroy --target ibm_is_volume.example
```
{: pre}

Using this method preserves the resource block in your configuration, which creates a drift between your configuration and your infrastructure state. Remove the resource block from your configuration after you confirm that the volume is deleted.

When you use the [IBM Terraform Module for VPC (Volume submodule)](https://github.com/terraform-ibm-modules/terraform-ibm-vpc/tree/main/modules/volume){: external}, run `terraform destroy --target module.block_storage_volume` to delete the volume. Use the name of your module block.
{: tip}

For more information, see [terraform apply](https://developer.hashicorp.com/terraform/cli/commands/apply){: external} and [terraform destroy](https://developer.hashicorp.com/terraform/cli/commands/destroy){: external}.
