## Canonical Name
**Schema Retriever Head**  
(also: *template-retrieval head*, *schema-activation head*, *structural-knowledge head*)

---

## Summary
A **Schema Retriever Head** identifies when a prompt refers to a known structural or conceptual schema—such as a biography pattern, scientific explanation template, recipe format, or JSON form—and activates the corresponding latent template.  
It enables the model to recall structured knowledge patterns that guide the format and content of the response.  
Its defining characteristic is strong attention to tokens that signal a specific schema category.

---

## Functional Description
A Schema Retriever Head activates latent knowledge templates by attending to semantic cues that imply the user is referencing a conceptual schema. These cues may include domain terms (*“photosynthesis”*, *“resume summary”*), structural hints (*“ingredients”*, *“symptoms”*), or prompt patterns (*“explain the process of…”*). When detected, the head retrieves a high-level schema representation from the model’s internal knowledge store and injects it into the residual stream. This primes downstream heads and MLPs to structure the response according to the schema.

Key operations include:
- **Schema cue detection:** identifies category-specific or structural triggers (e.g., biography, disease, recipe, JSON fields).  
- **Template retrieval:** activates a latent representation encoding the typical schema for that domain.  
- **Structural priming:** prepares downstream layers to follow the retrieved structure.  
- **Content-slot reinforcement:** supports filling schema slots such as *definition*, *causes*, *steps*, *attributes*, or *fields*.

Schema Retriever Heads often cooperate with Fact Heads and Output Schema Heads to produce structured, domain-aligned responses.

---

## Attention Pattern
Typical behavior:

- strong attention to category-defining nouns or domain terms  
- selective emphasis on structural keywords (e.g., *ingredients*, *symptoms*, *summary*, *timeline*)  
- moderate long-range attention to other schema-supporting elements  
- attention patterns that identify the *type* of content rather than the specific content itself

---

## Typical Depth Range
Schema Retriever Heads are mainly found in:

- [[Depth Model/Early]]

with schema expansion and slot-filling occurring in [[Depth Model/Middle]].

---

## Behavioral Examples

### Example 1: Retrieving a scientific-process schema

**Input:**  
*Explain the process of photosynthesis.*

**Behavior:**  
The head attends to *photosynthesis* and *process*, activating the scientific-process schema.

**Effect:**  
The model retrieves the typical structure (light absorption → electron transport → ATP synthesis → sugar production).

---

### Example 2: Retrieving a recipe schema

**Input:**  
*Give me a recipe for banana bread.*

**Behavior:**  
The head highlights *recipe* and *banana bread*, activating the recipe schema.

**Effect:**  
The model outputs ingredients → steps → optional notes, following the standard recipe template.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Knowledge Retrieval** (PRIMARY) | [[Schema Retrieval\|Mechanisms-Schema-Retrieval]] | [[Fact Head\|Head-Types-Fact-Head]], [[Entity Head\|Head-Types-Entity-Head]] | [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]], [[Factual Retrieval Circuit\|Circuits-Factual-Retrieval-Circuit]] |
| **Knowledge Retrieval** (SECONDARY) | [[Early Knowledge Activation\|Mechanisms-Early-Knowledge-Activation]] | [[Local Pattern Head\|Head-Types-Local-Pattern-Head]] | [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Factual Retrieval Circuit\|Circuits-Factual-Retrieval-Circuit]] |

---

## Notes
- Provides high-level structure that constrains factual recall and output formatting.  
- Essential for responses requiring domain-specific or semi-formal structures.  
- Cooperates closely with Output Schema Heads to produce well-organized schemas in JSON, tables, or multi-section text.
