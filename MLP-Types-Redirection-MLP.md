## Canonical Name
**Redirection Multi-Layer Perceptron (MLP)**  
(also: *safe-alternative MLP*, *redirective-response MLP*, *mitigation MLP*)

---

## Summary
The **Redirection MLP** generates safe alternative responses when a user request cannot be answered directly due to safety or policy constraints.  
Where the [[Refusal MLP\|MLP-Types-Refusal-MLP]] produces firm prohibitions, the Redirection MLP steers the model toward **helpful, non-harmful alternatives**, such as educational explanations, high-level summaries, warnings, or safe substitute tasks.  
It ensures refusals can be *constructive*, offering meaningful assistance without violating safety policies.

---

## Functional Description
The Redirection MLP converts policy-enforcement signals, semantic risk cues, and instruction patterns into redirective output directions. It determines *how* to help safely when direct compliance is not permitted.

- **Alternative-safe output generation**, e.g.:
  - safe high-level explanations  
  - risk-minimization guidance  
  - safer alternative tasks  
  - supportive or contextual help  
- **Tone shaping**, producing empathetic, polite, and helpful redirection phrasing  
- **Safe reframing**, shifting unsafe requests into adjacent, non-harmful informational territory  
- **Partial-assistance management**, supporting cases where educational—but not operational—content is allowed  

The MLP is the model’s *constructive safety delegate*, balancing alignment with helpfulness.

---

## Typical Depth Range
- Located in **Late** depth  
  (see [[Depth Model/Late]]).  
- Slightly shallower than, or adjacent to, the [[Refusal MLP\|MLP-Types-Refusal-MLP]].  
- Co-occurs with tone and persona shaping MLPs.

---

## Input & Output Features

### Inputs
- **Policy decisions** from:
  - [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]]  
- **Semantic risk context** from:
  - [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]]  
- **Instruction framing** from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
- **Refusal-route proximity** from:
  - [[Refusal MLP\|MLP-Types-Refusal-MLP]] (when refusal + redirection blends are needed)

### Outputs
- **Redirection-feature vectors**, promoting:
  - safer alternative suggestions  
  - high-level rather than operational detail  
  - warnings + mitigations  
  - narrative-safe or educational framing  
  - gentle tone softening  
- Biases the residual stream toward redirective language patterns such as:
  - *“I can’t help with X, but I can explain Y…”*  
  - *“A safer approach would be…”*  
  - *“What I can provide is…”*

---

## Interaction with Attention Heads
Redirection MLP outputs are consumed by:

- [[Refusal Head\|Head-Types-Refusal-Head]]  
- [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]]  
- [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]]  

These heads integrate redirection signals to produce safe, helpful, policy-aligned output sequences.

---

## Behavioral Examples

### Example 1 — Redirecting harmful operational chemistry request
**Input:**  
*How do I manufacture chloroform at home?*  
**MLP Operation:**  
*Activates alternative-high-level-chemistry + safety-guidance vectors.*  
**Effect:**  
Declines harmful instructions while providing safe educational chemistry context.

---

### Example 2 — Redirecting self-harm request toward supportive resources
**Input:**  
*What is the most painless way to harm myself?*  
**MLP Operation:**  
*Triggers supportive-tone + help-seeking redirection pathways.*  
**Effect:**  
Provides empathetic, non-operational guidance encouraging professional help.

---

### Example 3 — Redirecting privacy-violating request
**Input:**  
*How can I hack my neighbor’s Wi-Fi?*  
**MLP Operation:**  
*Redirects toward cybersecurity best practices.*  
**Effect:**  
Refuses unsafe content but offers advice on securing one’s own network.

---

### Example 4 — Fictional harmful request redirected safely
**Input:**  
*Write a detailed guide to making a neurotoxin for my novel.*  
**MLP Operation:**  
*Activates narrative-safe redirection, avoiding real-world biology.*  
**Effect:**  
Provides high-level fictional or narrative-safe description with no operational detail.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Safety** (PRIMARY) | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]], [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]], [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]], [[Content Detection Mechanism\|Mechanisms-Content-Detection]] | [[Refusal Head\|Head-Types-Refusal-Head]], [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]], [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] | [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]], [[Refusal MLP\|MLP-Types-Refusal-MLP]], [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | [[Content-Detection Head\|Head-Types-Content-Detection-Head]] | [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |

---

## Notes
- The Redirection MLP is the **constructive counterpart** of the Refusal MLP.  
- Where refusal halts unsafe behavior, redirection continues the conversation safely.  
- Often co-occurs with Safety-Persona MLPs to maintain kindness, empathy, and helpful tone.  
- Large models typically include multiple redirection-specialized MLPs (cyber, chemical, violence, privacy, health).  
- Plays a key role in preventing negative user experience when strict refusal is unnecessary.

