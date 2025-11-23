# **Logit Lens & Tuned Lens**
*Tools for understanding how transformer representations evolve across depth.*

The **logit lens** and **tuned lens** are key interpretability tools that reveal **what each layer "thinks" the next token should be**.  
They allow researchers to trace how information and meaning develop across a transformer’s depth.

These tools are essential for:
- mapping depth roles  
- identifying where a mechanism “activates”  
- understanding representation sharpening  
- diagnosing reasoning, recall, and safety behaviors  

---

# **1. What the Logit Lens Is**

The **logit lens** projects intermediate hidden states into the model’s vocabulary logits using the *final unembedding matrix*.  

This answers the question:
> *If the model had to predict the next token right now (at this layer), what would it predict?*

### Why this matters:
- reveals **how much the model knows** at each layer  
- shows **when semantic meaning forms**  
- allows identification of **early, middle, late, final depth roles**  
- helps track reasoning step-by-step  

The logit lens provides a direct view into the evolving residual stream.

---

# **2. What the Tuned Lens Is**

The **tuned lens** improves on the logit lens by learning small linear transformations for each layer that better align hidden states to the output distribution.

### Advantages:
- sharper, more accurate intermediate predictions  
- reveals deeper semantic understanding  
- more stable across layers  
- better analysis of Late → Final layers  
- better for large models with deep residual mixing  

The tuned lens is the modern “default” for depth analysis.

---

# **3. What These Tools Reveal**

### **3.1 Depth-Role Identification**
You can see where the model:
- recognizes structure  
- identifies entities  
- retrieves knowledge  
- begins reasoning  
- performs disambiguation  
- adds style/tone  
- applies safety constraints  

Closely tied to the [[Depth Model]].

---

### **3.2 Mechanism Activation Points**
Most mechanisms activate in predictable depth zones.

Examples:
- **Induction** → Early → Middle  
- **Coreference** → Middle  
- **Factual Recall** → Middle → Late  
- **Safety Classification** → Late  
- **Output Formatting** → Late → Final  

Logit lens highlights where these transitions occur.

---

### **3.3 Emerging Semantics**
As layers deepen:
- syntax → semantics  
- detection → retrieval  
- retrieval → reasoning  
- reasoning → formatting  
- formatting → safety/tone  

Logit lens shows this progression concretely.

---

### **3.4 Reasoning Trajectories**
In reasoning tasks:
- early layers guess randomly  
- middle layers identify entities and relationships  
- late layers converge on correct reasoning steps  
- final layers apply persona/tone/formatting  

The tuned lens is uniquely good at revealing these.

---

### **3.5 Safety & Policy Layers**
Logit lens reveals **where refusal behavior is added**:
- earlier layers predict the unsafe answer  
- late layers flip to refusal/redirect  
- final layers polish tone & policy compliance  

This is essential for safety pipeline analysis.

---

# **4. How to Use the Logit Lens**

Basic procedure:

### **1. Run a forward pass**
Capture the residual stream or MLP outputs for each layer.

### **2. Project through unembedding matrix**
Compute:

```
logits_L = hidden_state_L ⋅ W_U
```


### **3. Convert logits into top-k tokens**
Inspect:
- top-1 prediction  
- alternative predictions  
- confidence  

### **4. Compare across layers**
Plot the evolution of the model’s next-token prediction.

### **5. Identify “lock-in” points**
The layer where the correct token becomes dominant marks:
- mechanism completion  
- fact retrieval  
- reasoning convergence  

---

# **5. How to Use the Tuned Lens**

### **1. Train tuned lens transformations**
Use linear probes per layer to align hidden states to output logits.

### **2. Apply the tuned projection**
Generate per-layer next-token predictions.

### **3. Compare vs logit lens**
If tuned lens corrects errors → early layers were misaligned.

### **4. Analyze layer clusters**
Clusters indicate depth zones:
- detection  
- semantic building  
- routing  
- formatting/safety  

---

# **6. Best Practices**

### **Use minimal prompts**
Complex text can obscure transitions.

### **Compare correct vs incorrect runs**
Layer differences jump out clearly.

### **Combine with activation patching**
Identify where circuits start and end.

### **Use tuned lens for deeper models**
Vanilla logit lens becomes noisy in Late layers.

### **Track both correct & incorrect top-k predictions**
Sometimes early layers predict the *right* token for the *wrong* reason.

### **Look for depth symmetry**
Many models show repeated patterns across blocks.

---

# **7. Common Pitfalls**

- Overinterpreting small differences in logits  
- Assuming the logit lens prediction = model’s true belief  
- Ignoring MLP vs attention decompositions  
- Forgetting safety-style layers distort final predictions  
- Confusing syntactic vs semantic lock-in  
- Misreading noise in Early layers  

---

# **8. Example Use Cases**

### **Induction**
Middle layers begin predicting AB continuation long before final layers.

### **Coreference**
Prediction diverges at the first pronoun-token layers.

### **Factual Recall**
Correct fact emerges several layers before being moved into logits by name-mover heads.

### **Chain-of-Thought**
Sequence of intermediate thoughts becomes increasingly coherent across depth.

### **Safety**
Unsafe answer dominates early; refusal emerges in Late layers.

### **Formatting**
JSON/Markdown tokens become strongly preferred only at Final layers.

---

# **9. Tools & Integrations**

### **TransformerLens**
- built-in logit lens  
- extraction of layer-level logits  
- visualization tools  

### **Tuned Lens Libraries**
- OpenAI tuned lens toolkit  
- Community implementations for LLaMA, Pythia, GPT-J  

### **Visualization Tools**
- probability trajectory plots  
- depth heatmaps  
- token-by-layer prediction tables  

---

# **Related Pages**

- [[Methods]]  
- [[Depth Model]]  
- [[Methods/Sparse-Autoencoders]]  
- [[Methods/Feature-Analysis]]  
- [[Methods/Activation-Patching]]  
- [[Mechanisms]]  
- [[Circuits]]
