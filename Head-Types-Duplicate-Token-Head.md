## Canonical Name
**Duplicate-Token Head**  
(also: *repetition head*, *copy head*, *duplicate head*)

---

## Summary
A **Duplicate-Token Head** detects whether the current token has appeared earlier in the sequence and marks repeated occurrences for downstream mechanisms.  
It supports circuits that differentiate first mentions from later mentions and enables entity disambiguation, copy suppression, and IOI-style reasoning.  
Its defining characteristic is strong attention to earlier identical tokens without retrieving the following token.

---

## Functional Description
A Duplicate-Token Head identifies exact token matches across the context by scanning earlier positions and selecting those whose embeddings match the current token. Unlike an Induction Head, it does not retrieve the next token; instead, it writes a “duplicate detected” signal into the residual stream. This signal is used by later components to distinguish repeated entities, suppress incorrect candidates, and coordinate name-based reasoning.

Key operations include:
- **Exact-match detection**: finds earlier occurrences of the same token.  
- **Duplicate flagging**: writes a binary-style “seen before” indicator into the residual.  
- **Ambiguity signaling**: highlights repeated entities for disambiguation circuits.  
- **Pattern gating**: enables later heads to perform selective copy or suppression based on repetition.

These heads operate over short-to-medium ranges and serve as the structural midpoint between local pattern recognition and full induction behavior.

---

## Attention Pattern
Typical behavior:

- strong attention to earlier identical tokens in the sequence  
- weak or absent attention to semantically similar but non-identical tokens  
- no consistent attention to “next tokens” of matches (unlike induction heads)  
- crisp vertical stripes in attention maps indicating all earlier matches

This produces a distinctive “repetition highlighting” pattern rather than the A→A→B induction jump.

---

## Typical Depth Range
Duplicate-Token Heads are mainly found in:

- [[Depth Model/Middle]]

with supporting interactions from [[Depth Model/Early]] for lexical preprocessing.

---

## Behavioral Examples

### Example 1: Repeated name highlighting

**Input:**  
*Alice gave Bob a gift. Later, Alice smiled.*

**Behavior:**  
The second *Alice* attends strongly to the first *Alice*, marking it as a repeated entity.

**Effect:**  
Downstream IOI-related heads receive a clear signal that the current token is a duplicate.

---

### Example 2: Repeated key detection

**Input:**  
*A=B, C=D, A=E*

**Behavior:**  
The repeated *A* attends to the earlier *A* but does not retrieve *B* or *E*.

**Effect:**  
The model identifies the second *A* as a repeated key, enabling other heads to manage conflicts or suppress incorrect continuations.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Induction Mechanism\|Mechanisms-Induction]] | [[Previous-Token Head\|Head-Types-Previous-Token-Head]], [[Induction Head\|Head-Types-Induction-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Induction Circuit\|Circuits-Induction-Circuit]] |
| **Knowledge Retrieval** (SECONDARY) | [[IOI Mechanism\|Mechanisms-IOI]] | [[Name-Mover Head\|Head-Types-Name-Mover-Head]], [[S-Inhibition Head\|Head-Types-S-Inhibition-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[IOI Circuit\|Circuits-IOI-Circuit]] |

---

## Notes
- Crucial for IOI circuits, where duplicate-token signals guide name-mover and inhibition behavior.  
- Distinct from induction heads because they detect repetition but do not retrieve continuation tokens.  
- Often appear in clusters, reflecting multiple heads specializing in repetition detection at different distances.
