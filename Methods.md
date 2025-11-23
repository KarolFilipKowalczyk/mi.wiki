# **Methods**
*A practical guide to studying transformer models: tools, workflows, and best practices.*  

Mechanistic interpretability (MI) requires both conceptual understanding **and** practical tools.  
This page describes standard methods used to investigate how transformer models work internally — from exploratory probing to full circuit-level analysis.

---

# **1. Foundations: What MI Actually Studies**

MI aims to identify:

- **Mechanisms** — what the model does  
- **Head Types / MLP roles** — which components implement it  
- **Circuits** — how components cooperate across layers  
- **Depth-wise structure** — how computation unfolds over time  
- **Feature structure** — what latent features the model builds and uses  

This page focuses on the *practical methods* for discovering these.

---

# **2. Core Tools for MI Work**

## **TransformerLens**
The dominant open-source MI toolkit for:

- activation patching  
- head ablations  
- feature visualization  
- attention pattern exploration  

Supports GPT-2, GPT-J, Pythia, and many compatible models.

## **SAE (Sparse Autoencoders) Tooling**
For studying features directly:

- learning sparse dictionaries of latent directions  
- interpreting semantic features  
- identifying which features belong to which mechanisms  
- analyzing feature activations across layers

Projects: Anthropic SAE repo, OpenAI Neuronpedia, community SAE work.

## **Logit Lens / Tuned Lens**
Tools for analyzing how computations evolve:

- inspecting logits at every layer  
- identifying where factual recall or reasoning “locks in”  
- tracking emergence of semantic structure  

## **Activation Patching**
The most important causal analysis tool:

- overwrite activations from one prompt with those from another  
- test whether a head/layer/component is causally responsible  
- find minimal sub-circuits needed for a behavior  

Used in:
- Induction circuit discovery  
- IOI  
- Safety pipelines  
- Retrieval circuits  

## **Model Editing Tools**
To test the causal role of learned features:

- ROME  
- MEMIT  
- PMET  
- SERAC  
- Editing through grads or feature directions  

Useful for verifying factual recall, entity features, and routing.

## **Visualization Tools**
- Attention heatmaps  
- Residual stream decomposition  
- Feature activation plots  
- SAE dictionary explorers  

These support exploratory analysis before rigorous causal testing.

---

# **3. Standard MI Workflows**

Below are the most common workflows used by researchers.

---

## **Workflow A: Identify a Behavior / Mechanism**
1. Observe a repeatable model behavior  
2. Construct minimal, controlled prompts  
3. Create contrast pairs (e.g., correct vs incorrect answer)  
4. Measure activation differences  
5. Identify layers where the behavior emerges  

Outcome: a specific *mechanism hypothesis*.

---

## **Workflow B: Find the Responsible Heads**
1. Inspect attention patterns  
2. Perform **per-head ablation**  
3. Patch activations head-by-head  
4. Compare loss or output changes  
5. Cluster heads by effect  

Outcome: a list of candidate head types.

---

## **Workflow C: Trace the Circuit**
1. Identify which heads feed into which MLPs  
2. Patch intermediate layers to test causal effects  
3. Reconstruct information flow across depth  
4. Identify suppression vs promotion pathways  
5. Document the Early → Middle → Late → Final phases  

Outcome: the **full circuit**.

---

## **Workflow D: Identify Feature-Level Mechanisms**
Useful when the mechanism involves abstraction, semantics, safety, etc.

Steps:

1. Train SAEs on residual stream / MLP activations  
2. Inspect top features related to the behavior  
3. Trace which heads or MLPs activate those features  
4. Run patching with feature-activation interventions  
5. Link features to mechanisms and circuits  

Outcome: a granular description of *why* a mechanism works.

---

## **Workflow E: Validate and Generalize**
To ensure your result is real:

1. Test on many prompts  
2. Test across many model sizes  
3. Evaluate on adversarial or tricky examples  
4. Patch or ablate entire depth zones  
5. Document invariances and failure modes  

Outcome: confidence that the mechanism is **real** and **general**, not a fluke.

---

# **4. Experimental Design Best Practices**

### **Keep prompts minimal and controlled**
Use short synthetic examples before real-world examples.

### **Use contrastive prompts**
Differing in *only one* critical token.

### **Always check multiple layers**
Mechanisms rarely live in one depth slice.

### **Prefer patching over ablation**
Patching is more causally precise than removal.

### **Analyze both attention & MLPs**
Most serious mechanisms use both.

### **Use SAE features when possible**
They reveal what the residual stream *actually contains*.

### **Look for cross-model consistency**
If multiple models exhibit the same mechanism, it is more likely fundamental.

### **Document failures**
Mechanisms often fail in revealing ways.

---

# **5. Levels of MI Analysis**

### **Component-level**
Study individual heads or MLP neurons.

### **Feature-level**
Study latent semantic or structural features using SAEs.

### **Circuit-level**
Trace multi-layer, multi-component pathways.

### **Mechanism-level**
Map functional behaviors and abstractions.

### **Model-level**
Relate depth structure and global computations.

All levels reinforce and explain each other.

---

# **6. Reference Material in This Wiki**

To connect methods with theory:

- [[Mechanisms]]  
- [[Head Types]]  
- [[Circuits]]  
- [[Depth Model]]  
- [[Multi-Layer Processing]]  
- [[Composition & Integration Mechanisms]]  

These pages define *what* we expect to find when applying these methods.

---

# **7. When to Use Each Method**

| Goal | Best Method(s) |
|------|----------------|
| Identify a head’s function | Head ablations, attention maps |
| Discover a mechanism | Contrast prompts, patching |
| Map a circuit | Sequential patching across depth |
| Interpret features | Sparse Autoencoders |
| Verify causality | Patching > ablation |
| Understand depth zones | Logit lens, tuned lens |
| Analyze safety | Risk probes + refusal/redirect tracing |

---

# **8. Future Work and Community Contributions**

This page will expand with:

- model-specific tutorials  
- notebooks for common analyses  
- template scripts for TLens / SAEs  
- systematic case studies (IOI, induction, safety, etc.)  
- benchmark prompts for each mechanism  

Contributions will open once core structure stabilizes.

---

## **Related pages**

- [[Circuits]]  
- [[Mechanisms]]  
- [[Head Types]]  
- [[Depth Model]]  
- [[Multi-Layer Processing]]  
