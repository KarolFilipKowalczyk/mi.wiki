## Summary
**Logical Inference** is a mechanism where the model applies learned logical relationships to derive new conclusions from given premises.  
It enables implication chaining, conditional evaluation, rule-based reasoning, and consistency maintenance across logical structures.  
This mechanism supports both internal reasoning and externally visible inference behavior, forming a core part of deeper multi-step reasoning circuits.

---

## Functional Description
Logical Inference performs structured combination and transformation of premises, allowing the model to derive consequences not explicitly stated in the input. It evaluates relationships such as implication, categorization, set membership, or conditionals, and uses them to update latent inference states layer by layer.

Logical Inference enables:
- combining premises to derive new conclusions  
- evaluating implications and conditional structures  
- applying logical operators such as AND, OR, NOT, XOR  
- resolving rule-based inferences such as universal statements  
- maintaining consistency across multi-premise logical contexts  

It operates through coordinated attention retrieval of relevant premises and MLP transformations that encode the resulting logical consequence, allowing deeper layers to refine the inference.

---

## Implementation Signals

### Attention
- linking conditionals to their antecedents and consequents  
- retrieving relevant premises across separated spans  
- selective attention to logical connectors and structural cues  

### MLPs
- constructing latent representations of derived logical states  
- combining multiple retrieved signals into coherent conclusions  

### Depth
Logical Inference primarily occurs in **Middle → Late** layers, where structured reasoning processes are represented and refined.  
See: [[Depth Model/Middle]], [[Depth Model/Late]]

---

## Evidence
Documented across models via:
- ablations disrupting multi-premise logical reasoning  
- activation patching restoring implication-chain behavior  
- probing experiments detecting logical-operator subspaces  
- circuit analyses revealing inference-specific attention patterns

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Conditional evaluation

**Input:**  
*If the switch is on, the light will turn on. The switch is on.*

**Mechanism:**  
The mechanism connects the conditional rule to its satisfied antecedent and derives the implied consequence.

**Output:**  
*The light will turn on.*

---

### Example 2: Rule-based logic

**Input:**  
*All mammals are warm-blooded. A whale is a mammal.*

**Mechanism:**  
The mechanism applies the universal rule to the specific case to derive the logically consistent conclusion.

**Output:**  
*A whale is warm-blooded.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Strategy Head\|Head-Types-Strategy-Head]], [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]], [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]], [[Counterfactual Reasoning Mechanism\|Mechanisms-Counterfactual-Reasoning]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |
| **Structural & Boundary** (SECONDARY) | [[Relative-Position Head\|Head-Types-Relative-Position-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |

---

## Open Questions
- How explicitly are logical operators represented in the residual stream?  
- To what extent is logical reasoning symbolic versus pattern-based?  
- How does logical inference scale with depth and model size?  
- How does alignment influence the balance between correct reasoning and safe reasoning?
