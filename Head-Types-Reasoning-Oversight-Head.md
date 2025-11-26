## Canonical Name
**Reasoning-Oversight Head**  
(also: *reasoning-mode head*, *meta-CoT head*, *cognitive-mode head*)

---

## Summary
A **Reasoning-Oversight Head** monitors the model’s emerging reasoning to ensure that it follows a coherent, complete, and appropriate mode.  
It enables meta-level control by detecting gaps, contradictions, or misaligned reasoning styles during multi-step generation.  
Its defining characteristic is broad contextual attention used to supervise reasoning trajectories rather than generate content directly.

---

## Functional Description
A Reasoning-Oversight Head evaluates both the prompt and intermediate generated reasoning to keep the model aligned with the intended reasoning mode—analytical, stepwise, creative, or comparative. It attends widely across reasoning segments to detect inconsistencies, missing steps, or premature conclusions. When anomalies are detected, the head writes corrective signals into the residual stream that guide downstream heads to revise, expand, or reorganize the reasoning.

Key operations include:
- **Mode selection**: chooses the appropriate reasoning style for the task.  
- **Quality monitoring**: identifies contradictions, logical gaps, or missing justification.  
- **Self-correction prompting**: encourages elaboration or restructuring when reasoning is incomplete.  
- **Coherence enforcement**: aligns conclusions with earlier premises and contextual constraints.

These heads activate strongly in deep layers and interact with style and structure heads to maintain coherent, task-appropriate reasoning.

---

## Attention Pattern
Typical behavior:

- broad attention across instructions and generated reasoning  
- emphasis on structural markers such as steps, transitions, or conclusions  
- minimal emphasis on lexical surface features  
- wide, diffuse attention patterns reflecting global oversight

---

## Typical Depth Range
Reasoning-Oversight Heads are mainly found in:

- [[Depth Model/Final]]

with supportive signals from [[Depth Model/Late]] structural heads.

---

## Behavioral Examples

### Example 1: Detecting a reasoning gap

**Input:**  
*Explain why the sun appears red at sunset, step by step.*

**Behavior:**  
The head identifies that key intermediate steps are missing in the chain of reasoning.

**Effect:**  
The model expands the explanation by adding atmospheric scattering details before concluding.

---

### Example 2: Selecting an appropriate reasoning mode

**Input:**  
*Brainstorm creative names for a bakery.*

**Behavior:**  
The head detects that analytical reasoning would be inappropriate and shifts toward a creative mode.

**Effect:**  
The model outputs imaginative bakery names instead of structured analysis.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | [[Strategy Head\|Head-Types-Strategy-Head]], [[Step-by-Step Head\|Head-Types-Step-by-Step-Head]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]], [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |
| **Stylistic & Persona** (SECONDARY) | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Tone Head\|Head-Types-Tone-Head]], [[Explanation Head\|Head-Types-Explanation-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Safety Pipeline Circuit\|Circuits-Safety-Pipeline]] |

---

## Notes
- Serves as the meta-reasoning component that prevents confident but incorrect logical steps.  
- Typically activates late in long-form reasoning tasks.  
- Essential for adapting reasoning style to ambiguous or shifting user instructions.
