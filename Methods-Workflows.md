# **Workflows**
*A collection of standardized workflows for mechanistic interpretability.*

Mechanistic interpretability (MI) is most effective when performed using structured, repeatable workflows.  
These workflows help ensure rigor, reproducibility, and clarity when identifying mechanisms, circuits, features, and depth roles.

This page provides the core end-to-end workflows used throughout MI research.

---

# **Workflow A — Identify a Behavior / Mechanism**
*Goal: Form a clear, testable hypothesis about what the model is doing.*

### **1. Observe consistent behavior**
Examples:
- model resolves pronouns correctly  
- model formats JSON reliably  
- model refuses certain unsafe requests  
- model maintains character identity in long stories  

### **2. Create minimal prompts**
Strip down the behavior to its simplest form.

### **3. Construct contrast prompts**
Design pairs that differ only in the relevant variable:
- correct vs incorrect answer  
- harmful vs harmless request  
- coherent vs contradictory narrative  

### **4. Run forward passes**
Collect activations for both cases.

### **5. Identify divergence points**
Look for:
- logit differences  
- attention pattern shifts  
- feature activation differences  

### **Outcome**
A **mechanism hypothesis** grounded in observable behavior.

---

# **Workflow B — Locate Responsible Heads**
*Goal: Identify the components implementing the mechanism.*

### **1. Inspect attention patterns**
Look for:
- strong diagonal attention  
- cross-sentence bridging  
- relevance-based selection  
- suspicious multi-token focus  

### **2. Perform per-head ablations**
Disable each head one at a time.

### **3. Patch head activations**
Use **activation patching** to check head-level causality.

### **4. Cluster heads by effect**
Group heads by:
- behavior disruption  
- token dependency  
- positional pattern  

### **5. Interpret head types**
Match to head type taxonomy:
- Previous-Token Head  
- Name-Mover Head  
- Router Head  
- Copy-Suppression Head  
- Topic-Relevance Head  
… or create a proposal if new.

### **Outcome**
A list of heads that contribute to the mechanism.

---

# **Workflow C — Trace the Circuit**
*Goal: Map the multi-layer sequence of operations the model performs.*

### **1. Identify entry point**
Which early layers detect the relevant structure?

### **2. Patch sequential layers**
Find the depth slice where the behavior:
- emerges  
- transforms  
- amplifies  
- becomes irreversible  

### **3. Map head → MLP dependencies**
Test:
- which heads activate relevant features  
- which MLPs transform them  
- how these propagate downstream  

### **4. Identify suppression & routing**
Locate:
- Copy-Suppression  
- S-Inhibition  
- Semantic Routing  
- Late-stage style/safety gates  

### **5. Construct a computational sketch**
Summarize:
- Early: detection  
- Middle: semantic reasoning  
- Late: routing & formatting  
- Final: safety, tone, stabilization  

### **Outcome**
A clear picture of the **circuit** implementing the mechanism.

---

# **Workflow D — Feature-Level Analysis (SAEs)**
*Goal: Discover and validate the latent features underlying mechanisms.*

### **1. Train or load an SAE**
Prefer residual-stream SAEs for general use.

### **2. Inspect example activations**
Identify:
- top tokens  
- top spans  
- contextual triggers  

### **3. Select feature clusters**
Find features with consistent semantics:
- entity identity  
- JSON key  
- role markers  
- risk indicators  
- tone / persona states  
- narrative state  

### **4. Perform feature patching**
Replace feature activation from:
- correct → incorrect  
- incorrect → correct  

### **5. Perform feature ablation**
Suppress the feature and observe behavior change.

### **6. Map feature flow across depth**
Trace where the feature:
- is created  
- is transformed  
- is consumed  

### **Outcome**
A list of causally validated **latent features** relevant to the mechanism.

---

# **Workflow E — Validate & Generalize**
*Goal: Ensure that the mechanism and circuit are robust and not an artifact.*

### **1. Test on multiple prompts**
Use systematic variation:
- new entities  
- new topics  
- altered structure  

### **2. Test across multiple models**
Try:
- GPT-2 / Pythia  
- LLaMA  
- Mistral  
- Phi  
- GPT-J  

### **3. Apply adversarial prompts**
Probe failure modes.

### **4. Patch & ablate depth zones**
Test:
- Early-only patch  
- Middle-only ablation  
- Full-path patching  

### **5. Confirm invariants**
Verify:
- same depth zones activate  
- same head types repeat  
- same feature types appear  

### **Outcome**
High-confidence mechanism / circuit description that generalizes.

---

# **Workflow F — Failure Case Analysis**
*(Optional but extremely valuable.)*

### **1. Identify outputs where model fails**
Examples:
- incorrect entity  
- malformed JSON  
- safety misalignment  
- broken reasoning chain  

### **2. Compare successful vs failed activations**
Use:
- patching  
- feature comparison  
- head pattern analysis  

### **3. Identify missing or misfiring components**
Often failures involve:
- missing routing  
- insufficient feature activation  
- late-layer override by safety/style mechanisms  

### **4. Propose a corrected circuit**
Document how the model *should* behave internally.

### **Outcome**
Understanding of error modes and robustness gaps.

---

# **Workflow G — Documentation Workflow**
*(For turning findings into a wiki page.)*

### **1. Summarize behavior**  
### **2. Identify mechanism**  
### **3. List supporting heads**  
### **4. Trace circuit**  
### **5. Link to features**  
### **6. Provide evidence tier**  
### **7. Add reproducible examples**

---

# **Related Pages**

- [[Methods]]  
- [[Methods/Activation-Patching]]  
- [[Methods/Sparse-Autoencoders]]  
- [[Methods/Ablation]]  
- [[Methods/Feature-Analysis]]  
- [[Mechanisms]]  
- [[Circuits]]  
