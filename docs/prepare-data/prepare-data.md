---
title: Prepare Data
description: Data preparation tools and strategies for IBM LinuxONE, including IBM Synthetic Data Sets, Snap ML, Python data science libraries, and Red Hat OpenShift AI.
---

# Prepare Data { #overview }

## Prepare Data

Before a model can be trained, data must be cleaned, transformed, and structured for machine learning. IBM's AI on LinuxONE strategy is build and train anywhere, deploy on LinuxONE. Organizations may prepare data and develop models in existing environments or work directly on IBM LinuxONE, depending on their architecture, data residency, and operational requirements. This page helps you identify the tools that best fit your data sources, team, and AI objectives.

## What happens at this stage?

<div class="grid cards no-hover-cards" markdown>

- **Access & Connect**

    Connect to enterprise data sources co-located on IBM LinuxONE — Oracle, Db2 LUW, PostgreSQL, MongoDB, or other local enterprise data sources.

- **Cleanse & Validate**

    Handle missing values, inconsistent formats, duplicates, and outliers, and mask sensitive data so your model trains on reliable, compliant data.

- **Transform & Engineer Features**

    Aggregate, normalize, encode, and derive new features that give the model meaningful signals to learn from.

- **Build Pipelines**

    Build automated, repeatable data pipelines that move data seamlessly from source systems through preparation and model training, and apply the same transformations during inference.

</div>

## Who is this stage for?

Data preparation is typically performed by **Data Engineers** and **Data Scientists**, with input from business stakeholders who help define data requirements, quality expectations, and desired outcomes. Depending on team structure, responsibilities may range from dedicated data pipelines to end-to-end preparation within notebooks and machine learning workflows.

## Where to Start { #where-to-start }

Your starting point depends on where your data resides, how much preparation is required, and how your team prefers to work. Select a scenario to expand guidance.

??? note "Preparing Historical Data for Model Training · PMML · ONNX<br><span class='accordion-sub'>Your data science team already uses cloud, data lake, or x86-based tooling to prepare historical training data, and you plan to deploy the trained model on IBM LinuxONE.</span>"

    **→ Use your existing data preparation frameworks.** There is no need to change your current workflow. Export the trained model in a portable format — such as [PMML](../products-tools/model-formats.md#pmml) (standard for traditional ML pipelines) or [ONNX](../products-tools/model-formats.md#onnx) (for deep learning models) — and deploy it on IBM LinuxONE.

    *Common approach:* Prepare historical data and train the model externally using your established frameworks, then export it in a portable format and deploy it on IBM LinuxONE for low-latency inference co-located with your enterprise data, business applications, and high-volume transactions.

    *Note: Preparing data and building models off-platform is a practical approach. IBM LinuxONE is designed to deliver the greatest AI value when models are deployed and served on-platform, where they co-locate with enterprise data, business applications, and high-volume transactions.*

??? note "Starting a POC or Demo · IBM Synthetic Data Sets<br><span class='accordion-sub'>You don't have access to production data yet, or you want to move quickly without data privacy concerns. IBM Synthetic Data Sets are currently available for three use cases: banking, Anti-Money Laundering (AML), and insurance.</span>"

    **→ Start with [IBM Synthetic Data Sets](../products-tools/data-analytics.md#synthetic-data-sets).** Pre-built, realistic datasets help you build, test, and validate models without waiting for production data access.

    *Common approach:* Use synthetic data as a standalone starting point to develop and validate a model, then retrain with production data when it becomes available. Synthetic data can also be used to augment an existing real dataset when more training examples are needed to improve model accuracy — whether you train on-platform or off-platform.

??? note "Building a Production Data Pipeline on IBM LinuxONE · IBM Z Accelerated SnapML<br><span class='accordion-sub'>You need to process large volumes of enterprise data, perform complex transformations, or build repeatable feature engineering pipelines directly on IBM LinuxONE.</span>"

    **→ Use [IBM Z Accelerated SnapML](../products-tools/ai-frameworks.md#snapml).** Snap ML includes highly optimized, enterprise-grade preprocessing transformers — including categorical encoders, normalization, and graph feature engineering — that run with minimal overhead on IBM LinuxONE, ensuring training-to-serving consistency via exportable JSON pipelines.

    *Common approach:* Build Snap ML preprocessing pipelines that cleanse, encode, and engineer features from enterprise data sources, then feed directly into Snap ML model training — all on-platform with no data movement required.

??? note "Python-Based Data Preparation on IBM LinuxONE · IBM Z Accelerated for TensorFlow · IBM Z Accelerated for PyTorch<br><span class='accordion-sub'>Your team uses standard Python data science libraries and wants to run preparation scripts directly on IBM LinuxONE alongside your enterprise workloads.</span>"

    [IBM Z Accelerated for TensorFlow](../products-tools/ai-frameworks.md#tensorflow) · [IBM Z Accelerated for PyTorch](../products-tools/ai-frameworks.md#pytorch)

    **→ Use standard Python tooling on IBM LinuxONE.** IBM LinuxONE runs a full Linux environment, so pandas, NumPy, scikit-learn, and other standard Python libraries work natively without any special toolkit. IBM's accelerated frameworks for TensorFlow and PyTorch are available as container images via the [AI Toolkit for IBM LinuxONE](../products-tools/ai-frameworks.md#ai-toolkit) and extend seamlessly from data preparation into model training.

    *Common approach:* Use pandas and scikit-learn pipelines to cleanse, transform, and engineer features from enterprise data sources on-platform, then pass the prepared data directly into IBM Z Accelerated for TensorFlow or PyTorch for training — all within the same Linux environment on IBM LinuxONE.

??? note "Unified MLOps Platform · Red Hat OpenShift AI<br><span class='accordion-sub'>Multiple teams need shared workspaces and automated pipelines for data preparation on IBM LinuxONE.</span>"

    **→ Use [Red Hat OpenShift AI](../products-tools/ai-platforms.md#rhoai).** Red Hat OpenShift AI provides data preparation capabilities on IBM LinuxONE through Jupyter notebooks for interactive data exploration and transformation, and automated ML pipelines for repeatable, scalable data processing workflows — all co-located with your enterprise data and Linux applications.

    *Common approach:* Use Red Hat OpenShift AI on IBM LinuxONE to explore and transform data in shared Jupyter workbenches → Build automated data pipelines → Feed prepared data directly into model training within the same platform.

## Next Steps { #next-step }

<div class="grid cards clickable-cards" markdown>

- **[Build & Train Models](../build-model/build-model.md)**

    Once your data is prepared and model-ready, the next step is building and training your model. IBM LinuxONE supports machine learning, deep learning, and serving pre-built large language models.

</div>
