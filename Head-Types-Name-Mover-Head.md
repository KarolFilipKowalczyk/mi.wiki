## Canonical Name
**Name-Mover Head**  
(also: *entity-mover head*, *token-mover head*, *copy head*)

## Summary
A **Name-Mover Head** attends to a token earlier in the context and **moves or copies that token** (or its semantic embedding) into the current position’s logits.  
These heads often appear in Late layers and play a decisive role in entity substitution, answer insertion, and the final step of the Induction Circuit.

They are the heads responsible for “putting the right name (or token) in the blank.”

---

## Functional Description
Name-Mover Heads perform:

- **entity/token copying** — inserting a previously seen token into output  
- **answer substitution** — choosing between candidate entities (e.g., IOI tasks)  
- **late retrieval** — using mid-layer cues to bring the correct token forward  
- **semantic movement** — transferring contextually relevant embeddings  

They operate after earlier mechanisms (Induction, Coreference, Entity Tracking) have identified *which* entity is relevant.

---

## Attention Pattern
Diagnostic characteristics:

- strong attention to the **target entity** or **token to be copied**  
- often sparse, high-confidence attention rather than diffuse patterns  
- focuses on semantic anchors rather than strictly matching tokens  
- can attend to multiple positions but with a single dominant peak  

Often shows up as a sharp vertical band in attention heatmaps.

---

## Typical Depth Range
Name-Mover Heads generally live in:

- [[Depth Model/Late]]

They almost never appear early; this is a late-stage integration/selection behavior.

---

## Implementation & MLP Interaction
MLPs working with Name-Mover Heads often:

- amplify the selected entity’s embedding  
- suppress conflicting candidates  
- integrate mid-layer match or reasoning signals  
- shape the final logits to favor the copied token  

Together, they implement the “final movement” stage of multi-layer circuits.

---

## Associated Mechanisms
Name-Mover Heads support or finalize:

- [[Mechanisms/Induction]]  
- [[Mechanisms/Entity Tracking]]  
- [[Mechanisms/Coreference]]  
- [[Mechanisms/Next-Token Structuring]] (when selecting structural elements)  
- [[Mechanisms/Pattern Completion]] (in stronger forms)

---

## Associated Circuits
Name-Mover Heads are the **final step** in several well-known circuits:

- [[Circuits/Induction Circuit]] — retrieves B after matching A→A  
- [[Circuits/Coreference Circuit]] — inserts the correct entity after semantic resolution  
- [[Circuits/IOI Circuit]] — chooses the correct indirect object in GPT-2-small  
- [[Circuits/Output Formatting Circuit]] — propagates formatting tokens (keys, braces, tags)

General overview:  
- [[Circuits]]

---

## Behavioral Examples

**Induction-style copying**
    
    Input:  "John likes apples. Mary likes oranges. John likes"
    Head:   attends to first “John” → inserts “apples”

**IOI-style choice**
    
    Input:  "Alice gave Bob a book. Charlie gave Dan a book. Alice gave"
    Head:   attends to “Bob” → selects it as the indirect object

**Entity substitution**
    
    Input:
      "The capital of France is Paris. The capital of Germany is"
    Head:   attends to “Germany” and the structure around “Paris”

**Structured copying**
    
    Input:
      {"key": 1, "other":
    Head:   attends to `"key"` or `{` depending on structural requirements

---

## Notes
- Name-Mover Heads are one of the clearest examples of semantic “movement” in transformers.  
- They often define the **final decision** in reasoning or retrieval tasks.  
- Their behavior is strongly shaped by both pretraining and fine-tuning.

