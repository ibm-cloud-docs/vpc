---

copyright:
  years: 2026
lastupdated: "2026-12-17"

keywords: Block storage for VPC, volume attachment, auto-delete, autodelete, delete volume on instance delete, rename attachment

subcollection: vpc

---

{{site.data.keyword.attribute-definition-list}}

# Updating {{site.data.keyword.block_storage_is_short}} volume attachments and the auto-delete setting
{: #updating-volume-attachments}

Rename a volume attachment, or choose whether a {{site.data.keyword.block_storage_is_short}} volume is deleted when its virtual server instance is deleted, by using the console, CLI, API, or Terraform.
{: shortdesc}

A volume attachment connects a volume to a virtual server instance. The auto-delete setting controls whether the volume is deleted when you delete the instance. In the CLI, it is the `--auto-delete` option. In the API and Terraform, it is the `delete_volume_on_instance_delete` property.

To rename a volume attachment or change the auto-delete setting, you need the Editor role or higher on {{site.data.keyword.vsi_is_short}}. For more information, see [IAM roles and actions for {{site.data.keyword.vsi_is_short}}](/docs/iam?topic=iam-iam-service-roles-actions#is.instance-roles).

Renaming a volume attachment isn't available in the console. To rename an attachment, use the CLI, API, or Terraform instructions.
{: note}

## Updating volume attachments in the console
{: #update-attachments-ui}
{: ui}

### Updating the Auto-delete setting of a {{site.data.keyword.block_storage_is_short}} volume
{: #update-auto-delete-block-storage-vol-ui}

By using the **Auto-delete** feature, you can specify that a block storage volume is deleted when you delete the instance to which it is attached. For data volumes, this option is disabled by default.

When boot volumes are created during instance creation, automatic deletion is enabled by default. When you delete the instance, the boot volume is also deleted unless you disable this feature.

Enabling **Auto-delete** on a volume that contains data that you want to keep results in permanent data loss when you delete the instance.
{: important}

To change the default setting of the **Auto-delete** option for an existing block storage volume, follow these steps:

1. Locate the virtual server instance to which the volume is attached. In the [{{site.data.keyword.cloud_notm}} console](/login){: external}, click the **Navigation menu** icon ![Navigation menu icon](../icons/icon_hamburger.svg "Menu") **> Infrastructure** ![VPC icon](../icons/vpc.svg "Infrastructure") **> Compute > Virtual server instances**.
1. Click the **Storage** tab to see all the volumes that are attached to the server.
1. Locate the volume in the list and click the toggle in the **Auto-delete** column to enable or disable the feature.

Alternatively, go to the list of all block storage volumes. In the console, click the **Navigation menu** icon ![Navigation menu icon](../icons/icon_hamburger.svg "Menu") **> Infrastructure** ![VPC icon](../icons/vpc.svg "Infrastructure") **> Storage > Block Storage volumes**. Click the volume name. On the **Volume details** page, under **Attached instances**, click the **Auto-delete** toggle to enable or disable automatic deletion.

You can also enable or disable the **Auto-delete** option for volumes when you create an instance. For more information, see [Create and attach a {{site.data.keyword.block_storage_is_short}} volume when you create an instance](/docs/vpc?topic=vpc-creating-block-storage#create-from-vsi).

## Updating volume attachments from the CLI
{: #update-attachments-cli}
{: cli}

Before you begin, [set up your CLI environment](/docs/vpc?topic=vpc-managing-block-storage&interface=cli#manage-bs-setup-cli).

### Updating a volume attachment from the CLI
{: #update-attachment-block-storage-cli}

You can update the volume attachment name and change the default autodelete setting with the `instance-volume-attachment-update` command.

```sh
ibmcloud is instance-volume-attachment-update INSTANCE_ID VOLUME_ATTACHMENT_ID [--name NEW_NAME] [--auto-delete true | false] [--json]
```
{: pre}

Use the `--name` option and specify a new name for the volume attachment. Specify `--auto-delete true` to make sure that the volume is automatically deleted when the instance is deleted. Specify `--auto-delete false`, if you want to keep the volume as a stand-alone volume after the instance is deleted.

```sh
ibmcloud is instance-volume-attachment-update doc-test-ro otp1 --name one-true-pairing --auto-delete false
```
{: pre}

```sh
Updating volume attachment otp1 of instance doc-test-ro under account Test Account as user test.user@ibm.com...
ID                0757-6757e676-0bf5-4b79-9a5b-29c24e17420c
Name              one-true-pairing
Volume            ID                                          Name
                  r014-dee9736d-08ee-4992-ba8d-3b64a4f0baac   demo-volume-update

Status            attached
Bandwidth(Mbps)   393
Type              data
Device            0757-6757e676-0bf5-4b79-9a5b-29c24e17420c-bxsh7
Auto delete       false
Created           2023-06-29T18:14:57+00:00
```
{: screen}

For more information about available command options, see [`ibmcloud is instance-volume-attachment-update`](/docs/cli?topic=cli-vpc-reference#instance-volume-attachment-update).

## Updating volume attachments with the API
{: #update-attachments-api}
{: api}

Manage volume attachments programmatically by making requests to the [VPC REST APIs](/docs/apis/vpc).

### Updating a volume attachment with the API
{: #update-attachment-block-storage-api}

Make a `PATCH /instances/$instance_id/volume_attachments/$volume_attachment_id` call and specify the IDs of the instance and the volume attachment. In the request body, specify the new name of the attachment, the new value of the `delete_volume_on_instance_delete` property, or both.

- If `delete_volume_on_instance_delete` is `true`, the attached volume is deleted when the instance is deleted.
- If `delete_volume_on_instance_delete` is `false`, the volume is retained as a stand-alone volume when the instance is deleted.

```sh
curl -X PATCH "$vpc_api_endpoint/v1/instances/$instance_id/volume_attachments/$volume_attachment_id?version=2022-04-22&generation=2" \
-H "Authorization: Bearer $iam_token" \
-d '{
      "delete_volume_on_instance_delete": false,
      "name": "my-volume-attachment-data-5iops-updated"
    }'
```
{: pre}

A successful response looks like the following example.

```json
{
  "created_at": "2022-04-22T16:35:47.000Z",
  "delete_volume_on_instance_delete": false,
  "href": "https://us-south.iaas.cloud.ibm.com/v1/instances/8f06378c-ed0e-481e-b98c-9a6dfbee1ed5/volume_attachments/9f2a645e-19c1-4f8f-b062-46b9e0671999",
  "id": "9f2a645e-19c1-4f8f-b062-46b9e0671999",
  "name": "my-volume-attachment-data-5iops-updated",
  "status": "attached",
  "type": "data",
  "volume": {
    "crn": "crn:[...]",
    "href": "https://us-south.iaas.cloud.ibm.com/v1/volumes/d8b26921-1409-4c2f-9b46-39b5b6e0b945",
    "id": "d8b26921-1409-4c2f-9b46-39b5b6e0b945",
    "name": "my-volume-data-5iops"
  }
}
```
{: screen}

## Updating volume attachments with Terraform
{: #update-attachments-terraform}
{: terraform}

Before you begin, [set up your Terraform environment](/docs/vpc?topic=vpc-managing-block-storage&interface=terraform#manage-bs-setup-terraform).

### Updating a volume attachment with Terraform
{: #update-attachment-block-storage-terraform}

To change the name of a volume attachment or the auto-delete setting, update the `name` or `delete_volume_on_instance_delete` argument of the `ibm_is_instance_volume_attachment` resource. If `delete_volume_on_instance_delete` is `true`, the volume is deleted when the instance is deleted. If you want to retain the volume after the instance is deleted, specify `false`.

The following example renames the attachment and keeps the volume when the instance is deleted. The change is applied to the existing attachment without re-creating it.

```terraform
resource "ibm_is_instance_volume_attachment" "example" {
  instance = ibm_is_instance.example.id

  name   = "my-volume-attachment-data-5iops-updated"
  volume = ibm_is_volume.example.id

  delete_volume_on_instance_delete = false
}
```
{: codeblock}

To change the auto-delete setting of a boot volume, update the `auto_delete_volume` argument in the `boot_volume` block of the `ibm_is_instance` resource.

Changing the `name` or `delete_volume_on_instance_delete` argument updates the existing attachment. However, some changes force the creation of a new resource. Such changes are the ones that affect the `instance`, `volume`, `encryption_key`, `snapshot`, `snapshot_crn`, and `allowed_use` arguments of the `ibm_is_instance_volume_attachment` resource.

For more information about the arguments and attributes, see [ibm_is_instance_volume_attachment](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/resources/is_instance_volume_attachment){: external} and [ibm_is_instance](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/resources/is_instance){: external}.
