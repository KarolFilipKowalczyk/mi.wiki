## Canonical Name
**Delimiter Head**  
(also: *separator head*, *punctuation head*, *whitespace head*)

---

## Summary
A **Delimiter Head** detects punctuation, brackets, special symbols, and whitespace that signal structural boundaries in text.  
It enables downstream components to correctly parse lists, blocks, code, and other structured formats by marking where one unit ends and another begins.  
Its defining role is writing early boundary signals that later heads and MLPs use to organize hierarchical structure.

---

## Functional Description
Delimiter Heads identify and categorize structural tokens—punctuation, brackets, newlines, indentation markers—and write boundary cues into the residual stream. They provide foundational structure-awareness that later heads rely on for parsing higher-level organization.

Key operations include:
- **Boundary Marking**: flags tokens such as commas, brackets, and newlines as structural delimiters.  
- **Whitespace Interpretation**: interprets indentation and spacing as meaningful signals in languages where structure depends on whitespace.  
- **Token-Type Differentiation**: separates structural tokens from lexical or semantic tokens.  
- **Local Structural Contexting**: frames neighboring tokens within the boundary or block created by the delimiter.

Delimiter Heads operate in short-range windows, activating immediately on encountering structural tokens and coordinating with boundary and structural-formatting heads.

---

## Attention Pattern
Typical behavior:

- strong attention to punctuation, brackets, and newline tokens  
- selective attention connecting structural symbols to adjacent tokens  
- minimal attention to semantic content  
- clear visual signature of spikes on delimiters across the sequence

This produces a “structural spine” pattern where delimiter positions are highlighted distinctly.

---

## Typical Depth Range
Delimiter Heads are mainly found in:

- [[Depth Model/Early]]

with limited Middle-layer contributions when supporting more complex structural formats.

---

## Behavioral Examples

### Example 1: Basic structural boundary
**Input:**  
*Items: [apple, banana], Count: 3*

**Behavior:**  
The head strongly attends to brackets and commas to mark structural boundaries.

**Effect:**  
Downstream components correctly interpret the list and attribute grouping.

---

### Example 2: Whitespace-sensitive formatting
**Input:**  
*def foo():↵    return 42*

**Behavior:**  
The head marks the colon and indentation as structure-defining delimiters.

**Effect:**  
Later heads and MLPs recognize the nested block structure.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Structural & Boundary** (PRIMARY) | [[Local Pattern Detection\|Mechanisms-Local-Pattern-Detection]] | [[Boundary Head\|Head-Types-Boundary-Head]], [[Relative-Position Head\|Head-Types-Relative-Position-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |
| **Output Formatting & Rewrite** (SECONDARY) | [[Output Schema Enforcement\|Mechanisms-Output-Schema-Enforcement]] | [[List-Structure Head\|Head-Types-List-Structure-Head]], [[Structural-Block Head\|Head-Types-Structural-Block-Head]] | | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |

---

## Notes
- Critical for parsing whitespace-sensitive languages like Python or YAML.  
- Among the earliest-activating structural heads in most transformer models.  
- Often interacts with tokenizer-specific symbol distributions.
