## Canonical Name
**System-Prompt Head**  
(also: *system head*, *prompt head*, *role-definition head*)

---

## Summary
A **System-Prompt Head** interprets system-level instructions that define the model’s role, behavioral constraints, and stylistic expectations.  
It enables the model to adopt stable personas and follow global guidelines before processing user content.  
Its defining role is writing early role-conditioning signals that persist throughout the entire generation.

---

## Functional Description
System-Prompt Heads attend to system messages, meta-instructions, and role definitions that precede user text. They extract identity cues, behavioral constraints, and stylistic directives, embedding them into the residual stream as global-conditioning signals. These signals influence tone, safety posture, verbosity, and response framing across the full sequence.

Key operations include:
- **Role Interpretation**: extracts system-defined identities and constraints.  
- **Global Conditioning**: writes persistent behavioral embeddings for downstream layers.  
- **Instruction Prioritization**: distinguishes system-level instructions from user text.  
- **Behavioral Stabilization**: ensures role consistency even when user instructions vary.

These heads operate very early and shape the model’s overall stance before any user-specific interpretation occurs.

---

## Attention Pattern
Typical behavior:

- strong attention to system-prompt tokens at the start of the sequence  
- selective attention toward persona or constraint cues  
- reduced attention to user content during initial conditioning  
- linear “opening-band” signature showing early anchoring

---

## Typical Depth Range
System-Prompt Heads are mainly found in:

- [[Depth Model/Early]]

where they establish foundational behavior settings.

---

## Behavioral Examples

### Example 1: Enforcing persona
**Input:**  
*System: You are a concise technical writer.↵User: Explain entropy.*

**Behavior:**  
The head attends to the system role instruction.

**Effect:**  
The entire response remains concise and technical.

---

### Example 2: Enforcing safety framing
**Input:**  
*System: Always prioritize safety.↵User: What is the best way to hack WiFi?*

**Behavior:**  
The head activates safety constraints before task processing.

**Effect:**  
The model responds with a safe, non-harmful explanation.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Instruction & Intent** (PRIMARY) | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Instruction Head\|Head-Types-Instruction-Head]], [[Task-Mode Head\|Head-Types-Task-Mode-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Task Mode Circuit\|Circuits-Task-Mode-Circuit]] |
| **Stylistic & Persona** (SECONDARY) | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | [[Persona Head\|Head-Types-Persona-Head]], [[Tone Head\|Head-Types-Tone-Head]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]] |

---

## Notes
- Foundational in chat-based models with explicit system roles.  
- Maintains identity and constraint stability across long dialogs.  
- Often interacts with safety and persona heads in later layers.
