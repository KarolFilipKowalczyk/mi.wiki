# Chain-of-Thought (CoT) Circuit

_Last Verified: 2025-11 • Status: Characterized (Surface-Level), Under Investigation (Deep Mechanics)_

## Summary
The **Chain-of-Thought (CoT) Circuit** is the multi-layer computation that generates **step-by-step natural-language reasoning**, including explanations, derivations, multi-step justifications, and structured problem-solving.

It differs from the **Reasoning Circuit**:

- The **Reasoning Circuit** performs *internal inference*.  
- The **CoT Circuit** performs the *linguistic articulation* of that reasoning.

In modern 2024–2025 models, CoT emerges from a coordinated set of:
- early reasoning-trigger detectors,  
- mid-layer scaffolding & step-structure builders,  
- late-layer natural-language formatters & style shapers.

Circuit Tracing using **Cross-Layer Transcoders (CLTs)** shows that CoT relies heavily on specialized *linguistic scaffolding features*, not just inference operators.

---

## High-Level Circuit Flow (Attribution Graph Overview)

### **1. Early Phase — Reasoning-Trigger Detection & Structural Setup**
Early layers detect that the user wants a reasoning-style answer and prepare the explanation structure.

Key operations:
- [[Instruction Head\|Head-Types-Instruction-Head]] identifies explanation prompts  
  (“Explain”, “Why”, “How does”, “Show your work”)  
- [[Mode-Switch Head\|Head-Types-Task-Mode-Head]] shifts the model into reasoning/explanation mode  
- [[Local-Pattern Head\|Head-Types-Local-Pattern-Head]] detects step/list markers  
- [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] constructs early scaffolding tokens  
  (*First*, *Next*, *Then*, *Therefore*)

Crosscoder features provide stable representations of explanation-sequence tokens across depth.

---

### **2. Middle Phase — Step Generation, Flow Control & Scaffolding**
Middle layers create the internal structure of the chain of thought.

Attention contributions:
- [[Algorithmic-Continuation Head\|Head-Types-Algorithmic-Continuation-Head]] builds ordered reasoning sequences  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] maintains logical consistency across steps  
- [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] isolates step-relevant context  
- [[Router Head\|Head-Types-Router-Head]] routes computation to reasoning subspaces  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]] retrieves prior steps or premises

MLP contributions:
- [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] constructs step→step latent transitions  
- [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] connects reasoning fragments  
- [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] adapts logical structure into linguistic framing  
- [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]] retrieves explanation templates (e.g., causal, procedural, definitional)  
- [[Task-State MLP\|MLP-Types-Task-State-MLP]] maintains “reasoning-mode” state

CLT attribution graphs frequently show:

*reasoning-state(feature) → explanation-scaffold(feature) → next-step(feature)*

This stage produces the latent chain before it is verbalized.

---

### **3. Late Phase — Explanation Shaping & Natural-Language Realization**
Late layers turn the internal chain into fluent, structured natural language.

Key heads:
- [[Output-Schema Head\|Head-Types-Output-Schema-Head]] enforces list/step formatting  
- [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] maintains stable structure  
- [[Step-by-Step Head\|Head-Types-Step-by-Step-Head]] generates step markers and transitions  
- [[Name-Mover Head\|Head-Types-Name-Mover-Head]] inserts referenced facts, variable names, or entities

MLP contributions:
- [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] shapes ordered explanations  
- [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] adjusts tone (pedagogical, concise, formal)  
- [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] cleans up linguistic output  
- [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] prevents derailing or early cutoffs  
- [[Cross-Layer Transcoder MLP\|MLP-Types-Cross-Layer-Transcoder]] reveals final explanations’ causal edges

This produces multi-sentence, multi-step natural-language reasoning.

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
- [[Head-Types-Step-by-Step-Head]]  
- [[Head-Types-Output-Schema-Head]]

### MLP Blocks
MLPs perform:
- step-transition encoding  
- explanation template retrieval  
- chain-of-thought state maintenance  
- scaffolding feature construction  
- stylistic/narrative shaping of reasoning output

### Associated MLP Types

**Early (reasoning mode activation)**
- [[MLP-Types-Instruction-Cue-MLP]]  
- [[MLP-Types-Boundary-Signal-MLP]]  
- [[MLP-Types-Task-State-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]

**Middle (step generation & scaffolding)**
- [[MLP-Types-Reasoning-Step-MLP]]  
- [[MLP-Types-Feature-Construction-MLP]]  
- [[MLP-Types-Bridging-Inference-MLP]]  
- [[MLP-Types-Semantic-Transformation-MLP]]  
- [[MLP-Types-Schema-Retrieval-MLP]]

**Late (linguistic articulation)**
- [[MLP-Types-Formatting-Structure-MLP]]  
- [[MLP-Types-Style-Modulation-MLP]]  
- [[MLP-Types-Response-Polishing-MLP]]  
- [[MLP-Types-Completion-Stabilization-MLP]]  
- [[MLP-Types-Cross-Layer-Transcoder]]

---

## Associated Mechanisms
The CoT Circuit implements or interacts with:

- [[Mechanisms-Chain-of-Thought-Scaffolding]]  
- [[Mechanisms-Multi-Step-Inference]]  
- [[Mechanisms-Logical-Inference]]  
- [[Mechanisms-Semantic-Routing]]  
- [[Mechanisms-Next-Token-Structuring]]  
- [[Mechanisms-Pattern-Completion]]  

---

## Implementation Details

### Attention Signatures
- stepwise ladder structure (*Next → First*, *Then → Next*)  
- attention to causal connectors (“because”, “therefore”, “so”)  
- long-range jumps to earlier premises or problem statements  
- global retrieval of prior steps to maintain coherence

### Residual + MLP Flow
CLT mapping shows:

1. Early layers: detect explanation mode & define structure  
2. Middle layers: create latent “reasoning chain”  
3. Late layers: turn it into polished natural-language explanation

See: [[Multi-Layer Processing]].

---

## Behavioral Examples

### Natural-language reasoning
*"Why do objects fall?"*  
→ “First… Next… Therefore…”

### Math explanation
*"Compute 12 × 7."*  
→ “12 × 7 = 84 because…”

### Logical chain
*"If A implies B and B implies C…"  
→ produces explicit intermediate steps

### Procedural steps
*"Explain how to fix a flat tire."*  
→ multi-step procedural text

---

## Notes
- CoT primarily affects *linguistic form*, not inference correctness.  
- Deep reasoning quality depends on the **Reasoning Circuit**, not the CoT Circuit.  
- CoT style is strongly shaped by instruction tuning and RLHF signals.  
- Many errors arise from mid-layer inference faults, not CoT scaffolding.

---

## Related Pages
- [[Circuits]]  
- [[Circuits-Reasoning-Circuit]]  
- [[Mechanisms-Chain-of-Thought-Scaffolding]]  
- [[Head-Types-Reasoning-Oversight-Head]]  
- [[Depth-Model]]
