# **Methods**
*A structured overview of practical techniques for studying transformer internals.*

Mechanistic interpretability (MI) combines **theoretical understanding** with **hands-on analysis tools**.  
This Methods section provides a modular, scalable set of techniques used to identify mechanisms, circuits, head types, and latent features across transformer models.

This page serves as a **navigation hub**.  
Each method category links to its own dedicated subpage.

---

# **1. What MI Methods Aim to Uncover**

Transformers can be studied at multiple internal levels:

- **Mechanisms** — functional behaviors (e.g., Induction, Coreference)  
- **Head Types & MLP Roles** — component-level contributions  
- **Circuits** — multi-layer implementations  
- **Depth Zones** — Early → Middle → Late → Final structure  
- **Latent Features** — discovered via Sparse Autoencoders (SAEs)  

The methods below are used to reveal these structures.

---

# **2. Core Method Categories**

## **📌 Tools for MI Research**
High-level tooling overview:
- TransformerLens  
- Sparse Autoencoders (SAEs)  
- Logit Lens / Tuned Lens  
- Visualization tools  
- Model-editing frameworks (ROME, MEMIT, PMET, SERAC)

👉 See: **[[Methods/Tools]]**

---

## **📌 Standard Workflows**
Step-by-step workflows used across MI:
- Identifying a mechanism  
- Locating responsible heads  
- Tracing a circuit  
- Feature-level analysis with SAEs  
- Validation & generalization  

👉 See: **[[Methods/Workflows]]**

---

## **📌 Experimental Design**
Best practices for rigorous interpretability work:
- controlled prompts & contrast pairs  
- adversarial tests  
- layer targeting  
- patch vs ablate  
- cross-model invariance  
- failure-case analysis  

👉 See: **[[Methods/Experimental-Design]]**

---

## **📌 Sparse Autoencoders (SAEs)**
Central technique for revealing latent features:
- feature extraction  
- monosemantic directions  
- resolving superposition  
- linking features to mechanisms and circuits  
- feature patching & interventions  

👉 See: **[[Methods/Sparse-Autoencoders]]**

---

## **📌 Activation Patching**
Primary causal tool:
- layer/attention/MLP patching  
- feature-level patching  
- minimal-circuit identification  
- causal scrubbing workflows  

👉 See: **[[Methods/Activation-Patching]]**

---

## **📌 Ablation Techniques**
Component-level analysis:
- per-head ablations  
- per-layer removal  
- structured vs random ablation  
- interpreting ablation side-effects  

👉 See: **[[Methods/Ablation]]**

---

## **📌 Logit Lens & Tuned Lens**
Depth-wise analysis tools:
- tracking semantic development  
- identifying “lock-in” layers  
- understanding representation sharpening  

👉 See: **[[Methods/Logit-Lens]]**

---

## **📌 Feature-Level Analysis**
Beyond SAEs:
- feature clustering  
- evolution across depth  
- feature–mechanism mapping  
- latent state tracking  
- dictionaries & monosemanticity metrics  

👉 See: **[[Methods/Feature-Analysis]]**

---

## **📌 Model Editing**
Used to test factual recall, routing, and feature causality:
- ROME  
- MEMIT  
- PMET  
- SERAC  
- editing-by-feature  

👉 See: **[[Methods/Model-Editing]]**

---

## **📌 Visualization Techniques**
For exploration and documentation:
- attention heatmaps  
- circuit flow diagrams  
- residual stream decomposition  
- SAE feature activation plots  
- per-layer semantic maps  

👉 See: **[[Methods/Visualization]]**

---

# **3. Example Workflows**
Hands-on guides showing these tools in action:
- Induction circuit reconstruction  
- Safety pipeline tracing  
- Coreference + entity-tracking workflow  
- Feature extraction & patching with SAEs  

👉 See: **`Methods/Examples/`**

---

# **4. Choosing the Right Method**

| Goal | Recommended Methods |
|------|----------------------|
| Identify a behavior | Contrast prompts, TLens analysis |
| Find responsible heads | Attention maps, per-head ablation |
| Map a circuit | Sequential activation patching |
| Interpret latent structure | Sparse Autoencoders |
| Validate causality | Patch > ablate |
| Analyze safety | Detection → classification → refusal tracing |
| Understand depth roles | Logit lens, tuned lens |

---

# **Related Pages**

- [[Mechanisms]]  
- [[Circuits]]  
- [[Head Types]]  
- [[Depth Model]]  
- [[Glossary]]  
- [[Spec]]  
