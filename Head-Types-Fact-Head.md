## Canonical Name
**Fact Head**  
(also: *factual-activation head*, *knowledge-surface head*, *entity-fact head*)

---

## Summary
A **Fact Head** activates and surfaces factual knowledge stored in the model’s parameters when an entity or fact-relevant cue appears in the context.  
It enables the model to recall definitions, properties, attributes, relationships, and real-world information associated with detected entities or concepts.  
Its defining characteristic is targeted attention to entity-rich or fact-triggering tokens that initiate factual retrieval.

---

## Functional Description
A Fact Head retrieves factual information by attending to tokens that serve as factual triggers—such as entity names, scientific terms, historical concepts, or definitional cues. It amplifies latent factual vectors already present in the residual stream, allowing downstream MLPs and later heads to assemble coherent knowledge statements. This makes it essential for tasks like defining terms, recalling properties, or producing domain-specific information.

Key operations include:
- **Factual cue detection:** identifies tokens that commonly associate with factual or definitional content.  
- **Knowledge activation:** amplifies stored semantic vectors related to the triggered entity or concept.  
- **Relevance conditioning:** emphasizes facts related to the user’s question or context.  
- **Fact propagation:** passes enhanced factual signals to deeper layers for structured explanation or retrieval.

Fact Heads typically collaborate with entity heads and schema retriever heads to build structured factual responses.

---

## Attention Pattern
Typical behavior:

- strong attention to named entities, scientific terms, historical concepts, and definition cues  
- moderate attention to context tokens that clarify which facts are relevant  
- limited attention to purely stylistic or structural tokens  
- attention maps showing concentrated peaks on domain-relevant words

---

## Typical Depth Range
Fact Heads are mainly found in:

- [[Depth Model/Early]]

with factual reasoning and structured recall occurring in [[Depth Model/Middle]] and beyond.

---

## Behavioral Examples

### Example 1: Factual activation on a scientific term

**Input:**  
*Explain what mitochondria do.*

**Behavior:**  
The head attends strongly to *mitochondria*, activating stored biological knowledge.

**Effect:**  
The model recalls that mitochondria generate ATP and are involved in cellular respiration.

---

### Example 2: Entity-triggered factual recall

**Input:**  
*Who was Marie Curie?*

**Behavior:**  
The head highlights *Marie Curie* as a factual trigger.

**Effect:**  
The model surfaces biographical facts such as her research on radioactivity and her Nobel Prizes.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Knowledge Retrieval** (PRIMARY) | [[Factual Recall\|Mechanisms-Factual-Recall]] | [[Entity Head\|Head-Types-Entity-Head]], [[Schema Retriever Head\|Head-Types-Schema-Retriever-Head]] | [[Latent Feature Extraction MLP\|MLP-Types-Latent-Feature-Extraction-MLP]], [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Factual Retrieval Circuit\|Circuits-Factual-Retrieval-Circuit]] |
| **Knowledge Retrieval** (SECONDARY) | [[Early Knowledge Activation\|Mechanisms-Early-Knowledge-Activation]] | [[Local Pattern Head\|Head-Types-Local-Pattern-Head]] | [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] |

---

## Notes
- Key contributor to the model’s ability to answer “what is…?” or “who was…?” factual questions.  
- Works closely with entity heads to anchor factual retrieval to the correct referent.  
- Forms the early stages of deeper factual reasoning pipelines involving schema retrieval and template filling.
