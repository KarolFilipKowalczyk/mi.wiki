# Structural Alignment Circuit

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Structural Alignment Circuit** is the multi-layer computation that maintains **parallel or repeating structure** in multi-line or multi-step text.  
It ensures that when a pattern appears — bullet lists, indentation, tag pairs, enumerated steps, repeated templates — later lines follow the same structural form.

It is distinct from the Output Formatting Circuit:  
- **Structural Alignment** → enforces *pattern consistency*  
- **Output Formatting** → enforces *schema validity*

Together, these circuits produce stable formatting and parallel layout across generations.

---

## High-Level Flow (E → M → L)

### **1. Early Phase — Pattern Detection**
Early layers detect repeated or local structural cues.

Heads:
- [[Previous-Token Head\|Head-Types-Previous-Token-Head]]  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]]  
- [[Skip-Trigram Head\|Head-Types-Skip-Trigram-Head]]

These detect markers such as:
- dash-prefixed list items  
- repeated indentation levels  
- consistent punctuation or separators  
- repeated XML/HTML-like tags  

---

### **2. Middle Phase — Structural Abstraction & Alignment**
Middle layers infer the implicit structure and propagate alignment.

Heads:
- [[Algorithmic-Continuation Head\|Head-Types-Algorithmic-Continuation-Head]] continues structural sequences  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] maintains multi-line coherence  
- [[Strategy Head\|Head-Types-Strategy-Head]] handles row-level or step-level planning

MLPs:
- [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]] retrieves latent structural templates  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] constructs structural abstractions  
- [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]] processes delimiters used in patterns  
- [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] marks the start/end of structural blocks

Attribution graphs often show:  
*structural-cue → pattern-template → alignment constraint*

---

### **3. Late Phase — Structural Reinforcement & Output Shaping**
Late layers enforce consistent repetition of the inferred pattern.

Heads:
- [[Output-Schema Head\|Head-Types-Output-Schema-Head]] enforces strong alignment  
- [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] preserves indentation & parallelism  
- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] propagates structural tokens (keys, tags, markers)

MLPs:
- [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] enforces alignment across lines  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] stabilizes repeated structure  
- [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]] suppresses structure-breaking tokens

---

## Components Involved

### Attention Heads
- [[Head-Types-Previous-Token-Head]]  
- [[Head-Types-Local-Pattern-Head]]  
- [[Head-Types-Skip-Trigram-Head]]  
- [[Head-Types-Algorithmic-Continuation-Head]]  
- [[Head-Types-Reasoning-Oversight-Head]]  
- [[Head-Types-Output-Schema-Head]]  
- [[Head-Types-Format-Consistency-Head]]

### MLP Blocks
MLPs encode:
- latent pattern templates (step numbering, bullets, indentation depth)  
- structural state vectors tracking the ongoing pattern  
- consistency constraints for repeated lines  
- suppression of pattern-breaking or misaligned tokens

### Associated MLP Types

**Early / Middle**
- [[MLP-Types-Delimiter-Normalization-MLP]]  
- [[MLP-Types-Boundary-Signal-MLP]]  
- [[MLP-Types-Schema-Retrieval-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]

**Late**
- [[MLP-Types-Formatting-Structure-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Relevance-Filtering-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]]

---

## Associated Mechanisms
Structural Alignment is the circuit-level realization of:

- [[Mechanisms-Next-Token-Structuring]]  
- [[Mechanisms-Pattern-Completion]]  
- [[Mechanisms-Sequential-Continuation]]  
- [[Mechanisms-Schema-Retrieval]]  
- [[Mechanisms-Entity-Tracking]] (for entity-based repeated lists)

---

## Implementation Details

### Attention Signatures
Common signatures include:
- repeated attention onto structural markers *(“-”, `{`, `<tag>`, `"key"`)*  
- skip-pattern attention for list continuation  
- cross-line continuous alignment in multi-step reasoning  

### Residual + MLP Flow
Residual pathways carry persistent structural features forward.  
MLPs amplify pattern-consistent logits and suppress deviations from the inferred template.

### Multi-Layer Processing
Structural Alignment is a canonical example of **pattern propagation across depth**.  
See: [[Multi-Layer Processing]].

---

## Behavioral Examples

*Given lines “- item 1” and “- item 2”, the circuit predicts another properly aligned “- item 3”.*

*Given `<tag>value</tag>` followed by `<tag>`, the model closes the tag consistently.*

*Given an incomplete code block such as `if (x > 0) {`, the circuit aligns indentation and future braces.*

*Given reasoning steps like “First, …” and “Second, …”, the circuit continues with “Third, …” in matched form.*

---

## Notes
- Structural Alignment is one of the most universal formatting circuits across LLMs.  
- It interacts closely with the Output Formatting Circuit, but its focus is **pattern alignment**, not schema validity.  
- Plays a major role in template filling, code generation, structured reasoning, outlines, and step-by-step presentations.

---

## Related Pages
- [[Circuits]]  
- [[Circuits-Output-Formatting-Circuit]]  
- [[Mechanisms-Next-Token-Structuring]]  
- [[Depth-Model]]
