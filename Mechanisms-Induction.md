## Summary
**Induction** is a mechanism where the model detects a repeated pattern of the form A B … A and predicts B after the second A.  
It enables in-context learning, pattern reuse, and continuation of structured associations provided earlier in the prompt.  
This mechanism is a core driver of few-shot behavior and emerges reliably across transformer architectures.

---

## Functional Description
Induction identifies when a token or short sequence reappears and retrieves what followed the earlier occurrence to guide the next prediction. It performs a pattern-matching transformation that links the second A to the first A and uses the stored context to infer B, enabling one-shot and few-shot learning within a single prompt.

Induction enables:
- continuation of structured A→B associations  
- reuse of earlier examples for in-context learning  
- consistent key–value pattern retrieval  
- template-like completion in repeated structures  
- bridging between multiple repeated elements in longer prompts  

It operates through coordination between attention heads that perform A→A matching and MLPs that reinforce the retrieved B signal and stabilize continuation across layers.

---

## Implementation Signals

### Attention
- strong attention from the second A to the first A  
- secondary attention to the token immediately following the first A  
- diagonal “jump” attention pattern connecting repeated tokens  

### MLPs
- amplification of repeated-token match features  
- strengthening of B’s representation during retrieval  

### Depth
Induction primarily occurs in **Middle** layers, with Early layers preparing shifted representations and Late layers refining retrieval signals.  
See: [[Depth Model/Middle]]

---

## Evidence
Well-established across models via:
- ablations eliminating A→B continuation accuracy  
- activation patching restoring A→A links and fixing performance  
- sparse autoencoder features encoding repeated-token match signals  
- cross-model reproducibility of the same head patterns

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Name–attribute continuation

**Input:**  
*John likes apples. Mary likes oranges. John likes*

**Mechanism:**  
The mechanism detects the new “John” matches the earlier “John” and retrieves the token following the first one.

**Output:**  
*apples*

---

### Example 2: Key–value pattern retrieval

**Input:**  
*A=B, C=D, A=*

**Mechanism:**  
The mechanism matches the second “A” to the first and retrieves the associated value from the earlier occurrence.

**Output:**  
*B*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Induction Head\|Head-Types-Induction-Head]], [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]], [[Previous-Token Head\|Head-Types-Previous-Token-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]], [[Sequential Continuation Mechanism\|Mechanisms-Sequential-Continuation]] | [[Induction Circuit\|Circuits-Induction-Circuit]], [[IOI-Circuit\|Circuits-IOI-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Coreference Head\|Head-Types-Coreference-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |

---

## Open Questions
- How early in training induction emerges and what triggers phase transitions  
- When and why semantic retrieval overrides induction signals  
- How induction scales to longer contexts with multiple repeated patterns  
- Whether induction can generalize beyond literal token identity
