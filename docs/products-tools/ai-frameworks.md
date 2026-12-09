---
title: AI Frameworks & Developer Tools on IBM LinuxONE
description: Accelerated open-source AI frameworks for IBM LinuxONE, including the AI Toolkit, Snap ML, TensorFlow, and PyTorch.
---

# AI Frameworks & Dev Tools

This page covers the open-source frameworks and IBM-optimized libraries you use to build and train models on IBM Z. It includes familiar tools like IBM Z Accelerated for TensorFlow and IBM Z Accelerated for PyTorch with built-in optimization for IBM Z hardware, and paired with enterprise level support.

<div id="ai-toolkit"></div>

??? note "AI Toolkit for IBM LinuxONE"

    **AI Lifecycle:** [Build & Train Models](../build-model/build-model.md) · [Deploy Models](../deploy-models/deploy-models.md) · [Serve Models](../serve-model/serve-model.md)

    The AI Toolkit for IBM LinuxONE is a family of popular open-source AI frameworks across various phases of AI lifecycle along IBM Elite Support, adapted and optimized for IBM Z hardware.

    The AI Toolkit for IBM LinuxONE enables enterprise customers to operationalize popular open-source AI frameworks directly within their core mainframe environment.

    This allows data science teams to build, train, and validate models using familiar top open-source AI frameworks (e.g., PyTorch, TensorFlow, Snap ML, ONNX Runtime, scikit-learn) and provides frictionless deployment of these models trained on cloud or x86 environments to be ported to z/OS with minimal code refactoring, drastically reducing deployment cycles.

    This helps Customers with Enterprise-Grade Security, Compliance, and Governance by Keeping sensitive enterprise data within the hardened, encrypted security boundary of IBM LinuxONE and minimizing regulatory compliance exposure.

    This way AI Toolkit for IBM LinuxONE provides best of both worlds – The speed and flexibility of Open Source AI and the Security and Reliability of IBM LinuxONE to build AI solutions built for the demands of enterprise production.

    Each component is vetted through IBM's Secure Engineering process, scanned for vulnerabilities, and packaged as ready-to-use container images available in the [IBM Z and LinuxONE Container Registry](https://ibm.github.io/ibm-z-oss-hub/main/main.html).

    We are working towards providing AI Toolkit for IBM LinuxONE Components also through Red Hat Ecosystem catalog and Red Hat OpenShift AI shortly.

    These images run in Linux Containers and are optimized to leverage the IBM Integrated Accelerator for AI on Telum I and Telum II processors.

    Detailed Instructions are available in corresponding pages for components in AI Toolkit.

    #### Components (as of 2026)

    | Component | Notes |
    |----|----|
    | Deep Learning Compiler for IBM LinuxONE | ONNX-MLIR based compiler targeting Telum AI accelerator for Ultra Low latency In-transaction AI |
    | Snap ML for IBM LinuxONE | High-performance AI training and inference for traditional Machine Learning models |
    | PyTorch for IBM LinuxONE | Optimized PyTorch Deep learning framework with on Chip AI acceleration support |
    | TensorFlow for IBM LinuxONE | Optimized TensorFlow Deep learning distribution with on Chip AI acceleration support |
    | TensorFlow Serving for IBM LinuxONE | Production model server for TensorFlow Models |
    | Triton Inference Server for IBM LinuxONE | High Performance Multi-framework model serving for machine learning and Deep Learning Models. |

    #### Getting Started

    - [AI Toolkit for IBM Z and LinuxONE product page](https://www.ibm.com/products/ai-toolkit-for-z-and-linuxone)

<div id="snapml"></div>

??? note "IBM Z Accelerated SnapML"

    **AI Lifecycle:** [Prepare Data](../prepare-data/prepare-data.md) · [Build & Train Models](../build-model/build-model.md)

    Snap ML is an IBM library developed and maintained by IBM Research that provides high-speed training and inference of popular machine learning models. It is fully compatible with the scikit-learn Python API and addresses the core ML needs of data scientists: speed, resource efficiency, accuracy, and scalability to TB-scale datasets.

    It targets structured/tabular data workloads using popular statistical models, including Generalized Linear Models (Linear/Logistic Regression, SVMs), Decision Trees, Random Forests, and Gradient Boosting Machines.

    Instead of replacing existing workflows, Snap ML acts as a high-performance drop-in replacement for standard machine learning libraries like scikit-learn or LightGBM.

    #### What Snap ML Supports

    - Generalized Linear Models, Tree-based Models, and Gradient Boosting Machines
    - Accelerated scoring of scikit-learn, XGBoost, and LightGBM trained models when exported to PMML, JSON, or ONNX
    - Drop-in scikit-learn compatible API — no code changes required
    - Scalable to TB-scale datasets

    #### IBM Telum Integrated Accelerator for AI

    Starting with Snap ML version 1.9.0, Snap ML can utilize the IBM Integrated Accelerator for AI. Accelerator exploitation can be enabled at model import time for:

    - Random Forest
    - Extra Trees
    - Gradient Boosting Machines

    Starting with Snap ML 1.9.1, SnapML-trained tree-based models (RF, ET, and GB) can be exported to PMML.

    #### Getting Started

    Snap ML for IBM LinuxONE is a component of the AI Toolkit for IBM Z and LinuxONE. The AI Toolkit for IBM Z and IBM LinuxONE is designed to enable our clients to deploy and accelerate the adoption of popular open source AI frameworks on their z/OS® and IBM® LinuxONE platforms. The AI Toolkit follows a rigorous IBM Secure Engineering process that vets and scans open source AI-serving frameworks and IBM-certified containers for security vulnerabilities and validates compliance with industry regulations. Clients can also purchase IBM Elite Support for AI Toolkit for IBM Z and LinuxONE. These components of AI Toolkit for IBM Z and LinuxONE are freely available.

    Snap ML for IBM LinuxONE is available as a Linux container.

    The AI Toolkit components are available in the [IBM Z and LinuxONE Container Image Registry (ICR)](https://ibm.github.io/ibm-z-oss-hub/main/main.html). Instructions for downloading Snap ML for IBM LinuxONE from ICR are available at the following link: [IBM Z and LinuxONE Container Image Registry](https://github.com/IBM/ibmz-accelerated-for-snapml)

    *(Steps listed are for IBM Z but can be replicated for LinuxONE)*

    Snap ML can also be installed directly via PyPI:

    ```bash
    pip install snapml
    ```

    We will also be providing Snap ML for IBM LinuxONE through Red Hat Ecosystem catalog shortly.

    Examples for Snap ML try out are available at:

    - [Snap ML documentation](https://snapml.readthedocs.io/en/latest/)
    - [Snap ML examples on GitHub](https://github.com/IBM/snapml-examples)
    - [Snap ML with Triton Inference Server examples](https://github.com/IBM/ai-on-z-triton-is-examples)
    - [Additional Snap ML documentation](https://snapml.readthedocs.io/en/latest/)

<div id="tensorflow"></div>

??? note "IBM Z Accelerated for TensorFlow"

    **AI Lifecycle:** [Build & Train Models](../build-model/build-model.md) · [Deploy Models](../deploy-models/deploy-models.md)

    #### Overview

    TensorFlow is a popular open-source machine learning and artificial intelligence framework developed by Google. It provides an end-to-end ecosystem of tools, libraries, and community resources that allow developers to design, train, and deploy deep learning models. Built around the concept of multidimensional data arrays known as "tensors," TensorFlow excels at complex tasks such as computer vision, natural language processing, and predictive analytics.

    TensorFlow can be used on IBM LinuxONE on Linux environments and z/OS Container Extensions. On IBM LinuxONE, TensorFlow is built to use the vector architecture for training and inference operations. On IBM LinuxONE 4 and 5 hardware, TensorFlow can now leverage new acceleration capabilities enabled by the Telum I and Telum II processors.

    With TensorFlow Serving, you can expose REST and gRPC endpoints for model inference requests. This supports high throughput, low latency inference serving.

    #### TensorFlow for IBM LinuxONE

    On IBM LinuxONE 4, 5 machines (running Linux containers), TensorFlow core Graph Execution will leverage new inference acceleration capabilities that transparently target the IBM Integrated Accelerator for AI through the IBM z Deep Neural Network (zDNN) library. The IBM zDNN library contains a set of primitives that support Deep Neural Networks. These primitives transparently target the IBM Integrated Accelerator for AI on IBM LinuxONE 4 and later. This leads to AI acceleration using the integrated Neural Network Assist (NNPA) instructions of the IBM Telum On-chip Accelerator. No changes to the original model are needed to take advantage of the new inference acceleration capabilities.

    #### TensorFlow Serving for IBM LinuxONE

    With TensorFlow Serving, you can expose REST and gRPC endpoints for model inference requests, supporting high-throughput, low-latency inference serving on IBM LinuxONE for TensorFlow Models.

    #### Getting Started

    The recommended way to obtain the TensorFlow and TensorFlow Serving components of the AI Toolkit for IBM Z and LinuxONE is to download prebuilt container images. The AI Toolkit for IBM Z and IBM® LinuxONE is designed to enable our clients to deploy and accelerate the adoption of popular open source AI frameworks on their z/OS® and IBM® LinuxONE platforms. The AI Toolkit follows a rigorous IBM Secure Engineering process that vets and scans open source AI-serving frameworks and IBM-certified containers for security vulnerabilities and validates compliance with industry regulations. Clients can also purchase IBM Elite Support for AI Toolkit for IBM Z and LinuxONE. The AI Toolkit components are available in the IBM Z and LinuxONE Container Image Registry (ICR). This registry includes open-source software in container images that are often used as the foundation for new composite workloads. It provides a secure and trustworthy content source. These components of AI Toolkit for IBM Z and LinuxONE are freely available. Instructions for downloading them are available at the following links:

    - [TensorFlow](https://github.com/IBM/ibmz-accelerated-for-tensorflow)
    - [TensorFlow Serving](https://github.com/IBM/ibmz-accelerated-serving-for-tensorflow)

    *(Steps listed are for IBM Z but can be replicated for LinuxONE)*

    - [AI Toolkit for IBM Z and LinuxONE Product Page](https://www.ibm.com/products/ai-toolkit-for-z-and-linuxone)

<div id="pytorch"></div>

??? note "IBM Z Accelerated for PyTorch"

    **AI Lifecycle:** [Build & Train Models](../build-model/build-model.md) · [Deploy Models](../deploy-models/deploy-models.md)

    PyTorch is one of the most popular open source AI frameworks in the world that provides a flexible platform for building deep learning models. Released by Facebook's AI Research lab in 2016, PyTorch allows developers to create and modify models easily through its dynamic structure, which offers immediate feedback. This adaptability makes it particularly appealing for researchers and developers who want to experiment with new ideas.

    In PyTorch, you create models by writing a Python program that specifies the layers and tensor-based operations of the deep neural network and compiling them into a model. Its focus on simplicity, low CPU usage, efficient memory management, and a robust community and ecosystem make it a strong choice for AI applications of all sizes.

    #### PyTorch for IBM LinuxONE To Utilize IBM Telum Processors

    To maximize PyTorch performance on IBM LinuxONE servers, AI Acceleration is done using the integrated Neural Network Assist (NNPA) instructions of the IBM Telum On-chip Accelerator. The AI Toolkit for IBM LinuxONE container images include IBM enhancements that enable open-source libraries to use these hardware acceleration capabilities. PyTorch applications that run with the PyTorch for LinuxONE container image can use this hardware acceleration in a manner similar to how PyTorch applications use AI accelerators on other platforms.

    PyTorch for IBM LinuxONE can be leveraged for various use cases, including applications such as language processing and computer vision. It is optimized for AI on IBM LinuxONE 4 and 5 which improves inference performance for a wide range of PyTorch models.

    PyTorch for IBM LinuxONE is offered as Linux Containers for LinuxONE users.

    #### Getting Started

    PyTorch for IBM LinuxONE is a component of the AI Toolkit for IBM LinuxONE. The AI Toolkit for IBM LinuxONE is designed to enable our clients to deploy and accelerate the adoption of popular open source AI frameworks on their IBM LinuxONE platforms. The AI Toolkit follows a rigorous IBM Secure Engineering process that vets and scans open source AI-serving frameworks and IBM-certified containers for security vulnerabilities and validates compliance with industry regulations. Clients can also purchase IBM Elite Support for AI Toolkit for IBM LinuxONE.

    The AI Toolkit components are available in the [IBM Z and LinuxONE Container Image Registry (ICR)](https://ibm.github.io/ibm-z-oss-hub/main/main.html). This registry includes open-source software in container images that are often used as the foundation for new composite workloads. It provides a secure and trustworthy content source. These components of AI Toolkit for IBM LinuxONE are freely available. Details about downloading the image from ICR is available at [AI Toolkit page for IBM Z Accelerated for PyTorch](https://github.com/IBM/ibmz-accelerated-for-pytorch?tab=readme-ov-file). *(Steps listed are for IBM Z but can be replicated for LinuxONE)*

    The AI Toolkit components will also soon be available for customers in Red Hat Ecosystem Catalog as well as integrated into Red Hat OpenShift AI for building integrated AI solutions.

    Further read:

    - [Accelerating PyTorch Inference on IBM Z and LinuxONE](https://www.ibm.com/products/blog/the-rise-of-pytorch)

---

## Explore other Products & Tools

<div class="grid cards clickable-cards neutral-border-cards" markdown>

- **[Data & Analytics](data-analytics.md)**

    - IBM Synthetic Data Sets

- **[Model Formats & Compilers](model-formats.md)**

    - ONNX
    - PMML
    - IBM Z Deep Learning Compiler (zDLC)

- **[Inference & Serving](inference-serving.md)**

    - IBM Z Accelerated for Triton Inference Server
    - IBM Z Accelerated Serving for TensorFlow
    - Red Hat AI Inference Server on IBM LinuxONE

- **[AI Platforms](ai-platforms.md)**

    - AI Optimizer for IBM LinuxONE
    - Red Hat OpenShift AI
    - watsonx.ai
    - watsonx.governance

- **[Hardware](hardware-solutions.md)**

    - Telum and the IBM Integrated Accelerator for AI
    - IBM Spyre Accelerator

- **[Turnkey and Embedded AI ISV Solutions](turnkey-solutions.md)**

    - Embedded AI Core Banking & Payment Solutions
    - ISV Packaged AI Solutions

</div>
