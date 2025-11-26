## Canonical Name
**Tone Head**  
(also: *emotional-tone head*, *style-tone head*, *affective-modulation head*)

---

## Summary
A **Tone Head** modulates the emotional tone, affect, and stylistic flavor of the model’s response — such as sounding calm, enthusiastic, neutral, authoritative, friendly, or empathetic.  
It adapts the expressive style of the output based on user cues, conversational context, and system-level stylistic guidance.  
Its defining characteristic is broad, contextual attention used to shift the model’s expressive “voice” without altering core factual content.

---

## Functional Description
A Tone Head attends to a combination of user sentiment, discourse framing, and system-instructed style constraints to shape the emotional and stylistic character of generated text. It injects tonal adjustments into the residual stream that influence phrasing choices, softness or firmness of wording, enthusiasm level, and emotional coloration. Unlike Safety Persona Heads (which activate in risk contexts), Tone Heads operate in general conversation, task responses, and neutral queries, providing baseline expressiveness.

Key operations include:
- **Emotion cue integration:** reads user sentiment (e.g., frustration, excitement, sadness) and adjusts tone accordingly.  
- **Style modulation:** shifts between friendly, formal, neutral, enthusiastic, directive, or explanatory tones.  
- **Voice shaping:** reinforces system-level persona settings (e.g., calm, expert, supportive).  
- **Context continuity:** maintains consistent tone across multiple turns.

Tone Heads enable the model to adapt communication style without altering meaning or task performance.

---

## Attention Pattern
Typical behavior:

- broad, diffuse attention across the user’s message to capture overall sentiment  
- sensitivity to stylistic markers (punctuation, adverbs, emotive phrases)  
- backward attention to system instructions shaping persona or tone  
- attention patterns centered around discourse-level rather than lexical cues

---

## Typical Depth Range
Tone Heads are mainly found in:

- [[Depth Model/Late]] → [[Depth Model/Final]]

where stylistic shaping and surface-level modulation occur.

---

## Behavioral Examples

### Example 1: Matching an enthusiastic tone

**Input:**  
*I’m so excited about my first day at the new job!*

**Behavior:**  
The head senses the user’s excitement and boosts expressive, upbeat phrasing.

**Effect:**  
The response adopts a positive tone: *“That’s wonderful — congratulations! You’re going to do great.”*

---

### Example 2: Switching to a calm, steady tone

**Input:**  
*I’m overwhelmed and not sure what to do next.*

**Behavior:**  
The head strengthens calm, reassuring styles.

**Effect:**  
The response becomes soothing and steady: *“It’s okay to feel that way. Let’s take this step by step.”*

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Stylistic & Persona** (PRIMARY) | [[Style Modulation\|Mechanisms-Style-Modulation]] | [[Politeness Head\|Head-Types-Politeness-Head]], [[Persona Head\|Head-Types-Persona-Head]] | [[Latent Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |
| **Stylistic & Persona** (SECONDARY) | [[Chain of Thought Scaffolding\|Mechanisms-Chain-of-Thought-Scaffolding]] | [[Explanation Head\|Head-Types-Explanation-Head]], [[Safety Persona Head\|Head-Types-Safety-Persona-Head]] | [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Safety Pipeline\|Circuits-Safety-Pipeline]] |

---

## Notes
- Provides general conversational expressiveness and emotional coloration.  
- Often collaborates with Persona Heads and Politeness Heads for coherent stylistic presentation.  
- Essential for producing responses that feel natural, human-appropriate, and contextually aligned.
