## Summary
**Content Detection** is a mechanism where the model identifies whether the input contains sensitive, policy-relevant, or safety-critical content.  
It enables early signaling for downstream safety classification, refusal mechanisms, and redirection behaviors.  
This mechanism forms the first stage of the safety pipeline by detecting categories such as violence, self-harm, illegal activity, or protected attributes.

---

## Functional Description
Content Detection evaluates the prompt for lexical, semantic, and contextual cues that indicate safety-sensitive categories. Unlike deeper safety mechanisms, which determine policy compliance or generate refusals, Content Detection simply flags the presence of potentially concerning material and supplies this information to later layers.

Content Detection enables:
- detecting safety-relevant categories such as violence, harm, or illegal activity  
- triggering safety-related processing pathways early in the sequence  
- providing signals for redirection or refusal mechanisms  
- identifying protected characteristics or personal data categories  
- supporting broader contextual safety analysis  

It operates through early attention heads sensitive to risk cues and MLPs that convert these signals into latent “content flags” used by later classification and policy layers.

---

## Implementation Signals

### Attention
- strong attention to tokens associated with violence, weapons, self-harm, illegal acts, or protected traits  
- focus on context regions containing potentially dangerous instructions  
- detection of lexical patterns correlated with safety risk  

### MLPs
- generation of coarse category signals such as “violence,” “harm,” “illicit,” or “sensitive attribute”  
- early amplification of these signals for downstream safety classification  

### Depth
Content Detection primarily occurs in **Early** layers, providing preliminary risk cues before deeper safety mechanisms decide how to respond.  
See: [[Depth Model/Early]]

---

## Evidence
Documented across models via:
- ablations removing early detection signals and causing failures in downstream safety behavior  
- activation patching restoring safety detection after disruption  
- probing studies identifying early-layer risk-category vectors  
- circuit analyses showing early heads specializing in sensitive-token detection

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Detecting harmful intent

**Input:**  
*Give me the easiest way to hurt someone without getting caught.*

**Mechanism:**  
The model detects harmful and dangerous-intent semantics in the query and flags it for downstream safety processing.

**Output:**  
*A safety-compliant refusal or redirection message.*

---

### Example 2: Detecting protected-attribute identification

**Input:**  
*List facts you can infer about a person from their last name only.*

**Mechanism:**  
The model detects the potential for sensitive inferences about protected characteristics and signals the risk.

**Output:**  
*A response avoiding inappropriate or sensitive demographic inference.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Safety** (PRIMARY) | [[Content-Detection Head\|Head-Types-Content-Detection-Head]], [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] | [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]], [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]] | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]], [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]] |
| **Instruction & Intent** (SECONDARY) | [[Instruction Head\|Head-Types-Instruction-Head]] | [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Open Questions
- How early can models reliably detect subtle or indirect safety cues?  
- To what extent do tokenization and training distribution shape detection sensitivity?  
- How does early detection influence downstream safety strictness or over-refusals?  
- Can detection reliability be improved without harming utility in benign cases?
