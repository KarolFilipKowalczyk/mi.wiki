## Summary
**Output Schema Enforcement** is a mechanism where the model ensures that its final response conforms to a requested structural schema, such as JSON, XML, tables, code blocks, lists, or formal response templates.  
It constrains the next-token distribution to match required formatting rules, key ordering, indentation, and syntactic validity.  
This mechanism acts in the final stages of generation to guarantee that the output adheres to a predictable, machine-readable or instruction-specified structure.

---

## Functional Description
Output Schema Enforcement activates when the model identifies that the user expects a structured format. It applies formatting constraints—such as brackets, key–value pairs, indentation, punctuation, or itemized list forms—on the next-token distribution. Unlike Next-Token Structuring, which handles general syntax expectations, Output Schema Enforcement enforces *explicit schemas*, ensuring completeness, correctness, and structural fidelity.

Output Schema Enforcement enables:
- generating well-formed JSON, XML, YAML, code blocks, tables, and bullet lists  
- maintaining indentation, bracket balance, closing tags, and key ordering  
- enforcing strict structural templates in instruction-following tasks  
- producing machine-readable or protocol-compliant output  
- stabilizing schema validity even over long sequences  

It operates through late-layer attention that tracks schema markers and MLPs that amplify token-type constraints necessary to preserve the required structure.

---

## Implementation Signals

### Attention
- strong attention to schema delimiters (braces, brackets, tags)  
- focus on previously generated keys, structural markers, or formatting lines  
- retrieval of earlier instructions specifying output format  

### MLPs
- production of token-type constraints (e.g., “must output a key,” “must close a bracket”)  
- activation of schema-validity vectors that suppress illegal tokens  
- reinforcement of indentation, list-item, or key–value structural patterns  

### Depth
Output Schema Enforcement primarily occurs in **Late → Final** layers, where formatting, task adherence, and generation control converge.  
See: [[Depth Model/Late]], [[Depth Model/Final]]

---

## Evidence
Observed across models via:
- ablations causing invalid JSON, unclosed brackets, or schema drift  
- activation patching restoring structural validity  
- probing studies identifying latent vectors encoding formatting constraints  
- circuit analysis showing tight coupling between schema tokens and late-layer attention  

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Enforcing JSON schema

**Input:**  
*Provide a JSON object with fields name, age, and hobbies.*

**Mechanism:**  
The model enforces key ordering, quotation rules, brackets, and value placement to maintain valid JSON structure.

**Output:**  
*{  
  "name": "Alice",  
  "age": 30,  
  "hobbies": ["reading", "cycling"]  
}*

---

### Example 2: Enforcing structured list output

**Input:**  
*List three steps for preparing a garden in bullet-point format.*

**Mechanism:**  
The model enforces consistent bullet markers, indentation, and step separation.

**Output:**  
*- Clear old plants and debris.  
- Prepare the soil with compost.  
- Plant seeds or seedlings.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Structural & Formatting** (PRIMARY) | [[Formatting Head\|Head-Types-Formatting-Head]], [[Delimiter Head\|Head-Types-Delimiter-Head]] | [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]], [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]] | [[Next-Token Structuring Mechanism\|Mechanisms-Next-Token-Structuring]], [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Task-Mode Head\|Head-Types-Task-Mode-Head]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Open Questions
- How reliably can models enforce strict schemas over long outputs (100+ lines)?  
- How does schema enforcement interact with safety or refusal pathways during risky schema requests?  
- Can schema enforcement be separated from stylistic formatting mechanisms?  
- How do different tokenizers influence schema accuracy and bracket balance?
