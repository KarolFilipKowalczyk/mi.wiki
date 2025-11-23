# **About**

## **What is mi-wiki.org?**
**mi-wiki.org** is an open, structured encyclopedia of **mechanistic interpretability (MI)** — a collaborative effort to document *how transformer models work internally*, layer by layer, mechanism by mechanism, head by head.

Its goal is to unify the concepts that appear across MI literature into a single, coherent resource that is:

- **systematic** (clear taxonomy, consistent categories)  
- **evidence-informed** (aligned with empirical MI research)  
- **model-agnostic** (applies across GPT, LLaMA, Mistral, Claude, etc.)  
- **practical** (helpful to researchers, engineers, and students)

This site aims to be the “Wikipedia of Mechanistic Interpretability.”

---

## **What the Wiki Contains**
The wiki documents the internal structure of transformer computation through four major pillars:

### **1. Mechanisms**  
Functional behaviors that emerge inside transformers (e.g., Induction, Factual Recall, Semantic Routing, Coreference, Safety Classification).

### **2. Head Types**  
Generalized attention head roles found across many models (e.g., Entity Head, Name-Mover Head, Router Head, Safety-Persona Head).

### **3. Circuits**  
Multi-layer implementations of mechanisms: coordinated groups of heads + MLPs forming deeper computations (Induction Circuit, IOI Circuit, Narrative-Structure Circuit, Safety Pipeline).

### **4. Depth Model**  
A high-level understanding of Early → Middle → Late → Final layer roles and how computation evolves across depth.

Supporting pages describe feature construction, abstraction, routing, safety, formatting, memory, long-range dependency, and more.

---

## **Mission & Goals**
The purpose of mi-wiki.org is to:

- provide a **public reference** for mechanistic interpretability  
- offer a **clean, unified taxonomy** that researchers can build upon  
- bridge **low-level component behaviors** (heads, MLPs) with  
  **high-level internal algorithms** (circuits, reasoning pipelines)  
- make MI knowledge **clear and accessible** to engineers and students  
- support future interpretability tools and research directions  
- create a **living encyclopedia**, expandable as MI progresses  

This wiki is built to grow with the field.

---

## **Intended Audience**
This wiki is designed for:

- mechanistic interpretability researchers  
- ML engineers working on LLM internals  
- alignment & safety practitioners  
- students learning transformer interpretability  
- contributors to open model interpretability tools  
- anyone curious about internal model behaviors  

A basic understanding of transformer architecture is helpful but not required — pages are written to be clear and educational.

---

## **Editorial Principles**
To ensure quality and coherence, pages follow these principles:

- **Accuracy** — grounded in MI research  
- **Clarity** — minimal jargon, clear definitions  
- **Structure** — consistent section layout, strong cross-linking  
- **Evidence-minded** — reflects empirical findings when available  
- **Neutral tone** — informative, not speculative  
- **Modularity** — each page stands alone but links to the full taxonomy  

---

## **What This Wiki Is *Not***
To maintain focus, mi-wiki.org is *not*:

- a prompt-engineering guide  
- a model leaderboard  
- a library of transformer hacks or tricks  
- a political/alignment opinion platform  
- a dataset for RLHF or fine-tuning  
- a replacement for interpretability tooling (TransformerLens, SAEs, etc.)

It complements those resources by offering conceptual clarity and taxonomy.

---

## **Project Status**
The wiki is currently in its **initial construction phase**, being built manually to establish a stable base of Mechanisms, Circuits, Head Types, and Depth Models.

Once the core structure is complete, the project will open to outside contributors.

During this phase, contributions and editorial work are managed by:

**Karol Kowalczyk `<k.kowalczyk@airon.games>`**

---

## **Start Exploring**
Recommended starting points:

- [[Mechanisms]]  
- [[Circuits]]  
- [[Head Types]]  
- [[Depth Model]]  
- [[Multi-Layer Processing]]  

