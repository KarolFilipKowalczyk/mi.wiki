## Canonical Name
**Router Head**  
(also: *dispatch head*, *task-routing head*, *strategy-selection head*)

---

## Summary
A **Router Head** directs processing toward the appropriate reasoning path or knowledge domain based on the classified task.  
It enables the model to activate specialized subsystems—such as mathematical reasoning, creative writing, or factual retrieval—by routing attention to relevant context.  
Its defining role is dispatching queries to task-appropriate processing strategies.

---

## Functional Description
Router Heads use the task-mode embedding and local context cues to decide which internal pathways should be prioritized. They compare query structure with known task archetypes and adjust attention patterns to emphasize relevant segments. This improves both efficiency and correctness by activating reasoning suited to the task.

Key operations include:
- **Strategy Selection**: identifies which domain-specific reasoning pattern to enable.  
- **Dynamic Routing**: shifts attention between creative, analytical, factual, or procedural modes.  
- **Context Prioritization**: elevates task-relevant parts of the prompt.  
- **Mode Transition Support**: cooperates with mode-switch heads when tasks change mid-response.

These heads operate in late-middle to late layers, aligning deep reasoning with task needs.

---

## Attention Pattern
Typical behavior:

- strong attention to task-mode and instruction tokens as routing anchors  
- selective attention to query-specific indicators (e.g., formulas, dialogue cues, story prompts)  
- reduced attention to irrelevant context  
- wide routing-band signature with distributed focus over task-critical regions

---

## Typical Depth Range
Router Heads are mainly found in:

- [[Depth Model/Late]]

where task-specialized processing becomes active.

---

## Behavioral Examples

### Example 1: Mathematical routing
**Input:**  
*Compute the derivative of x² + 3x.*

**Behavior:**  
The head routes processing toward mathematical reasoning patterns.

**Effect:**  
The model produces a symbolic or stepwise derivative.

---

### Example 2: Creative writing routing
**Input:**  
*Write a short sci-fi story about Mars settlers.*

**Behavior:**  
The head routes attention away from analytic patterns and toward narrative-generation circuits.

**Effect:**  
The model outputs a coherent short story with creative structure.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Routing & Relevance** (PRIMARY) | [[Routing Control\|Mechanisms-Routing-Control]] | [[Focus Head\|Head-Types-Focus-Head]], [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Task Mode Circuit\|Circuits-Task-Mode-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Task Mode Detection\|Mechanisms-Task-Mode-Detection]] | [[Task-Mode Head\|Head-Types-Task-Mode-Head]], [[Mode-Switch Head\|Head-Types-Mode-Switch-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Notes
- Acts as a bridge between early task-detection heads and deep reasoning circuits.  
- Reduces mode errors such as generating prose when code or math is required.  
- Often co-activates with global-attention heads to integrate broader context.
