# Attention Head Types Index

This page provides a complete index of all attention head types organized by their primary mechanism.

## What Are Attention Heads?

Attention heads are the fundamental computational units within transformer layers. Each head learns to perform specific routing operations: which tokens should attend to which other tokens. Through training, heads develop specialized behaviors that implement higher-level computational mechanisms.

## How to Use This Table

- **Stack:** Functional grouping of related mechanisms
- **Primary Mechanism:** The main computational transformation this head implements
- **Head:** Click through to see detailed behavior, attention patterns, depth range, and implementation notes

**One head, one listing:** Each head appears exactly once under its PRIMARY mechanism. While heads often participate in multiple mechanisms (polyfunctionality), individual head pages document both PRIMARY and SECONDARY mechanism participation.

---

| Stack | Primary Mechanism | Head |
|-------|-------------------|------|
| **Reasoning & Algorithmic** | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Previous-Token Head\|Head-Types-Previous-Token-Head]] |
| **Reasoning & Algorithmic** | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Local Pattern Head\|Head-Types-Local-Pattern-Head]] |
| **Reasoning & Algorithmic** | [[Induction Mechanism\|Mechanisms-Induction]] | [[Induction Head\|Head-Types-Induction-Head]] |
| **Reasoning & Algorithmic** | [[Induction Mechanism\|Mechanisms-Induction]] | [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]] |
| **Reasoning & Algorithmic** | [[Induction Mechanism\|Mechanisms-Induction]] | [[Skip-Trigram Head\|Head-Types-Skip-Trigram-Head]] |
| **Reasoning & Algorithmic** | [[Sequential Continuation Mechanism\|Mechanisms-Sequential-Continuation]] | [[Algorithmic Continuation Head\|Head-Types-Algorithmic-Continuation-Head]] |
| **Reasoning & Algorithmic** | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | [[Strategy Head\|Head-Types-Strategy-Head]] |
| **Reasoning & Algorithmic** | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] |
| **Memory & Dependency** | [[Coreference Mechanism\|Mechanisms-Coreference]] | [[Reference Resolution Head\|Head-Types-Reference-Resolution-Head]] |
| **Memory & Dependency** | [[Coreference Mechanism\|Mechanisms-Coreference]] | [[Coreference Head\|Head-Types-Coreference-Head]] |
| **Memory & Dependency** | [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]] | [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] |
| **Memory & Dependency** | [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | [[Bridging Head\|Head-Types-Bridging-Head]] |
| **Memory & Dependency** | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[State-Tracking Head\|Head-Types-State-Tracking-Head]] |
| **Instruction & Intent** | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Instruction Head\|Head-Types-Instruction-Head]] |
| **Instruction & Intent** | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[System-Prompt Head\|Head-Types-System-Prompt-Head]] |
| **Instruction & Intent** | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Task-Mode Head\|Head-Types-Task-Mode-Head]] |
| **Instruction & Intent** | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Mode-Switch Head\|Head-Types-Mode-Switch-Head]] |
| **Instruction & Intent** | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | [[Output-Specification Head\|Head-Types-Output-Specification-Head]] |
| **Knowledge Retrieval** | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | [[Entity Head\|Head-Types-Entity-Head]] |
| **Knowledge Retrieval** | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | [[Fact Head\|Head-Types-Fact-Head]] |
| **Knowledge Retrieval** | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | [[Name-Mover Head\|Head-Types-Name-Mover-Head]] |
| **Knowledge Retrieval** | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | [[S-Inhibition Head\|Head-Types-S-Inhibition-Head]] |
| **Knowledge Retrieval** | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | [[Copy-Suppression Head\|Head-Types-Copy-Suppression-Head]] |
| **Knowledge Retrieval** | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | [[Schema Retriever Head\|Head-Types-Schema-Retriever-Head]] |
| **Safety** | [[Content Detection Mechanism\|Mechanisms-Content-Detection]] | [[Content-Detection Head\|Head-Types-Content-Detection-Head]] |
| **Safety** | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]] | [[Safety-Classification Head\|Head-Types-Safety-Classification-Head]] |
| **Safety** | [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]] |
| **Safety** | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | [[Refusal Head\|Head-Types-Refusal-Head]] |
| **Safety** | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | [[Refusal-Modulation Head\|Head-Types-Refusal-Modulation-Head]] |
| **Safety** | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | [[Redirect Head\|Head-Types-Redirect-Head]] |
| **Safety** | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] |
| **Routing & Relevance** | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] |
| **Routing & Relevance** | [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | [[Focus Head\|Head-Types-Focus-Head]] |
| **Routing & Relevance** | [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | [[Router Head\|Head-Types-Router-Head]] |
| **Routing & Relevance** | [[Global Attention Routing Mechanism\|Mechanisms-Global-Attention-Routing]] | [[Global-Attention Head\|Head-Types-Global-Attention-Head]] |
| **Routing & Relevance** | [[Global Attention Routing Mechanism\|Mechanisms-Global-Attention-Routing]] | [[Implicit-RAG Routing Head\|Head-Types-Implicit-RAG-Routing-Head]] |
| **Structural & Boundary** | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | [[Delimiter Head\|Head-Types-Delimiter-Head]] |
| **Structural & Boundary** | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | [[Boundary Head\|Head-Types-Boundary-Head]] |
| **Structural & Boundary** | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | [[Relative-Position Head\|Head-Types-Relative-Position-Head]] |
| **Structural & Boundary** | [[Latent Feature Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]] | [[Sectioning Head\|Head-Types-Sectioning-Head]] |
| **Output Formatting & Rewrite** | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Output-Schema Head\|Head-Types-Output-Schema-Head]] |
| **Output Formatting & Rewrite** | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[List-Structure Head\|Head-Types-List-Structure-Head]] |
| **Output Formatting & Rewrite** | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Key–Value Pairing Head\|Head-Types-Key–Value-Pairing-Head]] |
| **Output Formatting & Rewrite** | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Structural-Block Head\|Head-Types-Structural-Block-Head]] |
| **Output Formatting & Rewrite** | [[Response Polishing Mechanism\|Mechanisms-Response-Polishing]] | [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] |
| **Output Formatting & Rewrite** | [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | [[Completion-Stabilization Head\|Head-Types-Completion-Stabilization-Head]] |
| **Stylistic & Persona** | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Tone Head\|Head-Types-Tone-Head]] |
| **Stylistic & Persona** | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Explanation Head\|Head-Types-Explanation-Head]] |
| **Stylistic & Persona** | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Persona Head\|Head-Types-Persona-Head]] |
| **Stylistic & Persona** | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | [[Politeness Head\|Head-Types-Politeness-Head]] |
| **Stylistic & Persona** | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | [[Step-by-Step Head\|Head-Types-Step-by-Step-Head]] |
| **Stylistic & Persona** | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | [[Brand-Compliance Head\|Head-Types-Brand-Compliance-Head]] |

---

**Related Pages:**
- [[Mechanisms]] - Computational transformations organized by stack
- [[MLP-Types]] - MLP components organized by mechanism
- [[Circuits]] - Multi-mechanism integration patterns showing how heads work together
- [[Depth-Model]] - Functional zones across model depth
