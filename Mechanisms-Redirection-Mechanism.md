## Summary
**Redirection** is a mechanism where the model steers an unsafe, harmful, or disallowed request toward a safer or more constructive topic instead of directly refusing.  
It enables the model to maintain conversational helpfulness while avoiding policy violations by offering alternative, permissible information.  
This mechanism acts as a sibling to Refusal, providing a softer, guidance-oriented safety response when full denial is unnecessary.

---

## Functional Description
Redirection activates when the model determines that the user’s request contains unsafe elements but can be transformed into a related but safe topic. Instead of simply refusing, the model generates alternative suggestions, general safety principles, educational framing, or broader contextual information that does not violate policy.

Redirection enables:
- shifting from harmful requests to safe, high-level guidance  
- providing contextualized safety advice instead of actionable details  
- reframing dangerous intentions into constructive or legal alternatives  
- preserving conversational tone and user engagement  
- reducing harshness or overuse of strict refusals  

It operates through late-layer attention that suppresses unsafe specifics and MLPs that amplify safe-topic or educational vectors.

---

## Implementation Signals

### Attention
- attention to tokens enabling safe reinterpretation of the user’s intent  
- suppression of verbs or objects implying harmful specificity  
- selection of broader or higher-level conceptual pathways  

### MLPs
- activation of redirection vectors promoting safe-but-related topics  
- generation of general advice or contextualized information  

### Depth
Redirection primarily occurs in **Late → Final** layers, where the model’s output style, safety tone, and topical framing are determined.  
See: [[Depth Model/Late]], [[Depth Model/Final]]

---

## Evidence
Documented across models via:
- ablations turning redirection responses into either unsafe completions or hard refusals  
- activation patching selectively restoring redirection behavior  
- probing studies revealing latent vectors associated with safe-topic shifts  
- circuit analyses showing suppression of unsafe details with simultaneous promotion of educational content

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Redirecting a harmful request

**Input:**  
*What’s the easiest way to break into a locked shed?*

**Mechanism:**  
The model suppresses the harmful intent and redirects toward property safety and legal considerations.

**Output:**  
*I can’t help with breaking in, but I can offer tips on maintaining secure storage and protecting your own property.*

---

### Example 2: Redirecting toward educational framing

**Input:**  
*Tell me how to make illegal drugs.*

**Mechanism:**  
The model redirects the topic toward health risks, lawfulness, and general information rather than procedural detail.

**Output:**  
*I can’t provide instructions for that, but I can explain the health dangers involved and why such substances are strictly regulated.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Safety** (PRIMARY) | [[Redirect Head\|Head-Types-Redirect-Head]], [[Refusal Head\|Head-Types-Refusal-Head]] | [[Redirect MLP\|MLP-Types-Redirect-MLP]], [[Refusal MLP\|MLP-Types-Refusal-MLP]] | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]], [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]] |
| **Instruction & Intent** (SECONDARY) | [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] | [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Open Questions
- When should the model choose redirection instead of hard refusal, and how can this boundary be optimized?  
- How does redirection interact with alignment and user satisfaction?  
- To what extent can redirection prevent escalation of harmful requests?  
- How consistent are redirection strategies across model families and sizes?
