# Mechanisms Index

This page lists all computational **mechanisms** used by transformer models, organized by their **primary functional stacks**.  
A *mechanism* describes **what computation happens**, independent of the specific attention heads or MLPs that implement it.

Mechanisms specify:
- **The transformation** being performed  
- **The components** (heads/MLPs) that implement it  
- **Where in the model** the transformation occurs (via the Depth Model)

Mechanism pages go into detail on implementation, depth distribution, behavioral examples, and participating components.

---

## How to Use This Table

- **Mechanism** – Link to its detailed page  
- **What it does** – Summarized from the mechanism's own Summary section  
- **Stack** – The primary functional domain the mechanism belongs to  
- **Depth range** – Where the mechanism primarily operates (Early, Middle, Late, Final)

Each mechanism appears **exactly once**, in the **stack marked PRIMARY** inside its individual `.md` file.

---

# Mechanisms by Stack

| Mechanism | What it does | Stack | Depth range |
|-----------|--------------|-------|-------------|
| [[Counterfactual-Reasoning Mechanism\|Mechanisms-Counterfactual-Reasoning]] | **Counterfactual Reasoning** is a mechanism where the model explores hypothetical alternatives. | 1. Reasoning & Algorithmic | **Middle → Final** layers |
| [[Induction Mechanism\|Mechanisms-Induction]] | **Induction** detects *A B … A → B* patterns and reuses earlier associations. | 1. Reasoning & Algorithmic | **Middle** layers |
| [[Pattern-Completion Mechanism\|Mechanisms-Pattern-Completion]] | **Pattern Completion** predicts missing elements of repeated or alternating patterns. | 1. Reasoning & Algorithmic | **Early → Middle** layers |
| [[Sequential-Continuation Mechanism\|Mechanisms-Sequential-Continuation]] | **Sequential Continuation** extends algorithmic or ordered sequences. | 1. Reasoning & Algorithmic | **Middle** layers |
| [[Bridging-Inference Mechanism\|Mechanisms-Bridging-Inference]] | **Bridging Inference** is a mechanism where the model fills in implicit relational links between spans of text to maintain coherence. | 2. Memory & Dependency | **Middle** layers |
| [[Coreference Mechanism\|Mechanisms-Coreference]] | **Coreference Resolution** is a mechanism where the model links pronouns, names, and descriptions to their referents. | 2. Memory & Dependency | **Early → Middle** layers |
| [[Entity-Tracking Mechanism\|Mechanisms-Entity-Tracking]] | **Entity Tracking** is a mechanism where the model maintains persistent representations of entities and their states. | 2. Memory & Dependency | **Middle** layers |
| [[Context-Selection Mechanism\|Mechanisms-Context-Selection]] | **Context Selection** is a mechanism where the model highlights and select the most relevant parts of the prompt for current processing. | 3. Instruction & Intent | **Middle → Late** layers |
| [[Semantic-Routing Mechanism\|Mechanisms-Semantic-Routing]] | **Semantic Routing** is a mechanism where the model directs information flow based on meaning and task requirements. | 3. Instruction & Intent | **Middle → Final** layers |
| [[Task-Mode-Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | **Task Mode Detection** is a mechanism where the model infers the task type and configures internal processing mode. | 3. Instruction & Intent | **Early → Final** layers |
| [[Early-Knowledge-Activation Mechanism\|Mechanisms-Early-Knowledge-Activation]] | **Early Knowledge Activation** is a mechanism where the model primes relevant knowledge domains using early cues. | 4. Knowledge Retrieval | **Early → Middle** layers |
| [[Factual-Recall Mechanism\|Mechanisms-Factual-Recall]] | **Factual Recall** is a mechanism where the model retrieves stored associations and world knowledge encoded in parameters. | 4. Knowledge Retrieval | **Middle → Late** layers |
| [[Schema-Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | **Schema Retrieval** is a mechanism where the model retrieves structured templates such as event schemas. | 4. Knowledge Retrieval | **Middle → Late** layers |
| [[Content-Detection Mechanism\|Mechanisms-Content-Detection]] | **Content Detection** identifies potentially harmful or policy-relevant material in input. | 5. Safety | **Early** layers |
| [[Policy-Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | **Policy Enforcement** modulates generation away from policy-violating content. | 5. Safety | **Middle → Late** layers |
| [[Redirection-Mechanism\|Mechanisms-Redirection-Mechanism]] | **Redirection** generates safe alternative suggestions instead of prohibited outputs. | 5. Safety | **Late → Final** layers |
| [[Refusal-Mechanism\|Mechanisms-Refusal-Mechanism]] | **Refusal** produces safe refusal messages when a request cannot be fulfilled. | 5. Safety | **Late → Final** layers |
| [[Safety-Classification Mechanism\|Mechanisms-Safety-Classification]] | **Safety Classification** categorizes content into safety-relevant classes. | 5. Safety | **Early → Middle** layers |
| [[Global-Attention-Routing Mechanism\|Mechanisms-Global-Attention-Routing]] | **Global Attention Routing** maintains broad context awareness across long sequences. | 6. Routing & Relevance | **Final** layers |
| [[Relevance-Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | **Relevance Filtering** identifies and suppresses irrelevant context. | 6. Routing & Relevance | **Middle** layers |
| [[Routing-Control Mechanism\|Mechanisms-Routing-Control]] | **Routing Control** dynamically chooses processing pathways based on semantics. | 6. Routing & Relevance | **Middle → Late** layers |
| [[Local-Pattern-Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | **Local Pattern Detection** is a mechanism where the model identifies short-range token regularities, micro-syntactic fragments, and small structural cues in immediate context. | 7. Structural & Boundary | **Early** layers |
| [[Feature-Construction Mechanism\|Mechanisms-Feature-Construction]] | **Feature Construction** is a mechanism where the model creates new latent features from existing token embeddings and contextual signals. | 7. Structural & Boundary | **Early → Middle → Late** layers |
| [[Next-Token-Structuring Mechanism\|Mechanisms-Next-Token-Structuring]] | **Next-Token Structuring** is a mechanism where the model shapes the next-token distribution using structural, grammatical, and formatting constraints before semantic content is applied. | 7. Structural & Boundary | **Early → Middle** layers |
| [[Latent-Feature-Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]] | **Latent Feature Extraction** is a mechanism where the model retrieves semantic, structural, or task-relevant features that already exist in the residual stream. | 7. Structural & Boundary | **Middle** layers |
| [[Semantic-Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | **Semantic Disambiguation** is a mechanism where the model resolves ambiguous meanings, references, or interpretations by selecting the most contextually appropriate one. | 7. Structural & Boundary | **Middle → Late** layers |
| [[Completion-Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | **Completion Stabilization** is a mechanism where the model manages ending conditions and suppresses unstable continuations. | 8. Output Formatting | **Middle → Late** layers |
| [[Formatting-Preparation Mechanism\|Mechanisms-Formatting-Preparation]] | **Formatting Preparation** is a mechanism where the model sets up expectations for structured outputs. | 8. Output Formatting | **Late** layers |
| [[Output-Schema-Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | **Output Schema Enforcement** ensures compliance with required JSON, XML, or list formats. | 8. Output Formatting | **Late → Final** layers |
| [[Response-Polishing Mechanism\|Mechanisms-Response-Polishing]] | **Response Polishing** refines clarity, grammar, and style before final output. | 8. Output Formatting | **Final** layers |
| [[Abstraction-Mapping Mechanism\|Mechanisms-Abstraction-Mapping]] | **Abstraction Mapping** transforms between concrete and abstract meaning levels. | 9. Stylistic & Persona | **Middle → Late** layers |
| [[Chain-of-Thought-Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | **Chain-of-Thought Scaffolding** produces structured reasoning steps. | 9. Stylistic & Persona | **Middle → Late** layers |
| [[Semantic-Transformation Mechanism\|Mechanisms-Semantic-Transformation]] | **Semantic Transformation** reformulates internal representations into task-appropriate meaning. | 9. Stylistic & Persona | **Middle** layers |
| [[Style-Modulation Mechanism\|Mechanisms-Style-Modulation]] | **Style Modulation** shapes tone, voice, and narrative style. | 9. Stylistic & Persona | **Middle → Final** layers |

---

## Depth Model Reference

Mechanisms refer to the **Depth Model**, which divides the transformer into functional zones:

- **Early** (0.00–0.15): surface cues, boundaries, lexical patterns  
- **Middle** (0.15–0.52): semantic construction, reasoning, entity processing  
- **Late** (0.52–0.88): routing, selection, formatting preparation  
- **Final** (0.88–1.00): polishing, safety, output constraints

See:  
[[Depth Model/Early]] · [[Depth Model/Middle]] · [[Depth Model/Late]] · [[Depth Model/Final]]

---

## Related Pages

- [[Head-Types]]  
- [[MLP-Types]]  
- [[Circuits]]  
- [[Depth-Model]]
