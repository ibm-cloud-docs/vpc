---

copyright:
  years: 2026
lastupdated: "2026-12-17"

keywords: Block storage for VPC, volume software attachment, software attachment, rename software attachment, catalog image, software billing plan

subcollection: vpc

---

{{site.data.keyword.attribute-definition-list}}

# Managing {{site.data.keyword.block_storage_is_short}} volume software attachments
{: #managing-volume-software-attachments}

View a {{site.data.keyword.block_storage_is_short}} volume software attachment and rename it by using the CLI, API, or Terraform.
{: shortdesc}

A volume software attachment contains the software plan and licensable software details for a volume. You can't directly create a software attachment. The software attachment is automatically created when a volume is created from a catalog image with an associated software billing plan.

To view a volume software attachment, you need the Viewer role or higher on {{site.data.keyword.block_storage_is_short}}. To rename one, you need the Editor role or higher. For more information, see [IAM roles and actions for {{site.data.keyword.block_storage_is_short}}](/docs/iam?topic=iam-iam-service-roles-actions#is.volume-roles).

## Managing volume software attachments in the console
{: #manage-software-attachments-ui}
{: ui}

Viewing and updating a volume software attachment is not supported in the console. To retrieve or update a volume software attachment, use the CLI, API, or Terraform instructions.

## Managing volume software attachments from the CLI
{: #manage-software-attachments-cli}
{: cli}

Before you begin, [set up your CLI environment](/docs/vpc?topic=vpc-managing-block-storage&interface=cli#manage-bs-setup-cli).

### Retrieving a volume software attachment from the CLI
{: #retrieve-software-attachment-cli}

You can retrieve a specific volume software attachment by ID or name from the CLI. Use [`ibmcloud is volume-software-attachment`](/docs/vpc?topic=vpc-vpc-reference#volume-software-attachment-view). The `VOLUME` variable is the ID or name of the volume. The `SWAC` variable is the volume software attachment ID or name.

```sh
ibmcloud is volume-software-attachment VOLUME SWAC [--output JSON] [-q, --quiet]
```
{: pre}

The following example retrieves the software attachment with ID `r134-ce6ce92a-cb86-4340-adb3-226825673619` for the volume `cli-vol`.

```sh
ibmcloud is volume-software-attachment cli-vol r134-ce6ce92a-cb86-4340-adb3-226825673619
```
{: pre}

For more information about available command options, see [`ibmcloud is volume-software-attachment`](/docs/vpc?topic=vpc-vpc-reference#volume-software-attachment-view).

### Updating a volume software attachment from the CLI
{: #update-software-attachment-cli}

You can update the name of a volume software attachment from the CLI.

To update the name of a volume software attachment, use [`ibmcloud is volume-software-attachment-update`](/docs/vpc?topic=vpc-vpc-reference#volume-software-attachment-update). The `VOLUME` variable is the ID or name of the volume. The `SWAC` variable is the volume software attachment ID or name. The `--name` value is the new name of the volume software attachment.

```sh
ibmcloud is volume-software-attachment-update VOLUME SWAC --name NEW_NAME [--output JSON] [-q, --quiet]
```
{: pre}

The following example renames the software attachment `my-volume-software-attachment` to `my-renamed-volume-software-attachment` for the volume `my-volume`.

```sh
ibmcloud is volume-software-attachment-update my-volume my-volume-software-attachment --name my-renamed-volume-software-attachment
```
{: pre}

## Managing volume software attachments with the API
{: #manage-software-attachments-api}
{: api}

Manage volume software attachments programmatically by making requests to the [VPC REST APIs](/docs/apis/vpc).

### Retrieving a volume software attachment with the API
{: #retrieve-software-attachment-api}

Make a `GET /volumes/{volume_id}/software_attachments/{id}` request and specify the software attachment ID and volume ID. This request retrieves a single volume software attachment.

The following example retrieves a specific software attachment with an ID of `$software_attachment_id` for a volume with a volume ID of `$volume_id`.

```sh
curl -X GET "$vpc_api_endpoint/v1/volumes/$volume_id/software_attachments/$software_attachment_id?version=2026-06-23&generation=2" \
-H "accept: application/json" \
-H "Authorization: Bearer $iam_token"
```
{: pre}

For more information, see [Retrieve a volume software attachment](/docs/apis/vpc/latest#get-volume-software-attachment) in the VPC API.

### Updating a volume software attachment with the API
{: #update-software-attachment-api}

Make a `PATCH /volumes/{volume_id}/software_attachments/{id}` request and specify the software attachment ID and volume ID. In the request body, specify the new name of the software attachment.

The following example renames a software attachment with an ID of `$software_attachment_id` for a volume with a volume ID of `$volume_id`.

```sh
curl -X PATCH "$vpc_api_endpoint/v1/volumes/$volume_id/software_attachments/$software_attachment_id?version=2026-06-23&generation=2" \
-H "accept: application/json" \
-H "Content-Type: application/merge-patch+json" \
-H "Authorization: Bearer $iam_token" \
-d '{"name": "my-renamed-volume-software-attachment"}'
```
{: pre}

For more information, see [Update a volume software attachment](/docs/apis/vpc/latest#update-volume-software-attachment) in the VPC API.

## Managing volume software attachments with Terraform
{: #manage-software-attachments-terraform}
{: terraform}

Before you begin, [set up your Terraform environment](/docs/vpc?topic=vpc-managing-block-storage&interface=terraform#manage-bs-setup-terraform).

### Retrieving a volume software attachment with Terraform
{: #retrieve-software-attachment-terraform}

To retrieve a specific volume software attachment by ID, use the `ibm_is_volume_software_attachment` data source. Specify the `volume_id` and `is_volume_software_attachment_id` arguments.

```terraform
data "ibm_is_volume_software_attachment" "is_volume_software_attachment_instance" {
  volume_id                        = ibm_is_volume_software_attachment.is_volume_software_attachment_instance.volume_id
  is_volume_software_attachment_id = ibm_is_volume_software_attachment.is_volume_software_attachment_instance.is_volume_software_attachment_id
}
```
{: codeblock}

For more information, see [ibm_is_volume_software_attachment](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/data-sources/is_volume_software_attachment){: external}.

### Updating a volume software attachment with Terraform
{: #update-software-attachment-terraform}

Use the `ibm_is_volume_software_attachment` resource to manage an existing software attachment. Terraform adopts the existing attachment and sets its name. The `volume_id` argument is the volume identifier. The `name` argument is the name to set on the volume software attachment.

The following example sets the name of the software attachment.

```terraform
resource "ibm_is_volume_software_attachment" "is_volume_software_attachment_instance" {
  name      = "my-software-attachment"
  volume_id = "volume_id"
}
```
{: codeblock}

After you define the resource, run `terraform apply` to adopt the attachment and apply the name.

To rename an existing software attachment, update the `name` argument, run `terraform plan` to preview the changes, and then run `terraform apply` to apply them.

You can't delete a software attachment by using Terraform. The lifecycle of a software attachment is linked to the volume that it is associated with. Running `terraform destroy` on the `ibm_is_volume_software_attachment` resource removes it only from the Terraform state.

For more information, see [ibm_is_volume_software_attachment](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/resources/is_volume_software_attachment){: external}.
