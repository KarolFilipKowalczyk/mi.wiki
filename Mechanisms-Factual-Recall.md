## Summary
**Factual Recall** is a mechanism where the model retrieves stored knowledge from its parameters when prompted with an entity, concept, or fact pattern.  
It enables the production of canonical information such as definitions, attributes, dates, relationships, and widely known facts.  
This mechanism underlies encyclopedic answering, stable entity knowledge, and the ability to supplement context with parametric memory.

---

## Functional Description
Factual Recall activates when the model encounters inputs that match internal knowledge associations learned during training. It retrieves compressed, parameterized information about entities and concepts, often requiring minimal context. Unlike reasoning mechanisms, Factual Recall retrieves what the model already knows rather than deriving new conclusions.

Factual Recall enables:
- retrieving stored facts about people, places, events, and concepts  
- providing canonical definitions or descriptions  
- supplying memorized associations such as attributes or relationships  
- grounding answers even when no supporting text is present  
- supporting broader reasoning by providing factual primitives  

It operates through attention that identifies the recall cue and MLPs that amplify latent factual representations, projecting stored knowledge back into the residual stream.

---

## Implementation Signals

### Attention
- attention to entity or concept tokens that trigger factual associations  
- weak reliance on long-range context except for disambiguation  
- focus on tokens matching known knowledge bases or definitional patterns  

### MLPs
- activation of latent factual vectors representing attributes, dates, roles, and relationships  
- construction of fact-specific embeddings that later layers refine into output tokens  

### Depth
Factual Recall primarily occurs in **Middle** layers, where latent factual features emerge and stabilize before later formatting and reasoning components engage.  
See: [[Depth Model/Middle]]

---

## Evidence
Well-established across models via:
- ablations removing stored knowledge for specific entities  
- activation patching restoring factual recall after disruption  
- probing studies identifying entity- and fact-specific subspaces  
- circuit analyses showing coordinated factual retrieval pathways

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Entity attribute recall

**Input:**  
*Marie Curie was known for her research in what scientific field?*

**Mechanism:**  
The model recognizes *Marie Curie* as a factual cue and retrieves the stored association with her scientific contributions.

**Output:**  
*radioactivity and chemistry*

---

### Example 2: Definition recall

**Input:**  
*What is photosynthesis?*

**Mechanism:**  
The model retrieves the definitional knowledge encoded in parametric memory rather than relying on contextual inference.

**Output:**  
*the process by which plants convert light energy into chemical energy*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Knowledge Retrieval** (PRIMARY) | [[Entity Head\|Head-Types-Entity-Head]], [[Fact Head\|Head-Types-Fact-Head]], [[Name-Mover Head\|Head-Types-Name-Mover-Head]] | [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]], [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]], [[Early-Knowledge-Activation\|Mechanisms-Early-Knowledge-Activation]] | [[Factual Retrieval Circuit\|Circuits-Factual-Retrieval-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Strategy Head\|Head-Types-Strategy-Head]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |

---

## Open Questions
- How precise and stable are factual vectors across model scales and training runs?  
- When does factual recall override contextual evidence, and why?  
- To what extent can parametric factual memory be disentangled from associative patterning?  
- How does alignment influence which facts are emphasized or suppressed?
