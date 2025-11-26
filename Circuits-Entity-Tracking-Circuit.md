# Entity Tracking Circuit

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Entity Tracking Circuit** is the multi-layer pipeline that maintains **entity identity**, **entity state**, and **role continuity** across multiple mentions within a prompt.  
It ensures that a transformer can remember *who is who*, *which attributes belong to which entity*, and *how each entity evolves* across sentences, paragraphs, and long contexts.

This circuit underlies:
- narrative coherence  
- multi-sentence reasoning  
- cross-sentence reference resolution  
- question answering  
- long-range memory behaviors  

Modern Circuit Tracing (2024–2025) using **Cross-Layer Transcoders (CLTs)** and **Crosscoders** reveals a clear, depth-spanning feature pipeline: early entity detection → mid-layer identity propagation → late entity selection and integration.

---

## High-Level Circuit Flow (Attribution Graph Overview)

### **1. Early Phase — Entity Detection & Boundary Encoding**
Early layers construct the latent building blocks used for long-range tracking:

- [[Previous-Token Head\|Head-Types-Previous-Token-Head]] identifies span boundaries.  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] marks structured name-like patterns.  
- [[Reference-Resolution Head\|Head-Types-Reference-Resolution-Head]] begins grouping mentions.  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] writes early entity markers.  
- Crosscoders align identity-feature directions across layers.

*These features seed the entity representations that will be propagated through depth.*

---

### **2. Middle Phase — Identity Propagation & State Accumulation**
This is the core of the circuit: maintaining stable representations over long spans.

- [[Coreference Head\|Head-Types-Coreference-Head]] links new mentions to prior ones.  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] selects context relevant to active entities.  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] performs long-range jumps to prior defining mentions.  
- MLPs perform the bulk of entity memory and state tracking:
  - [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] stores and updates entity identities.  
  - [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] refines representations with new context.  
  - [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] attends to entity-relevant information.  
  - [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] links mentions across distant sentences.  
  - [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] maintains abstract entity states (roles, properties).

CLT-based attribution graphs show that middle layers contain the **majority of entity-state transformations**, where identity and attributes are sharpened, merged, or updated.

*identity-feature(entity) → identity-feature(entity)*  
*attribute-feature(new info) → integrated-entity-state*

---

### **3. Late Phase — Entity Selection, Copying & Output Integration**
Late layers determine which entity is relevant for the next-token distribution:

- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] copies or inserts the correct entity mention into the output.  
- [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]] suppresses distractor entities.  
- [[Representation-Compression MLP\|MLP-Types-Representation-Compression-MLP]] compresses multi-mention information into final actionable vectors.  
- [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] ensures stable generation and structural correctness.

CLTs reveal causal pathways like:

*entity-state(entity X) → amplified → routed into logits*  
*entity-state(entity Y) → suppressed → removed from logits*

---

## Components Involved

### Attention Heads
- [[Head-Types-Previous-Token-Head]] — span boundary detection  
- [[Head-Types-Local-Pattern-Head]] — structured-entity patterning  
- [[Head-Types-Reference-Resolution-Head]] — early entity grouping  
- [[Head-Types-Coreference-Head]] — link new mentions to earlier ones  
- [[Head-Types-Topic-Relevance-Head]] — selects relevant context  
- [[Head-Types-Global-Attention-Head]] — long-range retrieval of entity-defining info  
- [[Head-Types-Name-Mover-Head]] — entity insertion/copying

### MLP Blocks
MLPs supply the heavy lifting for entity memory:

- encode persistent identity vectors  
- integrate new attributes  
- maintain entity state across many layers  
- resolve competing or ambiguous entity representations  
- shape next-token logits using entity-relevant info

### Associated MLP Types

**Early (entity detection & encoding)**
- [[MLP-Types-Lexical-Feature-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]  
- [[MLP-Types-Boundary-Signal-MLP]]

**Middle (identity propagation & state tracking)**
- [[MLP-Types-Entity-Integration-MLP]]  
- [[MLP-Types-Semantic-Transformation-MLP]]  
- [[MLP-Types-Context-Selection-MLP]]  
- [[MLP-Types-Bridging-Inference-MLP]]  
- [[MLP-Types-Latent-Feature-MLP]]

**Late (entity selection & output)**
- [[MLP-Types-Relevance-Filtering-MLP]]  
- [[MLP-Types-Representation-Compression-MLP]]  
- [[MLP-Types-Response-Polishing-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]] (for attribution graph mapping)

---

## Associated Mechanisms
This circuit relies on:

- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Coreference]]  
- [[Mechanisms-Semantic-Disambiguation]]  
- [[Mechanisms-Sequential-Continuation]] (for entity lists)  
- [[Mechanisms-Factual-Recall]] (for attribute recall)

---

## Implementation Details

### Attention Signatures
- new mention → strong attention to earlier defining mentions  
- long-range jumps (Global Attention Heads)  
- selective suppression of irrelevant or stale mentions  
- topic-relevance maps centering around active entities

### Residual + MLP Flow
CLT-based analysis shows:

- identity vectors persist through many layers  
- attributes accumulate layer-by-layer  
- suppressions and amplifications shape the final active-entity set  
- late MLPs determine which entity affects the logits

### Multi-Layer Processing
Entity Tracking is a canonical example of *distributed long-range memory*.

See: [[Multi-Layer Processing]]

---

## Behavioral Examples

### Basic entity persistence  
*"Alice lives in Paris. Alice later moved to Berlin."*  
→ Alice’s identity persists across sentences.

### Attribute accumulation  
*"John is tall. John is also a musician."*  
→ John’s state accumulates attributes across depth.

### Multi-entity differentiation  
*"Tom met Bill. He greeted him warmly."*  
→ Maintains separate representations for Tom and Bill.

### Long-range linking  
*"The book was missing. Hours later, they found the book."*  
→ Tracks “the book” across long spans.

---

## Notes
- Strongly scale-dependent: larger models maintain more entities over longer contexts.  
- Foundational for QA, summarization, and narrative coherence.  
- RLHF and instruction tuning influence which entity types are prioritized.  
- Often overlaps with factual-recall circuits.

---

## Related Pages
- [[Circuits]]  
- [[Mechanisms-Entity-Tracking]]  
- [[Mechanisms-Coreference]]  
- [[Mechanisms-Semantic-Disambiguation]]  
- [[Head-Types-Coreference-Head]]  
- [[Depth-Model]]
