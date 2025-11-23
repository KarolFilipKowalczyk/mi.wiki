# **Tools**
*A guide to the core tools used in mechanistic interpretability.*

Mechanistic interpretability (MI) relies heavily on a specialized ecosystem of tools for activation analysis, feature extraction, head/circuit intervention, and representational visualization.  
This page summarizes the major tools used by researchers today and how they fit into MI workflows.

---

# **1. TransformerLens**
The most widely used open-source MI toolkit.

### **Key Capabilities**
- Activation patching (layer, head, MLP, residual stream)
- Per-head and per-layer ablation
- Attention pattern visualization
- Logit lens integration
- Easy access to activations, weights, and components
- Supports GPT-2, Pythia, GPT-J, Mamba-compatible models via adapters

### **Best For**
- Circuit discovery  
- Mechanism analysis  
- Head-type categorization  
- Controlled interventions  

### **Related pages**
- [[Methods/Activation-Patching]]  
- [[Methods/Ablation]]  

---

# **2. Sparse Autoencoder (SAE) Tooling**
Tools for extracting and analyzing latent features inside models.

### **Implementations**
- **Anthropic's SAE Library** (research-standard)
- **OpenAI TopK SAE repo & Neuronpedia dictionaries**
- Community-trained SAEs for LLaMA, Pythia, Mistral, GPT-J

### **Key Capabilities**
- Train sparse dictionaries over activations  
- Interpret monosemantic latent features  
- Feature clustering & visualization  
- Feature patching (via TLens integrations)  

### **Best For**
- Feature-level mechanism discovery  
- Understanding superposition  
- Mapping feature → mechanism → circuit interactions  

### **Related pages**
- [[Methods/Sparse-Autoencoders]]  
- [[Methods/Feature-Analysis]]  
- [[Mechanisms/Superposition]]  

---

# **3. Logit Lens & Tuned Lens**
Tools for understanding how predictions evolve across layers.

### **Key Capabilities**
- Layer-wise logit projection  
- Semantic progression analysis  
- Detect "lock-in" points for recall or reasoning  
- Compare Early vs Middle vs Late depth behaviors  

### **Best For**
- Depth Model analysis  
- Identifying when mechanisms activate  
- Studying representation sharpening  

### **Related pages**
- [[Methods/Logit-Lens]]  
- [[Depth Model]]  

---

# **4. Model Editing Tools**
Used to test whether specific features or circuits cause behaviors.

### **Tools**
- **ROME** — rank-one editing, factual changes  
- **MEMIT** — multi-edit variant  
- **PMET** — parametric model editing  
- **SERAC** — editing via consistency constraints  
- **feature editing** via SAE directions  

### **Best For**
- Validating factual recall mechanisms  
- Testing routing or suppression circuits  
- Modifying safety behavior for interpretability  

### **Related pages**
- [[Methods/Model-Editing]]  

---

# **5. Visualization Tools**
Used during exploratory and documentation stages.

### **Tools & Techniques**
- Attention heatmaps  
- Residual-stream decomposition plots  
- Circuit graphs (manual or automated)  
- SAE feature activation histograms  
- PCA / t-SNE visualizations of feature clusters  

### **Best For**
- Exploratory analysis  
- Communicating research findings  
- Identifying suspicious heads/features  

### **Related pages**
- [[Methods/Visualization]]  

---

# **6. Datasets & Probe Suites**
Tools for generating or evaluating behavior in controlled settings.

### **Useful Sets**
- Synthetic contrast datasets (minimal pairs)
- IOI datasets  
- Induction AB…AB sets  
- Safety probes (risk, harm, jailbreak scenarios)
- Pile + curated subsets for SAE training  
- Long-range dependency probe sets  

### **Best For**
- Controlled experiments  
- Behavior replication  
- Training SAEs  
- Mechanism isolation  

---

# **7. General ML Infrastructure**
Supporting tools often used in MI experiments.

### **Examples**
- HuggingFace Transformers  
- PyTorch / JAX  
- BitsAndBytes for memory-efficient inference  
- WandB / Neptune for experiment tracking  
- Jupyter for interactive workflows  

These tools are not MI-specific but enable core workflows.

---

# **8. Integrations & Pipelines**

### **TLens + SAEs**
Use TLens to patch SAE features → causal attribution at the feature level.

### **SAEs + Visualization Tools**
Neuronpedia-style interfaces allow feature browsing.

### **TLens + Model Editors**
Verify whether edited facts route through correct circuits.

### **TLens + Logit Lens**
Observe how feature activation affects the logit trajectory.

---

# **Related Pages**

- [[Methods]]  
- [[Methods/Sparse-Autoencoders]]  
- [[Methods/Feature-Analysis]]  
- [[Methods/Activation-Patching]]  
- [[Methods/Ablation]]  
- [[Methods/Model-Editing]]  
- [[Methods/Visualization]]  
