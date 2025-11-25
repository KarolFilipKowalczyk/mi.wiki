## Summary
**Entity Tracking** is a mechanism where the model maintains evolving representations of entities across long stretches of text.  
It enables consistent reasoning about identity, properties, states, and roles even when references are indirect or widely separated.  
This mechanism underlies narrative coherence, multi-turn dialogue understanding, and long-context reasoning across complex documents.

---

## Functional Description
Entity Tracking assigns each entity a persistent latent representation and continuously updates it as the context provides new information. As the model processes more text, it integrates new attributes, actions, and states into these representations, enabling consistent reasoning even when explicit mentions are sparse or indirect.

Entity Tracking enables:
- maintaining identity across repeated, pronominal, or descriptive references  
- updating entity properties and states over time  
- integrating long-distance cues to preserve continuity  
- supporting narrative, factual, and conversational coherence  
- enabling reasoning that depends on stable entity-level memory  

It operates through retrieval heads that gather prior mentions, MLPs that update entity-state features, and depth-spanning pathways that propagate the updated states forward.

---

## Implementation Signals

### Attention
- backward attention linking current mentions to all earlier mentions of the same entity  
- attention to descriptive or state-bearing tokens affecting the entity  
- retrieval of non-adjacent attributes across long spans  

### MLPs
- constructing and updating entity-level latent states  
- integrating new attributes, roles, or actions into stable representations  

### Depth
Entity Tracking primarily occurs in **Middle → Late** layers, where models integrate semantic information and maintain long-lived latent structures.  
See: [[Depth Model/Middle]], [[Depth Model/Late]]

---

## Evidence
Documented across models via:
- ablations that break narrative or dialogue consistency  
- activation patching restoring correct entity-state propagation  
- probing studies identifying persistent identity and state vectors  
- circuit analyses showing multi-layer entity propagation pathways

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: State maintenance over long context

**Input:**  
*Liam placed his keys on the table before going outside. After returning from his walk, he looked for them again.*

**Mechanism:**  
The model retrieves the earlier event in which *keys* were placed on the table and maintains this state across the intervening narrative.

**Output:**  
*The keys are on the table.*

---

### Example 2: Multi-turn dialogue entity consistency

**Input:**  
*I adopted a puppy last week. He keeps chewing on everything. Do you have advice for training him?*

**Mechanism:**  
The model links *he* and *him* to *puppy* and tracks the developing context about behavior and training needs.

**Output:**  
*Advice appropriate for training a puppy.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Memory & Dependency** (PRIMARY) | [[State-Tracking Head\|Head-Types-State-Tracking-Head]], [[Coreference Head\|Head-Types-Coreference-Head]], [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Coreference Mechanism\|Mechanisms-Coreference]], [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]], [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Induction Head\|Head-Types-Induction-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Induction Mechanism\|Mechanisms-Induction]] | [[Induction Circuit\|Circuits-Induction-Circuit]] |

---

## Open Questions
- How stable are entity-state representations over extremely long contexts?  
- How do models reconcile conflicting information about an entity across different spans?  
- How does entity tracking interact with reasoning mechanisms that require abstract or hypothetical representations?  
- To what extent does entity-state persistence depend on model size or training distribution?
