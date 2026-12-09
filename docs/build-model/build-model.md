---
title: Build & Train Models
description: Build machine learning, deep learning, and foundation models on IBM LinuxONE using Snap ML, TensorFlow, PyTorch, and Red Hat OpenShift AI.
---

# Build & Train Models { #overview }

## Build & Train Models

This stage focuses on developing the models that power AI applications on IBM LinuxONE. Activities may include building machine learning or deep learning models, fine-tuning, or selecting and serving pre-built foundation models. IBM LinuxONE supports the popular open-source tools and frameworks AI practitioners already use, with hardware acceleration available through the Telum II on-chip AI accelerator and IBM Spyre Accelerator cards for supported workloads.

## What happens at this stage?

<div class="grid cards no-hover-cards" markdown>

- **Build Machine Learning models**

    Train classification, regression, forecasting, or recommendation models on structured enterprise data using IBM Z Accelerated SnapML, watsonx.ai, or standard Python ML libraries on IBM LinuxONE.

- **Build deep learning models**

    Develop neural networks for computer vision, NLP, or other unstructured data workloads using standard deep learning frameworks, optimized for IBM LinuxONE hardware.

- **Build, fine-tune, or use pre-built LLMs**

    Work with foundation models on IBM LinuxONE — deploy pre-built LLMs as-is, fine-tune them on your data, or train custom small language models and encoders from scratch.

- **Export for deployment**

    When training is complete, export your model in a format supported by IBM LinuxONE — PMML for machine learning models, ONNX for deep learning models and encoder LLMs. The export format you choose determines your deployment path.

</div>

## Who is this stage for?

Model development is typically led by **Data Scientists**, with **ML Engineers** supporting training pipelines, automation, and operationalization. IT Architects and Application Architects help evaluate platforms, frameworks, and deployment requirements. Business stakeholders provide domain expertise and define success criteria such as model accuracy thresholds and latency requirements.

## Where to Start { #where-to-start }

Your starting point depends on the type of model you're building. The three paths below reflect how IBM LinuxONE typically supports the spectrum of model types.

### Building Machine Learning Models { #traditional-ml }

You are working with structured or tabular data and need models such as classification, regression, or forecasting systems. Models can be trained off-platform using your existing tools and deployed to IBM LinuxONE, or built directly on-platform.

??? note "Training machine learning models on IBM LinuxONE · IBM Z Accelerated SnapML<br><span class='accordion-sub'>You need to train classical ML models on IBM LinuxONE using a library purpose-built and optimized for the platform.</span>"

    **→ Use [IBM Z Accelerated SnapML](../products-tools/ai-frameworks.md#snapml).** Snap ML is the primary training technology for machine learning on IBM LinuxONE, supporting generalized linear models, tree-based models, and gradient boosting. Decision tree ensemble inference is optimized on the Telum II on-chip AI accelerator. Snap ML is available as a container image via the IBM Container Registry (ICR) and is included in the [AI Toolkit for IBM LinuxONE](../products-tools/ai-frameworks.md#ai-toolkit).

    *Common approach:* Prepare features with Snap ML preprocessing transformers → Train with Snap ML → Export to [PMML](../products-tools/model-formats.md#pmml) → Deploy and serve on IBM LinuxONE.

??? note "Use standard Python libraries in a familiar notebook workflow<br><span class='accordion-sub'>Your team prefers standard Python workflows and wants to train models using familiar libraries — scikit-learn, XGBoost, pandas, NumPy — in Jupyter Notebooks on IBM LinuxONE.</span>"

    **→ Use standard Python ML libraries on IBM LinuxONE.** Because IBM LinuxONE runs a full Linux environment, there is no special toolkit required — scikit-learn, XGBoost, LightGBM, and other Python ML frameworks install and run natively. This makes it easy for teams already using these tools to train on-platform without changing their workflows.

    *Common approach:* Explore data in Jupyter Notebooks → Train with scikit-learn or XGBoost → Export to [PMML](../products-tools/model-formats.md#pmml) or [ONNX](../products-tools/model-formats.md#onnx) → Deploy on IBM LinuxONE.

### Building Deep Learning Models { #deep-learning }

You need to develop neural networks for computer vision, natural language processing, or other unstructured data workloads — off-platform or on-platform. Deep learning models are trained with IBM Z Accelerated for TensorFlow or IBM Z Accelerated for PyTorch and typically exported to ONNX for deployment on IBM LinuxONE.

??? note "Train deep learning models natively on IBM LinuxONE · IBM Z Accelerated for TensorFlow · IBM Z Accelerated for PyTorch<br><span class='accordion-sub'>You are building deep learning models and want to train and deploy natively on IBM LinuxONE, leveraging Telum II hardware acceleration.</span>"

    **→ Use [IBM Z Accelerated for TensorFlow](../products-tools/ai-frameworks.md#tensorflow) or [IBM Z Accelerated for PyTorch](../products-tools/ai-frameworks.md#pytorch).** Both frameworks are optimized for IBM LinuxONE hardware and use the Integrated Accelerator for AI on Telum II for inference. IBM Z Accelerated for PyTorch also supports Transformer-based architectures including encoder-based models. Both are available as container images via the IBM Container Registry (ICR) (part of the [AI Toolkit for IBM LinuxONE](../products-tools/ai-frameworks.md#ai-toolkit)).

    *Common approach:* Prepare data → Train with IBM Z Accelerated for TensorFlow or IBM Z Accelerated for PyTorch → Deploy directly via [IBM Z Accelerated for Triton Inference Server](../products-tools/inference-serving.md#triton) or [Red Hat OpenShift AI](../products-tools/ai-platforms.md#rhoai) on IBM LinuxONE.

??? note "Share workspaces and run automated pipelines across teams · Red Hat OpenShift AI<br><span class='accordion-sub'>Multiple teams need shared workspaces, automated pipelines, and model lifecycle management for deep learning on IBM LinuxONE.</span>"

    **→ Use [Red Hat OpenShift AI](../products-tools/ai-platforms.md#rhoai).** Provides data science workbenches, Kubeflow pipelines, and model lifecycle management on IBM LinuxONE via Red Hat OpenShift. Teams already using OpenShift AI on other platforms can bring their existing skills and workflows directly to IBM LinuxONE — the OpenShift experience is consistent across environments.

    *Common approach:* Create shared projects → Train IBM Z Accelerated for TensorFlow or IBM Z Accelerated for PyTorch models → Promote through OpenShift pipelines → Deploy on IBM LinuxONE.

### Using Large Language Models (LLMs) & Foundation Models { #llm }

When working with foundation models on IBM LinuxONE, there are three paths: use a pre-built LLM as-is, fine-tune a pre-built LLM on your data, or build and train a custom SLM or encoder. If your use case is satisfied by a standard foundation model without any modification, skip this stage — go directly to [Deploy Models](../deploy-models/deploy-models.md#llm-spyre).

??? note "1. Fine-tune a pre-built LLM on enterprise data · Red Hat OpenShift AI<br><span class='accordion-sub'>Adapt a pre-built foundation model to your domain data while keeping training data on-premises.</span>"

    **→ Fine-tune a foundation model on your domain data** using [Red Hat OpenShift AI](../products-tools/ai-platforms.md#rhoai) on IBM LinuxONE. RHOAI provides OpenShift-based workbenches for model development and experimentation, and Kubeflow Pipelines for automating training workflows — including data preparation, validation, and the tuning run itself. Training data stays on-premises throughout. Once fine-tuned, deploy the model to [Red Hat AI Inference Server](../products-tools/inference-serving.md#rh-inference) on IBM LinuxONE.

??? note "2. Build & train custom Small Language Models (SLMs) or encoders · IBM Z Accelerated for PyTorch · Red Hat OpenShift AI<br><span class='accordion-sub'>Build and train a compact, task-specific model from scratch — such as a domain encoder or small transformer — directly on IBM LinuxONE.</span>"

    **→ Train custom architectures using [IBM Z Accelerated for PyTorch](../products-tools/ai-frameworks.md#pytorch)** natively on IBM LinuxONE. IBM Z Accelerated for PyTorch supports language processing and computer vision workloads, including Transformer-based architectures such as encoders, and uses the Telum on-chip AI accelerator via NNPA instructions for inference. It is available as a container image from the IBM Container Registry as part of the [AI Toolkit for IBM LinuxONE](../products-tools/ai-frameworks.md#ai-toolkit). Training workflows can be automated using [Red Hat OpenShift AI](../products-tools/ai-platforms.md#rhoai) Kubeflow Pipelines for data preparation, validation, and the training run itself. Once trained, export the model to ONNX and proceed to [Deploy Models](../deploy-models/deploy-models.md#deep-learning) for compilation and serving steps.

## Next Steps { #next-steps }

Once your model is built and validated, the next stage is to make it available in a production environment on IBM LinuxONE.

<div class="grid cards clickable-cards" markdown>

- **[Deploy Models](../deploy-models/deploy-models.md)**

    Convert your model to ONNX or PMML, compile with the IBM Z Deep Learning Compiler (zDLC) for Telum acceleration, and deploy to a production environment on IBM LinuxONE.

</div>
