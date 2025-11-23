# **Model Editing**
*Tools and methods for modifying internal model knowledge, routing, and behavior.*

Model editing refers to a set of techniques for **modifying a transformer’s internal representations** in a targeted and localized way.  
In mechanistic interpretability (MI), model editing serves as a **causal verification tool**:  
it tests whether specific facts, features, or circuit elements are **responsible** for observed behavior.

This page explains the main model-editing approaches, how they work, and how they integrate with MI workflows.

---

# **1. Why Model Editing Matters for MI**

Model editing helps answer questions such as:

- *Is this feature responsible for factual recall?*  
- *Does this circuit encode a specific relationship?*  
- *What happens if we change this safety rule?*  
- *Does this latent representation store entity identity?*  
- *Can we remove or modify a specific behavior without damaging others?*

Model editing enables **controlled interventions** inside the model’s knowledge and circuits.

It is powerful because it tests **causality**, not correlation.

---

# **2. Categories of Model Editing Methods**

Model editing approaches fall into three main categories:

## **2.1 Weight-Space Editing**
Direct modification of model parameters.

### Examples:
- **ROME (Rank-One Model Editing)**  
- **MEMIT (Mass-Editing Memory in Transformers)**  
- **PMET (Parametric Model Editing Transformation)**  
- **SERAC (Editing via consistency constraints)**  

Used to change:
- factual recall  
- entity relationships  
- world-knowledge associations  

These tools modify **value vectors** and **MLP weights** without retraining.

---

## **2.2 Activation-Space Editing**
Editing representations during the forward pass.

### Methods:
- replace hidden activations with modified values  
- use SAE features as intervention directions  
- apply steering vectors (e.g., safety or sentiment vectors)  
- patch latent directions temporarily  

Useful for:
- testing new feature hypotheses  
- altering tone, style, persona  
- modifying safety behavior for short runs  
- modifying reasoning style  

This category overlaps with **activation patching** but allows *custom edits*, not just copy-pasting.

---

## **2.3 Feature-Space Editing (SAE Editing)**
Editing using *latent interpretable features*, discovered by SAEs.

### Examples:
- modify specific SAE feature activations  
- create feature edits that generalize across tokens  
- train small transformations to amplify or suppress features  

Best for:
- semantic features (entity, sentiment, topic)  
- safety features (risk, refusal, redirect cues)  
- formatting features (JSON key, indentation)  
- reasoning tokens (CoT steps, variable binding)  

This is the most **interpretable** form of model editing.

---

# **3. Major Model-Editing Algorithms**

## **3.1 ROME — Rank-One Model Editing**
- Oldest widely-used method  
- Edits factual associations in MLP layers  
- Produces targeted changes (e.g., “Paris is the capital of X”)  
- Very fast and localized  
- Risk: can cause subtle collateral changes  

Best for: **modifying factual recall**

---

## **3.2 MEMIT — Multi-Edit Model Editing**
- Extension of ROME allowing **multiple edits at once**  
- Uses low-rank weight updates  
- Efficient for batch editing  
- More stable than ROME for many edits  

Best for: **large-scale factual modifications**

---

## **3.3 SERAC — Consistency-Based Editing**
- Adds consistency constraints to preserve unrelated behaviors  
- More robust for safety modifications  
- Maintains alignment while editing knowledge or routing  
- More compute-intensive  

Best for: **safe or robust edits**

---

## **3.4 PMET — Parametric Editing**
- Flexible method for editing semantic relationships  
- Operates across multiple layers  
- Good for indirect relationships (e.g., role pairs)  
- Supports inverse edits and multi-hop associations  

Best for: **semantic editing outside simple recall**

---

## **3.5 Steering Vectors / Activation Editing**
- Directly edit hidden states during forward pass  
- Write or erase latent directions  
- Often derived from SAEs or PCA  

Best for:
- tone  
- persona  
- sentiment  
- safety modulation  
- style rewriting  

Used widely in LLM steering.

---

# **4. Model Editing Workflows for MI**

Below is the standard workflow for using model editing as a causal analysis tool.

---

## **4.1 Identify a Target Behavior**
Examples:
- wrong fact  
- unsafe answer  
- stylistic inconsistency  
- formatting error  
- coreference failure  

---

## **4.2 Locate the Responsible Feature or Circuit**
Use:
- activation patching  
- ablation  
- logit lens  
- SAE-based feature identification  

---

## **4.3 Choose an Editing Method**
| Goal | Recommended Edit |
|------|------------------|
| Change a fact | ROME / MEMIT |
| Modify safety | SERAC / Activation Editing |
| Change style/tone | Steering vectors |
| Modify latent feature | SAE feature editing |
| Modify routing | PMET |
| Experiment with causality | Temp activation editing |

---

## **4.4 Apply the Edit**
Depending on the method:
- update MLP weights  
- modify residual stream activations  
- inject steering vectors  
- modify or patch SAE features  

---

## **4.5 Evaluate Side Effects**
Test:
- original task  
- unrelated tasks  
- safety benchmarks  
- long-context behavior  
- multi-step reasoning  

---

## **4.6 Document in Mechanisms or Circuits Pages**
Document:
- what the edit changed  
- which layers/features were responsible  
- which mechanisms were affected  
- evidence tier  

---

# **5. Using SAEs for Model Editing**

Sparse Autoencoders make feature-level editing straightforward:

### **Feature Amplification**
Increase activation of a feature:
- stronger entity identity  
- stronger style/tone  
- stronger refusal signal  

### **Feature Suppression**
Reduce or zero feature activation:
- remove harmful-topic feature  
- remove specific tone  
- disable narrative drift  

### **Feature Replacement**
Inject a feature from one example into another:
- test counterfactual behavior  
- override safety decisions  
- test latent mechanisms  

### **Feature Composition**
Combine features:
- style + safety  
- topic + persona  
- JSON-format + reasoning  

Links directly with:
- [[Methods/Sparse-Autoencoders]]  
- [[Methods/Feature-Analysis]]  

---

# **6. Best Practices**

### **Prefer activation-space edits for safety & style**
Weight-space edits can propagate globally.

### **Use minimal tests first**
Avoid misinterpreting edits that cascade.

### **Compare against random edits**
Controls prevent false attribution.

### **Always evaluate for collateral damage**
Many editing methods modify related circuits unintentionally.

### **Use patching + editing together**
This reveals necessary vs sufficient components.

### **Document evidence tiers**
Model editing provides strong causal evidence.

---

# **7. Common Pitfalls**

- Overgeneralizing edits  
- Misinterpreting global degradation as a mechanism change  
- Editing too many layers simultaneously  
- Assuming weight edits isolate only intended behaviors  
- Ignoring depth-level interactions  
- Failing to test adversarially  

---

# **8. Example Model Editing Experiments**

### **A. Correcting Factual Errors**
Using ROME/MEMIT to correct:
- “The capital of Australia is Sydney” → “Canberra”

### **B. Disabling Harmful Behavior**
Using SERAC or feature suppression to:
- override harmful completions  
- trigger safe refusals  

### **C. Style / Persona Modification**
Using steering vectors to:
- make responses more formal  
- change tone (excited, apologetic, neutral)  
- adopt specific writing styles  

### **D. Circuit Tests**
Use activation editing to:
- disable induction signal  
- adjust narrative-state feature  
- modify coreference binding strength  

---

# **Related Pages**

- [[Methods/Activation-Patching]]  
- [[Methods/Sparse-Autoencoders]]  
- [[Methods/Feature-Analysis]]  
- [[Mechanisms]]  
- [[Circuits]]  
