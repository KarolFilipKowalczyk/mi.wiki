## Summary
**Abstraction Mapping** is a mechanism where the model transforms concrete linguistic expressions into higher-level conceptual representations.  
It enables recognition of categories, roles, themes, and relationships that go beyond the literal surface form.  
This mechanism provides a bridge between raw text and the abstract semantic structures used in reasoning, routing, and interpretation.

---

## Functional Description
Abstraction Mapping converts specific textual features—such as entities, actions, or descriptions—into generalized conceptual structures. It identifies underlying patterns such as category membership, thematic framing, or relational meaning and maps them into latent semantic spaces. Unlike Semantic Transformation, which reorganizes meaning, Abstraction Mapping *generalizes* meaning, allowing the model to treat instances as members of broader conceptual classes.

Abstraction Mapping enables:
- mapping entities to categories and roles  
- mapping actions to event types or general behavioral patterns  
- mapping concrete situations into abstract themes  
- enabling comparisons, generalizations, and schema-based reasoning  

It operates through mid-layer MLPs that construct generalized features and attention heads that gather cues from contextual tokens indicating conceptual structure.

---

## Implementation Signals

### Attention
- attends to tokens that signal category, purpose, relation, or role  
- retrieves earlier text that helps identify thematic or conceptual framing  
- highlights contextual cues that differentiate generalizable patterns  

### MLPs
- activate latent category or theme vectors  
- produce abstract semantic dimensions encoding roles, relations, or event types  
- generalize local textual signals into higher-level meaning  

### Depth
Abstraction Mapping primarily occurs in **Middle → Late** layers, where conceptual structure becomes stable and useful for reasoning.  
See: [[Depth Model/Middle]], [[Depth Model/Late]]

---

## Evidence
Documented across models via:
- probing studies identifying category, role, and theme vectors  
- ablations reducing conceptual generalization and thematic coherence  
- activation patching restoring abstract-meaning signals  
- circuit-level analyses showing transitions from concrete to abstract representation

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Category abstraction

**Input:**  
*The robin gathered twigs to build its nest.*

**Mechanism:**  
The model maps *robin* to the abstract category “bird” and interprets the event through typical nesting behavior.

**Output:**  
*The model generalizes the event as a bird engaging in nest-building.*

---

### Example 2: Thematic abstraction

**Input:**  
*She bought flowers for her friend’s birthday.*

**Mechanism:**  
The model identifies underlying themes such as celebration, gift-giving, and social bonding.

**Output:**  
*The model interprets the action as part of a broader gift-giving and celebration theme.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Stylistic & Persona** (PRIMARY) | [[Explanation Head\|Head-Types-Explanation-Head]], [[Persona Head\|Head-Types-Persona-Head]], [[Tone Head\|Head-Types-Tone-Head]] | [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Semantic Transformation Mechanism\|Mechanisms-Semantic-Transformation]], [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |
| **Knowledge Retrieval** (SECONDARY) | [[Entity Head\|Head-Types-Entity-Head]] | [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]] | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | [[Factual Retrieval Circuit\|Circuits-Factual-Retrieval-Circuit]] |

---

## Open Questions
- How abstract can these mappings become before losing fidelity to the original text?  
- How do abstraction layers interact with induction and analogy mechanisms?  
- Are abstraction pathways global across domains or specialized per topic?  
- How do failures in abstraction contribute to hallucinations or overgeneralization?
