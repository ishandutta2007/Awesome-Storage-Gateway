# Awesome-Storage-Gateway

# Top Storage Gateway Tools Ecosystem

**Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects**  
*Focused on Hybrid Cloud Storage Gateways, S3-to-POSIX/SMB/NFS Bridges, Edge File Caching, Global File Systems & Cloud NAS Sync*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Storage Gateways**. These systems bridge on-premise applications, workstations, and edge offices with cloud object storage—exposing S3, GCS, or Azure Blob buckets as local SMB, NFS, iSCSI, or POSIX file systems with intelligent edge caching, bandwidth optimization, and global file locking.

**Examples** include AWS Storage Gateway, Nasuni File Data Platform, CTERA Intelligent Data Platform, Panzura CloudFS, Azure File Sync, NetApp Cloud Volumes ONTAP, Wasabi Cloud NAS, PeerGFS, LucidLink, and Morro Data (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for FUSE object-storage mounters, S3-to-NFS/SMB protocol gateways, distributed POSIX file systems backed by object storage, edge-to-cloud sync engines, and open-source NAS platforms — ideal for storage architects, DevOps engineers, media/VFX teams, and hybrid-cloud administrators.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[AWS Storage Gateway](https://amazon.com)**  
  Hybrid cloud storage service providing on-premise applications seamless access to virtually unlimited cloud storage via S3 File, FSx File, Tape, and Volume gateways.

- **[Nasuni File Data Platform](https://nasuni.com)**  
  Cloud-native global file system powered by UniFS that consolidates NAS silos into object storage with edge caching appliances and unlimited snapshots.

- **[CTERA Intelligent Data Platform](https://ctera.com)**  
  Enterprise edge-to-cloud file services platform delivering global file sync, local caching gateways, ransomware protection, and multi-cloud object storage backing.

- **[Panzura CloudFS](https://panzura.com)**  
  Hybrid cloud file management platform featuring global file locking, real-time synchronization across distributed offices, and immutable object storage integration.

- **[Azure File Sync](https://microsoft.com)**  
  Microsoft cloud service transforming on-premise Windows Servers into fast local caches for Azure Files with cloud tiering and multi-site sync.

- **[NetApp Cloud Volumes ONTAP](https://netapp.com)**  
  Software-defined enterprise storage operating system running atop cloud object and block storage to deliver multiprotocol NAS/SAN (NFS, SMB, iSCSI) and deduplication.

- **[Wasabi Cloud NAS](https://wasabi.com)**  
  Hybrid cloud storage solution pairing local Windows/NAS servers with Wasabi hot cloud object storage via intelligent tiering and transparent stubbing.

- **[PeerGFS (Peer Software)](https://peersoftware.com)**  
  Real-time file collaboration and replication platform providing active-active multi-site file locking and synchronization across hybrid cloud and on-premise storage.

- **[LucidLink](https://lucidlink.com)**  
  Cloud-native distributed file system streaming high-performance POSIX file access directly from object storage for remote media, VFX, and enterprise teams.

- **[Morro Data (CloudNAS / CacheDrive)](https://morrodata.com)**  
  Hybrid cloud NAS and edge caching gateway architecture enabling global file sharing, instant sync, and centralized management across distributed branch offices.

## Open-Source GitHub Projects

- **[JuiceFS](https://github.com)**  
  High-performance open-source POSIX-compliant distributed file system built atop Redis/SQL metadata engines and S3-compatible object storage with local SSD caching.

- **[SeaweedFS](https://github.com)**  
  Fast distributed storage system for billions of files offering an S3 API gateway, FUSE POSIX mount, WebDAV, and cloud tiering to AWS S3/GCS/Azure.

- **[MinIO (with S3-to-NAS / Bucket Replication)](https://github.com)**  
  High-performance S3-compatible object storage suite supporting multi-site active-active bucket replication, edge caching, and hybrid cloud tiering.

- **[S3QL](https://github.com)**  
  Full-featured open-source online file system storing all data in cloud object storage (S3, GCS, OpenStack Swift) with compression, encryption, and deduplication.

- **[s3fs-fuse](https://github.com)**  
  Widely deployed open-source FUSE-based file system allowing Linux and macOS systems to mount an S3-compatible bucket as a local POSIX directory.

- **[Goofys](https://github.com)**  
  High-performance, POSIX-ish open-source Amazon S3 file system written in Go prioritizing throughput and low metadata overhead over strict POSIX semantics.

- **[GeeseFS](https://github.com)**  
  High-speed open-source FUSE file system for S3 object storage (fork of Goofys) featuring aggressive read-ahead caching, parallel uploads, and improved POSIX compliance.

- **[Mountpoint for Amazon S3](https://github.com)**  
  Official open-source file client from AWS translating local POSIX file system API calls directly into high-throughput S3 REST API requests.

- **[Cloud Storage FUSE (`gcsfuse`)](https://github.com)**  
  Official open-source FUSE adapter enabling users to mount Google Cloud Storage buckets as local file systems on Linux and macOS.

- **[Blobfuse2](https://github.com)**  
  Official open-source virtual file system driver for Azure Blob Storage featuring local SSD/RAM file caching and high-throughput streaming.

- **[Rclone (Mount, Serve & Bisync)](https://github.com)**  
  Indispensable open-source storage Swiss-army knife capable of mounting 70+ cloud object stores via FUSE, serving them over NFS/SMB/SFTP/WebDAV, and syncing with VFS caching.

- **[Samba](https://github.com)**  
  Standard open-source SMB/CIFS file server widely layered atop FUSE object-storage mounts (like JuiceFS or Rclone) to expose cloud buckets as Windows network shares.

- **[NFS-Ganesha](https://github.com)**  
  User-space open-source NFSv3/v4 server featuring pluggable FSAL backends for exporting Ceph, Gluster, and object-backed file systems over standard NFS.

- **[Ceph (CephFS & RGW)](https://github.com)**  
  Enterprise-grade open-source unified distributed storage system delivering POSIX-compliant CephFS, S3/Swift object gateways, and RBD block storage.

- **[Alluxio](https://github.com)**  
  Open-source data orchestration and distributed caching gateway accelerating read/write access across S3, GCS, Azure Blob, and HDFS for AI and analytics workloads.

- **[ObjectiveFS / S3Backer](https://github.com)**  
  Open-source FUSE single-file block device backed by Amazon S3, enabling standard local file systems (ext4, XFS, ZFS) to run over cloud object storage.

- **[Garage](https://github.com)**  
  Lightweight, self-hosted, geo-distributed S3-compatible object store written in Rust designed for resilient multi-site edge storage gateways.

- **[Syncthing](https://github.com)**  
  Continuous, decentralized open-source peer-to-peer file synchronization engine ideal for PeerGFS-style multi-office folder replication without central cloud lock-in.

- **[Nextcloud Hub (External Storage & Desktop Virtual Files)](https://github.com)**  
  Self-hosted enterprise file sync and share platform supporting S3 primary/external storage backends and on-demand virtual drive clients for Windows/macOS/Linux.

- **[OpenMediaVault / TrueNAS CORE & SCALE](https://github.com)**  
  Leading open-source NAS operating systems offering native ZFS storage, SMB/NFS shares, and built-in Rclone/S3 cloud sync tasks for hybrid cloud NAS deployments.

### Additional Strong Open-Source Options

- **[VersityGW](https://github.com)** for a high-speed, stateless S3-to-POSIX translation gateway exposing local/shared POSIX file systems over S3 APIs.
- **[Zenko CloudServer](https://github.com)** for an open-source Amazon S3-compatible server enabling multi-cloud object routing and replication across AWS, Azure, and GCP.
- **[Catfs](https://github.com)** for a lightweight open-source caching filesystem written in Rust that layers local SSD caching in front of any slow or cloud-backed mount.
- **[ownCloud Infinite Scale (oCIS)](https://github.com)** for a modern, microservice-based open-source file sync and share platform backed by decomposed S3 object storage.
- **[rclone-webui / RcloneView](https://github.com)** for managing hybrid cloud mounts, bandwidth schedules, and VFS cache metrics through a browser interface.

**Frameworks for building custom systems**: Combine **JuiceFS** or **Mountpoint for Amazon S3** (POSIX object-storage mounting with local NVMe/SSD caching), **Samba + NFS-Ganesha** (SMB/NFS protocol gateway export), **Rclone** (multi-cloud sync & tiering), and **TrueNAS SCALE** (ZFS edge appliance management) for a complete open-source Storage Gateway stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!
