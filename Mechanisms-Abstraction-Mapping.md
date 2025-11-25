## Summary
**Abstraction Mapping** is a mechanism where the model transforms concrete, surface-level representations into higher-level conceptual meanings.  
It enables generalization, thematic interpretation, and the ability to treat specific examples as instances of broader categories or relations.  
This mechanism defines how the model moves from literal text toward abstract semantic structure across middle and late layers.

---

## Functional Description
Abstraction Mapping performs nonlinear transformations that convert lexical, syntactic, and situational features into increasingly abstract semantic representations. It identifies conceptual patterns underlying concrete expressions and organizes them into generalizable structures used for reasoning, categorization, and schema alignment.

Abstraction Mapping enables:
- mapping entities to categories and roles  
- mapping actions to event types or social functions  
- mapping specific examples to general rules or patterns  
- mapping literal phrases to thematic or relational concepts  
- integrating abstract meaning for downstream reasoning  

The mechanism coordinates with mid-level semantic MLPs and late-layer routing heads that propagate abstracted representations to reasoning, knowledge retrieval, and persona/intent components.

---

## Implementation Signals

### Attention
- selective attention from concrete mentions to semantically related exemplars  
- cross-sentence linking to concept-defining contexts  
- attention to tokens carrying conceptual cues (e.g., purpose, relation, category)

### MLPs
- nonlinear feature construction that clusters examples into conceptual classes  
- activation of abstract semantic dimensions (role, theme, relation)

### Depth
Abstraction Mapping mainly occurs in **Middle → Late** layers, with early semantic features provided by construction-oriented MLPs and refinement in late conceptual integration layers.  
See: [[Depth Model/Middle]], [[Depth Model/Late]]

---

## Evidence
Documented across models via:
- activation patching showing concept-level changes when abstract features are restored  
- sparse autoencoder features representing category, theme, and relation abstractions  
- ablation studies reducing generalization and thematic coherence  
- probing experiments identifying abstract semantic subspaces

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Category abstraction

**Input:**  
    *The robin gathered twigs to build its nest.*

**Mechanism:**  
The mechanism maps “robin” to the abstract category “bird” and maps the action to the concept “nest-building behavior”.

**Output:**  
The model can generalize the event as a typical animal/nesting pattern for downstream reasoning.

---

### Example 2: Thematic abstraction

**Input:**  
    *She bought flowers for her friend’s birthday.*

**Mechanism:**  
The mechanism maps the concrete action to abstract themes such as “gift-giving”, “celebration”, and “kindness”.

**Output:**  
The model interprets the sentence in terms of social and emotional concepts rather than only literal actions.

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Stylistic & Persona** (PRIMARY) | [[Explanation Head\|Head-Types-Explanation-Head]], [[Persona Head\|Head-Types-Persona-Head]], [[Tone Head\|Head-Types-Tone-Head]] | [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Semantic Transformation Mechanism\|Mechanisms-Semantic-Transformation]], [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |
| **Knowledge Retrieval** (SECONDARY) | [[Entity Head\|Head-Types-Entity-Head]] | [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]] | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | [[Factual Retrieval Circuit\|Circuits-Factual-Retrieval-Circuit]] |

---

## Open Questions
- How deeply can abstraction layers generalize when trained only from next-token prediction?  
- Are abstraction pathways shared globally or specialized across domains?  
- How do abstraction layers interact with multi-step reasoning and factual retrieval?  
- Can failures in abstraction explain classes of hallucination involving incorrect generalization?
