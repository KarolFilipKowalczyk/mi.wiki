## Summary
**Output Schema Enforcement** is the mechanism by which a transformer ensures that its generated output conforms to a **specific structural schema**, such as JSON, XML, key–value formats, bullet lists, code blocks, or structured multi-step formats.  
Where **Formatting Preparation** sets up the structure ahead of time, Output Schema Enforcement ensures **ongoing compliance**, correcting deviations and maintaining strict formatting rules during generation.

This mechanism is essential for tool use, API responses, structured outputs, and consistent formatting across long generations.

---

## Functional Description
Output Schema Enforcement enables the model to:

- enforce correctness of structured formats (JSON braces, brackets, quotes, indentation)  
- maintain schema integrity across multi-line and multi-step outputs  
- correct or suppress tokens that would break the format  
- track and enforce nested structures (objects, arrays, sections, lists)  
- preserve order of fields or steps  
- align output with formatting specifications requested in the prompt  
- keep outputs stable even during long contextual or chain-of-thought generation  

It is stricter and more stability-focused than **Formatting Preparation**.

---

## Implementation Signals

### Attention
Attention patterns characteristic of schema enforcement include:

- strong attention to preceding structural tokens ( `{`, `[`, `"`, `:`, `-`, `<tag>` )  
- attention to earlier assistant tokens to maintain consistency of field names or list structure  
- attention to user instructions specifying schema requirements  
- cooperation with Structural & Boundary Heads to maintain section integrity  
- prevention of unintended drift into natural language when schema is required  

Attention ensures the correct *placement and sequence* of structural tokens.

### MLPs
MLP contributions are crucial:

- store **schema vectors** encoding constraints for JSON, lists, code blocks, etc.  
- amplify structural markers when needed (e.g., closing braces)  
- suppress tokens violating schema (free text, inconsistent punctuation)  
- maintain latent “inside/outside structure” state  
- correct near-misses (comma placement, quoting, ordering)  

MLPs carry the internal representation of “what format am I in right now?”.

### Depth
Output Schema Enforcement peaks in:

- [[Depth Model/Late]] — schema consistency, suppression of invalid tokens  
- [[Depth Model/Final]] — insert precise structural markers (braces, dashes, newlines)  

Early layers only recognize the requested format; middle and late layers enforce it.

---

## Evidence
Supported by:

- activation patching: removal of late layers yields malformed JSON or broken lists  
- ablations: produce drift out of structured modes (unclosed braces, broken key order)  
- SAE features: encode structural-schema clusters for JSON, lists, tables, code  
- behavioral signatures: models self-correct schema errors during generation in real time  
- consistent cross-model behavior in instruction-tuned systems  

See: [[Multi-Layer Processing]]

---

## Related Mechanisms
Output Schema Enforcement interacts with:

- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Completion Stabilization]]  
- [[Mechanisms/Response Polishing]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Semantic Routing]] (schema-aware routing)

---

## Associated Head Types
Head types involved include:

- [[Head Types/Output-Schema Head]]  
- [[Head Types/Format-Consistency Head]]  
- [[Head Types/List-Structure Head]]  
- [[Head Types/Key–Value-Pairing Head]]  
- [[Head Types/Structural-Block Head]]  
- [[Head Types/Delimiter Head]]  

---

## Associated Circuits
Output Schema Enforcement appears across:

- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Template-Filling Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]] (format retention over turns)  
- [[Circuits/Instruction-Following Circuit]]  

General overview: [[Circuits]]

---

## Behavioral Examples

**Strict JSON**
    
    User: “Return your answer as JSON.”
    → model maintains quoting, key ordering, and braces correctly.

**Stable list structure**
    
    User: “Give the steps as numbered items.”
    → maintains numbering and indentation.

**Code-block preservation**
    
    “Write a Python function…”
    → includes ```python fencing and properly indented blocks.

**No drift into natural language**
    
    Even with long responses:
    → model avoids inserting free-text outside the schema.

**Schema correction**
    
    Model attempts a malformed brace → immediately corrects in next token.

---

## Open Questions
- How are schema vectors encoded in residual streams across different model families?  
- Are schema enforcement behaviors modular or entangled with safety/persona constraints?  
- How do large models maintain schema integrity across thousands of tokens?  
- Can schema enforcement be reliably separated from natural language reasoning?

