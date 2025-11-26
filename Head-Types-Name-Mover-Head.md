## Canonical Name
**Name-Mover Head**  
(also: *IOI head*, *recipient-mover head*, *entity-to-logits head*)

---

## Summary
A **Name-Mover Head** copies or “moves” the correct entity name into the output position when the model must identify the indirect object or recipient of an action.  
It is a key component of the IOI (Indirect Object Identification) Circuit and helps determine *which entity should be predicted next*.  
Its defining characteristic is strong attention to the correct entity mention and direct projection of that entity’s embedding toward the output logits.

---

## Functional Description
A Name-Mover Head determines which entity should appear next in the sequence by attending to the correct antecedent and transferring its representation directly into the output. It compares multiple candidate entities, guided by upstream coreference and semantic-disambiguation signals. Once the correct referent is identified, the head forwards its embedding into the residual stream at the final layers, increasing the logit probability of that entity token.

Key operations include:
- **Entity selection:** attends to the correct entity mention among several candidates.  
- **Disambiguation:** resolves ambiguous references using context cues and earlier coreference signals.  
- **Logit steering:** writes the entity’s embedding into the residual stream near the output position.  
- **Competition resolution:** suppresses incorrect entity tokens by amplifying the correct one.

These heads appear late in the model and represent the final decision stage of the IOI reasoning pipeline.

---

## Attention Pattern
Typical behavior:

- sharp attention to the correct entity mention (e.g., the recipient in a sentence)  
- near-zero attention to irrelevant or distractor names  
- backward attention to earlier mention slots containing entity identity  
- a “pointer-like” diagonal linking the prediction position to the chosen entity

---

## Typical Depth Range
Name-Mover Heads are mainly found in:

- [[Depth Model/Late]]

and often cluster in the final layers where logit steering is most effective.

---

## Behavioral Examples

### Example 1: Classic IOI pattern

**Input:**  
*Alice gave Bob a book. Later, Alice thanked*

**Behavior:**  
The head attends strongly to *Bob* (the recipient in the first clause).

**Effect:**  
The model predicts *Bob*, completing the IOI pattern correctly.

---

### Example 2: Two competing entity candidates

**Input:**  
*Sarah emailed John after Mary introduced them. Sarah wrote to*

**Behavior:**  
The head attends to *John* instead of *Mary*, identifying the correct communication recipient.

**Effect:**  
The model predicts *John*, not *Mary*, resolving the ambiguity.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Memory & Dependency** (PRIMARY) | [[Semantic Disambiguation\|Mechanisms-Semantic-Disambiguation]] | [[Coreference Head\|Head-Types-Coreference-Head]], [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[IOI Circuit\|Circuits-IOI-Circuit]], [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |
| **Knowledge Retrieval** (SECONDARY) | [[Entity Tracking\|Mechanisms-Entity-Tracking]] | [[Entity Head\|Head-Types-Entity-Head]] | [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |

---

## Notes
- An essential and well-studied component of the IOI Circuit.  
- Often among the strongest logit-impact heads in transformer interpretability research.  
- Works with copy-suppression and inhibition heads to ensure only the correct entity is surfaced at the output.
