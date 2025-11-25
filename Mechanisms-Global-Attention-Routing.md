## Summary
**Global Attention Routing** is a mechanism where the model retrieves and integrates information from distant positions in the context to guide current processing.  
It enables long-range reasoning, multi-turn dialogue coherence, document-level structure, and retrieval of instructions or facts introduced far earlier.  
This mechanism represents the highest-level routing layer, built on top of Semantic Routing and Routing Control, and driven by specialized global-attention heads.

---

## Functional Description
Global Attention Routing allows the model to identify which remote segments of the prompt—pages earlier, paragraphs earlier, or many conversation turns earlier—are semantically relevant to the current step. It retrieves these distant signals, integrates them with local context, and ensures continuity of reasoning, narrative structure, instruction following, and topic evolution over long spans.

Global Attention Routing enables:
- retrieving key information from far-away positions  
- maintaining global topic and narrative coherence  
- enforcing user instructions across long generations  
- integrating earlier definitions, constraints, or entities  
- supporting long-range reasoning and cross-paragraph logic  

It operates through global-attention heads that scan the entire context for high-value tokens, and MLPs that transform retrieved global features into stable long-range semantic vectors.

---

## Implementation Signals

### Attention
- wide-span attention patterns targeting remote sentences or paragraphs  
- strong attention to global anchors (topic headers, user instructions, named entities, definitions)  
- selective retrieval of distant content even when separated by large volumes of irrelevant text  

### MLPs
- integration of distant retrieved features into ongoing computation  
- construction of long-lived semantic vectors that maintain global context across layers  

### Depth
Global Attention Routing primarily occurs in **Late** layers, where long-range structure and global semantic features converge before final generation.  
See: [[Depth Model/Late]]

---

## Evidence
Documented across models via:
- ablations eliminating global consistency, long-range reasoning, or instruction persistence  
- activation patching restoring global-context retrieval  
- probing studies identifying long-range semantic vectors and global-attention subspaces  
- circuit analyses showing specialized long-range heads coordinating with mid-depth routing layers

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Retrieving distant narrative information

**Input:**  
*In the opening chapter, the wizard gave Aria a silver amulet. … (several paragraphs later) … Aria reached into her cloak, holding the object tightly.*

**Mechanism:**  
The model retrieves the earlier mention of the amulet across a long span and integrates that information when interpreting *the object*.

**Output:**  
*The object refers to the silver amulet.*

---

### Example 2: Preserving long-range instructions

**Input:**  
*At the start of this conversation, remember to answer in a formal tone regardless of topic. … (many turns later) … Can you describe the water cycle?*

**Mechanism:**  
The model retrieves the early instruction despite it being far away and routes its influence to maintain style consistency.

**Output:**  
*A formal, structured explanation of the water cycle.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Routing & Relevance** (PRIMARY) | [[Global-Attention Head\|Head-Types-Global-Attention-Head]], [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]], [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]], [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]], [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Instruction & Intent** (SECONDARY) | [[Task-Mode Head\|Head-Types-Task-Mode-Head]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Routing Control Mechanism\|Mechanisms-Routing-Control]] | [[Instruction Following Circuit\|Circuits-Instruction-Following-Circuit]] |

---

## Open Questions
- How do global-attention heads scale with extremely long contexts (100k+ tokens)?  
- How stable are global-context vectors across depth and model families?  
- When global retrieval and local cues conflict, which dominates and why?  
- How do failures in global routing contribute to hallucination, narrative drift, or lost instructions?
