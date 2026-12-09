---
title: Enterprise AI Platforms on IBM LinuxONE
description: Enterprise platforms for the AI lifecycle on IBM LinuxONE, including AI Optimizer, Red Hat OpenShift AI, watsonx.ai, and watsonx.governance.
---

# AI Platforms

This page covers the platforms that manage the AI lifecycle on IBM Z, from model training and deployment to governance. Each one covers a different part of that lifecycle, and some overlap. Knowing which platform fits your use case is the first step before looking at frameworks or serving tools.

<div id="ai-optimizer"></div>

??? note "AI Optimizer for LinuxONE"

    **AI Lifecycle:** [Deploy Models](../deploy-models/deploy-models.md) · [Serve Models](../serve-model/serve-model.md)

    AI Optimizer for IBM Z and LinuxONE is an all-in-one inferencing stack that simplifies deployment, management, routing, and monitoring of AI workloads on LinuxONE. Delivered as a single software appliance, it provides organizations with a pre-configured environment for deploying and operating AI inferencing workloads while minimizing setup complexity.

    Designed to serve as the inferencing layer for IBM Spyre Accelerator, AI Optimizer enables organizations to manage local and remote AI models through a single platform. The solution helps enterprises operationalize AI workloads while maintaining visibility, governance, and control across hybrid AI environments.

    AI Optimizer is intended for enterprise architects, AI engineers, platform teams, and application owners looking to deploy AI workloads on LinuxONE with a consistent operational model. It helps organizations reduce deployment effort while improving observability and inferencing management.

    #### Key Capabilities

    - **All-in-One Inferencing Stack** – Provides a complete, pre-configured AI inferencing environment in a single software appliance.
    - **Optimized Inferencing and Intelligent Routing** – Routes inference requests across AI model instances using built-in routing strategies and model characteristics. Helps optimize performance and resource utilization.
    - **Single Installer Deployment** – Simplifies setup through a unified installation and configuration process.
    - **Real-Time Monitoring and Observability** – Delivers visibility into AI workload performance through built-in monitoring dashboards.
    - **Local and External Model Integration** – Enables locally deployed and supported remote AI models to be accessed through a common inferencing framework, providing a unified approach to model registration and access.
    - **AI Model Deployment and Management** – Provides a centralized experience to deploy, configure, update, and manage AI models, including generative AI and encoder-based workloads.
    - **IBM Spyre Accelerator Integration** – Provides the software layer for running supported AI models with IBM Spyre Accelerator, enabling applications to leverage Spyre acceleration for AI inference workloads.

    #### On LinuxONE

    AI Optimizer provides the inferencing layer for AI applications running on LinuxONE. The platform simplifies deployment and operation of generative AI workloads by providing centralized routing, monitoring, and management capabilities through a pre-configured software appliance.

    Organizations can use AI Optimizer to manage both locally hosted and external models, providing a consistent operational experience across AI environments. The solution is particularly useful when deploying production AI workloads that require observability, governance, and efficient management of inferencing resources.

    #### Getting Started

    - [AI Optimizer for IBM Z and LinuxONE documentation overview](https://www.ibm.com/docs/en/ai-optimizer-for-z/3.1.1?topic=overview-ai-optimizer-z-linuxone)
    - [AI Optimizer full documentation](https://www.ibm.com/docs/en/ai-optimizer-for-z)

<div id="rhoai"></div>

??? note "Red Hat OpenShift AI"

    **AI Lifecycle:** [Build & Train Models](../build-model/build-model.md) · [Deploy Models](../deploy-models/deploy-models.md) · [AI Governance](../ai-governance/ai-governance.md)

    Red Hat OpenShift AI (RHOAI) is an AI and machine learning platform built on Red Hat OpenShift. It provides the tools needed to develop, deploy, and manage AI models in a single environment. Teams can use workbenches for development, automate workflows with pipelines, deploy models, track model versions, and apply governance controls across the AI lifecycle.

    RHOAI runs natively on LinuxONE through OpenShift. It is a good fit for organizations that already use OpenShift and want a consistent platform for AI workloads across their infrastructure. Instead of assembling separate tools for development, deployment, monitoring, and governance, teams can manage these capabilities within a single Kubernetes based platform.

    #### Key Capabilities

    - JupyterHub based data science workbenches for model development and experimentation
    - Kubeflow Pipelines for building, scheduling, and monitoring machine learning workflows
    - Integrated model serving through KServe, NVIDIA Triton Inference Server, and Red Hat AI Inference Server
    - Centralized model registry for tracking model versions and deployment history
    - TrustyAI for fairness monitoring and model drift detection
    - Support for deploying and serving large language models through Red Hat AI Inference Server
    - A consistent platform across LinuxONE, on premises OpenShift environments, and cloud based OpenShift deployments

    #### On LinuxONE

    Data scientists can develop and train models in OpenShift based workbenches running on LinuxONE. Machine learning pipelines help automate tasks such as data preparation and validation, and deployment. Once deployed, organizations can use TrustyAI and integrations with [watsonx.governance](ai-platforms.md#watsonx-governance) to support governance, monitoring, and compliance requirements.

    RHOAI is well suited for organizations that run OpenShift on LinuxONE and want a cloud native AI platform built on open technologies. It provides a consistent experience across LinuxONE and cloud environments, making it easier to develop, deploy, and manage containerized AI workloads wherever they run.

    RHOAI is particularly useful for teams that want a single platform for the full AI lifecycle, from model development and training through deployment, monitoring, and governance.

    #### Getting Started

    - [Red Hat OpenShift AI product page](https://www.redhat.com/en/products/ai/openshift-ai)
    - [Red Hat OpenShift AI self-managed documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/)
    - [Red Hat OpenShift AI cloud service documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_cloud_service/)

<div id="watsonx-ai"></div>

??? note "watsonx.ai"

    **AI Lifecycle:** [Prepare Data](../prepare-data/prepare-data.md) · [Build & Train Models](../build-model/build-model.md) · [Deploy Models](../deploy-models/deploy-models.md)

    IBM watsonx.ai is IBM's AI studio for building, training, tuning, evaluating, and deploying AI models. It supports both traditional machine learning and generative AI workloads in a single environment.

    The platform is designed for data scientists, ML engineers, and application developers who want one place to manage AI projects from experimentation through deployment. Instead of moving between separate tools for notebooks, model training, prompt engineering, deployment, and model management, teams can work within a single platform.

    For LinuxONE environments, watsonx.ai is commonly used to build and evaluate models before deploying them to LinuxONE based inference platforms such as Red Hat OpenShift AI, NVIDIA Triton Inference Server, vLLM, or other supported serving environments.

    #### Key Capabilities

    - Access to IBM Granite models, Ministral, and other supported foundation models
    - Prompt Lab for creating, testing, and comparing prompts across foundation models
    - AutoAI for automated model selection, feature engineering, and hyperparameter optimization
    - Tools for building retrieval augmented generation (RAG) applications and agent based workflows
    - REST APIs and the ibm-watsonx-ai Python SDK for inference, deployment management, and application integration
    - Integration with watsonx.governance for model tracking, governance, and compliance workflows

    #### On LinuxONE

    watsonx.ai supports the Prepare Data, Train Model, and Deploy Models stages of the AI lifecycle.

    Teams can use watsonx.ai to prepare data, build models, fine tune foundation models, test prompts, and evaluate model performance. Watson Document Understanding Semantic Key Value Pair Extraction. Once a model is ready, it can be deployed to LinuxONE through platforms such as Red Hat OpenShift AI or other supported inference environments.

    For generative AI applications, the ibm-watsonx-ai Python SDK is a common integration option. Developers can generate text, build chat based experiences, work with prompt templates, and integrate models into applications and workflows running on LinuxONE.

    watsonx.ai is a good fit for organizations that want a single platform for developing both machine learning and generative AI solutions while maintaining flexible deployment options on LinuxONE.

    #### Getting Started

    - [IBM watsonx.ai product page](https://www.ibm.com/docs/en/software-hub/5.4.x?topic=new-watsonxai)
    - [watsonx.ai getting started tutorials](https://www.ibm.com/docs/en/watsonx/saas?topic=getting-started)
    - [watsonx.ai REST API reference](https://cloud.ibm.com/apidocs/watsonx-ai)
    - [watsonx.ai Python SDK documentation (v1.7.1)](https://ibm.github.io/watsonx-ai-python-sdk/)
    - [watsonx.ai Python SDK GitHub repository](https://github.com/IBM/watsonx-ai-python-sdk)

<div id="watsonx-governance"></div>

??? note "watsonx.governance"

    **AI Lifecycle:** [AI Governance](../ai-governance/ai-governance.md)

    IBM watsonx.governance model management and Risk and Compliance Management helps organizations track, monitor, and govern AI systems throughout their lifecycle. It supports traditional machine learning models, generative AI applications, and AI agents.

    The platform is designed for AI governance teams, model risk managers, compliance teams, and data scientists who need visibility into how AI systems are built, deployed, and managed. It helps organizations document AI assets, monitor model behavior, evaluate risk, and demonstrate compliance with internal policies and external regulations.

    As AI adoption grows, governance becomes an ongoing process rather than a one time review before deployment. watsonx.governance provides tools for monitoring, documentation, and oversight throughout the lifecycle of a model or AI application.

    #### Key Capabilities

    - Centralized AI inventory for tracking use cases, models, prompts, and agents across environments
    - AI Factsheets for capturing model metadata, training lineage, evaluation results, deployment history, and operational metrics
    - Continuous monitoring for bias and fairness with configurable alerts
    - SHAP based explainability to help understand individual model predictions
    - Detection of data drift and model performance changes over time
    - Evaluation and guardrails for generative AI, including assessments for quality, relevance, toxicity, and sensitive information
    - Governed catalog for registering, evaluating, and managing AI agents and tools

    #### On LinuxONE

    watsonx.governance model management and Risk and Compliance Management supports the AI Governance stage of the AI lifecycle.

    Models deployed through Red Hat OpenShift AI, AI Optimizer for LinuxONE, NVIDIA Triton Inference Server, vLLM, and other LinuxONE based serving platforms can be registered and monitored within watsonx.governance. This gives organizations a single place to manage AI governance across LinuxONE and cloud environments.

    AI Factsheets can capture information throughout development, testing, deployment, and production operations. This creates a documented record of how a model was built, evaluated, deployed, and monitored over time.

    watsonx.governance is particularly relevant for organizations with regulatory, audit, or risk management requirements. It provides tools to support transparency, accountability, and ongoing oversight across AI initiatives.

    #### Getting Started

    - [IBM watsonx.governance product page](https://ibm.seismic.com/Link/Content/DCHHH9XmHjJFJ8MVCTMG2R7DjTFV)
    - [Governing AI with watsonx documentation](https://github.ibm.com/aiopenscale/fs-tracker/issues/589)
    - [watsonx.governance overview](https://ibm.seismic.com/Link/Content/DC6W8QP6DfRp8GCJ67G7RDhFg4R3)
    - [Evaluating AI assets in watsonx.governance](https://www.ibm.com/docs/en/watsonx/saas)

---

## Explore other Products & Tools

<div class="grid cards clickable-cards neutral-border-cards" markdown>

- **[Data & Analytics](data-analytics.md)**

    - IBM Synthetic Data Sets

- **[AI Frameworks & Dev Tools](ai-frameworks.md)**

    - AI Toolkit for IBM LinuxONE
    - IBM Z Accelerated SnapML
    - IBM Z Accelerated for TensorFlow
    - IBM Z Accelerated for PyTorch

- **[Model Formats & Compilers](model-formats.md)**

    - ONNX
    - PMML
    - IBM Z Deep Learning Compiler (zDLC)

- **[Inference & Serving](inference-serving.md)**

    - IBM Z Accelerated for Triton Inference Server
    - IBM Z Accelerated Serving for TensorFlow
    - Red Hat AI Inference Server on IBM LinuxONE

- **[Hardware](hardware-solutions.md)**

    - Telum and the IBM Integrated Accelerator for AI
    - IBM Spyre Accelerator

- **[Turnkey and Embedded AI ISV Solutions](turnkey-solutions.md)**

    - Embedded AI Core Banking & Payment Solutions
    - ISV Packaged AI Solutions

</div>
