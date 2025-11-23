## Canonical Name
**Router Head**  
(also: *semantic router*, *attention router*, *path-selection head*)

## Summary
A **Router Head** explicitly routes information within the model by directing attention toward the parts of the context that should influence downstream computation.  
It serves as a control head for **which mechanisms activate next**, and **which parts of the prompt each layer should use**.

Router Heads are a more explicit and often stronger form of Semantic Routing.

---

## Functional Description
Router Heads:

- choose which tokens or spans should influence later layers  
- activate or suppress specific computational pathways  
- help determine task mode (“explain”, “translate”, “summarize”, narrative, QA)  
- route attention toward entities, facts, or schema-relevant tokens  
- guide the model toward task-relevant regions in long contexts  
- mediate transitions between structural, reasoning, or retrieval circuits  

They act like *semantic dispatchers* that decide where computation should flow.

---

## Attention Pattern
Common properties:

- distinct high-confidence peaks on semantically important tokens  
- suppression of irrelevant or misleading regions  
- long-range jumps to meaning-defining positions  
- multi-peak attention when multiple signals must be balanced  
- sometimes attends to instruction tokens or role markers  

Router Heads exhibit *semantic sharpness* rather than diffuse attention.

---

## Typical Depth Range
Router Heads primarily appear in:

- [[Depth Model/Middle]] (task and context routing)  
- [[Depth Model/Late]] (ensuring the correct circuit engages)

They rarely appear Early, but may use Early cues.

---

## Implementation & MLP Interaction
Associated MLPs:

- encode task-mode embeddings  
- store latent semantic “keys” that help routing decisions  
- propagate routing signals forward to late layers  
- amplify or suppress mechanisms based on routed context  

The combination gives the model dynamic control over which internal pathways to activate.

---

## Associated Mechanisms
Router Heads support:

- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Next-Token Structuring]]  

They act as the “switchboard” for multiple mechanisms.

---

## Associated Circuits
Router Heads appear in circuits requiring selective context focus:

- [[Circuits/Chain-of-Thought Circuit]]
- QA circuits (choosing the correct supporting sentence)  
- reasoning and multi-step inference circuits  
- [[Circuits/Coreference Circuit]] (picking the correct antecedent path)  
- [[Circuits/Output Formatting Circuit]] (routing into formatting mode)  
- task-mode circuits (explanation, translation, code generation)

General reference: [[Circuits]]

---

## Behavioral Examples

**Selecting relevant context**
    
    Input: "Paris is in France. Berlin is in Germany. Where is Paris?"
    Router Head: jumps directly to “Paris” or “France” tokens.

**Routing by task mode**
    
    Input: "Explain quantum entanglement."
    Router Head: attends strongly to “Explain”.

**Routing for schema selection**
    
    Input:
      {
        "name":
    Router Head: activates schema-related regions of the prompt.

**Routing for entity tracking**
    
    Input: "Alice met Bob. She..."
    Router Head: helps route to the correct antecedent based on context.

---

## Notes
- Router Heads are a more specialized version of Topic-Relevance Heads.  
- They play a major role in large-model reasoning behavior.  
- Their influence often extends across many layers due to residual propagation.

