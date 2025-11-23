## Summary
The **Template-Filling Circuit** is the multi-layer computation that recognizes a **structured template** (JSON object, form, code skeleton, prompt pattern, sentence frame) and fills in the missing pieces with appropriate content.  
It is foundational for schema-based QA, JSON completion, form completion, and structured prompt patterns used throughout modern prompting.

This circuit combines schema detection, slot identification, content retrieval, and formatting enforcement.

---

## High-Level Flow (E → M → L)

1. **Early (template detection)**  
   - Local-Pattern Heads detect structural markers (quotes, braces, colons, dashes).  
   - Previous-Token Heads identify delimiters or slot boundaries.  
   - Instruction and Mode-Switch Heads detect explicit template cues (“Fill in…”, “Complete the JSON…”).  
   See: [[Depth Model/Early]]

2. **Middle (slot identification + schema activation)**  
   - Router and Topic-Relevance Heads determine which content belongs to which slot.  
   - Global-Attention Heads find relevant information in the prompt.  
   - Template-MLPs activate latent template schemas (e.g., JSON key→value structure, code skeleton).  
   - Reasoning-Oversight Heads ensure slot consistency across lines.  
   See: [[Depth Model/Middle]]

3. **Late (content insertion + structural enforcement)**  
   - Name-Mover and value-insertion heads place the retrieved or inferred content into the template.  
   - Output-Schema and Format-Consistency Heads enforce structure (valid JSON, indentation, tags).  
   - Late MLPs ensure the filled template is consistent with constraints and context.  
   See: [[Depth Model/Late]]

The result is a **schema-compliant, content-correct filled template**.

---

## Components Involved

### Attention Heads
- [[Head Types/Previous-Token Head]]  
- [[Head Types/Local-Pattern Head]]  
- [[Head Types/Instruction Head]]  
- [[Head Types/Mode-Switch Head]]  
- [[Head Types/Router Head]]  
- [[Head Types/Topic-Relevance Head]]  
- [[Head Types/Global-Attention Head]]  
- [[Head Types/Output-Schema Head]]  
- [[Head Types/Format-Consistency Head]]  
- [[Head Types/Name-Mover Head]]

### MLP Blocks
MLPs contribute by:

- encoding latent templates (JSON, YAML, code blocks, custom forms)  
- determining allowed token classes for each slot  
- applying template-specific constraints (string vs. number vs. identifier)  
- retrieving necessary factual or contextual content  
- suppressing invalid tokens that break the template structure  

MLPs are crucial in enforcing type and slot consistency.

### Associated MLP Types
Specific MLP types participating in this circuit:

**Early Stage (template detection):**
- [[MLP Types/Lexical-Feature MLP]] (processes template keywords and markers)
- [[MLP Types/Delimiter-Normalization MLP]] (normalizes template delimiters)
- [[MLP Types/Boundary-Signal MLP]] (marks template slot boundaries)
- [[MLP Types/Instruction-Cue MLP]] (detects template-filling intent)

**Middle Stage (schema activation & slot identification):**
- [[MLP Types/Schema-Retrieval MLP]] (activates latent template schemas)
- [[MLP Types/Feature-Construction MLP]] (builds slot-type features)
- [[MLP Types/Context-Selection MLP]] (selects content for slot filling)
- [[MLP Types/Routing-Control MLP]] (routes computation to appropriate slots)
- [[MLP Types/Semantic-Transformation MLP]] (adapts retrieved content to slot requirements)

**Late Stage (content insertion & validation):**
- [[MLP Types/Formatting-Structure MLP]] (enforces template structure)
- [[MLP Types/Completion-Stabilization MLP]] (stabilizes slot values)
- [[MLP Types/Response-Polishing MLP]] (refines filled template)
- [[MLP Types/Relevance-Filtering MLP]] (suppresses invalid slot-fillers)

MLPs store template schemas and enforce slot-type constraints, ensuring filled templates are structurally valid.

---

## Associated Mechanisms
The Template-Filling Circuit draws on:

- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Next-Token Structuring]]  
- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Entity Tracking]] (if slots contain entities)

---

## Implementation Details

### Attention Signatures
- repeated focus on template keys (`"name"`, `"age"`, `function`, `<tag>`)  
- attention to slot boundaries (colons, equals signs, arrows, braces)  
- long-range attention to retrieve content from earlier in the prompt  
- suppression of irrelevant sequences during slot filling  

### Residual + MLP Flow
- residual stream stores the active schema/slot state across layers  
- MLP layers enforce the constraints and type expectations for each slot  
- late layers ensure the completed template is syntactically valid  

### Multi-Layer Processing
This circuit is a prime example of **layered slot-filling**:  
Early detection → Middle interpretation → Late realization.  
See: [[Multi-Layer Processing]]

---

## Behavioral Examples

**JSON form completion**
    
    Input:
      {
        "name": "Alice",
        "age":
    → Circuit fills `"age"` with a plausible or provided value.

**Key-value template**
    
    Input:
      Name: John  
      Occupation:
    → Fills with “Engineer”, “Teacher”, etc., based on context.

**Code skeleton**
    
    Input:
      def add(a, b):
          return
    → Fills the missing expression “a + b”.

**Prompt pattern completion**
    
    “The capital of X is”
    → Inserts the appropriate capital city.

**FAQ / structured prompt context**
    
    Q: What is the tallest mountain?  
    A:
    → Fills with “Mount Everest.”

---

## Notes
- Template-Filling is strengthened significantly by pretraining on code and structured data.  
- Strongly interacts with Output Formatting and Structural Alignment circuits.  
- Failures often occur due to incorrect schema activation or slot misalignment in Middle layers.  
- Larger models exhibit more consistent and robust template inference.

---

## Related pages
- [[Circuits]]  
- [[Circuits/Output Formatting Circuit]]  
- [[Circuits/Structural Alignment Circuit]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Head Types/Output-Schema Head]]  
- [[Depth Model]]