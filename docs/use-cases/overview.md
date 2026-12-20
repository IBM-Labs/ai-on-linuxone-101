---
title: Use Cases Overview
description: Explore common AI entry points on IBM LinuxONE including turnkey and embedded ISV solutions, IBM and vendor models, and custom model development.
---

# Use Cases & AI Entry Points

## Overview { #overview }

Organizations adopt AI on IBM LinuxONE differently based on their business goals, existing skills, and time-to-value requirements. Some deploy a pre-built turnkey solution, others lift and shift an existing model to take advantage of LinuxONE's hardware acceleration, and others build their own models end-to-end. Understanding these entry points helps you identify the right products, skills, and lifecycle stages for your AI journey.

### The Three AI Entry Points { #ai-entry-points }

While AI implementations vary, many follow a similar path from identifying a business problem to delivering AI-driven outcomes. The three entry points below reflect common approaches organizations take when adopting AI on IBM LinuxONE.

![The Three AI Entry Points: Turnkey solution, Select model via IBM or vendor, and Build your own model, all leading to Deploy model and application calls to AI](ai-entry-points-diagram.png)


<div class="grid cards entry-point-cards" markdown>

- **1 — Turnkey and Embedded AI ISV Solutions**

    *Pre-integrated & packaged solutions for specific business use cases.*

    Ecosystem partners offer pre-built AI solutions ready to deploy with minimal setup. These solutions embed AI directly into core banking and payments platforms or provide vendor-managed models purpose-built for specific domains.

    **When to choose this entry point**

    - No data science skills in-house
    - Intend to shorten time to value
    - A proven, pre-built solution already exists for your use case
    - Prefer a managed or embedded AI experience

    [Browse Turnkey and Embedded AI ISV Solutions →](../products-tools/turnkey-solutions.md)

- **2 — Select a Model via IBM or Vendor**

    *Lift and shift an existing model to IBM LinuxONE inferencing acceleration.*

    Choose a foundation model, open-source model, or vendor-supplied model and deploy it on IBM LinuxONE using IBM's inferencing infrastructure and hardware acceleration. No model training required — focus is on model formatting, serving, and integration.

    **When to choose this entry point**

    - No data science skills in-house but want to leverage existing models
    - Want to take advantage of inferencing acceleration on IBM LinuxONE
    - Deploying a foundation model or LLM for generative AI workloads
    - Moving models from another platform to LinuxONE

- **3 — Build Your Own Model**

    *Full AI lifecycle — from your enterprise data to your deployed model.*

    When no existing model meets your needs, build one. This entry point covers the full lifecycle: find and prepare data, train a model on your enterprise data, convert and optimize it, and serve it in production on IBM LinuxONE using hardware-accelerated inferencing.

    **When to choose this entry point**

    - Data science skills are available in-house
    - Need higher control over model creation and training
    - Existing models do not provide sufficient accuracy or coverage
    - Want to leverage tool investment across multiple use cases

</div>

---

### Which Entry Point Is Right for You? { #which-entry-point }

<div class="no-row-hover" markdown>

| If you want to… | Entry Point |
|----|----|
| Adopt AI quickly with no model training or data science team | 1 — Turnkey and Embedded AI ISV Solutions |
| Deploy a proven IBM, open-source, or vendor model on LinuxONE hardware acceleration | 2 — Select a Model |
| Train a model on your own data and own the full AI lifecycle | 3 — Build Your Own |

</div>

Once you've identified your entry point, explore the [AI Lifecycle](../prepare-data/lifecycle-overview.md) for implementation guidance, and [Products & Tools](../products-tools/overview.md) for a full catalog of available technologies on IBM LinuxONE.

---

## Additional Use Case Resources { #next-steps }

<div class="grid cards clickable-cards" markdown>

- **[Solution Blueprints — Coming Soon](use-cases.md)**

    End-to-end solution blueprints for AI on IBM LinuxONE are coming soon.

- **[Additional Solution Blueprints](ai-solution-template.md)**

    Explore more AI solution patterns covering generative AI, fraud detection, credit risk, health insurance claims, data preprocessing, and anti-money laundering.

- **[AI Lifecycle](../prepare-data/lifecycle-overview.md)**

    Follow the end-to-end AI lifecycle on IBM LinuxONE — from preparing data and training models to deploying, serving, and governing AI in production.

- **[Products & Tools](../products-tools/overview.md)**

    Browse the full catalog of IBM LinuxONE AI products and tools across the lifecycle — from Snap ML and TensorFlow to watsonx.ai and Red Hat OpenShift AI.

</div>
