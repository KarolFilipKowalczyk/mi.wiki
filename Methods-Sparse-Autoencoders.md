# **Sparse Autoencoders (SAEs)**
*A practical guide to using sparse autoencoders for mechanistic interpretability.*

Sparse Autoencoders (SAEs) are one of the most powerful tools in modern mechanistic interpretability.  
They enable researchers to reveal **latent features** inside the residual stream and MLP layers — features that are often interpretable, directional, and mechanistically meaningful.

SAEs help bridge the gap between:
- **behavioral mechanisms**,  
- **component-level circuits**, and  
- **latent representations**.

This page provides a practical, tool-focused introduction for MI researchers using SAEs to study transformer internals.

---

# **1. What SAEs Are**

An SAE is an autoencoder trained with **strong sparsity constraints**, causing it to learn a dictionary of **monosemantic features**:

- Each feature corresponds to a direction in activation space.
- Each activation is a sparse combination of these features.
- Many features capture **interpretable** semantics, structure, or safety signals.

The goal is *not* reconstruction quality — it is **interpretability**.

---

# **2. Why SAEs Matter for MI**

Sparse autoencoders allow researchers to uncover:

### ✔ **Latent semantic features**
- sentiment  
- topic  
- entity identity  
- roles, relationships  
- safety & risk cues  

### ✔ **Structural features**
- indentation  
- list markers  
- JSON schemas  
- formatting blocks  

### ✔ **Mechanistic components**
- early knowledge activation  
- logical inference direction  
- safety refusal vectors  
- chain-of-thought scaffolding  

### ✔ **Intermediate algorithm steps**
SAEs reveal features used *inside* circuits and mechanisms, not visible at the logit/layer level.

### ✔ **Superposition resolution**
SAEs partially disentangle overlapping directions in high-dimensional activations.

SAEs are now central to MI research because they expose what the **residual stream truly represents**.

---

# **3. How SAEs Work (Conceptual)**

A sparse autoencoder consists of:

### **Encoder**:  
Transforms activations → sparse feature activations.

### **Decoder**:  
Transforms features → reconstructed activations.

### **Sparsity pressure** (L1, TopK, or Gated):  
Forces most features to remain inactive except for those truly needed.

---

# **4. How to Use SAEs in Practice**

This section outlines typical MI workflows using SAEs.

---

## **4.1 Identify which layer and component to study**
SAEs can be trained on:
- residual stream (recommended)  
- MLP activations  
- attention outputs  

The residual stream SAE is the most general-purpose.

---

## **4.2 Train or load an SAE**
You can:
- train SAEs using Anthropic’s open-source code  
- use publicly available SAE dictionaries  
- load Neuronpedia SAE models  
- use community TopK / JumpReLU variants  

Choose:
- **TopK** for stable, interpretable features  
- **JumpReLU/Gated** for more nuanced monosemanticity  
- **L1** sparsity for classic baseline behavior  

---

## **4.3 Examine top-activating inputs**
For each feature:
- find tokens / contexts that strongly activate it  
- inspect shared patterns  
- cluster similar features  

This step often reveals:
- entity identity  
- formatting schema  
- role features  
- safety vectors  
- latent non-obvious concepts (e.g., “fake apology tone”)  

---

## **4.4 Combine with patching**
SAE features can be patched or ablated:

- **feature → suppression**  
- **feature → addition**  
- **vector editing**  
- **activation replacement**  

This identifies which features:
- implement mechanisms  
- participate in circuits  
- contribute to failure cases  
- encode safety rules  

---

## **4.5 Map features to mechanisms & circuits**

Using SAEs you can:

- link a feature to a specific **mechanism** (e.g., Coreference)  
- find which **head types** activate the feature  
- identify which **circuits** consume it  
- understand how feature activations evolve across depth  

This turns MI from qualitative to **mechanistic and quantitative**.

---

# **5. Types of SAEs**

### **1. L1 Sparse Autoencoders (classic)**
- simple, widely used  
- interpretable but noisy  
- limited monosemanticity in large models  

### **2. TopK SAEs**
- enforce exact number of active features  
- extremely stable  
- high monosemanticity  
- good for feature taxonomies  

### **3. Gated SAEs / JumpReLU**
- flexible sparsity  
- capture more nuanced features  
- best for high-capacity models  

### **4. Dictionary Learning Variants**
- feature merging  
- feature splitting  
- polysemantic features  
- structured-sparsity approaches  

---

# **6. What SAEs Can Reveal**

SAEs provide the clearest insights into latent directions such as:

### 🔹 **Entity Identity Vectors**  
(e.g., “Obama”, “London”, “Spongebob”)

### 🔹 **Sentiment, Tone, Emotion Features**  
(sadness, formal tone, excitement)

### 🔹 **Safety & Policy Features**  
(refusal tone, risk classification, redirect cues)

### 🔹 **Formatting & Schema Features**  
(JSON slot, key-value vector, markdown block)

### 🔹 **Reasoning Substeps**  
(CoT step start, intermediate calculation cues)

### 🔹 **Narrative Features**  
(character relationship, plot progression cue)

These features connect deeply with your Mechanisms and Circuits taxonomy.

---

# **7. Interpreting SAE Features: Best Practices**

### ✔ Use many examples  
A feature needs 50–200 examples to interpret reliably.

### ✔ Look for **consistency across contexts**  
True features show the same behavior everywhere.

### ✔ Test with interventions  
Patch/remove the feature and check if the mechanism breaks.

### ✔ Examine both top-activating **tokens** and **spans**  
Some features respond to phrases, not tokens.

### ✔ Compare across layers  
Early features are syntactic; late features more semantic/safety.

---

# **8. Feature–Mechanism Mapping Guide**

Below is a mapping between feature classes and common wiki mechanisms:

| Feature Class | Related Mechanisms |
|---------------|--------------------|
| Entity / Role | Entity Tracking, Coreference |
| Topic | Context Selection, Semantic Routing |
| Formatting | Output Schema Enforcement, Formatting Preparation |
| Safety | Content Detection, Safety Classification, Policy Enforcement |
| Tone / Persona | Style Modulation, Response Polishing |
| Logical / Reasoning | Multi-Step Inference, CoT Scaffolding |
| Emotional | Semantic Transformation, Abstraction Mapping |

---

# **9. Limitations of SAEs**

SAEs are powerful but imperfect:

- **feature splitting** (one concept split across several features)  
- **feature absorption** (multiple concepts collapse into one feature)  
- **instability across runs**  
- **sensitivity to training hyperparameters**  
- **monosemanticity varies by depth and model**  
- **difficult to compare across models directly**

Use SAEs as evidence — not proof — unless validated with patching.

---

# **10. Recommended Tools & Resources**

### ✔ **Anthropic SAEs repo**  
Industry-standard implementation.

### ✔ **Neuronpedia**  
Interactive feature explorer with growing community support.

### ✔ **OpenAI TopK SAE experiments**  
Empirical analysis of monosemanticity.

### ✔ **TransformerLens (TLens)**  
Easily integrates with SAE features for patching workflows.

### ✔ **Community dictionaries**  
Available for multiple open models.

---

# **11. Example Workflow Using SAEs**

1. Choose a behavior to study (e.g., coreference failure).  
2. Identify relevant layer (Middle).  
3. Load residual-stream SAE for that layer.  
4. Inspect top features that change between correct/incorrect runs.  
5. Identify feature clusters related to entity identity.  
6. Patch these features across runs.  
7. Confirm circuit responsible for entity selection.  
8. Document mechanism + feature synergy.

This combines SAE interpretability with causal analysis.

---

# **12. Related Pages**

- [[Methods]]  
- [[Glossary]]  
- [[Mechanisms/Latent Feature Extraction]]  
- [[Mechanisms/Feature Construction]]  
- [[Mechanisms/Abstraction Mapping]]  
- [[Mechanisms/Semantic Transformation]]  
- [[Mechanisms/Superposition]]
