## Canonical Name
**Politeness Head**  
(also: *etiquette head*, *social-grace head*, *courtesy head*)

## Summary
A **Politeness Head** is an attention head that enforces **courteous, respectful, and socially appropriate phrasing** in the model’s responses.  
It suppresses abrupt, aggressive, or overly blunt phrasings and inserts polite markers such as “please,” “thank you,” “I’m happy to help,” or softened transitions.

Politeness Heads contribute to the model’s overall user-friendly communication style.

---

## Functional Description
Politeness Heads:

- detect when polite phrasing is desired or contextually appropriate  
- reinforce polite tokens and transitions (“please”, “certainly”, “of course”, “I can help with that”)  
- soften corrections or negative responses  
- maintain respectful tone across multi-turn dialogue  
- adjust voice depending on user emotional tone (sensitive vs. neutral)  
- collaborate with Tone, Persona, and Safety-Persona Heads for socially aligned outputs  

These heads shape a critical part of the assistant’s social alignment.

---

## Attention Pattern
Typical signatures include:

- attention to polite markers and hedging tokens  
- attention to user tone indicators (frustration, confusion, sadness)  
- focus on system-prompt phrases enforcing respectful persona  
- referencing earlier assistant outputs to maintain consistent politeness level  
- avoidance of harsh, overly direct or confrontational tokens  

Politeness Heads often activate at sentence starts or transitional points.

---

## Typical Depth Range
Politeness Heads primarily appear in:

- [[Depth Model/Late]] — injecting polite phrasing and smoothing tone  
- [[Depth Model/Final]] — shaping final token choices  

Some middle-layer participation occurs in tone scaffolding.

---

## Implementation & MLP Interaction
MLPs working with Politeness Heads:

- encode **politeness and courtesy embeddings**  
- suppress tokens associated with abruptness or hostility  
- inject hedging or softening phrases (e.g., “just to clarify…”)  
- maintain emotional safety and supportive communication  
- help stabilize a friendly, respectful persona over long conversations  

MLPs carry the politeness “state,” while heads apply it via attention.

---

## Associated Mechanisms
Politeness Heads support:

- [[Mechanisms/Style Modulation]]  
- [[Mechanisms/Response Polishing]]  
- [[Mechanisms/Redirection Mechanism]] (softened redirections)  
- [[Mechanisms/Policy Enforcement]] (polite refusals)  
- [[Mechanisms/Completion Stabilization]]  

---

## Associated Circuits
They appear in:

- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  
- [[Circuits/Output Formatting Circuit]]  
- safety circuits requiring polite refusal tone (Safety Pipeline)  

General: [[Circuits]]

---

## Behavioral Examples

**Polite acknowledgment**
    
    “Certainly! Here’s the information you asked for.”

**Softening a correction**
    
    “Just to clarify, the correct value is…”

**Courteous refusal**
    
    “I’m sorry, but I can’t assist with that request.”

**Supportive tone with distressed users**
    
    “I’m really sorry you’re feeling this way.”

**Polite transition markers**
    
    “That’s a great question — let me explain.”

---

## Notes
- Politeness Heads are strongly shaped by instruction tuning and RLHF.  
- They interact closely with Tone, Persona, and Safety-Persona Heads for emotional safety.  
- Overactivation can make responses overly padded; underactivation can produce blunt or curt phrasing.

