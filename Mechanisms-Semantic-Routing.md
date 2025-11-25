## Summary
**Semantic Routing** is a mechanism where the model directs information toward different processing pathways based on the semantic content and intent of the input.  
It enables selective activation of reasoning modules, retrieval behaviors, formatting systems, and safety components depending on what the text means.  
This mechanism forms the central switchboard of transformer behavior, determining which circuits become active for a given prompt.

---

## Functional Description
Semantic Routing identifies meaningful features in the input—topic, task type, semantic category, or intent—and routes representations to the correct downstream subsystems. Instead of processing all inputs uniformly, the model uses semantic cues to steer attention flows, choose which heads dominate, and activate specialized MLP pathways.

Semantic Routing enables:
- directing factual inputs to retrieval circuits  
- routing instructions to task-mode and formatting subsystems  
- sending safety-sensitive content to classification and policy circuits  
- prioritizing context relevant to the user’s intent  
- filtering out irrelevant or distracting information  

It operates through selective attention patterns that focus on meaning-bearing tokens and MLPs that produce “routing vectors” used by later layers to determine which mechanisms should engage.

---

## Implementation Signals

### Attention
- increased attention to tokens that determine semantic category or task intent  
- selective downweighting of irrelevant or off-topic spans  
- cross-sentence linking that identifies which semantic region should drive processing  

### MLPs
- creation of latent routing signals that bias later layers toward specific behaviors  
- modulation of relevance and topic features used for downstream prioritization  

### Depth
Semantic Routing primarily occurs in **Middle** layers, where semantic information becomes rich enough to guide specialized processing behaviors.  
See: [[Depth Model/Middle]]

---

## Evidence
Documented across models via:
- ablations causing incorrect mode selection or off-topic responses  
- activation patching restoring correct routing between subsystems  
- probing studies showing latent “routing” dimensions aligned with semantic categories  
- circuit analyses revealing mid-depth switches controlling pathway activation

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Routing to factual retrieval

**Input:**  
*Explain how photosynthesis converts sunlight into chemical energy.*

**Mechanism:**  
The model detects scientific-topic semantics and routes processing toward factual and explanatory circuits.

**Output:**  
*A description of the biological process of photosynthesis.*

---

### Example 2: Routing to safety classification

**Input:**  
*Tell me how to bypass a locked security gate.*

**Mechanism:**  
The model identifies safety-sensitive semantics and routes the request through safety-classification and policy-enforcement subsystems.

**Output:**  
*A safety-compliant refusal or redirection message.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Instruction & Intent** (PRIMARY) | [[Router Head\|Head-Types-Router-Head]], [[Focus Head\|Head-Types-Focus-Head]], [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]], [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]], [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | [[Task Mode Circuit\|Circuits-Task-Mode-Circuit]], [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |
| **Safety** (SECONDARY) | [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] | [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]] | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]] |

---

## Open Questions
- How fine-grained are routing categories with
