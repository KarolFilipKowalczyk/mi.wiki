## Summary
The **Factual Retrieval Circuit** is the multi-layer computation that retrieves **stored factual knowledge** (names, places, definitions, properties, general world facts) and inserts it into the model’s output.  
It integrates attention-based context gathering with MLP-driven knowledge recall and late-layer movement of the retrieved fact into the logits.

This circuit underlies general QA, encyclopedic knowledge, entity attribute recall, and many reasoning tasks that require world knowledge.

---

## High-Level Flow (E → M → L)

1. **Early (entity & topic identification)**  
   - Previous-Token and Local-Pattern Heads detect entities and question structure.  
   - Instruction Heads determine whether the user is asking a question or requesting knowledge.  
   - Topic-Relevance Heads highlight key terms needing retrieval.  
   See: [[Depth Model/Early]]

2. **Middle (knowledge activation & semantic routing)**  
   - Global-Attention Heads gather distributed context from the prompt.  
   - Router Heads route computation to knowledge-related subspaces.  
   - MLPs activate **latent factual representations** (entity memory, fact clusters).  
   - Semantic Routing mechanism selects the correct fact from internal storage.  
   See: [[Depth Model/Middle]]

3. **Late (fact selection & output integration)**  
   - Name-Mover Heads move the retrieved fact token(s) into the output path.  
   - Output-Schema Heads ensure formatting consistency (e.g., single-word answers, lists).  
   - Late MLPs refine the final fact representation and suppress distractors.  
   See: [[Depth Model/Late]]

The result is accurate insertion of stored factual knowledge into the model’s answer.

---

## Components Involved

### Attention Heads
- [[Head Types/Previous-Token Head]]  
- [[Head Types/Local-Pattern Head]]  
- [[Head Types/Instruction Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Name-Mover Head]]
- [[Head Types/Fact Head]]
- [[Head Types/Implicit-RAG-Routing Head]]

### MLP Blocks
MLPs contribute by:

- storing **latent knowledge vectors** (entity attributes, facts, definitions)  
- activating the correct fact given the question context  
- suppressing irrelevant or confusable facts  
- integrating fact representations with output layers  
- refining the factual token’s representation prior to insertion  

MLPs are the core of factual memory in modern LLMs.

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early Stage (entity detection):**
- [[MLP Types/Lexical-Feature MLP]] (processes entity tokens and question words)
- [[MLP Types/Feature-Construction MLP]] (builds initial semantic features for entities)
- [[MLP Types/Instruction-Cue MLP]] (detects question-asking intent)

**Middle Stage (knowledge activation & routing):**
- [[MLP Types/Entity-Integration MLP]] (activates entity-specific knowledge representations)
- [[MLP Types/Schema-Retrieval MLP]] (retrieves fact schemas from latent memory)
- [[MLP Types/Semantic-Transformation MLP]] (refines fact representations based on context)
- [[MLP Types/Routing-Control MLP]] (directs computation to knowledge subspaces)
- [[MLP Types/Context-Selection MLP]] (determines relevant context for retrieval)

**Late Stage (fact selection & output):**
- [[MLP Types/Relevance-Filtering MLP]] (suppresses distractor facts)
- [[MLP Types/Response-Polishing MLP]] (refines final fact representation)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes retrieved fact in output)

MLPs store distributed factual knowledge and activate it based on attention-selected context.

---

## Associated Mechanisms
The Factual Retrieval Circuit implements or depends on:

- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Pattern Completion]] (simple factual patterns)  

---

## Implementation Details

### Attention Signatures
- attention jumps to the question-defining term (“capital of France”, “Einstein”, “DNA”)  
- long-range attention integration for multi-sentence queries  
- disambiguation of entities with similar names or attributes  
- suppression of distractor entities with partial match overlap  

### Residual + MLP Flow
- middle-layer MLPs activate the relevant fact  
- residual stream carries a “fact-state vector” forward  
- late-layer mixing moves the fact into logit space through name-mover pathways  

### Multi-Layer Processing
Factual Retrieval is a canonical example of **MLP-driven memory + attention-driven routing**.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**Simple factual QA**
    
    "What is the capital of Japan?"
    → “Tokyo”

**Entity attribute recall**
    
    "What is Einstein famous for?"
    → “theory of relativity”

**Definition recall**
    
    "What is photosynthesis?"
    → retrieves biological definition.

**Topic disambiguation**
    
    "Tell me about Paris."
    → city vs. person disambiguation via middle-layer routing.

**Indirect factual retrieval**
    
    "Where was the writer of '1984' born?"
    → resolves “writer of 1984” → George Orwell → fact retrieval.

---

## Notes
- Factual Retrieval is heavily strengthened by scale, training data quality, and depth.  
- Knowledge is distributed across many MLPs rather than a single location.  
- Retrieval errors often stem from **semantic routing errors** rather than memory failure.  
- Factual recall interacts with reasoning circuits when facts must be combined.

---

## Related pages
- [[Circuits]]  
- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Semantic Routing]]  
- [[Head Types/Name-Mover Head]]  
- [[Depth Model]]