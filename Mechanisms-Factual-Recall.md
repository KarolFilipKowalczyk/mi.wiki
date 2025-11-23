## Summary
**Factual Recall** is the mechanism by which a transformer retrieves stored factual information from its internal representations.  
It allows the model to answer questions, fill in known entity attributes, recall world knowledge, and provide correct associations learned during pretraining.

Factual Recall is a mid-to-late–depth mechanism driven primarily by MLP features and supported by semantic-filtering attention heads.

---

## Functional Description
Factual Recall enables the model to:

- retrieve facts about entities (capital cities, dates, definitions)  
- complete attribute associations (“Paris → France”, “Einstein → relativity”)  
- answer direct factual questions  
- map concepts to their known properties  
- apply memorized domain knowledge (science, geography, history, etc.)

It is not reasoning — it is **retrieval** of pretrained knowledge stored in MLP features.

---

## Implementation Signals

### Attention
Attention typically:
- highlights the main entity or topic in the question  
- retrieves context tokens that clarify which fact is required  
- focuses on descriptors or qualifiers relevant to the fact being recalled  

Attention is **not** the storage medium — it selects *which* fact to retrieve.

### MLPs
MLPs do the real recall work:
- store dense factual features  
- activate entity-specific or concept-specific representations  
- push the logits toward the correct fact token  
- combine with current context to choose the right fact sense  

MLPs are the primary locus of factual memory.

### Depth
Factual Recall emerges most strongly in:

- [[Depth Model/Middle]] (entity- and concept-activation)  
- [[Depth Model/Late]] (logit shaping and fact selection)

---

## Evidence
Factual Recall is supported by:
- activation patching showing fact recovery when specific layers are restored  
- MLP ablations disrupting known-fact retrieval  
- SAE features encoding facts or entity attributes  
- behavioral tasks demonstrating consistent factual performance  
- cross-model generality: all large LLMs exhibit similar recall behavior  

Methods: [[Multi-Layer Processing]]

---

## Related Mechanisms
Factual Recall interacts with:

- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Next-Token Structuring]] (contextual formatting of factual answers)  
- [[Mechanisms/Pattern Completion]] (when facts follow predictable templates)

---

## Associated Head Types
Head types that assist Factual Recall:

- [[Head Types/Topic-Relevance Head]] (focus on the queried entity)  
- [[Head Types/Global-Attention Head]] (broad factual context)  
- [[Head Types/Coreference Head]] (when the fact refers to earlier context)  
- [[Head Types/Name-Mover Head]] (sometimes used to insert factual tokens)  

---

## Associated MLP Types
MLP types that implement or support factual retrieval:

- [[MLP Types/Schema-Retrieval MLP]] (activates latent factual schemas and entity–attribute associations)  
- [[MLP Types/Entity-Integration MLP]] (binds entity identifiers to their stored factual features)  
- [[MLP Types/Semantic-Transformation MLP]] (maps entity/context embeddings into the correct factual sense)  
- [[MLP Types/Relevance-Filtering MLP]] (selects the correct fact when multiple candidates are plausible)  
- [[MLP Types/Representation-Compression MLP]] (stores compact conceptual and factual vectors used during recall)

These MLPs collectively store and activate the factual memory representations that drive mid-to-late–layer retrieval.

---

## Associated Circuits
Factual Recall participates in:

- QA circuits (Middle → Late)  
- [[Circuits/Coreference Circuit]] (if the fact is referenced indirectly)  
- [[Circuits/Output Formatting Circuit]] (for structured factual answers)

General page: [[Circuits]]

---

## Examples

**Direct factual recall**
    
    "What is the capital of France?"
    → "Paris"

**Entity attribute**
    
    "Einstein is known for"
    → "relativity"

**Definition recall**
    
    "Photosynthesis is"
    → "the process by which plants convert light into energy"

**Factual continuation**
    
    "The largest ocean on Earth is the"
    → "Pacific"

---

## Open Questions
- How localized is factual memory inside MLP layers?  
- How reliably can models disambiguate similar-looking facts?  
- Does long-context training change factual retrieval dynamics?  
- How much of factual recall survives alignment fine-tuning?
