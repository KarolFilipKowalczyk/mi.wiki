# Reasoning Circuit

_Last Verified: 2025-11 • Status: Under Investigation (Partially Characterized)_

**Note:** This page integrates the formerly separate "Chain-of-Thought (CoT) Circuit" into the Reasoning Circuit. Chain-of-thought is now described as the explicit linguistic articulation mode within the broader reasoning circuit.

---

## Summary
The **Reasoning Circuit** is the multi-layer pipeline that enables transformers to perform:

- multi-step inference  
- causal and logical reasoning  
- premise → conclusion chaining  
- structured explanation generation  
- stepwise problem solving  
- explicit chain-of-thought (CoT) articulation

It integrates early *task & structure detection*, mid-layer *inference operators*, and late *explanation shaping*, forming a coherent flow of reasoning-related features.

Modern Circuit Tracing (2024–2025) using **Cross-Layer Transcoders (CLTs)** reveals that reasoning emerges from a coordinated set of **latent inference features**, **semantic routing**, and **depth-separated responsibilities** rather than a single specialized module.

### Implicit vs. Explicit Reasoning

The Reasoning Circuit operates in two complementary modes:

- **Implicit Reasoning:** Internal inference operations without explicit verbal articulation. The model performs logical operations, chains premises to conclusions, and builds reasoning state within its latent representations.

- **Explicit Reasoning (Chain-of-Thought):** Linguistic articulation of reasoning steps through natural language. The model generates visible step-by-step explanations, using scaffolding tokens like *First*, *Next*, *Therefore*, *Because*.

Modern models (2024-2025) blend both modes seamlessly. The same circuit components support both implicit inference and explicit CoT generation, with Late-layer formatting heads determining whether reasoning becomes verbalized.

This circuit strongly interacts with Semantic Routing, Entity Tracking, Factual Retrieval, and Output Formatting circuits.

---

## High-Level Circuit Flow (Attribution Graph Overview)

### **1. Early Phase — Task Cues, Reasoning-Trigger Detection & Structural Setup**
Early layers detect that a *reasoning task* is being requested and prepare the structural scaffolding for both implicit and explicit reasoning.

Core operations:
- [[Instruction Head\|Head-Types-Instruction-Head]] detects reasoning requests  
  ("explain", "why", "show the steps", "because", "how does")  
- [[Task-Mode Head\|Head-Types-Task-Mode-Head]] shifts the model into reasoning mode  
- [[Mode-Switch Head\|Head-Types-Mode-Switch-Head]] determines implicit vs. explicit (CoT) mode
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] detects list markers or step cues  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] creates structural tokens  
  (*First*, *Next*, *Because*, *Therefore*, *Then*)

For explicit CoT requests, early layers additionally prepare linguistic scaffolding features that will guide step-by-step generation.

Crosscoder features stabilize representations of steps, question structure, causal connectors, and explanation-sequence tokens across depth.

---

### **2. Middle Phase — Inference, Chaining, Step Construction & Scaffolding**
This is the **core** of the Reasoning Circuit, where both implicit inference and explicit CoT scaffolding occur.

#### Core Inference Operations (Both Modes)

Attention components:
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] maintains logical continuity and consistency across steps  
- [[Algorithmic-Continuation Head\|Head-Types-Algorithmic-Continuation-Head]] propagates step structure and builds ordered reasoning sequences  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] focuses on relevant premises and isolates step-relevant context  
- [[Router Head\|Head-Types-Router-Head]] directs computation to inference subspaces  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] performs long-range premise retrieval and retrieves prior steps

MLP components implement latent inference ops:
- [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]]: forms multi-step inference transitions and constructs step→step latent transitions  
- [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]]: connects premises → conclusions and reasoning fragments  
- [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]]: transforms representations for causal/logical operations and adapts logical structure into linguistic framing  
- [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]]: retrieves reasoning templates (causal, procedural, definitional)  
- [[Task-State MLP\|MLP-Types-Task-State-MLP]]: maintains "active reasoning state" and "reasoning-mode" state

#### Implicit vs. Explicit Processing

**For Implicit Reasoning:**  
CLT attribution shows:  
*premise-feature → inference-feature → updated-reasoning-state*

The internal chain of thought builds without generating explicit CoT text.

**For Explicit CoT:**  
CLT attribution shows:  
*reasoning-state(feature) → explanation-scaffold(feature) → next-step(feature)*

The latent chain is prepared for linguistic verbalization. CoT relies on specialized *linguistic scaffolding features*, not just inference operators.

This stage produces either:
- Internal reasoning state (implicit)
- Latent chain ready for verbalization (explicit CoT)

---

### **3. Late Phase — Integration, Explanation Shaping, Natural-Language Realization & Output**
Late layers transform the internal reasoning chain into coherent output. For explicit CoT, this involves turning the internal chain into fluent, structured natural language.

Core components:
- [[Output-Schema Head\|Head-Types-Output-Schema-Head]] enforces structured explanations and list/step formatting  
- [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] aligns step formatting and maintains stable structure  
- [[Step-by-Step Head\|Head-Types-Step-by-Step-Head]] generates step markers and transitions (explicit CoT mode)  
- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] may insert referenced facts, entities, or variable names

MLP refinements include:
- [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] shapes ordered explanations  
- [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] cleans up linguistic output  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] prevents derailing or early cutoffs  
- [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] adjusts tone (pedagogical, concise, formal)  
- [[Cross-Layer Transcoder MLP\|MLP-Types-Cross-Layer-Transcoder]] reveals causal edges in final explanations

CLTs reveal causal pathways from structured reasoning features to final explanation tokens.

**Output modes:**
- **Implicit:** Direct answer with reasoning performed internally
- **Explicit CoT:** Multi-sentence, multi-step natural-language reasoning with visible scaffolding

---

## Components Involved

### Attention Heads
- [[Head-Types-Instruction-Head]]  
- [[Head-Types-Task-Mode-Head]]  
- [[Head-Types-Mode-Switch-Head]]  
- [[Head-Types-Reasoning-Oversight-Head]]  
- [[Head-Types-Algorithmic-Continuation-Head]]  
- [[Head-Types-Topic-Relevance-Head]]  
- [[Head-Types-Global-Attention-Head]]  
- [[Head-Types-Router-Head]]  
- [[Head-Types-Strategy-Head]]  
- [[Head-Types-Step-by-Step-Head]]  
- [[Head-Types-Output-Schema-Head]]  
- [[Head-Types-Format-Consistency-Head]]

### MLP Blocks
MLPs are responsible for:
- representing causal, logical, and relational features  
- chaining premises to conclusions  
- accumulating reasoning state  
- step-transition encoding  
- building stepwise explanation structure  
- linguistic scaffolding for CoT  
- shaping final narrative reasoning output

### Associated MLP Types

**Early (task detection & scaffolding)**
- [[MLP-Types-Instruction-Cue-MLP]]  
- [[MLP-Types-Boundary-Signal-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]

**Middle (inference, chaining & scaffolding)**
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

The Chain-of-Thought Scaffolding mechanism specifically implements the linguistic articulation layer.

This is one of the most mechanism-dense circuits in the wiki.

---

## Implementation Details

### Attention Signatures
- "ladder" patterns linking steps (First → Next → Finally)  
- strong attention to causal connectors ("because", "therefore")  
- long-range jumps linking premises to conclusions  
- sustained focus on problem-defining segments  
- step-to-step attention patterns in explicit CoT mode

### Residual + MLP Flow
CLT mapping reveals:

1. early structural signals and reasoning-trigger detection  
2. mid-layer inference operators and scaffolding builders  
3. late explanatory refinement and linguistic realization

Reasoning is distributed and emergent across many layers. The same components support both implicit inference and explicit CoT generation.

See: [[Multi-Layer Processing|Multi-Layer-Processing]]

---

## Behavioral Examples

### Implicit Reasoning (Internal Inference)
**Input:** *"What is 15% of 80?"*  
**Processing:** Internal calculation without explicit steps  
**Output:** "12"

### Explicit Chain-of-Thought
**Input:** *"Show your work: What is 15% of 80?"*  
**Processing:** Generates visible reasoning steps  
**Output:**  
"First, I'll convert 15% to decimal: 0.15  
Next, I'll multiply: 0.15 × 80 = 12  
Therefore, 15% of 80 is 12."

### Causal Reasoning (Implicit or Explicit)
**Input:** *"Why does salt melt ice?"*  
→ selects causal mechanisms and explains step-by-step (explicit mode) or directly states the cause (implicit mode)

### Logical Chaining
**Input:** *"If A implies B and B implies C, what follows?"*  
→ constructs A → B → C chain, with or without explicit articulation

### Structured Procedure (Explicit CoT Preferred)
**Input:** *"Explain the steps to change a tire."*  
→ produces a coherent, ordered multi-step guide with explicit scaffolding

---

## Notes
- Strongly enhanced by scale, instruction tuning, and CoT-favoring RLHF.  
- CoT tokens (_First_, _Next_, _Because_, _Therefore_) often act as anchors in attribution graphs.  
- Reasoning failures typically correspond to interruptions or misrouting in mid-layer inference pathways.  
- Later layers handle narrative style and explanation clarity, not the logical operations themselves.  
- The distinction between implicit and explicit reasoning is functional, not architectural—the same circuit components support both modes.  
- Explicit CoT generation requires additional linguistic scaffolding features beyond pure inference operators.  
- Modern models (2024-2025) can fluidly switch between implicit and explicit reasoning based on task demands.

---

## Related Pages
- [[Circuits]]  
- [[Mechanisms-Multi-Step-Inference]]  
- [[Mechanisms-Logical-Inference]]  
- [[Mechanisms-Chain-of-Thought-Scaffolding]]  
- [[Head-Types-Reasoning-Oversight-Head]]  
- [[Head-Types-Step-by-Step-Head]]  
- [[Depth-Model]]

---

## Historical Note
This page previously existed as two separate circuits: "Reasoning Circuit" (internal inference) and "Chain-of-Thought Circuit" (linguistic articulation). They have been merged as CoT is fundamentally the explicit linguistic articulation mode of the broader reasoning circuit, not a separate parallel system. The same components support both implicit inference and explicit CoT generation.
