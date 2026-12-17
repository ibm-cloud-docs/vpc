---

copyright:
  years: 2026
lastupdated: "2026-12-17"

keywords: Block storage for VPC, detach volume, reattach volume, attach stand-alone volume, transfer volume, move volume

subcollection: vpc

---

{{site.data.keyword.attribute-definition-list}}

# Detaching and transferring {{site.data.keyword.block_storage_is_short}} volumes
{: #detaching-transferring-volumes}

Detach a block storage volume from a server or transfer it to another server by using the console, CLI, API, or Terraform.
{: shortdesc}

Detaching a volume deletes the volume attachment but does not necessarily delete the volume. The deletion behavior depends on the interface that you use. When you delete an attachment in the console, from the CLI, or with the API, the volume is preserved as a stand-alone volume. Terraform has an option `delete_volume_on_attachment_delete`, which can be set to `true` or `false`. The default value is `true`, and when it is set, the volume is deleted when the attachment is deleted.

A detached volume is a stand-alone volume that you can attach to another existing server. For more information, see [Attaching a {{site.data.keyword.block_storage_is_short}} volume](/docs/vpc?topic=vpc-attaching-block-storage).

To detach a volume from a virtual server instance, you need the Operator role or higher on both {{site.data.keyword.vsi_is_short}} and {{site.data.keyword.block_storage_is_short}}. To attach a volume to an instance or transfer it to another instance, you need the Editor role or higher on {{site.data.keyword.vsi_is_short}} and the Operator role or higher on {{site.data.keyword.block_storage_is_short}}. For more information, see [Identity and Access Management (IAM) roles and actions for {{site.data.keyword.vsi_is_short}}](/docs/iam?topic=iam-iam-service-roles-actions#is.instance-roles) and [IAM roles and actions for {{site.data.keyword.block_storage_is_short}}](/docs/iam?topic=iam-iam-service-roles-actions#is.volume-roles).



When you use a {{site.data.keyword.hpvs}} for {{site.data.keyword.vpc_full}} instance, detaching the data volume that is attached to a running instance causes the workload that's running on the instance to fail. Don't detach the data volume.
{: note}

## Detaching and transferring volumes in the console
{: #detach-transfer-ui}
{: ui}

### Detaching a {{site.data.keyword.block_storage_is_short}} volume from a virtual server instance
{: #detach-block-storage-vol-ui}
{: help}
{: support}

You can detach a block storage volume that is attached to a virtual server instance. Detaching frees the volume for use by another instance.

To detach a volume, complete the following steps.

1. Go to the list of all block storage volumes. In the [{{site.data.keyword.cloud_notm}} console](/login){: external}, click the **Navigation menu** icon ![Navigation menu icon](../icons/icon_hamburger.svg "Menu") **> Infrastructure** ![VPC icon](../icons/vpc.svg "Infrastructure") **> Storage > Block Storage volumes**.
1. Locate the volume and click the **Actions** icon ![Actions icon](../icons/action-menu-icon.svg "Actions") to open a list of options.
1. From the options menu, click **Detach from instance**.
1. Confirm by clicking **Detach instance** in the open window.

Alternatively, you can click an individual volume in the list of all block storage volumes and go to the **Volume details** page for that volume. Under **Attached instances**, click the minus sign next to the virtual server instance to detach the volume from that instance.

### Transferring a {{site.data.keyword.block_storage_is_short}} volume from one virtual server instance to another
{: #transfer-block-storage-vol-ui}

To transfer a block storage volume to another virtual server instance, complete the following steps.

1. [Detach the volume from its virtual server instance](#detach-block-storage-vol-ui).
1. Go to the virtual server instance to which you want to transfer the volume. In the [{{site.data.keyword.cloud_notm}} console](/login){: external}, click the **Navigation menu** icon ![Navigation menu icon](../icons/icon_hamburger.svg "Menu") **> Infrastructure** ![VPC icon](../icons/vpc.svg "Infrastructure") **> Compute > Virtual server instances**.
1. Select a virtual server instance from the list.
1. Click the **Storage** tab to see all the volumes that are attached to the server.
1. Click **Attach +** to add a volume. All available block storage volumes are displayed.
1. From the list of volumes, select the volume that you previously detached.
1. Click **Save**.

For more information about attaching volumes, see [Attaching a {{site.data.keyword.block_storage_is_short}} volume](/docs/vpc?topic=vpc-attaching-block-storage&interface=ui).

## Detaching and transferring volumes from the CLI
{: #detach-transfer-cli}
{: cli}

Before you begin, [set up your CLI environment](/docs/vpc?topic=vpc-managing-block-storage&interface=cli#manage-bs-setup-cli).

### Detaching a volume from a virtual server instance from the CLI
{: #detach-block-storage-vsi-cli}
{: help}
{: support}

Use the `instance-volume-attachment-detach` command to detach a volume from an instance and delete the volume attachment. The block storage volume is not deleted; you can later [attach it to another instance](/docs/vpc?topic=vpc-attaching-block-storage&interface=cli#attaching-block-storage-cli).

In the syntax for this command, INSTANCE is the ID or name of the instance. VOLUME_ATTACHMENT is the ID or name of the volume attachment. You can specify multiple volume attachments. For more information about volume attachments, see the CLI reference for [creating a volume attachment](/docs/vpc?topic=vpc-vpc-reference&interface=cli#instance-volume-attachment-add).

```sh
ibmcloud is instance-volume-attachment-detach INSTANCE (VOLUME_ATTACHMENT1 VOLUME_ATTACHMENT2 ...) [--output JSON] [-f, --force] [-q, --quiet]
```
{: pre}

```sh
ibmcloud is instance-volume-attachment-detach kj-test-ro one-true-pairing
```
{: pre}

```sh
This will delete volume attachment one-true-pairing and cannot be undone. Continue [y/N] ?> y
Deleting volume attachment one-true-pairing from instance kj-test-ro under account Test Account as user test.user@ibm.com...
OK
Volume attachment one-true-pairing is deleted.

```
{: screen}

For more information about available command options, see [`ibmcloud is instance-volume-attachment-detach`](/docs/cli?topic=cli-vpc-reference#instance-volume-attachment-detach).

A boot volume cannot be detached from an instance while the instance exists. If you want to keep the boot volume after the instance is deleted, make sure that the `auto-delete` option in the volume attachment is set to `false`.
{: note}

### Transferring a volume from the CLI
{: #transfer-block-storage-cli}

To transfer a volume to another instance, first [detach the volume from its current instance](#detach-block-storage-vsi-cli). Then, create a volume attachment on the target instance by using the `instance-volume-attachment-add` command.

```sh
ibmcloud is instance-volume-attachment-add NAME INSTANCE_ID VOLUME_ID [--auto-delete true | false] [--json]
```
{: pre}

See the following example.

```sh
ibmcloud is instance-volume-attachment-add otp1 0757_11f5db7f-35a1-4678-bcbd-c85204e09507 demo-volume-update --auto-delete true
```
{: pre}

For more information about attaching volumes, including attaching volumes to bare metal servers, see [Attaching a {{site.data.keyword.block_storage_is_short}} volume](/docs/vpc?topic=vpc-attaching-block-storage&interface=cli).

## Detaching and transferring volumes with the API
{: #detach-transfer-api}
{: api}

Manage volume attachments programmatically by making requests to the [VPC REST APIs](/docs/apis/vpc).

### Detaching a volume from a virtual server instance with the API
{: #detach-block-storage-vsi-api}

Make a `DELETE /instances/{instance_id}/volume_attachments/{id}` request and specify the volume attachment ID to delete a volume attachment. Deleting a volume attachment detaches a volume from an instance.

```sh
curl -X DELETE "$vpc_api_endpoint/v1/instances/$instance_id/volume_attachments/$volume_attachment_id?version=2022-04-22&generation=2" \
-H "Authorization: Bearer $iam_token"

```
{: pre}

A boot volume cannot be detached from an instance while the instance exists. If you want to keep the boot volume after the instance is deleted, make sure that the `delete_volume_on_instance_delete` property in the volume attachment is set to `false`.
{: note}

Verify that the volume is detached from the instance by making a `GET /instances/{instance_id}` call.

### Transferring a volume with the API
{: #transfer-block-storage-api}

To transfer a volume to another instance, first [detach the volume from its current instance](#detach-block-storage-vsi-api). Then, make a `POST /instances/{instance_id}/volume_attachments` request to the target instance and specify the volume ID.

```sh
curl -X POST "$vpc_api_endpoint/v1/instances/$instance_id/volume_attachments?version=2021-04-20&generation=2" \
-H "Authorization: Bearer $iam_token" \
-d '{
      "delete_volume_on_instance_delete": false,
      "name": "my-volume-attachment-data-5iops",
      "volume": {"id": "d8b26921-1409-4c2f-9b46-39b5b6e0b945"}
    }'
```
{: pre}

For more information about attaching volumes, including attaching volumes to bare metal servers, see [Attaching a {{site.data.keyword.block_storage_is_short}} volume](/docs/vpc?topic=vpc-attaching-block-storage&interface=api).

## Detaching and transferring volumes with Terraform
{: #detach-transfer-terraform}
{: terraform}

Before you begin, [set up your Terraform environment](/docs/vpc?topic=vpc-managing-block-storage&interface=terraform#manage-bs-setup-terraform).

### Detaching a volume with Terraform
{: #detach-block-storage-vol-terraform}

To detach a volume, remove the `ibm_is_instance_volume_attachment` resource that attaches it to the instance.

1. In your Terraform configuration file, confirm that the attachment resource sets `delete_volume_on_attachment_delete = false`. If it's `true`, the volume is deleted with the attachment. If you change this value, run `terraform apply` before you continue.
1. Delete the `ibm_is_instance_volume_attachment` resource block for the volume.
1. Run `terraform apply` to apply the change.

   ```sh
   terraform apply
   ```
   {: pre}

   The terraform displays a plan that shows the attachment is marked for destruction. Confirm the plan to proceed.

### Transferring a volume with Terraform
{: #transfer-block-storage-vol-terraform}

To transfer a volume to another instance, detach the volume from its current instance. Then, add an `ibm_is_instance_volume_attachment` resource that specifies the target instance and the volume, as shown in [Attaching a stand-alone volume with Terraform](/docs/vpc?topic=vpc-attaching-block-storage&interface=terraform#attach-block-storage-terraform), and run `terraform apply`.
