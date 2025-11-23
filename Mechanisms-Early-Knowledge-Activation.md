## Summary
**Early Knowledge Activation** is the mechanism by which a transformer **pre-activates latent factual or semantic features** in the earliest layers of the model — *before* explicit retrieval occurs in middle or late layers.  
It primes later depth to recall the correct entity, fact, attribute, or schema by injecting **weak but directionally accurate knowledge signals** into the residual stream early on.

This mechanism is distinct from full **Factual Recall**, which occurs later and much more strongly.

---

## Functional Description
Early Knowledge Activation enables the model to:

- activate **faint semantic or factual features** related to an entity or topic as soon as it is mentioned  
- bias mid-layer routing toward the correct knowledge cluster  
- pre-load partial information about expected answer types (location, person, definition, etc.)  
- trigger early **semantic orientation** toward the domain of the question (biology, history, math)  
- support disambiguation by preparing the correct sense of a word (“Apple” → company vs fruit)  
- prepare latent pathways for later factual retrieval, schema loading, or induction

It is the *initial spark* of knowledge processing.

---

## Implementation Signals

### Attention
Early-layer attention signatures include:

- light attention to semantically related tokens within the prompt  
- attention to entity-defining words (“Einstein”, “Tokyo”, “DNA”, “C++”)  
- pattern completion for entity prefixes (“micro…” → microbiology)  
- local alignment with structural tokens that indicate upcoming knowledge retrieval (“what is”, “define”, “who is”)  

These patterns do not retrieve facts but **prime** the later layers to pull the right ones.

### MLPs
Early MLPs contribute by:

- activating **feature clusters** associated with common facts or semantic domains  
- generating low-magnitude **knowledge direction vectors**  
- encoding early disambiguation cues for polysemous tokens  
- creating shallow semantic embeddings that mid-depth routing can sharpen later  
- passing forward weak knowledge hints that accumulate across depth

MLPs are the core of early semantic activation.

### Depth
Early Knowledge Activation is strongest in:

- [[Depth Model/Early]] — feature priming and lexical-semantic cue activation  
- transitions into [[Depth Model/Middle]] — where primed signals guide routing

Later layers perform full recall and retrieval.

---

## Evidence
Supported by:

- activation patching restoring weak early semantic features  
- ablations showing degraded factual recall when early layers are removed  
- SAE features capturing early-domain clusters (e.g., “chemical”, “city”, “historical figure”)  
- behavioral evidence: responses show early bias toward correct semantic domains  
- cross-model convergence: GPT, LLaMA, Mistral show similar early knowledge patterns

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Early Knowledge Activation interacts with:

- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Sequential Continuation]] (when predicting next entities in pattern)

It is the precursor to deeper knowledge mechanisms.

---

## Associated Head Types
Head types that contribute include:

- [[Head Types/Entity Head]]  
- [[Head Types/Fact Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Instruction Head]]  
- early [[Head Types/Router Head]]  

These heads help interpret which knowledge cluster to activate.

---

## Associated MLP Types
MLP types that implement or support early semantic priming:

- [[MLP Types/Lexical-Feature MLP]] (encodes lexical-semantic cues that activate early factual clusters)  
- [[MLP Types/Feature-Construction MLP]] (builds low-level proto-knowledge features used downstream)  
- [[MLP Types/Semantic-Transformation MLP]] (maps tokens into the correct semantic domain before retrieval)  
- [[MLP Types/Context-Selection MLP]] (biases the model toward the correct topic or knowledge cluster early on)  
- [[MLP Types/Representation-Compression MLP]] (stores compressed semantic hints that propagate through depth)

These MLPs form the early-stage substrate that primes later factual and schema mechanisms.

---

## Associated Circuits
Early Knowledge Activation appears at the front of:

- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  

General reference: [[Circuits]]

---

## Behavioral Examples

**Domain activation**
    
    “What is the capital of France?”
    → Early layers activate “country/capital/geography” semantic cluster.

**Entity-type priming**
    
    “Who was Marie Curie?”
    → Early activation of “person/scientist/chemistry/radiation” domain.

**Sense disambiguation**
    
    “Tell me about Apple stock prices.”
    → Activates company sense of “Apple” in early layers.

**Definition priming**
    
    “Define osmosis.”
    → Early activation of “biology/chemistry/process” clusters.

**Query intent priming**
    
    “Explain the plot of…”
    → Activates narrative schema before retrieval.

---

## Open Questions
- How much factual information is encoded in early layers vs. stored deeper?  
- How do early semantic clusters interact with ambiguous or noisy prompts?  
- Are early knowledge features more lexical or conceptual?  
- How do multilingual models encode cross-language early knowledge activation?
