# **Glossary**
*A comprehensive reference of terms used across mechanistic interpretability (MI) and this wiki.*

Terms are alphabetized for convenience and cross-linked to relevant Mechanisms, Circuits, Head Types, and Methods pages.

---

## **A**

### **Abstraction**
A transformation mapping concrete representations into general conceptual forms.  
See: [[Mechanisms/Abstraction Mapping]]

### **Activation Patching**
A causal technique where activations from one run are replaced into another.  
See: [[Methods/Activation-Patching]]

### **Activation Replacement**
A technique where activations from one run are directly substituted into another.  
Base primitive used in:
- path patching
- interchange intervention
- causal scrubbing
See: [[Methods/Activation-Patching]]

### **Activation Space**
The vector space defined by hidden states inside the transformer.

### **Ablation**
Disabling a model component (head, MLP, feature, layer) to test necessity.  
See: [[Methods/Ablation]]

### **Algorithmic Head**
Head implementing stepwise or rule-like reasoning behavior.  
See: [[Head Types/Algorithmic-Continuation Head]]

### **Attention Pattern**
The distribution showing how tokens attend to each other.

### **Attention Saturation**
When an attention head focuses nearly all weight on one or a small set of tokens. Indicates strong, deterministic head behavior or induction-like patterns.

---

## **B**

### **Boundary**
A syntactic or structural break in text.  
See: [[Head Types/Boundary Head]]

### **Bridging**
Mechanism linking implicit or indirect references.  
See: [[Mechanisms/Bridging Inference]]

### **Bypass Path**
A shortcut where residual information flows forward with minimal transformation.

---

## **C**

### **Causal Scrubbing**
A methodology asserting that a proposed explanation for a model's behavior must specify **all causal pathways**, and the model should behave identically when replaced with an abstracted version containing only those pathways.  
Used to test completeness of circuit explanations.

### **Chain-of-Thought (CoT)**
Reasoning with explicit intermediate steps.  
See: [[Mechanisms/Chain-of-Thought Scaffolding]]

### **Circuit**
A coordinated multi-layer computation.  
See: [[Circuits]]

### **Circuit Composition**
Mechanism describing how circuits form from multiple components.  
See: [[Mechanisms/Circuit Composition]]

### **Clean Run**
A prompt run exhibiting correct behavior in MI contrast experiments. The correct or benign input used in causal analysis.

### **Component**
An internal unit such as a head, MLP, or layer norm.

### **Content Detection**
Identifying unsafe or harmful content.  
See: [[Mechanisms/Content Detection]]

### **Contrast Pair**
Two inputs that differ **only in one critical variable**, used to test causal hypotheses via clean–dirty or clean–corrupt experiments.  
See: [[Methods/Experimental-Design]]

### **Copy-Suppression**
Mechanism preventing unintended token copying.  
See: [[Head Types/Copy-Suppression Head]]

### **Counterfactual Input**
Modified input designed to test model behavior under controlled changes.

---

## **D**

### **Dead Feature**
A latent feature (neuron, SAE unit, direction) that **never activates meaningfully** across the dataset.  
May indicate redundancy, overcomplete dictionaries, or unused capacity.

### **Deep Feature**
A feature dominant in late layers of the model.

### **Depth Model**
A taxonomy of Early, Middle, Late, and Final layer roles.  
See: [[Depth Model]]

### **Dictionary Learning**
A family of methods (including SAEs) that approximate a latent space using a **sparse, interpretable basis** of features.  
The dictionary consists of feature vectors that reconstruct model activations.  
Used to resolve superposition.

### **Disentanglement**
Separation of overlapping latent features, often via SAEs.

### **Distribution Shift**
A change in input domain affecting mechanism activation. A mismatch between the data a circuit/feature was trained on and the data it is evaluated on. Often reveals brittle or overly specific mechanisms.

---

## **E**

### **Early Knowledge Activation**
Early-layer activation of knowledge-related cues.  
See: [[Mechanisms/Early Knowledge Activation]]

### **Embedding**
Vector representation of tokens entering the model.

### **Entity**
A real-world or abstract object represented internally.  
See: [[Head Types/Entity Head]]

### **Evidence Tier**
Classification of evidence strength:
1. Observational
2. Correlational
3. Causal (patching/ablation)
4. Replicated (multiple models)
See: [[Spec]]

---

## **F**

### **Fact Head**
Head retrieving factual content.  
See: [[Head Types/Fact Head]]

### **Feature**
A latent semantic or structural direction in activation space.

### **Feature Absorption**
A failure mode where an SAE feature becomes overly broad and begins absorbing **multiple different concepts**, mimicking polysemantic neurons.  
Occurs when the learned dictionary is too small or sparsity is weak.

### **Feature Construction**
MLP creation of new semantic or structural features.  
See: [[Mechanisms/Feature Construction]]

### **Feature Geometry**
The study of geometric relationships between latent features—angles, norms, sparsity patterns, clustering, and overlaps.  
Useful for understanding how features interact, interfere, or combine inside the residual stream.

### **Feature Map**
Examples or contexts that strongly activate a feature.

### **Feature Splitting**
A failure mode in SAEs where a single true feature is incorrectly divided into **multiple sparse features**, each capturing only part of the semantic meaning.  
Often caused by excessive sparsity pressure or suboptimal dictionary size.

### **Formatting**
Mechanisms enforcing structured output formats.  
See: [[Mechanisms/Output Schema Enforcement]]

### **Formatting Feature**
A latent feature encoding structured output formats:
- bullets
- JSON
- XML
- lists
See: [[Circuits/Output-Formatting-Circuit]]

### **Forward Pass**
One inference run through the model.

---

## **G**

### **Global Attention**
Long-range attention connecting distant spans.  
See: [[Head Types/Global-Attention Head]]

### **Gradient-Based Editing**
Modifying model behavior by adjusting weights via gradients.

---

## **H**

### **Head Type**
A general behavioral category of attention head.  
See: [[Head Types]]

### **High-Level Feature**
Abstract semantic or stylistic representational direction.

---

## **I**

### **Induction**
Pattern repetition A→B→A→B.  
See: [[Mechanisms/Induction]]

### **Induction Feature**
A latent feature that represents the pattern "[A][B] … [A] → [B]", essential for the **Induction Circuit**.  
Often disentangled via SAEs.  
See: [[Circuits/Induction-Circuit]]

### **Instruction Interpretation**
Detection and interpretation of instructions.  
See: [[Head Types/Instruction Head]]

### **Interchange Intervention**
A causal intervention technique where values from a "source" run are inserted into a "target" run at specific components (layers/heads/MLPs) to determine which features are **responsible for which behaviors**.  
General form of activation patching.

### **Intermediate Feature**
A feature created or transformed in middle layers.

### **IOI (Indirect Object Identification)**
Canonical circuit selecting the correct recipient in a sentence.  
See: [[Circuits/IOI Circuit]]

### **Intermediate Feature**
A feature created or transformed in middle layers.

---

## **K**

### **Key (Attention)**
Vector representing what information a token *has*.

### **Knowledge Retrieval**
Activation of factual or definitional knowledge.  
See: [[Mechanisms/Factual Recall]]

---

## **L**

### **Layer Integration**
Sequential accumulation of layer-level updates.  
See: [[Mechanisms/Layer Integration]]

### **Latent Feature**
Feature encoded in hidden activations, often via SAEs.

### **Local Pattern**
Short-range sequence structure.  
See: [[Mechanisms/Local Pattern Detection]]

### **Logit Attribution**
A method that decomposes the model's final logits into contributions from different layers, components, or features.  
Often used with:
- Logit Lens
- Tuned Lens
- SAE feature attribution
See: [[Methods/Logit-Lens]]

### **Logit Lens**
Tool projecting hidden states to vocabulary logits.  
See: [[Methods/Logit-Lens]]

---

## **M**

### **Mechanism**
A functional behavior inside the model.  
See: [[Mechanisms]]

### **Middle Layer**
Layers where semantic reasoning and entity linking often occur.

### **MLP**
Feedforward block creating or transforming features.

### **Mode Switching**
Changing between behavioral modes.  
See: [[Head Types/Mode-Switch Head]]

### **Monosemanticity**
The property of a neuron or latent direction encoding **exactly one clean, interpretable feature**.  
Achieved via Sparse Autoencoders (SAEs) or in certain low-dimensional toy models.  
Opposite of polysemanticity.  
See: [[Methods/Sparse-Autoencoders]]

---

## **N**

### **Name Mover Feature**
A feature that carries entity identity information forward in the sequence.  
Used by Name-Mover Heads in the IOI circuit.  
See: [[Head Types/Name-Mover-Head]]

### **Name-Mover Head**
Head moving entity names toward the output distribution.  
See: [[Head Types/Name-Mover Head]]

### **Narrative Structure**
Long-range story coherence.  
See: [[Circuits/Narrative-Structure Circuit]]

### **Negative Feature**
A latent feature whose activation suppresses certain outputs.

---

## **O**

### **Output Schema**
Expected structural format (JSON, list, key-value).  
See: [[Head Types/Output-Schema Head]]

### **Output–Value Circuit (OV Circuit)**
A subcircuit that determines how attention heads **write information** into the residual stream using their **Value** vectors and output projections.  
Key for:
- name moving
- entity recall
- formatting
See: [[Mechanisms/Attention-Value-Integration]]

### **Overshadowing**
When strong late-layer features override earlier computations.

---

## **P**

### **Path Patching**
A causal analysis technique that isolates the effect of **specific computational paths** (e.g., attention → MLP → attention).  
Works by patching activations *only along a selected subset* of edges in the computational graph.  
See: [[Methods/Activation-Patching]]

### **Pattern Completion**
Basic extension of shallow patterns.  
See: [[Mechanisms/Pattern Completion]]

### **Policy Enforcement**
Alignment and safety rule enforcement.  
See: [[Mechanisms/Policy Enforcement]]

### **Polysemanticity**
A phenomenon where a single neuron, dimension, or activation direction represents **multiple unrelated features** depending on context.  
Occurs naturally due to superposition and limited dimensionality.  
See: [[Mechanisms/Superposition]]

### **Positional Encoding**
Representation of token positions.

### **Privileged Basis**
A coordinate basis in which model activations become easier to interpret.  
For example:
- embedding space
- SAE feature space
- logit lens space
The privileged basis makes certain features monosemantic or disentangled.

### **Privileged Feature Direction**
A latent direction that has a special role in a model, such as:
- sentiment direction
- "truth direction"
- "safety direction"
These directions are often used in model editing and steering.

### **Projection**
Mapping activations into a specific logit or feature space.

---

## **Q**

### **QK Circuit (Query–Key Circuit)**
A subcircuit describing how attention scores are computed through dot-products between **Query** and **Key** vectors.  
Important for:
- attention pattern formation
- focusing
- routing
See: [[Mechanisms/Attention-Score-Formation]]

### **Query (Attention)**
Vector representing what information a token *seeks*.

### **Query-Key Match**
Similarity score determining attention allocation.

---

## **R**

### **Redirection**
Shifting unsafe queries to safer topics.  
See: [[Mechanisms/Redirection Mechanism]]

### **Refusal**
Declining to answer unsafe queries.  
See: [[Mechanisms/Refusal Mechanism]]

### **Representation Compression**
Condensing semantic information into fewer dimensions.  
See: [[Mechanisms/Representation Compression]]

### **Residual Stream**
The additive buffer accumulating all head & MLP outputs.

### **Routing**
Directing information across context.  
See: [[Mechanisms/Semantic Routing]]

### **Representation Compression**
Condensing semantic information into fewer dimensions.  
See: [[Mechanisms/Representation Compression]]

---

## **S**

### **SAE (Sparse Autoencoder)**
Tool extracting interpretable latent features.  
See: [[Methods/Sparse-Autoencoders]]

### **Safety Classification**
Mechanism categorizing content as harmful or harmless.  
See: [[Mechanisms/Safety Classification]]

### **Safety Feature**
A latent direction representing safety-related signals (e.g., harmful content detection, refusal intent).  
Prominent in Late–Final layers.  
See: [[Circuits/Safety-Pipeline]]

### **Sectioning**
Detection of major structural segments.  
See: [[Head Types/Sectioning Head]]

### **Semantic Disambiguation**
Choosing the correct meaning of ambiguous text.  
See: [[Mechanisms/Semantic Disambiguation]]

### **Semantic Routing**
A mechanism where attention heads or MLPs direct the flow of information based on semantic similarity or relevance. Directing semantic signals across layers.
Often implemented by Topic-Relevance or Router Heads.  
See: [[Mechanisms/Semantic-Routing]]

### **State Tracking**
Maintaining narrative or entity state across long contexts.  
See: [[Head Types/State-Tracking Head]]

### **Steering Vector**
A direction in residual or feature space that, when added to activations, **modifies model behavior** (e.g., sentiment, formality, helpfulness). An activation direction used to modulate behavior.
See: [[Methods/Model-Editing]]

### **Superposition**
Overlapping of many features within the same activation dimensions.  
See: [[Mechanisms/Superposition]]

### **Suppression**
Negative update decreasing activation of some features.  
See: [[Head Types/Copy-Suppression Head]]

---

## **T**

### **Task Mode**
Active behavior mode (e.g., summarize, translate).  
See: [[Mechanisms/Task Mode Detection]]

### **Template Filling**
Using structured templates to generate output.  
See: [[Circuits/Template-Filling Circuit]]

### **Token Importance Map**
A visualization showing which tokens contribute most strongly to an internal activation, feature, or logit.  
Often used with SAEs or attention pattern analysis.

### **Topic Relevance**
Identifying context spans relevant to the query.  
See: [[Head Types/Topic-Relevance Head]]

### **Tuned Lens**
Improved logit lens using learned projections.

---

## **U**

### **Unembedding Matrix**
Matrix mapping hidden states to logits.

### **Update Direction**
Contribution added to the residual stream by a head or MLP.

---

## **V**

### **Value Vector (Attention)**
Vector representing information written into the residual stream.

### **Vector Editing**
Modifying model behavior via latent direction shifts.  
See: [[Methods/Model-Editing]]

---

## **W**

### **Window (Attention Window)**
Span of context a head focuses on.

---

## **Z**

### **Zero Attention**
A pattern where the head attends almost uniformly zero across all tokens. May indicate redundancy, dead heads, or highly specialized gating.

### **Zero-Attention**
When an attention head outputs near-zero weights or contribution.

---

## **Related Pages**

- [[Mechanisms]]  
- [[Head Types]]  
- [[Circuits]]  
- [[Depth Model]]  
- [[Methods]]
