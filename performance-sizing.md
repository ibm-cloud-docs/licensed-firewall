---

copyright:
  years: 2026

lastupdated: "2026-11-20"

keywords: FortiGate performance, firewall sizing, throughput, concurrent sessions, bandwidth, proof of concept, POC, FortiGate datasheet

subcollection: licensed-firewall

---

{{site.data.keyword.attribute-definition-list}}

# Performance and sizing considerations for FortiGate-VM
{: #performance-sizing}

IBM does not publish performance data for FortiGate-VM on IBM Cloud VPC, and many factors affect the performance that you see. Before you size a production deployment, create a proof of concept (POC) deployment and test it with your own workload.
{: shortdesc}

[REVIEW]{: tag-red} IBM does not publish datasheets, benchmarks, or sizing estimates for throughput, bandwidth, traffic I/O, or concurrent sessions for FortiGate-VM on IBM Cloud VPC. You cannot determine the performance of your deployment before you deploy it. To validate your sizing, create a POC deployment and test it with your own workload.
{: important}

## Fortinet datasheet (example only)
{: #performance-fortinet-datasheet}

[REVIEW]{: tag-red} The Fortinet datasheet is an example only. It is provided by Fortinet, not IBM, and it is not a performance specification, estimate, or guarantee for FortiGate-VM on IBM Cloud VPC.
{: attention}

[REVIEW]{: tag-red} The [FortiGate-VM datasheet](https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/FortiGate_VM_KVM.pdf){: external} on the Fortinet website describes FortiGate-VM on KVM. You can use it as a starting point to understand the types of metrics that apply to a virtual firewall, such as throughput and concurrent sessions. Keep the following points in mind when you review it:

- The figures in the datasheet were produced by Fortinet in internal lab tests under ideal conditions. The tests used a Dell R740 server with an Intel X710 SR-IOV network adapter that ran KVM on Red Hat 8.4 and FortiOS 7.0.6. They were not produced on IBM Cloud infrastructure. They are not applicable to IBM Cloud VPC and do not represent the performance that you can expect from your deployment.
- Fortinet states that the figures are "up to" values that vary by system configuration, and that they are for guidance only.
- The datasheet reports separate figures for some of the factors in [Factors that affect performance](#performance-factors), such as packet size, IPS, application control, threat protection, and IPsec VPN throughput with AES256GCM. However, the figures reflect only the specific test configuration. The datasheet does not account for the IBM Cloud virtual server profile, software-defined network, or network underlay. It also does not account for the effect of the number of network interfaces or for your traffic path, such as a load balancer or IBM Cloud Direct Link. Your results can differ from the figures that are shown.
- IBM does not provide an alternative datasheet or an IBM-specific analysis of deployment sizing across profiles.
- IBM makes no commitment or guarantee that your deployment meets the figures in the datasheet.

## Factors that affect performance
{: #performance-factors}

[REVIEW]{: tag-red} Many factors affect the throughput, bandwidth, and session capacity of your firewall. Most of these factors are specific to your environment, so no published datasheet can account for all of them.

- **Underlying compute and virtual server profile**: Performance depends on how the underlying compute performs and on which virtual server profile your deployment uses. For more information, see [Instance profile details](/docs/licensed-firewall?topic=licensed-firewall-about-firewall-license-plans-and-instance-profiles#instance-profile-details).
- **Software-defined network (SDN) and network underlay**: Performance also depends on the IBM Cloud SDN and the network underlay that carry your traffic.
- **Offering and number of network interfaces**: The offering that you deploy determines how many network interfaces the firewall uses. More interfaces result in less throughput.
- **Type of workload**: The traffic mix, packet sizes, and number of concurrent sessions that your applications generate.
- **IPS and DPI**: Enabling intrusion prevention system (IPS) and deep packet inspection (DPI) uses more CPU and reduces throughput. For more information, see [Enabling security services](/docs/licensed-firewall?topic=licensed-firewall-enable-security-services).
- **IPsec tunnels**: Whether traffic runs over an IPsec tunnel, and which encryption and hashing ciphers the tunnel uses.
- **Network path**: Whether traffic runs over the public internet, a load balancer, IBM Cloud Direct Link, or another path.

## Validating your sizing with a POC
{: #performance-poc}

[REVIEW]{: tag-red} If you have any concerns about performance, deploy a POC before you commit to a production deployment. The firewall is easy to deploy and delete, so a POC is a low-effort way to measure performance with your own traffic, security services, and network path.

After you deploy, you can resize the virtual server instance if your results indicate that you need a different size. For more information, see [Resizing a firewall virtual server instance](/docs/licensed-firewall?topic=licensed-firewall-changing-firewall-instance-profile-or-license-plan).

## Related links
{: #performance-related-links}

- [About firewall license plans, instance profiles, and pricing](/docs/licensed-firewall?topic=licensed-firewall-about-firewall-license-plans-and-instance-profiles)
- [Planning for FortiGate-VM on IBM Cloud VPC](/docs/licensed-firewall?topic=licensed-firewall-planning)
- [Deploying a licensed FortiGate firewall](/docs/licensed-firewall?topic=licensed-firewall-deploy-single-vm)
