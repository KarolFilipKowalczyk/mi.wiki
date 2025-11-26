## Canonical Name
**Entity Head**  
(also: *entity-recognition head*, *noun-spotting head*, *entity-highlighting head*)

---

## Summary
An **Entity Head** detects, highlights, and semantically encodes entities—such as people, locations, organizations, objects, and abstract concepts—within the input text.  
It provides early entity grounding that downstream mechanisms use for coreference, tracking, and factual retrieval.  
Its defining characteristic is strong, selective attention to nouns and noun phrases that mark entity mentions.

---

## Functional Description
An Entity Head identifies tokens that represent entities by attending to noun phrases, proper names, and entity-rich fragments of text. It uses distributional and structural cues to highlight words carrying semantic identity, enabling the model to treat them as discrete objects in discourse. Once detected, the head injects entity-marking features into the residual stream, producing clean anchors for downstream systems such as coreference resolution, entity tracking, and factual recall.

Key operations include:
- **Entity detection:** identifies names, noun phrases, and concept-bearing tokens.  
- **Semantic marking:** highlights entities in the residual stream to establish referential anchors.  
- **Discourse-salience weighting:** prioritizes entities crucial to the prompt’s context or task.  
- **Feature propagation:** ensures entity identity survives across mid- and late-layer processing.

These heads operate early in the model, forming the foundation for all entity-centric reasoning.

---

## Attention Pattern
Typical behavior:

- strong attention to nouns, proper names, and semantic anchors  
- preference for capitalized tokens, named entities, and topical concepts  
- minimal attention to function words or purely syntactic tokens  
- localized peaks around entity-rich spans of text

---

## Typical Depth Range
Entity Heads are mainly found in:

- [[Depth Model/Early]]

with additional reinforcement in [[Depth Model/Middle]] when entity information becomes part of larger discourse structures.

---

## Behavioral Examples

### Example 1: Highlighting named entities

**Input:**  
*Maria visited London last summer.*

**Behavior:**  
The head attends strongly to *Maria* and *London*, marking both as salient entities.

**Effect:**  
Downstream systems treat these tokens as stable anchors for future reference or retrieval.

---

### Example 2: Detecting conceptual entities

**Input:**  
*Photosynthesis requires light, water, and carbon dioxide.*

**Behavior:**  
The head highlights *photosynthesis*, *light*, *water*, and *carbon dioxide* as semantically important entities.

**Effect:**  
The model builds a structured semantic map of the domain for reasoning or explanation.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Memory & Dependency** (PRIMARY) | [[Entity Tracking\|Mechanisms-Entity-Tracking]] | [[Coreference Head\|Head-Types-Coreference-Head]], [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Latent Feature Extraction MLP\|MLP-Types-Latent-Feature-Extraction-MLP]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |
| **Knowledge Retrieval** (SECONDARY) | [[Early Knowledge Activation\|Mechanisms-Early-Knowledge-Activation]] | [[Fact Head\|Head-Types-Fact-Head]], [[Schema Retriever Head\|Head-Types-Schema-Retriever-Head]] | [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Factual Retrieval Circuit\|Circuits-Factual-Retrieval-Circuit]], [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] |

---

## Notes
- Serves as the first stage of all entity-level reasoning in the model.  
- Creates the “entity slots” that coreference and state-tracking heads rely upon.  
- Helps kick-start factual recall by surfacing entities early, enabling deeper knowledge activation.
