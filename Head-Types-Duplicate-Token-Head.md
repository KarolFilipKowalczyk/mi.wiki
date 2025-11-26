## Canonical Name
**Duplicate-Token Head**  
(also: *repetition head*, *copy head*, *duplicate head*)

---

## Summary
A **Duplicate-Token Head** detects whether the current token has appeared earlier in the sequence and marks these repeated occurrences.  
It enables mechanisms that differentiate first mentions from later mentions, supporting repetition-sensitive reasoning and structural alignment.  
Its defining characteristic is strong attention to earlier identical tokens without retrieving their following context.

---

## Functional Description
A Duplicate-Token Head identifies exact token matches across previous positions and writes a “duplicate detected” signal into the residual stream. This distinguishes repeated mentions from first occurrences and provides essential cues for later heads that perform disambiguation, copy suppression, or sequence alignment. Unlike an Induction Head, it does not retrieve the next token after the match; it performs detection only.

Key operations include:
- **Exact-match detection**: identifies earlier instances of the same token.  
- **Duplicate flagging**: injects a binary-style repetition marker into the residual stream.  
- **Ambiguity signaling**: highlights repeated entities for downstream contextual resolution.  
- **Pattern gating**: conditions later mechanisms on whether a token is new or repeated.

These heads rely on short-to-medium attention ranges and frequently co-occur with induction-related structures.

---

## Attention Pattern
Typical behavior:

- strong attention to all earlier identical tokens  
- weak attention to non-identical or merely similar tokens  
- no consistent attention to next-token positions  
- crisp vertical stripes in the attention map indicating repeated-token matching

This pattern highlights repetition rather than retrieval.

---

## Typical Depth Range
Duplicate-Token Heads are mainly found in:

- [[Depth Model/Middle]]

with preparatory signals from [[Depth Model/Early]] lexical heads.

---

## Behavioral Examples

### Example 1: Repeated name highlighting

**Input:**  
*Alice gave Bob a gift. Later, Alice smiled.*

**Behavior:**  
The second *Alice* attends to the first *Alice*, marking it as a repeated entity.

**Effect:**  
Downstream heads receive a clear repetition cue that distinguishes new from known entities.

---

### Example 2: Repeated key detection

**Input:**  
*A=B, C=D, A=E*

**Behavior:**  
The repeated *A* attends to the earlier *A* but does not retrieve the associated value.

**Effect:**  
The model identifies the second *A* as a duplicate key, enabling downstream components to manage potential conflicts.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Induction Mechanism\|Mechanisms-Induction]] | [[Previous-Token Head\|Head-Types-Previous-Token-Head]], [[Induction Head\|Head-Types-Induction-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Induction Circuit\|Circuits-Induction-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Local Pattern Head\|Head-Types-Local-Pattern-Head]] | [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |

---

## Notes
- Distinct from induction heads because it detects repetition but does not retrieve continuation tokens.  
- Essential for identifying repeated entities, names, and keys within sequence structures.  
- Often appears in small clusters providing repetition signals at multiple context distances.
