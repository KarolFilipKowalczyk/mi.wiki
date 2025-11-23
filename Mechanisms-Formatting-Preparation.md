## Summary
**Formatting Preparation** is the mechanism by which a transformer anticipates and prepares the **structural layout** of its output before the actual tokens are generated.  
It ensures that the model sets up correct formatting patterns — lists, code blocks, JSON, tables, bullet structures, markdown, indentation, and sectioning — by shaping the structure in advance of content.

It is the early stage of formatting behavior, while **Output Schema Enforcement** and **Completion Stabilization** perform later corrections and stability operations.

---

## Functional Description
Formatting Preparation enables the model to:

- detect that the user expects a specific output format (list, JSON, code, markdown, table)  
- initialize the structural scaffolding for that format  
- prepare indentation, bullet markers, braces, quotation marks, or section headers  
- set up latent formatting states (e.g., “we are inside a JSON object now”)  
- stabilize the early structure of multi-step or multi-line responses  
- coordinate with tone/persona constraints to maintain stylistic coherence  

This mechanism governs **pre-formatting** — the “setup” before actual content insertion.

---

## Implementation Signals

### Attention
Formatting Preparation attention patterns include:

- attention to formatting instructions (“give me a list”, “return JSON”, “use bullet points”)  
- detection of structural landmarks (colons, braces, list markers, backticks, section headers)  
- attention across earlier assistant outputs for format consistency  
- alignment with Output-Specification and Instruction Heads  

Attention determines *which structure* the model should prepare.

### MLPs
MLP behavior includes:

- encoding **formatting-state vectors** representing upcoming layouts  
- preparing latent markers for indentation levels, braces, or bullet sequences  
- suppressing tokens that violate the expected structure  
- creating representations for structured schemas (JSON templates, function signatures, list shapes)  
- handing off formatting-state vectors to later formatting mechanisms  

MLPs maintain the internal “format mode” during early generation.

### Depth
Formatting Preparation primarily activates in:

- [[Depth Model/Early]] — detecting required structure  
- [[Depth Model/Middle]] — initializing and stabilizing format state  

Later layers handle enforcement and stabilization.

---

## Evidence
Supported by:

- activation patching showing format collapse if early/middle formatting layers are removed  
- ablations causing lost structure (missing bullets, broken indentation, malformed JSON)  
- SAE features encoding common formatting templates (list markers, braces, newlines)  
- behavioral patterns where models start output with correct template markers even before content  

See also: [[Multi-Layer Processing]]

---

## Related Mechanisms
Formatting Preparation interacts with:

- [[Mechanisms/Output Schema Enforcement]]  
- [[Mechanisms/Completion Stabilization]]  
- [[Mechanisms/Response Polishing]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Semantic Routing]] (format-aware routing)

---

## Associated Head Types
Head types participating include:

- [[Head Types/Output-Schema Head]]  
- [[Head Types/List-Structure Head]]  
- [[Head Types/Key–Value-Pairing Head]]  
- [[Head Types/Structural-Block Head]]  
- [[Head Types/Format-Consistency Head]]  
- [[Head Types/Output-Specification Head]]

---

## Associated Circuits
Formatting Preparation is prominent in:

- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Template-Filling Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]] (for consistent conversational formatting)  
- [[Circuits/Instruction-Following Circuit]] (format compliance)

General reference: [[Circuits]]

---

## Behavioral Examples

**List preparation**
    
    User: “Give me 5 reasons why…”  
    Model prepares “- ” or “1.” structure before filling content.

**JSON preparation**
    
    User: “Return the answer as JSON.”  
    Model prepares “{” and internal key/value layout before generating fields.

**Code block preparation**
    
    “Write a Python function…”  
    Model prepares ```python and indentation markers.

**Section structure**
    
    “Explain with headings.”  
    Model prepares markdown headers (“## …”) before content.

---

## Open Questions
- How explicitly are formatting states represented in residual streams?  
- To what extent does formatting preparation rely on schema retrieval vs. generative patterning?  
- How does pre-formatting interact with safety or persona constraints?  
- Can formatting preparation be disentangled from content reasoning in large models?

