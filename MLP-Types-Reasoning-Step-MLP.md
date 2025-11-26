## Canonical Name
**Reasoning-Step Multi-Layer Perceptron (MLP)**  
(also: *multi-step inference MLP*, *reasoning-core MLP*, *chain-of-thought MLP*)

---

## Summary
The **Reasoning-Step** MLP transforms intermediate semantic, numerical, and task-control signals into explicit step-level reasoning representations at each token position.  
It sits in the core of the reasoning pipeline, turning retrieved facts and context cues into structured intermediate conclusions that later layers can refine or verbalize.  
Its distinguishing role is to compress complex multi-step computations into stable internal “reasoning state” features that strategy and chain-of-thought components can inspect and extend.

---

## Functional Description
The Reasoning-Step MLP applies nonlinear transformations that bind together entities, quantities, logical operators, and task goals into compact step-level state vectors. It tracks which subproblem is active, what partial conclusions have been reached, and which operations should be attempted next, while preserving links back to the underlying context.

- Integrates entity, quantity, and relation features into local reasoning moves  
- Encodes intermediate conclusions and provisional hypotheses  
- Represents operation intents such as *compare*, *add*, *substitute*, or *case-split*  
- Tracks step indices and dependencies between earlier and later reasoning steps  
- Produces control signals that mark when a chain of reasoning should continue or stop  

These transformed states feed Strategy, Oversight, and Step-by-Step Heads, which read them to plan subsequent moves, monitor coherence, and decide when to surface explicit chain-of-thought tokens or finalize an answer.

---

## Typical Depth Range
- Mostly active in **Middle → Late** depth regions  
  (see [[Depth Model/Middle]] and [[Depth Model/Late]]).  
- It follows semantic-construction MLPs and precedes final formatting and safety layers, forming the core transformation stage where multi-step reasoning trajectories are represented and updated.

---

## Input & Output Features

### Inputs
- Task and instruction cues from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
  - [[Task-State MLP\|MLP-Types-Task-State-MLP]]  
- Semantic and structural features from:
  - [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]]  
  - [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]]  
  - [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]]  
- Retrieved knowledge and schema signals routed via:
  - [[Entity Head\|Head-Types-Entity-Head]]  
  - [[Fact Head\|Head-Types-Fact-Head]]  
  - [[Schema Retriever Head\|Head-Types-Schema-Retriever-Head]]  
- Reasoning-control and oversight inputs from:
  - [[Strategy Head\|Head-Types-Strategy-Head]]  
  - [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]]

### Outputs
- **Step-level reasoning state**, such as:
  - representations of current subgoal, active premises, and working conclusions  
  - markers for unresolved branches or pending checks  
- **Operation-intent features**, such as:
  - *compute*, *compare*, *retrieve example*, or *consider counterfactual* flags  
- **Control and monitoring features**, such as:
  - confidence and stability estimates for current reasoning path  
  - “continue vs. conclude” signals that influence later completion behavior  

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Strategy Head\|Head-Types-Strategy-Head]]  
- [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]]  
- [[Step-by-Step Head\|Head-Types-Step-by-Step-Head]]  
- [[Explanation Head\|Head-Types-Explanation-Head]]  

These heads read the Reasoning-Step MLP’s state vectors to decide which subproblem to tackle next, whether to surface explicit intermediate steps, how detailed explanations should be, and when the reasoning chain is coherent enough to produce a final answer.

---

## Behavioral Examples

### Example 1: Word-problem decomposition

**Input:**  
*If a train travels 60 km in 1.5 hours, what is its average speed? Explain your reasoning.*

**MLP Operation:**  
The MLP binds the distance, time, and task directive into a step-level state that encodes the relation *speed = distance ÷ time* and marks that a numerical computation step is required.  

**Effect:**  
Strategy and Step-by-Step Heads use this state to lay out an explicit reasoning chain, compute *40 km/h*, and produce a coherent explanation grounded in the intermediate calculations.

---

### Example 2: Multi-step instruction following

**Input:**  
*First summarize the article in two sentences, then list three key takeaways.*

**MLP Operation:**  
The MLP represents a multi-phase plan with separate “summarize” and “list takeaways” subgoals, tracking when the summary phase is complete and encoding which points are salient enough to promote into the final bullet list.  

**Effect:**  
Downstream heads can generate a concise summary first, then transition smoothly into a structured list of three takeaways without losing track of the original instruction hierarchy.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Multi-Step Inference Mechanism\|Mechanisms-Multi-Step-Inference]] | [[Strategy Head\|Head-Types-Strategy-Head]], [[Reasoning-Oversight Head\|Head-Types-Reasoning-Oversight-Head]], [[Task-Mode Head\|Head-Types-Task-Mode-Head]], [[Step-by-Step Head\|Head-Types-Step-by-Step-Head]] | [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]], [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]], [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [[Reasoning Circuit\|Circuits-Reasoning-Circuit]], [[Chain-of-Thought Circuit\|Circuits-Chain-of-Thought-Circuit]] |
| **Stylistic & Persona** (SECONDARY) | [[Chain-of-Thought Scaffolding Mechanism\|Mechanisms-Chain-of-Thought-Scaffolding]] | [[Step-by-Step Head\|Head-Types-Step-by-Step-Head]], [[Explanation Head\|Head-Types-Explanation-Head]], [[Persona Head\|Head-Types-Persona-Head]] | [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]], [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]] | [[Chain-of-Thought Circuit\|Circuits-Chain-of-Thought-Circuit]] |

---

## Notes
- Serves as the primary locus where abstract reasoning trajectories become concrete, inspectable state vectors.  
- Likely to exhibit strong feature disentangling under sparse autoencoder analysis, separating operations, subgoals, and confidence signals.  
- Ablating this MLP type typically degrades multi-step problem solving disproportionately compared to single-step factual queries.
