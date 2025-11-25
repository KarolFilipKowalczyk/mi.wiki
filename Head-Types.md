# Attention Head Types Index

This page provides a complete index of all attention head types organized by functional stack and mechanism.

## What Are Attention Heads?

Attention heads are the fundamental computational units within transformer layers. Each head learns to perform specific routing operations: which tokens should attend to which other tokens. Through training, heads develop specialized behaviors that implement higher-level computational mechanisms.

## Why Organized by Stacks and Mechanisms?

Heads are **implementation components** that realize higher-level computations:

1. **Stacks** group related computational functions (e.g., "Reasoning & Algorithmic")
2. **Mechanisms** describe specific computations (e.g., "Pattern Completion")
3. **Head Types** are the components that implement those mechanisms (e.g., "Induction Head")

**Navigation:** To understand transformer computation, start with [[Mechanisms]] organized by functional stack. Each mechanism page lists implementing heads. This index provides the complete hierarchy for reference.

**Polyfunctionality:** Most heads participate in multiple mechanisms. Each head page documents its PRIMARY mechanism (main function) and SECONDARY mechanisms (supporting roles).

---

## Notes on This Index

**Depth notation:**
- **Early:** 0.00-0.25 - Surface processing, detection
- **Middle:** 0.25-0.70 - Core computation, knowledge
- **Late:** 0.70-0.88 - Integration, routing
- **Final:** 0.88-1.00 - Constraints, safety, formatting

**Multiple listings:** Some heads appear under multiple mechanisms because they serve multiple computational functions (polyfunctionality).

**Primary vs Secondary:** Each head page documents which mechanism is PRIMARY (main function) and which are SECONDARY (supporting roles).

---

## Complete Index by Stack

### 1. Reasoning & Algorithmic Stack

#### [[Pattern Completion Mechanism|Mechanisms-Pattern-Completion]]
- [[Previous-Token Head|Head-Types-Previous-Token-Head]] (Early)
- [[Duplicate-Token Head|Head-Types-Duplicate-Token-Head]] (Middle)
- [[Induction Head|Head-Types-Induction-Head]] (Middle)
- [[Skip-Trigram Head|Head-Types-Skip-Trigram-Head]] (Middle)

#### [[Induction Mechanism|Mechanisms-Induction]]
- [[Previous-Token Head|Head-Types-Previous-Token-Head]] (Early)
- [[Induction Head|Head-Types-Induction-Head]] (Middle)
- [[Duplicate-Token Head|Head-Types-Duplicate-Token-Head]] (Middle)

#### [[Sequential Continuation Mechanism|Mechanisms-Sequential-Continuation]]
- [[Algorithmic-Continuation Head|Head-Types-Algorithmic-Continuation-Head]] (Middle)

#### [[Multi-Step Inference Mechanism|Mechanisms-Multi-Step-Inference]]
- [[Strategy Head|Head-Types-Strategy-Head]] (Late)
- [[Reasoning-Oversight Head|Head-Types-Reasoning-Oversight-Head]] (Final)

#### [[Logical Inference Mechanism|Mechanisms-Logical-Inference]]
- [[Reasoning-Oversight Head|Head-Types-Reasoning-Oversight-Head]] (Final)

#### [[Counterfactual Reasoning Mechanism|Mechanisms-Counterfactual-Reasoning]]
- [[Strategy Head|Head-Types-Strategy-Head]] (Late)
- [[Reasoning-Oversight Head|Head-Types-Reasoning-Oversight-Head]] (Final)

---

### 2. Memory & Dependency Stack

#### [[Coreference Mechanism|Mechanisms-Coreference]]
- [[Reference-Resolution Head|Head-Types-Reference-Resolution-Head]] (Early)
- [[Coreference Head|Head-Types-Coreference-Head]] (Middle)

#### [[Long-Range Dependency Mechanism|Mechanisms-Long-Range-Dependency]]
- [[Long-Range-Dependency Head|Head-Types-Long-Range-Dependency-Head]] (Middle)

#### [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[Duplicate-Token Head|Head-Types-Duplicate-Token-Head]] (Middle)
- [[State-Tracking Head|Head-Types-State-Tracking-Head]] (Middle)

#### [[Bridging Inference Mechanism|Mechanisms-Bridging-Inference]]
- [[Bridging Head|Head-Types-Bridging-Head]] (Middle)

---

### 3. Instruction & Intent Stack

#### [[Task Mode Detection Mechanism|Mechanisms-Task-Mode-Detection]]
- [[Instruction Head|Head-Types-Instruction-Head]] (Early)
- [[System-Prompt Head|Head-Types-System-Prompt-Head]] (Early)
- [[Task-Mode Head|Head-Types-Task-Mode-Head]] (Middle)
- [[Mode-Switch Head|Head-Types-Mode-Switch-Head]] (Middle)
- [[Output-Specification Head|Head-Types-Output-Specification-Head]] (Final)

#### [[Local Pattern Detection Mechanism|Mechanisms-Local-Pattern-Detection]]
- [[Local-Pattern Head|Head-Types-Local-Pattern-Head]] (Early)
- [[Delimiter Head|Head-Types-Delimiter-Head]] (Early)
- [[Boundary Head|Head-Types-Boundary-Head]] (Early)

#### [[Semantic Routing Mechanism|Mechanisms-Semantic-Routing]]
- [[Task-Mode Head|Head-Types-Task-Mode-Head]] (Middle)
- [[Router Head|Head-Types-Router-Head]] (Late)

#### [[Context Selection Mechanism|Mechanisms-Context-Selection]]
- [[Instruction Head|Head-Types-Instruction-Head]] (Early)
- [[Topic-Relevance Head|Head-Types-Topic-Relevance-Head]] (Middle)
- [[Focus Head|Head-Types-Focus-Head]] (Late)

---

### 4. Knowledge Retrieval Stack

#### [[Factual Recall Mechanism|Mechanisms-Factual-Recall]]
- [[Fact Head|Head-Types-Fact-Head]] (Middle)
- [[Entity Head|Head-Types-Entity-Head]] (Middle)

#### [[Entity Tracking Mechanism|Mechanisms-Entity-Tracking]]
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[Coreference Head|Head-Types-Coreference-Head]] (Middle)
- [[Duplicate-Token Head|Head-Types-Duplicate-Token-Head]] (Middle)

#### [[Schema Retrieval Mechanism|Mechanisms-Schema-Retrieval]]
- [[Schema-Retriever Head|Head-Types-Schema-Retriever-Head]] (Middle)

#### [[Early Knowledge Activation Mechanism|Mechanisms-Early-Knowledge-Activation]]
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[Topic-Relevance Head|Head-Types-Topic-Relevance-Head]] (Middle)

#### Output Routing Mechanism (IOI Circuit)
- [[Duplicate-Token Head|Head-Types-Duplicate-Token-Head]] (Middle)
- [[Name-Mover Head|Head-Types-Name-Mover-Head]] (Late)
- [[S-Inhibition Head|Head-Types-S-Inhibition-Head]] (Late)
- [[Copy-Suppression Head|Head-Types-Copy-Suppression-Head]] (Late)

---

### 5. Safety Stack

#### [[Content Detection Mechanism|Mechanisms-Content-Detection]]
- [[Content-Detection Head|Head-Types-Content-Detection-Head]] (Early)

#### [[Safety Classification Mechanism|Mechanisms-Safety-Classification]]
- [[Safety-Classification Head|Head-Types-Safety-Classification-Head]] (Early)

#### [[Policy Enforcement Mechanism|Mechanisms-Policy-Enforcement]]
- [[Policy-Enforcement Head|Head-Types-Policy-Enforcement-Head]] (Late)

#### [[Refusal Mechanism|Mechanisms-Refusal-Mechanism]]
- [[Refusal Head|Head-Types-Refusal-Head]] (Final)
- [[Redirect Head|Head-Types-Redirect-Head]] (Final)
- [[Refusal-Modulation Head|Head-Types-Refusal-Modulation-Head]] (Final)
- [[Safety-Persona Head|Head-Types-Safety-Persona-Head]] (Final)

#### [[Redirection Mechanism|Mechanisms-Redirection-Mechanism]]
- [[Redirect Head|Head-Types-Redirect-Head]] (Final)

---

### 6. Routing & Relevance Stack

#### [[Relevance Filtering Mechanism|Mechanisms-Relevance-Filtering]]
- [[Topic-Relevance Head|Head-Types-Topic-Relevance-Head]] (Middle)

#### [[Context Selection Mechanism|Mechanisms-Context-Selection]]
- [[Topic-Relevance Head|Head-Types-Topic-Relevance-Head]] (Middle)
- [[Focus Head|Head-Types-Focus-Head]] (Late)

#### [[Routing Control Mechanism|Mechanisms-Routing-Control]]
- [[Router Head|Head-Types-Router-Head]] (Late)

#### [[Semantic Routing Mechanism|Mechanisms-Semantic-Routing]]
- [[Router Head|Head-Types-Router-Head]] (Late)
- [[Global-Attention Head|Head-Types-Global-Attention-Head]] (Final)

#### [[Global Attention Routing Mechanism|Mechanisms-Global-Attention-Routing]]
- [[Global-Attention Head|Head-Types-Global-Attention-Head]] (Final)
- [[Implicit-RAG-Routing Head|Head-Types-Implicit-RAG-Routing-Head]] (Final)

---

### 7. Structural & Boundary Stack

#### [[Local Pattern Detection Mechanism|Mechanisms-Local-Pattern-Detection]]
- [[Local-Pattern Head|Head-Types-Local-Pattern-Head]] (Early)
- [[Delimiter Head|Head-Types-Delimiter-Head]] (Early)
- [[Boundary Head|Head-Types-Boundary-Head]] (Early)
- [[Relative-Position Head|Head-Types-Relative-Position-Head]] (Middle)

#### [[Next-Token Structuring Mechanism|Mechanisms-Next-Token-Structuring]]
- [[Previous-Token Head|Head-Types-Previous-Token-Head]] (Early)
- [[Output-Schema Head|Head-Types-Output-Schema-Head]] (Late)

#### [[Semantic Disambiguation Mechanism|Mechanisms-Semantic-Disambiguation]]
- [[Coreference Head|Head-Types-Coreference-Head]] (Middle)
- [[Entity Head|Head-Types-Entity-Head]] (Middle)
- [[Relative-Position Head|Head-Types-Relative-Position-Head]] (Middle)

#### [[Feature Construction Mechanism|Mechanisms-Feature-Construction]]
- [[Boundary Head|Head-Types-Boundary-Head]] (Early)
- [[Sectioning Head|Head-Types-Sectioning-Head]] (Late)

#### [[Latent Feature Extraction Mechanism|Mechanisms-Latent-Feature-Extraction]]
- [[Relative-Position Head|Head-Types-Relative-Position-Head]] (Middle)
- [[Sectioning Head|Head-Types-Sectioning-Head]] (Late)

---

### 8. Output Formatting & Rewrite Stack

#### [[Output Schema Enforcement Mechanism|Mechanisms-Output-Schema-Enforcement]]
- [[Output-Schema Head|Head-Types-Output-Schema-Head]] (Late)
- [[List-Structure Head|Head-Types-List-Structure-Head]] (Late)
- [[Key–Value-Pairing Head|Head-Types-Key–Value-Pairing-Head]] (Late)
- [[Structural-Block Head|Head-Types-Structural-Block-Head]] (Late)

#### [[Formatting Preparation Mechanism|Mechanisms-Formatting-Preparation]]
- [[Output-Schema Head|Head-Types-Output-Schema-Head]] (Late)
- [[Sectioning Head|Head-Types-Sectioning-Head]] (Late)

#### [[Response Polishing Mechanism|Mechanisms-Response-Polishing]]
- [[Format-Consistency Head|Head-Types-Format-Consistency-Head]] (Final)

#### [[Completion Stabilization Mechanism|Mechanisms-Completion-Stabilization]]
- [[Completion-Stabilization Head|Head-Types-Completion-Stabilization-Head]] (Final)

---

### 9. Stylistic & Persona Stack

#### [[Style Modulation Mechanism|Mechanisms-Style-Modulation]]
- [[Tone Head|Head-Types-Tone-Head]] (Middle)
- [[Persona Head|Head-Types-Persona-Head]] (Late)
- [[Politeness Head|Head-Types-Politeness-Head]] (Late)
- [[Explanation Head|Head-Types-Explanation-Head]] (Late)
- [[Brand-Compliance Head|Head-Types-Brand-Compliance-Head]] (Final)

#### [[Chain-of-Thought Scaffolding Mechanism|Mechanisms-Chain-of-Thought-Scaffolding]]
- [[Strategy Head|Head-Types-Strategy-Head]] (Late)
- [[Step-by-Step Head|Head-Types-Step-by-Step-Head]] (Final)
- [[Reasoning-Oversight Head|Head-Types-Reasoning-Oversight-Head]] (Final)

#### [[Semantic Transformation Mechanism|Mechanisms-Semantic-Transformation]]
- [[Tone Head|Head-Types-Tone-Head]] (Middle)
- [[Explanation Head|Head-Types-Explanation-Head]] (Late)

#### [[Abstraction Mapping Mechanism|Mechanisms-Abstraction-Mapping]]
- [[Explanation Head|Head-Types-Explanation-Head]] (Late)
- [[Step-by-Step Head|Head-Types-Step-by-Step-Head]] (Final)