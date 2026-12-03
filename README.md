<div align="center">

![Awesome Automated Batch Compute Banner](./assets/banner.svg)

# 🚀 Awesome Automated Batch Compute [![Awesome](https://awesome.re/badge.svg)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a><a href="https://github.com/ishandutta2007/Awesome-Automated-Batch-Compute/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Automated-Batch-Compute?style=flat-square" alt="GitHub_Stars"/></a><a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

**Top Automated Batch Compute (Open-Source & SaaS)** 🌟 *Star this repository if you find it useful!* 🌟

A curated, SEO-friendly directory of the best open-source **automated batch compute** software, **distributed compute & serverless execution frameworks** (Apache Spark, Ray, Dask, Polars alternatives), **workflow & data pipeline orchestrators** (Apache Airflow, Dagster, Prefect, Kestra, Windmill), **Kubernetes batch job schedulers & autoscalers** (Kueue, Volcano, Karpenter, KEDA), **HPC workload managers**, and **commercial SaaS batch compute platforms**.

</div>

---

## 📑 Contents

- [🛠️ Open-Source Software](#️-open-source-software)
  - [⚡ Distributed Data & AI Batch Compute Engines (Spark / Ray / Dask Alternatives)](#-distributed-data--ai-batch-compute-engines-spark--ray--dask-alternatives)
  - [🔄 Workflow & Batch Pipeline Orchestrators (Airflow / Dagster / Prefect / Kestra)](#-workflow--batch-pipeline-orchestrators-airflow--dagster--prefect--kestra)
  - [☸️ Kubernetes Batch Job Schedulers, Queues & Cluster Autoscalers (AWS Batch Alternatives)](#️-kubernetes-batch-job-schedulers-queues--cluster-autoscalers-aws-batch-alternatives)
  - [🚀 Serverless Function & Container Batch Runtimes (Modal Alternatives)](#-serverless-function--container-batch-runtimes-modal-alternatives)
  - [🖥️ HPC Cluster Workload Managers & Distributed Task Queues](#️-hpc-cluster-workload-managers--distributed-task-queues)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
  - [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🛠️ Open-Source Software

### ⚡ Distributed Data & AI Batch Compute Engines (Spark / Ray / Dask Alternatives)

* **[Apache Spark](https://spark.apache.org)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers) - Industry-standard open-source unified analytics and distributed batch processing engine for large-scale ETL, SQL, and machine learning workloads. ([Source Code](https://github.com/apache/spark))
* **[Ray](https://ray.io)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers) - Open-source unified compute framework for scaling Python and AI batch workloads, distributed inference (Ray Data), and parallel tasks across clusters. ([Source Code](https://github.com/ray-project/ray))
* **[Polars](https://pola.rs)** [![GitHub_Stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers) - Lightning-fast DataFrame library written in Rust with Apache Arrow columnar memory, lazy evaluation, and streaming/batch execution. ([Source Code](https://github.com/pola-rs/polars))
* **[Apache Flink](https://flink.apache.org)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers) - Distributed processing engine supporting both unified bounded batch processing and unbounded stream computations at massive scale. ([Source Code](https://github.com/apache/flink))
* **[Dask](https://dask.org)** [![GitHub_Stars](https://img.shields.io/github/stars/dask/dask?style=social&color=white)](https://github.com/dask/dask/stargazers) - Flexible open-source Python library for parallel computing and distributed batch processing across Pandas, NumPy, and scikit-learn pipelines. ([Source Code](https://github.com/dask/dask))
* **[Apache Trino](https://trino.io)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers) - Fast distributed SQL query engine engineered for interactive and heavy batch analytical queries across petabyte-scale data lakes. ([Source Code](https://github.com/trinodb/trino))
* **[Apache Beam](https://beam.apache.org)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/beam?style=social&color=white)](https://github.com/apache/beam/stargazers) - Unified open-source programming model for defining and executing parallel batch and streaming data processing pipelines across Spark, Flink, and Dataflow. ([Source Code](https://github.com/apache/beam))
* **[Daft](https://getdaft.io)** [![GitHub_Stars](https://img.shields.io/github/stars/Eventual-Inc/Daft?style=social&color=white)](https://github.com/Eventual-Inc/Daft/stargazers) - High-performance open-source distributed Python dataframe engine written in Rust for multimodal AI and large-scale batch data processing. ([Source Code](https://github.com/Eventual-Inc/Daft))

### 🔄 Workflow & Batch Pipeline Orchestrators (Airflow / Dagster / Prefect / Kestra)

* **[Apache Airflow](https://airflow.apache.org)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers) - Leading open-source platform to programmatically author, schedule, and monitor complex batch data pipelines as Directed Acyclic Graphs (DAGs). ([Source Code](https://github.com/apache/airflow))
* **[Kestra](https://kestra.io)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers) - Infinitely scalable, declarative YAML-based open-source orchestration and scheduling platform for event-driven and scheduled batch workloads. ([Source Code](https://github.com/kestra-io/kestra))
* **[Prefect](https://prefect.io)** [![GitHub_Stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers) - Modern open-source Python workflow orchestration engine turning standard Python functions into observable, resilient batch jobs with automatic retries. ([Source Code](https://github.com/PrefectHQ/prefect))
* **[Windmill](https://windmill.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white)](https://github.com/windmill-labs/windmill/stargazers) - Open-source developer platform and workflow engine to turn scripts into auto-scaled batch jobs, DAGs, and internal tools. ([Source Code](https://github.com/windmill-labs/windmill))
* **[Argo Workflows](https://argoproj.github.io/workflows/)** [![GitHub_Stars](https://img.shields.io/github/stars/argoproj/argo-workflows?style=social&color=white)](https://github.com/argoproj/argo-workflows/stargazers) - CNCF graduated open-source container-native workflow engine for orchestrating parallel batch jobs and DAGs on Kubernetes. ([Source Code](https://github.com/argoproj/argo-workflows))
* **[Dagster](https://dagster.io)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers) - Asset-centric open-source data orchestrator built for developing, testing, and observing scheduled batch pipelines and ML workflows. ([Source Code](https://github.com/dagster-io/dagster))
* **[Apache DolphinScheduler](https://dolphinscheduler.apache.org)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/dolphinscheduler?style=social&color=white)](https://github.com/apache/dolphinscheduler/stargazers) - Distributed and extensible open-source workflow scheduler platform with visual DAGs for big data batch pipelines. ([Source Code](https://github.com/apache/dolphinscheduler))
* **[Metaflow](https://metaflow.org)** [![GitHub_Stars](https://img.shields.io/github/stars/Netflix/metaflow?style=social&color=white)](https://github.com/Netflix/metaflow/stargazers) - Human-friendly Python framework originally built at Netflix for designing, scaling, and deploying data science and batch ML pipelines. ([Source Code](https://github.com/Netflix/metaflow))
* **[Mage](https://mage.ai)** [![GitHub_Stars](https://img.shields.io/github/stars/mage-ai/mage-ai?style=social&color=white)](https://github.com/mage-ai/mage-ai/stargazers) - Modern open-source hybrid data pipeline tool and notebook-style batch orchestrator for transforming and integrating data. ([Source Code](https://github.com/mage-ai/mage-ai))
* **[Flyte](https://flyte.org)** [![GitHub_Stars](https://img.shields.io/github/stars/flyteorg/flyte?style=social&color=white)](https://github.com/flyteorg/flyte/stargazers) - Infinitely scalable, type-safe open-source workflow orchestration platform engineered for mission-critical batch data and ML pipelines. ([Source Code](https://github.com/flyteorg/flyte))

### ☸️ Kubernetes Batch Job Schedulers, Queues & Cluster Autoscalers (AWS Batch Alternatives)

* **[KEDA (Kubernetes Event-driven Autoscaling)](https://keda.sh)** [![GitHub_Stars](https://img.shields.io/github/stars/kedacore/keda?style=social&color=white)](https://github.com/kedacore/keda/stargazers) - CNCF open-source event-driven autoscaler supporting Kubernetes ScaledJobs to spawn ephemeral batch worker pods from queue depth. ([Source Code](https://github.com/kedacore/keda))
* **[Volcano](https://volcano.sh)** [![GitHub_Stars](https://img.shields.io/github/stars/volcano-sh/volcano?style=social&color=white)](https://github.com/volcano-sh/volcano/stargazers) - CNCF open-source Kubernetes batch scheduling system engineered for high-performance AI, big data (Spark/Ray), and HPC gang scheduling. ([Source Code](https://github.com/volcano-sh/volcano))
* **[Kueue](https://kueue.sigs.k8s.io)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes-sigs/kueue?style=social&color=white)](https://github.com/kubernetes-sigs/kueue/stargazers) - Official Kubernetes-native job queueing system managing quotas, fair sharing, preemption, and multi-cluster batch scheduling for GPUs and CPUs. ([Source Code](https://github.com/kubernetes-sigs/kueue))
* **[Karpenter](https://karpenter.sh)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes-sigs/karpenter?style=social&color=white)](https://github.com/kubernetes-sigs/karpenter/stargazers) - Open-source, high-performance Kubernetes node autoscaler that rapidly provisions right-sized spot/on-demand instances for bursty batch jobs and scales them down when idle. ([Source Code](https://github.com/kubernetes-sigs/karpenter))
* **[Apache YuniKorn](https://yunikorn.apache.org)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/yunikorn-core?style=social&color=white)](https://github.com/apache/yunikorn-core/stargazers) - Light-weight, universal open-source resource scheduler for container orchestrator systems optimized for multi-tenant batch and big data workloads. ([Source Code](https://github.com/apache/yunikorn-core))
* **[Armada](https://armadaproject.io)** [![GitHub_Stars](https://img.shields.io/github/stars/armadaproject/armada?style=social&color=white)](https://github.com/armadaproject/armada/stargazers) - CNCF open-source multi-cluster batch job meta-scheduler capable of queuing and dispatching hundreds of thousands of jobs across Kubernetes clusters. ([Source Code](https://github.com/armadaproject/armada))

### 🚀 Serverless Function & Container Batch Runtimes (Modal Alternatives)

* **[OpenFaaS](https://openfaas.com)** [![GitHub_Stars](https://img.shields.io/github/stars/openfaas/faas?style=social&color=white)](https://github.com/openfaas/faas/stargazers) - Open-source serverless functions framework supporting asynchronous background batch queues on Kubernetes. ([Source Code](https://github.com/openfaas/faas))
* **[SkyPilot](https://skypilot.readthedocs.io)** [![GitHub_Stars](https://img.shields.io/github/stars/skypilot-org/skypilot?style=social&color=white)](https://github.com/skypilot-org/skypilot/stargazers) - Open-source framework for running AI and batch compute jobs on any cloud (AWS, GCP, Azure, Lambda, Kubernetes) with automatic spot recovery and cost optimization. ([Source Code](https://github.com/skypilot-org/skypilot))
* **[Knative](https://knative.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/knative/serving?style=social&color=white)](https://github.com/knative/serving/stargazers) - CNCF open-source Kubernetes-based platform to deploy and manage modern serverless, scale-to-zero containers and event-driven batch tasks. ([Source Code](https://github.com/knative/serving))

### 🖥️ HPC Cluster Workload Managers & Distributed Task Queues

* **[Celery](https://celeryq.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/celery/celery?style=social&color=white)](https://github.com/celery/celery/stargazers) - Battle-tested open-source distributed task queue for Python supporting scheduled periodic batch jobs, retries, and worker scaling. ([Source Code](https://github.com/celery/celery))
* **[Temporal](https://temporal.io)** [![GitHub_Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers) - Open-source durable execution platform for running fault-tolerant, long-running distributed batch workflows with automatic state recovery. ([Source Code](https://github.com/temporalio/temporal))
* **[HashiCorp Nomad](https://nomadproject.io)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/nomad?style=social&color=white)](https://github.com/hashicorp/nomad/stargazers) - Simple, flexible open-source workload orchestrator capable of scheduling containerized, VM, and standalone batch binaries at massive scale. ([Source Code](https://github.com/hashicorp/nomad))
* **[Hatchet](https://hatchet.run)** [![GitHub_Stars](https://img.shields.io/github/stars/hatchet-dev/hatchet?style=social&color=white)](https://github.com/hatchet-dev/hatchet/stargazers) - Distributed, fault-tolerant task queue and workflow engine built for high-throughput background jobs and AI batch workloads. ([Source Code](https://github.com/hatchet-dev/hatchet))
* **[Slurm Workload Manager](https://slurm.schedmd.com)** [![GitHub_Stars](https://img.shields.io/github/stars/SchedMD/slurm?style=social&color=white)](https://github.com/SchedMD/slurm/stargazers) - Industry-standard open-source, fault-tolerant, and highly scalable cluster management and batch job scheduling system for large Linux and GPU clusters. ([Source Code](https://github.com/SchedMD/slurm))

---

## ☁️ SaaS / Hosted Platforms

### 📊 Sector Overview & Market Dynamics

The global cloud batch processing and distributed compute market is estimated at **$2.1B–$2.5B** for Batch-as-a-Service (BPaaS) and **$6.1B–$9.1B** for distributed cloud computing in 2026, growing rapidly alongside AI model training and data pipeline automation. The sector is **moderately concentrated** at the infrastructure layer—dominated by hyperscalers (AWS, Google Cloud) and category leaders like Databricks—while remaining **fragmented** at the developer-experience and specialized orchestration layer (e.g., Modal, Anyscale, Astronomer, Coiled).

| Platform | Description | Pricing | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [AWS Batch](https://amazon.com) | Fully managed cloud-native batch scheduler that dynamically provisions optimal compute resources (EC2 Spot/On-Demand and AWS Fargate) based on job volume. | $0 orchestration fee; pay for underlying compute (Fargate starts ~$0.04048/vCPU-hr + $0.004445/GB-hr, 1-min minimum) | No perpetual free tier for Fargate/Batch; 20 GB ephemeral storage free per Fargate task; new AWS accounts receive promotional trial credits | Amazon/AWS (~$2T+ market cap; $100B+ AWS ARR) |
| [Amazon EMR & EMR Serverless](https://amazon.com) | Managed cloud big data platform for running auto-scaling Apache Spark, Hive, Presto, and Trino batch clusters without managing servers. | EMR Serverless starts at ~$0.052/vCPU-hr + ~$0.005/GB-hr (1-min minimum, no cluster management fee) | No perpetual free tier; new AWS accounts can use introductory promotional trial credits | Amazon/AWS (~$2T+ market cap; $100B+ AWS ARR) |
| [Google Cloud Dataproc & Cloud Batch](https://google.com) | Fully managed, auto-scaling cloud service for running Apache Spark/Hadoop batch jobs and containerized HPC/batch workloads on GCP. | Cloud Batch: $0 orchestration fee (pay for Compute Engine VMs); Dataproc: $0.010/vCPU-hr management fee + VM/disk costs | No perpetual free tier; new GCP customers receive $300 in free trial credits valid for 90 days | Alphabet/Google (~$2T+ market cap; $40B+ GCP ARR) |
| [Databricks Job Compute & Workflows](https://databricks.com) | Fully managed, ephemeral auto-scaling Spark and serverless compute clusters provisioned automatically for scheduled ETL, SQL, and AI batch pipelines. | Classic Jobs Compute starts at $0.15/DBU (+ cloud VM costs); Serverless Jobs start at $0.35/DBU | Commercial Free Trial: 14 days with $400 in credits. Free Edition (personal/non-commercial): permanent free tier, serverless-only, max 5 concurrent job tasks | $190B valuation ($7B+ ARR) |
| [Modal](https://modal.com) | Serverless cloud compute platform enabling Python developers to run GPU/CPU batch jobs, parallel maps, and scheduled functions in seconds with zero infrastructure config. | Per-second billing: $0.0000131/core-sec ($0.0472/core-hr), $0.00000222/GiB-sec, GPUs from ~$0.59/hr (T4) to $3.95/hr (H100); Team plan $250/mo | Starter Tier: $0/mo base + $30/mo in free compute credits, 3 workspace seats, 100 concurrent containers, 10 GPU concurrency, 1-day log retention | $15.75B valuation ($1B ARR) |
| [Anyscale](https://anyscale.com) | Managed cloud platform built by the creators of Ray offering auto-scaling Ray Jobs, distributed batch inference, and spot-instance fault tolerance. | Metered hourly compute billing based on CPU/GPU node types (T4, L4, A10G, A100, H-series) with $0 fixed monthly base fee | $100 in starting trial credits for new accounts to test hosted or BYOC Ray workloads | $1.65B acquisition valuation (~$100M ARR) |
| [Astronomer (Astro)](https://astronomer.io) | Commercial cloud platform built on Apache Airflow providing managed deployment, auto-scaling workers, observability, and enterprise governance for batch pipelines. | Hourly usage-based: Developer deployments start at $0.35/hr ($0.42/hr Team) + worker compute starting at $0.13/hr | 14-day free trial with $20 in credits, limited to 1 workspace, 1 deployment, and smaller worker sizes | $775M valuation (150%+ YoY ARR growth) |
| [Coiled](https://coiled.io) | Cloud-hosted serverless compute platform built by the creators of Dask for running scalable Python, Dask, and batch processing jobs on AWS, GCP, and Azure. | Basic plan starts at $100/mo ($100 usage allowance, 2 seats); extra CPU-hours at $0.05/hr (+ underlying cloud VM costs) | Free Tier: $25/mo in platform usage (500 CPU-hours at $0.05/hr), 1 seat, 1 workspace, hard stop at limit (no overages) | ~$1.9M est. annual revenue ($26M raised) |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Automated-Batch-Compute&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Automated-Batch-Compute&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Automated Batch Compute**! 🙏

If this curated list helped you discover a new batch compute engine, orchestrator, or cloud platform:
- ⭐ **Star** this repository to help others find it
- 🍴 **Fork** it to customize your own stack
- 📢 **Share** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing curation and open-source work!

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request to add new open-source or SaaS batch compute tools, update Stars_Counts, or improve descriptions.

## 📄 License

This repository is licensed under the MIT License.
