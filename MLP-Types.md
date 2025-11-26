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

- **Stack** – The primary functional domain this MLP type belongs to  
- **Primary Mechanism** – The main computational transformation this MLP implements
- **MLP Type** – Link to its detailed page  
- **What it does** – Summarized from the MLP's own Summary section  
- **Depth range** – Where the MLP primarily operates (Early, Middle, Late, Final)

Each MLP appears **exactly once**, in the **stack** it primarily belongs to.

---

# MLP Types by Stack

| Stack | Primary Mechanism | MLP Type | What it does | Depth range |
|-------|-------------------|----------|--------------|-------------|
| 1. Reasoning & Algorithmic | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 1. Reasoning & Algorithmic | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 2. Memory & Dependency | [[Coreference Mechanism\|Mechanisms-Coreference]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 2. Memory & Dependency | [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 3. Instruction & Intent | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 3. Instruction & Intent | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Topic-Mode MLP\|MLP-Types-Topic-Mode-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 3. Instruction & Intent | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Task-State MLP\|MLP-Types-Task-State-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 3. Instruction & Intent | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 3. Instruction & Intent | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 3. Instruction & Intent | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 3. Instruction & Intent | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 4. Knowledge Retrieval | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 5. Safety | [[Content Detection Mechanism\|Mechanisms-Content-Detection]] | [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 5. Safety | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]] | [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 5. Safety | [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 5. Safety | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | [[Refusal MLP\|MLP-Types-Refusal-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 5. Safety | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | [[Redirection MLP\|MLP-Types-Redirection-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 5. Safety | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 6. Routing & Relevance | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 7. Structural & Boundary | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 7. Structural & Boundary | [[Feature Construction Mechanism\|Mechanisms-Feature-Construction]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 7. Structural & Boundary | [[Latent Feature Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 8. Output Formatting & Rewrite | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 8. Output Formatting & Rewrite | [[Response Polishing Mechanism\|Mechanisms-Response-Polishing]] | [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 8. Output Formatting & Rewrite | [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| 9. Stylistic & Persona | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| Cross-Cutting | [[Superposition Mechanism\|Mechanisms-Superposition]] | [[Superposition-Support MLP\|MLP-Types-Superposition-Support-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |
| Cross-Cutting | [[Representation Compression Mechanism\|Mechanisms-Representation-Compression]] | [[Representation-Compression MLP\|MLP-Types-Representation-Compression-MLP]] | [Summary TBD when MLP file updated] | [Depth TBD] |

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
