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

* [Databricks Job Compute & Workflows](https://databricks.com) - Fully managed, ephemeral auto-scaling Spark and serverless compute clusters provisioned automatically for scheduled ETL, SQL, and AI batch pipelines.
* [AWS Batch](https://amazon.com) - Fully managed cloud-native batch scheduler that dynamically provisions optimal compute resources (EC2 Spot/On-Demand and AWS Fargate) based on job volume.
* [Modal](https://modal.com) - Serverless cloud compute platform enabling Python developers to run GPU/CPU batch jobs, parallel maps, and scheduled functions in seconds with zero infrastructure config.
* [Coiled](https://coiled.io) - Cloud-hosted serverless compute platform built by the creators of Dask for running scalable Python, Dask, and batch processing jobs on AWS, GCP, and Azure.
* [Anyscale](https://anyscale.com) - Managed cloud platform built by the creators of Ray offering auto-scaling Ray Jobs, distributed batch inference, and spot-instance fault tolerance.
* [Amazon EMR & EMR Serverless](https://amazon.com) - Managed cloud big data platform for running auto-scaling Apache Spark, Hive, Presto, and Trino batch clusters without managing servers.
* [Google Cloud Dataproc & Cloud Batch](https://google.com) - Fully managed, auto-scaling cloud service for running Apache Spark/Hadoop batch jobs and containerized HPC/batch workloads on GCP.
* [Astronomer (Astro)](https://astronomer.io) - Commercial cloud platform built on Apache Airflow providing managed deployment, auto-scaling workers, observability, and enterprise governance for batch pipelines.
