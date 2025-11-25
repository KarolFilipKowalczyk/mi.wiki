## Summary
**Multi-Step Inference** is a mechanism where the model performs sequential intermediate computations to derive conclusions that cannot be reached in a single step.  
It enables logical chains, multi-hop reasoning, mathematical transformations, causal inference, and any task requiring layered deductions.  
This mechanism defines how transformers carry out implicit multi-stage computation even without explicit chain-of-thought generation.

---

## Functional Description
Multi-Step Inference combines information across multiple layers, using intermediate representations as stepping stones toward a final conclusion. Instead of relying on direct associations, the mechanism builds partial inferences layer by layer, connecting earlier premises to later conclusions through coordinated transformations of the residual stream.

Multi-Step Inference enables:
- combining multiple premises into a derived conclusion  
- performing logical or mathematical transformations step by step  
- connecting intermediate results across depth  
- inferring latent relations that span long context distances  
- updating provisional hypotheses as more information is processed  

It operates through depth-spanning attention–MLP sequences: attention retrieves supporting evidence, MLPs transform and integrate it, and subsequent layers iteratively refine the intermediate inference state.

---

## Implementation Signals

### Attention
- linking separate premises or conditionally relevant facts  
- attending to intermediate cues that guide later inference  
- multi-hop retrieval patterns across distant context regions  

### MLPs
- nonlinear combination of multiple retrieved signals  
- construction of intermediate latent features representing partial conclusions  

### Depth
Multi-Step Inference primarily occurs in **Middle → Late** layers, where multi-stage computation and abstract relational processing dominate.  
See: [[Depth Model/Middle]], [[Depth Model/Late]]

---

## Evidence
Documented across models via:
- activation patching revealing depth-localized intermediate inference steps  
- ablations disrupting multi-hop logical and mathematical reasoning  
- probes identifying latent “intermediate conclusion” features  
- circuit analyses showing multi-layer retrieval → transformation → retrieval chains

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Logical linking

**Input:**  
*Alice is older than Bob. Bob is older than Carol. Who is the oldest?*

**Mechanism:**  
The model constructs intermediate comparisons (Alice > Bob, Bob > Carol) and composes them to infer the global ordering.

**Output:**  
*Alice*

---

### Example 2: Evidence combination

**Input:**  
*The door was locked, the key is missing, and only Dana had access to the key. Who likely opened the door?*

**Mechanism:**  
The model aggregates multiple clues across the sequence to form an integrated inference about responsibility.

**Output:**  
*Dana*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Strategy Head\|Head-Types-Strategy-Head]], [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]], [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] | [[Logical Inference Mechanism\|Mechanisms-Logical-Inference]], [[Counterfactual Reasoning Mechanism\|Mechanisms-Counterfactual-Reasoning]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |
| **Stylistic & Persona** (SECONDARY) | [[Explanation Head\|Head-Types-Explanation-Head]] | [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | [[Chain-of-Thought Circuit\|Circuits-Chain-of-Thought-Circuit]] |

---

## Open Questions
- How many inference steps can models of different sizes reliably perform?  
- How explicit are intermediate inference states in the residual stream?  
- How does alignment influence reasoning quality versus explanation quality?  
- How does depth scaling affect layer specialization for multi-step reasoning?
