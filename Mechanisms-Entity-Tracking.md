## Summary
**Entity Tracking** is the mechanism by which a transformer maintains information about entities (persons, objects, locations, abstract items) across multiple mentions or across long spans of text.  
It keeps track of *which entities are present*, *their roles*, and *changes to their state*, enabling coherent narratives and long-range reasoning.

Entity Tracking provides the continuous “thread” tying together mentions, descriptions, and references.

---

## Functional Description
Entity Tracking enables the model to:

- maintain memory of entities across sentences or paragraphs  
- accumulate attributes or properties (“John is tall… John then…”)  
- preserve consistent roles (subject, object, speaker, addressee)  
- integrate new information into an existing entity representation  
- differentiate between multiple active entities  
- support tasks like QA, summarization, and narrative generation  

It is more persistent and memory-like than Coreference, which resolves *individual links*.  
Entity Tracking is the **stateful layer** of entity management.

---

## Implementation Signals

### Attention
- attends to earlier mentions or descriptors  
- highlights tokens that define an entity’s properties  
- reinforces semantic-role and entity boundaries  
- integrates separated mentions into a unified representation

### MLPs
MLPs are heavily involved:
- encode latent entity embeddings  
- store updated entity feature states  
- propagate entity memory forward  
- inject entity information into later predictions  

MLPs effectively serve as “memory cells” during tracking.

### Depth
Entity Tracking is strongest in:
- [[Depth Model/Middle]] (state building)  
- [[Depth Model/Late]] (selection and update)

Early layers only provide surface cues.

---

## Evidence
Supported by:
- activation patching showing entity-state recovery  
- ablations breaking multi-sentence consistency  
- SAE features encoding identity, role, and properties  
- attention maps showing re-identification of entities  
- long-context behavior degradation when disabled  

Methods: [[Multi-Layer Processing]]

---

## Related Mechanisms
Entity Tracking connects to:

- [[Mechanisms/Coreference]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Sequential Continuation]] (for list-like or ordered entities)  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Induction]] (when repeated A’s represent an entity)

---

## Associated Head Types
Typical head types involved:

- [[Head Types/Coreference Head]]  
- [[Head Types/Reference-Resolution Head]]  
- [[Head Types/Duplicate-Token Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Name-Mover Head]]

---

## Associated MLP Types
MLP types that implement or maintain persistent entity state:

- [[MLP Types/Entity-Integration MLP]] (builds and updates entity-state vectors across mentions)  
- [[MLP Types/Schema-Retrieval MLP]] (activates latent schemas that organize entity attributes and roles)  
- [[MLP Types/Semantic-Transformation MLP]] (integrates new contextual information into an existing entity representation)  
- [[MLP Types/Context-Selection MLP]] (selects the active entity when multiple entities compete for attention)  
- [[MLP Types/Representation-Compression MLP]] (compresses long-range entity information into stable latent features)

Together these MLPs form the memory-like substrate that stores and updates entity representations across depth and distance.

---

## Associated Circuits
Entity Tracking participates in:

- [[Circuits/Coreference Circuit]]  
- [[Circuits/Structural Alignment Circuit]]  
- narrative-coherence circuits (Middle → Late)

More circuits: [[Circuits]]

---

## Examples

**Persistent entity**
    
    "Alice lives in Paris. Alice later moved to Berlin."
    → Alice’s identity persists across sentences.

**Accumulated attributes**
    
    "John is tall. John is also a musician."
    → John’s attributes combine into a single entity representation.

**Multiple entities**
    
    "Tom met Bill. He greeted him warmly."
    → Tracks both Tom and Bill, enabling correct disambiguation.

**Long-range entity**
    
    "The book was missing. Hours later, the book was found."
    → Tracks “the book” across distant mentions.

---

## Open Questions
- How stable are entity representations across transformer sizes?  
- How many entities can be tracked simultaneously?  
- How does RLHF modify or bias entity tracking?  
- How does long-context scaling change entity memory limits?
