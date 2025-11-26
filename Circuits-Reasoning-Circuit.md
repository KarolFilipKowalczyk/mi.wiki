# Reasoning Circuit

_Last Verified: 2025-11 • Status: Under Investigation (Partially Characterized)_

## Summary
The **Reasoning Circuit** is the multi-layer pipeline that enables transformers to perform:

- multi-step inference  
- causal and logical reasoning  
- premise → conclusion chaining  
- structured explanation generation  
- stepwise problem solving  

It integrates early *task & structure detection*, mid-layer *inference operators*, and late *explanation shaping*, forming a coherent flow of reasoning-related features.

Modern Circuit Tracing (2024–2025) using **Cross-Layer Transcoders (CLTs)** reveals that reasoning emerges from a coordinated set of **latent inference features**, **semantic routing**, and **depth-separated responsibilities** rather than a single specialized module.

This circuit strongly interacts with Semantic Routing, Entity Tracking, Factual Retrieval, and Chain-of-Thought (CoT) scaffolding.

---

## High-Level Circuit Flow (Attribution Graph Overview)

### **1. Early Phase — Task Cues & Structural Setup**
Early layers detect that a *reasoning task* is being requested and prepare the structural scaffolding.

Core operations:
- [[Instruction Head\|Head-Types-Instruction-Head]] detects reasoning requests  
  (“explain”, “why”, “show the steps”, “because”)  
- [[Mode-Switch Head\|Head-Types-Task-Mode-Head]] shifts the model into reasoning mode  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] detects list markers or step cues  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] creates structural tokens  
  (*First*, *Next*, *Because*, *Therefore*)

Crosscoder features stabilize representations of steps, question structure, and causal connectors.

---

### **2. Middle Phase — Inference, Chaining & Step Construction**
This is the **core** of the Reasoning Circuit.

Attention components:
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] maintains logical continuity  
- [[Algorithmic-Continuation Head\|Head-Types-Algorithmic-Continuation-Head]] propagates step structure  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] focuses on relevant premises  
- [[Router Head\|Head-Types-Router-Head]] directs computation to inference subspaces  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] performs long-range premise retrieval

MLP components implement latent inference ops:
- [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]]: forms multi-step inference transitions  
- [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]]: connects premises → conclusions  
- [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]]: transforms representations for causal/logical operations  
- [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]]: retrieves reasoning templates  
- [[Task-State MLP\|MLP-Types-Task-State-MLP]]: maintains “active reasoning state”

CLT attribution graphs show distinctive patterns:

*premise-feature → inference-feature → updated-reasoning-state*

This stage builds the internal “chain of thought” without necessarily generating explicit CoT text.

---

### **3. Late Phase — Integration, Explanation Shaping & Output**
Late layers transform the internal reasoning chain into a coherent, structured explanation.

Core components:
- [[Output-Schema Head\|Head-Types-Output-Schema-Head]] enforces structured explanations  
- [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] aligns step formatting  
- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] may insert referenced facts or entities  
- MLP refinements include:
  - [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]]  
  - [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]]  
  - [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]]  
  - [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]]

CLTs reveal causal pathways from structured reasoning features to final explanation tokens.

---

## Components Involved

### Attention Heads
- [[Head-Types-Instruction-Head]]  
- [[Head-Types-Task-Mode-Head]]  
- [[Head-Types-Reasoning-Oversight-Head]]  
- [[Head-Types-Algorithmic-Continuation-Head]]  
- [[Head-Types-Topic-Relevance-Head]]  
- [[Head-Types-Global-Attention-Head]]  
- [[Head-Types-Router-Head]]  
- [[Head-Types-Strategy-Head]]

### MLP Blocks
MLPs are responsible for:
- representing causal, logical, and relational features  
- chaining premises to conclusions  
- accumulating reasoning state  
- building stepwise explanation structure  
- shaping final narrative reasoning output

### Associated MLP Types

**Early (task detection & scaffolding)**
- [[MLP-Types-Instruction-Cue-MLP]]  
- [[MLP-Types-Boundary-Signal-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]

**Middle (inference & chaining)**
- [[MLP-Types-Reasoning-Step-MLP]]  
- [[MLP-Types-Bridging-Inference-MLP]]  
- [[MLP-Types-Semantic-Transformation-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]  
- [[MLP-Types-Schema-Retrieval-MLP]]  
- [[MLP-Types-Task-State-MLP]]

**Late (explanation formatting & stabilization)**
- [[MLP-Types-Formatting-Structure-MLP]]  
- [[MLP-Types-Response-Polishing-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Style-Modulation-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]]

---

## Associated Mechanisms
The Reasoning Circuit activates or depends on:

- [[Mechanisms-Multi-Step-Inference]]  
- [[Mechanisms-Logical-Inference]]  
- [[Mechanisms-Chain-of-Thought-Scaffolding]]  
- [[Mechanisms-Semantic-Routing]]  
- [[Mechanisms-Factual-Recall]]  
- [[Mechanisms-Semantic-Disambiguation]]  
- [[Mechanisms-Counterfactual-Reasoning]]

This is one of the most mechanism-dense circuits in the wiki.

---

## Implementation Details

### Attention Signatures
- “ladder” patterns linking steps (First → Next → Finally)  
- strong attention to causal connectors (“because”, “therefore”)  
- long-range jumps linking premises to conclusions  
- sustained focus on problem-defining segments

### Residual + MLP Flow
CLT mapping reveals:

1. early structural signals  
2. mid-layer inference operators  
3. late explanatory refinement

Reasoning is distributed and emergent across many layers.

See: [[Multi-Layer Processing]]

---

## Behavioral Examples

### Causal reasoning
*"Why does salt melt ice?"*  
→ selects causal mechanisms and explains step-by-step.

### Logical chaining
*"If A implies B and B implies C, what follows?"*  
→ constructs A → B → C chain.

### Simple math reasoning
*"A rectangle is 4m by 3m. What is the area?"*  
→ identifies formula, computes, explains.

### Structured procedure
*"Explain the steps to change a tire."*  
→ produces a coherent, ordered multi-step guide.

---

## Notes
- Strongly enhanced by scale, instruction tuning, and CoT-favoring RLHF.  
- CoT tokens (_First_, _Next_, _Because_, _Therefore_) often act as anchors in attribution graphs.  
- Reasoning failures typically correspond to interruptions or misrouting in mid-layer inference pathways.  
- Later layers handle narrative style and explanation clarity, not the logical operations themselves.

---

## Related Pages
- [[Circuits]]  
- [[Mechanisms-Multi-Step-Inference]]  
- [[Mechanisms-Logical-Inference]]  
- [[Mechanisms-Chain-of-Thought-Scaffolding]]  
- [[Head-Types-Reasoning-Oversight-Head]]  
- [[Depth-Model]]
