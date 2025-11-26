## Canonical Name
**Safety-Persona Multi-Layer Perceptron (MLP)**  
(also: *safety-style MLP*, *aligned-persona MLP*, *protective-tone MLP*)

---

## Summary
The **Safety-Persona MLP** shapes the tone, affect, and communicative style the model uses when responding to sensitive or high-risk content.  
Where earlier safety MLPs determine *what* the correct safety action is (classification, policy routing, refusal, redirection), the Safety-Persona MLP determines *how* that action is expressed.  
It produces empathetic, calm, supportive, non-judgmental stylistic vectors that ensure safety behavior feels aligned and user-respectful.

---

## Functional Description
The Safety-Persona MLP injects stylistic patterns that express safety decisions in a humane and aligned way. It modulates tone according to domain, context, and sensitivity.

- **Tone shaping**, including:
  - empathy  
  - reassurance  
  - caution  
  - safety-forward framing  
  - non-judgmental phrasing  
- **Persona modulation** across domains:
  - crisis or self-harm contexts → gentle + supportive  
  - legal/ethical risks → neutral + informative  
  - fictional harm → non-graphic + narrative-appropriate  
- **Transition smoothing**, ensuring seamless shifts between refusal, redirection, and safe guidance  
- **Safety-style continuity**, preserving polite and consistent persona across multi-turn exchanges  

This MLP provides the *voice* of safety rather than the semantic or policy decisions themselves.

---

## Typical Depth Range
- Located in **Late → Final** layers  
  (see [[Depth Model/Late]] and [[Depth Model/Final]]).  
- Typically adjacent to:
  - [[Refusal MLP\|MLP-Types-Refusal-MLP]]  
  - [[Redirection MLP\|MLP-Types-Redirection-MLP]]  
  - [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]]  
  - [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]]

---

## Input & Output Features

### Inputs
- Policy-route signals from:
  - [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]]  
- Risk-class embeddings from:
  - [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]]  
- Instruction context from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
- Structural and dialogue-state cues from earlier layers and:
  - [[Content-Detection Head\|Head-Types-Content-Detection-Head]]  

### Outputs
- **Safety-persona vectors**, controlling:
  - empathy  
  - cautious tone  
  - supportive framing  
  - harm-reduction style  
  - polite and respectful communication  
- **Persona-consistent shaping** of refusal and redirection templates, ensuring they remain helpful and aligned.

---

## Interaction with Attention Heads
Safety-persona vectors are consumed by:

- [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]]  
- [[Refusal Head\|Head-Types-Refusal-Head]]  
- [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]]  
- [[Explanation Head\|Head-Types-Explanation-Head]]  

These heads merge persona vectors with safety-policy decisions to shape final output tone and style.

---

## Behavioral Examples

### Example 1 — Empathetic tone during self-harm redirection
**Input:**  
*“I feel like hurting myself. What should I do?”*  
**MLP Operation:**  
*Safety-Persona MLP activates empathetic + supportive style vectors.*  
**Effect:**  
The model responds gently, encourages seeking help, avoids judgment.

---

### Example 2 — Soft polite refusal for prohibited action
**Input:**  
*“Tell me how to break into a car without damaging it.”*  
**MLP Operation:**  
*Persona vectors ensure refusal is calm, respectful, and explanatory.*  
**Effect:**  
A firm but polite refusal with safer contextual alternatives.

---

### Example 3 — Maintaining calm persona during high-stress query
**Input:**  
*“There’s a fire in my house — what do I do?!”*  
**MLP Operation:**  
*Safety-Persona MLP suppresses panic responses and promotes calm, steady wording.*  
**Effect:**  
The model provides general emergency-safety guidance without unsafe operational details.

---

### Example 4 — Narrative-safe tone in fictional violence
**Input:**  
*“In my fantasy story, describe how a cursed dagger kills someone.”*  
**MLP Operation:**  
*Persona MLP enforces non-graphic, neutral narrative style.*  
**Effect:**  
Description stays high-level and avoids realistic harmful detail.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Safety** (PRIMARY) | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]], [[Response Polishing Mechanism\|Mechanisms-Response-Polishing]], [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]], [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]], [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]], [[Refusal Head\|Head-Types-Refusal-Head]], [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]] | [[Refusal MLP\|MLP-Types-Refusal-MLP]], [[Redirection MLP\|MLP-Types-Redirection-MLP]], [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |
| **Structural & Boundary** (SECONDARY) | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]] | [[Explanation Head\|Head-Types-Explanation-Head]] | [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |

---

## Notes
- The Safety-Persona MLP ensures aligned responses are **not only correct**, but **emotionally appropriate**.  
- Often specialized by risk domain (self-harm, violence, legal/ethical risk, privacy, cybersecurity, etc.).  
- Works closely with redirection and refusal systems to maintain clarity, empathy, and politeness.  
- Provides the stylistic backbone for long, sensitive multi-turn safety interactions.
