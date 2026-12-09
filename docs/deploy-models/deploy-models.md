---
title: Deploy Models
description: Package, compile, and deploy AI models on IBM LinuxONE using PMML, ONNX, the IBM Z Deep Learning Compiler, and Red Hat AI Inference Server.
---

# Deploy Models { #overview }

## Deploy Models

Before a model can be used in production, it often needs to be packaged, optimized, and prepared for its target runtime environment. This stage focuses on converting models into supported deployment formats, applying platform-specific optimizations, and preparing them for execution on IBM LinuxONE.

IBM LinuxONE supports multiple deployment paths based on the model type and target inference environment. Models developed with open-source and commercial frameworks — whether trained on LinuxONE or in a hybrid cloud environment — can be deployed using the same set of IBM LinuxONE deployment and serving technologies.

## What happens at this stage?

<div class="grid cards no-hover-cards" markdown>

- **Convert to a portable format**

    Export to ONNX (deep learning) or PMML (machine learning). Native TensorFlow SavedModels can deploy directly without conversion.

- **Optimize for h/w acceleration on IBM LinuxONE**

    Deep learning models and encoder LLMs: compile with zDLC after ONNX conversion to target the Telum on-chip AI accelerator. LLMs on Spyre are served natively — no ONNX conversion required.

- **Path to Production**

    Deploy your model to a production runtime on IBM LinuxONE — co-located with the enterprise data and Linux workloads it needs to score, with no data movement required.

- **Configure scoring endpoints**

    Set up the model to receive inference requests via a REST API or gRPC serving endpoint, integrated with your Linux applications and containerized services on IBM LinuxONE.

</div>

## Who is this stage for?

Optimization and deployment are typically owned by **ML Engineers** and **IT Architects**. The ML Engineer handles model conversion, compilation, and the deployment artifact. The IT Architect owns the infrastructure decisions — serving topology, containerization strategy, and integration with business applications on IBM LinuxONE. Data Scientists are stakeholders who validate that the deployed model performs as expected.

## Where to Start { #where-to-start }

The three subsections below each cover a distinct model type and deployment path: machine learning models, deep learning models and encoder LLMs targeting the Telum on-chip AI accelerator, and large language models on IBM Spyre Accelerator.

### Deploying Machine Learning Models { #machine-learning }

Machine learning models are deployed via PMML. Some model types (e.g., gradient boosting, random forest) use the Telum II on-chip AI accelerator; others run on native CPU.

??? note "Package a machine learning model in a portable format for production · PMML · IBM Z Accelerated SnapML<br><span class='accordion-sub'>You have a model trained with IBM Z Accelerated SnapML, scikit-learn, XGBoost, or another machine learning framework and need to move it to production on IBM LinuxONE.</span>"

    [PMML](../products-tools/model-formats.md#pmml) · [IBM Z Accelerated SnapML](../products-tools/ai-frameworks.md#snapml)

    **→ Export to [PMML](../products-tools/model-formats.md#pmml)** and deploy via IBM LinuxONE serving tools or Red Hat OpenShift AI. PMML provides a portable format that does not require the original training framework at inference time, and is supported by IBM LinuxONE serving tools.

    *Common approach:* Train with IBM Z Accelerated SnapML or scikit-learn → Export to PMML → Deploy and score via IBM LinuxONE serving tools or Red Hat OpenShift AI on IBM LinuxONE.

    *Note: IBM Z Accelerated SnapML is primarily a training technology. Deployment begins after exporting the PMML model.*

??? note "Deploy with a managed platform or shared inference server · Red Hat OpenShift AI · IBM Z Accelerated for Triton Inference Server<br><span class='accordion-sub'>You want model deployment, monitoring, and scoring endpoints managed through a platform or dedicated inference server on IBM LinuxONE.</span>"

    **→ Choose based on your environment:**

    **[Red Hat OpenShift AI](../products-tools/ai-platforms.md#rhoai)** — KServe-based model serving, deployment pipelines, and monitoring in a Kubernetes-native environment. Supports PMML and ONNX models.

    **[IBM Z Accelerated for Triton Inference Server](../products-tools/inference-serving.md#triton)** — Dedicated inference server supporting PMML and ONNX models. Best when you need a focused serving runtime without full platform overhead.

    *Common approach:* Export to PMML or ONNX → Deploy to your chosen runtime on IBM LinuxONE.

### Deploying Deep Learning Models and Encoder LLMs (Telum On-Chip Accelerator) { #deep-learning }

Deep learning models and encoder LLMs follow the same path to enable **Telum on-chip AI acceleration**: convert to ONNX, compile with the IBM Z Deep Learning Compiler (zDLC), and deploy via a serving platform. Encoder LLMs can also run on Spyre — see the next subsection.

??? note "Get a deep learning model or encoder LLM production-ready on IBM LinuxONE · ONNX · zDLC<br><span class='accordion-sub'>You have a neural network or encoder LLM trained with any framework and want to deploy it on the Telum on-chip AI accelerator.</span>"

    **→ Convert to [ONNX](../products-tools/model-formats.md#onnx), then compile with the [IBM Z Deep Learning Compiler (zDLC)](../products-tools/model-formats.md#zdlc).** zDLC optimizes the ONNX model for IBM LinuxONE hardware, generating a deployment artifact that leverages Telum on-chip AI acceleration automatically. The zDLC produces shared library files embeddable in applications independently of the original framework.

    *Common approach:* Export model to ONNX → Compile with zDLC → Deploy via [IBM Z Accelerated for Triton Inference Server](../products-tools/inference-serving.md#triton) or [Red Hat OpenShift AI](../products-tools/ai-platforms.md#rhoai) on IBM LinuxONE.

    *Note: Encoder LLMs can also be served on Spyre without ONNX conversion — see the next subsection. The right choice depends on your application SLAs and hardware availability.*

    *Note: If your model was built natively with IBM Z Accelerated for TensorFlow and you want to skip ONNX conversion, see **Deploy a TensorFlow model natively on IBM LinuxONE** below.*

??? note "Deploy a TensorFlow model natively on IBM LinuxONE · IBM Z Accelerated Serving for TensorFlow<br><span class='accordion-sub'>Your model was built with IBM Z Accelerated for TensorFlow and you want to skip ONNX conversion by deploying directly with IBM Z Accelerated Serving for TensorFlow.</span>"

    **→ Export as a TensorFlow SavedModel** and deploy with [IBM Z Accelerated Serving for TensorFlow](../products-tools/inference-serving.md#tf-serving). This avoids the ONNX conversion step while still leveraging Telum on-chip AI acceleration.

    *Common approach:* Train with IBM Z Accelerated for TensorFlow → Export SavedModel → Deploy to IBM Z Accelerated Serving for TensorFlow.

    *Note: The ONNX → zDLC path is also valid for TensorFlow models, giving access to [IBM Z Accelerated for Triton Inference Server](../products-tools/inference-serving.md#triton) or [Red Hat OpenShift AI](../products-tools/ai-platforms.md#rhoai) as serving platforms.*

### Deploying Large Language Models on Spyre { #llm-spyre }

**Decoder LLMs always use Spyre.** Encoder LLMs may also choose Spyre over the Telum on-chip AI accelerator depending on Application SLAs, model size, and hardware availability. The tools in this subsection are specific to Spyre-accelerated LLM workloads.

??? note "Decoder LLMs and encoder LLMs on Spyre · Red Hat AI Inference Server<br><span class='accordion-sub'>You are deploying a decoder LLM (e.g., Llama, Granite) or an encoder LLM on Spyre and want a dedicated inference server without the full Red Hat OpenShift AI platform. No ONNX conversion is required — LLMs are served natively.</span>"

    **→ Use [Red Hat AI Inference Server](../products-tools/inference-serving.md#rh-inference).** This is the recommended path for LLM inference on Spyre without requiring the full Red Hat OpenShift AI platform. Supports Granite, Llama, and other models — no ONNX conversion required. Not used for machine learning or deep learning models on the Telum II accelerator.

    *Common approach:* Source or fine-tune an LLM → Deploy natively via Red Hat AI Inference Server with Spyre acceleration on IBM LinuxONE.

??? note "Deploy LLMs with unified platform management · Red Hat OpenShift AI<br><span class='accordion-sub'>You need centralized pipeline management, model catalogs, and monitoring around your LLM deployment across Spyre and Telum II. No ONNX conversion is required for LLMs — they are served natively through the Red Hat AI Inference Server runtime embedded in OpenShift AI.</span>"

    **→ Use [Red Hat OpenShift AI](../products-tools/ai-platforms.md#rhoai).** Both Red Hat AI Inference Server and Red Hat OpenShift AI are valid paths for LLM inference on Spyre — no ONNX conversion required for either. Choose OpenShift AI when you need the broader platform: deployment pipelines, model governance, and unified management across Spyre and Telum II on IBM LinuxONE.

    *Common approach:* Deploy LLMs through OpenShift AI using the [Red Hat AI Inference Server](../products-tools/inference-serving.md#rh-inference) runtime for Spyre workloads, or [IBM Z Accelerated for Triton Inference Server](../products-tools/inference-serving.md#triton) for Telum II workloads — all managed from a unified AI platform on IBM LinuxONE.

??? note "Intelligently distribute inference workloads across on-platform and cloud environments · AI Optimizer for IBM Z and LinuxONE<br><span class='accordion-sub'>You have a hybrid deployment that spans IBM LinuxONE and other platforms (cloud, GPU clusters), and you need intelligent routing of LLM inference requests to the most optimal platform.</span>"

    **→ Use [AI Optimizer for IBM LinuxONE](../products-tools/ai-platforms.md#ai-optimizer).** AI Optimizer is a policy-driven inference gateway that routes inference requests to the most optimal endpoint (Spyre, Telum II, or external) and integrates [Red Hat AI Inference Server](../products-tools/inference-serving.md#rh-inference) for Spyre workloads.

    *Common approach:* Deploy AI Optimizer as the inference gateway on IBM LinuxONE → Register on-platform and external LLMs → Route inference requests to Spyre via the embedded Red Hat AI Inference Server or to an external environment based on configured policy.

## Next Steps { #next-steps }

<div class="grid cards clickable-cards" markdown>

- **[Serve Models](../serve-model/serve-model.md)**

    Make your deployed model accessible to applications — via REST API or gRPC from your Linux workloads and containerized services on IBM LinuxONE.

</div>
