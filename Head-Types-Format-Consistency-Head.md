## Canonical Name
**Format-Consistency Head**  
(also: *format-stability head*, *consistency head*, *structure-stability head*)

## Summary
A **Format-Consistency Head** ensures that once the model has begun generating a structured format (JSON, lists, code blocks, markup, tables), the output remains **consistent** with earlier structural choices.  
It preserves indentation, quoting style, delimiters, tag structure, bullet patterns, and other low-level formatting details across multiple lines.

These heads maintain *stability* of structure, while Output-Schema Heads enforce *validity*.

---

## Functional Description
Format-Consistency Heads:

- preserve indentation levels, quoting conventions, brace/parenthesis alignment  
- maintain list bullet styles (`-`, `*`, numbered lists)  
- keep consistent delimiter usage (commas, colons, equals signs)  
- reinforce structural repetition across lines  
- suppress tokens that would break consistency  

They handle the “style-like” aspects of formatting that must remain uniform throughout structured output.

---

## Attention Pattern
Typical attention behavior:

- focuses on earlier structural tokens that define style (indentation, bullets, braces)  
- attends to the *first* instance of a formatting pattern  
- emphasizes repeating structure tokens across multiple lines  
- displays predictable alignment with indentation or tab-like spacing  

Distinct from Output-Schema Heads, which attend more to schema-critical tokens.

---

## Typical Depth Range
Format-Consistency Heads mostly appear in:

- [[Depth Model/Late]]

They refine formatting decisions after schema has already been inferred.

---

## Implementation & MLP Interaction
Associated MLPs typically:

- encode latent signals for formatting style (indent level, bullet type, delimiter use)  
- propagate these style constraints forward  
- suppress logits for tokens that deviate from the inferred style  
- stabilize output across depth and across long sequences  

Together, they implement stable formatting patterns in multi-line output.

---

## Associated Mechanisms
Format-Consistency Heads assist:

- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Sequential Continuation]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Pattern Completion]] (for repeated internal formatting)

---

## Associated Circuits
Format-Consistency Heads play a major role in:

- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Structural Alignment Circuit]] (style propagation)

They often follow signals created earlier in the circuit by Algorithmic-Continuation and Reasoning-Oversight Heads.

General reference: [[Circuits]]

---

## Behavioral Examples

**Indentation stability**
    
    Input:
      if (x > 0) {
          ...
      } else {
    Head: reinforces consistent indentation on next line

**List style consistency**
    
    Input:
      - item 1
      - item 2
    Head: ensures next line begins with “- ”

**Delimiter consistency**
    
    Input:
      a,b,c
      d,
    Head: continues comma-separated structure

**XML/HTML tag style**
    
    Input:
      <tag>value</tag>
      <tag>
    Head: reinforces tag structure style, not schema correctness

---

## Notes
- Distinct from Output-Schema Heads: they maintain *style*, not *rules*.  
- Critical for generating readable, user-friendly structured output.  
- Strongly influenced by diverse formatting examples in pretraining corpora.

