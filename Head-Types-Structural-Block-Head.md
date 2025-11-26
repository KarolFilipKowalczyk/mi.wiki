## Canonical Name
**Structural-Block Head**  
(also: *block head*, *code-block head*, *fence head*)

---

## Summary
A **Structural-Block Head** identifies and maintains block-level units such as code blocks, quoted sections, paragraphs, and other delimited regions.  
It enables the model to keep content grouped correctly by recognizing where a block begins, continues, and ends.  
Its defining role is enforcing block boundaries that preserve structure across mixed-format outputs.

---

## Functional Description
Structural-Block Heads detect block delimiters—such as backticks, quote markers, indentation changes, and paragraph cues—and convert these signals into explicit block-boundary embeddings. They help the model maintain separation between prose, code, lists, and other distinct content types, ensuring formatting and semantic isolation.

Key operations include:
- **Block Boundary Detection**: recognizes start and end markers for code, quotes, or paragraphs.  
- **Content-Type Scoping**: tags tokens as belonging to a specific block type.  
- **Isolation Enforcement**: prevents accidental mixing of content across blocks.  
- **Block Continuation Signals**: guides generation within an active block until closing markers appear.

These heads operate over local-to-mid context and integrate structural signals from delimiters and sectioning heads.

---

## Attention Pattern
Typical behavior:

- strong attention to block-opening and block-closing markers  
- selective attention to previous block markers within the same region  
- suppressed attention to content outside the active block  
- clear vertical alignment at block boundaries in attention maps

---

## Typical Depth Range
Structural-Block Heads are mainly found in:

- [[Depth Model/Late]]

with support from [[Depth Model/Early]] delimiter signals.

---

## Behavioral Examples

### Example 1: Code block maintenance
**Input:**  
*Here is code: ```python↵print("hi")↵```*

**Behavior:**  
The head marks the opening and closing backticks as block boundaries.

**Effect:**  
The model keeps all intermediate tokens inside a coherent code block.

---

### Example 2: Quoted section handling
**Input:**  
*She wrote: “I’m learning models.”*

**Behavior:**  
The head identifies opening and closing quotes as a structural region.

**Effect:**  
The model preserves quote integrity without leaking outside text.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Output Formatting & Rewrite** (PRIMARY) | [[Formatting Preparation\|Mechanisms-Formatting-Preparation]] | [[List-Structure Head\|Head-Types-List-Structure-Head]] | [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |
| **Structural & Boundary** (SECONDARY) | [[Local Pattern Detection\|Mechanisms-Local-Pattern-Detection]] | [[Delimiter Head\|Head-Types-Delimiter-Head]], [[Boundary Head\|Head-Types-Boundary-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |

---

## Notes
- Critical for mixed-format generation in Markdown or code-heavy documents.  
- Prevents accidental leakage between structured blocks.  
- Typically co-activates with output-schema and list-structure heads.
