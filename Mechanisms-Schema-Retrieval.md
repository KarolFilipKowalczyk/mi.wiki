## Summary
**Schema Retrieval** is a mechanism where the model retrieves structured knowledge templates—schemas—based on the semantic category of the input.  
It enables filling in expected roles, properties, or relationships associated with a concept, allowing the model to go beyond isolated facts.  
This mechanism supports reasoning, analogy, and pattern-based generation by activating rich, domain-specific knowledge structures.

---

## Functional Description
Schema Retrieval activates when the model encounters cues that match known conceptual structures, such as events, professions, object categories, or social situations. Instead of recalling isolated facts, the model retrieves an entire template of expected attributes, roles, and relations, which guides downstream reasoning and generation.

Schema Retrieval enables:
- activating domain-specific knowledge templates  
- inferring unstated roles, actions, or relationships  
- supporting analogy and pattern filling  
- providing structured expectations for factual recall  
- enriching responses with contextually relevant knowledge  

It works through specialized attention heads that identify schema cues and MLPs that generate latent schema vectors, which propagate through deeper layers and guide reasoning circuits.

---

## Implementation Signals

### Attention
- strong attention to schema-triggering tokens (e.g., professions, events, biological terms)  
- retrieval of related conceptual exemplars or prototypes  
- cross-span linking that enriches schema activation with contextual cues  

### MLPs
- activation of schema-specific latent vectors  
- construction of predicted roles, properties, or relationships associated with the schema  

### Depth
Schema Retrieval primarily occurs in **Middle → Late** layers, where domain knowledge and conceptual structure are richly encoded.  
See: [[Depth Model/Middle]], [[Depth Model/Late]]

---

## Evidence
Documented across models via:
- ablations reducing ability to apply domain templates or infer expected attributes  
- activation patching restoring schema-consistent outputs  
- probing studies discovering structured clusters representing conceptual categories  
- circuit analyses showing schema-triggered multi-step reasoning pathways

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Profession schema retrieval

**Input:**  
*A veterinarian examined the injured animal.*

**Mechanism:**  
The model retrieves the veterinarian schema, including expected actions, roles, and typical knowledge about animal care.

**Output:**  
*The veterinarian is expected to diagnose and treat animals.*

---

### Example 2: Event schema retrieval

**Input:**  
*During the wedding, the guests waited quietly as the ceremony began.*

**Mechanism:**  
The model activates the wedding-event schema, including typical roles (guests, officiant, couple) and expected event structure.

**Output:**  
*The ceremony involves the couple exchanging vows before the officiant.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Knowledge Retrieval** (PRIMARY) | [[Schema-Retriever Head\|Head-Types-Schema-Retriever-Head]], [[Entity Head\|Head-Types-Entity-Head]] | [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]], [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]], [[Early-Knowledge-Activation\|Mechanisms-Early-Knowledge-Activation]] | [[Factual Retrieval Circuit\|Circuits-Factual-Retrieval-Circuit]], [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Strategy Head\|Head-Types-Strategy-Head]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |

---

## Open Questions
- How richly structured are schema vectors across different domains?  
- How does the model decide when to activate a schema versus relying on factual recall?  
- How do competing schemas interact when contexts include ambiguous cues?  
- To what extent are schemas learned explicitly versus emerging from distributional patterns?
