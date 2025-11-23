## Summary
**Schema Retrieval** is the mechanism by which a transformer activates a **pretrained knowledge template** — a structured frame or schema — relevant to the current context.  
Schemas represent generalized patterns such as *restaurant scripts*, *biographical summaries*, *scientific explanations*, or *document templates*.  
This mechanism goes beyond retrieving a single fact: it retrieves a **structured latent representation** of how information in that domain is typically organized.

---

## Functional Description
Schema Retrieval allows the model to:

- load domain-specific templates (e.g., “X is the capital of Y”, “A causes B”)  
- activate common event scripts (ordering food, traveling, timelines)  
- follow typical document structures (JSON, citations, essays, summaries)  
- produce information in the correct *shape* even before specific facts are added  
- infer missing details from a familiar schema  

It acts as **template activation**, preparing the model to fill in details using other mechanisms such as Factual Recall.

---

## Implementation Signals

### Attention
Attention typically:
- highlights the topic or entity that triggers a known schema  
- retrieves context tokens that determine *which schema* to activate  
- attends widely across the prompt to gather domain cues  

Attention selects the appropriate schema but does not store it.

### MLPs
MLPs store and activate schema structures by:
- encoding generalized domain patterns  
- representing typical ordering of information  
- shaping logits toward schema-consistent outputs  
- enabling structured completions even with sparse input  

MLPs form the main substrate of schema knowledge.

### Depth
Schema Retrieval is strongest across:

- [[Depth Model/Middle]] (schema activation)  
- [[Depth Model/Late]] (schema-constrained generation)

---

## Evidence
Supported by:
- activation patching showing schema-level recovery  
- ablation of schema-bearing MLP layers degrading structured outputs  
- SAE features encoding latent templates or domain structures  
- behavioral tests showing strong schema generalization (scripts, outlines, event patterns)  
- consistent cross-model emergence in LLaMA, GPT, Mistral, etc.

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Schema Retrieval interacts with:

- [[Mechanisms/Factual Recall]] (filling in schema slots)  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Entity Tracking]] (for role-based schemas)

---

## Associated Head Types
Head types commonly supporting this mechanism:

- [[Head Types/Topic-Relevance Head]] (context focus)  
- [[Head Types/Global-Attention Head]] (long-range schema activation)  
- [[Head Types/Output-Schema Head]] (late structural enforcement)  
- [[Head Types/Algorithmic-Continuation Head]] (schema sequencing)  
- [[Head Types/Implicit-RAG-Routing Head]]

---

## Associated MLP Types
MLP types that implement or activate latent schema structures:

- [[MLP Types/Schema-Retrieval MLP]] (stores and triggers domain-specific templates, scripts, and structured frames)  
- [[MLP Types/Semantic-Transformation MLP]] (maps contextual embeddings into the latent schema space)  
- [[MLP Types/Context-Selection MLP]] (selects which schema should be activated from multiple candidates)  
- [[MLP Types/Formatting-Structure MLP]] (reinforces the structural layout or template shape of the retrieved schema)  
- [[MLP Types/Representation-Compression MLP]] (compresses large domain structures into reusable latent templates)

These MLPs collectively serve as the template-activation subsystem, enabling structured domain knowledge retrieval.

---

## Associated Circuits
Schema Retrieval appears in:

- structured-answer circuits (Middle → Late)  
- [[Circuits/Output Formatting Circuit]] (for schema-shaped output formats)  
- narrative-schema circuits (story frames, scripts)  
- question-answering circuits  

Full list: [[Circuits]]

---

## Examples

**Domain template**
    
    Input: "Einstein is best known for"
    → activates the “scientific biography” schema

**Script activation**
    
    Input: "When you enter a restaurant,"
    → loads the restaurant-service event script

**Document structure**
    
    Input:
      {
        "name": "Alice",
    → activates JSON-schema constraints

**Common causal schema**
    
    Input: "Because the pressure increased,"
    → triggers a causal explanation template

---

## Open Questions
- How many schemas can models store, and how are they organized?  
- How stable are schemas across architectures and training scales?  
- How does alignment modify, suppress, or reinforce specific schemas?  
- Can models combine schemas or interpolate between them?
