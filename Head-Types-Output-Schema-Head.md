## Canonical Name
**Output-Schema Head**  
(also: *format-enforcement head*, *schema head*, *structure head*)

## Summary
An **Output-Schema Head** enforces and maintains **structured output formats** such as JSON, lists, code blocks, markup, tables, or any templated structure.  
These heads ensure that when the model has entered a schema-bound output mode, it continues to produce tokens that are syntactically and structurally valid.

They play a key role in formatting-heavy tasks and in the Output Formatting Circuit.

---

## Functional Description
Output-Schema Heads:

- enforce expected token categories (keys, braces, brackets, quotes)  
- maintain consistency of list markers, indentation, or delimiters  
- stabilize long structured outputs (JSON, XML, YAML, code, outlines)  
- suppress tokens that would break structural validity  
- ensure schema adherence during multi-step reasoning or templating  

They do not determine content — they determine **form**.

---

## Attention Pattern
Characteristics:

- strong attention to structural anchors (e.g., `{`, `"`, `<tag>`, `-`, indentation tokens)  
- alignment with earlier schema tokens to maintain format  
- preference for tokens that indicate the structure’s “shape”  
- may attend broadly across the schema region rather than local context  

Often displays vertical/horizontal bands around structural tokens.

---

## Typical Depth Range
Output-Schema Heads appear mostly in:

- [[Depth Model/Late]] (structure enforcement before final output)  
- occasionally in [[Depth Model/Middle]] for schema detection

They rarely appear early.

---

## Implementation & MLP Interaction
MLPs working with Output-Schema Heads:

- encode latent schema patterns (JSON keys, braces, list markers)  
- maintain a “schema-state vector” across tokens  
- reinforce allowed token classes  
- suppress invalid or off-format tokens  

Together, they maintain structural correctness across depth.

---

## Associated Mechanisms
Output-Schema Heads support:

- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Pattern Completion]] (for formatting continuity)  
- [[Mechanisms/Sequential Continuation]] (ordered formats)  

---

## Associated Circuits
They play a central role in the:

- [[Circuits/Output Formatting Circuit]]

And often appear in:

- [[Circuits/Structural Alignment Circuit]]  
- schema-based QA and template-filling circuits  
- code-generation structure circuits  

See also: [[Circuits]]

---

## Behavioral Examples

**JSON continuation**
    
    Input:
      {
        "name": "
    Head: attends to `{`, `"`, and earlier keys, enforcing JSON structure

**Bullet list formatting**
    
    Input:
      - item 1
      - item 2
    Head: reinforces `-` and whitespace alignment

**Code block structure**
    
    Input:
      if (x > 0) {
    Head: enforces correct brace/indentation patterns

**Table or CSV alignment**
    
    Input:
      a,b,c
      d,
    Head: reinforces delimiter alignment (`,`)

---

## Notes
- Output-Schema Heads are critical for safe and predictable formatting.  
- They interact heavily with MLPs representing schema states.  
- They often co-occur with Algorithmic-Continuation Heads and Reasoning-Oversight Heads in structured reasoning tasks.

