---
title: AI Governance
description: AI governance, monitoring, bias and drift detection, and compliance on IBM LinuxONE using watsonx.governance and TrustyAI on Red Hat OpenShift AI.
---

# AI Governance { #overview }

## AI Governance

AI governance is an ongoing stage of the AI lifecycle that focuses on monitoring, managing, and evaluating models after deployment. Common activities include tracking model performance, detecting drift, understanding model behavior, and supporting organizational governance and compliance requirements. IBM LinuxONE supports governance activities on the same platform where data and models reside.

Regulatory expectations around fairness, explainability, accountability, and auditability continue to grow — governing AI directly on IBM LinuxONE avoids unnecessary data movement, reduces latency, and helps maintain data sovereignty within organizational boundaries.

## What happens at this stage?

<div class="grid cards no-hover-cards" markdown>

- **Detect drift**

    Monitor for output drift (changing predictions) and feature drift (shifting input data patterns), identify the root cause, and rapidly rectify issues to maintain model accuracy and business reliability.

- **Explain decisions**

    Generate explanations for individual model predictions — supporting auditability, customer transparency, and regulatory requirements.

- **Ensure fairness and compliance**

    Identify and monitor for potential bias in model outcomes across demographic or protected groups, and produce documentation for regulatory review and audit.

</div>

## Who is this stage for?

AI governance is typically owned by **AI Governance Leads** and **AI Risk and Compliance Managers**, with ML Engineers, Data Scientists, and Data Engineers as key contributors. AI Governance Leads set compliance requirements and oversee model accountability; Data Scientists interpret monitoring results and determine when retraining is needed. On IBM LinuxONE, IT Architects ensure governance tooling integrates with existing Linux and containerized application infrastructure.

## Where to Start { #where-to-start }

Start with the governance capabilities available on IBM LinuxONE. The tools below run natively on IBM LinuxONE or are available in hybrid environments — all supporting governance without requiring data to leave the platform.

### Governance Tools on IBM LinuxONE { #governance-tools }

The following tools provide governance capabilities for models on IBM LinuxONE. TrustyAI runs directly within Red Hat OpenShift AI on IBM LinuxONE. watsonx.governance is now supported on IBM LinuxONE via IBM Software Hub 5.4.0 and is available both on-platform and off-platform.

??? note "Keep deployed models accountable without leaving your OpenShift environment · Red Hat OpenShift AI<br><span class='accordion-sub'>Your models are deployed on Red Hat OpenShift AI on IBM LinuxONE and you need bias detection, explainability, drift monitoring, and LLM guardrails integrated into your containerized AI platform.</span>"

    **→ Use TrustyAI within [Red Hat OpenShift AI](../products-tools/ai-platforms.md#rhoai).** TrustyAI is an open-source AI explainability and fairness toolkit integrated directly into Red Hat OpenShift AI on IBM LinuxONE. It provides continuous monitoring of deployed models, detects bias and drift, and enhances trust and accountability in AI systems.

    TrustyAI Assessment Services include:

    - **LLM Evaluation** — evaluates Large Language Models using multiple quality metrics, ensuring output accuracy, consistency, and relevance
    - **Guardrails** — protects LLM inputs and outputs; the Guardrails Orchestrator manages flow between user, model, and detectors, flagging sensitive data and harmful or toxic content

    *Common approach:* Deploy model through Red Hat OpenShift AI → Enable TrustyAI → Monitor predictions for bias, drift, and fairness → Generate explainability outputs for audit.

??? note "Govern AI across your organization from the platform where your data lives · watsonx.governance<br><span class='accordion-sub'>You want enterprise AI governance — model lineage tracking, fairness and drift monitoring, and audit documentation — running directly on IBM LinuxONE or across hybrid environments.</span>"

    **→ Use [watsonx.governance](../products-tools/ai-platforms.md#watsonx-governance).** IBM watsonx.governance allows organizations to monitor, track, and govern AI models directly on the platform where your most sensitive data resides.

    On IBM LinuxONE, watsonx.governance delivers three core capabilities:

    - **AI Factsheets** — automatic capture of model metadata, end-to-end lineage tracking, centralized audit documentation, and simplified regulatory reporting
    - **OpenScale Monitoring** — continuous monitoring of model quality, fairness monitoring for bias detection, drift detection for data and behavior changes, and explainability insights
    - **Watson Machine Learning** — model deployment and lifecycle management for ML workloads with integration into governance and monitoring

    *Common approach:* Deploy watsonx.governance on IBM LinuxONE via IBM Software Hub → Enable AI Factsheets for model lineage → Configure OpenScale Monitoring for fairness, drift, and explainability → Use compliance reporting for regulatory audit.

## Where to Go from Here { #next-steps }

You've reached the end of the AI lifecycle. Governance feeds back into the beginning — monitoring results inform retraining decisions, which restart the train → optimize → deploy → serve cycle.

<div class="grid cards clickable-cards" markdown>

- **[Use Cases & Solution Blueprints](../use-cases/use-cases.md)**

    See end-to-end examples of AI on IBM LinuxONE use cases — fraud detection, AML, credit risk, and more — including governance integration patterns.

- **[Getting Help & Resources](../getting-help/terminology.md)**

    Ready to begin? See resources, contacts, and IBM Technology Expert Labs services to help you start your AI on IBM LinuxONE journey.

</div>
