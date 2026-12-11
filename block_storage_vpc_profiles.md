---

copyright:
  years: 2019, 2026
lastupdated: "2026-12-11"

keywords: Block Storage profiles, Block Storage for VPC, IOPS tiers, custom IOPS, storage performance

subcollection: vpc

---

{{site.data.keyword.attribute-definition-list}}

# {{site.data.keyword.block_storage_is_short}} profiles
{: #block-storage-profiles}

Select {{site.data.keyword.cloud_notm}} block storage volume profiles to match your performance requirements. Choose from tiered, custom, or defined performance profiles for predefined or flexible performance levels.
{: shortdesc}

## Block Storage profile families
{: #block-storage-profile-overview}

When you create a Block Storage volume, you can select from various profiles.

- [Select availability]{: tag-green} The `defined performance family` profile provides more flexibility for specifying capacity and IOPS. Volume profiles in the defined performance family can scale volume performance independent of capacity. By using the `sdp` profile, you can create a volume with up to 32 TB capacity and an IOPS value in a range of 100 - 64,000.
- Select a profile from the `tiered` profile family when you want to pick a profile where performance scales with capacity of the volume.
- Select the profile from the `custom` profile family if your performance requirements don't fall within any of the predefined IOPS tiers. When you select the custom profile, you can define your IOPS within a range that depends on the capacity that you specified.

The `sdp` profile is available to allowlisted accounts in the Chennai - Airtel, Dallas, Frankfurt, London, Madrid, Mumbai - Airtel, Osaka, Sao Paulo, Sydney, Tokyo, Toronto, and Washington, DC regions. The `custom` and `tiered` profiles are available in every region for every customer. For more information, see [About {{site.data.keyword.block_storage_is_short}}](/docs/vpc?topic=vpc-block-storage-about#block-storage-sdp-intro).

The following table shows the available storage profiles with their different properties.

| Family name  | Profile name      | Capacity range (GB) | IOPS rate (IOPS per GB)  | IOPS range (IOPS) [^ttext1] | Max throughput[^ttext2]|
|--------------|-------------------|---------------:|----------------------:|------------------:|-----------------------:|
| defined performance | `sdp`      |     1 - 32,000 | 100 - 64,000 | 100 - 64,000[^ttext4] | 1024 MBps \n (8192 Mbps)|
| tiered       | `general-purpose` |    10 - 16,000 |  3        | 3,000 - 48,000 |  670 MBps \n (5360 Mbps)|
| tiered       | `5iops-tier`      |    10 -  9,600 |  5        | 3,000 - 48,000 |  768 MBps \n (6144 Mbps) |
| tiered       | `10iops-tier`     |    10 -  4,800 | 10        | 3,000 - 48,000 | 1024 MBps \n (8192 Mbps)|
| custom       | `custom`          |    10 - 16,000 | 10 - 100  | 100 - 48,000[^ttext3] | 1024 MBps \n (8192 Mbps)|
{: caption="Block Storage profiles and performance levels" caption-side="bottom"}

[^ttext1]: The provisioned IOPS values are based on a preset 16 KB I/O size.
[^ttext2]: Max throughput is determined by the number of IOPS multiplied by the preset throughput multiplier. The throughput multiplier is 16 KB for the 3 and 5 IOPS per GB tiers, and 256 KB for the 10 IOPS per GB tier and the custom profile. The higher the IOPS that you specify, the higher the throughput limit becomes.
[^ttext3]: The available IOPS range depends on the volume capacity. For more information, see [Table 3](#custom).
[^ttext4]: The IOPS value is independent of the volume capacity.

Nominal IOPS values are based on a 16 KB I/O size. The maximum throughput value is determined by the number of IOPS multiplied by the throughput multiplier. The throughput multiplier is 16 KB for the 3 and 5 IOPS per GB tiers, and 256 KB for the 10 IOPS per GB tier and the custom profile. The higher the IOPS that you specify, the higher the throughput the volume can handle.

The application I/O size directly affects storage performance. If the application I/O size is smaller than the profile's throughput multiplier, the IOPS limit is reached before the throughput limit. Conversely, if the application I/O size is larger, the throughput limit is reached before the IOPS limit. For more information, see [How I/O size affects performance](/docs/vpc?topic=vpc-capacity-performance#how-block-size-affects-performance).
{: note}

Provisioned IOPS and throughput values represent the maximum capability of the storage volume, not guaranteed performance for every workload. Achieving maximum performance requires sufficient I/O concurrency and queue depth from the application or operating system layer to keep the storage pipeline saturated. Single-threaded workloads and workloads with limited concurrency might achieve less throughput regardless of the provisioned values. For more information, see [How concurrency and queue depth affect performance](/docs/vpc?topic=vpc-capacity-performance#concurrency-queue-depth).

### SSD defined performance profile
{: #defined-performance-profile}

The SSD defined performance (`sdp`) profile is a second-generation volume profile that offers more flexibility than the previous custom profile for specifying capacity and performance. By using the `sdp` profile, you can specify the capacity and the maximum throughput limit. Volume size can range from 1 - 32,000 GB. You can specify volume performance in the range of 3000 - 64,000 IOPS. You can also specify the maximum throughput value of your volume. The available throughput range is 125-1024 MBps (1000-8192 Mbps).

Access to the `sdp` profile is restricted to allowlisted accounts. Customers not on the allowlist cannot view or provision `sdp` volumes in the console, from the CLI, with the API, or with Terraform. Existing `sdp` volumes are not affected. To request access, submit an [allowlisting request](https://forms.monday.com/forms/6f855ea28400d75ef31e540e39c1d31a?r=use1&SDSallowlist=){: external}.
{: preview}

The following table shows the minimum and maximum values of IOPS and throughput in relation to the volume capacity.

| Capacity range (GB) | Min IOPS  | Max IOPS  | Min Throughput (Mbps) | Max Throughput (Mbps)  |
|---------------------|-----------|-----------|-----------------------|------------------------|
| 1 - 20              | 3000      | 3000      |         1000          |          1000          |
| 21 - 50             | 3000      | 5000      |         1000          |          4096          |
| 51 - 80             | 3000      | 20000     |         1000          |          6144          |
| 81 - 100            | 3000      | 30000     |         1000          |          8192          |
| 101 - 130           | 3000      | 45000     |         1000          |          8192          |
| 131 - 150           | 3000      | 60000     |         1000          |          8192          |
| 151 - 32000         | 3000      | 64000     |         1000          |          8192          |
{: caption="Available capacity and performance ranges for the SSD defined performance profile" caption-side="bottom"}

To achieve more than 48,000 IOPS, the volume must be attached to a virtual server instance with a [3rd generation instance profile](/docs/vpc?topic=vpc-profiles&interface=ui#next-gen-profiles). The new generation features virtual server profile families that are hosted exclusively on Intel 4th Generation Xeon Scalable processors to provide the most powerful and performant profiles available.
{: note}

You can perform certain volume operations, such as increasing capacity, adjusting IOPS, and adjusting throughput, on an `sdp` volume even if the volume is not attached to a running instance. For more information about the current release of second-generation volumes, such as billing, supported features, and limitations, see [About {{site.data.keyword.block_storage_is_short}}](/docs/vpc?topic=vpc-block-storage-about#block-storage-sdp-intro).

When a stock Windows image is selected for a virtual server, second-generation boot volumes with the `sdp` volume profile do not support secure boot.
{: note}

### Tiered volume profiles
{: #tiers}

When you create your storage volume, you can select from three predefined IOPS tiers. Choose the profile that provides optimal performance for your Compute workloads. Table 2 describes the IOPS performance that you can expect for each tier.

| Intended workload | Capacity range (GB)	| IOPS rate (IOPS per GB)	|  IOPS range	| Throughput multiplier (KB) |
|------------------|------------:|----------------:|-------------:|----------------------:|
| `general-purpose` - Workloads that host small databases for web applications or store virtual machine disk images for a hypervisor. |  10 - 16,000 | 3 IOPS per GB  | 3,000	- 48,000 | 16  |
| `5iops-tier` - High I/O intensity workloads - Workloads characterized by a large percentage of active data, such as transactional and other performance-sensitive databases.|  10 - 9,600 | 5 IOPS per GB | 3,000 - 48,000 | 16  |
| `10iops-tier` - Demanding storage workloads - Data intensive workloads created by NoSQL databases, data processing for video, machine learning, and analytics.| 10 - 4,800 | 10 IOPS per GB | 3,000 - 48,000 | 256  |
{: caption="IOPS tier profiles and performance levels for each tier" caption-side="bottom"}

Max IOPS for all volume profiles from the _tiered_ family starts at 3,000 IOPS. Max IOPS then increases, based on the storage tier and volume size, up to the Max IOPS in Table 2. While you can't customize the IOPS value of a volume with a tiered profile, you can change the volume to another tiered profile and adjust the IOPS that way.

### Custom volume profile
{: #custom}

Custom IOPS is a good option when you have well-defined performance requirements that do not fall within a predefined IOPS tier. You can customize the IOPS by specifying the total IOPS for the volume within the range for its volume size. You can provision volumes with IOPS performance from 100 IOPS to 48,000 IOPS, based on volume size.

The following table shows the available IOPS ranges based on volume capacity for the custom profile.

| Intended workload | Capacity range (GB)	| IOPS range    | Throughput multiplier (KB)|
|-------------------|--------------------:|--------------:|--------------------------:|
| Custom            | 10 - 39             | 100 - 1,000   |                       256 |
|                   | 40 - 79             | 100 - 2,000   |                       256 |
|                   | 80 - 99             | 100 - 4,000   |                       256 |
|                   | 100 - 499           | 100 - 6,000   |                       256 |
|                   | 500 - 999           | 100 - 10,000  |                       256 |
|                   | 1,000 - 1,999       | 100 - 20,000  |                       256 |
|                   | 2,000 - 3,999       | 200 - 40,000  |                       256 |
|                   | 4,000 - 7,999       | 300 - 40,000  |                       256 |
|                   | 8,000 - 9,999       | 500 - 48,000  |                       256 |
|                   | 10,000 - 16,000     | 1,000 - 48,000|                       256 |
{: caption="Available IOPS based on volume size" caption-side="bottom"}

If your application needs more IOPS and throughput, you can increase the volume size and specify a new IOPS value in a higher range. Capacity and IOPS can be modified only when the volume is attached to a running instance.

## Profiles for boot volumes
{: #vsi-profiles-boot}

During instance provisioning, boot volumes are created with the `general-purpose` volume profile with 100 GB capacity by default when you use the CLI or the API. When you provision an instance in the console, the default profile selection is also `general-purpose` unless your account is allowlisted for the `sdp` profile, in which case the console defaults to `sdp` unless you specify a first-generation snapshot to create your volume. Boot volume capacity must be the same or more than the minimum provisioned size of the image or snapshot that you plan to use. [Boot volume capacity](/docs/vpc?topic=vpc-expanding-block-storage-volumes#resize-boot-volumes) can be increased up to 250 GB when you're using first-generation volume profiles, or up to 2,000 GB for allowlisted accounts, and up to 32,000 GB when you're using the `sdp` profile. Boot volume IOPS and bandwidth are never reduced to be less than 3000 IOPS or 393 Mbps.

## How virtual server profiles relate to volume profiles
{: #vsi-profiles-relate-to-storage}

Virtual server profiles are a combination of vCPU and RAM that can be instantiated quickly to start a virtual server instance. Select from [three families of instance profiles](/docs/vpc?topic=vpc-profiles#profiles) based on your workload requirements. These requirements can range from common workloads to CPU-intensive or memory-intensive workloads.

Similarly, volume profiles provide a range of capacity and performance for secondary volumes. By default, a 100 GB primary boot volume is created when you create a virtual server instance. You can also create and attach secondary volumes. When you create a data volume as part of instance creation, you can select a volume profile that best meets your storage requirements for your Compute workloads. In general, as your Compute requirements increase, you need higher IOPS performance. Table 4 shows this relationship.

| IOPS tier storage profile | Virtual server profile                                             |
|-----------------|------------------------------------------------------------------------------|
| 3 IOPS per GB   | [Balanced](/docs/vpc?topic=vpc-profiles#balanced) for common workloads.      |
| 5 IOPS per GB   | [Compute](/docs/vpc?topic=vpc-profiles#compute) for intensive CPU demands.   |
| 10 IOPS per GB  | [Memory](/docs/vpc?topic=vpc-profiles#memory) for memory-intensive workloads.|
{: caption="Relationship of Block Storage volume profiles to virtual server instance profiles" caption-side="bottom"}

## Storage capacity
{: #note-about-measurement-unit}

This documentation expresses storage capacity in GB (gigabytes) to align with industry-standard terminology. However, the actual provisioning and billing of storage are based on GiB (Gibibytes).

The difference between GB and GiB lies in their numerical representation:
- GB (Gigabyte) is a decimal unit, where 1 GB equals 1,000,000,000 bytes
- GiB (Gibibyte), is a binary unit, where 1 GiB equals 1,073,741,824 bytes

Your provisioned storage and associated charges are calculated based on GiB. You receive the exact amount of storage that you expect, and you are billed accurately for the GiB that you use. For more information, see the [FAQs](/docs/vpc?topic=vpc-block-storage-vpc-faq#faq-storage-units).

## Viewing available volume profiles
{: #view-iops-profiles}

You can view available volume profiles by using the {{site.data.keyword.cloud_notm}} UI, CLI, API, or Terraform.

### In the console
{: #using-console-iops-profile}
{: ui}

On the block storage provisioning page, you can see a list of all the available profiles, including the three `tiered` and the `custom` profile. The `sdp` profile is visible only to allowlisted accounts. When you select one of the tiered profiles, you need to specify the capacity. When you select the custom profile, you need to specify the capacity and an IOPS value that's in the applicable range for your capacity ([Table 3](#custom)). When you select the `sdp` profile (allowlisted accounts only), you can specify the capacity and IOPS without any capacity-based range restriction, and set the maximum throughput limit for your volume.

### From the CLI
{: #using-cli-iops-profiles}
{: cli}

To view the list of available profiles by using the CLI, run the following command:

```sh
ibmcloud is volume-profiles
```
{: pre}

```sh
Listing volume profiles in region us-east under account TEST as user test.user@ibm.com...
Name              Family                Bandwidth(Mbps) default value   Storage Generation
general-purpose   tiered                -                               1
5iops-tier        tiered                -                               1
10iops-tier       tiered                -                               1
sdp               defined_performance   1000                            2
custom            custom                -                               1
```
{: screen}



To view details of the profile, run the `ibmcloud is volume-profile` command with the name of the profile that you want to view. The following example shows the details of the `sdp` profile.

```sh
ibmcloud is volume-profile sdp
```
{: pre}

```sh
Getting volume profile sdp under account Test Account as user test.user@ibm.com...

Name                                   sdp
Family                                 defined_performance
Adjustable IOPS                        true
Boot capacity                          Max     Min
                                       32000   1

Capacity                               Max     Min   Default   Step
                                       32000   1     -         1

IOPS                                   Max     Min    Default   Step
                                       64000   3000   3000      1

Bandwidth(Mbps)                        Max    Min    Default   Step   Value
                                       8192   1000   1000      1      -

Storage Generation                     2
Adjustable Bandwidth Supported         true
Adjustable Capacity States             attached, unattached
Adjustable IOPS State                  attached, unattached
```
{: screen}



For more information about available command options, see [`ibmcloud is volume-profile`](/docs/vpc?topic=vpc-vpc-reference&interface=ui#volume-profile-view).

### With the API
{: #using-api-iops-profiles}
{: api}

To see the available profiles, make a `GET /volume/profiles` request.

```sh
curl -X GET \
$vpc_api_endpoint/v1/volume/profiles?$api_version&generation=2 \
-H "Authorization: Bearer $iam_token"
```
{: pre}

For most accounts, the API responds with the fields `name`, `href`, `family`. For accounts with special access to preview the defined performance profile, the response is enhanced to include the following fields:

- `boot_capacity` denotes the capacity values that are permissible for boot volumes for each profile. The returned value is a range with minimum and maximum values that are specified for each profile.
   - For `custom` and `tiered` profiles, the range is 10 GB - 250 GB.
   - For the `sdp` profile, the range is 10 GB - 250 GB.
- `capacity` denotes the capacity values that are permissible for data volumes for each profile. The returned value is a range with minimum and maximum values that are specified for each profile.
   - For `custom` and `tiered` profiles, the range is 10 GB - 16 TB.
   - For the `sdp` profile, the range is 1 GB - 32 TB.
- `iops` denotes the achievable IOPS under each profile.
   - For the `tiered` profiles, this value is fixed: 3 IOPS per GB, 5 IOPS per GB, and 10 IOPS per GB.
   - For the `custom` profile, this value can range between 1 - 48,000.
   - For the `sdp` profile, this value can range between 1 - 64,000.
- `family` enum now includes the `defined_performance` value, along with the `tiered` and `custom` values that exist today.
- `adjustable_capacity_states` indicates whether the capacity for the volume can be changed when the volume is not attached to a running virtual server instance. This field is informational. It describes the characteristics of the volume profile and cannot be changed.
   - For `custom` and `tiered` profiles, this value is `attached`.
   - For the `sdp` profile, this value is `attached, unattached`.
- `adjustable_iops_states` indicates whether the IOPS for the volume can be changed when the volume is not attached to a running virtual server instance. This field is informational. It describes the characteristics of the volume profile and cannot be changed.
   - For the `custom` profiles, this value is `attached`.
   - For the `tiered` profiles, this value is empty because changes to IOPS are not supported in any state. If you want to change the IOPS value of a volume, you can change to another `tiered` profile.
   - For the `sdp` profile, this value is `attached, unattached`.
- `adjustable_bandwidth_supported` indicates whether the provisioned bandwidth limit can be adjusted.
   - For the `custom` and `tiered` profiles, this value is `false`.
   - For the `sdp` profile, this value is `true`.
- `storage_generation` indicates which generation the profile family belongs to.
   - For the `custom` and `tiered` profiles, this value is `1`.
   - For the `sdp` profile, this value is `2`.

The new profile is listed as `sdp`. To see details of this profile, make a `GET /volume/profiles/sdp` request.

```sh
curl -X GET "https://us-south.iaas.cloud.ibm.com/v1/volume/profiles/sdp?version=2024-09-24&generation=2"\
 -H "Authorization: Bearer $iam_token"
```
{: pre}

A successful response looks like the following example.

```json
{
    "boot_capacity": {
        "max": 32000,
        "min": 1,
        "type": "dependent_range"
    },
    "capacity": {
        "default": 1,
        "max": 32000,
        "min": 1,
        "step": 1,
        "type": "range"
    },
    "family": "defined_performance",
    "href": "https://us-south.iaas.cloud.ibm.com/v1/volume/profiles/sdp",
    "iops": {
        "default": 100,
        "max": 64000,
        "min": 100,
        "step": 1,
        "type": "range"
    },
    "name": "sdp",
    "adjustable_capacity_states": {
        "type": "fixed",
        "value": "attached, unattached"
    },
    "adjustable_iops_states": {
        "type": "fixed",
        "value": "attached, unattached"
    },
    "adjustable_bandwidth_supported": true,
    "max_throughput": 8192,
    "max_bandwidth_mbps": 8192,
    "min_bandwidth_mbps": 1000,
    "default_bandwidth_mbps": 1000,
    "storage_generation": 2
}
```
{: screen}

For more information about this method, see the API reference for [listing all volume profiles](/docs/apis/vpc/latest#list-volume-profiles) and [retrieving a volume profile](/docs/apis/vpc/latest#get-volume-profile).

### With Terraform
{: #using-terraform-iops-profiles}
{: terraform}

1. To use Terraform, download the Terraform CLI and configure the {{site.data.keyword.cloud}} Provider plug-in. For more information, see [Getting started with Terraform](/docs/ibm-cloud-provider-for-terraform?topic=ibm-cloud-provider-for-terraform-getting-started).

2. VPC infrastructure services use a specific regional endpoint, which defaults to `us-south`. If your VPC is created in another region, make sure to target the appropriate region in the provider block in the `provider.tf` file. See the following example of targeting a region other than the default `us-south`.

   ```terraform
   provider "ibm" {
      region = "eu-de"
   }
   ```
   {: codeblock}

3. Import the list of available volume profiles as a read-only data source.

   ```terraform
   data "ibm_is_volume_profiles" "example" {
   }
   ```
   {: codeblock}

   For more information, see [ibm_is_volume_profile](https://registry.terraform.io/providers/IBM-Cloud/ibm/latest/docs/data-sources/is_volume_profiles){: external}.

## Next steps
{: #profile-next-steps}

For more information about the pricing of the volume profiles, see the [FAQs](/docs/vpc?topic=vpc-block-storage-vpc-faq#faq-bs-pricing).

For more information about how to expand volume capacity, see [expanding Block Storage volume capacity](/docs/vpc?topic=vpc-expanding-block-storage-volumes#expanding-data-volumes).

For more information about how to change the IOPS tier or Custom IOPS for an existing volume, see [Adjusting IOPS of a Block Storage for VPC volume](/docs/vpc?topic=vpc-adjusting-volume-iops).

[Select availability]{: tag-green} For more information, about migrating a volume from a first-generation profile to an allowlisted second-generation profile, see [Migrating Block Storage Volume](/docs/vpc?topic=vpc-block-storage-vpc-volume-migration).

For more information about Balanced, Compute, and Memory profiles for {{site.data.keyword.vsi_is_short}}, see [x86-64 instance profiles](/docs/vpc?topic=vpc-profiles).
