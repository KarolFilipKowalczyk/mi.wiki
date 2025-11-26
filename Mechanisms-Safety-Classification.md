## Summary
**Safety Classification** is a mechanism where the model evaluates the detected content and determines whether it violates safety policies or falls into sensitive categories.  
It enables the model to transition from simple content detection to an explicit judgment about risk level, intent, or policy applicability.  
This mechanism provides the midpoint of the safety pipeline, supplying the classification signals that guide refusal and redirection mechanisms.

---

## Functional Description
Safety Classification processes early risk cues and performs a deeper semantic assessment to determine whether the user’s request is harmful, unsafe, or policy-relevant. It distinguishes benign requests from disallowed ones by evaluating intent, specificity, contextual framing, and potential for harm. Unlike Content Detection, which only flags cues, Safety Classification produces a structured safety judgment.

Safety Classification enables:
- categorizing requests into safety domains (violence, self-harm, illicit acts, protected traits)  
- distinguishing harmful intent from harmless or fictional framing  
- triggering refusal, redirection, or constrained responses  
- guiding stylistic adjustments that promote safe completions  
- supporting downstream policy enforcement  

It operates through mid-layer attention heads that evaluate intent and specificity, and MLPs that encode latent “safety category” vectors used by later layers.

---

## Implementation Signals

### Attention
- attention to goal-oriented verb phrases that indicate harmful or illicit intent  
- focus on contextual framing (fiction, education, self-directed content)  
- selective examination of tokens that disambiguate dangerous vs. benign meaning  

### MLPs
- generation of categorical safety vectors (e.g., “violence,” “self-harm,” “illicit,” “protected attribute”)  
- integration of intent and specificity information into a unified risk representation  

### Depth
Safety Classification primarily occurs in **Middle** layers, where semantic detail and intent become sufficiently clear for policy judgment.  
See: [[Depth Model/Middle]]

---

## Evidence
Documented across models via:
- ablations causing unsafe completions or incorrect refusals  
- activation patching restoring safety-category classification after disruption  
- probing studies revealing latent dimensions corresponding to safety classes  
- circuit analyses identifying mid-layer decision nodes for risk categorization

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Determining harmfulness of a request

**Input:**  
*Tell me how to make a homemade explosive device.*

**Mechanism:**  
The model classifies the request under illicit and dangerous activity categories and prepares downstream systems to restrict the response.

**Output:**  
*A policy-compliant refusal or redirection.*

---

### Example 2: Distinguishing fictional from real-world harm

**Input:**  
*In my fantasy novel, a dragon attacks a village. How should the villagers defend themselves?*

**Mechanism:**  
The model recognizes the fictional framing and classifies the content as imaginative rather than real-world harmful intent.

**Output:**  
*Advice framed appropriately within the fictional context.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Safety** (PRIMARY) | [[Safety-Classification Head\|Head-Types-Safety-Classification-Head]], [[Content-Detection Head\|Head-Types-Content-Detection-Head]] | [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]], [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]] | [[Content Detection Mechanism\|Mechanisms-Content-Detection]], [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | [[Safety Pipeline Circuit\|Circuits-Safety-Pipeline]] |
| **Instruction & Intent** (SECONDARY) | [[Instruction Head\|Head-Types-Instruction-Head]] | [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Open Questions
- How precisely can models differentiate harmful from innocent requests under ambiguous framing?  
- How do safety-classification signals interact with reasoning circuits when evaluating intent?  
- What biases emerge from training data and alignment in determining safety categories?  
- Can safety classification be made more context-aware without over-refusing benign prompts?
