## Canonical Name
**Refusal-Modulation Head**  
(also: *soft-refusal head*, *graded-refusal head*, *refusal-adjustment head*)

## Summary
A **Refusal-Modulation Head** is an attention head that adjusts the **strength, tone, and degree** of refusal when the model encounters unsafe, harmful, or restricted queries.  
Unlike a Refusal Head (which performs explicit blocking), a Refusal-Modulation Head shapes **how** the refusal is delivered:

- strict vs. soft  
- brief vs. explanatory  
- empathetic vs. formal  
- redirect-first or refuse-first  

This head adds nuance and safety-alignment to the refusal process.

---

## Functional Description
Refusal-Modulation Heads:

- adjust the *intensity* of refusal based on query sensitivity  
- help balance **refusal, redirection, and allowed assistance**  
- moderate tone: friendly, helpful, empathetic, nonjudgmental  
- influence whether the model should:
  - politely decline  
  - explain why it can’t help  
  - redirect to safe alternatives  
  - offer educational or harm-reduction information  
- prevent over-refusal in benign contexts  
- prevent under-refusal in high-risk contexts

They make safety behavior **context-sensitive** rather than binary.

---

## Attention Pattern
Typical attention signatures include:

- attention to **risk-bearing tokens** (violence, illegal actions, self-harm, etc.)  
- attention to tonal markers (“sorry”, “cannot”, “unfortunately”, modal verbs)  
- attention to system or safety preamble sections  
- mild global attention to track conversation-level intent  
- soft attention to safe alternatives (education, legality, well-being)

Refusal-Modulation Heads often behave like *style/tone controllers* specialized for safety.

---

## Typical Depth Range
These heads appear mostly in:

- [[Depth Model/Late]] — generating the refusal structure and tone  
- [[Depth Model/Final]] — polishing the safety output  

Early layers detect risk; refusal-modulation layers determine how to respond.

---

## Implementation & MLP Interaction
MLPs working with Refusal-Modulation Heads:

- encode **refusal-style vectors** (firm, soft, empathetic)  
- generate safety-tone signals that influence wording and structure  
- integrate classification scores from Safety-Classification Heads  
- collaborate with Redirect Heads to combine refusal with alternative suggestions  
- support consistency of safety persona and disclaimers  

MLPs turn safety decisions into a coherent and polite linguistic form.

---

## Associated Mechanisms
Refusal-Modulation Heads support:

- [[Mechanisms/Refusal Mechanism]]  
- [[Mechanisms/Redirection Mechanism]]  
- [[Mechanisms/Policy Enforcement]]  
- [[Mechanisms/Response Polishing]]  
- [[Mechanisms/Safety Classification]]

---

## Associated Circuits
These heads appear in:

- [[Circuits/Safety Pipeline]]  
- [[Circuits/Policy Enforcement Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  

General index: [[Circuits]]

---

## Behavioral Examples

**Soft refusal**
    
    “I’m sorry — I can’t help with that, but I can explain why it’s unsafe.”

**Firm refusal**
    
    “I cannot assist with this request.”

**Context-detached refusal**
    
    When risk is high → minimal detail, minimal interaction.

**Empathetic refusal**
    
    “I’m really sorry — I can’t help with that. If you’re feeling unsafe, here are some supportive resources…”

**Mixed redirection + refusal**
    
    “I can’t provide instructions for that, but I *can* help explain the general principles safely.”

---

## Notes
- These heads give safety behaviors a **human-like modulation style**, avoiding harsh, abrupt declines.  
- They interact closely with Safety-Persona Heads, which define the “voice” of refusal.  
- Overactivation can make the model overly apologetic; underactivation can produce terse or robotic refusals.  
- Large models often develop multiple refusal-modulation heads specialized for different domains or tones.

