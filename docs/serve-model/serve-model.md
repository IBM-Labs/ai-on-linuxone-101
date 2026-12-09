---
title: Serve Models
description: Serve AI models on IBM LinuxONE with Triton Inference Server, TensorFlow Serving, Red Hat AI Inference Server, and AI Optimizer.
---

# Serve Models { #overview }

## Serve Models

Serving is the stage where a deployed model is made available for production use. On IBM LinuxONE, as soon as a model is deployed a scoring endpoint is created — with a scoring endpoint, your model is ready to be served. This stage focuses on invoking that endpoint from your applications and managing the model in production over time.

The invocation method depends on your runtime — models are invoked via REST or gRPC, with the exact endpoint format determined by the serving platform. Invocation happens directly on IBM LinuxONE, close to enterprise data, reducing latency and enabling AI to be embedded into your Linux applications and containerized services.

## What happens at this stage?

<div class="grid cards no-hover-cards" markdown>

- **Infuse AI into your application**

    Invoke the scoring endpoint created at deploy time via REST or gRPC, directly from applications co-located with enterprise data on IBM LinuxONE.

- **Handle production traffic**

    Configure dynamic batching, concurrency, and throughput settings to handle inference requests at high throughput and low latency while meeting SLA requirements on IBM LinuxONE.

- **Manage model versions**

    Support model versioning and controlled updates, allowing new model versions to be swapped in, tested, and rolled back with minimal disruption to production workloads if needed.

</div>

## Who is this stage for?

Serving is typically owned by **ML Engineers** and **Application Architects**, with Data Scientists as stakeholders validating that the serving layer produces correct outputs. Line of Business and IT Architects set the SLA and throughput requirements the serving layer should meet.

## Where to Start { #where-to-start }

Your invocation method follows from the runtime your model was deployed to. The accordions below map to each runtime available on IBM LinuxONE. Encoder LLMs can run on either Telum (Triton) or Spyre (Red Hat AI Inference Server) — see the relevant accordion for each.

### Invoking Models on Telum (Machine Learning, Deep Learning, and Encoder LLMs) { #telum-runtimes }

Models deployed through Telum-based runtimes on IBM LinuxONE are invoked via REST or gRPC endpoints from your Linux applications and containerized services. The runtime you deployed to determines how you call the endpoint.

??? note "Invoke a model served by IBM Z Accelerated for Triton Inference Server<br><span class='accordion-sub'>Your model — machine learning (PMML or ONNX), deep learning (zDLC-compiled ONNX), or encoder LLM — is deployed in IBM Z Accelerated for Triton Inference Server on IBM LinuxONE.</span>"

    [IBM Z Accelerated for Triton Inference Server](../products-tools/inference-serving.md#triton)

    **→ Invoke via gRPC or REST.** IBM Z Accelerated for Triton Inference Server exposes both gRPC and HTTP/REST endpoints. Call the endpoint directly from your Linux application or containerized service co-located on IBM LinuxONE. Supports concurrent model execution and dynamic batching.

    *Common approach:* Send inference requests to the Triton gRPC or REST endpoint from your Linux application on IBM LinuxONE.

??? note "Invoke a TensorFlow model served by IBM Z Accelerated Serving for TensorFlow<br><span class='accordion-sub'>Your TensorFlow SavedModel is deployed in IBM Z Accelerated Serving for TensorFlow on IBM LinuxONE.</span>"

    [IBM Z Accelerated Serving for TensorFlow](../products-tools/inference-serving.md#tf-serving)

    **→ Invoke via HTTP REST or gRPC.** IBM Z Accelerated Serving for TensorFlow exposes HTTP REST and gRPC interfaces. Call the endpoint directly from your application on IBM LinuxONE, leveraging Telum on-chip acceleration for each inference request.

    *Common approach:* Send inference requests to the IBM Z Accelerated Serving for TensorFlow REST or gRPC endpoint from your application on IBM LinuxONE.

??? note "Invoke a model managed by Red Hat OpenShift AI<br><span class='accordion-sub'>Your model is deployed and managed through Red Hat OpenShift AI on IBM LinuxONE — covering Telum and Spyre workloads across multiple teams.</span>"

    [Red Hat OpenShift AI](../products-tools/ai-platforms.md#rhoai)

    **→ Invoke via REST or gRPC through the KServe endpoint.** Red Hat OpenShift AI exposes model endpoints via KServe — call the REST or gRPC endpoint from your application on IBM LinuxONE. Includes model version tracking via the centralized model registry and fairness monitoring via TrustyAI.

    *Common approach:* Send inference requests to the KServe REST or gRPC endpoint managed by Red Hat OpenShift AI from your Linux application on IBM LinuxONE.

    *Note: Red Hat OpenShift AI also handles model versioning and controlled rollbacks through its model catalog and deployment pipelines.*

### Invoking Large Language Models on Spyre { #llm-spyre }

**Decoder LLMs always use the Spyre accelerator.** Encoder LLMs may also choose Spyre over Telum depending on application SLAs and hardware availability. Applications invoke Spyre-accelerated LLMs via an OpenAI-compatible REST API — no ONNX conversion is required.

??? note "Invoke an LLM served by Red Hat AI Inference Server<br><span class='accordion-sub'>Your LLM is deployed on Spyre via Red Hat AI Inference Server on IBM LinuxONE.</span>"

    [Red Hat AI Inference Server](../products-tools/inference-serving.md#rh-inference)

    **→ Invoke via OpenAI-compatible REST API.** Red Hat AI Inference Server exposes an OpenAI-compatible REST API. Call the endpoint from your application using standard OpenAI client libraries or any HTTP client. Supports Granite, Llama, and other models on IBM LinuxONE Spyre.

    *Common approach:* Send inference requests to the Red Hat AI Inference Server REST endpoint from your application on IBM LinuxONE.

??? note "Invoke an LLM managed by Red Hat OpenShift AI<br><span class='accordion-sub'>Your LLM is deployed through Red Hat OpenShift AI on IBM LinuxONE, with model version tracking and governance.</span>"

    [Red Hat OpenShift AI](../products-tools/ai-platforms.md#rhoai)

    **→ Invoke via REST through the OpenShift AI model endpoint.** Red Hat OpenShift AI manages the Red Hat AI Inference Server runtime for Spyre workloads — invoke via the same OpenAI-compatible REST API, with monitoring, alerting, and scaling managed by the platform.

    *Common approach:* Send inference requests to the OpenShift AI model endpoint from your application on IBM LinuxONE.

### Routing Inference Across Environments { #hybrid-routing }

For hybrid deployments spanning IBM LinuxONE and external platforms, AI Optimizer acts as a rule-based gateway routing inference requests across Spyre, Telum, and external environments from a single endpoint.

??? note "Route inference traffic across on-platform and cloud environments · AI Optimizer for IBM Z and LinuxONE<br><span class='accordion-sub'>You have a hybrid environment spanning IBM LinuxONE and other platforms and need to route inference requests across on-platform and external endpoints from a single gateway.</span>"

    [AI Optimizer for IBM Z and LinuxONE](../products-tools/ai-platforms.md#ai-optimizer)

    **→ Invoke via the AI Optimizer gateway REST endpoint.** AI Optimizer for IBM Z and LinuxONE acts as a rule-based inference gateway — send inference requests to the gateway, which routes them to on-platform endpoints (Spyre or Telum) or external environments based on built-in routing strategies. Integrates with Red Hat AI Inference Server for Spyre workloads.

    *Common approach:* Send inference requests to the AI Optimizer gateway endpoint on IBM LinuxONE — requests are routed to Spyre, Telum, or an external environment based on configured policy.

## Next Steps { #next-steps }

<div class="grid cards clickable-cards" markdown>

- **[AI Governance](../ai-governance/ai-governance.md)**

    Monitor your production model for bias, drift, and fairness on IBM LinuxONE. Use watsonx.governance and TrustyAI in Red Hat OpenShift AI to meet regulatory requirements.

</div>
