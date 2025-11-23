## Canonical Name
**Output-Specification Head**  
(also: *format-intent head*, *output-instruction head*, *schema-request head*)

## Summary
An **Output-Specification Head** is an attention head that interprets and enforces **user instructions about the required output format**, such as “respond in JSON,” “use bullet points,” “write in code,” “give a table,” or “answer in three sentences.”

These heads bridge **user intent** and **formatting mechanisms**, activating the correct structural mode before any content is generated.

---

## Functional Description
Output-Specification Heads:

- detect explicit format instructions (JSON, code, lists, markdown, tables, step-by-step)  
- initialize internal mode states (e.g., “list mode”, “JSON mode”)  
- disambiguate combined instructions (“JSON inside a code block”, “two-column table”)  
- coordinate with Formatting Preparation to set up structural scaffolding  
- prioritize format compliance over raw content generation  
- ensure generation begins with the correct opening structure (e.g., `{`, `##`, `-`, ```python)  
- prevent drift into natural-language mode when structured format is requested  

They determine *how* the model should present the answer before content is considered.

---

## Attention Pattern
Typical patterns include:

- strong attention to **format-trigger tokens** (“list”, “JSON”, “table”, “markdown”, “numbered steps”)  
- referencing early user instructions while generating later parts of the output  
- global attention to system-prompt formatting rules (for tool or API modes)  
- attention to tokens that specify quantity constraints (“3 reasons”, “one paragraph”)  
- alignment with block-structure markers and schema indicators  

Output-Specification Heads are upstream of structural enforcement heads.

---

## Typical Depth Range
These heads typically appear in:

- [[Depth Model/Early]] — detection of formatting instructions  
- [[Depth Model/Middle]] — initialization of formatting state and routing  

Later layers (late/final) handle enforcement and stabilization, not instruction detection.

---

## Implementation & MLP Interaction
MLPs associated with Output-Specification Heads:

- encode **format-intent vectors** that propagate the chosen format across layers  
- integrate multi-part instructions (e.g., “list of dictionaries in JSON”)  
- trigger downstream formatting mechanisms (schema enforcement, list structure)  
- suppress non-compliant format tokens  
- help maintain consistency when users request specific output length or structure  

MLPs carry the latent instruction state (“the user asked for a list/JSON/code block”) deep into the model.

---

## Associated Mechanisms
Output-Specification Heads support:

- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Output Schema Enforcement]]  
- [[Mechanisms/Completion Stabilization]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Semantic Routing]] (routing into format-specific paths)

---

## Associated Circuits
They appear primarily in:

- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Template-Filling Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]] (format instructions across turns)

General reference: [[Circuits]]

---

## Behavioral Examples

**List instruction**
    
    “Give me 5 bullet points about photosynthesis.”
    → head activates list structure mode.

**JSON instruction**
    
    “Respond strictly in JSON.”
    → head triggers JSON-mode schema enforcement.

**Code instruction**
    
    “Write a Python function…”
    → activates code-block structure.

**Length or shape instructions**
    
    “Explain this in 2 sentences.”  
    → drives two-sentence planning.

**Table request**
    
    “Return a two-column table.”
    → structural-block and delimiter heads align accordingly.

---

## Notes
- Output-Specification Heads are essential for tool-use LLMs or agentic models.  
- They often co-activate with Instruction Heads and System-Prompt Heads.  
- Complex instructions (nested formats) rely heavily on MLP propagation of format-intent vectors.  
- Weak or misaligned heads lead to broken schema compliance or mixed-format drift.

