## **Sparse Autoencoders (SAEs)**  
Sparse Autoencoders are one of the most important tools in modern mechanistic interpretability.  
They allow researchers to extract **latent features** from activations — features that are often monosemantic, interpretable, and tightly tied to mechanisms and circuits.

SAEs provide a powerful bridge between:
- **mechanism-level behavior** (e.g., coreference, risk detection)  
- **component-level activity** (heads, MLPs)  
- **feature-level structure** inside the residual stream  

### **What SAEs Do**
- Discover directional latent features inside activations  
- Identify semantic, structural, narrative, and safety signals  
- Resolve superposition by forcing sparse feature representations  
- Enable causal interventions at the feature level  
- Provide interpretable “dictionaries” of internal representations

See the dedicated page:  
👉 [[Methods/Sparse Autoencoders]]

---

### **When to Use SAEs**
Use SAEs when you want to understand *what features the model has learned*, especially for:

- semantic mechanisms (Factual Recall, Disambiguation)  
- structural mechanisms (Formatting, Schema Enforcement)  
- safety mechanisms (Detection, Classification, Refusal)  
- narrative or topic persistence  
- long-range dependency features  
- roles, entities, emotions, tone, persona  
- intermediate reasoning signals (CoT scaffolding features)

SAEs are essential whenever a mechanism is implemented via **latent feature directions** rather than an easily visible head pattern.

---

### **How SAEs Fit Into MI Workflows**
SAEs complement patching, ablation, and logit-lens workflows:

- After identifying a behavior, SAEs help find which features control it  
- After identifying a suspect head, SAEs show *which features* the head writes  
- After identifying a circuit, SAEs reveal the *latent state* the circuit uses  
- After patching a behavior, SAEs help measure which features shifted  
- During reasoning or safety analysis, SAEs show internal “hidden variables”  

SAEs often explain *why* a mechanism functions, not just *which heads* participate.

---

### **Types of SAEs**
- **L1 SAEs:** classic, simple, sometimes noisy  
- **TopK SAEs:** enforce exact sparsity, extremely stable  
- **Gated / JumpReLU SAEs:** more nuanced, higher-capacity  
- **Residual-stream SAEs:** most general-purpose, recommended  
- **MLP-activation SAEs:** useful for deeper semantic decoding  

---

### **SAE Analysis Techniques**
With SAEs you can:

#### **1. Inspect feature activations**
Find the tokens / spans that activate a feature most strongly.

#### **2. Identify which heads/MLPs activate a feature**
Reveals which components participate in a mechanism.

#### **3. Patch features**
Intervene causally by activating or suppressing a feature.

#### **4. Cluster features**
Group related latent concepts into a taxonomy.

#### **5. Analyze depth progression**
Track how specific features evolve across depth.

#### **6. Map features to mechanisms**
Link features to:  
- Coreference  
- Entity Tracking  
- Logical inference  
- Safety classification  
- Tone/politeness  
- Formatting consistency  
… and many others.

---

### **Limitations & Caveats**
- feature splitting and merging  
- instability across training runs  
- dependence on hyperparameters  
- imperfect monosemanticity  
- layer-specific variance in interpretability  
- must validate via patching (SAEs alone are correlational)

---

### **Recommended Tools**
- Anthropic’s SAE library  
- Neuronpedia feature databases  
- TransformerLens + SAE integration  
- OpenAI’s TopK SAE tools  
- Community-trained dictionaries

---

### **Related pages**
- [[Methods/Sparse Autoencoders]]  
- [[Mechanisms/Latent Feature Extraction]]  
- [[Mechanisms/Feature Construction]]  
- [[Mechanisms/Superposition]]  
- [[Glossary]]
