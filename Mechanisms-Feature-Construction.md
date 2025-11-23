## Summary
**Feature Construction** is the mechanism by which a transformer **creates new internal features** from existing token embeddings and contextual signals.  
These features are not present in the raw input; they emerge through **MLP transformations** that extract, refine, or compose semantic, syntactic, or task-specific patterns.

Where attention selects or routes information, Feature Construction **builds new representational directions** that deeper layers use for reasoning, retrieval, formatting, or safety.

---

## Functional Description
Feature Construction enables the model to:

- create **new semantic features** (e.g., causality, sentiment, modality, named-entity attributes)  
- detect emergent properties not present in single tokens  
- combine multiple inputs into higher-level abstractions (e.g., “X is bigger than Y”)  
- produce intermediate representations used for reasoning, formatting, or safety  
- generate latent signals for routing (task mode, relevance, schema expectations)  
- prepare deeper layers for domain-specific computations (math, code, biology, dialogue)

This mechanism is **constructive**: it *adds new latent knowledge* at each depth.

---

## Implementation Signals

### Attention
Attention contributes by:

- selecting which tokens or spans the MLP should build features from  
- highlighting the correct lexical or structural anchors  
- aligning multiple positions that together define a new feature  
- providing patterns (e.g., subject–verb, argument structure, list items) that MLPs transform  

Attention decides the **inputs** for construction; MLPs decide the **transformation**.

### MLPs
MLPs are the core of Feature Construction:

- they create **new basis directions** in the residual stream  
- perform non-linear transformations to build composite semantic features  
- bind multiple signals into a single feature vector  
- strengthen early-layer feature hints into robust latent representations  
- overwrite or refine weaker or incorrect features  
- provide stable features for later mechanisms: retrieval, inference, formatting, safety

Most feature construction is handled by mid-depth MLPs.

### Depth
Feature Construction peaks in:

- [[Depth Model/Early]] — simple lexical and structural features  
- [[Depth Model/Middle]] — complex semantic, relational, or domain-specific features  

Late layers use constructed features rather than creating them.

---

## Evidence
Supported by:

- **SAEs**: sparsely-activated autoencoders reveal thousands of distinct constructed features  
- **activation patching**: removing specific MLPs erases particular features (e.g., sentiment, safety cues)  
- **logit lens**: features grow in strength across depth  
- **linear probes**: middle-layer activations encode constructed attributes (genre, topic, roles, emotion)  
- **cross-model convergence**: architectures independently construct similar latent features

See also: [[Multi-Layer Processing]]

---

## Related Mechanisms
Feature Construction interacts with:

- [[Mechanisms/Semantic Transformation]]  
- [[Mechanisms/Abstraction Mapping]]  
- [[Mechanisms/Representation Compression]]  
- [[Mechanisms/Latent Feature Extraction]]  
- [[Mechanisms/Early Knowledge Activation]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Attention-MLP Composition]]

---

## Associated Head Types
Head types that assist or depend on constructed features include:

- [[Head Types/Entity Head]]  
- [[Head Types/Fact Head]]  
- [[Head Types/Schema-Retriever Head]]  
- [[Head Types/Focus Head]]  
- [[Head Types/Long-Range-Dependency Head]]  
- [[Head Types/Safety-Classification Head]]  
- [[Head Types/Implicit-RAG-Routing Head]]

---

## Associated MLP Types
MLP types that directly implement or support feature construction:

**Primary Constructors:**
- [[MLP Types/Feature-Construction MLP]] (core implementation of this mechanism)
- [[MLP Types/Lexical-Feature MLP]] (builds initial lexical-level features)
- [[MLP Types/Entity-Integration MLP]] (constructs entity-specific feature representations)

**Feature Refiners:**
- [[MLP Types/Semantic-Transformation MLP]] (refines and reshapes constructed features)
- [[MLP Types/Bridging-Inference MLP]] (builds relational features connecting entities/concepts)
- [[MLP Types/Latent-Feature MLP]] (constructs abstract, high-level feature dimensions)

**Domain-Specific Constructors:**
- [[MLP Types/Schema-Retrieval MLP]] (constructs schema-based feature structures)
- [[MLP Types/Task-State MLP]] (builds task-mode and intent features)
- [[MLP Types/Reasoning-Step MLP]] (constructs logical and reasoning-related features)

These MLPs work together: early MLPs build basic features, middle MLPs refine them into complex semantic representations, and late MLPs stabilize them for downstream use.

---

## Associated Circuits
Feature Construction appears in nearly every major circuit, particularly:

- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Safety Pipeline]]  

General directory: [[Circuits]]

---

## Behavioral Examples

**Constructing semantic attributes**
    
    “The angry customer shouted.”  
    → mid-layer MLPs construct feature: *anger / negative sentiment*.

**Logical feature creation**
    
    “X is larger than Y.”  
    → constructs relational features: *greater-than*, *ordering*.

**Role / function features**
    
    “The surgeon prepared the instruments.”  
    → constructs role features for “surgeon”.

**Task-mode features**
    
    “Summarize the following text.”  
    → constructs a *summarization-mode* latent direction.

**Formatting features**
    
    “Return the answer as JSON.”  
    → constructs a *JSON-structure* latent feature that later layers enforce.

---

## Open Questions
- How modular or entangled are constructed features across depth?  
- How do constructed features influence or constrain global routing?  
- Which constructed features correspond to human-interpretable concepts vs. uninterpretable directions?  
- How does feature construction evolve with scale (7B → 70B → 1T)?