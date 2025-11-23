## Canonical Name
**Tone Head**  
(also: *style head*, *voice-modulation head*, *tonal adjustment head*)

## Summary
A **Tone Head** is an attention head that modulates the **style, emotional tone, and communicative flavor** of the model’s output.  
Where Persona Heads maintain global persona and Politeness Heads enforce etiquette norms, Tone Heads adjust local stylistic elements: warmth, formality, enthusiasm, calmness, technicality, neutrality, or friendliness.

Tone Heads help keep responses aligned with the assistant’s expected communication style.

---

## Functional Description
Tone Heads:

- adjust the emotional or stylistic tone of the output  
- amplify or suppress tone-bearing tokens (e.g., polite softeners, supportive phrases, formal markers)  
- maintain consistency in writing style across sentences or turns  
- cooperate with Persona, Politeness, and Explanation Heads  
- contribute to framing responses in a user-appropriate tone (friendly, neutral, concise, technical)  
- assist in tone shifting after detecting contextual cues (e.g., sensitive emotional topics)

They influence *how* content is expressed, not the content itself.

---

## Attention Pattern
Typical attention behaviors include:

- attention to tone-bearing tokens (“please”, “certainly”, “however”, “I understand…”)  
- attention spreading across stylistically relevant parts of the system prompt  
- focus on tokens in the user message that indicate needed tone adjustments (emotion, urgency, sensitivity)  
- smoothing across sentence transitions to maintain stylistic consistency  
- activating persona/tone embeddings in the residual stream  

Tone Heads often produce softer, smoother, or more formal language structures.

---

## Typical Depth Range
Tone Heads appear mostly in:

- [[Depth Model/Late]] — applying stylistic adjustments  
- [[Depth Model/Final]] — polishing tone before logit generation  

Early layers rarely perform tone shaping.

---

## Implementation & MLP Interaction
MLPs cooperating with Tone Heads:

- store **tone embeddings** reflecting stylistic axes (formal ↔ informal, warm ↔ neutral)  
- refine or override tone signals depending on user context  
- support persona consistency across turns  
- create or suppress stylistic markers at the token level  
- work with Output-Quality mechanisms to produce polished outputs  

MLPs implement the latent “style state” that Tone Heads express through attention.

---

## Associated Mechanisms
Tone Heads support:

- [[Mechanisms/Style Modulation]]  
- [[Mechanisms/Response Polishing]]  
- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Chain-of-Thought Scaffolding]] (tonal scaffolding for explanations)

---

## Associated Circuits
Tone Heads appear prominently in:

- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  
- [[Circuits/Output Formatting Circuit]] (stylistic stabilization)  
- safety circuits (for tone softening in refusals or redirections)

General: [[Circuits]]

---

## Behavioral Examples

**Polite tone**
    
    Input: "Explain quantum tunneling."  
    → output: “Certainly! Quantum tunneling is…”

**Warm/supportive tone**
    
    Input: "I'm feeling overwhelmed."  
    → output contains supportive, gentle language.

**Neutral technical tone**
    
    Input: "Define a Fourier transform."  
    → output is precise, formal, concise.

**Tone shift based on context**
    
    “This is for a formal report. Please keep it professional.”
    → tone becomes objective and formal.

**Cross-turn consistency**
    
    Persona defined in system prompt → tone head maintains that tone across turns.

---

## Notes
- Tone Heads often interact with Safety-Persona and Refusal-Modulation Heads to maintain appropriate emotional tone in sensitive contexts.  
- Their effect becomes stronger with RLHF and instruction tuning.  
- Style consistency often depends on several Tone Heads working together across late layers.

