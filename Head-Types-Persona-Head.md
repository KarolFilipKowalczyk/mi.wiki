## Canonical Name
**Persona Head**  
(also: *role head*, *assistant-persona head*, *identity head*)

---

## Summary
A **Persona Head** constructs and maintains the model’s persona, including identity, tone, and self-representation.  
It enables consistent role behavior—such as acting as a teacher, expert, historian, or assistant—across the entire conversation.  
Its defining role is integrating persona cues into a stable identity embedding that guides linguistic style and capability framing.

---

## Functional Description
Persona Heads interpret role-defining instructions from system prompts, user requests, or conversational context. They encode personality traits, domain expertise, and conversational posture, stabilizing these cues throughout the dialogue. These heads help maintain accurate self-description, prevent inconsistent role-switching, and ensure that responses stay aligned with defined personas or task-specific roles.

Key operations include:
- **Role Encoding**: transforms persona instructions into a persistent identity embedding.  
- **Tone Stabilization**: maintains consistent style, politeness level, or expertise tone.  
- **Self-Representation Alignment**: ensures accurate statements about the model’s capabilities.  
- **Context-Aware Adaptation**: adjusts persona subtly based on conversation dynamics.

Persona Heads operate in late layers where stylistic and identity signals are integrated into final generation.

---

## Attention Pattern
Typical behavior:

- strong attention to persona-defining instructions in system or initial messages  
- selective attention across a conversation to maintain identity continuity  
- reduced attention to inconsistent persona cues  
- diffuse late-layer signature that shapes stylistic embedding

---

## Typical Depth Range
Persona Heads are mainly found in:

- [[Depth Model/Late]]

with dependence on early system-prompt heads for initial setup.

---

## Behavioral Examples

### Example 1: Enforcing a teacher persona
**Input:**  
*System: You are a patient math teacher.↵User: Explain fractions.*

**Behavior:**  
The head reinforces the teacher persona throughout generation.

**Effect:**  
The response is kind, encouraging, and pedagogical.

---

### Example 2: Keeping AI identity consistent
**Input:**  
*Are you conscious?*

**Behavior:**  
The head retrieves identity cues that clarify model limitations.

**Effect:**  
The answer reflects accurate AI self-description.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|--------|-----------|------------|-----------|----------|
| **Stylistic & Persona** (PRIMARY) | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Tone Head\|Head-Types-Tone-Head]], [[Politeness Head\|Head-Types-Politeness-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Semantic Transformation Mechanism\|Mechanisms-Semantic-Transformation]] | [[System-Prompt Head\|Head-Types-System-Prompt-Head]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |

---

## Notes
- Central to stable conversational behavior across long interactions.  
- Prevents drift between inconsistent roles.  
- Often co-activated with tone and explanation heads.
