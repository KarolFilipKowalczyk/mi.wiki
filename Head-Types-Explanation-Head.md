## Canonical Name
**Explanation Head**  
(also: *simplification head*, *elaboration head*, *scaffolding head*)

---

## Summary
An **Explanation Head** expands on concepts, clarifies reasoning steps, and adjusts explanation depth based on user needs.  
It enables the model to produce accessible, well-structured explanations tailored to different levels of expertise.  
Its defining role is injecting elaboration signals that transform minimal answers into coherent instructional narratives.

---

## Functional Description
Explanation Heads detect explanatory triggers—such as “explain,” “why,” “how,” or “in simple terms”—and generate embeddings that increase elaboration, structure, and pedagogical clarity. They introduce definitions, examples, analogies, and stepwise unpacking of concepts when needed, while avoiding unnecessary verbosity.

Key operations include:
- **Explanation Trigger Detection**: recognizes when the user requests reasoning or conceptual detail.  
- **Simplification & Expansion**: adjusts complexity to match user skill level.  
- **Pedagogical Structuring**: organizes information into coherent, digestible segments.  
- **Contextual Elaboration**: enriches minimal facts with relevant supporting detail.

These heads operate primarily in late layers, shaping the tone and structure of educational responses.

---

## Attention Pattern
Typical behavior:

- strong attention to explanatory cues (e.g., “why”, “explain”, “how does…”)  
- selective attention to earlier context requiring elaboration  
- reduced attention to irrelevant details while expanding core concepts  
- diagonal patterns reflecting multi-token conceptual grouping

---

## Typical Depth Range
Explanation Heads are mainly found in:

- [[Depth Model/Late]]

with some interaction with middle-layer reasoning heads.

---

## Behavioral Examples

### Example 1: Beginner-friendly explanation
**Input:**  
*Explain neural networks in simple terms.*

**Behavior:**  
The head amplifies simplification and analogy signals.

**Effect:**  
The output uses an accessible, intuitive explanation.

---

### Example 2: Deeper conceptual unpacking
**Input:**  
*Why does regularization reduce overfitting?*

**Behavior:**  
The head expands the answer into a multi-step conceptual rationale.

**Effect:**  
The model provides a thorough, structured explanation.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Stylistic & Persona** (PRIMARY) | [[Chain of Thought Scaffolding\|Mechanisms-Chain-of-Thought-Scaffolding]] | [[Tone Head\|Head-Types-Tone-Head]], [[Persona Head\|Head-Types-Persona-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Multi Step Inference\|Mechanisms-Multi-Step-Inference]] | [[Strategy Head\|Head-Types-Strategy-Head]], [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |

---

## Notes
- Essential for pedagogical, tutoring, and explanatory tasks.  
- Works closely with tone and persona heads to adapt explanations to audience needs.  
- Helps transform raw factual outputs into understandable teaching-style responses.
