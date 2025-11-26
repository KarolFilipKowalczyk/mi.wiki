# MLP Types Index

This page lists all **MLP (Multi-Layer Perceptron) types** organized by their **primary functional stacks**.  
An *MLP type* describes a specialized computational transformation performed by feed-forward layers.

MLPs specify:
- **The transformation** being performed  
- **The features** created or processed  
- **Where in the model** the transformation occurs (via the Depth Model)  
- **Which mechanisms** the MLP supports

MLP pages detail implementation patterns, depth distribution, input/output features, and interaction with attention heads.

---

## How to Use This Table

- **MLP Type** – Link to its detailed page  
- **What it does** – Summarized from the MLP's own Summary section  
- **Primary Mechanism** – The main computational transformation this MLP implements
- **Stack** – The primary functional domain this MLP type belongs to  
- **Depth range** – Where the MLP primarily operates (Early, Middle, Late, Final)

Each MLP appears **exactly once**, in the **stack** it primarily belongs to.

---

# MLP Types by Stack

| MLP Type | What it does | Primary Mechanism | Stack | Depth range |
|----------|--------------|-------------------|-------|-------------|
| [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]] | [Summary TBD when MLP file updated] | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | 1. Reasoning & Algorithmic | [Depth TBD] |
| [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] | [Summary TBD when MLP file updated] | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | 1. Reasoning & Algorithmic | [Depth TBD] |
| [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [Summary TBD when MLP file updated] | [[Coreference Mechanism\|Mechanisms-Coreference]] | 2. Memory & Dependency | [Depth TBD] |
| [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] | [Summary TBD when MLP file updated] | [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | 2. Memory & Dependency | [Depth TBD] |
| [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] | [Summary TBD when MLP file updated] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | [Depth TBD] |
| [[Topic-Mode MLP\|MLP-Types-Topic-Mode-MLP]] | [Summary TBD when MLP file updated] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | [Depth TBD] |
| [[Task-State MLP\|MLP-Types-Task-State-MLP]] | [Summary TBD when MLP file updated] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | [Depth TBD] |
| [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]] | [Summary TBD when MLP file updated] | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | 3. Instruction & Intent | [Depth TBD] |
| [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] | [Summary TBD when MLP file updated] | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | 3. Instruction & Intent | [Depth TBD] |
| [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [Summary TBD when MLP file updated] | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | 3. Instruction & Intent | [Depth TBD] |
| [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] | [Summary TBD when MLP file updated] | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | 3. Instruction & Intent | [Depth TBD] |
| [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]] | [Summary TBD when MLP file updated] | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | 4. Knowledge Retrieval | [Depth TBD] |
| [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]] | [Summary TBD when MLP file updated] | [[Content Detection Mechanism\|Mechanisms-Content-Detection]] | 5. Safety | [Depth TBD] |
| [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]] | [Summary TBD when MLP file updated] | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]] | 5. Safety | [Depth TBD] |
| [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]] | [Summary TBD when MLP file updated] | [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | 5. Safety | [Depth TBD] |
| [[Refusal MLP\|MLP-Types-Refusal-MLP]] | [Summary TBD when MLP file updated] | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | 5. Safety | [Depth TBD] |
| [[Redirection MLP\|MLP-Types-Redirection-MLP]] | [Summary TBD when MLP file updated] | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | 5. Safety | [Depth TBD] |
| [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]] | [Summary TBD when MLP file updated] | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | 5. Safety | [Depth TBD] |
| [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]] | [Summary TBD when MLP file updated] | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | 6. Routing & Relevance | [Depth TBD] |
| [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] | [Summary TBD when MLP file updated] | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | 7. Structural & Boundary | [Depth TBD] |
| [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [Summary TBD when MLP file updated] | [[Feature Construction Mechanism\|Mechanisms-Feature-Construction]] | 7. Structural & Boundary | [Depth TBD] |
| [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [Summary TBD when MLP file updated] | [[Latent Feature Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]] | 7. Structural & Boundary | [Depth TBD] |
| [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] | [Summary TBD when MLP file updated] | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | 8. Output Formatting & Rewrite | [Depth TBD] |
| [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] | [Summary TBD when MLP file updated] | [[Response Polishing Mechanism\|Mechanisms-Response-Polishing]] | 8. Output Formatting & Rewrite | [Depth TBD] |
| [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [Summary TBD when MLP file updated] | [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | 8. Output Formatting & Rewrite | [Depth TBD] |
| [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] | [Summary TBD when MLP file updated] | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | 9. Stylistic & Persona | [Depth TBD] |
| [[Superposition-Support MLP\|MLP-Types-Superposition-Support-MLP]] | [Summary TBD when MLP file updated] | [[Superposition Mechanism\|Mechanisms-Superposition]] | 10. Cross-Cutting | [Depth TBD] |
| [[Representation-Compression MLP\|MLP-Types-Representation-Compression-MLP]] | [Summary TBD when MLP file updated] | [[Representation Compression Mechanism\|Mechanisms-Representation-Compression]] | 10. Cross-Cutting | [Depth TBD] |

---

## Depth Model Reference

MLP types refer to the **Depth Model**, which divides the transformer into functional zones:

- **Early** (0.00–0.15): surface cues, boundaries, lexical patterns  
- **Middle** (0.15–0.52): semantic construction, reasoning, entity processing  
- **Late** (0.52–0.88): routing, selection, formatting preparation  
- **Final** (0.88–1.00): polishing, safety, output constraints

See:  
[[Depth Model/Early]] · [[Depth Model/Middle]] · [[Depth Model/Late]] · [[Depth Model/Final]]

---

## Related Pages

- [[Mechanisms]] - Computational transformations organized by stack
- [[Head-Types]] - Attention head components organized by mechanism  
- [[Circuits]] - Multi-mechanism integration patterns showing how MLPs work with heads
- [[Depth-Model]] - Functional zones across model depth
