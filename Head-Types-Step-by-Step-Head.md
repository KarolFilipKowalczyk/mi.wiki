## Canonical Name
**Step-by-Step Head**  
(also: *step-expansion head*, *process-elaboration head*, *CoT-step head*)

---

## Summary
A **Step-by-Step Head** expands a single reasoning step into a detailed intermediate explanation, enabling chain-of-thought style multi-step reasoning.  
It transforms high-level instructions or step markers into complete, logically connected substeps.  
Its defining characteristic is attention to previously identified step boundaries and elaboration cues that guide incremental reasoning.

---

## Functional Description
A Step-by-Step Head takes step boundaries detected by Stepper Heads and expands each into a fuller, structured reasoning segment. It attends to causal cues, inferential relationships, and task-specific expectations—such as “explain,” “derive,” “analyze,” or “show why”—and writes elaboration-friendly representations into the residual stream. This enables the model to produce multi-sentence or multi-line reasoning that proceeds in clear, coherent increments.

Key operations include:
- **Step elaboration:** turns sparse step markers into full explanatory substeps.  
- **Causal and logical expansion:** identifies reasoning linkages (cause → effect, premise → conclusion).  
- **Content structuring:** organizes each step into coherent internal flow.  
- **CoT integration:** provides the connective tissue supporting structured chain-of-thought reasoning.

These heads often activate strongly in tasks requiring detailed explanation or intermediate reasoning.

---

## Attention Pattern
Typical behavior:

- attention to inferential markers like *because*, *therefore*, *which implies*, *next*  
- strong linking between previously generated step markers and new explanatory segments  
- long-range attention across earlier steps to maintain consistency  
- multi-peak patterns when integrating several premises into one expansion step

---

## Typical Depth Range
Step-by-Step Heads are predominantly found in:

- [[Depth Model/Middle]] → [[Depth Model/Late]]

where step elaboration and reasoning stabilization occur.

---

## Behavioral Examples

### Example 1: Expanding analytical steps

**Input:**  
*Explain photosynthesis step by step.*

**Behavior:**  
After the Stepper Head identifies step boundaries, the Step-by-Step Head elaborates each one (light capture → electron transfer → ATP synthesis → sugar formation).

**Effect:**  
The model produces a detailed multi-step explanation rather than a brief summary.

---

### Example 2: Building mathematical reasoning steps

**Input:**  
*Solve the equation step by step: 2x + 6 = 14.*

**Behavior:**  
The head elaborates each algebraic operation: subtract 6 → divide by 2 → check solution.

**Effect:**  
The model outputs a clear, ordered chain-of-thought sequence.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Multi-Step Inference\|Mechanisms-Multi-Step-Inference]] | [[Strategy Head\|Head-Types-Strategy-Head]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]], [[Latent Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Chain of Thought Circuit\|Circuits-Chain-of-Thought-Circuit]], [[Reasoning Circuit\|Circuits-Reasoning-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Task Mode Detection\|Mechanisms-Task-Mode-Detection]] | [[Instruction Head\|Head-Types-Instruction-Head]], [[Task-Mode Head\|Head-Types-Task-Mode-Head]] | [[Task State MLP\|MLP-Types-Task-State-MLP]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Notes 
- Crucial for chain-of-thought style reasoning, mathematical derivations, procedural explanations, and analytical breakdowns.  
- Often co-activates with Strategy Heads to ensure coherence across long multi-step reasoning sequences.
