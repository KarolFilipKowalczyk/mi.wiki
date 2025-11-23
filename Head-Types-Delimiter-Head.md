## Canonical Name
**Delimiter Head**  
(also: *boundary-marker head*, *separator head*, *punctuation-structure head*)

## Summary
A **Delimiter Head** is an attention head that specializes in recognizing and enforcing **syntactic or structural delimiters** such as commas, colons, semicolons, parentheses, braces, brackets, quotes, list markers, and markdown separators.  
These heads help the model maintain correct structure at the token-to-token level, ensuring smooth transitions and preventing formatting errors.

They act as the granular, punctuation-focused counterpart to larger **Structural-Block Heads**.

---

## Functional Description
Delimiter Heads:

- detect delimiters that define structure (`:`, `,`, `[`, `]`, `{`, `}`, `"`, `'`, `-`, `##`)  
- enforce proper spacing or separation between structural units  
- help maintain opening/closing balance for braces, brackets, quotes, and parentheses  
- guide clean transitions between list items, fields, and structural blocks  
- stabilize low-level schema patterns (e.g., JSON key-value separators)  
- suppress tokens that would violate delimiter expectations  

These heads implement fine-grained structural logic essential for consistent formatted generation.

---

## Attention Pattern
Typical behaviors include:

- strong focus on **recent structural punctuation**  
- attention to matching delimiters earlier in the same line or block  
- boundary recognition across tokens that define a segment (e.g., key:value)  
- attention spikes on list or block markers (`-`, `*`, `1.`)  
- pattern-like attention on repetitive structural tokens (e.g., commas in arrays)  

Delimiter Heads often show highly local, token-level structure alignment.

---

## Typical Depth Range
Delimiter Heads primarily appear in:

- [[Depth Model/Early]] — initial detection and identification  
- [[Depth Model/Middle]] — structural propagation and adjustment  
- some presence in [[Depth Model/Late]] when enforcing schema consistency  

They support formatting across the entire depth but peak in middle layers.

---

## Implementation & MLP Interaction
MLPs interacting with Delimiter Heads:

- encode **delimiter-state vectors** representing open/closed structural elements  
- maintain balance of braces, brackets, quotes, and list markers  
- propagate expected punctuation patterns across multiple tokens  
- suppress generation of invalid delimiter sequences  
- support schema and stability mechanisms in final layers  

MLPs serve as the structural memory that delimiter heads read from and reinforce.

---

## Associated Mechanisms
Delimiter Heads contribute to:

- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Output Schema Enforcement]]  
- [[Mechanisms/Completion Stabilization]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Response Polishing]]  

---

## Associated Circuits
Delimiter Heads participate in:

- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Template-Filling Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  

General reference: [[Circuits]]

---

## Behavioral Examples

**JSON punctuation**
    
    {
      "name": "Alice",
      "age": 30,
      ...
    }
    → enforces commas, colons, quotes.

**List markers**
    
    - Item 1  
    - Item 2  
    - Item 3

**Code indentation delimiters**

    def f(x):
        return x + 1

**Markdown separators**
    
    ## Header  
    Body text…

**Balanced brackets**
    
    “The set {a, b, c} contains three items.”

---

## Notes
- Delimiter Heads work closely with Structural-Block Heads for macro-structure.  
- They are essential for producing well-formed code, JSON, lists, or markdown.  
- Weak Delimiter Heads often lead to malformed punctuation or broken schemas.  
- Emergence of strong delimiter circuits correlates with better tool/structured-output alignment.

