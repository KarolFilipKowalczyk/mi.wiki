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
| [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]] | Lexical-Feature MLP sharpens raw token embeddings into disentangled lexical dimensions such as casing, punctuation, numerics, and symbol classes | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | 1. Reasoning & Algorithmic | Early |
| [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] | Reasoning-Step MLP transforms intermediate semantic, numerical, and task-control signals into explicit step-level reasoning representations at each token position | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | 1. Reasoning & Algorithmic | Middle → Late |
| [[Bridging-Inference MLP\|MLP-Types-Bridging-Inference-MLP]] | Bridging-Inference MLP constructs implicit relational links between concepts, entities, or events that are not explicitly stated but required for coherent interpretation | [[Bridging Inference Mechanism\|Mechanisms-Bridging-Inference]] | 2. Memory & Dependency | Middle → Late |
| [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | Entity-Integration MLP fuses entity mentions, attributes, and relational cues into coherent, context-stable entity representations | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | 2. Memory & Dependency | Middle → Late |
| [[Schema-Retrieval MLP\|MLP-Types-Schema-Retrieval-MLP]] | Schema-Retrieval MLP activates latent template-like knowledge structures—causal patterns, procedural templates, definitional frames, and narrative arcs—based on contextual and linguistic cues | [[Schema Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | 2. Memory & Dependency | Middle |
| [[Semantic-Integration MLP\|MLP-Types-Semantic-Integration-MLP]] | Semantic-Integration MLP merges lexical cues, entity features, relational signals, and contextual information into coherent mid-level semantic representations | [[Semantic Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | 2. Memory & Dependency | Early → Middle |
| [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] | Instruction-Cue MLP extracts directive signals from user text by mapping imperative verbs, question markers, and format cues into stable instruction vectors | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | Early |
| [[Task-State MLP\|MLP-Types-Task-State-MLP]] | Task-State MLP encodes the model's current task mode—such as summarizing, explaining, listing, translating, or reasoning step-by-step—into stable latent vectors | [[Task Mode Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | 3. Instruction & Intent | Middle |
| [[Policy-Enforcement MLP\|MLP-Types-Policy-Enforcement-MLP]] | Policy-Enforcement MLP converts semantic risk assessments into policy-action vectors that define how the model must behave under alignment rules | [[Policy Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | 5. Safety | Middle → Late |
| [[Redirection MLP\|MLP-Types-Redirection-MLP]] | Redirection MLP generates safe alternative responses when a user request cannot be answered directly due to safety or policy constraints | [[Redirection Mechanism\|Mechanisms-Redirection-Mechanism]] | 5. Safety | Late |
| [[Refusal MLP\|MLP-Types-Refusal-MLP]] | Refusal MLP is the final safety-stage module that transforms alignment and policy constraints into concrete refusal behavior | [[Refusal Mechanism\|Mechanisms-Refusal-Mechanism]] | 5. Safety | Late → Final |
| [[Safety-Classification MLP\|MLP-Types-Safety-Classification-MLP]] | Safety-Classification MLP performs mid-level semantic safety analysis, interpreting the meaning of potentially unsafe content rather than relying on keyword cues alone | [[Safety Classification Mechanism\|Mechanisms-Safety-Classification]] | 5. Safety | Middle |
| [[Safety-Persona MLP\|MLP-Types-Safety-Persona-MLP]] | Safety-Persona MLP shapes the tone, affect, and communicative style the model uses when responding to sensitive or high-risk content | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | 5. Safety | Late → Final |
| [[Shallow-Safety MLP\|MLP-Types-Shallow-Safety-MLP]] | Shallow-Safety MLP performs early detection of potentially unsafe content using surface-form cues such as explicit keywords, local lexical patterns, and shallow request phrasing | [[Content Detection Mechanism\|Mechanisms-Content-Detection]] | 5. Safety | Early |
| [[Context-Selection MLP\|MLP-Types-Context-Selection-MLP]] | Context-Selection MLP produces vectors that indicate which spans of earlier text—sentences, paragraphs, dialog turns, or long-range references—are relevant to the current token | [[Context Selection Mechanism\|Mechanisms-Context-Selection]] | 6. Routing & Relevance | Middle |
| [[Focus-Selection MLP\|MLP-Types-Focus-Selection-MLP]] | Focus-Selection MLP determines which semantic features, entities, or topical elements should receive heightened attention for the current token | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | 6. Routing & Relevance | Middle |
| [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | Routing-Control MLP produces routing vectors that determine which internal computational pathways—reasoning, retrieval, narrative flow, formatting, safety—should be prioritized | [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | 6. Routing & Relevance | Middle |
| [[Topic-Mode MLP\|MLP-Types-Topic-Mode-MLP]] | Topic-Mode MLP constructs latent vectors representing the model's active topical regime, such as scientific, technical, conversational, narrative, or argumentative | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | 6. Routing & Relevance | Middle |
| [[Topic-Routing MLP\|MLP-Types-Topic-Routing-MLP]] | Topic-Routing MLP generates routing signals that guide the model toward topic-appropriate processing pathways, such as scientific reasoning, narrative construction, or conversational generation | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | 6. Routing & Relevance | Middle |
| [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] | Boundary-Signal MLP extracts higher-level structural cues—topic shifts, paragraph transitions, list-item boundaries, and semantic segmentation—from delimiter patterns and contextual changes | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]] | 7. Structural & Boundary | Early → Middle |
| [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]] | Delimiter-Normalization MLP converts heterogeneous punctuation and formatting delimiters into unified boundary-feature vectors | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]] | 7. Structural & Boundary | Early |
| [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | Feature-Construction MLP builds the transformer's first stable semantic feature representations from lexical, structural, and early contextual inputs | [[Feature Construction Mechanism\|Mechanisms-Feature-Construction]] | 7. Structural & Boundary | Early → Middle |
| [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | Latent-Feature MLP constructs abstract, high-level internal representations that support reasoning, semantic integration, topic adaptation, and task-mode stabilization | [[Latent Feature Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]] | 7. Structural & Boundary | Middle |
| [[Relevance-Filtering MLP\|MLP-Types-Relevance-Filtering-MLP]] | Relevance-Filtering MLP evaluates which semantic features should be strengthened or suppressed at a given token | [[Relevance Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | 7. Structural & Boundary | Middle |
| [[Semantic-Transformation MLP\|MLP-Types-Semantic-Transformation-MLP]] | Semantic-Transformation MLP performs mid-level meaning adjustment and refinement inside the transformer | [[Abstraction Mapping Mechanism\|Mechanisms-Abstraction-Mapping]] | 7. Structural & Boundary | Middle |
| [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | Completion-Stabilization MLP ensures that the final segment of generated output remains coherent, complete, and structurally well-formed | [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | 8. Output Formatting & Rewrite | Final |
| [[Formatting-Structure MLP\|MLP-Types-Formatting-Structure-MLP]] | Formatting-Structure MLP produces abstract structural cues that determine the layout and organizational form of generated output—lists, paragraphs, code blocks, headers, or nested structures | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]] | 8. Output Formatting & Rewrite | Late |
| [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] | Response-Polishing MLP performs final-stage refinement of the model's output | [[Response Polishing Mechanism\|Mechanisms-Response-Polishing]] | 9. Stylistic & Persona | Final |
| [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] | Style-Modulation MLP controls the tone, register, and stylistic mode of the model's responses | [[Style Modulation Mechanism\|Mechanisms-Style-Modulation]] | 9. Stylistic & Persona | Late |
| [[Representation-Compression MLP\|MLP-Types-Representation-Compression-MLP]] | Representation-Compression MLP reduces the dimensionality of the residual stream by packing many semantic, lexical, structural, and contextual features into a compressed latent subspace | [[Representation Compression Mechanism\|Mechanisms-Representation-Compression]] | Cross-Cutting | Early |
| [[Superposition-Support MLP\|MLP-Types-Superposition-Support-MLP]] | Superposition-Support MLP enables the model to store many features within the same representational subspace without losing their separability | [[Superposition Mechanism\|Mechanisms-Superposition]] | Cross-Cutting | Middle → Late |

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
