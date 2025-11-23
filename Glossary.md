# **Glossary**
*A reference list of common terms used throughout mechanistic interpretability (MI) and this wiki.*

This glossary defines concepts that appear across pages on Mechanisms, Circuits, Head Types, and the Depth Model.  
Terms are alphabetized for convenience.

---

## **A**

### **Activation Patching**
A causal analysis technique where activations from one prompt are replaced with those from another to test functional responsibility.

### **Abstraction**
A transformation that maps concrete representations to more general conceptual forms.  
See: [[Mechanisms/Abstraction Mapping]]

### **Attention Head**
A single attention component within a transformer layer. Multiple heads operate in parallel.  
See: [[Head Types]]

---

## **B**

### **Boundary**
A syntactic or structural break in text (sentence, clause, paragraph).  
See: [[Head Types/Boundary Head]]

### **Bridging**
A mechanism that connects indirect or implicit references (“the engine… the machine… the device”).  
See: [[Mechanisms/Bridging Inference]]

---

## **C**

### **Chain-of-Thought (CoT)**
A reasoning style where intermediate steps are spelled out explicitly.  
See: [[Mechanisms/Chain-of-Thought Scaffolding]]

### **Circuit**
A multi-layer computation formed by coordinated attention heads, MLPs, and the residual stream.  
See: [[Circuits]]

### **Circuit Composition**
The integrative mechanism by which circuits form from multiple components.  
See: [[Mechanisms/Circuit Composition]]

### **Component**
Any internal unit (attention head, MLP, layer norm, etc.) participating in computation.

### **Context Window**
The number of tokens the model can attend to simultaneously.

### **Copy-Suppression**
A mechanism preventing accidental copying of irrelevant tokens.  
See: [[Head Types/Copy-Suppression Head]]

---

## **D**

### **Depth Model**
A taxonomy describing roles of Early, Middle, Late, and Final layers.  
See: [[Depth Model]]

### **Detection (Safety)**
Identification of potentially unsafe or harmful queries.  
See: [[Mechanisms/Content Detection]]

---

## **E**

### **Early Knowledge Activation**
A mechanism where concept or fact cues are activated early in depth.  
See: [[Mechanisms/Early Knowledge Activation]]

### **Entity**
A real-world object or agent represented by specific features in the model.  
See: [[Head Types/Entity Head]]

---

## **F**

### **Fact Head**
An attention head that retrieves factual information into the residual stream.  
See: [[Head Types/Fact Head]]

### **Feature**
A latent semantic or structural direction in activation space, often revealed by sparse autoencoders.

### **Feature Construction**
The creation of new semantic or structural features by MLPs.  
See: [[Mechanisms/Feature Construction]]

### **Formatting**
Mechanisms that maintain structured output (JSON, lists, code).  
See: [[Mechanisms/Output Schema Enforcement]]

---

## **G**

### **Global Attention**
Non-local attention that connects distant tokens or spans.  
See: [[Head Types/Global-Attention Head]]

---

## **H**

### **Head Type**
A general behavioral category of attention head discovered across models.  
See: [[Head Types]]

---

## **I**

### **Induction**
A mechanism reproducing patterns like A→B→A→B.  
See: [[Mechanisms/Induction]]

### **IOI**
Indirect Object Identification — a well-known circuit for selecting the correct recipient in a sentence.  
See: [[Circuits/IOI Circuit]]

---

## **K**

### **Knowledge Retrieval**
Any mechanism that activates factual, definitional, or schema-based information.  
See: [[Mechanisms/Factual Recall]]

---

## **L**

### **Layer Integration**
The sequential combination of layer-level updates across depth.  
See: [[Mechanisms/Layer Integration]]

### **Latent Feature**
A hidden representation storing semantic or structural information, often discovered through SAEs.  
See: [[Mechanisms/Latent Feature Extraction]]

---

## **M**

### **Mechanism**
A functional behavior inside the transformer (e.g., Coreference, Semantic Routing, Safety Classification).  
See: [[Mechanisms]]

### **MLP**
Multi-Layer Perceptron block that performs nonlinear transformation at each transformer layer.

### **Mode Switching**
A shift between task modes (“translate”, “explain”, “summarize”).  
See: [[Head Types/Mode-Switch Head]]

---

## **N**

### **Name-Mover Head**
An attention head that moves entity names toward the output logits.  
See: [[Head Types/Name-Mover Head]]

### **Narrative Structure**
Coherence across scenes, events, and story arcs.  
See: [[Circuits/Narrative-Structure Circuit]]

---

## **O**

### **Output Schema**
A structural format required for output (JSON, lists, key-value, code).  
See: [[Head Types/Output-Schema Head]]

---

## **P**

### **Pattern Completion**
Basic pattern continuation based on local regularities.  
See: [[Mechanisms/Pattern Completion]]

### **Policy Enforcement**
Applying alignment constraints and safe output rules.  
See: [[Mechanisms/Policy Enforcement]]

### **Positional Encoding**
Mechanism allowing models to reason about token positions.

---

## **Q**

### **Query (in attention)**
The vector determining what information an attention head seeks.

---

## **R**

### **Redirection**
Shifting unsafe requests toward safer alternatives.  
See: [[Mechanisms/Redirection Mechanism]]

### **Refusal**
Explicitly declining to assist with unsafe requests.  
See: [[Mechanisms/Refusal Mechanism]]

### **Residual Stream**
The shared buffer that accumulates updates from heads and MLPs across layers.

### **Routing**
Selecting the correct pathway or focus of computation.  
See: [[Mechanisms/Semantic Routing]]

---

## **S**

### **SAE (Sparse Autoencoder)**
A tool that learns interpretable latent features from model activations.

### **Sectioning**
Detecting or marking large structural blocks (paragraphs, lists, code).  
See: [[Head Types/Sectioning Head]]

### **Semantic Disambiguation**
Choosing the correct meaning of ambiguous text.  
See: [[Mechanisms/Semantic Disambiguation]]

### **State Tracking**
Maintaining information about entities or narrative state across long contexts.  
See: [[Head Types/State-Tracking Head]]

### **Suppression**
Negative contribution to the residual stream that reduces activation of certain features or tokens.  
See: [[Head Types/Copy-Suppression Head]]

---

## **T**

### **Task Mode**
The active behavior mode (translating, summarizing, explaining).  
See: [[Mechanisms/Task Mode Detection]]

### **Topic Relevance**
Identifying which parts of the context are relevant to a query.  
See: [[Head Types/Topic-Relevance Head]]

---

## **U**

### **Update Direction**
A change introduced to the residual stream by an attention head or MLP.

---

## **W**

### **Window (Attention Window)**
The region of tokens an attention head focuses on.

---

## **Z**

### **Zero-Attention**
Cases where an attention head contributes negligibly to the residual stream, often tested by ablation.

---

## **Related pages**

- [[Mechanisms]]  
- [[Head Types]]  
- [[Circuits]]  
- [[Depth Model]]  
- [[Methods]]  
