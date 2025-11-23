## Canonical Name
**Sectioning Head**  
(also: *block-structure head*, *paragraph-boundary head*, *section-marker head*)

## Summary
A **Sectioning Head** is an attention head that detects and enforces **higher-level structural blocks** in text — such as paragraphs, sections, headings, list blocks, code blocks, or multi-turn dialogue segments.  
Where Boundary Heads detect sentence- and clause-level breaks, Sectioning Heads operate at a **larger granularity**, helping the model organize information into coherent blocks.

They provide the scaffolding necessary for reasoning, formatting, narrative, and long-context navigation.

---

## Functional Description
Sectioning Heads:

- identify **paragraph boundaries** (blank lines, indentation, formatting cues)  
- detect **section changes** (“Introduction”, “Conclusion”, “Step 1”, “—”, “##”)  
- recognize **list and code blocks**  
- separate dialogue turns and roles in multi-turn conversation  
- support large-scale attention routing by indicating which block is relevant  
- prevent feature mixing across unrelated sections  
- help maintain context locality in long documents  

They ensure the model processes text in **meaningful, semantically homogeneous chunks**.

---

## Attention Pattern
Typical signatures include:

- attention to whitespace tokens, line breaks, indentation, or markdown markers  
- attention to heading tokens or formatting markers (`##`, `###`, “**”, “—”)  
- attention to repeated structural cues (bullets, hyphens, numbers, code fences)  
- wide but shallow attention onto section starts to maintain global structure  
- collaboration with Delimiter, Boundary, and Relative-Position Heads

Sectioning Heads often show **vertical stripes** in attention maps aligned with section starts.

---

## Typical Depth Range
Sectioning Heads appear mostly in:

- [[Depth Model/Early]] — detecting raw formatting signals  
- [[Depth Model/Middle]] — integrating section structure into reasoning and routing  

Late layers rely on section information but seldom detect it directly.

---

## Implementation & MLP Interaction
MLPs collaborating with Sectioning Heads:

- encode **section-state vectors** marking which structural block is active  
- integrate section boundaries into routing and relevance decisions  
- reset or update latent state at section transitions  
- coordinate with formatting mechanisms (schemas, lists, code)  
- ensure reasoning or retrieval does not cross the wrong structural block  

MLPs provide the “section context” that downstream mechanisms use.

---

## Associated Mechanisms
Sectioning Heads support:

- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Output Schema Enforcement]]  
- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Relevance Filtering]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Long-Range Dependency]]

---

## Associated Circuits
They appear in:

- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Structural Alignment Circuit]]  
- [[Circuits/Narrative-Structure Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  

General index: [[Circuits]]

---

## Behavioral Examples

**Paragraph segmentation**
    
    “This is the first paragraph.

    This is the second paragraph.”
    → detects the section break.

**Heading detection**
    
    “## Overview  
    Text…”
    → recognizes the heading and sets section context.

**List block recognition**
    
    “- item 1  
     - item 2”
    → flags that a list structure has started.

**Code block**
    
    “```python  
    print('hi')  
    ```”
    → identifies code block boundaries.

**Dialogue sections**
    
    “User: …  
    Assistant: …”
    → detects turn boundaries and role changes.

---

## Notes
- Sectioning Heads complement Boundary, Delimiter, and Relative-Position Heads.  
- They are essential for formatting, summarization, narrative structure, and long-context reasoning.  
- Weak sectioning causes models to mix content across blocks or misinterpret document structure.  
- Larger models develop multiple Sectioning Heads tuned to different structural types (markdown, lists, code, chat).

