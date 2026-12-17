---

copyright:
  years: 2026
lastupdated: "2026-12-17"

keywords: Block storage for VPC, rename volume, change volume name, edit volume name, volume name, volume naming rules

subcollection: vpc

---

{{site.data.keyword.attribute-definition-list}}

# Renaming a {{site.data.keyword.block_storage_is_short}} volume
{: #renaming-volumes}

Rename a {{site.data.keyword.block_storage_is_short}} volume to make it easier to identify. Use the console, CLI, API, or Terraform.
{: shortdesc}

To rename a volume, you need the Editor role or higher on {{site.data.keyword.block_storage_is_short}}. For more information, see [IAM roles and actions for {{site.data.keyword.block_storage_is_short}}](/docs/iam?topic=iam-iam-service-roles-actions#is.volume-roles).

Valid volume names can include a combination of lowercase alphanumeric characters (a-z, 0-9) and the hyphen (-), up to 63 characters. Volume names must begin with a lowercase letter. Volume names must be unique across the entire VPC infrastructure. For example, if you create two volumes with the same name in the same account and region, a `volume name duplicate` error is triggered.
{: important}

## Renaming a volume in the console
{: #rename-update-ui}
{: ui}

### Renaming a {{site.data.keyword.block_storage_is_short}} volume in the console
{: #rename-block-storage-vol-ui}

To rename an existing volume, complete the following steps.

1. Go to the list of all block storage volumes. In the [{{site.data.keyword.cloud_notm}} console](/login){: external}, click the **Navigation menu** icon ![Navigation menu icon](../icons/icon_hamburger.svg "Menu") **> Infrastructure** ![VPC icon](../icons/vpc.svg "Infrastructure") **> Storage > Block Storage volumes**.
1. Locate the volume and then click the name of the volume to go to the **Volume details** page.
1. Click the **Edit icon** ![Edit icon](../icons/edit-tagging.svg "Edit") after the name of the volume to edit the name. Provide a valid volume name.
1. Confirm your edit.

## Renaming a volume from the CLI
{: #rename-update-cli}
{: cli}

Before you begin, [set up your CLI environment](/docs/vpc?topic=vpc-managing-block-storage&interface=cli#manage-bs-setup-cli).

1. To change a volume name, specify either the volume name or ID and then indicate the new name.

```sh
ibmcloud is volume-update VOLUME_ID [--name NEW_NAME] [--json]
```
{: pre}

See the following example.

```sh
ibmcloud is volume-update r006-5ed4006b-3dac-4c95-8eeb-4aa9a85cbd34 --name my-data-volume
```
{: pre}

```sh
Updating volume r006-5ed4006b-3dac-4c95-8eeb-4aa9a85cbd34 under account Test Account as user test.user@ibm.com...

ID                                     r006-5ed4006b-3dac-4c95-8eeb-4aa9a85cbd34
Name                                   my-data-volume
CRN                                    crn:v1:bluemix:public:is:us-south-2:a/a1234567::volume:r006-5ed4006b-3dac-4c95-8eeb-4aa9a85cbd34
Status                                 available
Attachment state                       unattached
Capacity                               100
IOPS                                   3000
Bandwidth(Mbps)                        393
Profile                                general-purpose
Encryption key                         -
Encryption                             provider_managed
Resource group                         defaults
Created                                2025-01-22T00:54:01+00:00
Zone                                   us-south-2
Health State
Volume Attachment Instance Reference   -
Source snapshot                        ID                                          Name
                                       r006-8428038a-a399-4894-8c84-c8d7a4a75fae   wdc-fst-rstore-c6a092f34118-4505

Active                                 false
Adjustable IOPS                        false
Busy                                   false
Tags                                   -
Storage Generation                     1
```
{: screen}

## Renaming a volume with the API
{: #rename-update-api}
{: api}

Manage your block storage programmatically by making requests to the [VPC REST APIs](/docs/apis/vpc).

Make a `PATCH /volumes/{id}` call and specify a new name for the volume.

```sh
curl -X PATCH "$vpc_api_endpoint/v1/volumes/$volume_id?version=2022-04-22&generation=2"  \
-H "Authorization: Bearer $iam_token" \
-d '{
      "name": "my-volume-4-update"
    }'
```
{: pre}

A successful response looks like the following example.

```json
{
  "capacity": 50,
  "created_at": "2022-04-22T23:16:53.000Z",
  "crn": "crn:[...]",
  "encryption": "user_managed",
  "encryption_key": {
    "crn": "crn:[...]"
  },
  "href": "https://us-south.iaas.cloud.ibm.com/v1/volumes/2d1bb5a8-40a8-447a-acf7-0eadc8aeb054",
  "id": "2d1bb5a8-40a8-447a-acf7-0eadc8aeb054",
  "iops": 100,
  "name": "my-volume-4-update",
  "profile": {
    "href": "https://us-south.iaas.cloud.ibm.com/v1/volume/profiles/custom",
    "name": "custom"
  },
  "resource_group": {
    "href": "https://resource-controller.cloud.ibm.com/v2/resource_groups/4bbce614c13444cd8fc5e7e878ef8e21",
    "id": "4bbce614c13444cd8fc5e7e878ef8e21",
    "name": "Default"
  },
  "status": "available",
  "status_reasons": [],
  "volume_attachments": [],
  "zone": {
    "href": "https://us-south.iaas.cloud.ibm.com/v1/regions/us-south/zones/us-south-2",
    "name": "us-south-2"
  }
}
```
{: screen}

## Renaming a volume with Terraform
{: #rename-update-terraform}
{: terraform}

Before you begin, [set up your Terraform environment](/docs/vpc?topic=vpc-managing-block-storage&interface=terraform#manage-bs-setup-terraform).

To change the name of a volume, update the `name` argument of the existing `ibm_is_volume` resource and run `terraform apply`. The following example changes the name of the volume to `my-new-name-volume`. The change is applied to the existing volume without re-creating it.

```terraform
resource "ibm_is_volume" "example" {
  name    = "my-new-name-volume"
  profile = "10iops-tier"
  zone    = "us-south-1"
}
```
{: codeblock}

You can change various attributes of a volume, for example its name, tags, capacity, and IOPS. However, some changes force the creation of a new resource. Such changes are the ones that affect zone, resource group, resource controller, and encryption key attributes. For more information about the arguments and attributes, see [ibm_is_volume](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/resources/is_volume){: external}.

Instead of managing individual resources, you can use the [IBM Terraform Module for VPC (Volume submodule)](https://github.com/terraform-ibm-modules/terraform-ibm-vpc/tree/main/modules/volume){: external} to update volumes by changing module input variables and running `terraform apply` again.
{: tip}
