---

copyright:
  years: 2026
lastupdated: "2026-12-17"

keywords: Block storage for VPC, boot volume, update volume, allowed use, allowed_use, usage constraints, secure boot, CEL expression

subcollection: vpc

---

{{site.data.keyword.attribute-definition-list}}

# Updating allowed-use properties of {{site.data.keyword.block_storage_is_short}} boot volumes
{: #volumes-vpc-allowed-use}

Update the allowed-use properties of a boot volume to control whether the volume can be used to provision virtual server instances.
{: shortdesc}

The allowed-use properties of a boot volume are inherited from the image or snapshot that the volume was created from. The properties comprise a Boolean [Common Expression Language](https://github.com/cel-expr/cel-spec/blob/master/doc/langdef.md){: external} (CEL) expression for virtual server instances and another for bare metal servers. When the virtual server expression evaluates to `true`, provisioning is allowed with the boot volume or with an image that was created from the boot volume. When it evaluates to `false`, provisioning is blocked. By default, an expression is `true`, which means that no provisioning is blocked.

For more information about the expression variables that you can use, such as `enable_secure_boot` and `gpu.count`, see [Adding allowed-use expressions to custom images](/docs/vpc?topic=vpc-custom-image-allowed-use-expressions&interface=ui).

The following properties can be updated.

| Property | Description |
|----------|-------------|
| Instance | The expression that is evaluated when you provision a virtual server instance. |
| Bare metal server | The bare metal server expression that is stored with the volume. Boot volumes aren't supported on bare metal servers, but the property is returned and can be updated. |
| API version | The version of the API that the expressions were written for. If you don't specify a value, the version of the API request is used. |
{: caption="Allowed-use properties of a boot volume" caption-side="bottom"}
{: summary="The table has row and column headers. The row headers identify the allowed-use property. The column headers identify the description of the property."}

To update the allowed-use properties of a volume, you must have the `is.volume.volume.manage-allowed-use` IAM action. This action is included in the Editor and Administrator roles for {{site.data.keyword.block_storage_is_short}}. For more information, see [IAM roles and actions for {{site.data.keyword.block_storage_is_short}}](/docs/iam?topic=iam-iam-service-roles-actions#is.volume-roles).
{: requirement}

You can update the allowed-use properties only on boot volumes that are not attached to an instance. The **Attachment state** of the volume must be `unattached`.
{: important}

{{site.data.keyword.block_storage_is_short}} boot volumes are not supported on bare metal servers. The console shows and edits only the virtual server expression. The CLI and API also return the bare metal server expression, and you can update it with the CLI, API, or Terraform.
{: note}

## Updating the allowed-use properties of a boot volume in the console
{: #volume-update-allowed-use-ui}
{: ui}

In the console, the **Virtual server expression** field on the **Volume details** page shows the allowed-use expression that is evaluated when you provision a virtual server instance. You can edit the expression only when the volume is not attached to an instance. For an attached volume, the **Edit icon** is disabled, and the tooltip says that you can't edit allowed-use expressions on attached volumes.

To update the expression, complete the following steps.

1. Go to the list of all block storage volumes. In the [{{site.data.keyword.cloud_notm}} console](/login){: external}, click the **Navigation menu** icon ![Navigation menu icon](../icons/icon_hamburger.svg "Menu") **> Infrastructure** ![VPC icon](../icons/vpc.svg "Infrastructure") **> Storage > Block Storage volumes**.
1. Locate the unattached boot volume and then click the name of the volume to go to the **Volume details** page.
1. In the **Virtual server expression** field, click the **Edit icon** ![Edit icon](../icons/edit-tagging.svg "Edit"). The **Edit allowed-use expression** side panel opens. The **Current expression** field shows the expression that is set. The default expression is `true`.
1. Select an **Expression mode**.
   * **Builder**: Click **Add a rule** to build the expression. The **Current expression** field updates as you add rules.
   * **Custom**: Enter the expression directly. For the variables that you can use, see [Adding allowed-use expressions to custom images](/docs/vpc?topic=vpc-custom-image-allowed-use-expressions&interface=ui).
1. Click **Save**.

To update the API version or the bare metal server expression, use the CLI, API, or Terraform.
{: note}

## Updating the allowed-use properties of a boot volume from the CLI
{: #volume-update-allowed-use-cli}
{: cli}

Before you begin, [set up your CLI environment](/docs/vpc?topic=vpc-managing-block-storage&interface=cli#manage-bs-setup-cli).

1. Confirm that the boot volume is unattached. In the output of the following command, the **Attachment state** is `unattached`.

   ```sh
   ibmcloud is volume VOLUME_ID
   ```
   {: pre}

1. Update the allowed-use properties. Specify the volume name or ID and the properties that you want to change.

   ```sh
   ibmcloud is volume-update VOLUME [--allowed-use-api-version, --au-api-version ALLOWED_USE_API_VERSION] [--allowed-use-bare-metal-server, --au-bms ALLOWED_USE_BARE_METAL_SERVER] [--allowed-use-instance, --au-ins ALLOWED_USE_INSTANCE]
   ```
   {: pre}

   See the following example. It sets the virtual server instance expression to `enable_secure_boot==true`, so that a virtual server instance can be provisioned with the volume only when secure boot is enabled. The other allowed-use properties are unchanged.

   ```sh
   ibmcloud is volume-update r006-ffd35abe-6ca2-4f0c-9121-fbd1319f5425 --allowed-use-instance "enable_secure_boot==true"
   ```
   {: pre}

   ```sh
   Updating volume r006-ffd35abe-6ca2-4f0c-9121-fbd1319f5425 under account Test Account as user test.user@ibm.com...

   ID                                     r006-ffd35abe-6ca2-4f0c-9121-fbd1319f5425
   Name                                   my-boot-volume
   CRN                                    crn:v1:bluemix:public:is:us-south-2:a/a1234567::volume:r006-ffd35abe-6ca2-4f0c-9121-fbd1319f5425
   Status                                 updating
   Attachment state                       unattached
   Capacity                               100
   IOPS                                   3000
   Bandwidth(Mbps)                        393
   Profile                                general-purpose
   Encryption key                         -
   Encryption                             provider_managed
   Resource group                         defaults
   Created                                2026-12-16T08:56:00-06:00
   Zone                                   us-south-2
   Health State                           ok
   Volume Attachment Instance Reference   -
   Source snapshot                        ID                                          Name
                                          r006-a0028d95-3105-4feb-948f-6830820b1174   my-snapshot

   Operating system                       Ubuntu Linux 22.04 LTS Jammy Jellyfish Minimal Install (amd64)
   Source image                           ID                                          Name
                                          r018-cac69995-6138-4a24-bfc2-82f972347d88   my-image

   Active                                 false
   Adjustable IOPS                        false
   Adjustable Capacity States             attached
   Busy                                   false
   Tags                                   -
   Storage Generation                     1
   Allowed Use API Version                2025-04-17
   Allowed Use Bare Metal Server          true
   Allowed Use Instance                   enable_secure_boot==true
   ```
   {: screen}

   To also set the API version, add the `--allowed-use-api-version` option to the command, for example `--allowed-use-api-version "2025-04-17"`.

## Updating the allowed-use properties of a boot volume with the API
{: #volume-update-allowed-use-api}
{: api}

Before you begin, [set up your API environment](/docs/vpc?topic=vpc-managing-block-storage&interface=api#manage-bs-setup-api).

1. Confirm that the boot volume is unattached. Make a `GET /volumes/{id}` call and verify that the `volume_attachments` property is empty.

   ```sh
   curl -X GET "$vpc_api_endpoint/v1/volumes/$volume_id?version=2025-03-31&generation=2" \
   -H "Authorization: Bearer $iam_token"
   ```
   {: pre}

1. Make a `PATCH /volumes/{id}` call and specify the `allowed_use` properties that you want to update.

   ```sh
   curl -X PATCH "$vpc_api_endpoint/v1/volumes/$volume_id?version=2025-03-31&generation=2" \
   -H "Authorization: Bearer $iam_token" \
   -d '{
         "allowed_use": {
           "instance": "enable_secure_boot==true"
         }
       }'
   ```
   {: pre}

   A successful response includes the updated `allowed_use` property.

   ```json
   {
     "active": false,
     "busy": false,
     "capacity": 100,
     "id": "r006-9a40241d-d116-4fc3-83ea-6134d30ee33c",
     "name": "my-boot-volume",
     "allowed_use": {
       "api_version": "2025-03-31",
       "bare_metal_server": "true",
       "instance": "enable_secure_boot==true"
     },
     "volume_attachments": [],
     ...
   }
   ```
   {: screen}

## Updating the allowed-use properties of a boot volume with Terraform
{: #volume-update-allowed-use-terraform}
{: terraform}

Before you begin, [set up your Terraform environment](/docs/vpc?topic=vpc-managing-block-storage&interface=terraform#manage-bs-setup-terraform).

To change the allowed-use properties of a boot volume, update the `allowed_use` argument of the existing `ibm_is_volume` resource and run `terraform apply`. The volume must be unattached.

```terraform
resource "ibm_is_volume" "example" {
  name    = "my-boot-volume"
  profile = "general-purpose"
  zone    = "us-south-2"
  allowed_use {
    instance = "enable_secure_boot==true"
  }
}
```
{: codeblock}

For more information about the arguments and attributes, see [ibm_is_volume](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/resources/is_volume){: external}.

## Next steps
{: #volumes-vpc-allowed-use-next-steps}

* [Viewing {{site.data.keyword.block_storage_is_short}} volumes](/docs/vpc?topic=vpc-viewing-block-storage)
* [Updating allowed-use properties of snapshots](/docs/vpc?topic=vpc-snapshots-vpc-allowed-use)
* [Adding allowed-use expressions to custom images](/docs/vpc?topic=vpc-custom-image-allowed-use-expressions&interface=ui)
