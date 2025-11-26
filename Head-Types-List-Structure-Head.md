## Canonical Name
**List-Structure Head**  
(also: *list head*, *enumeration head*, *sequence-format head*)

---

## Summary
A **List-Structure Head** identifies and enforces list formatting patterns such as bullet points, numbered items, and nested enumerations.  
It enables the model to maintain consistent list syntax, item boundaries, and hierarchical indentation across structured outputs.  
Its defining role is providing structural signals that coordinate the generation and continuation of list elements.

---

## Functional Description
List-Structure Heads detect list markers—numbers, bullets, dashes, indentation—and translate them into structural cues that guide list generation. They maintain awareness of list state, including current depth, whether a list is active, and which item is being generated. This allows the model to preserve consistent formatting and structure across long enumerations.

Key operations include:
- **List Marker Detection**: identifies bullets, numbering schemes, and list prefixes.  
- **Item Boundary Encoding**: marks the start and end of list items for downstream alignment.  
- **Depth Tracking**: encodes indentation and nested list levels.  
- **Continuation Guidance**: signals when to extend a list vs. terminate it.

They operate over local-to-medium spans, ensuring correct transitions between items and stable list coherence.

---

## Attention Pattern
Typical behavior:

- strong attention to list markers and indentation tokens  
- selective attention to the previous list item’s prefix  
- reduced attention to non-list tokens when a list is active  
- distinct visual signature of vertical spikes at each list boundary

---

## Typical Depth Range
List-Structure Heads are mainly found in:

- [[Depth Model/Late]]

with occasional support from [[Depth Model/Early]] delimiter signals.

---

## Behavioral Examples

### Example 1: Numbered list continuation
**Input:**  
*1. Apple↵2. Banana↵3.*

**Behavior:**  
The head attends to earlier numbering patterns to infer the required prefix.

**Effect:**  
The model generates “3. Orange” or another item with correct numbering.

---

### Example 2: Nested bullet list
**Input:**  
*• Fruits↵    • Citrus*

**Behavior:**  
The head uses indentation and bullet type to determine list depth.

**Effect:**  
Output continues the nested structure consistently.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Output Formatting & Rewrite** (PRIMARY) | [[Output Schema Enforcement\|Mechanisms-Output-Schema-Enforcement]] | [[Delimiter Head\|Head-Types-Delimiter-Head]], [[Structural-Block Head\|Head-Types-Structural-Block-Head]] | [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |
| **Structural & Boundary** (SECONDARY) | [[Local Pattern Detection\|Mechanisms-Local-Pattern-Detection]] | [[Boundary Head\|Head-Types-Boundary-Head]], [[Relative-Position Head\|Head-Types-Relative-Position-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |

---

## Notes
- Essential for structured outputs in JSON, Markdown, and instructional formats.  
- Frequently cooperates with key-value and structural-block heads.  
- Helps maintain multi-level outline consistency across long generations.
