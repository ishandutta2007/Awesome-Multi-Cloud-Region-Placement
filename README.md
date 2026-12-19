# Awesome-Multi-Cloud-Region-Placement

# Top Multi-Cloud Region Placement Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Geo-Partitioned Data Residency, Multi-Cluster Workload Scheduling, Edge Region Routing & Sovereign Cloud Placement*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Multi-Cloud Region Placement**. These tools control where compute workloads, databases, storage buckets, and edge requests are physically hosted and routed across global cloud regions—enabling sub-millisecond latency near end users, automated regional failover, and strict data sovereignty compliance (GDPR, CCPA, India DPDP Act, HIPAA).

**Examples** include MongoDB Atlas Region Selectors, CockroachDB Cloud, Cloudflare Data Localization, AWS Regions, Google Cloud, Azure, PlanetScale, Supabase, Neon, and Turso (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for Kubernetes multi-cluster placement policies, geo-partitioned distributed databases, edge SQLite replication, global DNS/Anycast traffic steering, and multi-cloud infrastructure-as-code — ideal for platform engineers, site reliability engineers, and cloud architects building vendor-independent global infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas Region Selectors](https://mongodb.com)**  
  Managed multi-cloud database offering granular multi-region cluster placement and zone-sharded Global Clusters across AWS, Google Cloud, and Azure.

- **[CockroachDB Cloud](https://cockroachlabs.com)**  
  Cloud-native distributed SQL platform enabling declarative row-level geo-partitioning (`REGIONAL BY ROW`) to pin data to specific cloud regions.

- **[Cloudflare Data Localization Suite](https://cloudflare.com)**  
  Edge security and routing platform allowing enterprises to restrict TLS key storage, metadata, and regional compute execution to compliant jurisdictions.

- **[Amazon Web Services (AWS Regions & Local Zones)](https://amazon.com)**  
  Global cloud infrastructure spanning dozens of isolated geographic regions, Availability Zones, and edge Local Zones with granular data residency controls.

- **[Google Cloud (Multi-Region & Assured Workloads)](https://google.com)**  
  Global cloud platform offering multi-region storage/compute placement, Cloud Spanner regional configurations, and sovereign data residency controls.

- **[Microsoft Azure (Regions & Sovereign Clouds)](https://microsoft.com)**  
  Global cloud ecosystem providing paired geographic regions, availability zones, and region-locked data residency policies.

- **[PlanetScale](https://planetscale.com)**  
  Serverless MySQL-compatible database platform built on Vitess supporting multi-region read-only replicas and low-latency global connection routing.

- **[Supabase](https://supabase.com)**  
  Managed PostgreSQL backend-as-a-service enabling region-specific project deployment and read replicas close to global user bases.

- **[Neon](https://neon.tech)**  
  Serverless PostgreSQL platform featuring separated compute and storage across global AWS and Azure regions with instant branching.

- **[Turso](https://turso.tech)**  
  Edge-hosted distributed database built on libSQL that places and replicates SQLite databases across dozens of global edge locations.

## Open-Source GitHub Projects

- **[Karmada (Kubernetes Armada)](https://github.com/karmada-io/karmada)**  
  CNCF open-source multi-cloud, multi-cluster Kubernetes orchestration system providing declarative `PropagationPolicy` and `OverridePolicy` APIs for region-aware workload placement.

- **[Open Cluster Management (OCM)](https://github.com)**  
  CNCF sandbox project offering a declarative `Placement` API and `PlacementDecision` scheduler for distributing workloads across hybrid and multi-cloud Kubernetes clusters.

- **[KubeFleet](https://github.com/kubefleet-dev/kubefleet)**  
  Open-source Kubernetes multi-cluster application management platform evaluating cluster capacity, affinity, and topology spread constraints for optimal regional placement.

- **[Liqo](https://github.com)**  
  Open-source dynamic multi-cluster Kubernetes peering framework allowing pods to be scheduled seamlessly across remote cloud regions via virtual nodes.

- **[KubeAdmiral](https://github.com)**  
  ByteDance's open-source multi-cluster Kubernetes orchestration engine supporting multi-dimensional scheduling, bin-packing, and cross-region failover.

- **[Admiralty](https://github.com)**  
  Open-source multi-cluster Kubernetes scheduler extending standard scheduler plugins to place workloads across edge and multi-cloud regions.

- **[Rancher Fleet](https://github.com)**  
  GitOps-driven multi-cluster container deployment engine built to manage and target workloads across up to a million clusters by region and labels.

- **[CockroachDB](https://github.com)**  
  Open-source distributed SQL database with native SQL survival goals and row-level geo-partitioning for compliant multi-region data placement.

- **[YugabyteDB](https://github.com)**  
  Open-source PostgreSQL-compatible distributed SQL database supporting geo-distributed Raft tablespaces and xCluster cross-region replication.

- **[TiDB](https://github.com)**  
  Open-source distributed NewSQL and HTAP database utilizing SQL Placement Rules in `TiKV` to pin specific tables and partitions to designated geographic regions.

- **[Vitess](https://github.com)**  
  CNCF graduated database clustering system enabling cell-based multi-region MySQL sharding and latency-aware query routing.

- **[libSQL](https://github.com)**  
  Open-source fork of SQLite engineered for low-latency embedded replicas and multi-region edge synchronization.

- **[LiteFS](https://github.com)**  
  FUSE-based distributed file system replicating SQLite databases across geographically distributed compute nodes for local read performance.

- **[OpenTofu](https://github.com)**  
  Linux Foundation open-source infrastructure-as-code engine for declaratively provisioning and pinning compute, network, and storage resources across multi-cloud regions.

- **[Crossplane](https://github.com)**  
  CNCF cloud-native control plane framework allowing platform teams to compose unified APIs for provisioning regional cloud databases and buckets across AWS, GCP, and Azure.

- **[ExternalDNS](https://github.com)**  
  Kubernetes SIGs controller automating geo-proximity and latency-based DNS routing records across Route 53, Cloud DNS, Cloudflare, and CoreDNS.

- **[Submariner](https://github.com)**  
  CNCF open-source networking tool connecting overlay networks across multi-cloud Kubernetes clusters with encrypted cross-region tunnels.

### Additional Strong Open-Source Options

- **[Kilo](https://github.com)** for building a WireGuard-encrypted multi-cloud network mesh across Kubernetes regions.
- **[Kamaji](https://github.com)** for running centralized hosted control planes managing worker nodes registered across remote regions.
- **[Clusterpedia](https://github.com)** for unified multi-cluster resource synchronization, search, and topology visibility across clouds.
- **[CoreDNS](https://github.com)** for programmable, geo-IP-aware DNS routing and regional service discovery.
- **[k8s-multi-cloud-deployment](https://github.com/alex-dembele/k8s-multi-cloud-deployment)** and **[multi-cloud-kubernetes](https://github.com/ksatirli/multi-cloud-kubernetes)** for GitOps and Terraform multi-region cluster blueprints.

**Frameworks for building custom systems**: Combine **Karmada** or **Open Cluster Management** with **Crossplane / OpenTofu** (for regional provisioning), **TiDB / YugabyteDB / libSQL** (for geo-pinned data), and **Submariner + ExternalDNS** for a complete, sovereign multi-cloud region placement stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-cloud region placement configurations handling regulated citizen or enterprise data must comply with regional data localization mandates (GDPR, CCPA, India DPDP Act, HIPAA, Schrems II).
- Self-hosted multi-region topologies require careful validation of cross-region network latency, quorum placement, split-brain prevention, and encrypted inter-cluster tunnels.

---

**Made for platform engineers, cloud architects, SREs, and open-source builders.**  
Let's make multi-cloud region placement and data sovereignty more open, declarative, and portable.
