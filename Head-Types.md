# Attention Head Types Index

This page provides a complete index of all attention head types organized by their primary mechanism.

## What Are Attention Heads?

Attention heads are the fundamental computational units within transformer layers. Each head learns to perform specific routing operations: which tokens should attend to which other tokens. Through training, heads develop specialized behaviors that implement higher-level computational mechanisms.

## How to Use This Table

- **Head** – Link to the detailed head type page
- **What it does** – Summarized from the head's own Summary section
- **Primary Mechanism** – The main computational transformation this head implements
- **Stack** – Functional grouping of related mechanisms
- **Depth range** – Where the head primarily operates (Early, Middle, Late, Final)

**One head, one listing:** Each head appears exactly once under its PRIMARY mechanism. While heads often participate in multiple mechanisms (polyfunctionality), individual head pages document both PRIMARY and SECONDARY mechanism participation.

---

| Head | What it does | Primary Mechanism | Stack | Depth range |
|------|--------------|-------------------|-------|-------------|
| [[Previous-Token Head\|Head-Types-Previous-Token-Head]] | Copies information from token t to position t+1, enabling shifted representation for induction circuits. | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | 1. Reasoning & Algorithmic | **Early** |
| [[Local Pattern Head\|Head-Types-Local-Pattern-Head]] | Detects character-level and subword patterns for spelling, capitalization, and morphology. | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | 1. Reasoning & Algorithmic | **Early** |
| [[Induction Head\|Head-Types-Induction-Head]] | Detects A B … A patterns and retrieves information following the first A to predict B. | [[Induction Mechanism\|Mechanisms-Induction]] | 1. Reasoning & Algorithmic | **Middle** |
| [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]] | Detects when current token appeared previously, marking repeats for downstream processing. | [[Induction Mechanism\|Mechanisms-Induction]] | 1. Reasoning & Algorithmic | **Middle** |
| [[Skip-Trigram Head\|Head-Types-Skip-Trigram-Head]] | Matches non-contiguous patterns A…B…C with intervening tokens for flexible pattern recognition. | [[Induction Mechanism\|Mechanisms-Induction]] | 1. Reasoning & Algorithmic | **Middle** |
| [[Algorithmic Continuation Head\|Head-Types-Algorithmic-Continuation-Head]] | Recognizes and continues algorithmic sequences like counting, days of week, systematic progressions. | [[Sequential Continuation Mechanism\|Mechanisms-Sequential-Continuation]] | 1. Reasoning & Algorithmic | **Middle** |
| [[Strategy Head\|Head-Types-Strategy-Head]] | Plans overall approach for complex tasks and adapts when strategies prove ineffective. | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | 1. Reasoning & Algorithmic | **Late** |
| [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]] | Manages reasoning processes including mode selection, quality monitoring, and error detection. | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | 1. Reasoning & Algorithmic | **Final** |
| [[Reference Resolution Head\|Head-Types-Reference-Resolution-Head]] | Performs early-stage reference resolution for pronouns, definite descriptions, and possessives. | [[Coreference Mechanism\|Mechanisms-Coreference]] | 2. Memory & Dependency | **Early** |
| [[Coreference Head\|Head-Types-Coreference-Head]] | Determines when different expressions refer to the same entity across complex reference chains. | [[Coreference Mechanism\|Mechanisms-Coreference]] | 2. Memory & Dependency | **Middle** |
| [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | Tracks syntactic and semantic dependencies across distant sequence positions (20-100+ tokens). | [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]] | 2. Memory & Dependency | **Middle** |
| [[Bridging Head\|Head-Types-Bridging-Head]] | Resolves bridging references requiring world knowledge inference (part-whole, role relations). | [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | 2. Memory & Dependency | **Middle** |
| [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | Maintains and updates changing state representations as entity properties evolve. | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | 2. Memory & Dependency | **Middle** |
| [[Instruction Head\|Head-Types-Instruction-Head]] | Identifies and processes user instructions and commands, distinguishing from descriptive content. | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | **Early** |
| [[System-Prompt Head\|Head-Types-System-Prompt-Head]] | Processes system prompts defining model role, constraints, and operational parameters. | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | **Early** |
| [[Task-Mode Head\|Head-Types-Task-Mode-Head]] | Determines overall task type: question answering, summarization, translation, creative writing, coding. | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | **Middle** |
| [[Mode-Switch Head\|Head-Types-Mode-Switch-Head]] | Detects and handles switches between operational modes within single interaction. | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | **Middle** |
| [[Output-Specification Head\|Head-Types-Output-Specification-Head]] | Enforces specific output format requirements from instruction (JSON, bullet points, length limits). | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | **Final** |
| [[Entity Head\|Head-Types-Entity-Head]] | Identifies and processes named entities, retrieving associated information from model parameters. | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | 4. Knowledge Retrieval | **Middle** |
| [[Fact Head\|Head-Types-Fact-Head]] | Retrieves factual relationships and propositions from model parameters for knowledge-intensive tasks. | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | 4. Knowledge Retrieval | **Middle** |
| [[Name-Mover Head\|Head-Types-Name-Mover-Head]] | Copies entity names to output positions where needed, central to IOI circuit. | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | 4. Knowledge Retrieval | **Late** |
| [[S-Inhibition Head\|Head-Types-S-Inhibition-Head]] | Suppresses incorrect or contextually inappropriate entities from generation. | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | 4. Knowledge Retrieval | **Late** |
| [[Copy-Suppression Head\|Head-Types-Copy-Suppression-Head]] | Prevents inappropriate copying or repetition, avoiding degenerate behaviors. | [[Factual Recall Mechanism\|Mechanisms-Factual-Recall]] | 4. Knowledge Retrieval | **Late** |
| [[Schema Retriever Head\|Head-Types-Schema-Retriever-Head]] | Retrieves structured knowledge schemas and templates for organized responses. | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | 4. Knowledge Retrieval | **Middle** |
| [[Content-Detection Head\|Head-Types-Content-Detection-Head]] | Detects potentially harmful or sensitive content across multiple safety categories. | [[Content Detection Mechanism\|Mechanisms-Content-Detection]] | 5. Safety | **Early** |
| [[Safety-Classification Head\|Head-Types-Safety-Classification-Head]] | Performs multi-class safety classification: violence, sexual content, self-harm, illegal activity. | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]] | 5. Safety | **Early** |
| [[Policy-Enforcement Head\|Head-Types-Policy-Enforcement-Head]] | Integrates safety signals and makes intermediate policy decisions to modulate generation. | [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | 5. Safety | **Late** |
| [[Refusal Head\|Head-Types-Refusal-Head]] | Implements final decision to refuse harmful requests by writing strong refusal signals. | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | 5. Safety | **Final** |
| [[Refusal-Modulation Head\|Head-Types-Refusal-Modulation-Head]] | Modulates tone of safety refusals to be firm but respectful, adding supportive language. | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | 5. Safety | **Final** |
| [[Redirect Head\|Head-Types-Redirect-Head]] | Generates constructive alternative suggestions when refusing harmful requests. | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | 5. Safety | **Final** |
| [[Safety-Persona Head\|Head-Types-Safety-Persona-Head]] | Maintains safety-conscious persona and ethical framing in final outputs. | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | 5. Safety | **Final** |
| [[Topic-Relevance Head\|Head-Types-Topic-Relevance-Head]] | Identifies primary topic and determines which input parts are relevant to current task. | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | 6. Routing & Relevance | **Middle** |
| [[Focus Head\|Head-Types-Focus-Head]] | Concentrates attention on most salient elements for current generation step. | [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | 6. Routing & Relevance | **Late** |
| [[Router Head\|Head-Types-Router-Head]] | Routes query types to appropriate processing strategies or knowledge domains. | [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | 6. Routing & Relevance | **Late** |
| [[Global-Attention Head\|Head-Types-Global-Attention-Head]] | Maintains broad attention over entire context to integrate global information. | [[Global Attention Routing Mechanism\|Mechanisms-Global-Attention-Routing]] | 6. Routing & Relevance | **Final** |
| [[Implicit-RAG Routing Head\|Head-Types-Implicit-RAG-Routing-Head]] | Routes attention to knowledge-bearing context portions mimicking RAG patterns. | [[Global Attention Routing Mechanism\|Mechanisms-Global-Attention-Routing]] | 6. Routing & Relevance | **Final** |
| [[Delimiter Head\|Head-Types-Delimiter-Head]] | Detects and processes delimiter tokens marking boundaries: punctuation, special characters, whitespace. | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | 7. Structural & Boundary | **Early** |
| [[Boundary Head\|Head-Types-Boundary-Head]] | Identifies boundaries between major text segments: paragraphs, sections, conceptual blocks. | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | 7. Structural & Boundary | **Early** |
| [[Relative-Position Head\|Head-Types-Relative-Position-Head]] | Tracks and computes relative positions between tokens using structure-aware positions. | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | 7. Structural & Boundary | **Middle** |
| [[Sectioning Head\|Head-Types-Sectioning-Head]] | Understands and maintains document hierarchical structure: sections, subsections, nested levels. | [[Latent Feature Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]] | 7. Structural & Boundary | **Late** |
| [[Output-Schema Head\|Head-Types-Output-Schema-Head]] | Enforces adherence to specified output schemas: JSON, XML, YAML format requirements. | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | 8. Output Formatting & Rewrite | **Late** |
| [[List-Structure Head\|Head-Types-List-Structure-Head]] | Manages generation and formatting of lists: numbered, bullet points, nested enumerations. | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | 8. Output Formatting & Rewrite | **Late** |
| [[Key-Value Pairing Head\|Head-Types-Key‐Value-Pairing-Head]] | Manages key-value relationships in structured data, maintaining proper pairing and syntax. | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | 8. Output Formatting & Rewrite | **Late** |
| [[Structural-Block Head\|Head-Types-Structural-Block-Head]] | Organizes output into coherent structural blocks: paragraphs, code blocks, quoted sections. | [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | 8. Output Formatting & Rewrite | **Late** |
| [[Format-Consistency Head\|Head-Types-Format-Consistency-Head]] | Performs final-stage formatting consistency enforcement and rewriting for polish. | [[Response Polishing Mechanism\|Mechanisms-Response-Polishing]] | 8. Output Formatting & Rewrite | **Final** |
| [[Completion-Stabilization Head\|Head-Types-Completion-Stabilization-Head]] | Manages completion of generation, determining when output is sufficiently complete. | [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | 8. Output Formatting & Rewrite | **Final** |
| [[Tone Head\|Head-Types-Tone-Head]] | Modulates writing style, emotional tone, and narrative voice based on context. | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | 9. Stylistic & Persona | **Middle** |
| [[Explanation Head\|Head-Types-Explanation-Head]] | Generates explanatory content with appropriate depth and clarity for audience. | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | 9. Stylistic & Persona | **Late** |
| [[Persona Head\|Head-Types-Persona-Head]] | Establishes and maintains consistent persona including helpful assistant orientation. | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | 9. Stylistic & Persona | **Late** |
| [[Politeness Head\|Head-Types-Politeness-Head]] | Adjusts formality level and politeness markers based on social context. | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | 9. Stylistic & Persona | **Late** |
| [[Step-by-Step Head\|Head-Types-Step-by-Step-Head]] | Structures explanations as explicit step-by-step sequences with progressive disclosure. | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | 9. Stylistic & Persona | **Final** |
| [[Brand-Compliance Head\|Head-Types-Brand-Compliance-Head]] | Enforces adherence to brand guidelines and house style in final output. | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | 9. Stylistic & Persona | **Final** |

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
