## Canonical Name
**Structural-Block Head**  
(also: *format-block head*, *structural-scaffold head*, *section-structure head*)

## Summary
A **Structural-Block Head** is an attention head responsible for maintaining and enforcing the **boundaries, structure, and segmentation** of multi-line or multi-section outputs.  
These heads govern units such as bullet blocks, paragraphs, JSON objects, code blocks, or structured explanations.

They ensure that complex outputs remain properly divided into well-formed structural blocks.

---

## Functional Description
Structural-Block Heads:

- detect and maintain the boundaries of structural units (lists, numbered steps, paragraphs, code blocks, JSON objects)  
- enforce indentation and block-level nesting  
- preserve structural continuity across multiple lines or segments  
- ensure segment-level coherence (e.g., each bullet is a complete idea)  
- coordinate with schema and formatting heads to avoid malformed structures  
- stabilize multi-block documents, preventing drift between formats  

They act as high-level structural organizers in the output.

---

## Attention Pattern
Common attention signatures include:

- strong attention to **block-initial tokens** (e.g., `-`, `1.`, `{`, `##`)  
- attention across entire blocks to ensure internal coherence  
- attention to block boundaries (linebreaks, indentation markers, braces)  
- reference to earlier structural units to maintain consistent formatting  
- suppression of irrelevant context that could break block structure  

Structural-Block Heads often show multi-span attention across entire logical sections.

---

## Typical Depth Range
These heads primarily appear in:

- [[Depth Model/Middle]] — establishing block boundaries  
- [[Depth Model/Late]] — maintaining block structure during generation  

They are generally inactive in early layers.

---

## Implementation & MLP Interaction
MLPs that interact with Structural-Block Heads:

- store **block-state embeddings** representing which structural block the model is in  
- propagate block and section boundaries forward across layers  
- suppress tokens inconsistent with the active block  
- maintain correct indentation, bullet patterns, and structural closure  
- interact with Output-Schema and Completion-Stabilization MLPs  

MLPs provide the latent state for “what block are we currently inside?”

---

## Associated Mechanisms
Structural-Block Heads support:

- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Output Schema Enforcement]]  
- [[Mechanisms/Completion Stabilization]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Response Polishing]]  

---

## Associated Circuits
Structural-Block Heads appear prominently in:

- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Template-Filling Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  

General index: [[Circuits]]

---

## Behavioral Examples

**Consistent bullet blocks**
    
    - First point
    - Second point
    - Third point

**Stable JSON blocks**
    
    {  
      "key": "value",  
      "nested": { "a": 1 }  
    }

**Heading + paragraph pairs**
    
    ## Section Title  
    Explanation continues below…

**Code block stability**
    
    ```python
    def f(x):
        return x + 1
    ```

**Nested structures**
    
    Lists within blocks, objects within arrays, multi-paragraph sections.

---

## Notes
- Structural-Block Heads work closely with Delimiter, Schema, and List-Structure Heads.  
- They are crucial for models designed for code generation, tool use, and structured responses.  
- Weak or misaligned Structural-Block Heads cause malformed JSON, broken lists, and output drift.  
- Larger models develop more explicit block-state vectors, making structural failures rare.

