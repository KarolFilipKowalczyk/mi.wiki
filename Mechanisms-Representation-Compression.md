## Summary
**Representation Compression** is the mechanism by which a transformer **compresses complex or high-dimensional information** into smaller, more efficient latent vectors as it moves deeper through the network.  
This allows the model to store **summaries, abstractions, or distilled semantic states** that can be carried across many layers without overwhelming the residual stream.

Compression is essential for long-context reasoning, narrative coherence, retrieval, and safety classification, where large amounts of information must be retained in compact form.

---

## Functional Description
Representation Compression enables the model to:

- condense long spans of text into manageable latent vectors  
- merge multiple related features into a single compact representation  
- store state information about entities, topics, or tasks  
- preserve relevant information while discarding surface-level details  
- maintain continuity of meaning across thousands of tokens  
- allow later layers to operate on **summaries** rather than raw text  
- reduce noise and irrelevant signals accumulated across depth  

It is the model’s internal form of **semantic summarization**.

---

## Implementation Signals

### Attention
Attention helps compression by:

- selecting which spans of the input to compress  
- highlighting the parts of context that should be preserved  
- down-weighting irrelevant sections to avoid including them in the summary  
- grouping semantically similar content across long contexts  
- cooperating with Focus and Routing Heads to isolate what must survive compression

Attention chooses the **content**, MLPs perform the **compression**.

### MLPs
MLPs are the main compression engine:

- project high-dimensional feature bundles into lower-dimensional latent vectors  
- combine structural, semantic, and contextual signals into unified states  
- eliminate redundant or noisy feature components  
- store compact information that is used for retrieval or reasoning  
- propagate compressed states across depth and across long-range context  
- produce “state vectors” used by reasoning, dialogue, and narrative circuits

MLPs produce efficient, abstract representations that persist across many layers.

### Depth
Representation Compression occurs mostly in:

- [[Depth Model/Middle]] — first major phase of compression  
- [[Depth Model/Late]] — refinement of compressed state vectors for downstream tasks  
- Early layers do not compress; they expand and construct features.

---

## Evidence
Supported by:

- **SAEs**, which reveal progressively more abstract and compressed features in mid/late layers  
- **activation patching** showing loss of long-range coherence if compression layers are removed  
- **document-level QA** benefiting from compressed representations  
- **logit lens** revealing that deeper layers operate on compressed, not raw, meaning  
- **linear probes** showing compact representations carrying task, topic, and narrative information

See also: [[Multi-Layer Processing]]

---

## Related Mechanisms
Representation Compression interacts with:

- [[Mechanisms/Latent Feature Extraction]]  
- [[Mechanisms/Abstraction Mapping]]  
- [[Mechanisms/Feature Construction]]  
- [[Mechanisms/Semantic Transformation]]  
- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Relevance Filtering]]  
- [[Mechanisms/Long-Range Dependency]]

---

## Associated Head Types
Head types involved in or benefiting from compression include:

- [[Head Types/Long-Range-Dependency Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Focus Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Entity Head]]  
- [[Head Types/Bridging Head]]  

---

## Associated Circuits
Representation Compression is essential in:

- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  
- [[Circuits/Reasoning Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  

General directory: [[Circuits]]

---

## Behavioral Examples

**Document summarization (internal)**
    
    The model compresses large passages into a compact “what matters” vector.

**Dialogue memory**
    
    User preferences or prior statements are held in compressed form across turns.

**Narrative continuation**
    
    Plot and character state stored as compressed state vectors.

**Long-range reasoning**
    
    Model carries high-level problem state through many layers to complete multi-step computations.

**Safety signal compression**
    
    Risky or harmful context encoded into compact “safety vectors” for late-layer enforcement.

---

## Open Questions
- How “lossy” is the compression, and what information is preserved vs discarded?  
- Are compressed representations disentangled or heavily fused?  
- How does compression limit or enable long-context performance?  
- To what degree do compression failures cause hallucination or drift?

