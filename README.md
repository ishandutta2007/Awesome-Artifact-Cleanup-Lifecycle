# Awesome-Artifact-Cleanup-Lifecycle

## Top Artifact Cleanup & Lifecycle Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Automated Artifact Retention Policies, Registry Garbage Collection, Object Storage ILM Tiering & Container Image Pruning*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Artifact Cleanup & Lifecycle**. These tools automate retention policies, purge stale or untagged container images and CI build artifacts, run registry garbage collection, enforce cold-storage archival tiering, and reclaim disk and cloud storage costs without breaking active production dependencies.



**Examples** include JFrog Automated Cleanup and Archival, Sonatype Nexus, Cloudsmith, AWS S3 Lifecycle, Azure Blob Lifecycle, Google Cloud Storage Autoclass, Harbor Retention, GitHub Packages, Backblaze B2, and Wasabi (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, OCI registry tag retention and garbage collection, object-storage Information Lifecycle Management (ILM), Kubernetes node image pruning, and CI/CD artifact reaper scripts — ideal for DevOps engineers, platform architects, FinOps leads, and SRE teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global artifact management, cloud object lifecycle, and container registry market is estimated at **$12B–$18B+ annually** (spanning cloud storage ILM, binary repositories, and DevSecOps registry tooling) and is growing rapidly alongside AI/ML model weights and container proliferation. The sector is **moderately fragmented**, with hyperscalers (AWS, Microsoft Azure, Google Cloud) dominating raw object-storage lifecycle tiering while specialized binary/artifact platforms (JFrog, Sonatype, Cloudsmith) and S3-compatible challengers (Wasabi, Backblaze) compete on multi-cloud governance, FinOps cost predictability, and CI/CD integration.

## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[Harbor (Tag Retention & Garbage Collection)](https://github.com)**  

  CNCF graduated open-source OCI registry featuring visual tag-retention rule builders (keep N most recent/pulled tags, regex filters), immutable tag protection, and online/offline blob garbage collection.



- **[MinIO (ILM Lifecycle Management)](https://github.com)**  

  High-performance open-source S3-compatible object store supporting full Information Lifecycle Management (ILM) expiration, version pruning, and automated tiering to remote cold storage.



- **[Regclient (`regctl`)](https://github.com)**  

  Versatile open-source OCI registry CLI and Go library enabling declarative, policy-driven image cleanup, tag pruning, and manifest deletion across Docker Registry, Harbor, Zot, and GHCR.



- **[CNCF Distribution (`registry garbage-collect`)](https://github.com)**  

  Official open-source OCI Distribution reference registry featuring built-in mark-and-sweep garbage collection (`garbage-collect --delete-unreferenced`) to reclaim unreferenced image layers.



- **[Zot Registry (Retention & GC)](https://github.com)**  

  Vendor-neutral, OCI-native open-source container and artifact registry featuring built-in configurable tag retention policies and background blob garbage collection.



- **[Sonatype Nexus Repository OSS](https://github.com)**  

  Open-source universal repository manager supporting scheduled cleanup policies by last-downloaded date, published age, and regex patterns paired with Compact Blob Store tasks.



- **[OpenShift / Kubernetes Image Pruner (`oc adm prune`)](https://github.com)**  

  Open-source cluster administration tooling that correlates active Pods, Deployments, and ImageStreams to safely prune unreferenced container images from registries and nodes.



- **[kube-fledged / Eraser (CNCF)](https://github.com)**  

  CNCF open-source Kubernetes utility that automatically cleans up non-running, stale, or vulnerable container images from worker node disks to prevent `DiskPressure` evictions.



- **[Crane (`go-containerregistry`)](https://github.com)**  

  Google's fast, dependency-free open-source CLI and Go library for inspecting, mutating, and deleting stale OCI manifests and tags in automated CI/CD cleanup pipelines.



- **[Skopeo](https://github.com)**  

  Open-source command-line utility for inspecting remote container image metadata, creation timestamps, and deleting obsolete tags across registries without pulling layers locally.



- **[Pulp Project (Retention & Orphan Cleanup)](https://github.com)**  

  Scalable open-source artifact repository manager featuring version retention limits (`retain_repo_versions`) and automated orphan artifact/chunk cleanup tasks.



- **[DVC Garbage Collection (`dvc gc`)](https://github.com)**  

  Open-source dataset and ML model versioning CLI featuring workspace- and branch-aware garbage collection to purge unused cached data files from local and S3/GCS remotes.



- **[MLflow Garbage Collection (`mlflow gc`)](https://github.com)**  

  Open-source MLOps registry CLI command that permanently deletes soft-deleted experiment runs, model versions, and orphaned artifact files from backend storage.



- **[Ceph RADOS Gateway (RGW Lifecycle)](https://github.com)**  

  Petabyte-scale distributed open-source storage platform implementing S3-compatible bucket lifecycle policies for automated object expiration and multi-tier storage transitions.



- **[Garage (S3 Lifecycle & Compaction)](https://github.com)**  

  Lightweight, self-hosted, geo-distributed open-source S3 object store supporting bucket lifecycle expiration rules and automated background storage compaction.



- **[Actions Artifact Cleaner / GitHub Actions Cleanup](https://github.com)**  

  Popular open-source GitHub Action and API automation pattern for purging intermediate CI build artifacts immediately after workflow completion to stay within storage quotas.



### Additional Strong Open-Source Options



- **[rclone (`rclone delete --min-age`)](https://github.com)** for cross-cloud, age-filtered artifact pruning and archival synchronization across 70+ storage backends.

- **[Curator (OpenSearch / Elasticsearch ILM)](https://github.com)** for automated index and log-artifact rollover, warm/cold tiering, and retention deletion.

- **[GitLab Container Registry Garbage Collector](https://gitlab.com)** for online, zero-downtime OCI metadata database garbage collection in self-hosted GitLab deployments.

- **[nexus-cli / nexus3-cli](https://github.com)** for scripted Python and CLI cleanup of outdated snapshot builds and matching artifact patterns in Nexus OSS.

- **[Docker Registry Cleaner (`docker-registry-gc`)](https://github.com)** for lightweight cron-friendly scripts removing old tags while preserving currently deployed digests.



**Frameworks for building custom systems**: Combine **Harbor** or **Zot** (registry-native retention & GC) with **Regclient (`regctl`)** (custom cross-registry pruning rules), **Eraser** (Kubernetes node image cleanup), **MinIO ILM** (S3 object expiration & cold tiering), and **DVC / MLflow GC** (AI dataset & model pruning) for end-to-end automated artifact lifecycle management.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer
