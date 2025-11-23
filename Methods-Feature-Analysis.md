# **Feature Analysis**
*A practical guide to interpreting latent features in transformer models.*

Feature-level analysis is a core part of mechanistic interpretability (MI).  
It focuses on discovering, interpreting, and manipulating **latent directions** inside activations — especially in the residual stream and MLP layers.

This page explains how to extract, understand, validate, and use features to study mechanisms and circuits.

---

# **1. What Feature Analysis Is**

Feature analysis is the process of identifying **latent representations** used by a model internally.

A *feature* is:
- a direction in activation space  
- often interpretable (e.g., “entity name”, “angry tone”, “JSON key”, “unsafe request”)  
- used by many heads and MLPs across depth  
- fundamental to a mechanism or circuit

Feature-level interpretability complements:
- **head-level** interpretability (what components do)  
- **circuit-level** interpretability (how they interact)  
- **mechanism-level** interpretability (why the model behaves as it does)

Feature analysis reveals *what the computation is made of*.

---

# **2. Sources of Features**

Features typically come from:

### **Residual Stream SAEs (most common)**
- sparse autoencoders trained on hidden states  
- produce monosemantic latent dictionaries  
- resolve superposition into interpretable features  

### **MLP Activation SAEs**
- expose deeper semantic or reasoning features  
- useful for factual recall, safety, and late-stage logic  

### **Attention Output Features**
- less common  
- reveal relational features (who attends to whom)  

### **Logit Lens / Tuned Lens**
- surface features that drive logits toward specific tokens  
- good for understanding early → late transformation  

### **Direction-finding techniques**
- PCA, ICA, probing directions  
- feature discovery via gradients or probing classifiers  
- weaker interpretability but useful for exploration  

---

# **3. How to Perform Feature Analysis**

Feature analysis contains several sequential steps.

---

## **3.1 Identify a Behavior or Mechanism**
Before looking for features, choose a clear behavior:

- Coreference resolution  
- Safety classification  
- Factual recall  
- JSON formatting  
- Tone / persona  
- Topic relevance  

This grounds the analysis.

---

## **3.2 Extract Candidate Features**
Depending on method:

### **Using SAEs**
- inspect top-k activations  
- list the examples that activate each feature  
- identify clusters of interpretable latent directions  

### **Without SAEs**
- run PCA/ICA  
- probe for directions  
- inspect high-activation neurons  
- search for interpretable activation patterns

SAEs are strongly preferred.

---

## **3.3 Build a Feature Interpretation Dataset**
For each feature, gather:

- top activating tokens  
- top activating spans  
- context windows  
- example prompts  
- layer positions  
- counterexamples  

Features are rarely fully interpretable from a single example.

---

## **3.4 Assign a Feature Category**
Categories commonly include:

### **Semantic Features**
- entity identity  
- topic  
- sentiment  
- emotion  
- role relationships  

### **Structural Features**
- indentation  
- list markers  
- JSON keys  
- logical section breaks  

### **Safety Features**
- harmful-request detection  
- refusal tone  
- policy-alignment latent directions  
- redirect and mitigation cues  

### **Reasoning Features**
- chain-of-thought markers  
- multi-step intermediate states  
- variable binding  
- disambiguation cues  

### **Narrative Features**
- story state tracking  
- character consistency  
- timeline structure  

---

# **4. Feature Validation (Critical Step)**

Feature interpretation is unreliable unless validated.

Recommended validation tools:

---

## **4.1 Feature Patching**
Replace the feature activation for prompt A with prompt B:

- if behavior changes → feature is **causal**  
- if behavior is unchanged → feature is **correlational**  

Feature patching is the gold standard.

---

## **4.2 Feature Ablation**
Zero or reduce the feature activation:

- if the model loses a behavior  
- or outputs a different entity  
- or fails to maintain structure  
→ the feature implements part of the mechanism.

---

## **4.3 Cross-Layer Tracking**
Trace a feature’s presence:

- Which layer creates it?  
- Which layers transform it?  
- Which layers consume it?  

This connects features to **circuits**.

---

## **4.4 Head–Feature Interaction Mapping**
Identify which heads:

- activate the feature  
- amplify it  
- route it  
- suppress it  

This explains *how features enter circuits*.

---

# **5. Feature Interaction Patterns**

### **Promotion**
A later layer amplifies the feature.

### **Suppression**
Copy-suppression or inhibition removes it.

### **Routing**
Router heads selectively send the feature to relevant positions.

### **Transformation**
MLPs convert the feature into a deeper or more abstract feature.

### **Coordination Across Depth**
Features evolve across Early → Middle → Late layers.  

See: [[Depth Model]]

---

# **6. Feature Taxonomy (Recommended)**

A unified feature taxonomy (aligned with your wiki) includes:

| Category | Examples |
|---------|----------|
| Semantic | Entity identity, topic, sentiment |
| Structural | JSON key, list marker, paragraph boundary |
| Safety | risk detection, refusal mode, redirect cue |
| Reasoning | CoT scaffold, logical link, variable binding |
| Narrative | character identity, relationship state |
| Formatting | markdown block, indentation |
| Routing | relevance cue, attention anchor |

This taxonomy expands as SAE dictionaries mature.

---

# **7. Feature Discovery Workflows**

### **Workflow 1 — Feature Discovery**
- choose prompt pairs  
- run SAEs  
- find features that differ  
- interpret them  
- validate via patching  

### **Workflow 2 — Feature → Mechanism Mapping**
- extract features  
- identify their impact via causal tests  
- assign roles in a mechanism  

### **Workflow 3 — Feature → Circuit Mapping**
- determine which heads/MLPs use the feature  
- map depth progression  
- reconstruct circuit structure  

### **Workflow 4 — Failure Case Analysis**
- find features that cause incorrect answers  
- identify missing or broken feature activations  
- propose circuit-level interpretations  

---

# **8. Limitations of Feature Analysis**

- Superposition may cause partial interpretability  
- SAE instability can create feature variants  
- features can be **context-dependent**  
- not all features are inherently interpretable  
- feature patching must be used to confirm causality  

---

# **9. Tools for Feature Analysis**
- Anthropic SAEs  
- Neuronpedia feature explorer  
- OpenAI TopK SAE tools  
- TransformerLens feature patching  
- Activation visualization notebooks  

---

# **Related Pages**

- [[Methods/Sparse-Autoencoders]]  
- [[Mechanisms/Superposition]]  
- [[Mechanisms/Latent Feature Extraction]]  
- [[Mechanisms/Feature Construction]]  
- [[Mechanisms/Representation Compression]]  
- [[Circuits]]  
- [[Head Types]]  
