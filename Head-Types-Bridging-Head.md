## Canonical Name
**Bridging Head**  
(also: *associative reference head*, *inferential-link head*, *implicit-reference head*)

---

## Summary
A **Bridging Head** resolves implicit references by linking a current mention to an earlier, contextually related entity even when the relationship is not explicitly stated.  
It enables part–whole, role-based, and associative inference, allowing the model to connect concepts like *house → door* or *restaurant → waiter*.  
Its defining characteristic is selective attention to contextually related nouns that complete an implied relationship.

---

## Functional Description
A Bridging Head identifies implicit entity relationships by attending to earlier tokens that stand in a typical semantic or world-knowledge connection with the current mention. Instead of seeking identical string matches or strict coreference, it uses contextual associations—part–whole relations, roles, functions, ownership, or causal links. When such a relationship is detected, the head writes a bridging signal into the residual stream that informs entity-tracking and discourse integration mechanisms.

Key operations include:
- **Implicit relation detection**: identifies part–whole, role, causal, or associative links.  
- **Contextual relevance filtering**: selects the entity most likely connected to the current mention.  
- **Discourse inference**: deduces unstated relationships required for narrative coherence.  
- **Bridge signaling**: writes a connecting representation supporting downstream entity reasoning.

These heads operate over short-to-medium ranges, extending reference capabilities beyond literal or strict semantic identity.

---

## Attention Pattern
Typical behavior:

- selective attention to earlier nouns or noun phrases that form typical associations  
- emphasis on objects or entities with part–whole or role-based relationships  
- weak attention to purely similar or repeated tokens  
- scattered but meaningful attention peaks linking conceptually related mentions

---

## Typical Depth Range
Bridging Heads are mainly found in:

- [[Depth Model/Middle]]

with inputs supplied by earlier reference-resolution heads and refinement from later entity-tracking components.

---

## Behavioral Examples

### Example 1: Part–whole bridging

**Input:**  
*We entered the house. The door was blue.*

**Behavior:**  
*The door* attends to *the house* as the most relevant entity in a part–whole relationship.

**Effect:**  
The model interprets *the door* as belonging to *the house*, not a random door.

---

### Example 2: Role-based association

**Input:**  
*The restaurant was busy. The waiter apologized.*

**Behavior:**  
*The waiter* attends to *the restaurant*, linking the role to the establishment.

**Effect:**  
The model infers that the waiter works at that restaurant, maintaining narrative coherence.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Memory & Dependency** (PRIMARY) | [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | [[Coreference Head\|Head-Types-Coreference-Head]], [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |

---

## Notes
- Provides inferential links that go beyond exact matches or strict coreference.  
- Essential for naturalistic discourse where many relations are unstated but implied.  
- Enhances narrative coherence by supplying world-knowledge-driven connections.
