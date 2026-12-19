# Awesome-Multi-Cloud-Region-Placement

![Awesome Multi-Cloud Region Placement Banner](assets/banner.svg)

<div align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</div>

## 📊 Sector Overview & Market Dynamics

The **multi-cloud region placement & data residency market** is estimated at **$12–15B ARR (2026)**, growing at ~25% CAGR driven by sovereignty mandates (GDPR, India DPDP, Schrems II), latency-sensitive workloads, and regulatory compliance. The sector is **moderately concentrated**: the top 3 hyperscalers (AWS, Google Cloud, Azure) control ~65% of infrastructure spend, while specialized data-layer vendors (MongoDB, CockroachDB, PlanetScale, Neon, Turso) compete on developer experience and geo-partitioning granularity—no single winner-take-all dynamic yet, but strong platform network effects at the data layer.

---

## ☁️ SaaS/Hosted Platforms

| Product | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Valuation/Revenue) | Description |
|---------|------------------------|-------------------|----------------------------------|-------------|
| **Microsoft Azure (Regions & Sovereign Clouds)** | ~$0.008/hr (B1ms VM) / ~$6/mo | **12 months free** + $200 credit (30 days): 750 hrs B1S VMs, 5 GB Cosmos DB, 5 GB Blob | **$3.1T market cap** / $211B revenue (FY24) | Global cloud ecosystem providing paired geographic regions, availability zones, and region-locked data residency policies. |
| **Amazon Web Services (AWS Regions & Local Zones)** | ~$0.0086/hr (t4g.micro) / ~$6.30/mo | **12 months free**: 750 hrs t2/t3.micro, 5 GB S3, 25 GB DynamoDB; **Always Free**: 1M Lambda req/mo | **$1.9T market cap** / $90.8B revenue (2023) | Global cloud infrastructure spanning dozens of isolated geographic regions, Availability Zones, and edge Local Zones with granular data residency controls. |
| **Google Cloud (Multi-Region & Assured Workloads)** | ~$0.0076/hr (e2-micro) / ~$5.50/mo | **90-day $300 credit**; **Always Free**: 1 e2-micro VM, 5 GB Cloud Storage, 1 GB Firestore | **$1.8T market cap** / $33.1B revenue (2023) | Global cloud platform offering multi-region storage/compute placement, Cloud Spanner regional configurations, and sovereign data residency controls. |
| **MongoDB Atlas** | **M10**: $0.08/hr / **$57.60/mo** (3-node replica set) | **M0 Free Forever**: 512 MB storage, shared RAM, 1 replica set, no backup; **$300 credit** for 30 days on M10+ | **$22B market cap** / $1.68B revenue (FY24) | Managed multi-cloud database offering granular multi-region cluster placement and zone-sharded Global Clusters across AWS, Google Cloud, and Azure. |
| **CockroachDB Cloud** | **Serverless**: $0.00/request + $0.25/GB-hr; **Dedicated**: ~$0.07/hr / **$50/mo** | **Serverless Free Forever**: 10M RU/mo, 5 GiB storage, 1 cluster; **Dedicated**: 30-day trial | **$5B valuation** (2021) / ~$100M+ ARR | Cloud-native distributed SQL platform enabling declarative row-level geo-partitioning (`REGIONAL BY ROW`) to pin data to specific cloud regions. |
| **Cloudflare Data Localization Suite** | **Workers**: $5/mo (10M req); **R2**: $0.015/GB-mo; **D1**: $5/mo (10GB) | **Workers Free**: 100k req/day, 1k scripts; **R2 Free**: 10 GB/mo; **D1 Free**: 5 GB, 25k reads/day | **$30B market cap** / $1.3B revenue (2023) | Edge security and routing platform allowing enterprises to restrict TLS key storage, metadata, and regional compute execution to compliant jurisdictions. |
| **PlanetScale** | **Scaler Pro**: **$39/mo** (1 production branch, 100 GB) | **Free Forever**: 1 dev branch, 5 GB storage, 1B row reads/mo; no production branch | **$1.5B valuation** (2022) / ~$30M+ ARR | Serverless MySQL-compatible database platform built on Vitess supporting multi-region read-only replicas and low-latency global connection routing. |
| **Supabase** | **Pro**: **$25/mo** (8 GB DB, 100 GB storage, 2M MAU) | **Free Forever**: 500 MB DB, 1 GB storage, 50k MAU, 2M edge invocations; 1-week pause after inactivity | **$1B+ valuation** (2023) / ~$50M+ ARR | Managed PostgreSQL backend-as-a-service enabling region-specific project deployment and read replicas close to global user bases. |
| **Neon** | **Launch**: **$19/mo** (10 GB storage, 2 vCPU, 4 GB RAM) | **Free Forever**: 0.5 GB storage, 1 vCPU, 1 GB RAM, 1 project, 10 branches; auto-suspend after 5 min idle | **$1.2B valuation** (2024) / ~$10M+ ARR | Serverless PostgreSQL platform featuring separated compute and storage across global AWS and Azure regions with instant branching. |
| **Turso** | **Starter**: **$5/mo** (10 DBs, 1 GB storage, 1B row reads) | **Free Forever**: 500 DBs, 1 GB total storage, 1B row reads/mo, 3 locations; **No credit card** | **$500M+ valuation** (2024) / ~$5M+ ARR | Edge-hosted distributed database built on libSQL that places and replicates SQLite databases across dozens of global edge locations. |

> **Sorting**: By company valuation/market cap (descending). Pricing reflects 2026 public list prices for smallest production-ready tier. Free tiers are "forever" unless marked as trial.

---

## 🔓 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---------|--------|-------------|
| **[TiDB](https://github.com/pingcap/tidb)** | [![GitHub Repo stars](https://img.shields.io/github/stars/pingcap/tidb?style=social)](https://github.com/pingcap/tidb/stargazers) | Open-source distributed NewSQL and HTAP database utilizing SQL Placement Rules in `TiKV` to pin specific tables and partitions to designated geographic regions. |
| **[Vitess](https://github.com/vitessio/vitess)** | [![GitHub Repo stars](https://img.shields.io/github/stars/vitessio/vitess?style=social)](https://github.com/vitessio/vitess/stargazers) | CNCF graduated database clustering system enabling cell-based multi-region MySQL sharding and latency-aware query routing. |
| **[libSQL](https://github.com/tursodatabase/libsql)** | [![GitHub Repo stars](https://img.shields.io/github/stars/tursodatabase/libsql?style=social)](https://github.com/tursodatabase/libsql/stargazers) | Open-source fork of SQLite engineered for low-latency embedded replicas and multi-region edge synchronization. |
| **[CockroachDB](https://github.com/cockroachdb/cockroach)** | [![GitHub Repo stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social)](https://github.com/cockroachdb/cockroach/stargazers) | Open-source distributed SQL database with native SQL survival goals and row-level geo-partitioning for compliant multi-region data placement. |
| **[MongoDB](https://github.com/mongodb/mongo)** | [![GitHub Repo stars](https://img.shields.io/github/stars/mongodb/mongo?style=social)](https://github.com/mongodb/mongo/stargazers) | Open-source document database with sharding and zone-aware replica sets for geographic data placement. |
| **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)** | [![GitHub Repo stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social)](https://github.com/yugabyte/yugabyte-db/stargazers) | Open-source PostgreSQL-compatible distributed SQL database supporting geo-distributed Raft tablespaces and xCluster cross-region replication. |
| **[OpenTofu](https://github.com/opentofu/opentofu)** | [![GitHub Repo stars](https://img.shields.io/github/stars/opentofu/opentofu?style=social)](https://github.com/opentofu/opentofu/stargazers) | Linux Foundation open-source infrastructure-as-code engine for declaratively provisioning and pinning compute, network, and storage resources across multi-cloud regions. |
| **[Crossplane](https://github.com/crossplane/crossplane)** | [![GitHub Repo stars](https://img.shields.io/github/stars/crossplane/crossplane?style=social)](https://github.com/crossplane/crossplane/stargazers) | CNCF cloud-native control plane framework allowing platform teams to compose unified APIs for provisioning regional cloud databases and buckets across AWS, GCP, and Azure. |
| **[ExternalDNS](https://github.com/kubernetes-sigs/external-dns)** | [![GitHub Repo stars](https://img.shields.io/github/stars/kubernetes-sigs/external-dns?style=social)](https://github.com/kubernetes-sigs/external-dns/stargazers) | Kubernetes SIGs controller automating geo-proximity and latency-based DNS routing records across Route 53, Cloud DNS, Cloudflare, and CoreDNS. |
| **[CoreDNS](https://github.com/coredns/coredns)** | [![GitHub Repo stars](https://img.shields.io/github/stars/coredns/coredns?style=social)](https://github.com/coredns/coredns/stargazers) | Programmable, geo-IP-aware DNS routing and regional service discovery. |
| **[Karmada (Kubernetes Armada)](https://github.com/karmada-io/karmada)** | [![GitHub Repo stars](https://img.shields.io/github/stars/karmada-io/karmada?style=social)](https://github.com/karmada-io/karmada/stargazers) | CNCF open-source multi-cloud, multi-cluster Kubernetes orchestration system providing declarative `PropagationPolicy` and `OverridePolicy` APIs for region-aware workload placement. |
| **[Rancher Fleet](https://github.com/rancher/fleet)** | [![GitHub Repo stars](https://img.shields.io/github/stars/rancher/fleet?style=social)](https://github.com/rancher/fleet/stargazers) | GitOps-driven multi-cluster container deployment engine built to manage and target workloads across up to a million clusters by region and labels. |
| **[Liqo](https://github.com/liqotech/liqo)** | [![GitHub Repo stars](https://img.shields.io/github/stars/liqotech/liqo?style=social)](https://github.com/liqotech/liqo/stargazers) | Open-source dynamic multi-cluster Kubernetes peering framework allowing pods to be scheduled seamlessly across remote cloud regions via virtual nodes. |
| **[Open Cluster Management (OCM)](https://github.com/open-cluster-management-io/ocm)** | [![GitHub Repo stars](https://img.shields.io/github/stars/open-cluster-management-io/ocm?style=social)](https://github.com/open-cluster-management-io/ocm/stargazers) | CNCF sandbox project offering a declarative `Placement` API and `PlacementDecision` scheduler for distributing workloads across hybrid and multi-cloud Kubernetes clusters. |
| **[Submariner](https://github.com/submariner-io/submariner)** | [![GitHub Repo stars](https://img.shields.io/github/stars/submariner-io/submariner?style=social)](https://github.com/submariner-io/submariner/stargazers) | CNCF open-source networking tool connecting overlay networks across multi-cloud Kubernetes clusters with encrypted cross-region tunnels. |
| **[KubeAdmiral](https://github.com/kubewharf/kubeadmiral)** | [![GitHub Repo stars](https://img.shields.io/github/stars/kubewharf/kubeadmiral?style=social)](https://github.com/kubewharf/kubeadmiral/stargazers) | ByteDance's open-source multi-cluster Kubernetes orchestration engine supporting multi-dimensional scheduling, bin-packing, and cross-region failover. |
| **[Kilo](https://github.com/squat/kilo)** | [![GitHub Repo stars](https://img.shields.io/github/stars/squat/kilo?style=social)](https://github.com/squat/kilo/stargazers) | WireGuard-encrypted multi-cloud network mesh across Kubernetes regions. |
| **[Kamaji](https://github.com/clastix/kamaji)** | [![GitHub Repo stars](https://img.shields.io/github/stars/clastix/kamaji?style=social)](https://github.com/clastix/kamaji/stargazers) | Centralized hosted control planes managing worker nodes registered across remote regions. |
| **[Admiralty](https://github.com/admiraltyio/admiralty)** | [![GitHub Repo stars](https://img.shields.io/github/stars/admiraltyio/admiralty?style=social)](https://github.com/admiraltyio/admiralty/stargazers) | Open-source multi-cluster Kubernetes scheduler extending standard scheduler plugins to place workloads across edge and multi-cloud regions. |
| **[LiteFS](https://github.com/superfly/litefs)** | [![GitHub Repo stars](https://img.shields.io/github/stars/superfly/litefs?style=social)](https://github.com/superfly/litefs/stargazers) | FUSE-based distributed file system replicating SQLite databases across geographically distributed compute nodes for local read performance. |
| **[Clusterpedia](https://github.com/clusterpedia-io/clusterpedia)** | [![GitHub Repo stars](https://img.shields.io/github/stars/clusterpedia-io/clusterpedia?style=social)](https://github.com/clusterpedia-io/clusterpedia/stargazers) | Unified multi-cluster resource synchronization, search, and topology visibility across clouds. |
| **[KubeFleet](https://github.com/kubefleet-dev/kubefleet)** | [![GitHub Repo stars](https://img.shields.io/github/stars/kubefleet-dev/kubefleet?style=social)](https://github.com/kubefleet-dev/kubefleet/stargazers) | Open-source Kubernetes multi-cluster application management platform evaluating cluster capacity, affinity, and topology spread constraints for optimal regional placement. |

> **Sorting**: By GitHub_Stars (descending). Stars_Badges link directly to each repo's stargazers page. Style: `social`, color: `white` (default).

---

### 🌱 Additional Strong Open-Source Options

- **[k8s-multi-cloud-deployment](https://github.com/alex-dembele/k8s-multi-cloud-deployment)** — GitOps and Terraform multi-region cluster blueprints
- **[multi-cloud-kubernetes](https://github.com/ksatirli/multi-cloud-kubernetes)** — Multi-region Kubernetes patterns and practices
- **[Flux](https://github.com/fluxcd/flux2)** — GitOps continuous delivery for multi-cluster, multi-region deployments
- **[ArgoCD](https://github.com/argoproj/argo-cd)** — Declarative GitOps CD for Kubernetes with multi-cluster management
- **[Cluster API (CAPI)](https://github.com/kubernetes-sigs/cluster-api)** — Kubernetes-style API for provisioning clusters across cloud regions
- **[Calico](https://github.com/projectcalico/calico)** — Cloud-native networking and network policy for multi-cluster connectivity
- **[Cilium](https://github.com/cilium/cilium)** — eBPF-based networking, observability, and security for multi-cloud Kubernetes
- **[Istio](https://github.com/istio/istio)** — Service mesh for traffic management across multi-cluster, multi-region deployments
- **[Linkerd](https://github.com/linkerd/linkerd2)** — Lightweight service mesh for multi-cluster connectivity
- **[KubeVela](https://github.com/kubevela/kubevela)** — Application platform for hybrid/multi-cloud deployment with OAM

---

## 🛠️ Frameworks for Building Custom Systems

Combine **Karmada** or **Open Cluster Management** with **Crossplane / OpenTofu** (for regional provisioning), **TiDB / YugabyteDB / libSQL** (for geo-pinned data), and **Submariner + ExternalDNS** for a complete, sovereign multi-cloud region placement stack. 🚀

---

## 🤝 How to Contribute

1. **Fork** the repo 🍴
2. **Add/edit** entries in `README.md` (follow existing format)
3. **Include**: name, link, 1–2 sentence description, and whether it's SaaS or open-source
4. **Submit PR** with a short explanation ✨

Star the repo ⭐ if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-cloud region placement configurations handling regulated citizen or enterprise data must comply with regional data localization mandates (GDPR, CCPA, India DPDP Act, HIPAA, Schrems II).
- Self-hosted multi-region topologies require careful validation of cross-region network latency, quorum placement, split-brain prevention, and encrypted inter-cluster tunnels.

---

---

**Made for platform engineers, cloud architects, SREs, and open-source builders.** 🌍⚡🔒

Let's make multi-cloud region placement and data sovereignty more open, declarative, and portable.

---

## 🌟 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Multi-Cloud-Region-Placement&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Multi-Cloud-Region-Placement&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Multi-Cloud-Region-Placement&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Multi-Cloud-Region-Placement&type=date&legend=top-left)

---

## ❤️ Support

Thank you for checking out this curated list! If you find it useful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support helps keep this project alive and growing! 🚀
