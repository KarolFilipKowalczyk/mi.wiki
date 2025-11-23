## Canonical Name
**Focus Head**  
(also: *attention-narrowing head*, *context-focus head*, *salience-focusing head*)

## Summary
A **Focus Head** is an attention head that sharpens the model’s concentration on a **specific subsection** of the prompt or conversation — usually the part most relevant to answering the question or continuing the task.  
Focus Heads reduce attention dispersion, suppress irrelevant context, and ensure that deeper reasoning layers operate on the correct information.

They are a key component of **Relevance Filtering** and operate after initial **Context Selection**.

---

## Functional Description
Focus Heads:

- emphasize the most relevant sentence, clause, or paragraph for the current task  
- down-weight distracting or tangential content  
- stabilize contextual focus across several consecutive layers  
- help establish the “active region” of the prompt  
- prevent attention diffusion in long prompts  
- support multi-turn coherence by focusing on the latest or most relevant user turn  
- pass refined context signals into routing and retrieval heads  

They are the *precision scalpel* of the model's attention system.

---

## Attention Pattern
Typical behaviors include:

- spiked attention on the specific region carrying task-critical information  
- very low attention weights on unrelated or noisy sections  
- alignment with key semantic triggers (“what is”, “explain”, “because…”)  
- consistent focus across several tokens to stabilize context selection  
- mild long-range attention when needed to retain important earlier details  

Focus Heads often display **narrow, high-confidence attention distributions**.

---

## Typical Depth Range
Focus Heads generally appear in:

- [[Depth Model/Early]] — initial relevance tightening  
- [[Depth Model/Middle]] — refined focus and routing handoff  

Focus Heads do not typically operate in Late layers (where formatting and tone dominate).

---

## Implementation & MLP Interaction
MLPs interacting with Focus Heads:

- encode **focus-state embeddings** representing which context segment is active  
- suppress activation of irrelevant residual features  
- strengthen semantic cues that guide mid-depth routing  
- stabilize the model’s interpretation of “what matters” in the prompt  
- interact with Relevance Filtering and Routing Control mechanisms  

MLPs provide memory of focus choices across depth.

---

## Associated Mechanisms
Focus Heads support:

- [[Mechanisms/Context Selection]]  
- [[Mechanisms/Relevance Filtering]]  
- [[Mechanisms/Routing Control]]  
- [[Mechanisms/Semantic Routing]]  
- [[Mechanisms/Long-Range Dependency]] (when deep focus requires global recall)

---

## Associated Circuits
Focus Heads participate in:

- [[Circuits/Dialogue-Coherence Circuit]]  
- [[Circuits/Semantic Disambiguation Circuit]]  
- [[Circuits/Long-Range Retrieval Circuit]]  
- [[Circuits/Entity Tracking Circuit]]  
- [[Circuits/Instruction-Following Circuit]]  

General: [[Circuits]]

---

## Behavioral Examples

**Focusing on the actual question**
    
    Long prompt with examples + task:  
    → Focus Head selects the actual query sentence.

**Multi-turn selection**
    
    User: “Earlier I said X — now explain Y?”  
    → focuses on Y and only the relevant part of X.

**Document QA**
    
    “According to section 4, what is the rate?”  
    → Focus Head highlights section 4.

**Noise suppression**
    
    Ignores irrelevant disclaimers, ads, or repeated boilerplate text.

**Ambiguity resolution**
    
    When multiple interpretations are possible, head selects the most relevant signal.

---

## Notes
- Focus Heads are particularly important in long-context models.  
- They work closely with Topic-Relevance Heads but are narrower and more selective.  
- Weak Focus Heads cause hallucinations, reasoning drift, or answers to the wrong question.  
- Larger models exhibit stronger focus stability across many layers.

