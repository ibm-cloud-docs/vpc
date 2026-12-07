---

copyright:
  years: 2020, 2026
lastupdated: "2026-12-07"

keywords: network load balancer, application load balancer, public, private, reserved IP addresses, floating IP addresses, access, ports, vpc network, delete

subcollection: vpc

---

{{site.data.keyword.attribute-definition-list}}

# Planning considerations and limitations for load balancer IP addresses
{: #lb-customer-provided-IP-addresses}

Review the requirements, limitations, and address allocation options for customer-provided and service-provided IP addresses on Application Load Balancers (ALBs) and Network Load Balancers (NLBs).
{: shortdesc}

## Customer-provided reserved IP addresses
{: #lb-customer-provided-reserved-IP-addresses}

By default, {{site.data.keyword.cloud}} load balancers allocate private IP addresses from their associated subnets. These addresses can change during maintenance operations, appliance replacements, or service updates.

With customer-provided reserved IP support, you specify the private IP addresses that the load balancer uses. These addresses remain associated with the load balancer throughout its lifecycle, providing predictable addressing for firewall rules, routing, security policies, and other network configurations.

When you provide reserved IPs, the load balancer service uses only the addresses that you specify and protects them from reassignment while they are attached to the load balancer.

## Customer-provided floating IP addresses
{: #lb-customer-provided-floating-IP-addresses}

By default, public load balancers use floating IP addresses allocated and managed by the load balancer service account. With customer-provided floating IP support, you can use public IP addresses from your own {{site.data.keyword.cloud_notm}} account when provisioning a public ALB or NLB.

Supported public IP types include:

* Standard floating IPs
* Bring Your Own IP (BYOIP) floating IPs
* Cloudflare Magic Transit floating IPs

Customer-provided floating IPs remain attached to the load balancer through maintenance operations and cannot be used by other devices while attached. This lets you retain ownership of your public IP addresses, apply account-level security policies, and maintain IP continuity when migrating workloads from Classic infrastructure to VPC.

The load balancer might not actively listen on all provided floating IPs at all times. When connecting to a public ALB, use its assigned fully qualified domain name (FQDN) to ensure that clients are directed to an active IP address.

## IPv6 public address ranges for public ALBs
{: #lb-ipv6-public-address-ranges}

Public ALBs support dual-stack (IPv4 and IPv6) networking through IPv6 public address ranges. When IPv6 is enabled (`ipv6_enabled: true`), listeners accept connections over both IPv4 and IPv6 and forward traffic to IPv4 back-end servers.

IPv6 support is available only on public ALBs using the `dynamic` profile (`ipv6_supported: true`). It is not supported on private ALBs or NLBs. To check profile capabilities, see [List load balancer profiles](/docs/apis/vpc/latest#list-load-balancer-profiles).
{: note}

Public ALBs support dynamic or static address allocation:

| Mode | IPv4 floating IPs | IPv4 reserved IPs | IPv6 public address ranges | Horizontal scaling |
| --- | --- | --- | --- | --- |
| **Dynamic** (service-provided) | Service-provided | Allocated from subnets | Service-provided | Supported |
| **Static** (customer-provided) | Customer-provided | Customer-provided | Customer-provided | Not supported |
{: caption="Address modes for IPv6-enabled public ALBs" caption-side="bottom"}

### Dynamic address mode
{: #lb-ipv6-dynamic-mode}

In dynamic address mode, you specify the IPv4 subnets that the load balancer uses during creation or update.

The load balancer service uses the physical zone of each subnet (not the logical zone) to allocate `/128` IPv6 public address ranges from a service-owned IPv6 pool.

Assigned IPv6 addresses are managed by the service and might change during maintenance, image upgrades, or recovery operations. You have no direct control over which specific IPv6 addresses are assigned. Horizontal scaling is supported.

### Static address mode
{: #lb-ipv6-static-mode}

In static address mode, you supply specific IPv6 public addresses from your own account by referencing customer-managed IPv6 public address ranges. All required IPv4 and IPv6 addresses must also be customer-provided.

## Planning considerations and limitations
{: #lb-ip-planning-considerations}

Review the following requirements and limitations before configuring customer-provided IP addresses.

### Reserved IP addresses
{: #planning-considerations-reserved-ips}

* **NLB:** Requires exactly two reserved IPs in the same subnet. After creation, you cannot change the reserved IPs or switch between subnet-based and reserved IP-based addressing (limitation).
* **ALB:** Requires exactly three reserved IPs, ideally distributed across availability zones. Two are actively used by load balancer appliances; the third supports maintenance and upgrade operations. Only two of the three IPs are active at any given time.
* **Horizontal scaling (limitation):** Not supported when customer-provided reserved IPs are used.
* **IP allocation (limitation):** You must provide all required reserved IPs. Mixing customer-provided reserved IPs with subnet-assigned IP allocation on the same load balancer is not supported.
* **Supported load balancer types:** Reserved IPs are supported on both public and private ALBs and NLBs. Private load balancers support reserved IPs only (floating IPs cannot be attached).
* **IP ownership:** Reserved IPs remain associated with the load balancer throughout its lifecycle, but might not all be active at the same time. Clients should connect to the load balancer hostname to ensure they are directed to active IP addresses.

### Floating IP addresses
{: #planning-considerations-floating-ips}

* **NLB:** Requires exactly one floating IP and two reserved IPs from the same zone. After creation, you cannot change the floating IP or switch between address modes (limitation).
* **ALB:** Requires exactly three floating IPs for public ALB configurations.
* **Public ALB configuration:** You must provide reserved IPs and floating IPs in matching availability zones. The number of floating IPs and reserved IPs must match in each zone. For example, if you provide one floating IP in zone 1 and two in zone 2, you must provide one reserved IP in zone 1 and two reserved IPs in zone 2.
* **Private load balancers (limitation):** Floating IPs cannot be attached to private ALBs or NLBs.
* **Billing:** Customer-provided floating IPs remain in your account and continue to be billed as floating IP resources. They are not billed to the load balancer.

### IPv6 public address ranges
{: #planning-considerations-ipv6}

* **Prefix length:** Each customer-managed IPv6 public address range must have a `network_prefix_length` of `128` (`/128`).
* **Address requirements in static mode:** You must provide:
   * Exactly three customer-managed IPv6 public address ranges.
   * Exactly three customer-provided IPv4 floating IPs.
   * Exactly three customer-provided IPv4 reserved IPs.
* **Appliance allocation:** The ALB actively uses two of the three IPv6 public address ranges at any given time. The third is reserved for service maintenance activities, such as rolling software and image upgrades.
* **Persistence:** Customer-provided IPv4 and IPv6 addresses remain statically bound to the load balancer across maintenance, upgrades, and recovery operations.
* **Horizontal scaling (limitation):** Not supported with customer-provided IPv6 public address ranges.
* **All-or-nothing requirement (limitation):** You must provide all required IPv4 and IPv6 addresses in static mode. Mixing customer-provided and service-provided address allocation is not supported. For example, you cannot provide customer-provided floating IPs while using service-provided IPv6 public address ranges.
* **IAM permissions:** The caller must have the `is.public-address-range.public-address-range.operate` IAM action for each customer-provided IPv6 public address range. This permission is required when creating or updating an ALB in static address mode. It is not required in dynamic address mode, which uses service-owned address pools.
