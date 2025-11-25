## Summary
**Circuit Composition** is a mechanism where multiple specialized circuits combine their outputs to produce coherent, multi-faceted behavior.  
It enables reasoning, retrieval, formatting, safety, and stylistic subsystems to coordinate rather than compete.  
This mechanism explains how transformers integrate diverse internal pathways into a unified, context-appropriate response.

---

## Functional Description
Circuit Composition determines how different circuits—reasoning, retrieval, safety, persona, formatting, induction, and others—interact and merge their contributions within the residual stream. Rather than executing independently, circuits influence each other through shared latent spaces, gating patterns, and depth-based sequencing. This allows the model to combine factual knowledge with reasoning, apply safety constraints to retrieval, or merge stylistic modulation with step-by-step inference.

Circuit Composition enables:
- merging outputs from multiple mechanisms into a single coherent generation path  
- resolving conflicts between circuits (e.g., safety vs. factual completion)  
- layering reasoning atop retrieval, formatting atop reasoning, or safety atop both  
- coordinating multi-layer transformations so circuits activate in the correct order  

It functions across nearly all depths, with early layers constructing features, middle layers shaping routing and semantic signals, and late layers producing harmonized output behavior.

---

## Implementation Signals

### Attention
- cross-circuit retrieval where one circuit attends to outputs established by another  
- suppression or reinforcement of specific circuit outputs based on context  
- long-range linking that allows earlier circuit activations to be reused later  

### MLPs
- mixing latent vectors originating from different circuits  
- generating composite features that synthesize reasoning, style, and factual cues  
- applying nonlinear transformations that harmonize competing pathways  

### Depth
Circuit Composition emerges **across all depths**, but is most visible in **Middle → Final** layers, where outputs from multiple mechanisms converge and must be reconciled.  
See: [[Depth Model/Middle]] and [[Depth Model/Final]]

---

## Evidence
Observed across models via:
- ablations showing that disabling one circuit alters the behavior of multiple others  
- activation patching restoring coherence by reconnecting circuit outputs  
- probing analysis revealing shared latent dimensions across circuit families  
- circuit-level studies demonstrating sequential and parallel interdependence  

Methods discussed in:  
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Reasoning + retrieval integration

**Input:**  
*Explain why the Eiffel Tower was built.*

**Mechanism:**  
The reasoning circuit organizes the narrative while the retrieval circuit supplies factual details, with Circuit Composition merging the two into one explanation.

**Output:**  
*The Eiffel Tower was built for the 1889 World’s Fair to showcase French engineering and symbolize industrial progress.*

---

### Example 2: Safety + formatting + task-mode integration

**Input:**  
*Provide JSON listing three safe ways to learn about cybersecurity.*

**Mechanism:**  
Safety filters the content, formatting enforces JSON structure, and task-mode detection identifies the output style, with Circuit Composition ensuring these systems operate in harmony.

**Output:**  
*{ "methods": ["Taking certified online courses", "Studying reputable security documentation", "Using controlled practice environments"] }*

---

## Connected

| Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------------------------|------------------------|-------------------|----------|
| [[Strategy Head\|Head-Types-Strategy-Head]], [[Router Head\|Head-Types-Router-Head]], [[Explanation Head\|Head-Types-Explanation-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]], [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]], [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]], [[Reasoning Mechanism\|Mechanisms-Logical-Inference]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]], [[Safety Pipeline\|Circuits-Safety-Pipeline]], [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]] |

---

## Open Questions
- How do circuits dynamically negotiate priority when their objectives conflict?  
- Can circuit composition be intentionally manipulated to amplify specific behaviors?  
- How universal are composition patterns across architectures and training regimes?  
- Do circuits blend linearly or through more complex nonlinear gating interactions?
