## Summary
The **Output Formatting Circuit** is the multi-layer computation that enforces **structural correctness** in generated text.  
It maintains formatting constraints such as JSON validity, list syntax, code indentation, markup pairing, and template consistency.  
Rather than determining *content*, this circuit ensures the output has the correct **form**.

It integrates Late-layer schema enforcement with Mid-layer pattern detection and Early structural cues.

---

## High-Level Flow (E → M → L)

1. **Early (structure cues)**  
   - Previous-Token and Local-Pattern Heads detect formatting tokens (braces, quotes, dashes, tags).  
   - Skip-Trigram Heads pick up spacing patterns or rhythmic alignment.  
   See: [[Depth Model/Early]]

2. **Middle (schema abstraction)**  
   - Algorithmic-Continuation Heads infer the output structure (list, JSON, table, function, HTML).  
   - Strategy and Reasoning-Oversight Heads maintain consistency across steps or rows.  
   - MLPs activate latent schema representations.  
   See: [[Depth Model/Middle]]

3. **Late (schema enforcement)**  
   - Output-Schema Heads enforce valid structure and suppress off-format tokens.  
   - Format-Consistency Heads maintain indentation, quoting, closing brackets, etc.  
   - Name-Mover Heads may propagate structural tokens (e.g., “key”, tag names).  
   See: [[Depth Model/Late]]

The result: reliable, well-formatted output that adheres to an inferred schema.

---

## Components Involved

### Attention Heads
- [[Head Types/Previous-Token Head]]  
- [[Head Types/Local-Pattern Head]]  
- [[Head Types/Skip-Trigram Head]]  
- [[Head Types/Algorithmic-Continuation Head]]  
- [[Head Types/Reasoning-Oversight Head]]  
- [[Head Types/Output-Schema Head]]  
- [[Head Types/Format-Consistency Head]]

### MLP Blocks
MLPs contribute by:
- encoding latent schema patterns (JSON, tables, code blocks, lists)  
- maintaining a “schema state vector” across layers  
- reinforcing allowed token classes  
- suppressing tokens that violate schema structure  

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early/Middle Stage (schema detection & activation):**
- [[MLP Types/Delimiter-Normalization MLP]] (processes structural delimiters)
- [[MLP Types/Boundary-Signal MLP]] (marks format boundaries)
- [[MLP Types/Schema-Retrieval MLP]] (activates template schemas)
- [[MLP Types/Feature-Construction MLP]] (builds format-type features)

**Late Stage (format enforcement):**
- [[MLP Types/Formatting-Structure MLP]] (enforces schema structure)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes multi-line formatting)
- [[MLP Types/Response-Polishing MLP]] (refines format consistency)
- [[MLP Types/Relevance-Filtering MLP]] (suppresses schema-violating tokens)

MLPs encode schema patterns and maintain formatting state to ensure valid structured output.

---

## Associated Mechanisms
This circuit coordinates several mechanisms:

- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Entity Tracking]] (in structured lists or tables)

---

## Implementation Details

### Attention Signatures
- repeated focus on structural tokens (`{`, `}`, `"`, `<tag>`, `-`)  
- skip-pattern attention for multi-line alignment  
- attention across schema boundaries (e.g., from `"key"` to earlier keys)  

### Residual + MLP Flow
Residual connections maintain the schema state while MLPs enforce constraints on token categories.  
This produces stable, multi-line structured outputs.

### Multi-Layer Processing
The Output Formatting Circuit is one of the clearest examples of Late-layer structure enforcement.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**JSON formatting**
    
    Input:
      {
        "name": "
    Circuit: enforces `"` and `{` → well-formed JSON

**Bullet list alignment**
    
    Input:
      - apple
      - banana
    Circuit: predicts another “- ” entry

**Code block structure**
    
    Input:
      if (x > 0) {
    Circuit: predicts correct indentation and closing brace

**Table/CSV continuation**
    
    Input:
      a,b,c
      d,
    Circuit: aligns commas and row structure

---

## Notes
- This circuit is strongly shaped by pretraining on structured data (code, JSON, markup).  
- It interacts with the Structural Alignment Circuit but focuses more on **schema validity** than multi-line parallelism.  
- Extremely influential in chat models due to the importance of safe, predictable formatting.

---

## Related pages
- [[Circuits]]  
- [[Circuits/Structural Alignment Circuit]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Head Types/Output-Schema Head]]  
- [[Depth Model]]