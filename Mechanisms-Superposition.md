## Summary
**Superposition** is a mechanism where multiple distinct features share the same dimensions in the residual stream, overlapping in ways that allow the model to represent far more information than the vector size would normally permit.  
Because features are stored in partially overlapping directions, the model relies on attention, MLP gating, and depth-dependent transformations to selectively retrieve or suppress specific components.  
Superposition enables high expressive capacity but introduces interference, requiring careful disambiguation through downstream processing.

---

## Functional Description
Superposition arises because transformers must store vastly more contextual, semantic, and structural information than the residual stream can hold linearly. Instead of giving each feature its own dimension, the model packs multiple features into shared subspaces. Later layers then extract relevant signals via selective attention, nonlinear MLP transformations, and routing-based gating.

Superposition enables:
- encoding many semantic features in limited residual-space  
- mixing thematic, syntactic, and relational cues without explicit separation  
- compressing long-context information  
- storing multiple candidate interpretations before disambiguation  
- enabling efficient reuse of representational space across layers  

It is cross-cutting because every mechanism—reasoning, safety, retrieval, formatting, persona—reads from and writes to overlapping feature directions.

---

## Implementation Signals

### Attention
- selectively retrieves features from superposed vectors  
- uses contextual cues to extract the intended meaning  
- suppresses interfering features when resolving ambiguity  

### MLPs
- perform nonlinear separation of overlapping directions  
- amplify desired features and diminish irrelevant ones  
- construct new composite directions that themselves become superposed  

### Depth
Superposition occurs at **all depths**, but its forms change:  
- Early layers: local lexical features are densely superposed  
- Middle layers: semantic roles, relations, and latent cues overlap  
- Late layers: safety, style, formatting, and routing signals compete for space  

See: [[Depth Model/Early]], [[Depth Model/Middle]], [[Depth Model/Late]].

---

## Evidence
Supported by:
- probing revealing many interpretable features share the same dimensional axes  
- ablations showing interference when features cannot be separated cleanly  
- activation patching restoring clean separation by forcing specific directions  
- studies demonstrating exponential feature-count growth relative to vector dimensionality  

Discussed further in:  
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Ambiguous wording resolved from superposed meaning

**Input:**  
*The bank was closed because of the storm.*

**Mechanism:**  
Early layers store both meanings of *bank* (financial vs. river edge) in superposed form; later layers use contextual cues (*closed*, *storm*) to decode the correct interpretation.

**Output:**  
*The model interprets “bank” as a financial institution.*

---

### Example 2: List structure + tone + content coexisting in residual space

**Input:**  
*Give three friendly tips for staying productive.*

**Mechanism:**  
List formatting, friendly tone, and productivity content all occupy overlapping feature directions; superposition allows them to coexist until late layers disentangle them for final generation.

**Output:**  
*1. Set small, achievable goals.  
2. Take short breaks to recharge.  
3. Keep your workspace organized and comfortable.*

---

## Connected

| Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------------------------|------------------------|-------------------|----------|
| [[Focus Head\|Head-Types-Focus-Head]], [[Router Head\|Head-Types-Router-Head]], [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]], [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Attention–MLP Composition Mechanism\|Mechanisms-Attention–MLP-Composition]], [[Layer Integration Mechanism\|Mechanisms-Layer-Integration]], [[Multi-Component Coupling Mechanism\|Mechanisms-Multi-Component-Coupling]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Safety Pipeline\|Circuits-Safety-Pipeline]] |

---

## Open Questions
- How do very large models avoid destructive interference in massively superposed spaces?  
- Can superposition be controlled or reduced to improve interpretability?  
- Are some dimensions more overloaded than others, and why?  
- How does the model choose when to pack features together versus separating them across depth?  
- Does excessive superposition contribute to hallucination or unstable reasoning?
