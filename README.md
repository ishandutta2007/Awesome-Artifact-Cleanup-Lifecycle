<p align="center">
  <img src="assets/banner.svg" alt="Awesome Artifact Cleanup & Lifecycle Banner" width="100%"/>
</p>

# Awesome-Artifact-Cleanup-Lifecycle

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## Top Artifact Cleanup & Lifecycle Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Automated Artifact Retention Policies, Registry Garbage Collection, Object Storage ILM Tiering & Container Image Pruning*  

**Last updated: January 2027**



This repository curates the leading **SaaS platforms** and **open-source projects** for **Artifact Cleanup, Retention & Lifecycle Management**. These tools automate **artifact retention policies**, purge stale or untagged **OCI container images** and CI/CD build artifacts, execute **registry garbage collection**, enforce **S3/object-storage ILM cold-tiering**, and drive **FinOps cloud storage cost optimization** without breaking active production dependencies.



**Examples** include JFrog Automated Cleanup and Archival, Sonatype Nexus, Cloudsmith, AWS S3 Lifecycle, Azure Blob Lifecycle, Google Cloud Storage Autoclass, Harbor Retention, GitHub Packages, Backblaze B2, and Wasabi (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, OCI registry tag retention and garbage collection, object-storage Information Lifecycle Management (ILM), Kubernetes node image pruning, and CI/CD artifact reaper scripts — ideal for DevOps engineers, platform architects, FinOps leads, and SRE teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global artifact management, cloud object lifecycle, and container registry market is estimated at **$12B–$18B+ annually** (spanning cloud storage ILM, binary repositories, and DevSecOps registry tooling) and is growing rapidly alongside AI/ML model weights and container proliferation. The sector is **moderately fragmented**, with hyperscalers (AWS, Microsoft Azure, Google Cloud) dominating raw object-storage lifecycle tiering while specialized binary/artifact platforms (JFrog, Sonatype, Cloudsmith) and S3-compatible challengers (Wasabi, Backblaze) compete on multi-cloud governance, FinOps cost predictability, and CI/CD integration.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Azure Blob Storage Lifecycle Management](https://azure.microsoft.com/en-us/products/storage/blobs)** | Rule-based cloud storage policy engine automatically tiering blobs across Hot, Cool, Cold, and Archive tiers or deleting stale snapshots and versions based on last-modified/accessed dates. | `$0.018/GB/mo` (Hot tier) | 5 GB LRS hot storage, 20,000 read & 10,000 write ops/mo (12-mo Free Tier) | `$3.0T+ market cap` (`$245B+ rev`, Microsoft) |
| **[AWS S3 Lifecycle (Intelligent-Tiering & Expiration)](https://aws.amazon.com/s3/)** | Managed cloud object lifecycle engine automating transitions across S3 Standard, Infrequent Access, Glacier Instant/Deep Archive, and scheduled object/multipart expiration. | `$0.023/GB/mo` (S3 Standard) | 5 GB storage, 20,000 GET, 2,000 PUT/mo (12-mo AWS Free Tier) | `$2.3T+ market cap` (`$638B+ rev`, Amazon / AWS) |
| **[AWS ECR Lifecycle Policies](https://aws.amazon.com/ecr/)** | Managed container registry policy engine automating the expiration of untagged images, CI preview tags, and excess image versions based on count or age. | `$0.10/GB/mo` | 500 MB/mo private repo (12-mo Free Tier); 50 GB/mo public | `$2.3T+ market cap` (`$638B+ rev`, Amazon / AWS) |
| **[Google Cloud Storage Autoclass & Object Lifecycle Management](https://cloud.google.com/storage)** | Automated storage class transition and retention service moving infrequently accessed artifacts to Nearline, Coldline, and Archive tiers with rule-based deletion. | `$0.020/GB/mo` (Standard) | 5 GB-months Standard storage, 5,000 Class A & 50,000 Class B ops/mo | `$2.0T+ market cap` (`$350B+ rev`, Alphabet) |
| **[GitHub Packages (Retention & Container Cleanup)](https://github.com/features/packages)** | Integrated package and container registry offering automated cleanup workflows and GitHub Actions (`delete-package-versions`) to prune untagged or outdated GHCR images and packages. | `$0.25/GB/mo` (overages on Pro/Team) | 500 MB storage, 1 GB/mo transfer (Free plan); unlimited for public packages | `$2.0B+ ARR` (GitHub / Microsoft) |
| **[JFrog Automated Cleanup and Archival (Artifactory)](https://jfrog.com)** | Enterprise artifact lifecycle management suite providing policy-based retention rules, cold storage archival tiering, AQL-driven cleanup jobs, and automated binary garbage collection. | `$150/mo` (Pro Cloud, 25 GB included) | 14-day free cloud trial (no permanent free SaaS tier) | `$3.5B+ market cap` (`$428M+ rev`) |
| **[Sonatype Nexus Repository (Pro & Cloud)](https://sonatype.com)** | Universal binary repository manager featuring configurable blob-store cleanup policies, soft/hard delete scheduling, and unused component purging across Maven, npm, Docker, and PyPI. | `$1,950/yr` (Pro Cloud, 25 GB included) | Free Community Edition (self-hosted, up to 40,000 components, 100k req/day) | `$1.5B+ valuation` (`$200M+ ARR`) |
| **[Wasabi Hot Cloud Storage (Bucket Lifecycle Management)](https://wasabi.com)** | S3-compatible cloud storage supporting automated object expiration, noncurrent version cleanup, and incomplete multipart upload pruning. | `$7.99/TB/mo` (1 TB min) | 30-day free trial (100 GB corporate email; 14-day 10 GB personal) | `$1.1B+ valuation` (`$100M+ ARR`) |
| **[Backblaze B2 Lifecycle Rules](https://www.backblaze.com/cloud-storage)** | Cloud object storage lifecycle management enabling automatic hiding, version retention limits, and permanent deletion of historical artifact versions. | `$6.95/TB/mo` | 10 GB storage always free, free egress up to 3x stored data | `$127M+ rev` (Public: BLZE) |
| **[Cloudsmith](https://cloudsmith.com)** | Cloud-native artifact management platform offering automated retention rules by package count, age, or download activity alongside instant storage reclamation. | `$49/mo` (paid tiers) | 500 MB storage, 1 GB/mo bandwidth (Free Core); 50 GB storage, 200 GB/mo for OSS | `$15M+ est. rev` (`$43M+ raised`) |



## 🛠️ Open-Source GitHub Projects

- **[rclone (`rclone delete --min-age`)](https://github.com/rclone/rclone)** [![GitHub_Stars](https://img.shields.io/github/stars/rclone/rclone?style=social&color=white)](https://github.com/rclone/rclone/stargazers)  
  Cross-cloud CLI and sync engine for age-filtered artifact pruning, retention cleanup, and archival synchronization across 70+ storage backends.

- **[MinIO (ILM Lifecycle Management)](https://github.com/minio/minio)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance open-source S3-compatible object store supporting full Information Lifecycle Management (ILM) expiration, version pruning, and automated tiering to remote cold storage.

- **[MLflow Garbage Collection (`mlflow gc`)](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Open-source MLOps registry CLI command that permanently deletes soft-deleted experiment runs, model versions, and orphaned artifact files from backend storage.

- **[Harbor (Tag Retention & Garbage Collection)](https://github.com/goharbor/harbor)** [![GitHub_Stars](https://img.shields.io/github/stars/goharbor/harbor?style=social&color=white)](https://github.com/goharbor/harbor/stargazers)  
  CNCF graduated open-source OCI registry featuring visual tag-retention rule builders (keep N most recent/pulled tags, regex filters), immutable tag protection, and online/offline blob garbage collection.

- **[Ceph RADOS Gateway (RGW Lifecycle)](https://github.com/ceph/ceph)** [![GitHub_Stars](https://img.shields.io/github/stars/ceph/ceph?style=social&color=white)](https://github.com/ceph/ceph/stargazers)  
  Petabyte-scale distributed open-source storage platform implementing S3-compatible bucket lifecycle policies for automated object expiration and multi-tier storage transitions.

- **[DVC Garbage Collection (`dvc gc`)](https://github.com/iterative/dvc)** [![GitHub_Stars](https://img.shields.io/github/stars/iterative/dvc?style=social&color=white)](https://github.com/iterative/dvc/stargazers)  
  Open-source dataset and ML model versioning CLI featuring workspace- and branch-aware garbage collection to purge unused cached data files from local and S3/GCS remotes.

- **[Skopeo](https://github.com/containers/skopeo)** [![GitHub_Stars](https://img.shields.io/github/stars/containers/skopeo?style=social&color=white)](https://github.com/containers/skopeo/stargazers)  
  Open-source command-line utility for inspecting remote container image metadata, creation timestamps, and deleting obsolete tags across registries without pulling layers locally.

- **[CNCF Distribution (`registry garbage-collect`)](https://github.com/distribution/distribution)** [![GitHub_Stars](https://img.shields.io/github/stars/distribution/distribution?style=social&color=white)](https://github.com/distribution/distribution/stargazers)  
  Official open-source OCI Distribution reference registry featuring built-in mark-and-sweep garbage collection (`garbage-collect --delete-unreferenced`) to reclaim unreferenced image layers.

- **[Crane (`go-containerregistry`)](https://github.com/google/go-containerregistry)** [![GitHub_Stars](https://img.shields.io/github/stars/google/go-containerregistry?style=social&color=white)](https://github.com/google/go-containerregistry/stargazers)  
  Google's fast, dependency-free open-source CLI and Go library for inspecting, mutating, and deleting stale OCI manifests and tags in automated CI/CD cleanup pipelines.

- **[Zot Registry (Retention & GC)](https://github.com/project-zot/zot)** [![GitHub_Stars](https://img.shields.io/github/stars/project-zot/zot?style=social&color=white)](https://github.com/project-zot/zot/stargazers)  
  Vendor-neutral, OCI-native open-source container and artifact registry featuring built-in configurable tag retention policies and background blob garbage collection.

- **[Curator (Elasticsearch / OpenSearch ILM)](https://github.com/elastic/curator)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/curator?style=social&color=white)](https://github.com/elastic/curator/stargazers)  
  Automated index and log-artifact rollover, warm/cold tiering, and retention deletion CLI for Elasticsearch and OpenSearch clusters.

- **[Sonatype Nexus Repository OSS](https://github.com/sonatype/nexus-public)** [![GitHub_Stars](https://img.shields.io/github/stars/sonatype/nexus-public?style=social&color=white)](https://github.com/sonatype/nexus-public/stargazers)  
  Open-source universal repository manager supporting scheduled cleanup policies by last-downloaded date, published age, and regex patterns paired with Compact Blob Store tasks.

- **[Regclient (`regctl`)](https://github.com/regclient/regclient)** [![GitHub_Stars](https://img.shields.io/github/stars/regclient/regclient?style=social&color=white)](https://github.com/regclient/regclient/stargazers)  
  Versatile open-source OCI registry CLI and Go library enabling declarative, policy-driven image cleanup, tag pruning, and manifest deletion across Docker Registry, Harbor, Zot, and GHCR.

- **[Pulp Project (Retention & Orphan Cleanup)](https://github.com/pulp/pulpcore)** [![GitHub_Stars](https://img.shields.io/github/stars/pulp/pulpcore?style=social&color=white)](https://github.com/pulp/pulpcore/stargazers)  
  Scalable open-source artifact repository manager featuring version retention limits (`retain_repo_versions`) and automated orphan artifact/chunk cleanup tasks.

- **[Eraser (CNCF Kubernetes Image Pruner)](https://github.com/eraser-dev/eraser)** [![GitHub_Stars](https://img.shields.io/github/stars/eraser-dev/eraser?style=social&color=white)](https://github.com/eraser-dev/eraser/stargazers)  
  CNCF open-source Kubernetes utility that automatically cleans up non-running, stale, or vulnerable container images from worker node disks to prevent `DiskPressure` evictions.

### 🌱 Additional Strong Open-Source Options

- **[GitLab Container Registry Garbage Collector](https://gitlab.com/gitlab-org/container-registry)** for online, zero-downtime OCI metadata database garbage collection in self-hosted GitLab deployments.
- **[OpenShift / Kubernetes Image Pruner (`oc adm prune`)](https://docs.openshift.com/container-platform/latest/applications/pruning-objects.html)** for correlating active Pods, Deployments, and ImageStreams to safely prune unreferenced container images.



**Frameworks for building custom systems**: Combine **Harbor** or **Zot** (registry-native retention & GC) with **Regclient (`regctl`)** (custom cross-registry pruning rules), **Eraser** (Kubernetes node image cleanup), **MinIO ILM** (S3 object expiration & cold tiering), and **DVC / MLflow GC** (AI dataset & model pruning) for end-to-end automated artifact lifecycle management.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer

This list is for informational purposes only. Pricing, free tier limits, and company metrics are subject to change—always verify on the official vendor or project pages.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Artifact-Cleanup-Lifecycle&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Artifact-Cleanup-Lifecycle&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Artifact-Cleanup-Lifecycle**! If you found this curated list helpful, please consider **starring ⭐, forking 🍴, and sharing** the repository with your DevOps, Platform, and FinOps peers.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ff69b4?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)
