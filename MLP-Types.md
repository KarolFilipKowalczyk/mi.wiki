# MLP Types Index

This page provides a complete index of all MLP (Multi-Layer Perceptron) types organized by functional stack and mechanism.

## What Are MLPs?

MLPs are the feed-forward neural network layers in transformers that perform nonlinear transformations on token representations. While attention heads route information between positions, MLPs transform the content at each position through:

1. **Expansion:** Project from model dimension (e.g., 768d) to larger dimension (e.g., 3072d)
2. **Nonlinearity:** Apply activation function (GELU/ReLU) enabling complex feature interactions
3. **Contraction:** Project back to model dimension

Through training, MLPs develop specialized computational functions: storing factual associations (key-value memory), detecting features, transforming representations, and modulating information flow.

## Why Organized by Stacks and Mechanisms?

MLPs are **implementation components** that realize higher-level computations:

1. **Stacks** group related computational functions (e.g., "Safety")
2. **Mechanisms** describe specific computations (e.g., "Content Detection")
3. **MLP Types** are components that implement those mechanisms (e.g., "Shallow-Safety MLP")

**Navigation:** To understand transformer computation, start with [[Mechanisms]] organized by functional stack. Each mechanism page lists implementing MLPs. This index provides the complete hierarchy for reference.

**Polyfunctionality:** Like attention heads, MLPs often participate in multiple mechanisms. Each MLP page documents its PRIMARY mechanism (main function) and SECONDARY mechanisms (supporting roles).

---

## Notes on This Index

**Depth notation:**
- **Early:** 0.00-0.25 - Surface processing, feature detection
- **Middle:** 0.25-0.70 - Core transformations, knowledge storage
- **Late:** 0.70-0.88 - Integration, refinement
- **Final:** 0.88-1.00 - Output control, polishing

**Multiple listings:** Some MLPs appear under multiple mechanisms because they serve multiple computational functions (polyfunctionality).

**Primary vs Secondary:** Each MLP page documents which mechanism is PRIMARY (main function) and which are SECONDARY (supporting roles).

---

## Complete Index by Stack

### 1. Reasoning & Algorithmic Stack

#### [[Pattern Completion Mechanism|Mechanisms-Pattern-Completion]]
- [[Reasoning-Step MLP|MLP-Types-Reasoning-Step-MLP]] (Middle)

#### [[Multi-Step Inference Mechanism|Mechanisms-Multi-Step-Inference]]
- [[Reasoning-Step MLP|MLP-Types-Reasoning-Step-MLP]] (Middle)

#### [[Logical Inference Mechanism|Mechanisms-Logical-Inference]]
- [[Reasoning-Step MLP|MLP-Types-Reasoning-Step-MLP]] (Middle)

#### [[Counterfactual Reasoning Mechanism|Mechanisms-Counterfactual-Reasoning]]
- [[Reasoning-Step MLP|MLP-Types-Reasoning-Step-MLP]] (Middle)

---

### 2. Memory & Dependency Stack

#### [[Coreference Mechanism|Mechanisms-Coreference]]
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)

#### [[Long-Range Dependency Mechanism|Mechanisms-Long-Range-Dependency]]
- [[Latent-Feature MLP|MLP-Types-Latent-Feature-MLP]] (Middle)

#### [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)
- [[Task-State MLP|MLP-Types-Task-State-MLP]] (Middle)

#### [[Bridging Inference Mechanism|Mechanisms-Bridging-Inference]]
- [[Bridging-Inference MLP|MLP-Types-Bridging-Inference-MLP]] (Middle)
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)

---

### 3. Instruction & Intent Stack

#### [[Task Mode Detection Mechanism|Mechanisms-Task-Mode-Detection]]
- [[Instruction-Cue MLP|MLP-Types-Instruction-Cue-MLP]] (Early)
- [[Topic-Mode MLP|MLP-Types-Topic-Mode-MLP]] (Middle)
- [[Task-State MLP|MLP-Types-Task-State-MLP]] (Middle)

#### [[Local Pattern Detection Mechanism|Mechanisms-Local-Pattern-Detection]]
- [[Lexical-Feature MLP|MLP-Types-Lexical-Feature-MLP]] (Early)
- [[Delimiter-Normalization MLP|MLP-Types-Delimiter-Normalization-MLP]] (Early)
- [[Boundary-Signal MLP|MLP-Types-Boundary-Signal-MLP]] (Early, Middle)

#### [[Semantic Routing Mechanism|Mechanisms-Semantic-Routing]]
- [[Routing-Control MLP|MLP-Types-Routing-Control-MLP]] (Middle)
- [[Topic-Mode MLP|MLP-Types-Topic-Mode-MLP]] (Middle)

#### [[Context Selection Mechanism|Mechanisms-Context-Selection]]
- [[Context-Selection MLP|MLP-Types-Context-Selection-MLP]] (Middle)

---

### 4. Knowledge Retrieval Stack

#### [[Factual Recall Mechanism|Mechanisms-Factual-Recall]]
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)
- [[Schema-Retrieval MLP|MLP-Types-Schema-Retrieval-MLP]] (Middle)

#### [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Entity-Integration MLP|MLP-Types-Entity-Integration-MLP]] (Middle)

#### [[Schema Retrieval Mechanism|Mechanisms-Schema-Retrieval]]
- [[Schema-Retrieval MLP|MLP-Types-Schema-Retrieval-MLP]] (Middle)

#### [[Early Knowledge Activation Mechanism|Mechanisms-Early-Knowledge-Activation]]
- [[Topic-Mode MLP|MLP-Types-Topic-Mode-MLP]] (Middle)

---

### 5. Safety Stack

#### [[Content Detection Mechanism|Mechanisms-Content-Detection]]
- [[Shallow-Safety MLP|MLP-Types-Shallow-Safety-MLP]] (Early)

#### [[Safety Classification Mechanism|Mechanisms-Safety-Classification]]
- [[Safety-Classification MLP|MLP-Types-Safety-Classification-MLP]] (Middle)

#### [[Policy Enforcement Mechanism|Mechanisms-Policy-Enforcement]]
- [[Policy-Enforcement MLP|MLP-Types-Policy-Enforcement-MLP]] (Middle, Late)

#### [[Refusal Mechanism|Mechanisms-Refusal-Mechanism]]
- [[Refusal MLP|MLP-Types-Refusal-MLP]] (Late, Final)
- [[Safety-Persona MLP|MLP-Types-Safety-Persona-MLP]] (Late, Final)

#### [[Redirection Mechanism|Mechanisms-Redirection-Mechanism]]
- [[Redirection MLP|MLP-Types-Redirection-MLP]] (Late)

---

### 6. Routing & Relevance Stack

#### [[Relevance Filtering Mechanism|Mechanisms-Relevance-Filtering]]
- [[Relevance-Filtering MLP|MLP-Types-Relevance-Filtering-MLP]] (Middle)
- [[Topic-Mode MLP|MLP-Types-Topic-Mode-MLP]] (Middle)

#### [[Context Selection Mechanism|Mechanisms-Context-Selection]]
- [[Context-Selection MLP|MLP-Types-Context-Selection-MLP]] (Middle)

#### [[Routing Control Mechanism|Mechanisms-Routing-Control]]
- [[Routing-Control MLP|MLP-Types-Routing-Control-MLP]] (Middle)

#### [[Semantic Routing Mechanism|Mechanisms-Semantic-Routing]]
- [[Routing-Control MLP|MLP-Types-Routing-Control-MLP]] (Middle)

---

### 7. Structural & Boundary Stack

#### [[Local Pattern Detection Mechanism|Mechanisms-Local-Pattern-Detection]]
- [[Lexical-Feature MLP|MLP-Types-Lexical-Feature-MLP]] (Early)
- [[Delimiter-Normalization MLP|MLP-Types-Delimiter-Normalization-MLP]] (Early)
- [[Boundary-Signal MLP|MLP-Types-Boundary-Signal-MLP]] (Early, Middle)

#### [[Next-Token Structuring Mechanism|Mechanisms-Next-Token-Structuring]]
- [[Formatting-Structure MLP|MLP-Types-Formatting-Structure-MLP]] (Late)

#### [[Semantic Disambiguation Mechanism|Mechanisms-Semantic-Disambiguation]]
- [[Semantic-Transformation MLP|MLP-Types-Semantic-Transformation-MLP]] (Middle)

#### [[Feature Construction Mechanism|Mechanisms-Feature-Construction]]
- [[Feature-Construction MLP|MLP-Types-Feature-Construction-MLP]] (Early, Middle)
- [[Latent-Feature MLP|MLP-Types-Latent-Feature-MLP]] (Middle)

#### [[Latent Feature Extraction Mechanism|Mechanisms-Latent-Feature-Extraction]]
- [[Latent-Feature MLP|MLP-Types-Latent-Feature-MLP]] (Middle)

---

### 8. Output Formatting & Rewrite Stack

#### [[Output Schema Enforcement Mechanism|Mechanisms-Output-Schema-Enforcement]]
- [[Formatting-Structure MLP|MLP-Types-Formatting-Structure-MLP]] (Late)

#### [[Formatting Preparation Mechanism|Mechanisms-Formatting-Preparation]]
- [[Formatting-Structure MLP|MLP-Types-Formatting-Structure-MLP]] (Late)

#### [[Response Polishing Mechanism|Mechanisms-Response-Polishing]]
- [[Response-Polishing MLP|MLP-Types-Response-Polishing-MLP]] (Final)

#### [[Completion Stabilization Mechanism|Mechanisms-Completion-Stabilization]]
- [[Completion-Stabilization MLP|MLP-Types-Completion-Stabilization-MLP]] (Final)

---

### 9. Stylistic & Persona Stack

#### [[Style Modulation Mechanism|Mechanisms-Style-Modulation]]
- [[Style-Modulation MLP|MLP-Types-Style-Modulation-MLP]] (Late)
- [[Semantic-Transformation MLP|MLP-Types-Semantic-Transformation-MLP]] (Middle)

#### [[Chain-of-Thought Scaffolding Mechanism|Mechanisms-Chain-of-Thought-Scaffolding]]
- [[Reasoning-Step MLP|MLP-Types-Reasoning-Step-MLP]] (Middle)

#### [[Semantic Transformation Mechanism|Mechanisms-Semantic-Transformation]]
- [[Semantic-Transformation MLP|MLP-Types-Semantic-Transformation-MLP]] (Middle)

#### [[Abstraction Mapping Mechanism|Mechanisms-Abstraction-Mapping]]
- [[Semantic-Transformation MLP|MLP-Types-Semantic-Transformation-MLP]] (Middle)

---

### Cross-Cutting: Architectural MLPs

#### [[Superposition Mechanism|Mechanisms-Superposition]]
- [[Superposition-Support MLP|MLP-Types-Superposition-Support-MLP]] (Middle, Late)

#### [[Representation Compression Mechanism|Mechanisms-Representation-Compression]]
- [[Representation-Compression MLP|MLP-Types-Representation-Compression-MLP]] (Early, Middle, Late)

---

## MLP vs Attention Heads

**Complementary roles:**
- **Attention heads** route information between token positions (selective copying, aggregation)
- **MLPs** transform information at each position (nonlinear feature combinations, knowledge retrieval)

**Computational pattern:**
- Attention: "Which tokens should influence this position?"
- MLP: "Given information at this position, what new features should I compute?"

**Typical circuits combine both:**
- Example: Factual Recall = Entity Heads (routing) + Entity-Integration MLP (transformation) + Schema-Retrieval MLP (knowledge access)

See [[Attention–MLP Composition|Mechanisms-Attention–MLP-Composition]] for details on coordination patterns.