---
title: AI on LinuxONE 101 - Overview & Getting Started
description: Implement AI for business where your enterprise data and transactions reside, enabling real-time intelligence, minimizing latency, and maintaining data colocation on the world's most secure and resilient enterprise Linux server.
---

<div class="home-hero" markdown>

# AI on LinuxONE 101

Implement AI for business where your enterprise data and transactions reside, enabling real-time intelligence, minimizing latency, and maintaining data colocation on the world's most secure and resilient enterprise Linux server.

[Explore use cases →](use-cases/overview.md){ .md-button .md-button--primary } [View AI lifecycle →](prepare-data/lifecycle-overview.md){ .md-button }

</div>

## What is AI on IBM LinuxONE { #what-is-ai }

Artificial Intelligence (AI) is enabling organizations to unlock greater value from their data through predictive insights and intelligent decision-making. IBM LinuxONE is a highly secure, scalable, and energy-efficient enterprise Linux platform designed to run critical Linux workloads while supporting modern data and AI applications — with AI acceleration built in, so you can run AI directly on the server that already runs your business. By bringing AI closer to enterprise data and core business processes, IBM LinuxONE helps organizations accelerate innovation. IBM LinuxONE provides a trusted foundation for deploying AI at scale while meeting the demanding requirements of enterprise environments.

------------------------------------------------------------------------

## Built-in AI acceleration { #ai-built-in }

<div class="grid cards no-hover-cards" markdown>

- :material-chip:{ .lg }

    **Telum I / Telum II**

    An AI accelerator inside LinuxONE 4/5 that supports real-time, low-latency inferencing for enterprise applications, close to your data.

    [Learn more →](products-tools/hardware-solutions.md#telum)

- :material-expansion-card:{ .lg }

    **IBM Spyre Accelerator**

    An AI inferencing accelerator card that enables additional use cases on your secure on-prem Linux server, including generative AI.

    [Learn more →](products-tools/hardware-solutions.md#spyre)

</div>

## Key Benefits { #what-you-can-build }

<div class="grid cards no-hover-cards" markdown>

- :material-brain:{ .lg }

    **Real-time AI for online transaction processing (OLTP)**

    The on-chip AI accelerator enables low-latency inference, analyzing data as online transaction processing (OLTP) transactions occur. Memory coherence and direct fabric access eliminate bottlenecks for seamless AI execution.

- :material-chart-line:{ .lg }

    **Higher AI throughput**

    Using a single integrated accelerator for AI on an online transaction processing (OLTP) workload on IBM LinuxONE Emperor 5 matches the throughput of running inferencing on a compared remote x86 server with 13 cores.[^1]

- :material-speedometer:{ .lg }

    **Accelerated AI performance**

    With IBM LinuxONE Emperor 5, process up to 450 billion inference operations per day with 1 ms response time using a Credit Card Fraud Detection Deep Learning model.[^2]

</div>

------------------------------------------------------------------------

## Where to start { #where-to-start }

The path to get started with AI on IBM® LinuxONE today.

### Step 1 — Connect with the team { .section-label }

IBM's investment in partnering with clients.

<div class="grid cards" markdown>

- <span class="step-badge">1</span>

    **Client briefing**

    Discussion and demonstration of AI on IBM® LinuxONE strategy and capabilities. Understand where how AI can be leveraged for impact in your business.

    *1–2 hours · onsite or virtual*

    To schedule: <aionz@us.ibm.com>

- <span class="step-badge">2</span>

    **Discovery Workshop**

    Engage with an AI on IBM LinuxONE expert team to identify and ideate on candidate use cases, identify the value delivered by AI on IBM® LinuxONE, and scope a project architecture.

    *½–1 day · onsite or virtual*

    To schedule: <aionz@us.ibm.com>

- <span class="step-badge">3</span>

    **Pilot / Proof of Concept**

    Collaborate with a multi-disciplinary IBM team to jointly innovate and rapidly demonstrate AI on IBM® LinuxONE value.

    *4–6 weeks*

    To schedule: <aionz@us.ibm.com>

</div>

### Step 2 — Explore and learn { .section-label }

<div class="grid cards home-blocks" markdown>

- :material-magnify:{ .lg }

    <span class="eyebrow">Use Cases</span>

    **I want to see real examples**

    Explore concrete use case examples and pre-built solution blueprints — from fraud detection and anti-money laundering to document processing — that guide you through the full AI lifecycle on IBM LinuxONE.

    [Explore use cases →](use-cases/overview.md)

- :material-clipboard-list-outline:{ .lg }

    <span class="eyebrow">AI Lifecycle</span>

    **I want to learn the AI lifecycle**

    Navigate every stage of the AI lifecycle on IBM LinuxONE — from data preparation and model training through deployment, serving, and governance — with guidance on which products fit each phase.

    [Start the AI lifecycle →](prepare-data/lifecycle-overview.md)

- :material-package-variant-closed:{ .lg }

    <span class="eyebrow">Products &amp; Tools</span>

    **I want to explore the IBM LinuxONE AI stack**

    Browse a catalog of IBM LinuxONE AI products — from hardware accelerators and ML frameworks to inference servers and governance platforms — spanning IBM, open source, and ISV offerings.

    [Browse products & tools →](products-tools/overview.md)

</div>

------------------------------------------------------------------------

## Contact Us { #contact }

Have questions about AI on IBM LinuxONE, want to request a workshop, or looking to connect with the team? Reach out to us directly at <aionz@us.ibm.com>.

[^1]: Disclaimer: Performance results are based on IBM® internal tests running on IBM Systems Hardware of machine type 9175. The OLTP application and PostgreSQL was deployed on the IBM Systems Hardware. The Credit Card Fraud Detection (CCFD) ensemble AI setup consists of two models (LSTM, TabFormer). On IBM Systems Hardware, running the OLTP application with IBM Z Deep Learning Compiler (zDLC) compiled jar and IBM Z Accelerated for NVIDIA® Triton™ Inference Server locally and processing the AI inference operations on cores and the Integrated Accelerator for AI versus running the OLTP application locally and processing remote AI inference operations on a x86 server running NVIDIA Triton Inference Server with OpenVINO™ runtime backend on CPU (with AMX). Each scenario was driven from Apache JMeter™ 5.6.3 with 64 parallel users. IBM Systems Hardware configuration: 1 LPAR running Ubuntu 24.04 with 7 dedicated cores (SMT), 256 GB memory, and IBM FlashSystem® 9500 storage. The Network adapters were dedicated for NETH on Linux. x86 server configuration: 1 x86 server running Ubuntu 24.04 with 28 Emerald Rapids Intel® Xeon® Gold CPUs @ 2.20 GHz with Hyper-Threading turned on, 1 TB memory, local SSDs, UEFI with maximum performance profile enabled, CPU P-State Control and C-States disabled. Results may vary.

[^2]: Disclaimer: Performance result is extrapolated from IBM® internal tests running on IBM Systems Hardware of machine type 9175. The benchmark was executed with 1 thread performing local inference operations using a LSTM based synthetic Credit Card Fraud Detection model to exploit the Integrated Accelerator for AI. A batch size of 160 was used. IBM Systems Hardware configuration: 1 LPAR running Red Hat® Enterprise Linux® 9.4 with 6 cores (SMT), 128 GB memory. Results may vary.
