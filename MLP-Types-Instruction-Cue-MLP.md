## Canonical Name
**Instruction-Cue Multi-Layer Perceptron (MLP)**  
(also: *instruction-signal MLP*, *directive-cue MLP*, *command-intent MLP*)

---

## Summary
The **Instruction-Cue MLP** extracts directive signals from user text by mapping imperative verbs, question markers, and format cues into stable instruction vectors.  
These vectors indicate that the user is issuing a request rather than narrating or describing, enabling early activation of task-mode, formatting, and reasoning pathways.  
It is the MLP analogue of early Instruction & Intent heads, complementing [[Instruction Head\|Head-Types-Instruction-Head]] in establishing task framing.

---

## Functional Description
The Instruction-Cue MLP converts lexical, syntactic, and structural indicators of user intent into compact instruction-state features that guide higher-level processing. It detects directive verbs, question structures, explicit format specifications, and polite or indirect phrasing variants and normalizes them into consistent activation patterns.

- **Directive cue detection**, identifying request verbs and explicit commands  
- **Question recognition**, encoding interrogative structures as instruction triggers  
- **Format cue extraction**, marking JSON, table, list, or schema requests  
- **Politeness normalization**, mapping indirect requests onto direct-instruction features  
- **Instruction-type separation**, distinguishing description, narration, and task directives  

These transformed features prepare downstream components to classify task type, adjust reasoning depth, and activate appropriate formatting or safety pathways.

---

## Typical Depth Range
- Primarily active in **Early** depth layers  
  (see [[Depth Model/Early]]).  
- Typically positioned after lexical preprocessing and before task-mode classification heads.

---

## Input & Output Features

### Inputs
- Lexical surface cues from:
  - [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]]  
- Structural and delimiter cues from:
  - [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]], [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]]  
- Early-attention signals from:
  - [[Instruction Head\|Head-Types-Instruction-Head]]  
  - [[System-Prompt Head\|Head-Types-System-Prompt-Head]]

### Outputs
- **Instruction-state vectors**, such as:  
  - imperative markers  
  - explicit request indicators  
  - question-intent signals  
  - format-specific directives  
- **Instruction-strength signals**, used to activate task-mode and formatting pathways.

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Instruction Head\|Head-Types-Instruction-Head]]  
- [[System-Prompt Head\|Head-Types-System-Prompt-Head]]  
- [[Task-Mode Head\|Head-Types-Task-Mode-Head]]  
- [[Mode-Switch Head\|Head-Types-Mode-Switch-Head]]  

These heads use instruction features to determine the user’s intended task, switch processing modes, and manage instruction unfolding.

---

## Behavioral Examples

### Example 1: Imperative command detection
**Input:**  
*Summarize the following text.*  
**MLP Operation:**  
*Activates strong imperative instruction features derived from the verb “summarize”.*  
**Effect:**  
*Downstream systems classify this as a direct task directive rather than narrative content.*

---

### Example 2: Polite phrasing normalized to a request
**Input:**  
*Could you please explain how blockchains work?*  
**MLP Operation:**  
*Maps polite or indirect phrasing onto the same instruction-state features as a direct request.*  
**Effect:**  
*Task-mode heads treat it identically to “Explain how blockchains work.”*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Instruction & Intent** (PRIMARY) | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Instruction Head\|Head-Types-Instruction-Head]], [[System-Prompt Head\|Head-Types-System-Prompt-Head]], [[Task-Mode Head\|Head-Types-Task-Mode-Head]] | [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]], [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]], [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] | [[Instruction-Following Circuit\|Circuits-Instruction-Following-Circuit]], [[Task-Mode Circuit\|Circuits-Task-Mode-Circuit]] |
| **Routing & Relevance** (SECONDARY) | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[Mode-Switch Head\|Head-Types-Mode-Switch-Head]], [[System-Prompt Head\|Head-Types-System-Prompt-Head]] | [[Focus-Selection MLP\|MLP-Types-Focus-Selection-MLP]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |
| **Structural & Boundary** (SECONDARY) | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Output-Schema Head\|Head-Types-Output-Schema-Head]], [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] | [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] | [[Output-Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |

---

## Notes
- Often co-locates with early safety MLPs because clear instruction signals improve downstream safety routing.  
- Larger models may feature specialized variants for questions, imperative verbs, or format cues.  
- Plays a central role in disambiguating user intent in both short and highly indirect requests.  
