## Canonical Name
**Key–Value-Pairing Head**  
(also: *kv-structure head*, *mapping head*, *field-alignment head*)

## Summary
A **Key–Value-Pairing Head** is an attention head that enforces the structure, ordering, and boundary alignment of **key–value pairs** within structured outputs such as JSON, dictionaries, configuration blocks, metadata sections, YAML-like patterns, and attribute lists.

It ensures that key and value tokens appear in the correct sequence, with proper delimiters, spacing, and structural consistency.

---

## Functional Description
Key–Value-Pairing Heads:

- detect and maintain key–value schemas (e.g., `"key": value`, `key = value`)  
- enforce ordering: key → delimiter → value  
- maintain quoting or formatting requirements for keys  
- stabilize indentation and linebreak patterns for multi-line KV structures  
- prevent drift into free-text mode during structured KV output  
- help maintain consistent field ordering or formatting (e.g., alphabetical or canonical order)  
- detect when the model enters or leaves a KV-constrained section  

They operate as the fine-grained, schema-specific formatting heads for mappings and attributes.

---

## Attention Pattern
Characteristic attention behaviors:

- strong attention to **delimiter tokens** like `:`, `=`, or `=>`  
- attention to recently produced key tokens to ensure the next token is a colon or appropriate boundary  
- attention to structural markers (`{`, `"`, `,`, newline indentation)  
- consistent reference to earlier key–value pairs to maintain formatting harmony  
- weak attention to natural-language context while inside KV mode (suppression of drift)  

Attention often forms rhythmic patterns: *key → colon → value → comma → next key*.

---

## Typical Depth Range
These heads are often found in:

- [[Depth Model/Middle]] — identification and initialization of key–value structure  
- [[Depth Model/Late]] — maintenance and enforcement during multi-line generation  

Early layers detect prompt instructions; middle/late layers enforce KV rules.

---

## Implementation & MLP Interaction
Cooperating MLP functions:

- encode **KV-state vectors** (inside KV mapping, awaiting colon, awaiting value, awaiting closing brace)  
- enforce quoting norms (e.g., keys must be `"quoted"` in JSON)  
- track expected indentation and map depth  
- suppress tokens that violate the schema (free text, malformed delimiters)  
- interact with completion-stability MLPs to close objects gracefully  

MLPs carry the internal “KV-format state machine” across depth.

---

## Associated Mechanisms
Key–Value-Pairing Heads support:

- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Output Schema Enforcement]]  
- [[Mechanisms/Completion Stabilization]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Response Polishing]]

---

## Associated Circuits
They participate in:

- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Template-Filling Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  

General directory: [[Circuits]]

---

## Behavioral Examples

**JSON key–value structure**
    
    {
      "name": "Alice",
      "age": 30
    }

**Configuration syntax**
    
    timeout = 30  
    enable_feature = true

**Metadata blocks**
    
    Author: John Doe  
    Version: 1.2  
    License: MIT

**KV lists**
    
    key1: value1  
    key2: value2  

**Error prevention**
    
    Suppressing malformed: `"name""Alice"` or missing colon.

---

## Notes
- Key–Value-Pairing Heads work closely with Delimiter, Structural-Block, and Output-Schema Heads.  
- They are essential for JSON generation, configuration files, tables, and structured tool responses.  
- Weak KV heads lead to malformed objects, misplaced colons, and improper quoting.  
- Larger models develop more specialized KV heads for different schemas.

