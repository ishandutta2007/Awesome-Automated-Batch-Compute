# Awesome-Automated-Batch-Compute

# Awesome Automated Batch Compute [![Awesome](https://awesome.re)](https://awesome.re)



Top Automated Batch Compute (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source automated batch compute software, distributed compute & serverless execution frameworks (Ray / Dask / Apache Spark alternatives), workflow & data pipeline orchestrators (Airflow / Dagster / Prefect / Kestra alternatives), Kubernetes batch job schedulers & autoscalers (Volcano / Kueue / Karpenter alternatives), HPC workload managers, and commercial SaaS batch compute platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Distributed Data & AI Batch Compute Engines (Spark / Ray / Dask Alternatives)](#distributed-data--ai-batch-compute-engines-spark--ray--dask-alternatives)

  - [Workflow & Batch Pipeline Orchestrators (Airflow / Dagster / Prefect / Kestra)](#workflow--batch-pipeline-orchestrators-airflow--dagster--prefect--kestra)

  - [Kubernetes Batch Job Schedulers, Queues & Cluster Autoscalers (AWS Batch Alternatives)](#kubernetes-batch-job-schedulers-queues--cluster-autoscalers-aws-batch-alternatives)

  - [Serverless Function & Container Batch Runtimes (Modal Alternatives)](#serverless-function--container-batch-runtimes-modal-alternatives)

  - [HPC Cluster Workload Managers & Distributed Task Queues](#hpc-cluster-workload-managers--distributed-task-queues)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Distributed Data & AI Batch Compute Engines (Spark / Ray / Dask Alternatives)



* [Apache Spark](https://apache.org) - Industry-standard open-source unified analytics and distributed batch processing engine for large-scale ETL, SQL, and machine learning workloads. ([Source Code](https://github.com))

* [Ray](https://ray.io) - Open-source unified compute framework for scaling Python and AI batch workloads, distributed inference (Ray Data), and parallel tasks across clusters. ([Source Code](https://github.com))

* [Dask](https://dask.org) - Flexible open-source Python library for parallel computing and distributed batch processing across Pandas, NumPy, and scikit-learn pipelines. ([Source Code](https://github.com))

* [Apache Flink](https://apache.org) - Distributed processing engine supporting both unified bounded batch processing and unbounded stream computations at massive scale. ([Source Code](https://github.com))

* [Apache Beam](https://apache.org) - Unified open-source programming model for defining and executing parallel batch and streaming data processing pipelines across Spark, Flink, and Dataflow. ([Source Code](https://github.com))

* [Apache Trino](https://trino.io) - Fast distributed SQL query engine engineered for interactive and heavy batch analytical queries across petabyte-scale data lakes. ([Source Code](https://github.com))

* [Daft](https://getdaft.io) - High-performance open-source distributed Python dataframe engine written in Rust for multimodal AI and large-scale batch data processing. ([Source Code](https://github.com))



### Workflow & Batch Pipeline Orchestrators (Airflow / Dagster / Prefect / Kestra)



* [Apache Airflow](https://apache.org) - Leading open-source platform to programmatically author, schedule, and monitor complex batch data pipelines as Directed Acyclic Graphs (DAGs). ([Source Code](https://github.com))

* [Dagster](https://dagster.io) - Asset-centric open-source data orchestrator built for developing, testing, and observing scheduled batch pipelines and ML workflows. ([Source Code](https://github.com))

* [Prefect](https://prefect.io) - Modern open-source Python workflow orchestration engine turning standard Python functions into observable, resilient batch jobs with automatic retries. ([Source Code](https://github.com))

* [Kestra](https://kestra.io) - Infinitely scalable, declarative YAML-based open-source orchestration and scheduling platform for event-driven and scheduled batch workloads. ([Source Code](https://github.com))

* [Argo Workflows](https://github.io) - CNCF graduated open-source container-native workflow engine for orchestrating parallel batch jobs and DAGs on Kubernetes. ([Source Code](https://github.com))

* [Flyte](https://flyte.org) - Infinitely scalable, type-safe open-source workflow orchestration platform engineered for mission-critical batch data and ML pipelines. ([Source Code](https://github.com))

* [Mage](https://mage.ai) - Modern open-source hybrid data pipeline tool and notebook-style batch orchestrator for transforming and integrating data. ([Source Code](https://github.com))



### Kubernetes Batch Job Schedulers, Queues & Cluster Autoscalers (AWS Batch Alternatives)



* [Kueue](https://k8s.io) - Official Kubernetes-native job queueing system managing quotas, fair sharing, preemption, and multi-cluster batch scheduling for GPUs and CPUs. ([Source Code](https://github.com))

* [Volcano](https://volcano.sh) - CNCF open-source Kubernetes batch scheduling system engineered for high-performance AI, big data (Spark/Ray), and HPC gang scheduling. ([Source Code](https://github.com))

* [Karpenter](https://karpenter.sh) - Open-source, high-performance Kubernetes node autoscaler that rapidly provisions right-sized spot/on-demand instances for bursty batch jobs and scales them down when idle. ([Source Code](https://github.com))

* [KEDA (Kubernetes Event-driven Autoscaling)](https://keda.sh) - CNCF open-source event-driven autoscaler supporting Kubernetes ScaledJobs to spawn ephemeral batch worker pods from queue depth. ([Source Code](https://github.com))

* [Apache YuniKorn](https://apache.org) - Light-weight, universal open-source resource scheduler for container orchestrator systems optimized for multi-tenant batch and big data workloads. ([Source Code](https://github.com))

* [Armada](https://armadaproject.io) - CNCF open-source multi-cluster batch job meta-scheduler capable of queuing and dispatching hundreds of thousands of jobs across Kubernetes clusters. ([Source Code](https://github.com))



### Serverless Function & Container Batch Runtimes (Modal Alternatives)



* [SkyPilot](https://readthedocs.io) - Open-source framework for running AI and batch compute jobs on any cloud (AWS, GCP, Azure, Lambda, Kubernetes) with automatic spot recovery and cost optimization. ([Source Code](https://github.com))

* [OpenFaaS](https://openfaas.com) - Open-source serverless functions framework supporting asynchronous background batch queues on Kubernetes. ([Source Code](https://github.com))

* [Knative](https://knative.dev) - CNCF open-source Kubernetes-based platform to deploy and manage modern serverless, scale-to-zero containers and event-driven batch tasks. ([Source Code](https://github.com))



### HPC Cluster Workload Managers & Distributed Task Queues



* [Slurm Workload Manager](https://schedmd.com) - Industry-standard open-source, fault-tolerant, and highly scalable cluster management and batch job scheduling system for large Linux and GPU clusters. ([Source Code](https://github.com))

* [HashiCorp Nomad](https://nomadproject.io) - Simple, flexible open-source workload orchestrator capable of scheduling containerized, VM, and standalone batch binaries at massive scale. ([Source Code](https://github.com))

* [Celery](https://celeryq.dev) - Battle-tested open-source distributed task queue for Python supporting scheduled periodic batch jobs, retries, and worker scaling. ([Source Code](https://github.com))

* [Temporal](https://temporal.io) - Open-source durable execution platform for running fault-tolerant, long-running distributed batch workflows with automatic state recovery. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms

### Sector Overview & Market Dynamics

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
