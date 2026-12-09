---
title: AI Hardware Accelerators - IBM Telum II & Spyre on LinuxONE
description: On-chip AI acceleration with IBM Telum II and generative AI with the IBM Spyre Accelerator on IBM LinuxONE 5.
---

# Hardware Accelerators

Telum II and Spyre are the two AI accelerators available with IBM LinuxONE 5. Telum II has an on-chip AI accelerator designed for real-time inference on traditional ML and deep learning models. IBM Spyre Accelerator is a separate card-based accelerator built for generative AI and large model workloads.

<div id="telum"></div>

??? note "Telum and the IBM Integrated Accelerator for AI"

    #### What is the IBM Integrated Accelerator for AI?

    The IBM Integrated Accelerator for AI is an on-chip AI accelerator available on the IBM Telum chip, part of IBM LinuxONE 4 and IBM LinuxONE 5 servers. It is designed to enable high-throughput, low-latency inference for deep learning and machine learning workloads.

    You can build and train your models on any platform, including Linux on IBM LinuxONE. When you are ready to deploy, your models receive transparent acceleration and optimization on-chip, leveraging the best available acceleration for the model type.

    The IBM Integrated Accelerator for AI is more than just a matrix multiplication accelerator. It provides optimization and acceleration for a broad set of complex functions commonly found in deep learning and machine learning models, enabling a wider range of AI operations to run directly on-chip.

    #### Why the Integrated Accelerator?

    - **On-chip, no GPU required** – AI inference runs directly on the Telum processor with no external accelerator required for many AI workloads.
    - **High throughput, low latency** – Designed to support real-time inferencing for enterprise applications, helping organizations make AI-driven decisions close to their data.
    - **Transparent acceleration** – Supported frameworks automatically offload eligible operations to the accelerator without requiring application redesign or model rewrites.
    - **Security and compliance** – AI workloads run on the same highly secure LinuxONE platform where enterprise applications and data reside, helping reduce data movement while supporting governance and compliance requirements.

    #### Example Use Cases

    <div class="grid cards no-hover-cards" markdown>

    - **Real-Time Fraud Detection**

        Analyze transactions and business events as they occur to help detect fraudulent activity while maintaining low-latency response times.

    - **Risk Analysis**

        Apply predictive AI models to evaluate financial, operational, or business risk in real time.

    - **Recommendation Systems**

        Deliver intelligent recommendations and personalized experiences using machine learning models running close to enterprise data.

    - **Enterprise AI Applications**

        Support AI-powered business applications that require scalable and efficient inferencing across enterprise workloads.

    </div>

    #### Supported Operations by Machine Generation

    The following operations are supported on the accelerator by machine generation. Telum II on IBM LinuxONE 5 adds significant new capabilities, including INT8 quantization, Layer Normalization, Gelu, and additional tensor operations.

    ??? note "View supported operations table"

        | Operation | LinuxONE 4 (Telum) | LinuxONE 5 (Telum II) |
        |----|----|----|
        | LSTM Activation | ✓ | ✓ |
        | GRU Activation | ✓ | ✓ |
        | Fused Matrix Multiply, Bias op | ✓ | \+ transpose, INT8 quantization |
        | Fused Matrix Multiply (w/ broadcast) | ✓ | \+ transpose, INT8 quantization |
        | Batch Normalization | ✓ | ✓ |
        | Fused Convolution, Bias Add, Relu | ✓ | ✓ |
        | L2 Norm | — | ✓ |
        | Layer Normalization | — | ✓ |
        | Max Pool 2D | ✓ | ✓ |
        | Average Pool 2D | ✓ | ✓ |
        | Softmax | ✓ | ✓ |
        | Relu | ✓ | ✓ |
        | Leaky Relu | — | ✓ |
        | Gelu | — | ✓ |
        | Tanh | ✓ | ✓ |
        | Sigmoid | ✓ | ✓ |
        | Add / Subtract / Multiply / Divide | ✓ | ✓ |
        | Min / Max / Log | ✓ | ✓ |
        | Square root | — | ✓ |
        | Transform (Tensor) | — | ✓ |
        | Reduce | — | ✓ |

    The supported operations remain identical because the Integrated Accelerator for AI is the same Telum architecture available across IBM Z and LinuxONE systems.

    #### Using the Integrated Accelerator for AI

    Depending on your model type, there are a few essential approaches to leveraging the Integrated Accelerator for AI. These capabilities are available through IBM offerings and open-source software on LinuxONE.

    **For Deep Learning Models** (PyTorch, TensorFlow):

    - [ONNX models compiled with the IBM Z Deep Learning Compiler (zDLC)](model-formats.md#zdlc)
    - [IBM Z Accelerated for TensorFlow](ai-frameworks.md#tensorflow)
    - [IBM Z Accelerated for PyTorch](ai-frameworks.md#pytorch)

    These solutions can transparently leverage Integrated Accelerator capabilities available on LinuxONE.

    **For Traditional Machine Learning Models** (scikit-learn, XGBoost, LightGBM):

    - [IBM Z Accelerated SnapML](ai-frameworks.md#snapml) – optimized training and inference with accelerator support for machine learning workloads.

    **For Framework and Compiler Developers**:

    - [IBM zDNN](https://github.com/IBM/zDNN) – a low-level library that exposes Integrated Accelerator capabilities to frameworks and compilers. Available on major Linux distributions including Red Hat Enterprise Linux, Ubuntu, and SUSE Linux Enterprise Server.

    #### Related Technologies

    Organizations commonly use the Integrated Accelerator for AI alongside:

    - [Red Hat OpenShift AI](ai-platforms.md#rhoai)
    - [Red Hat AI Inference Server](inference-serving.md#rh-inference)
    - [watsonx.ai](ai-platforms.md#watsonx-ai)
    - [IBM Spyre Accelerator](#spyre)
    - [Triton Inference Server](inference-serving.md#triton)
    - [TensorFlow](ai-frameworks.md#tensorflow)
    - [PyTorch](ai-frameworks.md#pytorch)

    These technologies help organizations build, deploy, and scale AI workloads on LinuxONE while taking advantage of on-chip and accelerator-based inferencing capabilities.

    #### Telum vs. Spyre — Which to Use?

    <div class="grid cards no-hover-cards" markdown>

    - **Telum Integrated Accelerator**

        - Real-time transactional AI
        - Fraud detection at transaction speed
        - Risk and credit scoring
        - Payment authorization
        - Ultra-low latency, on-chip inference

    - **Spyre Accelerator**

        - Generative AI and LLMs
        - RAG and enterprise assistants
        - Code modernization
        - Large-scale batch inference
        - Model fine-tuning (on roadmap)

    </div>

    #### Getting Started

    - [IBM Telum processor announcement](https://www.ibm.com/products/z/telum)

<div id="spyre"></div>

??? note "IBM Spyre Accelerator"

    **AI Lifecycle:** [Deploy Models](../deploy-models/deploy-models.md) · [Serve Models](../serve-model/serve-model.md)

    The IBM Spyre Accelerator is an AI accelerator for LinuxONE Emperor 5 systems designed to support generative AI and foundation model inference. It provides dedicated AI compute for organizations running large AI models alongside enterprise Linux workloads.

    Spyre helps scale inference workloads such as large language models that enables use cases like retrieval-augmented generation (RAG), AI assistants, and other generative AI applications while allowing data and applications to remain on the LinuxONE platform.

    #### Key Capabilities

    - Dedicated AI acceleration for foundation model inference
    - Support for a curated set of IBM Granite, Llama, Mixtral, and other transformer-based models
    - Support for online and batch inference workloads
    - Scalable architecture with support for multiple accelerator cards in a single system
    - Support for FP16, INT8, and INT4 precision formats
    - Integration with AI platforms, serving frameworks, and inference runtimes
    - No accelerator programming required for most deployments

    #### On LinuxONE

    It is designed for organizations deploying and operating generative AI workloads on LinuxONE. Common use cases include AI assistants, document intelligence, enterprise search, knowledge assistants, code modernization, and other foundation model applications.

    Rather than serving as a model development platform, Spyre provides the infrastructure needed to run production inference workloads at scale.

    #### Common Software Integrations

    - [IBM watsonx.ai](ai-platforms.md#watsonx-ai)
    - [Red Hat OpenShift AI](ai-platforms.md#rhoai)
    - [Red Hat AI Inference Server](inference-serving.md#rh-inference)

    #### When to Consider Spyre

    Spyre may be a good fit when:

    - You need to deploy and serve foundation models on LinuxONE
    - Your AI strategy includes generative AI or large language models
    - You want to scale inference workloads while keeping applications and data on platform
    - You are building AI services using OpenShift AI, Red Hat AI Inference Server, vLLM, or Triton

    #### Getting Started

    - [IBM Spyre Accelerator content solution hub](https://www.ibm.com/support/z-content-solutions/spyre-accelerator-z-and-linuxone/)
    - [Red Hat AI Inference Server (Spyre serving runtime)](inference-serving.md#rh-inference)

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

- **[AI Platforms](ai-platforms.md)**

    - AI Optimizer for IBM LinuxONE
    - Red Hat OpenShift AI
    - watsonx.ai
    - watsonx.governance

- **[Turnkey and Embedded AI ISV Solutions](turnkey-solutions.md)**

    - Embedded AI Core Banking & Payment Solutions
    - ISV Packaged AI Solutions

</div>
