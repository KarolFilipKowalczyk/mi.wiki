## Summary
**Attention–MLP Composition** is a mechanism where attention selectively routes information and MLPs transform that information into new semantic features.  
It enables multi-stage computation by chaining routing and transformation steps across layers.  
This mechanism defines how transformers build complex reasoning, retrieval, and control pipelines through iterative attention→MLP interactions.

---

## Functional Description
Attention–MLP Composition coordinates two complementary operations: attention retrieves or highlights relevant contextual information, and MLPs apply nonlinear transformations that reshape or integrate that information. Each layer performs a small routing→transformation step, and across many layers these accumulate into multi-step algorithms, reasoning chains, and structured processing pipelines.

This mechanism enables:
- iterative information refinement through alternating routing and transformation  
- multi-hop reasoning via chained attention–MLP steps  
- context-dependent feature construction and reinterpretation  
- propagation of transformed features to deeper layers  
- coordinated retrieval → transformation → retrieval loops  

The mechanism operates continuously across the residual stream, where transformed features from each MLP become new substrates for later attention heads, forming depth-wide computational pipelines.

---

## Implementation Signals

### Attention
- selective focusing on context needed for the next transformation  
- retrieval of signals that MLPs later integrate into feature subspaces  
- dependence on earlier MLP outputs to guide routing choices

### MLPs
- transformation of attended features into higher-level semantic dimensions  
- nonlinear mixing of retrieved context with local token features  

### Depth
Attention–MLP Composition spans **all depths**, with early layers performing shallow routing and feature extraction, middle layers performing semantic integration, and late layers coordinating reasoning, formatting, and safety behavior.  
See: [[Depth Model/Early]], [[Depth Model/Middle]], [[Depth Model/Late]], [[Depth Model/Final]]

---

## Evidence
Well-established across models via:
- activation patching showing multi-step attention→MLP→attention computation  
- ablations breaking chained reasoning and multi-hop retrieval  
- sparse autoencoder decomposition revealing alternating retrieval and transformation features  
- circuit analyses showing layer-by-layer routing and transformation dependencies

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Multi-hop reasoning

**Input:**  
“If Alice is Bob’s sister and Bob is Carol’s father, who is Alice to Carol?”

**Mechanism:**  
Attention retrieves relational facts, and MLPs transform them into new intermediate roles for the next attention step.

**Output:**  
*Alice is Carol’s aunt.*

---

### Example 2: Narrative-state propagation

**Input:**  
“John grabbed his coat and walked outside. He shivered.”

**Mechanism:**  
Attention links “He” to “John,” and the MLP transforms the combined features into a narrative-state update used by later attention steps.

**Output:**  
*Coherence that “He” refers to John, maintaining consistent narrative state.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Cross-Cutting** (PRIMARY) | [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]], [[Focus Head\|Head-Types-Focus-Head]], [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] | [[Circuit Composition Mechanism\|Mechanisms-Circuit-Composition]], [[Depth-Spanning Coordination Mechanism\|Mechanisms-Depth-Spanning-Coordination]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]], [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Strategy Head\|Head-Types-Strategy-Head]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | [[Chain-of-Thought Circuit\|Circuits-Chain-of-Thought-Circuit]] |

---

## Notes
- Attention–MLP Composition is the fundamental computational primitive enabling depth-wise reasoning.  
- It explains how transformers implement multi-step algorithms despite being feed-forward.  
- Many layers perform extremely small but crucial routing→transformation steps.  
- Understanding this mechanism is essential for analyzing large circuits.
