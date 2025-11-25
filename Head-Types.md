# Attention Head Types Index

This page provides a complete index of all attention head types organized by functional stack and mechanism.

## What Are Attention Heads?

Attention heads are the fundamental computational units within transformer layers. Each head learns to perform specific routing operations: which tokens should attend to which other tokens. Through training, heads develop specialized behaviors that implement higher-level computational mechanisms.

## How to Use This Table

- **Stack:** Functional grouping of related mechanisms
- **Mechanism:** The computational transformation being implemented
- **Head:** Click through to see detailed behavior, attention patterns, and implementation notes
- **Depth:** Where the head operates (Early/Middle/Late/Final)

**Polyfunctionality:** Many heads appear multiple times because they participate in multiple mechanisms. Each head page documents PRIMARY (main function) and SECONDARY (supporting roles) mechanism participation.

**Depth ranges:**
- **Early** (0.00-0.25): Surface processing, detection, initial features
- **Middle** (0.25-0.70): Core computation, knowledge, reasoning
- **Late** (0.70-0.88): Integration, routing, strategy
- **Final** (0.88-1.00): Constraints, safety, formatting, completion

---

| Stack | Mechanism | Head | Depth |
|-------|-----------|------|-------|
| **Reasoning & Algorithmic** | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Previous-Token Head\|Head-Types-Previous-Token-Head]] | Early |
| **Reasoning & Algorithmic** | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]] | Middle |
| **Reasoning & Algorithmic** | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Induction Head\|Head-Types-Induction-Head]] | Middle |
| **Reasoning & Algorithmic** | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Skip-Trigram Head\|Head-Types-Skip-Trigram-Head]] | Middle |
| **Reasoning & Algorithmic** | [[Induction Mechanism\|Mechanisms-Induction]] | [[Previous-Token Head\|Head-Types-Previous-Token-Head]] | Early |
| **Reasoning & Algorithmic** | [[Induction Mechanism\|Mechanisms-Induction]] | [[Induction Head\|Head-Types-Induction-Head]] | Middle |
| **Reasoning & Algorithmic** | [[Induction Mechanism\|Mechanisms-Induction]] | [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]] | Middle |
| **Reasoning & Algorithmic** | [[Sequential Continuation Mechanism\|Mechanisms-Sequential-Continuation]] | [[Algorithmic Continuation Head\|Head-Types-Algorithmic-Continuation-Head]] | Middle |
| **Memory & Dependency** | [[Coreference Mechanism\|Mechanisms-Coreference]] | [[Reference Resolution Head\|Head-Types-Reference-Resolution-Head]] | Early |
| **Memory & Dependency** | [[Coreference Mechanism\|Mechanisms-Coreference]] | [[Coreference Head\|Head-Types-Coreference-Head]] | Middle |
| **Memory & Dependency** | [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]] | [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | Middle |
| **Memory & Dependency** | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Entity Head\|Head-Types-Entity-Head]] | Middle |
| **Memory & Dependency** | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Coreference Head\|Head-Types-Coreference-Head]] | Middle |
| **Memory & Dependency** | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]] | Middle |
| **Memory & Dependency** | [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | [[Bridging Head\|Head-Types-Bridging-Head]] | Middle |
| **Instruction & Intent** | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Instruction Head\|Head-Types-Instruction-Head]] | Early |
| **Instruction & Intent** | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[System-Prompt Head\|Head-Types-System-Prompt-Head]] | Early |
| **Instruction & Intent** | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Task-Mode Head\|Head-Types-Task-Mode-Head]] | Middle |
| **Instruction & Intent** | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Mode-Switch Head\|Head-Types-Mode-Switch-Head]] | Middle |
| **Instruction & Intent** | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Output-Specification Head\|Head-Types-Output-Specification-Head]] | Final |
| **Instruction & Intent** | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | [[Local Pattern Head\|Head-Types-Local-Pattern-Head]] | Early |
| **Instruction & Intent** | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | [[Router Head\|Head-Types-Router-Head]] | Late |
| **Knowledge Retrieval** | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | [[Entity Head\|Head-Types-Entity-Head]] | Middle |
| **Knowledge Retrieval** | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | [[Fact Head\|Head-Types-Fact-Head]] | Middle |
| **Knowledge Retrieval** | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | [[Name-Mover Head\|Head-Types-Name-Mover-Head]] | Late |
| **Knowledge Retrieval** | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Entity Head\|Head-Types-Entity-Head]] | Middle |
| **Knowledge Retrieval** | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Coreference Head\|Head-Types-Coreference-Head]] | Middle |
| **Knowledge Retrieval** | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]] | Middle |
| **Knowledge Retrieval** | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | [[Schema Retriever Head\|Head-Types-Schema-Retriever-Head]] | Middle |
| **Knowledge Retrieval** | [[Early Knowledge Activation Mechanism\|Mechanisms-Early-Knowledge-Activation]] | [[Entity Head\|Head-Types-Entity-Head]] | Middle |
| **Knowledge Retrieval** | [[Early Knowledge Activation Mechanism\|Mechanisms-Early-Knowledge-Activation]] | [[Fact Head\|Head-Types-Fact-Head]] | Middle |
| **Safety** | [[Content Detection Mechanism\|Mechanisms-Content-Detection]] | [[Content-Detection Head\|Head-Types-Content-Detection-Head]] | Early |
| **Safety** | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]] | [[Safety-Classification Head\|Head-Types-Safety-Classification-Head]] | Early |
| **Safety** | [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]] | Late |
| **Safety** | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | [[Refusal Head\|Head-Types-Refusal-Head]] | Final |
| **Safety** | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | [[Redirect Head\|Head-Types-Redirect-Head]] | Final |
| **Routing & Relevance** | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] | Middle |
| **Routing & Relevance** | [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | [[Focus Head\|Head-Types-Focus-Head]] | Late |
| **Routing & Relevance** | [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | [[Router Head\|Head-Types-Router-Head]] | Late |
| **Routing & Relevance** | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | [[Router Head\|Head-Types-Router-Head]] | Late |
| **Routing & Relevance** | [[Global Attention Routing Mechanism\|Mechanisms-Global-Attention-Routing]] | [[Global-Attention Head\|Head-Types-Global-Attention-Head]] | Final |
| **Routing & Relevance** | [[Global Attention Routing Mechanism\|Mechanisms-Global-Attention-Routing]] | [[Implicit-RAG Routing Head\|Head-Types-Implicit-RAG-Routing-Head]] | Final |
| **Structural & Boundary** | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | [[Delimiter Head\|Head-Types-Delimiter-Head]] | Early |
| **Structural & Boundary** | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | [[Boundary Head\|Head-Types-Boundary-Head]] | Early |
| **Structural & Boundary** | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | [[Local Pattern Head\|Head-Types-Local-Pattern-Head]] | Early |
| **Structural & Boundary** | [[Next-Token Structuring Mechanism\|Mechanisms-Next-Token-Structuring]] | [[Previous-Token Head\|Head-Types-Previous-Token-Head]] | Early |
| **Structural & Boundary** | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | [[Coreference Head\|Head-Types-Coreference-Head]] | Middle |
| **Structural & Boundary** | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | [[Relative-Position Head\|Head-Types-Relative-Position-Head]] | Middle |
| **Structural & Boundary** | [[Feature Construction Mechanism\|Mechanisms-Feature-Construction]] | [[Boundary Head\|Head-Types-Boundary-Head]] | Early |
| **Structural & Boundary** | [[Latent Feature Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]] | [[Relative-Position Head\|Head-Types-Relative-Position-Head]] | Middle |
| **Structural & Boundary** | [[Latent Feature Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]] | [[Sectioning Head\|Head-Types-Sectioning-Head]] | Late |
| **Output Formatting & Rewrite** | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Output-Schema Head\|Head-Types-Output-Schema-Head]] | Late |
| **Output Formatting & Rewrite** | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[List-Structure Head\|Head-Types-List-Structure-Head]] | Late |
| **Output Formatting & Rewrite** | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Key–Value Pairing Head\|Head-Types-Key–Value-Pairing-Head]] | Late |
| **Output Formatting & Rewrite** | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Structural-Block Head\|Head-Types-Structural-Block-Head]] | Late |
| **Output Formatting & Rewrite** | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]] | [[Output-Schema Head\|Head-Types-Output-Schema-Head]] | Late |
| **Output Formatting & Rewrite** | [[Response Polishing Mechanism\|Mechanisms-Response-Polishing]] | [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] | Final |
| **Output Formatting & Rewrite** | [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | [[Completion-Stabilization Head\|Head-Types-Completion-Stabilization-Head]] | Final |
| **Stylistic & Persona** | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Tone Head\|Head-Types-Tone-Head]] | Middle |
| **Stylistic & Persona** | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Explanation Head\|Head-Types-Explanation-Head]] | Late |
| **Stylistic & Persona** | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Persona Head\|Head-Types-Persona-Head]] | Late |
| **Stylistic & Persona** | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Politeness Head\|Head-Types-Politeness-Head]] | Late |
| **Stylistic & Persona** | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | [[Strategy Head\|Head-Types-Strategy-Head]] | Late |
| **Stylistic & Persona** | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] | Final |
| **Stylistic & Persona** | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | [[Step-by-Step Head\|Head-Types-Step-by-Step-Head]] | Final |

---

## Understanding Head Organization

**Stack → Mechanism → Head Hierarchy:**
- **Stacks** group related computational functions (9 stacks total)
- **Mechanisms** describe specific computational transformations (48 mechanisms)
- **Heads** are the attention components implementing those mechanisms (52 unique head types)

**Polyfunctionality (Multiple Listings):**
- Many heads appear multiple times because they participate in multiple mechanisms
- Example: **Duplicate-Token Head** appears in Pattern Completion, Induction, and Entity Tracking
- Each head's page documents PRIMARY mechanism (main function) and SECONDARY mechanisms (supporting roles)

**Implementation Notes:**
- Individual head pages include: attention patterns, expected ablation effects, example scenarios
- Many heads work in **circuits** (coordinated multi-head computation)
- See [[Circuits]] for multi-mechanism integration patterns

**Related Pages:**
- [[Mechanisms]] - Computational transformations organized by stack
- [[MLP-Types]] - MLP components organized by mechanism
- [[Circuits]] - Multi-mechanism integration patterns showing how heads work together
- [[Depth-Model]] - Functional zones across model depth
