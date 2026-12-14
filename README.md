# Liresh NV

I build applied AI tools that find patterns in everyday data and multi-agent systems that coordinate work from farm inventory to food rescue.

**[Explore my builds](#islands) · [Visit my portfolio](https://liresh.online)**

AI/ML undergraduate at Rajalakshmi Engineering College · Chennai, India

![Ship’s navigation display with a radar sweep and a gold course marker](assets/navigation.svg)

<a name="islands"></a>

## Six Builds · Six Islands

![Grand Line route chart connecting AURA, SkillDex, InvoiceIQ, Project Poseidon, Agent Agro, and GOTCHA](assets/islands.svg)

[AURA](#aura) · [SkillDex](#skilldex) · [InvoiceIQ](#invoiceiq) · [Project Poseidon](#project-poseidon) · [Agent Agro](#agent-agro) · [GOTCHA](#gotcha)

### AURA

See how your facial expressions change during a webcam session.

[Explore the source](https://github.com/lireshnv/AURA)

<details>
<summary>Inside the build</summary>

The first usable frames establish a personal baseline. A FastAPI service combines changes in facial landmarks with DeepFace scores and smooths them over time. The dashboard shows the estimate alongside signal reliability.

<img src="assets/projects/aura-chopper.webp" width="88" alt="Chopper-inspired artwork for AURA" />

</details>

### SkillDex

Pick a target role and see which skills to learn next.

[Try SkillDex](https://skilldex-delta.vercel.app/) · [Explore the source](https://github.com/lireshnv/skilldex)

<details>
<summary>Inside the build</summary>

SkillDex turns coursework and project experience into a graph of related skills. Comparing that graph with a role’s requirements reveals gaps and helps put the next steps in order.

<img src="assets/projects/skilldex-robin.webp" width="88" alt="Robin-inspired artwork for SkillDex" />

</details>

### InvoiceIQ

Follow a sample invoice from extracted line items to an approval decision.

[Read the walkthrough](https://github.com/lireshnv/my-portfolio/blob/HEAD/src/data/projects.ts#L86)

<details>
<summary>Inside the build</summary>

The portfolio walkthrough uses a simulated invoice to show a zero-OCR pipeline. It checks totals and vendor records, then shows why an invoice moves forward, goes on hold, or needs review.

<img src="assets/projects/invoiceiq-nami.webp" width="88" alt="Nami-inspired artwork for InvoiceIQ" />

</details>

### Project Poseidon

Trace a simulated water-quality anomaly from its first signal to a public-health alert.

[Read the walkthrough](https://github.com/lireshnv/my-portfolio/blob/HEAD/src/data/projects.ts#L136)

<details>
<summary>Inside the build</summary>

The walkthrough compares environmental readings with a baseline, then examines where and when unusual readings cluster. The resulting risk assessment determines which patterns warrant review.

<img src="assets/projects/poseidon-shirahoshi.webp" width="88" alt="Shirahoshi-inspired artwork for Project Poseidon" />

</details>

### Agent Agro

Follow a harvest from farm inventory through food rescue and delivery planning.

[Explore the source](https://github.com/lireshnv/agent-agro)

<details>
<summary>Inside the build</summary>

Five agents cover farm insights, harvest inventory, food rescue, logistics, and coordination. Inventory connects the farm and rescue sides of the workflow by recording what is available to move.

<img src="assets/projects/agent-agro-usopp.webp" width="88" alt="Usopp-inspired artwork for Agent Agro" />

</details>

### GOTCHA

Find a saved screenshot by what it means, even when you’ve forgotten when you took it.

[Read the project walkthrough](https://github.com/lireshnv/IQOO-Code_Red)

<details>
<summary>Inside the build</summary>

The project describes an on-device workflow that groups related screenshots and surfaces details such as dates and deadlines. Its walkthrough follows a screenshot from capture through search and reminders.

<img src="assets/projects/gotcha-franky.webp" width="88" alt="Franky-inspired artwork for GOTCHA" />

</details>

## Toolkit

- **AI and data** · Python, PyTorch, TensorFlow, and OpenCV. In AURA, facial landmarks provide a second signal alongside the expression classifier.
- **Backend systems** · FastAPI, Node.js, and SQL. AURA’s Python API sends session estimates to its React dashboard.
- **Interfaces** · React, TypeScript, and Next.js. SkillDex uses Next.js to present a learner’s skill profile and next steps.

[More repositories](https://github.com/lireshnv) · [DSA practice](https://github.com/lireshnv/Leetcode)

Explore another build on [my portfolio](https://liresh.online), or [connect with me on LinkedIn](https://www.linkedin.com/in/liresh-nv/).
