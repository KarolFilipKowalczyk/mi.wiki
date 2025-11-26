# Head-Types-Previous-Token-Head.md

## Canonical Name
**Previous-Token Head**  
(also: *shift head*, *offset head*, *copy head*)

---

## Summary
A **Previous-Token Head** copies information from token *t* to position *t + 1* by attending strongly to the immediately preceding token.  
This enables induction circuits by giving later heads access to “what came before” without backward attention.  
Its defining characteristic is a sharp diagonal attention pattern that shifts representations forward across the sequence.

---

## Functional Description
A Previous-Token Head performs token-level forwarding by attending almost exclusively to the immediately preceding position. It writes a transformed but information-preserving version of token *t* into the residual stream at *t + 1*, ensuring that downstream heads can operate on context that has been aligned one step forward.

Key operations include:
- **Forward-shift copying**: transfers representational features from token *t* to *t + 1*.  
- **Sequence-alignment support**: prepares structure for induction by aligning repeated tokens.  
- **Context bridging**: maintains continuity between adjacent positions.  
- **Boundary sensitivity**: adapts attention strength near delimiters and sentence boundaries.

The head uses extremely local attention, forming the earliest stage of the Induction Circuit and supplying prerequisites for [[Induction Head|Head-Types-Induction-Head]] and [[Duplicate-Token Head|Head-Types-Duplicate-Token-Head]].

---

## Attention Pattern
Typical behavior:

- strong attention from position *i* to position *i – 1*  
- minimal or zero attention to distant tokens  
- suppressed attention to padding or boundary tokens  
- clear diagonal backward-looking stripe across the attention map

This diagonal shift pattern is the primary diagnostic signature.

---

## Typical Depth Range
Previous-Token Heads are mainly found in:

- [[Depth Model/Early]]

with small contributions into [[Depth Model/Middle]] for larger models where induction setup spans more layers.

---

## Behavioral Examples

### Example 1: Sequential forwarding

**Input:**  
*The cat sat on the mat.*

**Behavior:**  
The head attends from each token to the immediately preceding one, copying its representation forward.

**Effect:**  
Induction heads receive a shifted sequence that enables pattern-matching behavior.

---

### Example 2: Induction setup in repeated patterns

**Input:**  
*Alice laughed. Alice*

**Behavior:**  
The second *Alice* receives the forwarded representation of the first *Alice* from the previous-token shift.

**Effect:**  
Induction heads can identify the A→A structure and retrieve what followed the earlier occurrence.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Induction Mechanism\|Mechanisms-Induction]] | [[Induction Head\|Head-Types-Induction-Head]], [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Induction Circuit\|Circuits-Induction-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Local Pattern Head\|Head-Types-Local-Pattern-Head]] | [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |

---

## Notes
- Universally present in transformer models that exhibit induction behavior.  
- Ablation severely breaks induction mechanisms and few-shot pattern recall.  
- One of the clearest and most interpretable head types due to its simple local attention structure.
