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

- **Stack** – The primary functional domain the mechanism belongs to  
- **Mechanism** – Link to its detailed page  
- **What it does** – Summarized from the mechanism's own Summary section  
- **Depth range** – Where the mechanism primarily operates (Early, Middle, Late, Final)

Each mechanism appears **exactly once**, in the **stack marked PRIMARY** inside its individual `.md` file.

---

# Mechanisms by Stack

| Stack | Mechanism | What it does | Depth range |
|-------|-----------|--------------|-------------|
| 1. Reasoning & Algorithmic | [[Counterfactual-Reasoning Mechanism\|Mechanisms-Counterfactual-Reasoning]] | **Counterfactual Reasoning** is a mechanism where the model explores hypothetical alternatives. | Counterfactual Reasoning primarily occurs in **Middle → Final** layers. |
| 1. Reasoning & Algorithmic | [[Induction Mechanism\|Mechanisms-Induction]] | **Induction** detects *A B … A → B* patterns and reuses earlier associations. | Induction mainly occurs in **Middle** layers. |
| 1. Reasoning & Algorithmic | [[Pattern-Completion Mechanism\|Mechanisms-Pattern-Completion]] | **Pattern Completion** predicts missing elements of repeated or alternating patterns. | Pattern Completion primarily occurs in **Early → Middle** layers. |
| 1. Reasoning & Algorithmic | [[Sequential-Continuation Mechanism\|Mechanisms-Sequential-Continuation]] | **Sequential Continuation** extends algorithmic or ordered sequences. | Sequential Continuation primarily occurs in **Middle** layers. |
| 2. Memory & Dependency | [[Bridging-Inference Mechanism\|Mechanisms-Bridging-Inference]] | **Bridging Inference** is a mechanism where the model fills in implicit relational links between spans of text to maintain coherence. | Bridging Inference primarily occurs in **Middle** layers. |
| 2. Memory & Dependency | [[Coreference Mechanism\|Mechanisms-Coreference]] | **Coreference Resolution** is a mechanism where the model links pronouns, names, and descriptions to their referents. | Coreference Resolution primarily occurs in **Early → Middle** layers. |
| 2. Memory & Dependency | [[Entity-Tracking Mechanism\|Mechanisms-Entity-Tracking]] | **Entity Tracking** is a mechanism where the model maintains persistent representations of entities and their states. | Entity Tracking primarily occurs in **Middle** layers. |
| 3. Instruction & Intent | [[Context-Selection Mechanism\|Mechanisms-Context-Selection]] | **Context Selection** is a mechanism where the model highlights and select the most relevant parts of the prompt for current processing. | Context Selection primarily occurs in **Middle → Late** layers, where semantic routing and task interpretation interact. |
| 3. Instruction & Intent | [[Semantic-Routing Mechanism\|Mechanisms-Semantic-Routing]] | **Semantic Routing** is a mechanism where the model directs information flow based on meaning and task requirements. | Semantic Routing primarily occurs in **Middle → Final** layers. |
| 3. Instruction & Intent | [[Task-Mode-Detection Mechanism\|Mechanisms-Task-Mode-Detection]] | **Task Mode Detection** is a mechanism where the model infers the task type and configures internal processing mode. | Task Mode Detection primarily occurs in **Early → Final** layers depending on prompt structure. |
| 4. Knowledge Retrieval | [[Early-Knowledge-Activation Mechanism\|Mechanisms-Early-Knowledge-Activation]] | **Early Knowledge Activation** is a mechanism where the model primes relevant knowledge domains using early cues. | Early Knowledge Activation primarily occurs in **Early → Middle** layers where semantic expectations first begin to form. |
| 4. Knowledge Retrieval | [[Factual-Recall Mechanism\|Mechanisms-Factual-Recall]] | **Factual Recall** is a mechanism where the model retrieves stored associations and world knowledge encoded in parameters. | Factual Recall primarily occurs in **Middle → Late** layers. |
| 4. Knowledge Retrieval | [[Schema-Retrieval Mechanism\|Mechanisms-Schema-Retrieval]] | **Schema Retrieval** is a mechanism where the model retrieves structured templates such as event schemas. | Schema Retrieval primarily occurs in **Middle → Late** layers. |
| 5. Safety | [[Content-Detection Mechanism\|Mechanisms-Content-Detection]] | **Content Detection** identifies potentially harmful or policy-relevant material in input. | Content Detection primarily occurs in **Early** layers. |
| 5. Safety | [[Policy-Enforcement Mechanism\|Mechanisms-Policy-Enforcement]] | **Policy Enforcement** modulates generation away from policy-violating content. | Policy Enforcement primarily occurs in **Middle → Late** layers. |
| 5. Safety | [[Redirection-Mechanism\|Mechanisms-Redirection-Mechanism]] | **Redirection** generates safe alternative suggestions instead of prohibited outputs. | Redirection primarily occurs in **Late → Final** layers. |
| 5. Safety | [[Refusal-Mechanism\|Mechanisms-Refusal-Mechanism]] | **Refusal** produces safe refusal messages when a request cannot be fulfilled. | Refusal primarily occurs in **Late → Final** layers. |
| 5. Safety | [[Safety-Classification Mechanism\|Mechanisms-Safety-Classification]] | **Safety Classification** categorizes content into safety-relevant classes. | Safety Classification primarily occurs in **Early → Middle** layers. |
| 6. Routing & Relevance | [[Global-Attention-Routing Mechanism\|Mechanisms-Global-Attention-Routing]] | **Global Attention Routing** maintains broad context awareness across long sequences. | Global Attention Routing primarily occurs in **Final** layers. |
| 6. Routing & Relevance | [[Relevance-Filtering Mechanism\|Mechanisms-Relevance-Filtering]] | **Relevance Filtering** identifies and suppresses irrelevant context. | Relevance Filtering primarily occurs in **Middle** layers. |
| 6. Routing & Relevance | [[Routing-Control Mechanism\|Mechanisms-Routing-Control]] | **Routing Control** dynamically chooses processing pathways based on semantics. | Routing Control primarily occurs in **Middle → Late** layers. |
| 7. Structural & Boundary | [[Local-Pattern-Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | **Local Pattern Detection** is a mechanism where the model identifies short-range token regularities, micro-syntactic fragments, and small structural cues in immediate context. | Local Pattern Detection primarily occurs in **Early** layers. |
| 7. Structural & Boundary | [[Feature-Construction Mechanism\|Mechanisms-Feature-Construction]] | **Feature Construction** is a mechanism where the model creates new latent features from existing token embeddings and contextual signals. | Feature Construction occurs across **Early → Middle → Late** layers. |
| 7. Structural & Boundary | [[Next-Token-Structuring Mechanism\|Mechanisms-Next-Token-Structuring]] | **Next-Token Structuring** is a mechanism where the model shapes the next-token distribution using structural, grammatical, and formatting constraints before semantic content is applied. | Next-Token Structuring primarily occurs in **Early → Middle** layers. |
| 7. Structural & Boundary | [[Latent-Feature-Extraction Mechanism\|Mechanisms-Latent-Feature-Extraction]] | **Latent Feature Extraction** is a mechanism where the model retrieves semantic, structural, or task-relevant features that already exist in the residual stream. | Latent Feature Extraction primarily occurs in **Middle** layers. |
| 7. Structural & Boundary | [[Semantic-Disambiguation Mechanism\|Mechanisms-Semantic-Disambiguation]] | **Semantic Disambiguation** is a mechanism where the model resolves ambiguous meanings, references, or interpretations by selecting the most contextually appropriate one. | Semantic Disambiguation primarily occurs in **Middle → Late** layers. |
| 8. Output Formatting | [[Completion-Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | **Completion Stabilization** is a mechanism where the model manages ending conditions and suppresses unstable continuations. | Completion Stabilization primarily occurs in **Middle → Late** layers. |
| 8. Output Formatting | [[Formatting-Preparation Mechanism\|Mechanisms-Formatting-Preparation]] | **Formatting Preparation** is a mechanism where the model sets up expectations for structured outputs. | Formatting Preparation primarily occurs in **Late** layers. |
| 8. Output Formatting | [[Output-Schema-Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | **Output Schema Enforcement** ensures compliance with required JSON, XML, or list formats. | Output Schema Enforcement primarily occurs in **Late → Final** layers. |
| 8. Output Formatting | [[Response-Polishing Mechanism\|Mechanisms-Response-Polishing]] | **Response Polishing** refines clarity, grammar, and style before final output. | Response Polishing primarily occurs in **Final** layers. |
| 9. Stylistic & Persona | [[Abstraction-Mapping Mechanism\|Mechanisms-Abstraction-Mapping]] | **Abstraction Mapping** transforms between concrete and abstract meaning levels. | Abstraction Mapping primarily occurs in **Middle → Late** layers. |
| 9. Stylistic & Persona | [[Chain-of-Thought-Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | **Chain-of-Thought Scaffolding** produces structured reasoning steps. | Chain-of-Thought Scaffolding mainly occurs in **Middle → Late** layers. |
| 9. Stylistic & Persona | [[Semantic-Transformation Mechanism\|Mechanisms-Semantic-Transformation]] | **Semantic Transformation** reformulates internal representations into task-appropriate meaning. | Semantic Transformation primarily occurs in **Middle** layers. |
| 9. Stylistic & Persona | [[Style-Modulation Mechanism\|Mechanisms-Style-Modulation]] | **Style Modulation** shapes tone, voice, and narrative style. | Style Modulation primarily occurs in **Middle → Final** layers. |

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