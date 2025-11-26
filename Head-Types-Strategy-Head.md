## Canonical Name
**Strategy Head**  
(also: *planning head*, *approach-selection head*, *task-structuring head*)

---

## Summary
A **Strategy Head** identifies the structural demands of a task and selects an appropriate approach for organizing the response.  
It enables adaptive reasoning by shifting between planning, outlining, summarization, or analytical framing based on user instructions.  
Its defining characteristic is selective attention to task-shaping cues that determine how reasoning should be structured.

---

## Functional Description
A Strategy Head interprets the prompt to determine which reasoning pattern—planning, decomposition, enumeration, or conceptual framing—is most appropriate. It attends to directive terms such as *plan*, *outline*, *steps*, *summarize*, or tokens indicating multi-part structure. Based on these cues, it writes high-level organizational signals into the residual stream that guide downstream heads toward a coherent response format.

Key operations include:
- **Task-structure detection**: identifies prompts requiring planning or structured decomposition.  
- **Approach selection**: biases the model toward the most suitable reasoning architecture.  
- **Complexity assessment**: detects multi-part questions or transitions within the prompt.  
- **Strategy shifting**: adapts the structural plan when user instructions change mid-prompt.

These heads operate over long spans of the prompt and coordinate with late-layer formatting and reasoning heads.

---

## Attention Pattern
Typical behavior:

- strong attention to task-directive tokens (e.g., *plan*, *steps*, *outline*)  
- emphasis on clauses that signal multi-part structure  
- broad attention across the prompt to capture global constraints  
- diffuse diagonal patterns reflecting high-level structural integration

---

## Typical Depth Range
Strategy Heads are mainly found in:

- [[Depth Model/Late]]

with support from earlier [[Depth Model/Middle]] reasoning primitives.

---

## Behavioral Examples

### Example 1: Planning a multi-step task

**Input:**  
*Plan a machine learning project for predicting customer churn.*

**Behavior:**  
The head attends to *plan* and *project*, identifying that a structured, multi-stage response is required.

**Effect:**  
The model generates an organized plan rather than a free-form explanation.

---

### Example 2: Switching strategies mid-prompt

**Input:**  
*Explain the concept briefly, then outline the key steps.*

**Behavior:**  
The head detects the shift from explanation to outline and adjusts the structural plan.

**Effect:**  
The model first provides a short explanation, then transitions into a step-based list.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]], [[Step-by-Step Head\|Head-Types-Step-by-Step-Head]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]], [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |
| **Stylistic & Persona** (SECONDARY) | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Tone Head\|Head-Types-Tone-Head]], [[Persona Head\|Head-Types-Persona-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Notes
- Acts as the bridge between instruction interpretation and reasoning execution.  
- Co-activates with reasoning-oversight heads in multi-part tasks.  
- Essential for aligning response structure to user intent.
