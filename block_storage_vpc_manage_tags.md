---

copyright:
  years: 2026
lastupdated: "2026-12-17"

keywords: Block storage for VPC, user tags, access management tags, volume tags, backup policy tags, tag a volume, IAM access tags

subcollection: vpc

---

{{site.data.keyword.attribute-definition-list}}

# Managing tags for {{site.data.keyword.block_storage_is_short}} volumes
{: #managing-volume-tags}

Add user tags and access management tags to {{site.data.keyword.block_storage_is_short}} volumes by using the console, CLI, API, or Terraform.
{: shortdesc}

User tags are labels that you add to a volume. Backup policies use user tags to identify the volumes to back up.

Access management tags are metadata that you can add to your block storage to help organize access control resource relationships. You first create the tag and then apply it to a new volume or to an existing volume. You can apply the same access management tag to multiple block storage volumes. You then assign access to the tag in Identity and Access Management (IAM). Optionally, you can create an IAM access group and manage users.

Backup policies don't use access management tags to create backup snapshots. A backup policy creates a snapshot when a user tag on a volume matches a backup policy tag for target resources. For more information, see [Using backup policies](/docs/vpc?topic=vpc-backup-use-policies).
{: note}

Each resource can have up to 1000 user tags and up to 250 access management tags. You can attach or detach up to 100 tags in the same operation.

To add or remove user tags on a volume, you need the Editor role or higher on {{site.data.keyword.block_storage_is_short}}. To add or remove access management tags on a volume, you need the Administrator role on {{site.data.keyword.block_storage_is_short}}. For more information, see [IAM roles and actions for {{site.data.keyword.block_storage_is_short}}](/docs/iam?topic=iam-iam-service-roles-actions#is.volume-roles).

## Managing volume tags in the console
{: #manage-tags-ui}
{: ui}

### Adding user tags to a {{site.data.keyword.block_storage_is_short}} volume in the console
{: #add-user-tags-block-storage-vol-ui}

Add user tags to block storage from the list of volumes or the volumes details page.

1. Go to the list of block storage volumes. In the [{{site.data.keyword.cloud_notm}} console](/login){: external}, click the **Navigation menu** icon ![Navigation menu icon](../icons/icon_hamburger.svg "Menu") **> Infrastructure** ![VPC icon](../icons/vpc.svg "Infrastructure") **> Storage > Block Storage volumes**.
2. Locate the volume from the list that you want to add user tags to.
3. In the **tags** column, click **Add tags**.
4. Enter the user tags that you want to apply to this volume. Tags display as you type.

   You can also add **access management tags** to a volume. For more information, see [Adding an access management tag to a volume in the console](#add-access-mgt-tag-block-storage-vol-ui).
   {: note}

5. When you're done adding tags, click **Save**. When you refresh the screen, the list of volumes shows the number of tags that are added in the **Tags** column.

You can also add tags from the volume details page. To do so, follow these steps.

1. Go to the list of block storage volumes.
2. On the volume details, click **Add tags** next to the volume name.
3. Enter the user tags that you want to apply to this volume. When finished, click **Save**.

### Adding user tags that are associated with a backup policy to a volume in the console
{: #apply-backup-tags-block-storage-vol-ui}

You can add user tags that are associated with a backup policy to a block storage volume. Backup policies schedule automatic creation of backup snapshots. When one volume tag matches a backup policy tag for target resources, it triggers a backup of the volume contents. A backup policy defines a backup plan that schedules when backup snapshots are taken.

From the [volume details](/docs/vpc?topic=vpc-viewing-block-storage&interface=ui#view-vol-details-ui) page, you can view the backup policies that are applied to the volume and add user tags that are associated with a backup policy.

1. Go to the list of block storage volumes. In the [{{site.data.keyword.cloud_notm}} console](/login){: external}, click the **Navigation menu** icon ![Navigation menu icon](../icons/icon_hamburger.svg "Menu") **> Infrastructure** ![VPC icon](../icons/vpc.svg "Infrastructure") **> Storage > Block Storage volumes**.
2. Locate the volume that you want and click the name link.
3. From the block storage details page, click the **Backup policies** tab.
4. Click **Attach**.
5. In the side panel, select a backup policy from the list of available policies, and then select the policy tags to apply to the volume. You can also view the plan details that can help you decide whether to use that policy.
6. Click **Apply policy and tags**. The backup policy shows in the list of backup policies that are associated with the volume.

When you go to the [backup policy page](/docs/vpc?topic=vpc-backup-view-policies&interface=ui#backup-view-vol-backup-policies), the volume for which you added tags shows up in the list of volumes.

For more information about creating backups, see [Creating a backup policy](/docs/vpc?topic=vpc-backup-service-about). For more information about user tags, see [Working with tags](/docs/account?topic=account-tag).

### Creating an access management tag in the console
{: #create-access-mgt-tag-ui}

To create access management tags, you must have the administrator role on **All Account management services**. For the steps, see [Creating access management tags in the console](/docs/account?topic=account-tag&interface=ui#create-access-console).

### Adding an access management tag to a volume in the console
{: #add-access-mgt-tag-block-storage-vol-ui}

Add an access management tag to an existing volume or when you [create a volume](/docs/vpc?topic=vpc-creating-block-storage). To add access management tags to an existing volume, complete the following steps.

1. Go to the list of block storage volumes. In the [{{site.data.keyword.cloud_notm}} console](/login){: external}, click the **Navigation menu** icon ![Navigation menu icon](../icons/icon_hamburger.svg "Menu") **> Infrastructure** ![VPC icon](../icons/vpc.svg "Infrastructure") **> Storage > Block Storage volumes**.
2. Locate the volume from the list.
3. In the **tags** column, click **Add tags**.
4. Enter the access management tags in the access management tag field. Tags that you created display as you type.
5. Click **Save**.

## Managing volume tags from the CLI
{: #manage-tags-cli}
{: cli}

Before you begin, [set up your CLI environment](/docs/vpc?topic=vpc-managing-block-storage&interface=cli#manage-bs-setup-cli).

### Adding user tags to a {{site.data.keyword.block_storage_is_short}} volume from the CLI
{: #add-user-tags-block-storage-vol-cli}

Issue the `ibmcloud is volume-update VOLUME` command with the `--tags` option to update the user tags of a volume. The volume argument can be defined by either the volume ID or the volume name.

Use the same option to add tags to a volume when you create a volume by using `ibmcloud is volume-create`.
{: tip}

The following example adds the user tag `dev:test` to a volume identified by ID. The output shows information such as name, status, capacity, performance profile, and location. The updated tags appear in the response.

```sh
ibmcloud is volume-update r006-5ed4006b-3dac-4c95-8eeb-4aa9a85cbd34 --tags dev:test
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
Tags                                   dev:test
Storage Generation                     1
```
{: screen}

### Creating an access management tag from the CLI
{: #create-access-mgt-tag-cli}

To create access management tags, you must have the administrator role on **All Account management services**. For the steps, see [Creating access management tags by using the CLI](/docs/account?topic=account-tag&interface=cli#create-access-cli).

### Adding an access management tag to a volume from the CLI
{: #add-access-mgt-tag-block-storage-vol-cli}

Use the `ibmcloud resource tag-attach` command with `--tag-type access` to add an access management tag to a volume. Specify the Cloud Resource Name (CRN) of the volume with the `--resource-id` option. To find the CRN, run `ibmcloud is volume VOLUME`. Without `--tag-type access`, the command adds a user tag.

```sh
ibmcloud resource tag-attach --tag-names project:myproject --resource-id VOLUME_CRN --tag-type access
```
{: pre}

For more information, see [Attaching tags to a resource by using the CLI](/docs/account?topic=account-attaching-and-detaching-tags-on-a-resource&interface=cli#attach-cli).

## Managing volume tags with the API
{: #manage-tags-api}
{: api}

Manage tags programmatically by making requests to the [VPC REST APIs](/docs/apis/vpc) and the [Global Search and Tagging API](/apidocs/tagging){: external}.

### Adding user tags to a {{site.data.keyword.block_storage_is_short}} volume with the API
{: #add-user-tags-block-storage-vol-api}

To add user tags to a volume, get the current `Etag` value of the volume, and then update the volume with a `PATCH /volumes/{volume_id}` request.

To apply user tags to a block storage volume, follow these steps:

1. Make a `GET /volumes/{volume_id}` call and copy the hash string from the `Etag` property in the response header. You need the hash string for the `If-Match` header in step 2. To display the response header, make an API call similar to the following example.

   ```sh
   curl -sSL -D - -o /dev/null \
   "$vpc_api_endpoint/v1/volumes/$volume_id?version=2022-04-25&generation=2" \
   -H "Authorization: Bearer $iam_token"
   ```
   {: pre}

   In the response header, you see something like this:

   ```json
   HTTP/2 200
   date: Tue, 28 Apr 2022 17:48:03 GMT
   content-type: application/json; charset=utf-8
   content-length: 1049
   cf-ray: 69903d250c4966ef-DFW
   cache-control: max-age=0, no-cache, no-store, must-revalidate
   expires: -1
   strict-transport-security: max-age=31536000; includeSubDomains
   cf-cache-status: DYNAMIC
   expect-ct: max-age=604800, report-uri="[uri...]"
   pragma: no-cache
   x-content-type-options: nosniff
   x-request-id: 1fbe2384-6828-4503-ae7d-050426d1b11b
   x-xss-protection: 1; mode=block
   server: cloudflare
   etag: W/xxxyyyzzz123
   ```
   {: codeblock}

2. Make a `PATCH /volumes/{volume_id}` request. Specify the Etag hash string in the `If-Match` header. Specify the user tags in the `user_tags` property.

   You can also add tags when you make a `POST /volumes` call to create a volume and specify the `user_tags` property.
   {: tip}

   This example updates the volume by specifying user tags `env:test` and `env:prod`. The `If-Match` header contains the value that you obtained from the `Etag` header in step 1.

   ```sh
   curl -X PATCH \
   "$vpc_api_endpoint/v1/volumes/r006-5ed4006b-3dac-4c95-8eeb-4aa9a85cbd34?version=2025-01-21&generation=2" \
      -H "Authorization: Bearer $iam_token" \
      -H "If-Match: ETAG_HASH_STRING" \
      -d '{
         "user_tags": [
            "env:test",
            "env:prod"
         ]
      }'
   ```
   {: codeblock}

   The response shows the tags that were added to the volume:

   ```json
   {
    "active": false,
    "attachment_state": "unattached",
    "bandwidth": 393,
    "busy": false,
    "capacity": 100,
    "created_at": "2025-01-22T00:54:01.000Z",
    "crn": "crn:v1:bluemix:public:is:us-south-2:a/a1234567::volume:r006-5ed4006b-3dac-4c95-8eeb-4aa9a85cbd34",
    "encryption": "provider_managed",
    "health_reasons": [],
    "health_state": "",
    "href": "https://us-south.iaas.cloud.ibm.com/v1/volumes/r006-5ed4006b-3dac-4c95-8eeb-4aa9a85cbd34",
    "id": "r006-5ed4006b-3dac-4c95-8eeb-4aa9a85cbd34",
    "iops": 3000,
    "name": "my-data-volume",
    "profile": {
        "href": "https://us-south.iaas.cloud.ibm.com/v1/volume/profiles/general-purpose",
        "name": "general-purpose"
    },
    "resource_group": {
        "href": "https://resource-controller.cloud.ibm.com/v2/resource_groups/6edefe513d934fdd872e78ee6a8e73ef",
        "id": "6edefe513d934fdd872e78ee6a8e73ef",
        "name": "defaults"
    },
    "source_snapshot": {
        "crn": "crn:v1:bluemix:public:is:us-south:a/a1234567::snapshot:r006-8428038a-a399-4894-8c84-c8d7a4a75fae",
        "href": "https://us-south.iaas.cloud.ibm.com/v1/snapshots/r006-8428038a-a399-4894-8c84-c8d7a4a75fae",
        "id": "r006-8428038a-a399-4894-8c84-c8d7a4a75fae",
        "name": "wdc-fst-rstore-c6a092f34118-4505",
        "resource_type": "snapshot"
    },
    "status": "available",
    "status_reasons": [],
    "adjustable_capacity_states": [
        "attached"
    ],
    "storage_generation": 1,
    "user_tags": [
        "env:test",
        "env:prod"
    ],
    "volume_attachments": [],
    "zone": {
        "href": "https://us-south.iaas.cloud.ibm.com/v1/regions/us-south/zones/us-south-2",
        "name": "us-south-2"
    }
   }
   ```
   {: codeblock}

### Creating an access management tag with the API
{: #create-access-mgt-tag-api}

To create access management tags, you must have the administrator role on **All Account management services**. For the steps, see [Creating access management tags by using the API](/docs/account?topic=account-tag&interface=api#create-access-api).

### Adding an access management tag to a volume with the API
{: #add-access-mgt-tag-block-storage-vol-api}

Make a `POST /v3/tags/attach` call to the Global Search and Tagging API and set the `tag_type` query parameter to `access`. Specify the CRN of the volume in `resource_id` and the tag in `tag_names`. To find the CRN, make a `GET /volumes/{id}` call to the VPC API and copy the `crn` property.

```sh
curl -X POST "https://tags.global-search-tagging.cloud.ibm.com/v3/tags/attach?tag_type=access" \
-H "Authorization: Bearer $iam_token" \
-H "Accept: application/json" \
-H "Content-Type: application/json" \
-d '{ "resources": [{ "resource_id": "VOLUME_CRN" }], "tag_names": ["project:myproject"] }'
```
{: pre}

For more information, see [Attaching tags to a resource by using the API](/docs/account?topic=account-attaching-and-detaching-tags-on-a-resource&interface=api#attach-api).

## Managing volume tags with Terraform
{: #manage-tags-terraform}
{: terraform}

Before you begin, [set up your Terraform environment](/docs/vpc?topic=vpc-managing-block-storage&interface=terraform#manage-bs-setup-terraform).

To create and manage volumes, the `ibm_is_volume` resource is used. You can change various attributes of a volume, for example its name, tags, capacity, IOPS. However, some changes force the creation of a new resource. Such changes are the ones that affect zone, resource group, resource controller, and encryption key attributes. For more information about the arguments and attributes, see [ibm_is_volume](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/resources/is_volume){: external}.

Instead of managing individual resources, you can use the [IBM Terraform Module for VPC (Volume submodule)](https://github.com/terraform-ibm-modules/terraform-ibm-vpc/tree/main/modules/volume){: external} to update volumes by changing module input variables and running `terraform apply` again.
{: tip}

### Applying tags to volumes with Terraform
{: #add-user-tags-block-storage-vol-terraform}

To apply user tags to a volume, use the `ibm_is_volume` resource. The following example specifies the volume `my-new-volume` and the tag `dev:test` to be attached to the volume. When applied, the tag is added to the volume.

```terraform
resource "ibm_is_volume" "example" {
  name    = "my-new-volume"
  profile = "10iops-tier"
  zone    = "us-south-1"
  tags    = ["dev:test"]
}
```
{: codeblock}

When you use the [IBM Terraform Module for VPC (Volume submodule)](https://github.com/terraform-ibm-modules/terraform-ibm-vpc/tree/main/modules/volume){: external}, pass user tags through the `tags` input variable in your module block and run `terraform apply` again to update the tags.
{: tip}

### Creating an access management tag with Terraform
{: #create-access-mgt-tag-terraform}

To create access management tags, you must have the administrator role on **All Account management services**. For the steps, see [Creating access management tags by using Terraform](/docs/account?topic=account-tag&interface=terraform#create-access-terraform).

### Adding an access management tag to a volume with Terraform
{: #add-access-mgt-tag-block-storage-vol-terraform}

To add access management tags to a volume, use the `access_tags` argument of the `ibm_is_volume` resource. The tags must exist and must be in the `key:value` format. The following example adds the access management tag `project:myproject` to the volume.

```terraform
resource "ibm_is_volume" "example" {
  name        = "my-new-volume"
  profile     = "10iops-tier"
  zone        = "us-south-1"
  access_tags = ["project:myproject"]
}
```
{: codeblock}

For more information about the arguments and attributes, see [ibm_is_volume](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/resources/is_volume){: external}.

## Assigning access to users of tagged {{site.data.keyword.block_storage_is_short}} volumes
{: #access-mgt-tags-assign-access}

After you create an access management tag and apply it to a volume, complete the following steps to assign access and add users.

1. [Create an access group](/docs/account?topic=account-access-tags-tutorial#tagging-create-access-group). Access groups are assigned policies that grant roles and permissions to the members of that group. You assign access to the specific access management tags for the block storage service. For more information about access groups, see [Setting up access groups](/docs/iam?topic=iam-groups&interface=ui).

2. [Assign an access policy to a group](/docs/account?topic=account-access-tags-tutorial#tagging-assign-policy).

3. [Add users to the access group](/docs/account?topic=account-access-tags-tutorial#tagging-add-users-access-group).

When you select block storage as the VPC infrastructure resource type in the policy, the access management tags for block storage volumes are available to select.
