## Summary
**Representation Compression** is a mechanism where the model condenses high-dimensional, information-rich context into smaller, denser latent vectors that can be efficiently carried across depth.  
It enables the model to preserve essential meaning, relations, or task cues despite limited residual-stream dimensionality.  
This mechanism is crucial for long-context reasoning, superposition management, and the retention of key semantic features across layers.

---

## Functional Description
Representation Compression reduces the complexity of raw textual and relational information into compact, abstract feature bundles. Early layers begin compressing lexical and structural signals; middle layers compress semantic roles, topics, and relational cues; late layers compress stylistic, formatting, and safety signals. Compression ensures that the model can maintain multiple simultaneous constraints—meaning, style, safety, task mode—without exceeding representational capacity.

Representation Compression enables:
- retaining essential meaning while discarding irrelevant detail  
- handling long or noisy inputs by distilling contextual signals  
- increasing representational density to support superposition  
- preserving task-critical vectors across many layers  
- improving efficiency of routing, reasoning, and formatting subsystems  

It is deeply cross-cutting because every mechanism depends on compressed, transportable representations.

---

## Implementation Signals

### Attention
- prioritizes salient tokens whose features should survive compression  
- suppresses low-value or distracting spans  
- retrieves earlier compressed signals to refine or reinforce them  

### MLPs
- perform nonlinear dimensionality reduction  
- combine multiple features into unified, compact latent vectors  
- discard surface-level noise while preserving abstract meaning  

### Depth
Compression appears at all depths with evolving character:  
- Early: syntactic and lexical compression  
- Middle: semantic and relational compression  
- Late: task-mode, safety, and style compression  
See: [[Depth Model/Early]], [[Depth Model/Middle]], [[Depth Model/Late]].

---

## Evidence
Supported by:
- probing studies showing semantically rich information emerging in surprisingly low-dimensional subspaces  
- ablations causing loss of compressed role or topic cues  
- activation patching restoring compressed features when disrupted  
- analyses showing information “funnels” where dimensionality decreases across depth transitions  

Discussed in:  
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Compressing narrative context

**Input:**  
*Maria traveled to Rome last summer to study architecture, but she also spent time exploring local cafés and meeting new friends.*

**Mechanism:**  
The model compresses the detailed narrative into a smaller set of core semantic features such as *travel*, *Rome*, *architecture*, and *social activity*.

**Output:**  
*The model retains only the key concepts—her trip, the city, and her main activities—while discarding fine narrative details.*

---

### Example 2: Compressing task intent + constraints

**Input:**  
*Explain the process clearly, in two sentences, and keep it friendly.*

**Mechanism:**  
The model merges constraints—clarity, brevity, friendliness—into a compact task-mode vector that downstream layers can apply consistently.

**Output:**  
*The explanation balances clarity, conciseness, and friendliness throughout the final response.*

---

## Connected

| Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------------------------|------------------------|-------------------|----------|
| [[Focus Head\|Head-Types-Focus-Head]], [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]], [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]], [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Superposition Mechanism\|Mechanisms-Superposition]], [[Layer Integration Mechanism\|Mechanisms-Layer-Integration]], [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Reasoning Circuit\|Circuits-Reasoning-Circuit]], [[Safety Pipeline\|Circuits-Safety-Pipeline]] |

---

## Open Questions
- How much information is lost versus preserved during compression at different depths?  
- Are some compressed representations recoverable, and can others be lost permanently?  
- How does compression interact with superposition and sparse activation patterns?  
- Could explicit compression controls improve interpretability or long-context robustness?  
