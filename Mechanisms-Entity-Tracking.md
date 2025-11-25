## Summary
**Entity Tracking** is a mechanism where the model maintains persistent identity and state representations for entities across long or complex contexts.  
It enables continuity of attributes, roles, and behaviors even when mentions are indirect, widely separated, or expressed through pronouns or descriptions.  
This mechanism is essential for narrative coherence, multi-turn dialogue stability, and long-context reasoning.

---

## Functional Description
Entity Tracking builds and updates internal representations that correspond to entities mentioned in the text. As the model encounters new references, descriptions, or actions, it integrates these signals into the existing entity representation so deeper layers can maintain coherence about identity, state, and relationships.

Entity Tracking enables:
- maintaining identity across pronouns, names, or descriptive references  
- updating attributes and states as narrative events unfold  
- differentiating between multiple simultaneously active entities  
- preserving long-distance relationships or commitments  
- enabling consistency in story, dialogue, and factual reasoning  

It operates through long-range attention that retrieves earlier mentions and MLP transformations that update the underlying entity-state vectors, which are then propagated through later layers.

---

## Implementation Signals

### Attention
- backward attention from new mentions to all earlier mentions of the same entity  
- attention to descriptive modifiers that update the entity’s state  
- long-span retrieval of attributes and relationships  

### MLPs
- integration of retrieved features into a persistent entity-state representation  
- construction of latent features representing identity, roles, and attributes  

### Depth
Entity Tracking primarily occurs in **Middle → Late** layers where stable semantic structures and long-range identity features are formed.  
See: [[Depth Model/Middle]], [[Depth Model/Late]]

---

## Evidence
Documented across models via:
- ablations disrupting narrative or dialogue consistency  
- activation patching restoring correct entity-linking behavior  
- probing studies identifying identity and state-bearing latent vectors  
- circuit-level analysis showing multi-layer propagation of entity features

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Multi-sentence identity continuity

**Input:**  
*Emma left her umbrella on the bus. Later that evening, she realized she needed it for the rain.*

**Mechanism:**  
The model maintains a persistent representation of *umbrella* and links *it* in the second sentence back to the original object.

**Output:**  
*It refers to the umbrella.*

---

### Example 2: Multiple-entity disambiguation

**Input:**  
*Tom met Bill after lunch. He suggested going for a walk.*

**Mechanism:**  
The model uses contextual cues and attention patterns to identify that *He* most plausibly refers to *Tom*, the subject of the prior sentence.

**Output:**  
*He refers to Tom.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Memory & Dependency** (PRIMARY) | [[State-Tracking Head\|Head-Types-State-Tracking-Head]], [[Coreference Head\|Head-Types-Coreference-Head]], [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Coreference Mechanism\|Mechanisms-Coreference]], [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]], [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Induction Head\|Head-Types-Induction-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Induction Mechanism\|Mechanisms-Induction]] | [[Induction Circuit\|Circuits-Induction-Circuit]] |

---

## Open Questions
- How persistent are entity-state features across extremely long contexts?  
- How does the model reconcile contradictory information about an entity?  
- How many simultaneous entities can be reliably tracked in large models?  
- How does RLHF influence or bias the stability of entity tracking?
