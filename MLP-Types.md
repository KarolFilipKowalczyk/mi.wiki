# MLP Types Index

This page provides a complete index of all MLP (Multi-Layer Perceptron) types organized by functional stack and mechanism.

## What Are MLPs?

MLPs are the feed-forward neural network layers in transformers that perform nonlinear transformations on token representations. While attention heads route information between positions, MLPs transform the content at each position through:

1. **Expansion:** Project from model dimension (e.g., 768d) to larger dimension (e.g., 3072d)
2. **Nonlinearity:** Apply activation function (GELU/ReLU) enabling complex feature interactions
3. **Contraction:** Project back to model dimension

Through training, MLPs develop specialized computational functions: storing factual associations (key-value memory), detecting features, transforming representations, and modulating information flow.

## How to Use This Table

- **Stack:** Functional grouping of related mechanisms
- **Mechanism:** The computational transformation being implemented
- **MLP:** Click through to see detailed function, depth range, activation patterns, and implementation notes

**Polyfunctionality:** Many MLPs appear multiple times because they participate in multiple mechanisms. Each MLP page documents PRIMARY (main function) and SECONDARY (supporting roles) mechanism participation.

---

| Stack | Mechanism | MLP |
|-------|-----------|-----|
| **Reasoning & Algorithmic** | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]] |
| **Reasoning & Algorithmic** | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] |
| **Reasoning & Algorithmic** | [[Logical Inference Mechanism\|Mechanisms-Logical-Inference]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] |
| **Reasoning & Algorithmic** | [[Counterfactual Reasoning Mechanism\|Mechanisms-Counterfactual-Reasoning]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] |
| **Memory & Dependency** | [[Coreference Mechanism\|Mechanisms-Coreference]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] |
| **Memory & Dependency** | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] |
| **Memory & Dependency** | [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] |
| **Instruction & Intent** | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] |
| **Instruction & Intent** | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Topic-Mode MLP\|MLP-Types-Topic-Mode-MLP]] |
| **Instruction & Intent** | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Task-State MLP\|MLP-Types-Task-State-MLP]] |
| **Instruction & Intent** | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]] |
| **Instruction & Intent** | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] |
| **Instruction & Intent** | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] |
| **Instruction & Intent** | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] |
| **Knowledge Retrieval** | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] |
| **Knowledge Retrieval** | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] |
| **Knowledge Retrieval** | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]] |
| **Safety** | [[Content Detection Mechanism\|Mechanisms-Content-Detection]] | [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]] |
| **Safety** | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]] | [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]] |
| **Safety** | [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]] |
| **Safety** | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | [[Refusal MLP\|MLP-Types-Refusal-MLP]] |
| **Safety** | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | [[Redirection MLP\|MLP-Types-Redirection-MLP]] |
| **Safety** | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]] |
| **Routing & Relevance** | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]] |
| **Routing & Relevance** | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] |
| **Routing & Relevance** | [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] |
| **Routing & Relevance** | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] |
| **Structural & Boundary** | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]] |
| **Structural & Boundary** | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] |
| **Structural & Boundary** | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] |
| **Structural & Boundary** | [[Feature Construction Mechanism\|Mechanisms-Feature-Construction]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] |
| **Structural & Boundary** | [[Latent Feature Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] |
| **Output Formatting & Rewrite** | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] |
| **Output Formatting & Rewrite** | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]] | [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] |
| **Output Formatting & Rewrite** | [[Response Polishing Mechanism\|Mechanisms-Response-Polishing]] | [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] |
| **Output Formatting & Rewrite** | [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] |
| **Stylistic & Persona** | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] |
| **Stylistic & Persona** | [[Semantic Transformation Mechanism\|Mechanisms-Semantic-Transformation]] | [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] |
| **Cross-Cutting** | [[Superposition Mechanism\|Mechanisms-Superposition]] | [[Superposition-Support MLP\|MLP-Types-Superposition-Support-MLP]] |
| **Cross-Cutting** | [[Representation Compression Mechanism\|Mechanisms-Representation-Compression]] | [[Representation-Compression MLP\|MLP-Types-Representation-Compression-MLP]] |

---

**Related Pages:**
- [[Mechanisms]] - Computational transformations organized by stack
- [[Head-Types]] - Attention head components organized by mechanism
- [[Circuits]] - Multi-mechanism integration patterns showing how MLPs work with heads
- [[Depth-Model]] - Functional zones across model depth
