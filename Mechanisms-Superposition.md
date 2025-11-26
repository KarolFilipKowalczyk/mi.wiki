# Superposition

**Note:** This page integrates the formerly separate "Representation Compression" mechanism. Representation compression is now described as the primary application and consequence of superposition—the method by which superposition enables efficient information storage.

---

## Summary
**Superposition** is a mechanism where multiple distinct features share the same dimensions in the residual stream, overlapping in ways that allow the model to represent far more information than the vector size would normally permit.  

Through superposition, the model condenses high-dimensional, information-rich context into smaller, denser latent vectors (**representation compression**) that can be efficiently carried across depth. This enables the model to preserve essential meaning, relations, or task cues despite limited residual-stream dimensionality.

Because features are stored in partially overlapping directions, the model relies on attention, MLP gating, and depth-dependent transformations to selectively retrieve or suppress specific components.  

Superposition enables high expressive capacity and efficient compression, but introduces interference, requiring careful disambiguation through downstream processing.

---

## Functional Description

### Superposition: Feature Packing
Superposition arises because transformers must store vastly more contextual, semantic, and structural information than the residual stream can hold linearly. Instead of giving each feature its own dimension, the model packs multiple features into shared subspaces. Later layers then extract relevant signals via selective attention, nonlinear MLP transformations, and routing-based gating.

### Representation Compression: Information Condensation
As a direct consequence of superposition, the model performs **representation compression**—reducing the complexity of raw textual and relational information into compact, abstract feature bundles. Early layers begin compressing lexical and structural signals; middle layers compress semantic roles, topics, and relational cues; late layers compress stylistic, formatting, and safety signals. Compression ensures that the model can maintain multiple simultaneous constraints—meaning, style, safety, task mode—without exceeding representational capacity.

### Unified Mechanism
Superposition and representation compression are two perspectives on the same underlying mechanism:
- **Superposition** describes *how* features are stored (overlapping in shared dimensions)
- **Representation compression** describes *what* this achieves (condensing information into dense, transportable representations)

Together, they enable:
- encoding many semantic features in limited residual-space  
- mixing thematic, syntactic, and relational cues without explicit separation  
- compressing long-context information  
- storing multiple candidate interpretations before disambiguation  
- enabling efficient reuse of representational space across layers  
- retaining essential meaning while discarding irrelevant detail  
- handling long or noisy inputs by distilling contextual signals  
- increasing representational density to support complex reasoning  
- preserving task-critical vectors across many layers  
- improving efficiency of routing, reasoning, and formatting subsystems  

This mechanism is cross-cutting because every mechanism—reasoning, safety, retrieval, formatting, persona—reads from and writes to overlapping feature directions and depends on compressed, transportable representations.

---

## Implementation Signals

### Attention
- selectively retrieves features from superposed vectors  
- uses contextual cues to extract the intended meaning  
- suppresses interfering features when resolving ambiguity  
- prioritizes salient tokens whose features should survive compression  
- suppresses low-value or distracting spans  
- retrieves earlier compressed signals to refine or reinforce them  

### MLPs
- perform nonlinear separation of overlapping directions  
- amplify desired features and diminish irrelevant ones  
- construct new composite directions that themselves become superposed  
- perform nonlinear dimensionality reduction  
- combine multiple features into unified, compact latent vectors  
- discard surface-level noise while preserving abstract meaning  

### Depth
Superposition and compression occur at **all depths**, but their forms change:  

**Early layers:**
- local lexical features are densely superposed  
- syntactic and lexical compression begins  

**Middle layers:**
- semantic roles, relations, and latent cues overlap  
- semantic and relational compression intensifies  

**Late layers:**
- safety, style, formatting, and routing signals compete for space  
- task-mode, safety, and style compression dominate  

See: [[Depth Model/Early|Depth-Model-Early]], [[Depth Model/Middle|Depth-Model-Middle]], [[Depth Model/Late|Depth-Model-Late]].

---

## Evidence
Supported by:
- probing revealing many interpretable features share the same dimensional axes  
- ablations showing interference when features cannot be separated cleanly  
- activation patching restoring clean separation by forcing specific directions  
- studies demonstrating exponential feature-count growth relative to vector dimensionality  
- probing studies showing semantically rich information emerging in surprisingly low-dimensional subspaces  
- ablations causing loss of compressed role or topic cues  
- activation patching restoring compressed features when disrupted  
- analyses showing information "funnels" where dimensionality decreases across depth transitions  

Discussed further in:  
- [[Multi-Layer Processing|Multi-Layer-Processing]]

---

## Behavioral Examples

### Example 1: Ambiguous wording resolved from superposed meaning

**Input:**  
*The bank was closed because of the storm.*

**Mechanism:**  
Early layers store both meanings of *bank* (financial vs. river edge) in superposed form; later layers use contextual cues (*closed*, *storm*) to decode the correct interpretation.

**Output:**  
*The model interprets "bank" as a financial institution.*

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

### Example 3: Compressing narrative context

**Input:**  
*Maria traveled to Rome last summer to study architecture, but she also spent time exploring local cafés and meeting new friends.*

**Mechanism:**  
The model compresses the detailed narrative into a smaller set of core semantic features such as *travel*, *Rome*, *architecture*, and *social activity* through superposition. Multiple concepts overlap in shared dimensions while retaining their essential character.

**Output:**  
*The model retains only the key concepts—her trip, the city, and her main activities—while discarding fine narrative details.*

---

### Example 4: Compressing task intent + constraints

**Input:**  
*Explain the process clearly, in two sentences, and keep it friendly.*

**Mechanism:**  
The model merges constraints—clarity, brevity, friendliness—into a compact task-mode vector that downstream layers can apply consistently. These multiple constraints are superposed in shared feature space.

**Output:**  
*The explanation balances clarity, conciseness, and friendliness throughout the final response.*

---

## Connected

| Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------------------------|------------------------|-------------------|----------|
| [[Focus Head\|Head-Types-Focus-Head]], [[Router Head\|Head-Types-Router-Head]], [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]], [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]], [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]], [[Superposition-Support MLP\|MLP-Types-Superposition-Support-MLP]] | [[Attention–MLP Composition Mechanism\|Mechanisms-Attention#U2010MLP-Composition]], [[Layer Integration Mechanism\|Mechanisms-Layer-Integration]], [[Multi-Component Coupling Mechanism\|Mechanisms-Multi-Component-Coupling]], [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Safety Pipeline\|Circuits-Safety-Pipeline]] |

---

## Open Questions

**On Superposition:**
- How do very large models avoid destructive interference in massively superposed spaces?  
- Can superposition be controlled or reduced to improve interpretability?  
- Are some dimensions more overloaded than others, and why?  
- How does the model choose when to pack features together versus separating them across depth?  
- Does excessive superposition contribute to hallucination or unstable reasoning?  

**On Compression:**
- How much information is lost versus preserved during compression at different depths?  
- Are some compressed representations recoverable, and can others be lost permanently?  
- How does compression interact with superposition and sparse activation patterns?  
- Could explicit compression controls improve interpretability or long-context robustness?  

**Unified Questions:**
- What is the optimal trade-off between compression efficiency and interference reduction?
- How does the superposition/compression mechanism scale with model size and context length?
- Can we measure "compression ratios" at different depths and for different feature types?

---

## Historical Note
This page previously existed as two separate mechanisms: "Superposition" (feature packing in shared dimensions) and "Representation Compression" (condensing information into dense representations). They have been merged as they describe the same underlying phenomenon from complementary perspectives—superposition is the storage method, compression is the functional consequence.
