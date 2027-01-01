![Awesome AI Model & Dataset Catalog Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome AI Model & Dataset Catalog

## Top AI Model Registry, Dataset Catalog & Metadata Governance Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on AI Model Cataloging, Dataset Versioning, End-to-End Data Lineage, Metadata Governance & Multimodal Data Discovery*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source data catalog projects** for **AI Model & Dataset Cataloging**. These tools unify asset discovery, semantic search, end-to-end MLOps lineage (connecting raw lakehouse tables, vector stores, and training datasets to registered models), schema versioning, PII classification, and fine-grained access governance across enterprise data and AI assets.



**Examples** include JFrog AI Catalog, Hugging Face, Weights & Biases, Databricks Unity Catalog, Snowflake Horizon, Alation, Collibra, Atlan, DVC Studio, and Activeloop (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, unified metadata and AI asset catalogs, Git-like dataset/model versioning, open table/lakehouse catalogs, and multimodal tensor dataset engines — ideal for data engineers, MLOps architects, AI governance teams, and ML researchers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 🗂️ Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 🌐 Sector Overview & Market Dynamics

The global AI model, dataset, and metadata catalog market is estimated at **$4.5B–$6.0B** in 2026–2027 (growing at ~20%+ CAGR as enterprise GenAI and lakehouse governance converge). The market is **moderately fragmented**, with hyperscale cloud data platforms (Databricks, Snowflake) and collaborative AI hubs (Hugging Face) leading adoption alongside specialized enterprise governance vendors (Collibra, Alation, Atlan) and MLOps/versioning tools.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Databricks Unity Catalog](https://databricks.com)** | Unified governance and catalog solution for data and AI offering fine-grained RBAC, column/row security, automated lineage across tables, volumes, vector indexes, and MLflow models. | Starts at **$0.07/DBU** (~$15/mo min.) | **14-day free trial** ($400 credits) + Free Community Edition | **$62B valuation** ($2.6B+ ARR) |
| **[Snowflake Horizon Catalog](https://snowflake.com)** | Built-in governance and discovery catalog for Snowflake AI Data Cloud combining interoperability (Iceberg/Polaris), PII classification, data lineage, and model/feature registry governance. | Starts at **$2.00/credit** (~$25/mo min.) | **30-day free trial** ($400 credits, no CC required) | **$55B+ market cap** ($3.4B+ rev) |
| **[Collibra (AI Governance & Data Catalog)](https://collibra.com)** | Enterprise data and AI governance platform linking business glossaries, data privacy policies, training dataset provenance, and registered AI models into an auditable compliance catalog. | Starts at **$4,167/mo** ($50k/yr est.) | **14-day guided trial** / sandbox environment | **$5.25B valuation** ($450M+ ARR) |
| **[Hugging Face Hub](https://huggingface.co)** | Leading collaborative AI catalog hosting hundreds of thousands of open datasets, pre-trained models, Croissant JSON-LD metadata descriptors, and interactive dataset viewers. | Starts at **$9/mo** (PRO) | **$0 Free Tier**: 100 GB private storage, 3.5 min/day ZeroGPU | **$4.5B valuation** ($130M+ ARR) |
| **[JFrog AI Catalog (Artifactory)](https://jfrog.com)** | Enterprise AI and software catalog providing unified discovery, curation policies, licensing compliance, and security vulnerability metadata across internal and external ML models and datasets. | Starts at **$150/mo** (Pro Cloud) | **$0 Free Tier**: 2 GB storage, 10 GB/mo transfer | **$3.5B+ market cap** ($428M+ rev) |
| **[Alation](https://alation.com)** | AI-powered enterprise data intelligence and catalog platform featuring active metadata governance, behavioral query insights, AI model lineage, and RAG data readiness curation. | Starts at **$4,167/mo** ($50k/yr est.) | **14-day guided trial** / sandbox environment | **$1.7B valuation** ($150M+ ARR) |
| **[Weights & Biases (Artifacts & Registry)](https://wandb.ai)** | MLOps and LLMOps platform providing versioned dataset and model catalogs with interactive DAG lineage graphs connecting training runs, evaluation tables, and production models. | Starts at **$60/mo** (Pro) | **$0 Free Tier**: Up to 5 seats, 5 GB storage/mo | **$1.25B valuation** |
| **[Atlan](https://atlan.com)** | Active metadata platform and modern data/AI catalog providing automated lineage, semantic search, governance policies, and integrations across data warehouses, BI tools, and ML registries. | Starts at **$3,000/mo** ($36k/yr est.) | **14-day guided trial** / sandbox environment | **$750M valuation** ($50M+ ARR) |
| **[DVC Studio (Iterative)](https://dvc.org)** | Web-based collaboration and catalog UI built on Git and DVC for visualizing, comparing, and managing versioned machine learning datasets, metrics, and model registries. | Starts at **$20/user/mo** (Team) | **$0 Free Tier**: Up to 2–5 collaborators, unlimited repos | **$40M+ est. valuation** |
| **[Activeloop (Deep Lake)](https://activeloop.ai)** | Multi-modal AI database and dataset catalog engineered to store, version, query, and stream massive image, video, audio, and vector datasets directly to PyTorch and TensorFlow. | Starts at **$0.25/1k traces** (PAYG) | **$0 Basic Tier**: $15 credits, 150k traces & 1.5M queries/mo | **$20M+ est. valuation** |



## 🔓 Open-Source GitHub Projects

- **[MLflow Model Registry & Datasets](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Open-source MLOps catalog tracking registered models, training dataset digests/schemas, evaluation runs, and GenAI prompt artifacts in a unified UI.

- **[Hugging Face `datasets`](https://github.com/huggingface/datasets)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/datasets?style=social&color=white)](https://github.com/huggingface/datasets/stargazers)  
  Open-source Python library for discovering, streaming, caching, and publishing Arrow-backed ML datasets with standardized dataset cards.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata, discovery, and governance platform supporting 80+ connectors, ML model cataloging, automated spaCy PII tagging, and data quality profiling.

- **[DVC (Data Version Control)](https://github.com/iterative/dvc)** [![GitHub_Stars](https://img.shields.io/github/stars/iterative/dvc?style=social&color=white)](https://github.com/iterative/dvc/stargazers)  
  Git-native open-source versioning and catalog tool for large ML datasets and models backed by S3, GCS, Azure Blob, or SSH storage with reproducible data pipelines.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Leading open-source metadata and AI catalog featuring first-class `MLModel`, `MLModelGroup`, `Dataset`, and `DataFlow` entities with real-time column-level lineage and MCP server support.

- **[Deep Lake (Activeloop)](https://github.com/activeloopai/deeplake)** [![GitHub_Stars](https://img.shields.io/github/stars/activeloopai/deeplake?style=social&color=white)](https://github.com/activeloopai/deeplake/stargazers)  
  Open-source multimodal AI database and dataset catalog for storing, versioning, querying, and streaming image, video, audio, and vector datasets to PyTorch and TensorFlow.

- **[LanceDB / Lance Format](https://github.com/lancedb/lance)** [![GitHub_Stars](https://img.shields.io/github/stars/lancedb/lance?style=social&color=white)](https://github.com/lancedb/lance/stargazers)  
  Modern open-source columnar data format and multimodal catalog engineered for zero-copy versioning, fast random access, and vector search across AI training datasets.

- **[Pachyderm](https://github.com/pachyderm/pachyderm)** [![GitHub_Stars](https://img.shields.io/github/stars/pachyderm/pachyderm?style=social&color=white)](https://github.com/pachyderm/pachyderm/stargazers)  
  Immutable, data-driven pipeline versioning and automated provenance tracking from raw files to trained models.

- **[LakeFS](https://github.com/treeverse/lakeFS)** [![GitHub_Stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers)  
  Open-source Git-like version control and catalog layer over object storage providing zero-copy branching, tagging, and atomic commits for massive AI data lakes.

- **[Argilla](https://github.com/argilla-io/argilla)** [![GitHub_Stars](https://img.shields.io/github/stars/argilla-io/argilla?style=social&color=white)](https://github.com/argilla-io/argilla/stargazers)  
  Open-source human-in-the-loop dataset curation, RLHF/SFT preference cataloging, and annotation quality tracking.

- **[CKAN](https://github.com/ckan/ckan)** [![GitHub_Stars](https://img.shields.io/github/stars/ckan/ckan?style=social&color=white)](https://github.com/ckan/ckan/stargazers)  
  World-leading open-source data portal and catalog software used by governments and research institutions to publish, index, and govern open datasets via REST APIs.

- **[Amundsen](https://github.com/amundsen-io/amundsen)** [![GitHub_Stars](https://img.shields.io/github/stars/amundsen-io/amundsen?style=social&color=white)](https://github.com/amundsen-io/amundsen/stargazers)  
  Popular open-source data discovery and metadata engine powered by Neo4j/Atlas that surfaces dataset popularity, ownership, lineage, and schema details for data scientists.

- **[Unity Catalog (Open-Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open-source, multi-modal catalog implementation from Databricks supporting open APIs for tabular datasets, unstructured files/volumes, AI tools/functions, and ML models.

- **[Hugging Face `huggingface_hub`](https://github.com/huggingface/huggingface_hub)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/huggingface_hub?style=social&color=white)](https://github.com/huggingface/huggingface_hub/stargazers)  
  Official Python client for interacting with the Hugging Face Hub to download, upload, version, and catalog models and datasets programmatically.

- **[Apache Gravitino (Incubating)](https://github.com/apache/gravitino)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/gravitino?style=social&color=white)](https://github.com/apache/gravitino/stargazers)  
  High-performance, geo-distributed open-source metadata lake managing relational tables, unstructured filesets, messaging topics, and AI/ML model catalogs under unified governance.

- **[OpenLineage & Marquez](https://github.com/MarquezProject/marquez)** [![GitHub_Stars](https://img.shields.io/github/stars/MarquezProject/marquez?style=social&color=white)](https://github.com/MarquezProject/marquez/stargazers)  
  Open-source reference metadata service implementing the OpenLineage standard to collect, aggregate, and visualize dataset-to-model job lineage in real time.

- **[Apache Polaris (Incubating)](https://github.com/apache/polaris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Vendor-neutral, open-source catalog for Apache Iceberg enabling multi-engine interoperability (Spark, Trino, Flink, Snowflake) and centralized table/dataset access governance.

- **[Nessie (Project Nessie)](https://github.com/projectnessie/nessie)** [![GitHub_Stars](https://img.shields.io/github/stars/projectnessie/nessie?style=social&color=white)](https://github.com/projectnessie/nessie/stargazers)  
  Open-source transactional catalog for Apache Iceberg and Delta Lake bringing Git-inspired branches, tags, and time-travel reproducibility to large-scale training datasets.

- **[Quilt](https://github.com/quiltdata/quilt)** [![GitHub_Stars](https://img.shields.io/github/stars/quiltdata/quilt?style=social&color=white)](https://github.com/quiltdata/quilt/stargazers)  
  Versioning, packaging, and cataloging multi-file scientific and ML datasets on AWS S3.

- **[Intake](https://github.com/intake/intake)** [![GitHub_Stars](https://img.shields.io/github/stars/intake/intake?style=social&color=white)](https://github.com/intake/intake/stargazers)  
  Lightweight Python YAML-based data catalogs simplifying discovery and loading across heterogeneous scientific and ML formats.

- **[MLCommons Croissant](https://github.com/mlcommons/croissant)** [![GitHub_Stars](https://img.shields.io/github/stars/mlcommons/croissant?style=social&color=white)](https://github.com/mlcommons/croissant/stargazers)  
  Open-source standardized JSON-LD metadata format and Python validation library making AI/ML datasets machine-readable and interoperable across Hugging Face, Kaggle, and OpenML.

- **[OpenML](https://github.com/openml/OpenML)** [![GitHub_Stars](https://img.shields.io/github/stars/openml/OpenML?style=social&color=white)](https://github.com/openml/OpenML/stargazers)  
  Open-source collaborative platform and REST API cataloging thousands of benchmark ML datasets, tasks, and model runs.

- **[Kubeflow Metadata & Model Registry](https://github.com/kubeflow/model-registry)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/model-registry?style=social&color=white)](https://github.com/kubeflow/model-registry/stargazers)  
  Kubernetes-native open-source catalog tracking ML models, versions, artifact URIs, and dataset lineage across KServe and Kubeflow Pipelines.



**Frameworks for building custom systems**: Combine **DataHub** or **OpenMetadata** (enterprise discovery & lineage) with **Apache Polaris** or **Unity Catalog OSS** (multi-modal storage governance), **DVC / LakeFS** (dataset & model versioning), and **MLCommons Croissant** (standardized metadata schemas) for a complete self-hosted AI model & dataset catalog.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- AI model and dataset catalogs should enforce role-based access control (RBAC), PII classification, and immutable provenance tracking to comply with data privacy and AI governance regulations.

- Self-hosted open-source solutions require proper metadata database backups, search index scaling, and IAM integration.



---



**Made for data engineers, MLOps architects, AI governance teams, and open-source builders.**

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Model-Dataset-Catalog&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Model-Dataset-Catalog&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome AI Model & Dataset Catalog**! If you found this curated resource helpful, please consider **starring, forking, and sharing** the repository with your team and community.

☕ **[Sponsor / Buy me a coffee on GitHub](https://github.com/sponsors/ishandutta2007)**
