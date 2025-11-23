## Canonical Name
**Coreference Head**  
(also: *pronoun-resolution head*, *entity-linking head*)

## Summary
A **Coreference Head** links a reference expression (e.g., *he*, *she*, *they*, *the man*, *the city*) to the correct earlier entity in the context.  
It is a mid-depth, semantically informed head type that provides the main attention signal used in the **Coreference Circuit**.

Coreference Heads differ from Reference-Resolution Heads by operating at a more **semantic** level rather than relying on surface-form similarity.

---

## Functional Description
Coreference Heads perform:

- **semantic matching** between a reference and its antecedent  
- **role-consistent linking** (subject/object distinctions)  
- **entity identity propagation** across multiple mentions  
- **disambiguation among competing entities**  
- **support for pronoun grounding and consistency**  

They enable the model to resolve “who is who” and maintain narrative or informational coherence.

---

## Attention Pattern
Typical signatures:

- strong attention from a pronoun/reference → earlier entity mention  
- secondary attention to other mentions of the same entity  
- weak or no attention to incorrect candidates  
- attention not strictly lexical — entity semantics matter  
- often asymmetric depending on syntactic structure  

This attention pattern is the diagnostic mark of a Coreference Head.

---

## Typical Depth Range
Coreference Heads usually appear in:

- [[Depth Model/Middle]]

with supporting late-stage refinement from Name-Mover Heads.

---

## Implementation & MLP Interaction
MLPs in the same layers typically:

- encode latent entity representations  
- track entity states (positions, roles, features)  
- propagate short semantic summaries  
- support the injection of correct antecedent features into later layers  

These interactions allow Coreference Heads to work with Entity-Tracking MLP features.

---

## Associated Mechanisms
Coreference Heads enable or support:

- [[Mechanisms/Coreference]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Sequential Continuation]] (in list-like structures)

---

## Associated Circuits
Coreference Heads form the **middle stage** of the [[Circuits/Coreference Circuit]]:

- Early: mention detection  
- **Middle: Coreference Head performs semantic link**  
- Late: Name-Mover Heads insert the correct entity  

They may also contribute to circuits involving:
- entity substitution  
- question answering  
- narrative consistency

See: [[Circuits]]

---

## Behavioral Examples

**Simple pronoun resolution**
    
    Input: "Alice met Bob. She smiled."
    Head: attends strongly to “Alice”

**Semantic linking**
    
    Input: "John bought a car. The vehicle was red."
    Head: attends from “vehicle” → “car”

**Multiple competing entities**
    
    Input: "Tom spoke to Bill after he arrived."
    Head: differentiates subject/object roles

**Recurrent entity**
    
    Input: "The city was cold. The city"
    Head: attends to the earlier instance of “The city”

---

## Notes
- Coreference Heads appear in nearly all sufficiently large transformers.  
- They often work closely with Reference-Resolution Heads and Name-Mover Heads.  
- They are a central component for narrative competence and entity coherence.

