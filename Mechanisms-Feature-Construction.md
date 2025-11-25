## Summary
**Feature Construction** is a mechanism where the model creates new latent features from existing token embeddings and contextual signals.  
These features are not present in the raw input but emerge through nonlinear transformations applied by MLPs and refined across layers.  
This mechanism produces semantic, syntactic, and task-specific representations that other mechanisms—such as reasoning, routing, retrieval, and safety—depend on.

---

## Functional Description
Feature Construction synthesizes information from multiple tokens and context spans to build higher-level representations that cannot be derived from individual embeddings alone. These constructed features encode semantics (like sentiment, causality, or modality), structural cues (such as boundaries or delimiters), and task signals (like intent or instruction mode). Unlike attention—which routes information—Feature Construction transforms it into new representational forms.

Feature Construction enables:
- generating new semantic features (causality, sentiment, modality, topic cues)  
- detecting emergent properties requiring multi-token interpretation  
- forming relational representations (comparisons, roles, logical predicates)  
- creating latent signals for routing, relevance, or task mode  
- producing intermediate states used by reasoning, formatting, safety, and retrieval  

It operates through MLP layers that mix local context with token embeddings to produce composite vectors, which later layers refine into stable semantic concepts.

---

## Implementation Signals

### Attention
- provides the contextual signals necessary for MLPs to build new features  
- highlights the tokens that should contribute to feature synthesis  
- routes constructed features into the residual stream for downstream mechanisms  

### MLPs
- combine embeddings and contextual inputs to generate new semantic dimensions  
- implement nonlinear feature detectors and high-level abstractions  
- produce the latent feature vectors that encode emergent meaning  

### Depth
Feature Construction occurs across **Early → Middle → Late** layers, with early layers forming basic lexical or structural features, middle layers generating semantic and relational features, and late layers refining task-specific or safety-related features.  
See: [[Depth Model/Early]], [[Depth Model/Middle]], [[Depth Model/Late]]

---

## Evidence
Documented across models via:
- ablations removing specific constructed features (e.g., polarity, role, schema cues)  
- activation patching restoring semantic or relational features disrupted by ablation  
- probing studies identifying feature-specific latent vectors  
- circuit analyses showing progressive refinement of constructed features across depth  

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Constructing a relational feature

**Input:**  
*X is larger than Y.*

**Mechanism:**  
The model constructs a relational feature encoding the comparison between X and Y, derived from the full phrase rather than individual tokens.

**Output:**  
*A latent representation capturing the “larger than” relation is formed.*

---

### Example 2: Constructing a sentiment feature

**Input:**  
*The atmosphere was pleasant and welcoming.*

**Mechanism:**  
The model synthesizes a positive sentiment feature from the combination of contextual cues rather than any single token.

**Output:**  
*A positive-sentiment embedding is activated for downstream use.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Semantic Processing** (PRIMARY) | [[Focus Head\|Head-Types-Focus-Head]], [[Semantic-Disambiguation Head\|Head-Types-Semantic-Disambiguation-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]], [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]], [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |
| **Task & Routing** (SECONDARY) | [[Instruction Head\|Head-Types-Instruction-Head]] | [[Task-State MLP\|MLP-Types-Task-State-MLP]] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]], [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | [[Task Mode Circuit\|Circuits-Task-Mode-Circuit]] |

---

## Open Questions
- How many distinct constructed features exist in large models, and how are they organized?  
- How do constructed features interact—cooperatively or competitively—across depth?  
- How stable are constructed features across architectures and training runs?  
- Can constructed features be cleanly disentangled from associative or distributional artifacts?
