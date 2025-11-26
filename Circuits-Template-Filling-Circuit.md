# Template-Filling Circuit

_Last Verified: 2025-11 • Status: Characterized_

## Summary
The **Template-Filling Circuit** is the multi-layer computation that recognizes a **structured template** (JSON object, form, code skeleton, sentence frame, or prompt pattern) and fills in the missing slots with appropriate content.  
It powers schema-based QA, JSON completion, code scaffolds, form completion, and structured prompting.

The circuit combines template detection, slot identification, contextual retrieval, and schema enforcement.

---

## High-Level Flow (E → M → L)

### **1. Early Phase — Template Detection**
Early layers recognize the presence of a template or structured pattern.

Heads:
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] detect delimiters, quotes, braces, tags  
- [[Previous-Token Head\|Head-Types-Previous-Token-Head]] identify adjacency patterns and slot boundaries  
- [[Instruction Head\|Head-Types-Instruction-Head]] detect cues like *“Fill in…”*, *“Complete the JSON…”*  
- [[Mode-Switch Head\|Head-Types-Task-Mode-Head]] activate template-filling behavior

MLPs:
- [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]] process template keywords  
- [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]] stabilize structural tokens  
- [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] mark template boundaries  
- [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] detect the filling task

---

### **2. Middle Phase — Slot Identification & Schema Activation**
Middle layers infer the template’s structure and assign content to each slot.

Heads:
- [[Router Head\|Head-Types-Router-Head]] route computation to relevant slot regions  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] identify content relevant to slot types  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] retrieve supporting information from distant context  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] enforce slot-to-slot consistency

MLPs:
- [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]] activate latent template schemas  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] build slot-type feature vectors  
- [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] select appropriate content for each slot  
- [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] coordinate multi-slot processing  
- [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] adapt retrieved content to slot constraints

This phase computes a **template-state vector** that guides all later formatting.

---

### **3. Late Phase — Content Insertion & Structural Enforcement**
Late layers realize the filled template.

Heads:
- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] and related insertion heads place slot content  
- [[Output-Schema Head\|Head-Types-Output-Schema-Head]] enforce schema correctness  
- [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] ensure alignment (indentation, quoting, pairing)

MLPs:
- [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] enforce structural validity  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] stabilize slot output  
- [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] refine formatting and readability  
- [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]] suppress off-schema or invalid values

Final layers guarantee syntactically valid, schema-consistent output.

---

## Components Involved

### Attention Heads
- [[Head-Types-Previous-Token-Head]]  
- [[Head-Types-Local-Pattern-Head]]  
- [[Head-Types-Instruction-Head]]  
- [[Head-Types-Task-Mode-Head]]  
- [[Head-Types-Router-Head]]  
- [[Head-Types-Topic-Relevance-Head]]  
- [[Head-Types-Global-Attention-Head]]  
- [[Head-Types-Output-Schema-Head]]  
- [[Head-Types-Format-Consistency-Head]]  
- [[Head-Types-Name-Mover-Head]]

### MLP Blocks
MLPs implement:
- latent template-schema representations  
- slot-type constraints (e.g., numeric, identifier, string)  
- retrieval of missing content  
- suppression of invalid or off-schema tokens  
- coordination across multiple dependent slots

### Associated MLP Types

**Early**
- [[MLP-Types-Lexical-Feature-MLP]]  
- [[MLP-Types-Delimiter-Normalization-MLP]]  
- [[MLP-Types-Boundary-Signal-MLP]]  
- [[MLP-Types-Instruction-Cue-MLP]]

**Middle**
- [[MLP-Types-Schema-Retrieval-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]  
- [[MLP-Types-Context-Selection-MLP]]  
- [[MLP-Types-Routing-Control-MLP]]  
- [[MLP-Types-Semantic-Transformation-MLP]]

**Late**
- [[MLP-Types-Formatting-Structure-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Response-Polishing-MLP]]  
- [[MLP-Types-Relevance-Filtering-MLP]]

---

## Associated Mechanisms
Template-Filling draws upon:

- [[Mechanisms-Schema-Retrieval]]  
- [[Mechanisms-Next-Token-Structuring]]  
- [[Mechanisms-Factual-Recall]]  
- [[Mechanisms-Pattern-Completion]]  
- [[Mechanisms-Semantic-Routing]]  
- [[Mechanisms-Entity-Tracking]] (for entity-filled templates)

---

## Implementation Details

### Attention Signatures
- repeated attention to template keys *(“name”, “age”, “function”, tags)*  
- strong attention to structural delimiters (colon, equals, braces)  
- long-range references to retrieve slot content  
- suppression of irrelevant context when completing a schema

### Residual + MLP Flow
- residual stream tracks active template/slot state  
- MLPs enforce proper token class and structure  
- late residual pathways integrate filled values into the schema

### Multi-Layer Processing
Template-Filling is a classic example of **layered slot-filling**:  
early detection → mid-layer schema activation → late enforcement.  
See: [[Multi-Layer Processing]].

---

## Behavioral Examples

*JSON completion:*  
*{ "name": "Alice", "age":* → fills with a compatible value.

*Key–value form:*  
*Name: John  
Occupation:* → fills with context-appropriate occupation.

*Code skeleton:*  
*def add(a, b):  
    return* → fills with *a + b*.

*Prompt pattern:*  
*“The capital of X is”* → inserts the appropriate capital.

*FAQ template:*  
*Q: What is the tallest mountain?  
A:* → outputs *Mount Everest*.

---

## Notes
- Strongly shaped by pretraining on structured data (code, JSON, HTML).  
- Interacts tightly with the [[Circuits-Output-Formatting-Circuit]] and [[Circuits-Structural-Alignment-Circuit]].  
- Failures often arise in mid-layer slot inference or incorrect schema selection.  
- Larger models infer and maintain templates far more reliably.

---

## Related Pages
- [[Circuits]]  
- [[Circuits-Output-Formatting-Circuit]]  
- [[Circuits-Structural-Alignment-Circuit]]  
- [[Mechanisms-Schema-Retrieval]]  
- [[Head-Types-Output-Schema-Head]]  
- [[Depth-Model]]
