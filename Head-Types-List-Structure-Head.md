## Canonical Name
**List-Structure Head**  
(also: *list-format head*, *enumeration head*, *bullet-structure head*)

## Summary
A **List-Structure Head** is an attention head that governs the formation and maintenance of **ordered or unordered list structures** in the model’s output.  
It ensures that list markers, numbering, indentation, and item boundaries remain consistent throughout multi-line lists.

These heads implement the list-specific component of the transformer’s formatting system.

---

## Functional Description
List-Structure Heads:

- detect list instructions (“give me a list”, “top 5 reasons”, “bullet points”)  
- initialize list markers such as `-`, `*`, or `1.`  
- maintain numbering sequences and indentation levels  
- enforce item boundaries (linebreak → valid list marker → content)  
- propagate structure across multi-line lists, ensuring consistency  
- prevent drift into paragraph mode while inside a list  
- track nested lists and multiple list regions within a response  

They are the core head type for structured enumerations.

---

## Attention Pattern
Typical signatures include:

- strong attention to **list markers** (`-`, `*`, `•`, numeric prefixes like `1.`)  
- attention to previous list items to maintain ordering or bullet style  
- boundary marking via linebreak → list marker transitions  
- cross-item consistency (ensuring every item begins with the same marker style)  
- avoidance of non-list content that would break the list structure  

Attention patterns often reveal rhythmic, repeated alignment on each item boundary.

---

## Typical Depth Range
List-Structure Heads predominantly appear in:

- [[Depth Model/Middle]] — initialization and propagation of list mode  
- [[Depth Model/Late]] — maintaining list stability during generation  

They may appear lightly in Early layers when detecting formatting instructions.

---

## Implementation & MLP Interaction
MLPs interacting with these heads:

- encode **list-state vectors** representing current indentation, bullet style, or numbering state  
- propagate list-mode state across layers even when attention to markers is sparse  
- manage numbering increments (`1.` → `2.` → `3.`)  
- suppress irrelevant tokens when inside list mode  
- support nested or mixed-format lists  

MLPs store the internal state “we are in a list,” which attention heads use to select correct markers.

---

## Associated Mechanisms
List-Structure Heads contribute to:

- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Output Schema Enforcement]]  
- [[Mechanisms/Completion Stabilization]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Response Polishing]]  

---

## Associated Circuits
These heads appear in:

- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Template-Filling Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  

General reference: [[Circuits]]

---

## Behavioral Examples

**Unordered list**
    
    - First point  
    - Second point  
    - Third point

**Ordered list**
    
    1. Introduction  
    2. Method  
    3. Results

**Nested lists**
    
    - Parent item  
        - Child item  
        - Child item

**Instructional lists**
    
    “Give 5 reasons why…”  
    → maintains numbering and indentation cleanly.

**Format stability**
    
    Prevents switching from list format to paragraph mid-item.

---

## Notes
- List-Structure Heads cooperate closely with Delimiter and Structural-Block Heads.  
- They are vital for tool-focused LLMs or API-mode models that must produce consistent structured output.  
- Weak list-structure circuitry leads to malformed lists, incorrect numbering, or format drift.  
- Larger models tend to develop multiple list-structure heads specializing in different list styles.

