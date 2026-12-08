---

copyright:
  years: 2024, 2026
lastupdated: "2026-12-08"

keywords:

subcollection: vpc


---




{{site.data.keyword.attribute-definition-list}}

# Service dependency map for IBM Cloud Virtual Private Cloud
{: #service-dependencies}

If a service depends on other {{site.data.keyword.cloud_notm}} services, there can be impacts if any of the dependent services are having issues. The dependency severity indicates the impact to the service when the dependency is down.
{: shortdesc}

Critical
:   When the the dependency is down, the service is down.

Significant
:   When the dependency is down, the service features are impacted.

Medium
:   When the dependency is down, the service might be impacted and a workaround is possible.

Minimal
:   When the dependency is down, the main service features are not impacted.


## IBM Cloud Virtual Private Cloud
{: #service-dependencies-for-is-vpc}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Frankfurt (eu-de), London (eu-gb), Madrid (eu-es), Osaka (jp-osa), Sao Paulo (br-sao), Sydney (au-syd), Tokyo (jp-tok), Toronto (ca-tor), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| IBM Cloud Kubernetes Service and Red Hat OpenShift on IBM Cloud and ROVS | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
{: row-headers}
{: caption="IBM Cloud Virtual Private Cloud - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-vpc-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-vpc-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Business Support Services | Availability, Change management, Instance control | No | Both |  Same region  |
| IBM Cloud Console | Availability, Instance control, Operations | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud CLI  | Availability, Instance control | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.cloud-shell_full}} | Availability, Instance control, Operations | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.cis_full}} | Access management, Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Log Routing | Access management, Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
| IBM Cloud Global Search and Tagging | Availability, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.atracker_full}} | Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.monitoringlong}} | Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
| corporate-magna | Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| OSS Platform | Availability, Operations | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM GitHub Enterprise | Availability, Change management, Instance control | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Classic NTP Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| corporate-uptycs | Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.pag_full}} | Availability, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.metrics_router_full}} | Access management, Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
| SOS SIEM | Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud Virtual Private Cloud - Data and Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-vpc-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-vpc-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud Backup for VPC
{: #service-dependencies-for-is-backup-policy}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Frankfurt (eu-de), London (eu-gb), Madrid (eu-es), Osaka (jp-osa), Sao Paulo (br-sao), Sydney (au-syd), Tokyo (jp-tok), Toronto (ca-tor), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.block_storage_is_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same zone  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| IBM Cloud Virtual Server for VPC | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same zone  |
| {{site.data.keyword.vpc_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same zone  |
| IBM Cloud Block Storage Snapshots for VPC | Availability, Disaster recovery, Instance control, Security compliance | No | Both |  Same zone  |
| IBM Cloud Databases | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Kubernetes Service and Red Hat OpenShift on IBM Cloud and ROVS | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| IBM Cloud Object Storage (IaaS) | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same data center  |
{: row-headers}
{: caption="IBM Cloud Backup for VPC - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-backup-policy-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-backup-policy-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.logs_full}} | Access management, Availability, Operations, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.keymanagementservicefull}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same region  |
| IBM Cloud Classic NTP Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| IBM Cloud CLI  | Availability | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.atracker_full}} | Availability, Operations, Security compliance | No | Both |  Same region  |
| IBM Cloud Business Support Services | Availability, Instance control | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Global Search and Tagging | Availability, Instance control | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.monitoringlong}} | Availability, Operations | No | Both |  Same region  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud Backup for VPC - Data and Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-backup-policy-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-backup-policy-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| corporate-qradar| Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| corporate-uptycs| Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud Backup for VPC - Data and Control plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-backup-policy-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-backup-policy-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

### Data plane deployment for NGDC
{: #data-plane-deployment-for-ngdc}

The following dependencies apply to the following deployment locations: Chennai - Airtel (in-che), Montreal (ca-mon), Mumbai - Airtel (in-mum).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.block_storage_is_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same zone  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | ngdc-data-plane |  Same data center  |
| IBM Cloud Virtual Server for VPC | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same zone  |
| {{site.data.keyword.vpc_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same zone  |
| IBM Cloud Block Storage Snapshots for VPC | Availability, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same zone  |
| IBM Cloud Databases | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same region  |
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | ngdc-data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Kubernetes Service and Red Hat OpenShift on IBM Cloud and ROVS | Availability, Change management, Disaster recovery, Instance control | No | ngdc-data-plane |  Same region  |
| IBM Cloud Object Storage (IaaS) | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same data center  |
{: row-headers}
{: caption="IBM Cloud Backup for VPC - Data plane deployment for NGDC service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-backup-policy-Data-plane-deployment-for-NGDC"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-backup-policy-Data-plane-deployment-for-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.keymanagementservicefull}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same region  |
| IBM Cloud Classic NTP Servers | Availability, Change management, Instance control | No | ngdc-data-plane |  Same data center  |
| IBM Cloud CLI  | Availability | No | ngdc-data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.atracker_full}} | Availability, Operations, Security compliance | No | ngdc-data-plane |  us-east  |
| IBM Cloud Business Support Services | Availability, Instance control | No | ngdc-data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Global Search and Tagging | Availability, Instance control | No | ngdc-data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.monitoringlong}} | Availability, Operations | No | ngdc-data-plane |  Same region  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | ngdc-data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud Backup for VPC - Data plane deployment for NGDC service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-backup-policy-Data-plane-deployment-for-NGDC"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-backup-policy-Data-plane-deployment-for-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud Bare Metal Servers for VPC
{: #service-dependencies-for-is-bare-metal-server}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Chennai - Airtel (in-che), Dallas (us-south), Frankfurt (eu-de), London (eu-gb), Madrid (eu-es), Montreal (ca-mon), Mumbai - Airtel (in-mum), Osaka (jp-osa), Sao Paulo (br-sao), Sydney (au-syd), Tokyo (jp-tok), Toronto (ca-tor), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Security compliance | No | Both |  Same region  |
| IBM Cloud Classic DNS Servers | Access management, Availability | No | Both |  Same zone  |
| IBM Cloud Classic Infrastructure Resource Management | Availability, Instance control, Operations | No | Both |  Same zone  |
| IBM Cloud Public IP Address Management | Access management, Availability | No | Both |  Same region  |
| {{site.data.keyword.cos_full}} | Availability, Operations | No | Both |  Same region  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.registrylong}} | Availability, Instance control | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Bare Metal Servers for VPC - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-bare-metal-server-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-bare-metal-server-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Business Support Services | Availability, Change management | No | Both |  Same region  |
| {{site.data.keyword.monitoringlong}} | Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
| OSS Platform | Availability, Operations | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.atracker_full}} | Availability, Operations, Security compliance | No | Both |  Same region  |
| IBM Cloud Classic NTP Servers | Availability, Operations | No | Both |  Same zone  |
| IBM Cloud Global Search and Tagging | Availability | No | Both |  Same region  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.logs_full}} | Access management, Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Bare Metal Servers for VPC - Data and Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-bare-metal-server-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-bare-metal-server-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.secrets-manager_full}}| Change management, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.keymanagementservicefull}}| Change management, Security compliance | No | Both |  Same region  |
| IBM Cloud Log Routing| Change management, Operations | No | Both |  Same region  |
| {{site.data.keyword.metrics_router_full}}| Change management, Operations | No | Both |  Same region  |
| OSS Platform| Change management, Operations | No | Both |  Same region  |
| {{site.data.keyword.pag_full}}| Change management, Operations | No | Both |  Same region  |
| IBM Cloud Console| Change management, Operations | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Bare Metal Servers for VPC - Data and Control plane deployment service dependency information - Medium dependencies" caption-side="top"}
{: tab-title="Medium dependencies"}
{: tab-group="service-dependency-data-for-is-bare-metal-server-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #medium-service-dependencies-for-is-bare-metal-server-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| corporate-palo-alto| Security compliance | No | Both |  Same region  |
| corporate-uptycs| Security compliance | No | Both |  Same region  |
| SOS Health-Check, Vulnerability Scanning and Patching| Security compliance | No | Both |  Same region  |
| corporate-on-call-manager| Operations | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Bare Metal Servers for VPC - Data and Control plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-bare-metal-server-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-bare-metal-server-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud Dedicated Host for VPC
{: #service-dependencies-for-is-dedicated-host}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Frankfurt (eu-de), London (eu-gb), Madrid (eu-es), Osaka (jp-osa), Sao Paulo (br-sao), Sydney (au-syd), Tokyo (jp-tok), Toronto (ca-tor), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.iamlong}} | Availability, Change management, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same region  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
{: row-headers}
{: caption="IBM Cloud Dedicated Host for VPC - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-dedicated-host-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-dedicated-host-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Business Support Services | Availability, Change management | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud Dedicated Host for VPC - Data and Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-dedicated-host-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-dedicated-host-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud Virtual Private Endpoint for VPC
{: #service-dependencies-for-is-endpoint-gateway}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas 10, Dallas 12, Dallas 13, Dallas 14, Frankfurt 02, Frankfurt 04, Frankfurt 05, London 02, London 04, London 05, London 06, Madrid 02, Madrid 04, Madrid 05, Osaka 21, Osaka 22, Osaka 23, Sao Paulo 01, Sao Paulo 04, Sao Paulo 05, Sydney 01, Sydney 04, Sydney 05, Tokyo 02, Tokyo 04, Tokyo 05, Toronto 01, Toronto 04, Toronto 05, Washington DC 04, Washington DC 06, Washington DC 07.


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| IBM Cloud Kubernetes Service and Red Hat OpenShift on IBM Cloud and ROVS | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Virtual Private Endpoint for VPC - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-endpoint-gateway-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-endpoint-gateway-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Business Support Services | Availability, Change management, Instance control | No | Both |  Same region  |
| IBM Cloud CLI  | Availability, Instance control | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.cloud-shell_full}} | Availability, Instance control, Operations | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.cis_full}} | Access management, Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Log Routing | Access management, Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
| IBM Cloud Global Search and Tagging | Availability, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.atracker_full}} | Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
| OSS Platform | Availability, Operations | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.pag_full}} | Availability, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.metrics_router_full}} | Access management, Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
| SOS SIEM | Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| corporate-uptycs | Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| corporate-magna | Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud Virtual Private Endpoint for VPC - Data and Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-endpoint-gateway-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-endpoint-gateway-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| PagerDuty| Operations | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud Virtual Private Endpoint for VPC - Data and Control plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-endpoint-gateway-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-endpoint-gateway-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

### Data and Control plane deployment NGDC
{: #data-and-control-plane-deployment-ngdc}

The following dependencies apply to the following deployment locations: Montreal 04 (a), Montreal 04 (b), Montreal 04 (c).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| IBM Cloud Kubernetes Service and Red Hat OpenShift on IBM Cloud and ROVS | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Virtual Private Endpoint for VPC - Data and Control plane deployment NGDC service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-endpoint-gateway-Data-and-Control-plane-deployment-NGDC"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-endpoint-gateway-Data-and-Control-plane-deployment-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Business Support Services | Availability, Change management, Instance control | No | Both |  Same region  |
| IBM Cloud CLI  | Availability, Instance control | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.cloud-shell_full}} | Availability, Instance control, Operations | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.cis_full}} | Access management, Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Log Routing | Access management, Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
| IBM Cloud Global Search and Tagging | Availability, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.atracker_full}} | Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
| OSS Platform | Availability, Operations | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.pag_full}} | Availability, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.metrics_router_full}} | Access management, Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
| SOS SIEM | Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| corporate-uptycs | Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| corporate-magna | Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud Virtual Private Endpoint for VPC - Data and Control plane deployment NGDC service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-endpoint-gateway-Data-and-Control-plane-deployment-NGDC"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-endpoint-gateway-Data-and-Control-plane-deployment-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| PagerDuty| Operations | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud Virtual Private Endpoint for VPC - Data and Control plane deployment NGDC service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-endpoint-gateway-Data-and-Control-plane-deployment-NGDC"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-endpoint-gateway-Data-and-Control-plane-deployment-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud Flow Logs for VPC
{: #service-dependencies-for-is-flow-log-collector}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Frankfurt (eu-de), London (eu-gb), Madrid (eu-es), Osaka (jp-osa), Sao Paulo (br-sao), Sydney (au-syd), Tokyo (jp-tok), Toronto (ca-tor), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Virtual Server for VPC | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same zone  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| IBM Cloud Classic NTP Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control | Yes | Both |  Same region  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| {{site.data.keyword.cis_full}} | Availability, Instance control | No | Both |  Same region  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same data center  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.atracker_full}} | Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Flow Logs for VPC - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-flow-log-collector-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-flow-log-collector-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

### ngdc-data-control-plane
{: #ngdc-data-control-plane}

The following dependencies apply to the following deployment locations: Chennai - Airtel (in-che), Montreal (ca-mon).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Virtual Server for VPC | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same zone  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| IBM Cloud Classic NTP Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control | Yes | Both |  Same region  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| {{site.data.keyword.cis_full}} | Availability, Instance control | No | Both |  Same region  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same data center  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.atracker_full}} | Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Flow Logs for VPC - ngdc-data-control-plane service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-flow-log-collector-ngdc-data-control-plane"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-flow-log-collector-ngdc-data-control-plane}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud Virtual Server for VPC
{: #service-dependencies-for-is-instance}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Chennai - Airtel (in-che), Montreal (ca-mon), Mumbai - Airtel (in-mum).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| SOS SIEM | Availability, Instance control | No | Both |  Same region  |
| {{site.data.keyword.block_storage_is_full}} | Availability, Instance control | No | Both |  Same zone  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Disaster recovery, Instance control, Operations | No | Both |  Same region  |
| CrowdStrike Falcon | Availability, Change management, configuration-management, Instance control, Operations | Yes | Both |  Same region  |
| IBM Cloud Global Resource Catalog | Availability, Change management, configuration-management, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, configuration-management, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control, Operations, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Disaster recovery, Instance control, Operations, Security compliance | No | Both |  Same region  |
| IBM Cloud Kubernetes Service and Red Hat OpenShift on IBM Cloud and ROVS | Availability, Change management, configuration-management, Disaster recovery, Instance control, Security compliance | No | Both |  Same region  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
{: row-headers}
{: caption="IBM Cloud Virtual Server for VPC - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-instance-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-instance-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Business Support Services | Availability, configuration-management | No | Both |  Same region  |
| IBM Cloud Classic NTP Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| IBM Cloud Global Search and Tagging | Availability | No | Both |  Same region  |
| ServiceNow | Availability, Change management, Operations | No | Both |  Same region  |
| IBM Cloud Hyper Protect Crypto Services | Availability, Change management, configuration-management, Disaster recovery, Instance control, Security compliance | No | Both |  Same region  |
| IBM Cloud Console | Availability, Instance control, Operations | No | Both |  Same region  |
| {{site.data.keyword.keymanagementservicefull}} | Availability, Change management, configuration-management, Disaster recovery, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.registrylong}} | Availability, Disaster recovery | No | Both |  Same region  |
| {{site.data.keyword.secrets-manager_full}} | Availability, configuration-management | No | Both |  Same region  |
| OSS Platform | Availability, configuration-management | No | Both |  Same region  |
| {{site.data.keyword.pag_full}} | Availability, configuration-management | No | Both |  Same region  |
| IBM Cloud Log Routing | Availability, configuration-management | No | Both |  Same region  |
| {{site.data.keyword.metrics_router_full}} | Availability, configuration-management | No | Both |  Same region  |
| PagerDuty | Availability, configuration-management | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Virtual Server for VPC - Data and Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-instance-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-instance-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.messagehub_full}}| Operations, Security compliance | No | Both |  Same region  |
| VPC Regional Infrastructure API Service| none | No | Both |  Same region  |
| OSS Platform| Operations | No | Both |  Same region  |
| VPC IaaS NextGen control plane (genctl)| none | No | Both |  Same region  |
| {{site.data.keyword.monitoringlong}}| Operations | No | Both |  Same region  |
| {{site.data.keyword.vpc_full}}| none | Yes | Both |  Same region  |
| {{site.data.keyword.atracker_full}}| Operations, Security compliance | No | Both |  Same region  |
| IBM Cloud Security and Compliance Center| Security compliance | No | Both |  Same region  |
| IBM Cloud CLI | Operations | No | Both |  Same region  |
| {{site.data.keyword.vpc_full}}| none | No | Both |  Same region  |
| IBM Cloud Business Support Services| none | No | Both |  Same region  |
| corporate-uptycs| Security compliance | No | Both |  Same region  |
| corporate-qradar| Security compliance | No | Both |  Same region  |
| IBM Cloud Business Support Services| none | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Virtual Server for VPC - Data and Control plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-instance-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-instance-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud Auto Scale for VPC
{: #service-dependencies-for-is-instance-group}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Frankfurt (eu-de), London (eu-gb), Madrid (eu-es), Osaka (jp-osa), Sao Paulo (br-sao), Sydney (au-syd), Tokyo (jp-tok), Toronto (ca-tor), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.iamlong}} | Availability, Change management, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same region  |
| IBM Cloud Kubernetes Service and Red Hat OpenShift on IBM Cloud and ROVS | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
{: row-headers}
{: caption="IBM Cloud Auto Scale for VPC - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-instance-group-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-instance-group-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Business Support Services | Availability, Change management | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud Auto Scale for VPC - Data and Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-instance-group-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-instance-group-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud File Storage for Virtual Private Cloud
{: #service-dependencies-for-is-share}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Chennai - Airtel (in-che), Montreal (ca-mon).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.vpc_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | Yes | Both |  Same zone  |
| VPC Regional Infrastructure API Service | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same data center  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| IBM Cloud Classic NTP Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud File Storage for Virtual Private Cloud - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-share-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-share-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.atracker_full}} | Availability, Operations, Security compliance | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud File Storage for Virtual Private Cloud - Data and Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-share-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-share-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Classic Infrastructure Resource Management| Change management | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Public IP Address Management| Change management | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud File Storage for Virtual Private Cloud - Data and Control plane deployment service dependency information - Medium dependencies" caption-side="top"}
{: tab-title="Medium dependencies"}
{: tab-group="service-dependency-data-for-is-share-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #medium-service-dependencies-for-is-share-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| corporate-qradar| Security compliance | No | Both |  Same data center  |
| corporate-uptycs| Security compliance | No | Both |  Same data center  |
{: row-headers}
{: caption="IBM Cloud File Storage for Virtual Private Cloud - Data and Control plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-share-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-share-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud Block Storage Snapshots for VPC
{: #service-dependencies-for-is-snapshot}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Frankfurt (eu-de), London (eu-gb), Madrid (eu-es), Osaka (jp-osa), Sao Paulo (br-sao), Sydney (au-syd), Tokyo (jp-tok), Toronto (ca-tor), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.messagehub_full}} | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| IBM Cloud Hyper Protect Crypto Services | Availability | Yes | Both |  Same region  |
| IBM Cloud Kubernetes Service and Red Hat OpenShift on IBM Cloud and ROVS | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same data center  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| IBM Cloud Acadia Storage Platform | Availability | No | Both |  Same zone  |
| IBM Cloud Business Support Services | Availability | No | Both |  Same region  |
| IBM Cloud Virtual Server for VPC | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
{: row-headers}
{: caption="IBM Cloud Block Storage Snapshots for VPC - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-snapshot-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-snapshot-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Global Search and Tagging | Availability, Change management, Instance control | No | Both |  Same region  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | Both |  Same region  |
| IBM Cloud Classic NTP Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| {{site.data.keyword.monitoringlong}} | Availability, Change management, Instance control, Operations | No | Both |  Same region  |
| IBM Cloud Image Service for VPC | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| {{site.data.keyword.block_storage_is_full}} | Availability, Change management, Disaster recovery, Instance control | Yes | Both |  Same region  |
| {{site.data.keyword.atracker_full}} | Availability, Operations, Security compliance | No | Both |  us-east  |
{: row-headers}
{: caption="IBM Cloud Block Storage Snapshots for VPC - Data and Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-snapshot-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-snapshot-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.logs_full}}| Access management, Operations, Security compliance | No | Both |  Same region  |
| VPC Security Services| none | No | Both |  Same region  |
| corporate-qradar| Security compliance | No | Both |  Same region  |
| corporate-uptycs| Security compliance | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Block Storage Snapshots for VPC - Data and Control plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-snapshot-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-snapshot-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

### Data and Control plane deployment for NGDC
{: #data-and-control-plane-deployment-for-ngdc}

The following dependencies apply to the following deployment locations: Chennai - Airtel (in-che), Montreal (ca-mon), Mumbai - Airtel (in-mum).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same data center  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| IBM Cloud Business Support Services | Availability | No | Both |  Same region  |
| IBM Cloud Virtual Server for VPC | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
{: row-headers}
{: caption="IBM Cloud Block Storage Snapshots for VPC - Data and Control plane deployment for NGDC service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-snapshot-Data-and-Control-plane-deployment-for-NGDC"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-snapshot-Data-and-Control-plane-deployment-for-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Global Search and Tagging | Availability, Change management, Instance control | No | Both |  Same region  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | Both |  Same region  |
| IBM Cloud Classic NTP Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| {{site.data.keyword.monitoringlong}} | Availability, Change management, Instance control, Operations | No | Both |  Same region  |
| IBM Cloud Image Service for VPC | Availability, Change management, Disaster recovery, Instance control | No | Both |  Same region  |
| {{site.data.keyword.block_storage_is_full}} | Availability, Change management, Disaster recovery, Instance control | Yes | Both |  Same region  |
| {{site.data.keyword.atracker_full}} | Availability, Operations, Security compliance | No | Both |  us-east  |
{: row-headers}
{: caption="IBM Cloud Block Storage Snapshots for VPC - Data and Control plane deployment for NGDC service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-snapshot-Data-and-Control-plane-deployment-for-NGDC"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-snapshot-Data-and-Control-plane-deployment-for-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud Block Storage for Virtual Private Cloud
{: #service-dependencies-for-is-volume}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Frankfurt (eu-de), London (eu-gb), Madrid (eu-es), Osaka (jp-osa), Sao Paulo (br-sao), Sydney (au-syd), Tokyo (jp-tok), Toronto (ca-tor), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| VPC Regional Infrastructure API Service | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Block Storage for Virtual Private Cloud - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-volume-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-volume-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Global Search and Tagging | Availability, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.keymanagementservicefull}} | Availability, Security compliance | No | Both |  Same region  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | Both |  Same region  |
| {{site.data.keyword.keymanagementservicefull}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.secrets-manager_full}} | Availability, Security compliance | No | Both |  Same region  |
| IBM Cloud Console | Availability, Operations | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Block Storage for Virtual Private Cloud - Data and Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-volume-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-volume-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| OSS Platform| Change management, Operations | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Block Storage for Virtual Private Cloud - Data and Control plane deployment service dependency information - Medium dependencies" caption-side="top"}
{: tab-title="Medium dependencies"}
{: tab-group="service-dependency-data-for-is-volume-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #medium-service-dependencies-for-is-volume-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.monitoringlong}}| Operations | No | Both |  Same region  |
| {{site.data.keyword.atracker_full}}| Operations, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.atracker_full}}| Operations, Security compliance | No | Both |  us-east  |
| IBM Cloud Business Support Services| none | No | Both |  Same zone  |
| {{site.data.keyword.block_storage_is_full}}| none | No | Both |  Same zone  |
| {{site.data.keyword.block_storage_is_full}}| none | No | Both |  Same region  |
| {{site.data.keyword.logs_full}}| Access management, Operations, Security compliance | No | Both |  Same region  |
| corporate-palo-alto| Security compliance | No | Both |  Same zone  |
| corporate-uptycs| Security compliance | No | Both |  Same zone  |
| SOS Health-Check, Vulnerability Scanning and Patching| Security compliance | No | Both |  Same zone  |
| SOS File Integrity Monitoring| Security compliance | No | Both |  Same zone  |
| SOS Inventory Management| Security compliance | No | Both |  Same zone  |
| SOS Privileged Identity Management| Security compliance | No | Both |  Same zone  |
| SOS Container Security| Security compliance | No | Both |  Same zone  |
| SOS Compliance Reporting| Security compliance | No | Both |  Same zone  |
| SOS Tenable| Security compliance | No | Both |  Same zone  |
| {{site.data.keyword.pag_full}}| Operations, Security compliance | No | Both |  Same region  |
| IBM Cloud Log Routing| Operations, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.metrics_router_full}}| Operations | No | Both |  Same region  |
| corporate-on-call-manager| Operations | No | Both |  Same zone  |
| IBM Cloud Acadia Storage Platform| none | No | Both |  Same zone  |
| IBM Cloud Acadia Storage Platform| none | No | Both |  Same zone  |
{: row-headers}
{: caption="IBM Cloud Block Storage for Virtual Private Cloud - Data and Control plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-volume-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-volume-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

### Data plane deployment for NGDC
{: #data-plane-deployment-for-ngdc}

The following dependencies apply to the following deployment locations: Chennai - Airtel (in-che), Montreal (ca-mon), Mumbai - Airtel (in-mum).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| VPC Regional Infrastructure API Service | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same region  |
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | ngdc-data-plane |  Same region  |
{: row-headers}
{: caption="IBM Cloud Block Storage for Virtual Private Cloud - Data plane deployment for NGDC service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-volume-Data-plane-deployment-for-NGDC"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-volume-Data-plane-deployment-for-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Global Search and Tagging | Availability, Instance control, Security compliance | No | ngdc-data-plane |  Same region  |
| {{site.data.keyword.keymanagementservicefull}} | Availability, Security compliance | No | ngdc-data-plane |  Same region  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | ngdc-data-plane |  Same region  |
| {{site.data.keyword.keymanagementservicefull}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same region  |
| {{site.data.keyword.secrets-manager_full}} | Availability, Security compliance | No | ngdc-data-plane |  Same region  |
| IBM Cloud Console | Availability, Operations | No | ngdc-data-plane |  Same region  |
{: row-headers}
{: caption="IBM Cloud Block Storage for Virtual Private Cloud - Data plane deployment for NGDC service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-volume-Data-plane-deployment-for-NGDC"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-volume-Data-plane-deployment-for-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| OSS Platform| Change management, Operations | No | ngdc-data-plane |  Same region  |
{: row-headers}
{: caption="IBM Cloud Block Storage for Virtual Private Cloud - Data plane deployment for NGDC service dependency information - Medium dependencies" caption-side="top"}
{: tab-title="Medium dependencies"}
{: tab-group="service-dependency-data-for-is-volume-Data-plane-deployment-for-NGDC"}
{: class="comparison-tab-table"}
{: #medium-service-dependencies-for-is-volume-Data-plane-deployment-for-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.monitoringlong}}| Operations | No | ngdc-data-plane |  Same region  |
| {{site.data.keyword.atracker_full}}| Operations, Security compliance | No | ngdc-data-plane |  Same region  |
| IBM Cloud Business Support Services| none | No | ngdc-data-plane |  Same zone  |
| {{site.data.keyword.block_storage_is_full}}| none | No | ngdc-data-plane |  Same zone  |
| {{site.data.keyword.block_storage_is_full}}| none | No | ngdc-data-plane |  Same zone  |
| {{site.data.keyword.block_storage_is_full}}| none | No | ngdc-data-plane |  Same region  |
| {{site.data.keyword.block_storage_is_full}}| none | No | ngdc-data-plane |  Same region  |
| {{site.data.keyword.logs_full}}| Access management, Operations, Security compliance | No | ngdc-data-plane |  Same region  |
| corporate-palo-alto| Security compliance | No | ngdc-data-plane |  Same zone  |
| corporate-uptycs| Security compliance | No | ngdc-data-plane |  Same zone  |
| SOS Health-Check, Vulnerability Scanning and Patching| Security compliance | No | ngdc-data-plane |  Same zone  |
| SOS File Integrity Monitoring| Security compliance | No | ngdc-data-plane |  Same zone  |
| SOS Inventory Management| Security compliance | No | ngdc-data-plane |  Same zone  |
| SOS Privileged Identity Management| Security compliance | No | ngdc-data-plane |  Same zone  |
| SOS Container Security| Security compliance | No | ngdc-data-plane |  Same zone  |
| SOS Compliance Reporting| Security compliance | No | ngdc-data-plane |  Same zone  |
| SOS Tenable| Security compliance | No | ngdc-data-plane |  Same zone  |
| {{site.data.keyword.pag_full}}| Operations, Security compliance | No | ngdc-data-plane |  Same region  |
| IBM Cloud Log Routing| Operations, Security compliance | No | ngdc-data-plane |  Same region  |
| {{site.data.keyword.metrics_router_full}}| Operations | No | ngdc-data-plane |  Same region  |
| corporate-on-call-manager| Operations | No | ngdc-data-plane |  Same zone  |
| IBM Cloud Acadia Storage Platform| none | No | ngdc-data-plane |  Same zone  |
| IBM Cloud Acadia Storage Platform| none | No | ngdc-data-plane |  Same zone  |
{: row-headers}
{: caption="IBM Cloud Block Storage for Virtual Private Cloud - Data plane deployment for NGDC service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-volume-Data-plane-deployment-for-NGDC"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-volume-Data-plane-deployment-for-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud VPN for VPC Site to Site Gateway
{: #service-dependencies-for-is-vpn}


### Data plane deployment
{: #data-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Frankfurt (eu-de), London (eu-gb), Madrid (eu-es), Osaka (jp-osa), Sao Paulo (br-sao), Sydney (au-syd), Tokyo (jp-tok), Toronto (ca-tor), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.vpc_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  Same zone  |
| {{site.data.keyword.block_storage_is_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  Same zone  |
| {{site.data.keyword.messagehub_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  Same region  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | data-plane |  Same data center  |
| IBM Cloud File Storage for Virtual Private Cloud | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  Same zone  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  us-south  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Virtual Server for VPC | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  Same zone  |
| IBM Cloud VPN for VPC Site to Site Gateway | Availability | No | data-plane |  Same region  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Site to Site Gateway - Data plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-Data-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-vpn-Data-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Business Support Services | Availability, Instance control | No | data-plane |  Same region  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.secrets-manager_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  Same region  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Site to Site Gateway - Data plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-Data-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-vpn-Data-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud VPN for VPC Site to Site Gateway| none | No | data-plane |  Same region  |
| IBM Cloud Classic NTP Servers| Operations | No | data-plane |  Same data center  |
| SOS Compliance Reporting| none | No | data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Site to Site Gateway - Data plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-Data-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-vpn-Data-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

### NGDC Data plane deployment
{: #ngdc-data-plane-deployment}

The following dependencies apply to the following deployment locations: Chennai - Airtel (in-che), Montreal (ca-mon), Mumbai - Airtel (in-mum).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.vpc_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same zone  |
| {{site.data.keyword.block_storage_is_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same zone  |
| {{site.data.keyword.messagehub_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same region  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | ngdc-data-plane |  Same data center  |
| IBM Cloud File Storage for Virtual Private Cloud | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same zone  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  us-south  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | ngdc-data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Virtual Server for VPC | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same zone  |
| IBM Cloud VPN for VPC Site to Site Gateway | Availability | No | ngdc-data-plane |  Same region  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Site to Site Gateway - NGDC Data plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-NGDC-Data-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-vpn-NGDC-Data-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Business Support Services | Availability, Instance control | No | ngdc-data-plane |  Same region  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | ngdc-data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.secrets-manager_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | ngdc-data-plane |  Same region  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Site to Site Gateway - NGDC Data plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-NGDC-Data-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-vpn-NGDC-Data-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud VPN for VPC Site to Site Gateway| none | No | ngdc-data-plane |  Same region  |
| IBM Cloud Classic NTP Servers| Operations | No | ngdc-data-plane |  Same data center  |
| SOS Compliance Reporting| none | No | ngdc-data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Site to Site Gateway - NGDC Data plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-NGDC-Data-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-vpn-NGDC-Data-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

### Control plane deployment
{: #control-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  Same region  |
| {{site.data.keyword.vpc_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  Same zone  |
| {{site.data.keyword.tg_full}} | Availability, Operations | No | control-plane |  Same region  |
| {{site.data.keyword.messagehub_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  Same region  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | control-plane |  Same data center  |
| IBM Cloud File Storage for Virtual Private Cloud | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  Same zone  |
| IBM Cloud Kubernetes Service and Red Hat OpenShift on IBM Cloud and ROVS | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  Same region  |
| VPC Regional Infrastructure API Service | Availability, Change management, Disaster recovery, Instance control | No | control-plane |  Same region  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  us-south  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Console | Availability, Instance control, Operations | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Site to Site Gateway - Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-vpn-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Business Support Services | Availability, Instance control | No | control-plane |  Same region  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.secrets-manager_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  Same region  |
| IBM Cloud Global Search and Tagging | Availability | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| OSS Platform | Availability, Operations | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Site to Site Gateway - Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-vpn-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.atracker_full}}| Change management, Operations, Security compliance | No | control-plane |  Same region  |
| IBM Cloud Log Routing| Change management, Operations | No | control-plane |  Same region  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Site to Site Gateway - Control plane deployment service dependency information - Medium dependencies" caption-side="top"}
{: tab-title="Medium dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #medium-service-dependencies-for-is-vpn-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Service Endpoints| none | No | control-plane |  Same region  |
| {{site.data.keyword.metrics_router_full}}| Operations | No | control-plane |  Same region  |
| PagerDuty| Operations | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Classic NTP Servers| Operations | No | control-plane |  Same data center  |
| AccessHub| Access management, Operations, Security compliance | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| VPC Regional Infrastructure API Service| none | No | control-plane |  Same region  |
| {{site.data.keyword.pag_full}}| Operations | No | control-plane |  us-south  |
| {{site.data.keyword.logs_full}}| Access management, Operations, Security compliance | No | control-plane |  Same region  |
| IBM Cloud Business Support Services| none | No | control-plane |  Same region  |
| SOS Compliance Reporting| none | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| SOS SIEM| Operations, Security compliance | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| corporate-palo-alto| Operations, Security compliance | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| corporate-uptycs| Security compliance | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Site to Site Gateway - Control plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-vpn-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud VPN for VPC Client to Site Server
{: #service-dependencies-for-is-vpn-server}


### Data plane deployment
{: #data-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Frankfurt (eu-de), London (eu-gb), Madrid (eu-es), Osaka (jp-osa), Sao Paulo (br-sao), Sydney (au-syd), Tokyo (jp-tok), Toronto (ca-tor), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  Same region  |
| {{site.data.keyword.vpc_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  Same zone  |
| IBM Cloud Virtual Server for VPC | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  Same zone  |
| {{site.data.keyword.block_storage_is_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  Same zone  |
| IBM Cloud File Storage for Virtual Private Cloud | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  Same zone  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  us-south  |
| {{site.data.keyword.messagehub_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  Same region  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | data-plane |  Same data center  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Client to Site Server - Data plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-server-Data-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-vpn-server-Data-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.secrets-manager_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | data-plane |  Same region  |
| IBM Cloud Business Support Services | Availability, Instance control | No | data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Log Routing | Access management, Availability, Instance control, Operations, Security compliance | No | data-plane |  Same region  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Client to Site Server - Data plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-server-Data-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-vpn-server-Data-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.atracker_full}}| Change management, Operations, Security compliance | No | data-plane |  Same region  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Client to Site Server - Data plane deployment service dependency information - Medium dependencies" caption-side="top"}
{: tab-title="Medium dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-server-Data-plane-deployment"}
{: class="comparison-tab-table"}
{: #medium-service-dependencies-for-is-vpn-server-Data-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud VPN for VPC Client to Site Server| none | Yes | data-plane |  Customer selected  |
| IBM Cloud Classic NTP Servers| Operations | No | data-plane |  Same data center  |
| corporate-uptycs| Security compliance | No | data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| SOS Compliance Reporting| none | No | data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| corporate-palo-alto| Security compliance | No | data-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Client to Site Server - Data plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-server-Data-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-vpn-server-Data-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

### Control plane deployment
{: #control-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.cis_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  Same region  |
| {{site.data.keyword.vpc_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  Same zone  |
| IBM Cloud File Storage for Virtual Private Cloud | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  Same zone  |
| IBM Cloud Kubernetes Service and Red Hat OpenShift on IBM Cloud and ROVS | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  Same region  |
| {{site.data.keyword.cos_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  us-south  |
| {{site.data.keyword.messagehub_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  Same region  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Change management, Instance control, Security compliance | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| VPC Regional Infrastructure API Service | Availability, Change management, Disaster recovery, Instance control | No | control-plane |  Same region  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | control-plane |  Same data center  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Client to Site Server - Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-server-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-vpn-server-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.secrets-manager_full}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | control-plane |  Same region  |
| IBM Cloud Business Support Services | Availability, Instance control | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| Let's Encrypt | Availability, Change management | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Global Search and Tagging | Availability, Instance control | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| OSS Platform | Availability, Operations | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.pag_full}} | Access management, Availability, Instance control, Operations, Security compliance | No | control-plane |  ibm-intranet  |
| IBM Cloud Log Routing | Access management, Availability, Instance control, Operations, Security compliance | No | control-plane |  Same region  |
| IBM Cloud Console | Availability, Instance control, Operations | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Client to Site Server - Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-server-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-vpn-server-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| TaaS Jenkins| Change management, configuration-management, Operations | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.atracker_full}}| Change management, Operations, Security compliance | No | control-plane |  Same region  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Client to Site Server - Control plane deployment service dependency information - Medium dependencies" caption-side="top"}
{: tab-title="Medium dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-server-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #medium-service-dependencies-for-is-vpn-server-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.metrics_router_full}}| Operations | No | control-plane |  Same region  |
| AccessHub| Access management, Operations, Security compliance | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| PagerDuty| Operations | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| Slack| Operations | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Business Support Services| none | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| SOS Compliance Reporting| none | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Service Endpoints| none | No | control-plane |  ibm-intranet  |
| VPC Regional Infrastructure API Service| none | No | control-plane |  Same region  |
| IBM Cloud Classic NTP Servers| Operations | No | control-plane |  Same data center  |
| corporate-uptycs| Security compliance | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| corporate-palo-alto| Security compliance | No | control-plane |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud VPN for VPC Client to Site Server - Control plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-vpn-server-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-vpn-server-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud Load Balancer for VPC
{: #service-dependencies-for-is-load-balancer}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Frankfurt (eu-de), London (eu-gb), Madrid (eu-es), Osaka (jp-osa), Sao Paulo (br-sao), Sydney (au-syd), Tokyo (jp-tok), Toronto (ca-tor), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.cis_full}} | Availability, Disaster recovery, Instance control, Operations, Security compliance | No | Both |  Same region  |
| IBM Cloud Classic DNS Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| IBM Cloud Classic NTP Servers | Availability, Change management, Instance control | No | Both |  Same data center  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Instance control, Operations, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud Load Balancer for VPC - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-load-balancer-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-load-balancer-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.secrets-manager_full}} | Availability, Instance control, Operations, Security compliance | No | Both |  Same region  |
| IBM Cloud Global Search and Tagging | Availability | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.registrylong}} | Availability, Disaster recovery, Instance control, Operations, Security compliance | No | Both |  Same region  |
| IBM Cloud Business Support Services | Availability, Change management, Instance control | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Global Resource Catalog | Availability, Change management, Instance control | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.atracker_full}} | Availability, Change management, Operations, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.monitoringlong}} | Availability | No | Both |  Same region  |
| {{site.data.keyword.keymanagementservicefull}} | Availability, Change management, Disaster recovery, Instance control, Security compliance | No | Both |  Same region  |
| OSS Platform | Availability, Operations | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.pag_full}} | Availability, Security compliance | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Load Balancer for VPC - Data and Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-load-balancer-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-load-balancer-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| SOS SIEM| Change management, Security compliance | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Load Balancer for VPC - Data and Control plane deployment service dependency information - Medium dependencies" caption-side="top"}
{: tab-title="Medium dependencies"}
{: tab-group="service-dependency-data-for-is-load-balancer-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #medium-service-dependencies-for-is-load-balancer-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| corporate-qradar| Operations, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| corporate-uptycs| Operations, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Log Routing| Operations, Security compliance | No | Both |  Same region  |
| {{site.data.keyword.metrics_router_full}}| Operations, Security compliance | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Load Balancer for VPC - Data and Control plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-load-balancer-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-load-balancer-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud Image Service for VPC
{: #service-dependencies-for-is-image}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Frankfurt (eu-de), London (eu-gb), Madrid (eu-es), Osaka (jp-osa), Sao Paulo (br-sao), Sydney (au-syd), Tokyo (jp-tok), Toronto (ca-tor), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.cos_full}} | Availability, Disaster recovery | No | Both |  Customer selected  |
| {{site.data.keyword.cos_full}} | Availability, Disaster recovery | No | Both |  Customer selected  |
| {{site.data.keyword.messagehub_full}} | Availability, Operations | No | Both |  Same region  |
| {{site.data.keyword.iamlong}} | Access management, Availability, Instance control | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| {{site.data.keyword.cis_full}} | Access management, Availability, Instance control | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Image Service for VPC - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-image-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-image-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| IBM Cloud Global Resource Catalog | Availability | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| IBM Cloud Business Support Services | Availability, Instance control | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Image Service for VPC - Data and Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-image-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-image-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.atracker_full}}| Security compliance | No | Both |  Same region  |
| CrowdStrike Falcon| Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| corporate-qradar| Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
{: row-headers}
{: caption="IBM Cloud Image Service for VPC - Data and Control plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-image-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-image-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

## IBM Cloud Private Paths for VPC
{: #service-dependencies-for-is-private-path-service-gateway}


### Data and Control plane deployment
{: #data-and-control-plane-deployment}

The following dependencies apply to the following deployment locations: Dallas (us-south), Frankfurt (eu-de), London (eu-gb), Madrid (eu-es), Osaka (jp-osa), Sao Paulo (br-sao), Tokyo (jp-tok), Toronto (ca-tor), Washington DC (us-east).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.iamlong}} | Access management, Availability, Instance control | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Private Paths for VPC - Data and Control plane deployment service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-private-path-service-gateway-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-private-path-service-gateway-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.cis_full}} | Access management, Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| SOS SIEM | Availability, Security compliance | No | Both |  Same region  |
| corporate-uptycs | Availability, Security compliance | No | Both |  Same region  |
| corporate-magna | Availability, Security compliance | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Private Paths for VPC - Data and Control plane deployment service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-private-path-service-gateway-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-private-path-service-gateway-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.atracker_full}}| Security compliance | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Private Paths for VPC - Data and Control plane deployment service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-private-path-service-gateway-Data-and-Control-plane-deployment"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-private-path-service-gateway-Data-and-Control-plane-deployment}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

### Data and Control plane deployment NGDC
{: #data-and-control-plane-deployment-ngdc}

The following dependencies apply to the following deployment locations: Montreal 04 (a), Montreal 04 (b), Montreal 04 (c).


|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.iamlong}} | Access management, Availability, Instance control | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Private Paths for VPC - Data and Control plane deployment NGDC service dependency information - Critical dependencies" caption-side="top"}
{: tab-title="Critical dependencies"}
{: tab-group="service-dependency-data-for-is-private-path-service-gateway-Data-and-Control-plane-deployment-NGDC"}
{: class="comparison-tab-table"}
{: #critical-service-dependencies-for-is-private-path-service-gateway-Data-and-Control-plane-deployment-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.cis_full}} | Access management, Availability, Security compliance | No | Both |  [Global](/docs/resiliency?topic=resiliency-ha-redundancy#global-platform)  |
| SOS SIEM | Availability, Security compliance | No | Both |  Same region  |
| corporate-uptycs | Availability, Security compliance | No | Both |  Same region  |
| corporate-magna | Availability, Security compliance | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Private Paths for VPC - Data and Control plane deployment NGDC service dependency information - Significant dependencies" caption-side="top"}
{: tab-title="Significant dependencies"}
{: tab-group="service-dependency-data-for-is-private-path-service-gateway-Data-and-Control-plane-deployment-NGDC"}
{: class="comparison-tab-table"}
{: #significant-service-dependencies-for-is-private-path-service-gateway-Data-and-Control-plane-deployment-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}

|Dependencies|Dependency impacts|Customer provided|Control or data plane|Location of dependency|
|:---|:---|:---|:---|:---|
| {{site.data.keyword.atracker_full}}| Security compliance | No | Both |  Same region  |
{: row-headers}
{: caption="IBM Cloud Private Paths for VPC - Data and Control plane deployment NGDC service dependency information - Minimal dependencies" caption-side="top"}
{: tab-title="Minimal dependencies"}
{: tab-group="service-dependency-data-for-is-private-path-service-gateway-Data-and-Control-plane-deployment-NGDC"}
{: class="comparison-tab-table"}
{: #minimal-service-dependencies-for-is-private-path-service-gateway-Data-and-Control-plane-deployment-NGDC}
{: summary="Use the buttons for the dependency level to change the context of the table. This table has row and column headers. The row headers detail the specific dependent service. The column headers identify the details about the dependency and its impact. To understand the details about each dependency, navigate to the row to find the dependency that you need more information about interested in."}


## Understanding service dependency data
{: #understand-dependency-data}



If you have any questions about the service dependency data as you review the service dependency information in the tables, you can refer to the following FAQ:

### What is the expected impact to the functions described?
{: #expected-impact}

Each severity tab in the table indicates the impact that your provisioned service might encounter if the dependency were to go offline. This means that the dependency high availability and disaster recovery influences the severity of the impact and therefore is used for general guidance to help you understand potential issues that might arise if the dependency was impacted by an incident.

Services that are regional are not impacted by a severe outage of a single zone because of the failover that is built in to default to another zone. For these occurrences, there might be a slight performance impact, if any, while the system fails over to the other location. This also applies to global services where the impact is lowered even more as it can fail over to other regions if necessary. This reduces the frequency at which these items might have the impact that is shown.
{: note}

### What services does my service depend on?
{: #dependent-services}

The **Dependencies** column lists the services. These are the major service to service dependencies including major internal dependencies that might not be visible externally.

### What function does the dependency impact?
{: #function-impact}

Functions include access management, availability, change management, configuration management, customer responsibility, disaster recovery, instance control, operations, security compliance, or none. If the dependency goes offline, these functions might be impacted. Definitions for each available value are as follows:

Access management
:   Authentication, authorization, and governance of the customer users access to the service and service instances.

Availability
:   Availability of the service and service instances.

Change management
:   Deployment, upgrade, patch, and so on, of the service and service instances.

Configuration management
:   Deployment, upgrade, patch, and so on, of the service and service instances.

Customer responsibility
:   Functions provided by customers to support specific service and service instances function. For example, {{site.data.keyword.keymanagementservicefull_notm}} instances provided by customer to support service BYOK encryption.

Disaster recovery
:   Backup, recovery, restart of the service and service instances in the case of a disruption.

Instance control
:   Creation, deletion, start, stop actions on the lifecycle of the service instances.

Operations
:   Monitoring, troubleshooting, and so on, of the service and service instances.

Security compliance
:   Vulnerability management and other security and compliance management of the service and service instances.

None
:   No function impacted.

### What does customer provided mean for dependencies?
{: #customer-provided-dep}

The **Customer provided** column reports if there is any dependency that has been provided by the customer to enable specific functionality. One such example is to properly configure and set up using BYOK into a service, the customer would provision a service like {{site.data.keyword.keymanagementservicefull_notm}}. For more information about how to enable the features and which services you need to provision, see the documentation for the service.

### Where do dependency services need to be deployed regarding my service?
{: #deploy-dependencies}

In the **Location of dependency** column, you can view if the dependency is located in the same region or deployed to a specific data center. You can use this data with the data in the **Control or data plane** column for a quick reference to identify if your data leaves the region or not in a standard setup.

To find where your service can be deployed, see [Service and infrastructure availability by location](/docs/overview?topic=overview-services_region).

The table shows a standard cloud deployment. If a special deployment is used like FedRAMP or other region-bound deployment models, the data might differ from the details available in the table. Refer to the specific deployment that you are using for that information.
{: note}

### Where are the separate control plane and data plane located, if applicable?
{: #separate-plans}

Sometimes, the dependency might have a separate control plane and data plane. In these cases, there are separate lines that show the location in relation to the deployed customer instance of the service where these will be provisioned. The lines might have different impacts and different functions. See the **Control or data plane** column to understand what possible impact this type of outage might have.

`Same region` means that the dependent services are in the same region as the provisioned instance. Other values might show `data center` or region names if the service must be used from a specific region, a specific zone, or set of zones. If a service is tied to a specific region or site, and the region goes offline, the service might go offline as well. It is recommended that you go through the high availability and disaster recovery documentation of the dependency to determine if there are any steps that you should take to mitigate these types of risks.

## Additional resources
{: #additional-resources}

For more information about the policies that are related to the services, you can refer to the following resources:

* [Service Level Agreement](https://www.ibm.com/support/customer/csol/terms/?id=i126-6605&lc=en){: external}
* [Shared responsibilities for using {{site.data.keyword.cloud_notm}} products](/docs/overview?topic=overview-shared-responsibilities)
* [Service and infrastructure availability by location](/docs/overview?topic=overview-services_region)
