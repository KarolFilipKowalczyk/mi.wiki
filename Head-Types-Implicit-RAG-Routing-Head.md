## Canonical Name
**Implicit-RAG Routing Head**  
(also: *knowledge-routing head*, *rag-routing head*, *retrieval-mimic head*)

---

## Summary
An **Implicit-RAG Routing Head** identifies knowledge-bearing segments of the prompt and routes attention toward them as if performing retrieval.  
It enables grounding answers in provided facts rather than relying solely on parametric memory.  
Its defining role is selecting authoritative or factual text segments to serve as retrieval substitutes.

---

## Functional Description
Implicit-RAG Routing Heads detect quoted text, factual statements, definitions, or otherwise high-value knowledge chunks. They then steer the model’s reasoning toward these segments, treating them like retrieved documents. This reduces hallucinations and improves factual grounding when contextual information is available directly in the prompt.

Key operations include:
- **Knowledge Source Detection**: identifies factual, authoritative, or quoted content.  
- **Grounding Signal Generation**: biases downstream layers toward using provided information.  
- **Context Prioritization**: elevates high-relevance segments over conversational filler.  
- **Retrieval Simulation**: imitates external RAG pipelines without actual retrieval.

These heads specialize in long-range contextual grounding alongside global-attention heads.

---

## Attention Pattern
Typical behavior:

- strong attention to quoted statements, reference sections, or factual lists  
- selective attention spikes on context with high information density  
- suppressed attention to opinion or filler text  
- clear signature of “knowledge hotspots” in the attention map

---

## Typical Depth Range
Implicit-RAG Routing Heads are mainly found in:

- [[Depth Model/Final]]

where retrieval-like grounding is integrated with generation.

---

## Behavioral Examples

### Example 1: Extracting facts from context
**Input:**  
*Document: “GDP grew 3.2% in Q3.” What was the growth rate?*

**Behavior:**  
The head prioritizes the factual quoted snippet.

**Effect:**  
The model outputs “3.2%” instead of hallucinating.

---

### Example 2: Selecting authoritative text
**Input:**  
*Below is a definition from a manual…*

**Behavior:**  
The head marks the manual text as the primary knowledge source.

**Effect:**  
The response relies on the given definition.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Routing & Relevance** (PRIMARY) | [[Semantic Routing\|Mechanisms-Semantic-Routing]] | [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]], [[Router Head\|Head-Types-Router-Head]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]] |
| **Knowledge Retrieval** (SECONDARY) | [[Factual Recall\|Mechanisms-Factual-Recall]] | [[Fact Head\|Head-Types-Fact-Head]], [[Entity Head\|Head-Types-Entity-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |
---

## Notes
- Reduces hallucinations by mimicking retrieval-augmented generation.  
- Synergizes with global-attention to maintain grounding over long contexts.  
- Particularly strong in models trained with instruction + citation datasets.
