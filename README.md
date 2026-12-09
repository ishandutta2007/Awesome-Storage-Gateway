![Awesome Storage Gateway Banner](assets/banner.svg)

# 🚀 Awesome-Storage-Gateway

## 📦 Top Storage Gateway Tools Ecosystem

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
<br>
![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Storage-Gateway?style=flat-square&color=gold)
![GitHub forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Storage-Gateway?style=flat-square&color=blue)
![GitHub issues](https://img.shields.io/github/issues/ishandutta2007/Awesome-Storage-Gateway?style=flat-square&color=red)
![GitHub license](https://img.shields.io/github/license/ishandutta2007/Awesome-Storage-Gateway?style=flat-square&color=green)
![Last commit](https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Storage-Gateway?style=flat-square&color=orange)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)
![Maintained](https://img.shields.io/badge/Maintained-Yes-brightgreen.svg?style=flat-square)

## 📦 Top Storage Gateway Tools Ecosystem

**Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects**  

*Focused on Hybrid Cloud Storage Gateways, S3-to-POSIX/SMB/NFS Bridges, Edge File Caching, Global File Systems & Cloud NAS Sync*

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Storage Gateways**. These systems bridge on-premise applications, workstations, and edge offices with cloud object storage—exposing S3, GCS, or Azure Blob buckets as local SMB, NFS, iSCSI, or POSIX file systems with intelligent edge caching, bandwidth optimization, and global file locking.

**Examples** include AWS Storage Gateway, Nasuni File Data Platform, CTERA Intelligent Data Platform, Panzura CloudFS, Azure File Sync, NetApp Cloud Volumes ONTAP, Wasabi Cloud NAS, PeerGFS, LucidLink, and Morro Data (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for FUSE object-storage mounters, S3-to-NFS/SMB protocol gateways, distributed POSIX file systems backed by object storage, edge-to-cloud sync engines, and open-source NAS platforms — ideal for storage architects, DevOps engineers, media/VFX teams, and hybrid-cloud administrators.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📋 Table of Contents

- [🏪 Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#saashosted-platforms)
- [💻 Open-Source GitHub Projects](#open-source-github-projects)
- [🤝 How to Contribute](#how-to-contribute)
- [❤️ Support](#support)
- [⚠️ Disclaimer](#disclaimer)
- [⭐ Star History](#star-history)

---  

## 🏪 Sector Overview & Market Dynamics

The **hybrid cloud storage gateway** market is estimated at **$8.2B (2024)** growing to **$18.5B by 2029** (CAGR ~17.5%), driven by explosive unstructured data growth, multi-cloud strategies, and edge computing demands. The sector is **moderately concentrated** — the top 5 vendors (AWS, Nasuni, CTERA, Panzura, NetApp) capture ~55% of enterprise revenue, but a long tail of specialized players (LucidLink for media, Wasabi for cost-sensitive, PeerGFS for active-active sync, Morro for branch offices) prevents a pure "winner-take-all" dynamic. Open-source alternatives (JuiceFS, SeaweedFS, MinIO, Rclone) are rapidly closing feature gaps, pressuring commercial pricing.

---  

## ☁️ SaaS/Hosted Platforms

| # | Product | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) | Description |
|---|---------|------------------------|--------------------------|----------------------------------|-------------|
| 1 | **🟠 AWS Storage Gateway** | S3 File Gateway: **$0.01/GB/mo** (first 50 TB) + $0.01/GB request; Volume Gateway: **$0.023/GB/mo** (cached) + $0.01/GB snapshots; Tape Gateway: **$0.018/GB/mo** virtual tape + $0.01/GB retrieval | **AWS Free Tier**: 100 GB/month S3 File Gateway storage + 1M requests free for 12 months; Volume Gateway: 100 GB cached volume free for 12 months | **Amazon AWS**: $100B+ annual revenue (2024); ~$2T market cap | Hybrid cloud storage service providing on-premise applications seamless access to virtually unlimited cloud storage via S3 File, FSx File, Tape, and Volume gateways. |
| 2 | **🔵 NetApp Cloud Volumes ONTAP** | **$0.10/GB/mo** (BYOL, 1 TB min) + cloud compute; **$1.20/GB/mo** (PAYG); Enterprise: **$0.08/GB/mo** (10 TB+) | **30-day free trial**: Full feature access, up to **2 TB** capacity per instance; AWS/Azure/GCP marketplace | **NetApp**: $6.3B annual revenue (FY2024); ~$25B market cap | Software-defined enterprise storage OS running atop cloud object/block storage delivering multiprotocol NAS/SAN (NFS, SMB, iSCSI) and deduplication. |
| 3 | **🟣 Nasuni File Data Platform** | **~$0.12–$0.15/GB/mo** (managed, 50 TB min); **$0.08–$0.10/GB/mo** (500 TB+); includes UniFS, edge appliances, global locking | **No perpetual free tier**; **30-day PoC trial** with **5 TB** capacity limit, 2 edge appliances max; requires sales engagement | **Nasuni**: ~$200M ARR (2023 est.); **$1.2B valuation** (2021 Series E) | Cloud-native global file system powered by UniFS that consolidates NAS silos into object storage with edge caching appliances and unlimited snapshots. |
| 4 | **🟢 CTERA Intelligent Data Platform** | **~$0.10–$0.14/GB/mo** (10 TB min); **$0.07–$0.09/GB/mo** (100 TB+); includes CTERA Edge Filers, Portal, ransomware protection | **No perpetual free tier**; **30-day trial** with **2 TB** capacity, 1 edge filer; partner-led PoC program | **CTERA**: ~$100M ARR (2023 est.); **$500M+ valuation** (2022 Series D, $80M raised) | Enterprise edge-to-cloud file services platform delivering global file sync, local caching gateways, ransomware protection, and multi-cloud object storage backing. |
| 5 | **🟡 Panzura CloudFS** | **~$0.11–$0.16/GB/mo** (20 TB min); **$0.08–$0.10/GB/mo** (200 TB+); includes global file locking, CloudFS controllers | **No perpetual free tier**; **45-day trial** with **10 TB** capacity, 2 controllers; hardware appliance loaner available | **Panzura**: ~$80M ARR (2023 est.); **$400M+ valuation** (2021, $60M Series E) | Hybrid cloud file management platform featuring global file locking, real-time synchronization across distributed offices, and immutable object storage integration. |
| 6 | **🔵 Azure File Sync** | **$0.15/GB/mo** (Hot tier, first 50 TB) + $0.01/GB sync ops; **$0.075/GB/mo** (Cool tier); Server endpoint: **$2.50/server/mo** | **Azure Free Account**: 5 GB Azure Files + 2M ops free for 12 months; Sync: **5 TB** free egress/mo for 12 months | **Microsoft Azure**: $100B+ annual revenue (2024); ~$3T market cap | Microsoft cloud service transforming on-premise Windows Servers into fast local caches for Azure Files with cloud tiering and multi-site sync. |
| 7 | **🟠 Wasabi Cloud NAS** | **$0.0059/GB/mo** ($5.99/TB/mo) flat — **no egress/API fees**; Cloud NAS appliance: **$299/mo** (1 TB cache) + storage | **No perpetual free tier**; **30-day free trial**: **1 TB** Wasabi storage + 1 Cloud NAS appliance (1 TB cache) | **Wasabi**: ~$200M ARR (2024 est.); **$1.1B valuation** (2023, $250M Series E) | Hybrid cloud storage solution pairing local Windows/NAS servers with Wasabi hot cloud object storage via intelligent tiering and transparent stubbing. |
| 8 | **🟣 LucidLink** | **$0.12/GB/mo** (Filespaces, 10 TB min) + **$15/user/mo**; **$0.08/GB/mo** (100 TB+); includes streaming POSIX access | **14-day free trial**: **1 TB** storage, **5 users**, full feature access; no credit card required | **LucidLink**: ~$30M ARR (2023 est.); **$200M+ valuation** (2022 Series B, $75M raised) | Cloud-native distributed file system streaming high-performance POSIX file access directly from object storage for remote media, VFX, and enterprise teams. |
| 9 | **🔵 PeerGFS (Peer Software)** | **$0.08–$0.12/GB/mo** (5 TB min); **$0.05–$0.08/GB/mo** (50 TB+); per-site licensing ~$2,500/site/yr | **No perpetual free tier**; **30-day trial**: **2 TB** capacity, **3 sites** max, full active-active replication | **Peer Software**: ~$50M ARR (2023 est.); **Private** (profitable, bootstrapped) | Real-time file collaboration and replication platform providing active-active multi-site file locking and synchronization across hybrid cloud and on-premise storage. |
| 10 | **🟢 Morro Data (CloudNAS / CacheDrive)** | **$0.09/GB/mo** (CloudNAS, 5 TB min) + **$49/appliance/mo** (CacheDrive 1 TB); **$0.06/GB/mo** (50 TB+) | **No perpetual free tier**; **30-day trial**: **500 GB** storage, **1 CacheDrive** appliance (1 TB cache), 10 users | **Morro Data**: ~$40M ARR (2023 est.); **$150M+ valuation** (2021 Series B, $40M raised) | Hybrid cloud NAS and edge caching gateway architecture enabling global file sharing, instant sync, and centralized management across distributed branch offices. |

*Sorted by company size (revenue/valuation) descending.*

---  

## 💻 Open-Source GitHub Projects

| GitHub_Stars | Project | Description | Link |
|-------|---------|-------------|------|
| [![Syncthing Stars](https://img.shields.io/github/stars/syncthing/syncthing?style=social&color=white)](https://github.com/syncthing/syncthing/stargazers) | **🔄 Syncthing** | Continuous, decentralized open-source peer-to-peer file synchronization engine ideal for PeerGFS-style multi-office folder replication without central cloud lock-in. | [syncthing/syncthing](https://github.com/syncthing/syncthing) |
| [![Rclone Stars](https://img.shields.io/github/stars/rclone/rclone?style=social&color=white)](https://github.com/rclone/rclone/stargazers) | **🛠️ Rclone (Mount, Serve & Bisync)** | Indispensable open-source storage Swiss-army knife capable of mounting 70+ cloud object stores via FUSE, serving them over NFS/SMB/SFTP/WebDAV, and syncing with VFS caching. | [rclone/rclone](https://github.com/rclone/rclone) |
| [![MinIO Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers) | **🪣 MinIO (with S3-to-NAS / Bucket Replication)** | High-performance S3-compatible object storage suite supporting multi-site active-active bucket replication, edge caching, and hybrid cloud tiering. | [minio/minio](https://github.com/minio/minio) |
| [![Nextcloud Stars](https://img.shields.io/github/stars/nextcloud/server?style=social&color=white)](https://github.com/nextcloud/server/stargazers) | **☁️ Nextcloud Hub (External Storage & Desktop Virtual Files)** | Self-hosted enterprise file sync and share platform supporting S3 primary/external storage backends and on-demand virtual drive clients for Windows/macOS/Linux. | [nextcloud/server](https://github.com/nextcloud/server) |
| [![SeaweedFS Stars](https://img.shields.io/github/stars/seaweedfs/seaweedfs?style=social&color=white)](https://github.com/seaweedfs/seaweedfs/stargazers) | **🌊 SeaweedFS** | Fast distributed storage system for billions of files offering an S3 API gateway, FUSE POSIX mount, WebDAV, and cloud tiering to AWS S3/GCS/Azure. | [seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs) |
| [![Ceph Stars](https://img.shields.io/github/stars/ceph/ceph?style=social&color=white)](https://github.com/ceph/ceph/stargazers) | **🐙 Ceph (CephFS & RGW)** | Enterprise-grade open-source unified distributed storage system delivering POSIX-compliant CephFS, S3/Swift object gateways, and RBD block storage. | [ceph/ceph](https://github.com/ceph/ceph) |
| [![JuiceFS Stars](https://img.shields.io/github/stars/juicedata/juicefs?style=social&color=white)](https://github.com/juicedata/juicefs/stargazers) | **🧃 JuiceFS** | High-performance open-source POSIX-compliant distributed file system built atop Redis/SQL metadata engines and S3-compatible object storage with local SSD caching. | [juicedata/juicefs](https://github.com/juicedata/juicefs) |
| [![s3fs-fuse Stars](https://img.shields.io/github/stars/s3fs-fuse/s3fs-fuse?style=social&color=white)](https://github.com/s3fs-fuse/s3fs-fuse/stargazers) | **📁 s3fs-fuse** | Widely deployed open-source FUSE-based file system allowing Linux and macOS systems to mount an S3-compatible bucket as a local POSIX directory. | [s3fs-fuse/s3fs-fuse](https://github.com/s3fs-fuse/s3fs-fuse) |
| [![Alluxio Stars](https://img.shields.io/github/stars/Alluxio/alluxio?style=social&color=white)](https://github.com/Alluxio/alluxio/stargazers) | **⚡ Alluxio** | Open-source data orchestration and distributed caching gateway accelerating read/write access across S3, GCS, Azure Blob, and HDFS for AI and analytics workloads. | [Alluxio/alluxio](https://github.com/Alluxio/alluxio) |
| [![Mountpoint for Amazon S3 Stars](https://img.shields.io/github/stars/awslabs/mountpoint-s3?style=social&color=white)](https://github.com/awslabs/mountpoint-s3/stargazers) | **📦 Mountpoint for Amazon S3** | Official open-source file client from AWS translating local POSIX file system API calls directly into high-throughput S3 REST API requests. | [awslabs/mountpoint-s3](https://github.com/awslabs/mountpoint-s3) |
| [![Goofys Stars](https://img.shields.io/github/stars/kahing/goofys?style=social&color=white)](https://github.com/kahing/goofys/stargazers) | **⚡ Goofys** | High-performance, POSIX-ish open-source Amazon S3 file system written in Go prioritizing throughput and low metadata overhead over strict POSIX semantics. | [kahing/goofys](https://github.com/kahing/goofys) |
| [![Cloud Storage FUSE (gcsfuse) Stars](https://img.shields.io/github/stars/GoogleCloudPlatform/gcsfuse?style=social&color=white)](https://github.com/GoogleCloudPlatform/gcsfuse/stargazers) | **☁️ Cloud Storage FUSE (`gcsfuse`)** | Official open-source FUSE adapter enabling users to mount Google Cloud Storage buckets as local file systems on Linux and macOS. | [GoogleCloudPlatform/gcsfuse](https://github.com/GoogleCloudPlatform/gcsfuse) |
| [![S3QL Stars](https://img.shields.io/github/stars/s3ql/s3ql?style=social&color=white)](https://github.com/s3ql/s3ql/stargazers) | **🗜️ S3QL** | Full-featured open-source online file system storing all data in cloud object storage (S3, GCS, OpenStack Swift) with compression, encryption, and deduplication. | [s3ql/s3ql](https://github.com/s3ql/s3ql) |
| [![Samba Stars](https://img.shields.io/github/stars/samba-team/samba?style=social&color=white)](https://github.com/samba-team/samba/stargazers) | **📂 Samba** | Standard open-source SMB/CIFS file server widely layered atop FUSE object-storage mounts (like JuiceFS or Rclone) to expose cloud buckets as Windows network shares. | [samba-team/samba](https://github.com/samba-team/samba) |

### 🔧 Additional Strong Open-Source Options

| GitHub_Stars | Project | Description | Link |
|-------|---------|-------------|------|
| [![GeeseFS Stars](https://img.shields.io/github/stars/geesefs/geesefs?style=social&color=white)](https://github.com/geesefs/geesefs/stargazers) | **🦢 GeeseFS** | High-speed open-source FUSE file system for S3 object storage (fork of Goofys) featuring aggressive read-ahead caching, parallel uploads, and improved POSIX compliance. | [geesefs/geesefs](https://github.com/geesefs/geesefs) |
| [![Blobfuse2 Stars](https://img.shields.io/github/stars/Azure/azure-storage-fuse?style=social&color=white)](https://github.com/Azure/azure-storage-fuse/stargazers) | **🔷 Blobfuse2** | Official open-source virtual file system driver for Azure Blob Storage featuring local SSD/RAM file caching and high-throughput streaming. | [Azure/azure-storage-fuse](https://github.com/Azure/azure-storage-fuse) |
| [![NFS-Ganesha Stars](https://img.shields.io/github/stars/NFS-Ganesha/nfs-ganesha?style=social&color=white)](https://github.com/NFS-Ganesha/nfs-ganesha/stargazers) | **🌰 NFS-Ganesha** | User-space open-source NFSv3/v4 server featuring pluggable FSAL backends for exporting Ceph, Gluster, and object-backed file systems over standard NFS. | [NFS-Ganesha/nfs-ganesha](https://github.com/NFS-Ganesha/nfs-ganesha) |
| [![ObjectiveFS / S3Backer Stars](https://img.shields.io/github/stars/s3backer/s3backer?style=social&color=white)](https://github.com/s3backer/s3backer/stargazers) | **🔗 ObjectiveFS / S3Backer** | Open-source FUSE single-file block device backed by Amazon S3, enabling standard local file systems (ext4, XFS, ZFS) to run over cloud object storage. | [s3backer/s3backer](https://github.com/s3backer/s3backer) |
| [![Garage Stars](https://img.shields.io/github/stars/dxflrs/garage?style=social&color=white)](https://github.com/dxflrs/garage/stargazers) | **🚗 Garage** | Lightweight, self-hosted, geo-distributed S3-compatible object store written in Rust designed for resilient multi-site edge storage gateways. | [dxflrs/garage](https://github.com/dxflrs/garage) |
| [![OpenMediaVault Stars](https://img.shields.io/github/stars/openmediavault/openmediavault?style=social&color=white)](https://github.com/openmediavault/openmediavault/stargazers) | **🖥️ OpenMediaVault** | Leading open-source NAS operating system offering native ZFS storage, SMB/NFS shares, and built-in Rclone/S3 cloud sync tasks for hybrid cloud NAS deployments. | [openmediavault/openmediavault](https://github.com/openmediavault/openmediavault) |
| [![TrueNAS Stars](https://img.shields.io/github/stars/truenas/truenas?style=social&color=white)](https://github.com/truenas/truenas/stargazers) | **🖥️ TrueNAS CORE & SCALE** | Leading open-source NAS operating systems offering native ZFS storage, SMB/NFS shares, and built-in Rclone/S3 cloud sync tasks for hybrid cloud NAS deployments. | [truenas/truenas](https://github.com/truenas/truenas) |
| [![VersityGW Stars](https://img.shields.io/github/stars/versity/versitygw?style=social&color=white)](https://github.com/versity/versitygw/stargazers) | **🚀 VersityGW** | High-speed, stateless S3-to-POSIX translation gateway exposing local/shared POSIX file systems over S3 APIs. | [versity/versitygw](https://github.com/versity/versitygw) |
| [![Zenko CloudServer Stars](https://img.shields.io/github/stars/scality/cloudserver?style=social&color=white)](https://github.com/scality/cloudserver/stargazers) | **☁️ Zenko CloudServer** | Open-source Amazon S3-compatible server enabling multi-cloud object routing and replication across AWS, Azure, and GCP. | [scality/cloudserver](https://github.com/scality/cloudserver) |
| [![Catfs Stars](https://img.shields.io/github/stars/andrew-d/catfs?style=social&color=white)](https://github.com/andrew-d/catfs/stargazers) | **🐱 Catfs** | Lightweight open-source caching filesystem written in Rust that layers local SSD caching in front of any slow or cloud-backed mount. | [andrew-d/catfs](https://github.com/andrew-d/catfs) |
| [![ownCloud Infinite Scale (oCIS) Stars](https://img.shields.io/github/stars/owncloud/ocis?style=social&color=white)](https://github.com/owncloud/ocis/stargazers) | **🌐 ownCloud Infinite Scale (oCIS)** | Modern, microservice-based open-source file sync and share platform backed by decomposed S3 object storage. | [owncloud/ocis](https://github.com/owncloud/ocis) |
| [![Rclone WebUI Stars](https://img.shields.io/github/stars/rclone/rclone-webui-react?style=social&color=white)](https://github.com/rclone/rclone-webui-react/stargazers) | **🌐 rclone-webui / RcloneView** | Managing hybrid cloud mounts, bandwidth schedules, and VFS cache metrics through a browser interface. | [rclone/rclone-webui-react](https://github.com/rclone/rclone-webui-react) |
| [![RcloneBrowser Stars](https://img.shields.io/github/stars/kapitainsky/RcloneBrowser?style=social&color=white)](https://github.com/kapitainsky/RcloneBrowser/stargazers) | **🖥️ RcloneBrowser** | Cross-platform GUI for Rclone enabling visual management of cloud storage mounts, sync jobs, and bandwidth limits. | [kapitainsky/RcloneBrowser](https://github.com/kapitainsky/RcloneBrowser) |

*Sorted by GitHub_Stars (descending).*

**Frameworks for building custom systems**: Combine **JuiceFS** or **Mountpoint for Amazon S3** (POSIX object-storage mounting with local NVMe/SSD caching), **Samba + NFS-Ganesha** (SMB/NFS protocol gateway export), **Rclone** (multi-cloud sync & tiering), and **TrueNAS SCALE** (ZFS edge appliance management) for a complete open-source Storage Gateway stack.

---  

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---  

## ❤️ Support

Thank you for checking out **Awesome-Storage-Gateway**! If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new entries
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and comprehensive for the storage community!

---  

## ⚠️ Disclaimer

This list is curated for informational purposes only. Pricing, features, and company metrics are based on publicly available data as of December 2026 and may change. Always verify current details on vendor websites before making procurement decisions. Inclusion does not imply endorsement.

---  

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Storage-Gateway&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Storage-Gateway&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Storage-Gateway&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Storage-Gateway&type=date&legend=top-left)
