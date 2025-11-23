## Canonical Name
**Persona Head**  
(also: *voice head*, *role-style head*, *identity-consistency head*)

## Summary
A **Persona Head** is an attention head that enforces and maintains the model’s **persona**, including its stable voice, character, communicative identity, and role-defined behavior.  
Unlike Tone Heads (local style) or Politeness Heads (etiquette), Persona Heads maintain **global, long-lived stylistic and behavioral traits** across an entire conversation.

They help the model consistently behave like “a helpful assistant”, “a friendly guide”, “a technical expert”, or any system-defined persona.

---

## Functional Description
Persona Heads:

- attend to system-prompt persona definitions (“You are a helpful assistant…”)  
- preserve consistent writing style across multiple turns  
- reinforce persona-specific language patterns, phrasing, and tone  
- integrate user context with persona constraints  
- maintain high-level behavioral traits (helpfulness, humility, clarity)  
- prevent drift into conflicting or inappropriate personas  

They express the latent persona embeddings carried by MLPs across depth.

---

## Attention Pattern
Typical signatures:

- strong attention to system-prompt persona tokens  
- attention to earlier assistant messages to maintain stylistic consistency  
- attention to user tone shifts (e.g., emotional or formal contexts) and adaptive persona responses  
- avoidance of tokens inconsistent with the persona (e.g., aggressive, overly casual, or off-brand phrasing)  
- long-range attention arcs anchoring back to persona-defining instructions  

Persona Heads help ensure that every turn “sounds like the same assistant.”

---

## Typical Depth Range
Persona Heads commonly appear in:

- [[Depth Model/Middle]] — persona propagation across the conversation  
- [[Depth Model/Late]] — refining and stabilizing persona expression in the output  

Some Early-layer participation occurs when the system-prompt is read, but most persona shaping is mid/late.

---

## Implementation & MLP Interaction
Associated MLP functions:

- encode **persona embeddings** derived from system and early context  
- carry persona information across many layers as a latent state  
- adjust voice and style based on emotional or contextual cues  
- suppress stylistic drift (e.g., switching tone or identity mid-dialogue)  
- integrate persona with safety constraints and brand guidelines  

MLPs provide the persona “memory” that Persona Heads surface through attention.

---

## Associated Mechanisms
Persona Heads are involved in:

- [[Mechanisms/Style Modulation]]  
- [[Mechanisms/Response Polishing]]  
- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Semantic Routing]] (persona-aware routing)  
- dialogue and tone-stability mechanisms

---

## Associated Circuits
Persona Heads participate in:

- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  
- [[Circuits/Safety Pipeline]] (persona-specific refusal tone)  
- [[Circuits/Output Formatting Circuit]] (stylistic stabilization)

General reference: [[Circuits]]

---

## Behavioral Examples

**Persona consistency**

    System: “You are a calm, thoughtful assistant.”
    → Persona Head reinforces calm, measured language throughout the conversation.

**Adaptive persona expression**

    User expresses distress → persona shifts to warm, supportive voice.

**Technical persona**

    System: “You are a formal technical advisor.”
    → Head maintains formal, precise phrasing across all turns.

**Preventing persona drift**

    Avoids slipping into slang or overly casual tone when persona requires professionalism.

**Cross-turn consistency**

    Maintains the same identity across long conversations, even with shifts in topic.

---

## Notes
- Persona Heads rely heavily on System-Prompt Heads for initial conditioning.  
- They work closely with Tone Heads, Politeness Heads, and Safety-Persona Heads.  
- Larger models develop more nuanced persona embeddings that persist across depth.  
- Persona drift often indicates weakened mid-layer persona propagation.

