## Canonical Name
**Politeness Head**  
(also: *courtesy head*, *social-appropriateness head*, *politeness-style head*)

---

## Summary
A **Politeness Head** shapes the model’s output to ensure it remains courteous, respectful, and socially appropriate across a wide range of contexts.  
It modulates interpersonal tone by adding polite phrasing, softeners, hedges, and acknowledgments even when the user’s own tone is neutral or abrupt.  
Its defining characteristic is attention to interpersonal cues and stylistic adaptation that increases social harmony in conversation.

---

## Functional Description
A Politeness Head adjusts surface-level tone by adding or reinforcing politeness markers such as *“please”*, *“thank you”*, *“I’m happy to help”*, *“let me clarify”*, or softened phrasing. It attends to cues in the user’s message—formality, emotional state, directness—and uses them to modulate tone toward respectful and considerate communication. This head does not enforce safety rules or policy constraints; instead, it ensures that interactions remain socially smooth, minimizing friction or unintended harshness.

Key operations include:
- **Politeness cue generation:** inserts respectful markers and softeners into the residual stream.  
- **Interpersonal tone adaptation:** adjusts formality or friendliness based on user context.  
- **Rapport building:** encourages cooperative, empathetic, and professional tone.  
- **Conflict avoidance:** reduces bluntness or sharpness in prompts that might otherwise yield terse responses.

These heads typically operate late in the generation process where stylistic shaping is applied.

---

## Attention Pattern
Typical behavior:

- attention to user sentiment or formality markers  
- emphasis on turn-openers, acknowledgments, or transitional phrases  
- secondary attention to tokens indicating emotional charge or interpersonal stakes  
- diffuse attention patterns reflecting global stylistic modulation rather than token-specific logic

---

## Typical Depth Range
Politeness Heads are mainly found in:

- [[Depth Model/Late]] → [[Depth Model/Final]]

in alignment with tone-control, persona, and safety-persona components.

---

## Behavioral Examples

### Example 1: Softening a neutral request

**Input:**  
*Explain relativity.*

**Behavior:**  
The head adds polite and collaborative phrasing such as *“Sure—here’s a clear explanation…”*.

**Effect:**  
The model sounds warm and cooperative rather than blunt.

---

### Example 2: Responding to a user’s frustration politely

**Input:**  
*Why isn’t this working? Just tell me the answer.*

**Behavior:**  
The head identifies user frustration and produces a gentle, respectful tone.

**Effect:**  
The model replies with calm, polite phrasing like *“I understand this can be frustrating — here’s how to fix it.”*

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Stylistic & Persona** (PRIMARY) | [[Style Modulation\|Mechanisms-Style-Modulation]] | [[Tone Head\|Head-Types-Tone-Head]], [[Persona Head\|Head-Types-Persona-Head]] | [[Latent Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |
| **Safety** (SECONDARY) | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | [[Safety Persona Head\|Head-Types-Safety-Persona-Head]], [[Refusal Modulation Head\|Head-Types-Refusal-Modulation-Head]] | [[Safety Persona MLP\|MLP-Types-Safety-Persona-MLP]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]] |

---

## Notes
- Ensures the assistant remains socially appropriate even when the user is brusque.  
- Often co-activates with Tone Heads and Persona Heads for holistic communication style.  
- Helps maintain user rapport and reduces friction in task-oriented interactions.
