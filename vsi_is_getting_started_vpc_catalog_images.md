---

copyright:
  years: 2022, 2026
lastupdated: "2026-12-11"

keywords:

subcollection: vpc

---

{{site.data.keyword.attribute-definition-list}}

# Getting started with Catalog images on VPC
{: #getting-started-images-on-vpc-catalog}

When you provision {{site.data.keyword.vsi_is_full}} on x86 architecture, you can select from the supported virtual server operating system stock images, the virtual server operating system bundle stock image, or a custom image, such as one that you have imported from {{site.data.keyword.cos_full_notm}}. The image that you select determines the operating system that is provisioned for your instance. If the image you select is a virtual server operating system bundle stock image, the software that is part of that bundle is also included in your instance.
{: shortdesc}

In [{{site.data.keyword.cloud_notm}} console](/login){: external}, go to **Navigation menu** icon ![menu icon](../../icons/icon_hamburger.svg) **> Infrastructure** ![VPC icon](../../icons/vpc.svg) **> Compute > Images**.

There are 3 different types of images for VPC.
* [Custom images](/docs/vpc?topic=vpc-planning-custom-images) (includes [Image from volume](/docs/vpc?topic=vpc-image-from-volume-vpc))
* [Stock images](/docs/vpc?topic=vpc-getting-started-images-on-vpc-stock&interface=api)
* Catalog images

## Images on VPC - Catalog images
{: #images-on-vpc-catalog-images}

If you plan to share or publish a custom image to other accounts within your enterprise, you need to create a private catalog. A private catalog provides a way for you to manage access to products for multiple accounts while those accounts are within the same enterprise. You can share any existing x86 virtual server custom image with a private catalog, except for an encrypted image. For more information about these limitations, see [VPC considerations when using custom images in a private catalog](/docs/vpc?topic=vpc-custom-image-cloud-private-catalog&interface=api).

When using a catalog image to provision a virtual server instance, you must be aware of any software billing plans associated with that catalog image.

Catalog images are billed in one of the following ways.

* Free trial
* Usage-based
* BYOL

Images that are shared through a private catalog are still offered without billing.
{: note}

Some usage-based software billing plans can include software licensing. In such cases, software running on the virtual server instance must be licensed to function correctly. If such a license is associated with the billing plan you choose, you don't need to take any specific action related to the license. A license key is provided for you automatically by the system, and billing takes that license use into account.

When multiple billing plans exist, you must choose the appropriate one for your use.

After you create your virtual server instance from a catalog image, you can either [View the software attachments of a virtual server instance using the CLI](/docs/vpc?topic=vpc-managing-virtual-server-instances&interface=cli#view-software-attachments-virtual-server-instances-cli) or [View the software attachments of a virtual server instance using the API](/docs/vpc?topic=vpc-managing-virtual-server-instances&interface=api#view-software-attachments-virtual-server-instances-api) in order to view the software attachment that represents the software instance created from the software billing plan and which is now a part of the virtual server instance. If a license is associated with the plan, information about the license is included in the software attachment.

Any private catalog images available to your VPC can be found in **Navigation menu** icon ![Navigation menu icon](../icons/icon_hamburger.svg "Menu") **> Infrastructure** ![VPC icon](../../icons/vpc.svg) **> Compute > Images > Catalog images**

To create a virtual server using a private catalog image, see one of the following:
* [Creating a virtual server instance with the UI](/docs/vpc?topic=vpc-creating-virtual-servers&interface=ui#creating-virtual-servers-ui)
* [Creating a virtual server instance with the CLI - provision with a private catalog image](/docs/vpc?topic=vpc-creating-virtual-servers&interface=cli#instance-create-from-private-catalog-image-cli)
* [Creating a virtual server instance with the API - provision with a private catalog image](/docs/vpc?topic=vpc-creating-virtual-servers&interface=api#create-instance-private-catalog-image-api)
* [Creating an instance using Terraform](/docs/vpc?topic=vpc-creating-virtual-servers&interface=terraform#create-instance-using-terraform)
