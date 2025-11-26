## Canonical Name
**Output Schema Head**  
(also: *schema-structure head*, *format-schema head*, *template-enforcement head*)

---

## Summary
An **Output Schema Head** identifies and preserves structured output formats such as JSON, XML, YAML, tables, Markdown blocks, or templated key–value structures.  
It enables the model to maintain a consistent schema across multi-token generation, ensuring every field or structural element appears in the correct order and format.  
Its defining characteristic is persistent attention to schema-defining tokens that anchor the layout of the output.

---

## Functional Description
An Output Schema Head enforces structural templates during generation by attending to delimiters, field names, braces, brackets, list markers, and other schema-defining tokens. It integrates format cues from the prompt with the model’s internal knowledge of common structural templates. Once the schema is recognized or requested, it writes sustained signals into the residual stream that ensure subsequent tokens conform to the expected structure—matching brackets, consistent indentation, required field names, and orderly slot filling.

Key operations include:
- **Schema recognition:** detects the presence of a JSON/object/table/code template.  
- **Field and delimiter reinforcement:** ensures braces, brackets, colons, list markers, or tags appear in correct positions.  
- **Template continuation:** maintains structural alignment across long, multi-line outputs.  
- **Error prevention:** reduces likelihood of malformed, mismatched, or incomplete schema elements.

These heads coordinate closely with formatting, next-token structuring, and pattern-completion mechanisms.

---

## Attention Pattern
Typical behavior:

- strong attention to structural anchors (e.g., `{`, `}`, `[`, `]`, `"key":`)  
- consistent backward attention to earlier schema elements for alignment  
- emphasis on indentation or line-boundary patterns  
- predictable, repeated diagonal patterns reflecting slot-by-slot schema filling

---

## Typical Depth Range
Output Schema Heads are mainly found in:

- [[Depth Model/Middle]]

and reinforced in [[Depth Model/Late]] layers that finalize formatting.

---

## Behavioral Examples

### Example 1: Enforcing a JSON schema

**Input:**  
*Provide a JSON object with "title", "rating", and "description".*

**Behavior:**  
The head attends strongly to the field names and braces, maintaining correct nesting.

**Effect:**  
The model consistently produces a well-formed JSON object with the required fields.

---

### Example 2: Maintaining table structure

**Input:**  
*Create a Markdown table summarizing the results.*

**Behavior:**  
The head focuses on row separators and `|` column markers to enforce table layout.

**Effect:**  
The model outputs a syntactically valid table with aligned rows and columns.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Output Formatting & Rewrite** (PRIMARY) | [[Output Schema Enforcement\|Mechanisms-Output-Schema-Enforcement]] | [[Output Specification Head\|Head-Types-Output-Specification-Head]], [[List Structure Head\|Head-Types-List-Structure-Head]] | [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |
| **Knowledge Retrieval** (SECONDARY) | [[Schema Retrieval\|Mechanisms-Schema-Retrieval]] | [[Schema Retriever Head\|Head-Types-Schema-Retriever-Head]] | [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] |

---

## Notes
- Essential for generating valid structured formats in JSON, YAML, code, and markup.  
- Plays a central role in multi-line, schema-heavy outputs such as forms, tables, and API responses.  
- Works jointly with Output Specification Heads to interpret user format requests and maintain schema integrity.
