## Canonical Name
**Schema-Retriever Head**  
(also: *schema-activation head*, *template-retriever head*, *structured-knowledge head*)

## Summary
A **Schema-Retriever Head** retrieves **structured knowledge schemas** from the model’s internal memory.  
Unlike Fact Heads (which retrieve *atomic facts*) or Entity Heads (which identify entities), Schema-Retriever Heads activate **higher-order structures** such as:

- templates  
- definitions  
- conceptual frameworks  
- step-by-step procedural knowledge  
- domain-specific patterns (e.g., “symptom → diagnosis”, “country → capital”, “word → definition”)  

They are the head-level expression of the **Schema Retrieval** mechanism.

---

## Functional Description
Schema-Retriever Heads:

- recognize when the user prompt requires a **structured knowledge schema**  
- activate latent templates or frameworks (e.g., “X is defined as…”, “The process consists of…”)  
- retrieve common definitional or procedural formats  
- supply mid-depth layers with the “shape” of the expected answer  
- assist in hierarchical or procedural recall (taxonomies, steps, domain rules)  
- reduce ambiguity by anchoring to known conceptual structures  

Schema retrieval operates *above* factual recall, providing structure rather than content.

---

## Attention Pattern
Typical attention behaviors include:

- attention to **entity tokens** to identify which schema to load  
- attention to definitional or conceptual cues (“define”, “process”, “consists of”, “types of”, “is the study of…”)  
- attention to classification markers (“is a type of”, “belongs to”)  
- strong alignment with template-bearing earlier tokens in the prompt  
- distributed attention patterns representing retrieval of a whole conceptual structure  

These heads often activate before Name-Mover Heads and deeper factual retrieval heads.

---

## Typical Depth Range
Schema-Retriever Heads are often found in:

- [[Depth Model/Early]] — detecting schema-intent words  
- [[Depth Model/Middle]] — loading structured latent templates into the residual stream  

Later layers use these schemas to guide content-specific recall and formatting.

---

## Implementation & MLP Interaction
MLPs cooperating with Schema-Retriever Heads:

- encode **schema vectors** representing structured templates (definitions, processes, categories)  
- activate domain-specific conceptual frameworks (scientific, mathematical, legal, medical, etc.)  
- refine the schema to match user intent (e.g., “explain simply”, “give examples”)  
- suppress conflicting schemas  
- pass schema structure to downstream layers for factual filling-in and formatting  

MLPs provide the skeletal “knowledge structure,” which the heads make accessible via attention.

---

## Associated Mechanisms
Schema-Retriever Heads support:

- [[Mechanisms/Schema Retrieval]]  
- [[Mechanisms/Factual Recall]]  
- [[Mechanisms/Early Knowledge Activation]]  
- [[Mechanisms/Semantic Disambiguation]]  
- [[Mechanisms/Chain-of-Thought Scaffolding]]  
- [[Mechanisms/Feature Construction]]

---

## Associated Circuits
They appear prominently in:

- [[Circuits/Factual Retrieval Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Template-Filling Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]]  

General reference: [[Circuits]]

---

## Behavioral Examples

**Definition schemas**
    
    “Define osmosis.”
    → retrieves definitional template: “X is the process by which…”

**Step-by-step process schemas**
    
    “Explain how photosynthesis works.”
    → loads process structure (inputs → transformation → outputs).

**Category schemas**
    
    “What types of volcanoes are there?”
    → retrieves category taxonomy.

**Framework schemas**
    
    “Explain the stages of the supply chain.”
    → loads hierarchical framework.

**Role-based schemas**
    
    “Describe the responsibilities of a project manager.”
    → activates role schema.

---

## Notes
- Schema-Retriever Heads serve as the “middle layer” between Fact Heads and Explanation Heads.  
- They allow structured, high-quality answers even when factual details vary.  
- Weak schema retrieval leads to flat, unstructured outputs or missing conceptual framing.  
- Larger models develop increasingly fine-grained schema-retrieval heads for specific domains.

