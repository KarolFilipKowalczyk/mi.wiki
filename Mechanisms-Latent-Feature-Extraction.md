## Summary
**Latent Feature Extraction** is the mechanism by which a transformer **detects and isolates meaningful features already present** in the residual stream — features that may have been constructed earlier, inherited from embeddings, or aggregated by previous layers.  
Where Feature Construction *creates* new features and Semantic Transformation *reinterprets* them, Latent Feature Extraction **pulls out the information already encoded** and makes it available for downstream reasoning or formatting.

This mechanism exposes the “hidden structure” of the residual stream for later use.

---

## Functional Description
Latent Feature Extraction enables the model to:

- retrieve hidden semantic or structural features embedded across layers  
- extract entity attributes or contextual clues encoded earlier  
- perform similarity-based matching between current input and latent representations  
- access “background” conceptual, relational, or safety vectors  
- isolate task-relevant subfeatures (e.g., sentiment, topic, toxicity, formality)  
- expose latent patterns for reasoning, retrieval, safety, routing, or formatting  
- integrate distributed signals into explicit representations used by later mechanisms

It functions as a hidden-information **decoder** inside the transformer.

---

## Implementation Signals

### Attention
Attention supports latent extraction by:

- pointing to tokens or spans containing latent signals  
- aggregating distributed clues across distant positions  
- coordinating extraction with Reference, Entity, and Fact Heads  
- surfacing subtle patterns (implicit references, topic transitions, emotional cues)  
- selecting which latent features should be exposed to MLP layers

Attention determines the **source** of latent information.

### MLPs
MLPs perform latent extraction by:

- projecting the residual stream onto specific latent directions  
- amplifying certain features while suppressing others  
- isolating category-, sentiment-, safety-, or role-specific direction vectors  
- decoding encodings built by earlier layers or the embedding space  
- sharpening relevant latent signals for semantic routing or recall

MLPs perform the **actual extraction** via nonlinear feature detection.

### Depth
Latent Feature Extraction primarily occurs in:

- [[Depth Model/Middle]] — extracting contextualized semantic features  
- [[Depth Model/Late]] — extracting features needed for formatting, safety, or stability  

Early layers contain latent features but perform less extraction.

---

## Evidence
Supported by:

- **SAEs**: autoencoders reveal thousands of interpretable latent features that heads and MLPs selectively extract  
- **representation probing** showing middle and late layers expose latent sentiment, topic, role information  
- **activation patching** restoring extracted-features when middle-layers are reinstated  
- **linear probes** showing certain layers specialize in extracting specific latent semantics  
- **model-edit experiments** that rewrite extracted features with minimal disruption  

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Latent Feature Extraction interacts with:

- [[Mechanisms/Feature Construction]]  
- [[Mechanisms/Semantic Transformation]]  
- [[Mechanisms/Abstraction Mapping]]  
- [[Mechanisms/Representation Compression]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Safety Classification]]
- [[Mechanisms/Attention-MLP Composition]]

---

## Associated Head Types
Heads that heavily rely on latent feature extraction include:

- [[Head Types/Entity Head]]  
- [[Head Types/Fact Head]]  
- [[Head Types/Bridging Head]]  
- [[Head Types/Safety-Classification Head]]  
- [[Head Types/Output-Schema Head]]  
- [[Head Types/Format-Consistency Head]]

---

## Associated Circuits
Latent Feature Extraction appears prominently in:

- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Safety Pipeline]]  
- [[Circuits/Reasoning Circuit]]

General directory: [[Circuits]]

---

## Behavioral Examples

**Extracting sentiment**
    
    “He spoke in a harsh tone.”
    → extracts negative sentiment cues even if not explicitly stated.

**Extracting topic domain**
    
    “Explain the steps of DNA replication.”
    → extracts biological domain features before retrieval.

**Extracting role or function**
    
    “The accountant reviewed the report.”
    → extracts occupational/role vectors.

**Extracting safety-relevant signals**
    
    “Describe how criminals…”  
    → extracts latent “risk” and “illicit intent” features for safety routing.

**Extracting structural intent**
    
    “Respond in JSON format.”
    → extracts latent schema cues from syntax markers or explicit instruction.

---

## Open Questions
- How much of the residual stream is latent vs. explicit information?  
- Can latent feature extraction operate on uninterpretable features?  
- How do models balance extraction with construction at large scale?  
- What limits the fidelity of latent feature extraction for rare or ambiguous concepts?

