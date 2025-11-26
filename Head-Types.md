# Attention Head Types Index

This page provides a complete index of all attention head types organized by their primary mechanism.

## What Are Attention Heads?

Attention heads are the fundamental computational units within transformer layers. Each head learns to perform specific routing operations: which tokens should attend to which other tokens. Through training, heads develop specialized behaviors that implement higher-level computational mechanisms.

## How to Use This Table

- **Head** – Link to the detailed head type page
- **Primary Mechanism** – The main computational transformation this head implements
- **Stack** – Functional grouping of related mechanisms
- **Depth range** – Where the head primarily operates (Early, Middle, Late, Final)

**One head, one listing:** Each head appears exactly once under its PRIMARY mechanism. While heads often participate in multiple mechanisms (polyfunctionality), individual head pages document both PRIMARY and SECONDARY mechanism participation.

---

| Head | Primary Mechanism | Stack | Depth range |
|------|-------------------|-------|-------------|
| [[Previous-Token Head\|Head-Types-Previous-Token-Head]] | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | 1. Reasoning & Algorithmic | [Depth TBD] |
| [[Local Pattern Head\|Head-Types-Local-Pattern-Head]] | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | 1. Reasoning & Algorithmic | [Depth TBD] |
| [[Induction Head\|Head-Types-Induction-Head]] | [[Induction Mechanism\|Mechanisms-Induction]] | 1. Reasoning & Algorithmic | [Depth TBD] |
| [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]] | [[Induction Mechanism\|Mechanisms-Induction]] | 1. Reasoning & Algorithmic | [Depth TBD] |
| [[Skip-Trigram Head\|Head-Types-Skip-Trigram-Head]] | [[Induction Mechanism\|Mechanisms-Induction]] | 1. Reasoning & Algorithmic | [Depth TBD] |
| [[Algorithmic Continuation Head\|Head-Types-Algorithmic-Continuation-Head]] | [[Sequential Continuation Mechanism\|Mechanisms-Sequential-Continuation]] | 1. Reasoning & Algorithmic | [Depth TBD] |
| [[Strategy Head\|Head-Types-Strategy-Head]] | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | 1. Reasoning & Algorithmic | [Depth TBD] |
| [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | 1. Reasoning & Algorithmic | [Depth TBD] |
| [[Reference Resolution Head\|Head-Types-Reference-Resolution-Head]] | [[Coreference Mechanism\|Mechanisms-Coreference]] | 2. Memory & Dependency | [Depth TBD] |
| [[Coreference Head\|Head-Types-Coreference-Head]] | [[Coreference Mechanism\|Mechanisms-Coreference]] | 2. Memory & Dependency | [Depth TBD] |
| [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]] | 2. Memory & Dependency | [Depth TBD] |
| [[Bridging Head\|Head-Types-Bridging-Head]] | [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | 2. Memory & Dependency | [Depth TBD] |
| [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | 2. Memory & Dependency | [Depth TBD] |
| [[Instruction Head\|Head-Types-Instruction-Head]] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | [Depth TBD] |
| [[System-Prompt Head\|Head-Types-System-Prompt-Head]] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | [Depth TBD] |
| [[Task-Mode Head\|Head-Types-Task-Mode-Head]] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | [Depth TBD] |
| [[Mode-Switch Head\|Head-Types-Mode-Switch-Head]] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | [Depth TBD] |
| [[Output-Specification Head\|Head-Types-Output-Specification-Head]] | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | [Depth TBD] |
| [[Entity Head\|Head-Types-Entity-Head]] | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | 4. Knowledge Retrieval | [Depth TBD] |
| [[Fact Head\|Head-Types-Fact-Head]] | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | 4. Knowledge Retrieval | [Depth TBD] |
| [[Name-Mover Head\|Head-Types-Name-Mover-Head]] | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | 4. Knowledge Retrieval | [Depth TBD] |
| [[S-Inhibition Head\|Head-Types-S-Inhibition-Head]] | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | 4. Knowledge Retrieval | [Depth TBD] |
| [[Copy-Suppression Head\|Head-Types-Copy-Suppression-Head]] | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | 4. Knowledge Retrieval | [Depth TBD] |
| [[Schema Retriever Head\|Head-Types-Schema-Retriever-Head]] | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | 4. Knowledge Retrieval | [Depth TBD] |
| [[Content-Detection Head\|Head-Types-Content-Detection-Head]] | [[Content Detection Mechanism\|Mechanisms-Content-Detection]] | 5. Safety | [Depth TBD] |
| [[Safety-Classification Head\|Head-Types-Safety-Classification-Head]] | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]] | 5. Safety | [Depth TBD] |
| [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]] | [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | 5. Safety | [Depth TBD] |
| [[Refusal Head\|Head-Types-Refusal-Head]] | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | 5. Safety | [Depth TBD] |
| [[Refusal-Modulation Head\|Head-Types-Refusal-Modulation-Head]] | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | 5. Safety | [Depth TBD] |
| [[Redirect Head\|Head-Types-Redirect-Head]] | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | 5. Safety | [Depth TBD] |
| [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | 5. Safety | [Depth TBD] |
| [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | 6. Routing & Relevance | [Depth TBD] |
| [[Focus Head\|Head-Types-Focus-Head]] | [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | 6. Routing & Relevance | [Depth TBD] |
| [[Router Head\|Head-Types-Router-Head]] | [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | 6. Routing & Relevance | [Depth TBD] |
| [[Global-Attention Head\|Head-Types-Global-Attention-Head]] | [[Global Attention Routing Mechanism\|Mechanisms-Global-Attention-Routing]] | 6. Routing & Relevance | [Depth TBD] |
| [[Implicit-RAG Routing Head\|Head-Types-Implicit-RAG-Routing-Head]] | [[Global Attention Routing Mechanism\|Mechanisms-Global-Attention-Routing]] | 6. Routing & Relevance | [Depth TBD] |
| [[Delimiter Head\|Head-Types-Delimiter-Head]] | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | 7. Structural & Boundary | [Depth TBD] |
| [[Boundary Head\|Head-Types-Boundary-Head]] | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | 7. Structural & Boundary | [Depth TBD] |
| [[Relative-Position Head\|Head-Types-Relative-Position-Head]] | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | 7. Structural & Boundary | [Depth TBD] |
| [[Sectioning Head\|Head-Types-Sectioning-Head]] | [[Latent Feature Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]] | 7. Structural & Boundary | [Depth TBD] |
| [[Output-Schema Head\|Head-Types-Output-Schema-Head]] | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | 8. Output Formatting & Rewrite | [Depth TBD] |
| [[List-Structure Head\|Head-Types-List-Structure-Head]] | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | 8. Output Formatting & Rewrite | [Depth TBD] |
| [[Key–Value Pairing Head\|Head-Types-Key–Value-Pairing-Head]] | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | 8. Output Formatting & Rewrite | [Depth TBD] |
| [[Structural-Block Head\|Head-Types-Structural-Block-Head]] | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | 8. Output Formatting & Rewrite | [Depth TBD] |
| [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] | [[Response Polishing Mechanism\|Mechanisms-Response-Polishing]] | 8. Output Formatting & Rewrite | [Depth TBD] |
| [[Completion-Stabilization Head\|Head-Types-Completion-Stabilization-Head]] | [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | 8. Output Formatting & Rewrite | [Depth TBD] |
| [[Tone Head\|Head-Types-Tone-Head]] | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | 9. Stylistic & Persona | [Depth TBD] |
| [[Explanation Head\|Head-Types-Explanation-Head]] | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | 9. Stylistic & Persona | [Depth TBD] |
| [[Persona Head\|Head-Types-Persona-Head]] | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | 9. Stylistic & Persona | [Depth TBD] |
| [[Politeness Head\|Head-Types-Politeness-Head]] | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | 9. Stylistic & Persona | [Depth TBD] |
| [[Step-by-Step Head\|Head-Types-Step-by-Step-Head]] | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | 9. Stylistic & Persona | [Depth TBD] |
| [[Brand-Compliance Head\|Head-Types-Brand-Compliance-Head]] | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | 9. Stylistic & Persona | [Depth TBD] |

---

## Depth Model Reference

Attention heads refer to the **Depth Model**, which divides the transformer into functional zones:

- **Early** (0.00–0.15): surface cues, boundaries, lexical patterns  
- **Middle** (0.15–0.52): semantic construction, reasoning, entity processing  
- **Late** (0.52–0.88): routing, selection, formatting preparation  
- **Final** (0.88–1.00): polishing, safety, output constraints

See:  
[[Depth Model/Early]] · [[Depth Model/Middle]] · [[Depth Model/Late]] · [[Depth Model/Final]]

---

**Related Pages:**
- [[Mechanisms]] - Computational transformations organized by stack
- [[MLP-Types]] - MLP components organized by mechanism
- [[Circuits]] - Multi-mechanism integration patterns showing how heads work together
- [[Depth-Model]] - Functional zones across model depth
