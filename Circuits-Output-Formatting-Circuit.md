# Output Formatting Circuit

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Output Formatting Circuit** is the multi-layer computation that enforces **structural correctness** in generated text.  
It governs formatting behaviors such as:

- JSON validity  
- list indentation  
- code block structure  
- markup/tag pairing  
- table/CSV alignment  
- template consistency  

This circuit determines **form**, not content.  
Circuit Tracing with **Cross-Layer Transcoders (CLTs)** shows a persistent “schema state vector” that is refined across depth and constrains allowed token classes.

---

## High-Level Flow (E → M → L)

### **1. Early Phase — Structure Cues**
Early layers detect structural tokens and formatting boundaries.

Heads:
- [[Previous-Token Head\|Head-Types-Previous-Token-Head]]  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]]  
- [[Skip-Trigram Head\|Head-Types-Skip-Trigram-Head]]

MLPs:
- [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]]  
- [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]]  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]

---

### **2. Middle Phase — Schema Abstraction**
Middle layers construct the abstract formatting schema.

Heads:
- [[Algorithmic-Continuation Head\|Head-Types-Algorithmic-Continuation-Head]]  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]]  
- [[Strategy Head\|Head-Types-Strategy-Head]]

MLPs:
- [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]]  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]  
- [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]]

Attribution graphs show:  
*local-format-cues → schema-state-vector → structural-token constraints*

---

### **3. Late Phase — Schema Enforcement**
Late layers enforce the precise structural rules.

Heads:
- [[Output-Schema Head\|Head-Types-Output-Schema-Head]]  
- [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]]  
- [[Name-Mover Head\|Head-Types-Name-Mover-Head]]

MLPs:
- [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]]  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]]  
- [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]]  
- [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]]  
- [[Cross-Layer Transcoder MLP\|MLP-Types-Cross-Layer-Transcoder]]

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
- [[Head-Types-Strategy-Head]]

### MLP Blocks
MLPs implement:
- latent schema representations  
- structural gating and token-category filtering  
- multi-line and multi-level consistency  
- schema-driven pattern completion  
- suppression of structurally invalid tokens

### Associated MLP Types

**Early / Middle**
- [[MLP-Types-Delimiter-Normalization-MLP]]  
- [[MLP-Types-Boundary-Signal-MLP]]  
- [[MLP-Types-Schema-Retrieval-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]

**Late**
- [[MLP-Types-Formatting-Structure-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Response-Polishing-MLP]]  
- [[MLP-Types-Relevance-Filtering-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]]

---

## Associated Mechanisms
- [[Mechanisms-Next-Token-Structuring]]  
- [[Mechanisms-Pattern-Completion]]  
- [[Mechanisms-Sequential-Continuation]]  
- [[Mechanisms-Schema-Retrieval]]  
- [[Mechanisms-Entity-Tracking]]

---

## Implementation Details

### Attention Signatures
- repeated attention to delimiters *(e.g., `{`, `}`, `"`, `<tag>`, `</tag>`, `-`)*  
- alignment signals for lists, tables, and code blocks  
- cross-line attention between schema anchors  

### Residual + MLP Flow
Residual streams maintain a continuous *schema-state vector*, while MLPs impose token-category constraints and shape multi-line formats.

### Multi-Layer Processing
This is one of the clearest **Late-layer structure enforcement** circuits.  
See: [[Multi-Layer Processing]].

---

## Behavioral Examples

*Given a partial structure such as `{ "name": "`, the circuit enforces closing quotes and braces to produce valid JSON.*

*Given `- apple` and `- banana`, the next token follows `- ` with matched indentation.*

*Given a line like `if (x > 0) {`, the model predicts indentation and a closing `}` later in the sequence.*

*Given CSV lines like `a,b,c` and `d,`, the circuit aligns commas and column structure.*

---

## Notes
- Strongly shaped by pretraining on structured data (code, markup, JSON).  
- Interacts with the Structural Alignment Circuit but focuses on *schema validity*, not semantic alignment.  
- Essential for reliable, machine-readable chat outputs.

---

## Related Pages
- [[Circuits]]  
- [[Circuits-Structural-Alignment-Circuit]]  
- [[Mechanisms-Next-Token-Structuring]]  
- [[Head-Types-Output-Schema-Head]]  
- [[Depth-Model]]
