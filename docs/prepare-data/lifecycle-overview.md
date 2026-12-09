# AI Lifecycle on IBM LinuxONE

## AI Lifecycle Overview { #overview }

IBM offers a broad set of AI technologies for IBM LinuxONE. Many products support more than one stage of the AI lifecycle and often work together. Use the sections below to explore where each product is commonly used, understand how products relate to one another, and see common paths organizations take when building AI solutions.

<div class="grid cards" markdown>

- **[Prepare Data](prepare-data.md)**

    Clean, transform, and engineer features to prepare data for AI models.

- **[Build & Train Models](../build-model/build-model.md)**

    Build machine learning and deep learning models on IBM LinuxONE or hybrid cloud, wherever your investments are.

- **[Deploy Models](../deploy-models/deploy-models.md)**

    Convert, optimize, and deploy your model into a production environment on IBM LinuxONE.

- **[Serve Models](../serve-model/serve-model.md)**

    Run trained models in production inference environments where they can process requests, generate predictions, and support operational workloads.

- **[AI Governance](../ai-governance/ai-governance.md)**

    Monitor, explain, and govern models in production for bias and drift detection, and regulatory compliance.

</div>

### IBM LinuxONE Products Used in the AI Lifecycle { #lifecycle-matrix }

Explore which products and tools support each stage of the AI lifecycle on **LinuxONE**.

| Product | Prepare Data | Build & Train Models | Deploy Models | Serve Models | AI Governance |
|----|----|----|----|----|----|
| [IBM Synthetic Data Sets](../products-tools/data-analytics.md#synthetic-data-sets) | ● |  |  |  |  |
| [IBM Z Accelerated SnapML\*](../products-tools/ai-frameworks.md#snapml) |  | ★ |  |  |  |
| [IBM Z Accelerated for TensorFlow\*](../products-tools/ai-frameworks.md#tensorflow) |  | ● | ★ |  |  |
| [IBM Z Accelerated for PyTorch\*](../products-tools/ai-frameworks.md#pytorch) |  | ● | ★ |  |  |
| [ONNX & IBM Z Deep Learning Compiler\*](../products-tools/model-formats.md#zdlc) |  |  | ● |  |  |
| [IBM Z Accelerated Serving for TensorFlow\*](../products-tools/inference-serving.md#tf-serving) |  |  | ● | ● |  |
| [IBM Z Accelerated for Triton Inference Server\*](../products-tools/inference-serving.md#triton) |  |  | ● | ★ |  |
| [AI Optimizer for LinuxONE](../products-tools/ai-platforms.md#ai-optimizer) |  |  |  | ● |  |
| [Red Hat OpenShift AI](../products-tools/ai-platforms.md#rhoai) | ● | ● | ● | ★ | TrustyAI |
| [Red Hat AI Inference Server](../products-tools/inference-serving.md#rh-inference) |  |  |  | ● |  |
| [watsonx.ai](../products-tools/ai-platforms.md#watsonx-ai) |  | ● | ● | ★ |  |
| [watsonx.governance](../products-tools/ai-platforms.md#watsonx-governance) |  |  |  |  | ● |

**\*** Available in IBM Container Registry, with support included in AI Toolkit for IBM Z and IBM LinuxONE

★ = Most used capability
