## Summary
**Task Mode Detection** is a mechanism where the model identifies what kind of task the user intends—such as classification, reasoning, summarization, extraction, or open-ended conversation.  
It enables the model to switch processing strategies, activate specialized circuits, and configure downstream routing to match user intent.  
This mechanism forms the front end of instruction following by determining which computational pathways should be engaged.

---

## Functional Description
Task Mode Detection evaluates the structure, phrasing, and cues within the prompt to infer the user’s intended operation. It detects whether the prompt demands analysis, generation, retrieval, formatting, safety-sensitive behaviors, or other task-specific patterns, and configures downstream mechanisms accordingly.

Task Mode Detection enables:
- identifying whether a prompt requests reasoning, summarization, translation, or extraction  
- routing the prompt to the appropriate semantic or algorithmic subsystems  
- activating or suppressing circuits such as safety, formatting, or chain-of-thought  
- adapting response style and depth based on inferred task  
- distinguishing between meta-instructions and content instructions  

It relies on early attention heads that pick up instruction cues and mid-layer MLPs that map these cues to latent “task-mode” representations used by later layers.

---

## Implementation Signals

### Attention
- strong attention to meta-instruction tokens such as *explain*, *summarize*, *list*, *translate*  
- attention to delimiters or system-style markers that signal structure  
- focus on imperative phrasing or classifier-style question forms  

### MLPs
- creation of latent “mode vectors” representing task types  
- modulation of downstream pathways based on detected mode  

### Depth
Task Mode Detection primarily occurs in **Early → Middle** layers, where initial routing and instruction interpretation are established.  
See: [[Depth Model/Early]], [[Depth Model/Middle]]

---

## Evidence
Documented across models via:
- ablations reducing ability to follow instructions or change task behavior  
- activation patching restoring correct mode detection after disruption  
- probing studies discovering latent mode dimensions (e.g., reasoning mode, extraction mode)  
- circuit analyses showing early detection followed by mode-conditioned routing

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Classification mode

**Input:**  
*Identify whether the following statement is true or false: The Pacific Ocean is larger than the Atlantic Ocean.*

**Mechanism:**  
The model recognizes the classification framing and activates a decision-oriented task mode.

**Output:**  
*True.*

---

### Example 2: Summarization mode

**Input:**  
*Summarize the following passage in one sentence: The committee met to evaluate the proposal, considering budget constraints and long-term impact before reaching a conclusion.*

**Mechanism:**  
The model infers that the user requests a concise summary and switches to summarization mode.

**Output:**  
*The committee reviewed the proposal and reached a decision after considering budget and long-term effects.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Instruction & Intent** (PRIMARY) | [[Instruction Head\|Head-Types-Instruction-Head]], [[Task-Mode Head\|Head-Types-Task-Mode-Head]], [[Output-Specification Head\|Head-Types-Output-Specification-Head]] | [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]], [[Task-State MLP\|MLP-Types-Task-State-MLP]] | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]], [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]], [[Task Mode Circuit\|Circuits-Task-Mode-Circuit]] |
| **Safety** (SECONDARY) | [[Content-Detection Head\|Head-Types-Content-Detection-Head]] | [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]] | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]] |

---

## Open Questions
- How fine-grained are the task modes embedded in large models?  
- How does the model arbitrate when multiple modes are simultaneously cued?  
- How does alignment modify mode-detection boundaries?  
- Are task modes universal across architectures or model-family-specific?
