The **Middle** depth zone (0.15 → 0.52) spans the central ~35% of a transformer’s layers.  
This is the **computational core** of the model — where reasoning primitives, induction, memory, dependency resolution, and most “thinking” behaviors emerge.

Middle layers transform the shallow structural signals from Early depth into rich semantic, algorithmic, and dependency-aware representations.

---

## Functional Roles in the Middle Zone

### **1. Reasoning primitives**
- induction pattern detection  
- operator-like transformations  
- chain-of-thought scaffolding  
- iterative or step-like reasoning patterns  

### **2. Memory & dependency structures**
- long-range references  
- coreference resolution  
- entity tracking  
- bridging inferences  
- multi-token consistency checking  

### **3. Knowledge activation**
- early retrieval of relevant concepts  
- schema activation  
- semantic clustering  
- factual grounding (early-stage)  

### **4. Task-mode & instruction interpretation**
- determining what kind of task the user is asking for  
- building latent “mode” signals used in Late/Final layers  
- shallow → deep instruction generalization  

Middle layers “decide what the model is trying to do next.”

---

## Relevant Mechanisms in Middle Depth

Mechanisms commonly active in the Middle depth zone include:

- [[Mechanisms/Induction]]
- [[Mechanisms/Sequential Continuation]]
- [[Mechanisms/Pattern Completion]]
- [[Mechanisms/Entity Tracking]]
- [[Mechanisms/Coreference]]
- [[Mechanisms/Bridging Inference]]
- [[Mechanisms/Schema Retrieval]]
- [[Mechanisms/Long-Range Dependency]]
- [[Mechanisms/Semantic Transformation]]
- [[Mechanisms/Feature Construction]]
- [[Mechanisms/Latent Feature Extraction]]
- [[Mechanisms/Representation Compression]]
- [[Mechanisms/Semantic Routing]]
- [[Mechanisms/Relevance Filtering]]
- [[Mechanisms/Context Selection]]
- [[Mechanisms/Multi-Step Inference]]
- [[Mechanisms/Logical Inference]]
- [[Mechanisms/Semantic Disambiguation]]

---

## Typical Head Types in Middle Depth

Middle depth contains many well-known head types from mechanistic interpretability literature.  
Common examples include:

- [[Head Types/Induction Head]]  
- [[Head Types/Duplicate-Token Head]]  
- [[Head Types/Coreference Head]]  
- [[Head Types/Bridging Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Task-Mode Head]]   

These heads often attend over medium-to-long-range spans and combine multiple input tokens into structured intermediate representations.

---

## MLP Behaviors in Middle Depth

Typical MLP roles include:

- [[MLP Types/Feature-Construction MLP]]  
- [[MLP Types/Semantic-Transformation MLP]]  
- [[MLP Types/Entity-Integration MLP]]  
- [[MLP Types/Bridging-Inference MLP]]  
- [[MLP Types/Schema-Retrieval MLP]]  
- [[MLP Types/Task-State MLP]]  
- [[MLP Types/Reasoning-Step MLP]]  

Middle layers construct deeper semantic features, integrate entity and context information, and begin multi-step reasoning.  

---

## Circuit Patterns Involving Middle Depth

Middle layers often form the **central segment** of multi-layer circuits:

### **[[Circuits/Induction-Circuit]] (E → M → L)**
- Middle: detects the AB…A induction pattern  
- moves toward entity continuation  
- produces highly structured next-token hints  

### **[[Circuits/IOI-Circuit]]**
- Middle: resolves subject/object disambiguation  
- performs counterfactual linking  
- sets up the Late name-mover operations  

### **[[Circuits/Coreference-Circuit]] (E → M → L)**
- Middle: semantic coreference resolution  
- integrates local + global cues  

### **[[Circuits/Safety-Pipeline]] (E → M → L → F)**
- Middle: interprets intent  
- determines whether question is harmful, allowed, or ambiguous  

### **[[Circuits/Instruction-Following-Circuit]]**
- Middle: builds latent task-state such as  
  “summarize,” “translate,” “explain,” “continue story,” etc.

Middle depth is where the model becomes *situated* in the task.

---

## Notes

- Middle depth is the **most architecture-invariant region** — different models converge to similar patterns here.  
- Many of the highest-impact heads discovered in research live in this zone.  
- Middle depth produces the “semantic backbone” used by Late and Final layers.

---

## Other Depths

- [[Depth Model/Early]]
- Depth Model/Middle
- [[Depth Model/Late]]
- [[Depth Model/Final]]
