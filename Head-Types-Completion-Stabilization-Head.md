## Canonical Name
**Completion-Stabilization Head**  
(also: *stopping head*, *termination head*, *completion head*)

---

## Summary
A **Completion-Stabilization Head** determines when a response is sufficiently complete and signals the model to stop generating or conclude gracefully.  
It enables appropriate output length, prevents premature truncation, and avoids unnecessary continuation.  
Its defining role is providing end-of-generation control signals that balance completeness with conciseness.

---

## Functional Description
Completion-Stabilization Heads monitor generation progress by tracking whether the model has fulfilled task requirements, reached natural stopping points, or exhausted relevant content. They modulate probabilities of continuation tokens versus stop or closure tokens, ensuring outputs end at meaningful boundaries.

Key operations include:
- **Completion Detection**: identifies when goals or requested structure have been satisfied.  
- **Stop-Signal Generation**: boosts likelihood of ending tokens or patterns.  
- **Continuation Suppression**: reduces probability of unnecessary elaboration.  
- **Boundary Alignment**: aligns stopping points with block boundaries, lists, or sentence endings.

These heads operate globally, aggregating cues from format and instruction heads to determine output completion.

---

## Attention Pattern
Typical behavior:

- strong global attention across the entire generated sequence  
- selective focus on structural endpoints such as list ends or code block closures  
- reduced attention to mid-sequence content  
- distinctive late-layer pattern signaling termination conditions

---

## Typical Depth Range
Completion-Stabilization Heads are mainly found in:

- [[Depth Model/Final]]

where stopping behavior is enforced.

---

## Behavioral Examples

### Example 1: Brief explanation stopping point
**Input:**  
*Explain photosynthesis briefly.*

**Behavior:**  
The head detects that a concise explanation has reached a natural endpoint.

**Effect:**  
The model stops after a short, complete answer.

---

### Example 2: Preventing rambling in a list
**Input:**  
*List two benefits of exercise.*

**Behavior:**  
The head suppresses further items after exactly two have been generated.

**Effect:**  
The output terminates without additional unnecessary bullets.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Output Formatting & Rewrite** (PRIMARY) | [[Completion Stabilization\|Mechanisms-Completion-Stabilization]] | [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]], [[Output-Specification Head\|Head-Types-Output-Specification-Head]] | [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Task Mode Detection\|Mechanisms-Task-Mode-Detection]] | [[Task-Mode Head\|Head-Types-Task-Mode-Head]] | [[Routing Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] |

---

## Notes
- Essential for preventing infinite or overly long generations.  
- Often interacts with refusal, routing, and formatting heads.  
- Provides structured, context-aware stopping criteria across tasks.
