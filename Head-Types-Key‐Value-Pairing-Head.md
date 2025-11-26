## Canonical Name
**Key–Value Pairing Head**  
(also: *attribute-pairing head*, *object-field head*, *dictionary head*)

---

## Summary
A **Key–Value Pairing Head** manages the association between keys and their corresponding values in structured formats such as JSON, YAML, or configuration files.  
It enables the model to keep attributes aligned with the correct values, maintaining syntactic and semantic coherence.  
Its defining role is producing stable pairing signals that prevent mismatches and misaligned fields.

---

## Functional Description
Key–Value Pairing Heads detect keys, separators, and value tokens, encoding relationships that tie them together into coherent attribute pairs. They ensure that each key is matched with an appropriate value and that the pairing structure remains well-formed across nested objects.

Key operations include:
- **Key Identification**: detects tokens likely to be attribute names or field identifiers.  
- **Value Association**: binds each detected key to the correct value token or block.  
- **Syntax Enforcement**: reinforces correct use of colons, equals signs, and quote boundaries.  
- **Nested Pair Handling**: maintains alignment across multi-level dictionary structures.

These heads operate over medium-range spans, coordinating adjacent structural tokens and ensuring object integrity.

---

## Attention Pattern
Typical behavior:

- strong attention from value positions back to their corresponding keys  
- selective attention to separators such as colons or equals signs  
- reduced attention to unrelated fields in the same structure  
- distinctive signature of key-to-value diagonal jumps

---

## Typical Depth Range
Key–Value Pairing Heads are mainly found in:

- [[Depth Model/Late]]

with minor contributions from [[Depth Model/Early]] for delimiter interpretation.

---

## Behavioral Examples

### Example 1: JSON field pairing
**Input:**  
*{"name": "Alice", "age": 30}*

**Behavior:**  
The head links `"age"` to `30` using the colon as an anchor.

**Effect:**  
The model preserves correct field-value structure.

---

### Example 2: Configuration syntax
**Input:**  
*server=localhost↵port=8080*

**Behavior:**  
The head pairs each key with its corresponding value across line breaks.

**Effect:**  
Structured config output remains aligned and consistent.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Output Formatting & Rewrite** (PRIMARY) | [[Output Schema Enforcement\|Mechanisms-Output-Schema-Enforcement]] | [[Output-Schema Head\|Head-Types-Output-Schema-Head]], [[Structural-Block Head\|Head-Types-Structural-Block-Head]] | [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] | [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] |
| **Structural & Boundary** (SECONDARY) | [[Local Pattern Detection\|Mechanisms-Local-Pattern-Detection]] | [[Delimiter Head\|Head-Types-Delimiter-Head]], [[Relative-Position Head\|Head-Types-Relative-Position-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |

---

## Notes
- Crucial for machine-readable outputs and structured data integrity.  
- Often co-activates with list-structure heads in generating arrays of objects.  
- Helps suppress mispairings that lead to malformed JSON or YAML.
