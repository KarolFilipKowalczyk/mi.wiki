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
When an attention head focuses nearly all weight on one or a small set of tokens.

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
A prompt run exhibiting correct behavior in MI contrast experiments.

### **Component**
An internal unit such as a head, MLP, or layer norm.

### **Content Detection**
Identifying unsafe or harmful content.  
See: [[Mechanisms/Content Detection]]

### **Contrast Pair**
Two prompts differing only in a single critical factor.

### **Copy-Suppression**
Mechanism preventing unintended token copying.  
See: [[Head Types/Copy-Suppression Head]]

### **Counterfactual Input**
Modified input designed to test model behavior under controlled changes.

---

## **D**

### **Deep Feature**
A feature dominant in late layers of the model.

### **Depth Model**
A taxonomy of Early, Middle, Late, and Final layer roles.  
See: [[Depth Model]]

### **Disentanglement**
Separation of overlapping latent features, often via SAEs.

### **Distribution Shift**
A change in input domain affecting mechanism activation.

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
Classification of evidence strength (Behavioral / Correlational / Causal).  
See: [[Spec]]

---

## **F**

### **Fact Head**
Head retrieving factual content.  
See: [[Head Types/Fact Head]]

### **Feature**
A latent semantic or structural direction in activation space.

### **Feature Construction**
MLP creation of new semantic or structural features.  
See: [[Mechanisms/Feature Construction]]

### **Feature Map**
Examples or contexts that strongly activate a feature.

### **Formatting**
Mechanisms enforcing structured output formats.  
See: [[Mechanisms/Output Schema Enforcement]]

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

### **Instruction Interpretation**
Detection and interpretation of instructions.  
See: [[Head Types/Instruction Head]]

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
A latent feature representing one clean concept (via SAEs).

---

## **N**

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

### **Overshadowing**
When strong late-layer features override earlier computations.

---

## **P**

### **Pattern Completion**
Basic extension of shallow patterns.  
See: [[Mechanisms/Pattern Completion]]

### **Policy Enforcement**
Alignment and safety rule enforcement.  
See: [[Mechanisms/Policy Enforcement]]

### **Positional Encoding**
Representation of token positions.

### **Projection**
Mapping activations into a specific logit or feature space.

---

## **Q**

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

### **Sectioning**
Detection of major structural segments.  
See: [[Head Types/Sectioning Head]]

### **Semantic Disambiguation**
Choosing the correct meaning of ambiguous text.  
See: [[Mechanisms/Semantic Disambiguation]]

### **Semantic Routing**
Directing semantic signals across layers.  
See: [[Mechanisms/Semantic Routing]]

### **State Tracking**
Maintaining narrative or entity state across long contexts.  
See: [[Head Types/State-Tracking Head]]

### **Steering Vector**
Activation direction used to modulate behavior.  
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

### **Tuned Lens**
Improved logit lens using learned projections.

### **Token Importance Map**
Visualization of token contributions.

### **Topic Relevance**
Identifying context spans relevant to the query.  
See: [[Head Types/Topic-Relevance Head]]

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

### **Zero-Attention**
When an attention head outputs near-zero weights or contribution.

---

## **Related Pages**

- [[Mechanisms]]  
- [[Head Types]]  
- [[Circuits]]  
- [[Depth Model]]  
- [[Methods]]
