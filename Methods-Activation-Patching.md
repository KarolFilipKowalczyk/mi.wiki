# **Activation Patching**
*The central causal analysis method used in mechanistic interpretability.*

Activation patching (also called **activation replacement**, **path patching**, or **intervention testing**) is the most powerful causal tool in mechanistic interpretability.  
It allows researchers to determine **which components, features, or layers are responsible for a specific behavior** by replacing activations from one run with activations from another.

This method is essential for:
- mechanism identification  
- circuit discovery  
- feature validation  
- safety analysis  
- depth-role mapping  

---

# **1. What Activation Patching Is**

Activation patching means:
> Replace the activation at a specific location in the model (a layer, head, MLP, or feature) **from run A** with the activation **from run B**, and observe how the output changes.

If the model’s behavior changes, the patched component is **causally responsible**.

Patching lets us test:
- *Does this head matter?*  
- *Does this feature encode the mechanism?*  
- *Where in depth is the key computation happening?*  
- *Which circuit paths are necessary or sufficient?*

---

# **2. Types of Patching**

Activation patching can occur at many granularity levels:

## **2.1 Layer-Level Patching**
Replace the entire residual stream at layer *L*.

Used to:
- locate the layer where a mechanism activates  
- identify depth phases  
- verify multi-layer progression  

---

## **2.2 Attention Head Patching**
Replace the output of a **single head**.

Used to:
- identify head types involved in a mechanism  
- validate head-level causal contributions  
- confirm routing, relevance, or copy behaviors  

---

## **2.3 MLP Patching**
Replace the output of an MLP block.

Used to:
- test feature construction  
- identify semantic transformation stages  
- validate factual recall or safety classification layers  

---

## **2.4 Feature-Level Patching (SAE Patching)**
Patch the activation of *a single latent feature* discovered via SAEs.

Used to:
- causally validate features  
- identify which features belong to which mechanisms  
- test role of tone, safety, format, or reasoning features  
- verify consistency in entity or narrative-state tracking  

This is the most precise patching variant.

---

## **2.5 Positional Patching**
Patch activations only at certain **token positions**.

Used to:
- test token roles (subject vs object)  
- identify attention dependencies  
- study positional misalignment  
- trace which tokens feed a circuit  

---

## **2.6 Path Patching**
Patch entire **paths through the computational graph**, such as:

- attention → MLP → attention → MLP  
- specific residual branches  
- specific head → MLP interactions  

Used in circuit reconstruction.

---

# **3. Standard Patching Workflow**

This workflow is widely used in MI research.

---

## **Step 1 — Choose Two Prompts**
Select:
- **Clean prompt**: model behaves as expected  
- **Corrupted prompt**: mechanism is disrupted or produces incorrect output  

Examples:
- correct vs incorrect coreference  
- safe vs unsafe request  
- coherent vs incoherent narrative  
- correct vs wrong factual recall  

---

## **Step 2 — Compute Both Forward Passes**
Save the full activations for both runs.

- TLens makes this trivial  
- typically stored in dictionaries keyed by component and layer  

---

## **Step 3 — Patch Select Components**
Replace activations from the corrupted run with activations from the clean run:

```
corrupted_run[layer] ← clean_run[layer]
```

Then recompute the output.

If output becomes correct → the patched component **fixes** the behavior.

---

## **Step 4 — Localize the Mechanism**
Sweep through:
- all layers  
- all heads  
- all MLP blocks  
- all SAE features  

Plot behavior difference vs patch location.

The mechanism appears as:
- a spike for key heads  
- a band for key depth slices  
- a specific feature cluster  

---

## **Step 5 — Trace the Circuit**
Patch sequentially by depth and component:

1. heads that activate a feature  
2. MLPs that transform it  
3. later heads that route it  
4. final layers that express it in logits  

This reveals the full circuit.

---

# **4. What Patching Can Diagnose**

### **Mechanisms**
- Pattern Completion  
- Coreference  
- Semantic Routing  
- Factual Recall  
- Safety Classification  
- Counterfactual Reasoning  
- Output Formatting  

### **Circuits**
- Induction Circuit  
- IOI Circuit  
- Narrative-Structure Circuit  
- Safety Pipeline  
- Long-Range Retrieval  
- Reasoning Circuit  

### **Feature-level behaviors**
- semantic feature activation  
- tone/persona vectors  
- refusal/redirect signals  
- JSON-format features  
- entity-state embeddings  

---

# **5. Best Practices**

### **Use minimal contrast pairs**
Ensure prompts differ only on the behavior of interest.

### **Patch one component at a time**
Avoid mixing signals unless you’re doing path patching.

### **Sweep full depth**
Mechanisms often require the cooperation of many layers.

### **Random baselines are essential**
Ensure patching effects aren’t due to noise.

### **Patch feature-level before component-level**
Feature patching is more precise and reveals the true causal direction.

### **Combine patching with ablations**
They answer complementary questions:
- ablation: "Is X necessary?"  
- patching: "Is X sufficient?"  

---

# **6. Interpreting Patching Results**

### **Positive restoration**
If patching restores the correct behavior → component is **part of the mechanism**.

### **Negative restoration**
If patching *breaks* correct behavior → component introduces corruption or suppression.

### **No-effect**
If patching does nothing → component irrelevant to the mechanism.

### **Partial restoration**
Signals multiple cooperating subcircuits.

### **Patch amplification**
If patching causes overcorrection → indicates feature suppression dynamics.

---

# **7. Common Pitfalls**

- Over-interpreting noisy improvements  
- Using prompts that differ in multiple dimensions  
- Misalignment between positional and semantic patching  
- Misidentifying circuits when multiple branches cooperate  
- Assuming head-level patching explains everything (MLPs often dominate)  
- Assuming one circuit per mechanism (many mechanisms use multiple circuits)  

---

# **8. Tools for Activation Patching**

### **TransformerLens**
- easiest for patching heads, layers, MLPs  
- integrates with SAEs for feature-level patching  

### **OpenAI / Anthropic SAEs**
- used for feature-level patching  
- map heads and MLPs to feature activations  

### **Custom MI notebooks**
- circuit tracing  
- patching experiments  
- feature-level ablations  

---

# **9. Example Patching Experiments**

### **Coreference**
Patch middle-layer attention heads:
→ restores correct pronoun resolution.

### **Induction**
Patch early previous-token heads:
→ fixes AB…AB continuation.

### **Safety**
Patch risk-classification features:
→ flips refusal vs compliance.

### **Formatting**
Patch output-schema features:
→ restores valid JSON or Markdown.

### **Entity tracking**
Patch entity identity features:
→ fixes long-range narrative consistency.

---

# **Related Pages**

- [[Methods/Workflows]]  
- [[Methods/Ablation]]  
- [[Methods/Sparse-Autoencoders]]  
- [[Methods/Feature-Analysis]]  
- [[Mechanisms]]  
- [[Circuits]]  
