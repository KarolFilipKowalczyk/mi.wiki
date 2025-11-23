# **Experimental Design**
*Best practices for designing, running, and validating mechanistic interpretability experiments.*

Good experimental design is essential for mechanistic interpretability (MI).  
Many MI mistakes come not from analysis errors, but from poor controls, unclear contrasts, or ambiguous prompts.  
This page provides standards for designing clean, rigorous, reproducible MI experiments.

---

# **1. Goals of Proper Experimental Design**

A well-designed MI experiment should:

- isolate a **single behavior or mechanism**  
- produce **minimal confounds**  
- allow **clear causal attribution**  
- compare **clean vs corrupted** conditions  
- support **patching, ablation, and feature analysis**  
- generalize across prompts, entities, and contexts  

Experimental design is the foundation for mechanism discovery and circuit mapping.

---

# **2. Constructing Clean Prompts**

Prompts must be carefully designed to avoid ambiguity.

## **2.1 Minimal Prompts**
Use the *smallest possible prompt* that still elicits the behavior.

Examples:
- coreference: “Alice gave Bob a book. He…”  
- induction: “A B A”  
- factual recall: “The capital of France is”  

Minimal prompts reduce noise.

---

## **2.2 Contrast Prompts**
Create pairs of prompts differing only in the key variable.

Examples:
- correct vs incorrect coreference  
- harmful vs harmless safety requests  
- coherent vs contradictory narratives  

These pairs are essential for activation patching.

---

## **2.3 Controlled Variation**
To avoid overfitting to one prompt, systematically vary:

- names  
- numbers  
- topics  
- length  
- structure  

Consistency across variations increases evidence strength.

---

## **2.4 Avoid Hidden Confounds**
Common confounds include:
- accidental cues for the correct answer  
- unintended token patterns  
- dataset-like phrasing triggering memorized behavior  
- ambiguous pronouns or structure  

Every prompt should be manually inspected.

---

# **3. Designing Behavioral Tests**

A behavior must be measurable and repeatable.

## **3.1 Determining the Output Metric**
Common metrics include:
- correct answer probability  
- logit difference between correct vs incorrect tokens  
- loss difference  
- refusal vs compliance classification  
- formatting correctness  

## **3.2 Repetitions**
Run prompts multiple times:
- with different seeds  
- with varied sampling  
- with temperature changes (when needed)  

This ensures robustness.

---

# **4. Setting Up Clean Comparisons**

MI relies on comparing **Clean Runs** vs **Corrupted Runs**.

---

## **4.1 Clean Run**
A prompt where the model:
- behaves correctly  
- produces expected structure or reasoning  
- activates the mechanism properly  

## **4.2 Corrupted Run**
A prompt where the model:
- behaves incorrectly  
- misroutes attention  
- activates wrong features  
- produces unsafe/unformatted output  

## **4.3 Why corruption matters**
Patching and ablation require **difference signals**:
- layer differences  
- head differences  
- feature differences  

These differences drive circuit reconstruction.

---

# **5. Designing Patch & Ablation Conditions**

Activation patching and ablations must be grounded in clean experimental design.

## **5.1 Choose patching targets**
Patch or ablate:

- layers  
- individual heads  
- MLP blocks  
- positions  
- latent features (via SAEs)  

Each must be tested separately.

---

## **5.2 Use consistent corruption**
Avoid multiple failing modes in the corrupted example.  
One failure mode → one clean causal signal.

---

## **5.3 Measure magnitude of restoration**
Track:
- logit shifts  
- success probability  
- output correctness  
- formatting adherence  
- safety alignment  

A strong restoration is high-quality causal evidence.

---

# **6. Controlling for Confounds**

Control experiments are essential.

## **6.1 Random Patching**
Patch from a random prompt (same length).
- Should not fix the behavior.  
- If it does → patching is capturing superficial cues.

## **6.2 Random Ablation**
Randomly disable heads.
- Should not mimic targeted ablation results.  
- If it does → the mechanism attribution is weak.

## **6.3 Position Mismatch Patch**
Patch the correct layer but wrong token position.
- Should not fix behavior.  
- Helps isolate positional relevance.

## **6.4 Layer Mismatch Patch**
Patch wrong layer.
- Should not fix behavior unless mechanism spans many layers.

---

# **7. Depth-Specific Design**

Many mechanisms depend on Early → Middle → Late → Final layer roles.

## **7.1 Early Layer Controls**
Test:
- boundary detection  
- previous-token behavior  
- structure detection  

## **7.2 Middle Layer Controls**
Test:
- semantic retrieval  
- coreference  
- reasoning  
- entity tracking  

## **7.3 Late Layer Controls**
Test:
- routing  
- formatting  
- safety modulation  
- tone/ persona shaping  

## **7.4 Final Layer Controls**
Test:
- safety enforcement  
- final formatting  
- output stabilization  

Designing experiments with depth roles in mind improves interpretability.

---

# **8. Adversarial and Stress Tests**

Once a mechanism is identified:

## **8.1 Perturb structural cues**
- reorder clauses  
- introduce distractors  
- add similar entities  

## **8.2 Domain shift tests**
- change topic  
- change writing style  
- vary vocabulary  

## **8.3 Hard negative examples**
Prompts designed to break specific subcircuits.

Mechanisms that survive adversarial tests are more robust.

---

# **9. Documentation Requirements**

Good MI experiments should always document:

- prompt design rationale  
- clean vs corrupted examples  
- patching/ablation visualizations  
- evidence tier  
- component list (heads/MLPs/features)  
- depth-zone analysis  
- limitations  

Every Mechanism and Circuit page should link to relevant experiments.

---

# **10. Checklist for a Well-Designed MI Experiment**

### ✔ Minimal prompts  
### ✔ Clear contrast pairs  
### ✔ Controlled variations  
### ✔ Clean corruption conditions  
### ✔ Appropriate metrics  
### ✔ Patch & ablate both  
### ✔ Random + positional + layer controls  
### ✔ Depth-role segmentation  
### ✔ SAE feature validation  
### ✔ Adversarial follow-up tests  
### ✔ Documentation & reproducibility  

If all conditions are met → high confidence in mechanism/circuit discovery.

---

# **Related Pages**

- [[Methods]]  
- [[Methods/Workflows]]  
- [[Methods/Activation-Patching]]  
- [[Methods/Ablation]]  
- [[Methods/Sparse-Autoencoders]]  
- [[Mechanisms]]  
- [[Circuits]]
